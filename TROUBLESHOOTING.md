# 🔧 StockOps Observability 트러블슈팅

> IoT 센서 파이프라인 + Grafana Athena 연동 + 애플리케이션 로그(Fluent Bit) 구축 중 겪은 문제와 해결 기록

---

## 요약

| # | 문제 | 해결 |
|---|------|------|
| 1 | Athena 테이블 Terraform 자동화 안 됨 | Glue 카탈로그 리소스로 전환 |
| 2 | Grafana 시계열 인식 안 됨 (varchar) | timestamp 컬럼 타입 string → timestamp |
| 3 | Glue DB 이미 존재 (AlreadyExists) | terraform import |
| 4 | Grafana Athena 호출 시 IMDS role 없음 | IRSA로 Grafana SA에 Role 연결 |
| 5 | AssumeRoleWithWebIdentity 403 | 신뢰관계 OIDC ARN 공백 제거 |
| 6 | 쿼리 결과 S3 쓰기 AccessDenied | S3 ReadOnly → FullAccess |
| 7 | Grafana 대시보드 안 보임 | sidecar dashboards UID 중복 → 비활성화 |
| 8 | 패널 전체 No data (region) | target에 connectionArgs.region 추가 |
| 9 | 변수 All 선택 시 No data | includeAll = false |
| 10 | Azure 포털 컨테이너 403 | Storage Account에 Reader 역할 추가 |
| 11 | Fluent Bit CrashLoopBackOff | liveness probe 경로 + Health_Check On |
| 12 | helm 릴리스 잠김 (operation in progress) | helm uninstall + state rm 후 재배포 |
| 13 | aws provider 버전 충돌 | `~> 5.0` → `~> 6.0`, init -upgrade |
| 14 | ADOT Collector 앱 추적 안 들어옴 | 앱 env(OTLP 엔드포인트) 미주입 → Deployment에 환경변수 추가 |
| 15 | X-Ray 서비스 간 화살표 안 생김 | api→ai 실호출 + 시드 데이터로 분산 추적 화살표 생성 성공 |
| 16 | 멀티리전 로그 리전 전환 시 No data | hidden 변수 제거 + `${var:text}` 트릭으로 리전+클러스터 동시 전환 |
| 17 | ai ServiceMonitor 부활 시 중복/유실 | servicemonitor.tf 재작성 (api 유실 복구 + ai 중복 정리) |
| 18 | generate가 ai 호출 안 함 (폴백) | api `AI_SERVICE_URL`·ai `DATABASE_URL` env 주입 + 집계 테이블 시드 |
| 19 | api 메트릭 패널 전체 No data | `/actuator/prometheus` 401 → api env `STOCKOPS_ACTUATOR_PROMETHEUS_PUBLIC=true` 추가 |
| 20 | 클러스터 재생성 후 kubectl `no such host` | `aws eks update-kubeconfig`로 로컬 kubeconfig 갱신 |
| 21 | generate 경로 trace 끊김(빌드 회귀) → assistant 경로로 4노드 우회 | 계측된 AiForecastClient 타는 assistant 경로 + 구체적 수요예측 질문(캐시 미스 라이브 예측)으로 trace 확보 |

---

## #1. Athena 테이블 Terraform 자동화

**문제**: `aws_athena_named_query`로 테이블 DDL을 저장했으나, 콘솔에서 수동으로 쿼리를 실행해야 테이블이 생성됨. 완전 자동화 불가.

**원인**: Athena named query는 "저장된 쿼리"일 뿐 실행되지 않음.

**해결**: `aws_glue_catalog_table` + `aws_glue_catalog_database` 리소스로 전환. Athena는 Glue 카탈로그를 그대로 참조하므로, `terraform apply` 한 번으로 테이블이 즉시 등록됨.

---

## #2. Grafana 시계열 인식 안 됨 (varchar)

**문제**: Athena 콘솔/Explore에서 쿼리는 정상이나, Grafana 시계열 패널이 데이터를 못 그림.

**원인**: `timestamp` 컬럼이 `varchar`로 정의되어 Grafana가 시간축으로 인식 못 함.

```sql
SELECT typeof(timestamp) FROM stockops_sensor.sensor_data LIMIT 1
-- varchar
```

**해결**: Glue 테이블 컬럼 타입을 `string` → `timestamp`로 변경. ISO8601(`2026-06-10T03:49:59Z`) 포맷은 자동 파싱됨. 추가로 패널 쿼리에서 `timestamp AS time` alias 필수.

---

## #3. Glue DB 이미 존재 (AlreadyExistsException)

**문제**: Glue 전환 후 apply 시 `CreateDatabase ... AlreadyExistsException: Database already exists`.

**원인**: 이전 `aws_athena_database`로 만든 DB가 이미 Glue에 등록되어 있어 충돌.

**해결**: 기존 DB를 state로 가져옴.

```
terraform import module.iot_pipeline.aws_glue_catalog_database.sensor stockops_sensor
```

---

## #4. Grafana Athena 호출 시 IMDS role 없음

**문제**:
```
operation error Athena: GetWorkGroup, get identity: get credentials:
no EC2 IMDS role found, ec2imds: GetMetadata, context deadline exceeded
```

**원인**: EKS Node Role에 Athena 권한을 붙였으나, Grafana Pod가 EC2 IMDS로 자격증명을 가져오지 못함. EKS에서 Pod 레벨 IAM은 IRSA가 표준.

**해결**: Grafana 전용 IAM Role(`seoul-grafana-athena-role`)을 만들고 OIDC 신뢰관계로 Grafana ServiceAccount(`grafana-athena-sa`)에 연결. Helm values의 `serviceAccount.annotations`에 `eks.amazonaws.com/role-arn` 추가. Node Role에 붙였던 권한 3개는 삭제.

---

## #5. AssumeRoleWithWebIdentity 403

**문제**:
```
STS: AssumeRoleWithWebIdentity, StatusCode: 403,
AccessDenied: Not authorized to perform sts:AssumeRoleWithWebIdentity
```

**원인**: IRSA Role 신뢰관계의 Federated ARN에 공백이 포함됨. (`...448768137813 :oidc-provider...`)

**해결**: 공백 제거. OIDC issuer는 데이터 소스에서 동적 추출.

```hcl
locals {
  eks_oidc_issuer = replace(data.aws_eks_cluster.seoul.identity[0].oidc[0].issuer, "https://", "")
}
```

---

## #6. 쿼리 결과 S3 쓰기 AccessDenied

**문제**: `Access denied when writing output to url: s3://siseon-athena-query-results/results/....csv`

**원인**: Grafana Role에 `AmazonS3ReadOnlyAccess`만 부여. Athena가 쿼리 결과를 S3에 **써야** 하는데 쓰기 권한 없음.

**해결**: `AmazonS3FullAccess`로 변경. (추후 결과 버킷 + 원본 버킷 한정 인라인 정책으로 축소 예정)

---

## #7. Grafana 대시보드 안 보임

**문제**: 폴더는 생성됐으나 대시보드가 목록에 안 뜸. 로그에 `the same UID is used more than once`, `no database write permissions because of duplicates`.

**원인**: kube-prometheus-stack의 `sidecarProvider`가 대시보드를 중복 인식해 UID 충돌. provider가 쓰기 권한을 잃음.

**해결**: Helm values에서 sidecar dashboards 비활성화.

```hcl
sidecar = {
  datasources = { defaultDatasourceEnabled = false }
  dashboards  = { enabled = false }
}
```

---

## #8. 패널 전체 No data (region)

**문제**: 변수(창고)는 정상인데 모든 패널 빨간 ⚠️. Inspect → Error: `Cannot read properties of undefined (reading 'region')`

**원인**: 프로비저닝된 패널 target에 region 정보 없음. Explore에서는 상단 드롭다운이 자동으로 채웠으나, 코드 정의 패널엔 누락.

**해결**: 모든 패널 target(및 변수 쿼리)에 `connectionArgs` 추가.

```hcl
connectionArgs = {
  region   = "ap-northeast-2"
  catalog  = "AwsDataCatalog"
  database = "stockops_sensor"
}
```

---

## #9. 변수 All 선택 시 No data

**문제**: 창고 드롭다운이 `All`이면 모든 패널 No data.

**원인**: `$site_id`가 `All`로 치환되어 `LIKE '%All%'`이 되고 매칭 없음.

**해결**: `includeAll = false`로 변경. (창고명이 추후 변경될 수 있어 `current` 하드코딩은 하지 않음)

---

## #10. Azure 포털 컨테이너 403 (인프라 권한)

**문제**: 팀원이 Azure 포털에서 Blob 컨테이너 접근 시 `403 AuthorizationFailed`.

**원인**: 데이터 평면 권한(Storage Blob Data Owner)만 있고, 포털 UI 탐색용 제어 평면(Control Plane) 권한 부재.

**해결**: Storage Account 범위에서 `Reader` 역할 추가 부여.

---

## #11. Fluent Bit CrashLoopBackOff

**문제**: Fluent Bit 파드가 CrashLoopBackOff. 근데 로그를 보면 CloudWatch 로그 스트림 생성·전송까지 정상 동작 후 `caught signal (SIGTERM)`으로 종료. Exit Code 0(정상 종료).

**원인**: 기능은 정상이나 **liveness probe**가 실패. 기본 probe가 `http://:2020/` 루트 경로를 찌르는데 Fluent Bit이 거기 응답을 안 줘서 probe 실패 → 쿠버네티스가 파드를 계속 재시작 → CrashLoop.

**해결**: Health Check 엔드포인트를 켜고 probe 경로를 거기로 지정.

```hcl
# SERVICE 설정에 추가
HTTP_Server On
HTTP_Listen 0.0.0.0
HTTP_Port 2020
Health_Check On

# Helm values에 probe 경로 재정의
livenessProbe  = { httpGet = { path = "/api/v1/health", port = 2020 } }
readinessProbe = { httpGet = { path = "/api/v1/health", port = 2020 } }
```

---

## #12. helm 릴리스 잠김 (operation in progress)

**문제**: apply가 오래 걸려 중단(Ctrl+C)한 뒤 재apply 시 `another operation (install/upgrade/rollback) is in progress` 또는 `cannot re-use a name that is still in use`.

**원인**: 중단된 apply가 helm 릴리스를 pending 상태로 남겨 잠김. Terraform state엔 기록 안 됨.

**해결**: 릴리스 삭제 후 state에서 제거하고 재배포.

```
helm uninstall fluent-bit -n amazon-cloudwatch
terraform state rm module.app_logging.helm_release.fluentbit
terraform apply -auto-approve
```

> `helm rollback`은 이전 정상 리비전이 없으면 실패(`release has no 0 version`)하므로 uninstall이 확실.

---

## #13. aws provider 버전 충돌

**문제**: `app_logging`용 providers.tf 추가 후 `terraform init`에서 `locked provider ... aws 6.49.0 does not match configured version constraint ~> 5.0`.

**원인**: `.terraform.lock.hcl`에 aws 6.x가 잠겨있는데 providers.tf에서 `~> 5.0`으로 제약.

**해결**: 제약을 `~> 6.0`으로 올리고 `terraform init -upgrade`.

---

## #14. ADOT Collector를 깔았는데 추적이 안 들어옴

**문제**: ADOT Collector가 정상 Running인데 X-Ray에 추적이 하나도 안 뜸.

**원인**: Collector는 "추적을 받을 준비"만 된 상태이고, **앱이 Collector로 추적을 보내야** 한다. 앱(api/ai) Deployment에 OTLP 엔드포인트 환경변수가 없어서 앱이 기본값(localhost)으로 보내다 아무 데도 안 갔다.

**해결**: 앱 Deployment(인프라 레포)에 Collector 주소를 환경변수로 주입.

```
api: STOCKOPS_OTLP_TRACING_ENDPOINT = http://adot-collector-opentelemetry-collector.opentelemetry:4318/v1/traces
ai : OTEL_EXPORTER_OTLP_ENDPOINT    = http://adot-collector-opentelemetry-collector.opentelemetry:4318
```

> 배포 순서도 중요: Collector를 먼저 띄우고 앱 env를 나중에 넣는다. 반대로 하면 앱이 없는 Collector로 추적을 보내려다 연결 실패 로그가 쌓인다.

**교훈**: 추적 파이프라인은 "Collector(받는 쪽) + 앱 env(보내는 쪽)" 둘 다 있어야 동작한다. Collector만 깔고 끝이 아니다.

---

## #15. X-Ray Trace Map에 서비스 간 화살표가 안 생김 → 생성 성공

**문제**: 추적은 잘 수집되는데 Trace Map이 "클라이언트 → 서비스" 단일 화살표뿐이고, 서비스 간(stockops → ai-module) 연결선이 없음.

**원인**: 인프라 문제가 아니라 **실제 분산 호출이 일어나지 않아서**였다. StockOps는 모놀리식이라 서비스를 넘나드는 호출은 AI 예측 경로(api → ai-module)가 유일한데, ① 이 경로가 `model=prophet`일 때만 ai를 호출하고 ② api↔ai 연동 env가 빠져 있었으며 ③ 예측에 필요한 데이터가 없어 호출 자체가 발생하지 않았다.

**해결**: 아래를 갖춰 api가 ai를 실제로 호출하게 만들자 **Trace Map에 `클라이언트 → stockops → stockops-ai-module` 화살표가 생성**됐다.
- api env `STOCKOPS_AI_SERVICE_URL` = `http://stockops-ai-svc.stockops:8000` (미설정 시 localhost로 폴백)
- ai env `DATABASE_URL` (ai가 RDS 직접 조회)
- 시드: 상품 + `analytics.daily_demand_history` 15일치 (generate가 보는 건 outbounds raw가 아니라 집계 테이블)
- 호출: `POST /api/v1/ai/recommendations/generate?businessDate=...&model=prophet`

**결과**: Trace Map에 `클라이언트 → stockops → stockops-ai-module → Database` 가 한 줄로 연결됐고, waterfall에서 보안필터 → `prophet-compute`(~690ms) → ai 원격호출(`/predict`, ~500ms) → ai-module 내부(`ai.fit_prophet`/`ai.predict_future`) → RDS 조회까지 전 구간이 보인다. 초기엔 ai가 422를 반환했으나(요청 바디 직렬화 이슈, #18) 직렬화 수정 후 **ai 응답 200 + fault 없는 완전한 분산 trace**로 검증 완료.

**교훈**: 분산 추적 화살표는 "실제 서비스 간 호출"이 일어나야 그려진다. Collector·SDK·env·데이터가 모두 갖춰져야 하며, 하나라도 빠지면 호출이 폴백되거나 발생하지 않아 화살표가 안 생긴다.

---

## #16. 멀티리전 로그 대시보드 리전 전환 시 No data

**문제**: 서울 Grafana 로그 대시보드에 리전 드롭다운을 추가했는데, 미국(오하이오)을 선택하면 No data. 또 일부 구성에서는 서울조차 첫 로드에 No data였다가 Edit → Run queries를 해야 떴다.

**원인**: 두 가지가 겹쳤다.
1. **로그그룹 하드코딩**: 패널의 `logGroupNames`가 `/aws/eks/seoul-cluster/...`로 고정돼, 리전만 us-east-2로 바뀌고 로그그룹은 seoul-cluster를 찾아 매칭 실패.
2. **hidden 변수 초기화 버그**: 리전+클러스터를 분리해 클러스터 변수를 `hide=2`로 숨겼더니, 숨긴 변수가 첫 로드에 초기화되지 않아 패널이 빈 값으로 쿼리를 쏴 No data.

**해결**: Grafana 커스텀 변수에서 **값(`${var}`)과 표시 라벨(`${var:text}`)을 동시에 활용**해 드롭다운 1개로 리전·클러스터를 함께 전환. hidden 변수를 없애 초기화 버그를 제거했다.

```hcl
# 변수: 라벨(text)=클러스터명, 값(value)=리전
query   = "seoul-cluster : ap-northeast-2,ohio-cluster : us-east-2"

# 패널
region        = "$region_target"                               # value=리전
logGroupNames = ["/aws/eks/${region_target:text}/stockops/api"] # text=클러스터명
```

- 서울 선택 → region `ap-northeast-2` + `/aws/eks/seoul-cluster/...`
- 오하이오 선택 → region `us-east-2` + `/aws/eks/ohio-cluster/...`

> 정적 커스텀 변수라 첫 로드에 바로 초기화되어 Run queries 없이 자동으로 데이터가 뜬다. 데이터소스는 CloudWatch 하나로 두 리전을 모두 읽는다(target의 region 필드로 결정).

**교훈**: Grafana 커스텀 변수는 value/text 두 값을 따로 꺼낼 수 있다. hidden 변수는 첫 로드 초기화가 불안정하므로, 한 변수로 두 정보를 실어 나르거나 변수를 보이게 두는 편이 안전하다.

---

## #17. ai ServiceMonitor 부활 시 중복 선언 / api 블록 유실

**문제**: 앱 업데이트로 ai에 `/metrics`가 생겨 ai ServiceMonitor를 되살리려 하니 `Duplicate resource` 에러. 확인해보니 `servicemonitor.tf`에 ai 블록이 중복돼 있고, 오히려 **api ServiceMonitor 블록이 사라져** 있었다(클러스터엔 api 메트릭이 수집 안 되는 상태).

**원인**: 이전에 ai를 제거하고 api만 두는 과정에서 파일이 꼬여, api 블록이 유실되고 옛 ai 블록(TODO 주석 포함)이 남아 있었다.

**해결**: `servicemonitor.tf`를 api + ai 둘 다 깔끔히 재작성. api는 `/actuator/prometheus`, ai는 `/metrics`, 둘 다 `port: http` / `release: kube-prometheus-stack` / `depends_on = [helm_release...]`. Prometheus Targets에서 둘 다 1/1 UP 확인.

> ai 메트릭: 예측 처리량(`ai_forecast_requests_total`), 지연 p95(`ai_forecast_duration_seconds` histogram), 모델 캐시 적중률, MAPE 등 비즈니스 메트릭을 노출. histogram이라 api(summary)와 달리 진짜 p95 산출이 가능하다.

---

## #18. generate가 ai를 호출하지 않고 폴백함 (분산 추적 화살표 선행 조건)

**문제**: `generate` API가 200을 반환하는데 ai-module 로그에 `/predict` 호출이 안 찍히고, X-Ray 화살표도 안 생김. api 로그엔 "Generated 0 snapshots".

**원인**: 단계별로 막혀 있었다.
1. api env `STOCKOPS_AI_SERVICE_URL` 미설정 → 기본값 `localhost:8000`으로 자기 자신을 찔러 실패 → statistical 모델로 조용히 폴백.
2. ai env `DATABASE_URL` 미설정 → ai가 RDS를 직접 조회(psycopg2)하는데 접속 불가 → `/predict` 500.
3. 데이터 부재 → generate가 보는 건 `outbounds` raw가 아니라 **`analytics.daily_demand_history` 집계 테이블**. 이 테이블이 비어 대상이 0건 → 모델을 한 번도 호출하지 않음.

**해결**:
- 김진우가 api Deployment에 `STOCKOPS_AI_SERVICE_URL=http://stockops-ai-svc.stockops:8000`, ai Deployment에 `DATABASE_URL`(stockops-secret 참조) 주입.
- `analytics.daily_demand_history`에 (product/center/warehouse=1) 15일치 시드 INSERT. (ai 예측은 최소 14일 이력 필요)
- `generate?model=prophet`로 호출 → api가 ai `/predict` 실제 호출 → X-Ray 화살표 생성 (#15).

> **(해결됨)** ai 응답이 초기엔 422였다 — api가 보내는 요청 바디가 `productId`(camelCase)인데 FastAPI/Pydantic은 `product_id`(snake_case)를 기대해 검증 실패. `AiForecastClient`의 요청 record에 `@JsonProperty("product_id")`를 명시해 해결(앱/현수님 영역). 수정 후 generate 호출 시 ai `/predict`가 200으로 성공하고, X-Ray에 fault 없는 trace가 기록된다. (🤖 ai 메트릭 패널은 generate 트래픽이 쌓이면 값이 채워진다.)

**교훈**: "응답 200"이 "정상 동작"을 보장하지 않는다. AI 연동은 ① 호출 주소(env) ② ai의 DB 접근(env) ③ 예측 재료(집계 데이터) 세 가지가 모두 있어야 실제 호출이 일어난다. 관측(추적/메트릭)이 이 빈 구멍을 정확히 드러냈다.
---

## #19. api 메트릭 패널 전체 No data (`/actuator/prometheus` 401)

**문제**: 앱 재배포 후 앱 메트릭 대시보드의 api 6패널이 전부 No data. ai 패널은 정상.

**원인**: Prometheus 타겟 확인 결과 `serviceMonitor/monitoring/stockops-api/0`가 `health=down`, `lastError = server returned HTTP status 401`. api(Spring)의 `/actuator/prometheus`가 인증에 막혀 스크랩이 거부된 것. ai 타겟(`:8000/metrics`)은 `up`이라 멀쩡 → 대시보드/ServiceMonitor 문제가 아니라 **수집 경로 차단(회귀)**.

api `SecurityConfig`는 `stockops.actuator.prometheus-public=true`일 때만 `/actuator/prometheus`를 `permitAll` 하는데, 재배포 파드에 이 값이 없어 기본값 `false`로 떨어져 401. (422 직렬화 fix 배포 때 함께 누락된 것으로 추정)

**해결**: 인프라 레포(`seoul/kubernetes.tf`)의 api 컨테이너 env 블록에 한 줄 추가(진우님 영역).
```hcl
env {
  name  = "STOCKOPS_ACTUATOR_PROMETHEUS_PUBLIC"
  value = "true"
}
```
> Spring Boot relaxed binding으로 `stockops.actuator.prometheus-public` 프로퍼티가 env `STOCKOPS_ACTUATOR_PROMETHEUS_PUBLIC`에 매핑된다. apply 후 파드 재시작 → Prometheus 타겟 `up` → 부하 주면 api 6패널 채워짐.

**교훈**: 대시보드가 비었을 때 "트래픽 없음"으로 단정하지 말 것. Prometheus 타겟 `health`/`lastError`를 먼저 봐야 한다 — 수집이 끊긴(401/down) 상태면 부하를 줘도 메모리에만 쌓이고 대시보드엔 안 뜬다. 진단(타겟 상태) → 처방(부하 vs 설정 수정) 순서가 핵심.
---

## #20. 클러스터 재생성 후 kubectl이 `no such host`로 전부 실패

**문제**: 인프라가 재배포(재생성)된 뒤 `terraform apply`는 정상 성공하는데, 정작 `kubectl get ...`은 전부 실패. 에러는 `dial tcp: lookup <hash>.gr7.ap-northeast-2.eks.amazonaws.com: no such host`.

**원인**: EKS 클러스터가 재생성되면서 **API 서버 엔드포인트(호스트명)가 새 값으로 바뀜**. Terraform은 `data source`로 매번 최신 엔드포인트를 받아오므로 배포는 정상이지만, **로컬 kubeconfig(`~/.kube/config`)는 옛 엔드포인트를 그대로 캐시**하고 있어 kubectl이 사라진 호스트로 붙으려다 DNS 조회 실패. (Route53 zone id가 바뀐 것도 같은 맥락 — 인프라 재생성)

**해결**: kubeconfig를 새 엔드포인트로 갱신.
```bash
aws eks update-kubeconfig --region ap-northeast-2 --name seoul-cluster --profile siseon
```
> 갱신 후 `kubectl get ns`로 연결 확인. 관측 리소스(ServiceMonitor/Fluent Bit/ADOT)는 클러스터 재생성과 무관하게 라벨·네임스페이스 기반으로 재배포되므로, kubeconfig만 갱신하면 그대로 동작한다.

**교훈**: `terraform apply`는 됐는데 `kubectl`만 안 되면 → 클러스터 재생성으로 엔드포인트가 바뀐 것. `update-kubeconfig` 먼저 의심. (kubectl context 혼동과 함께 "terraform은 멀쩡한데 kubectl만 실패"하는 2대 함정.)

---

## #21. generate 경로 trace 끊김(빌드 회귀) → assistant 경로로 4노드 우회

**문제**: #15에서 `generate` 경로로 `클라이언트 → stockops → ai-module → Database` 4노드 분산 trace를 검증했었는데, 이후 api 빌드가 바뀌면서 **generate 경로의 trace가 다시 끊김**. 한 trace에 세그먼트가 220~244개씩 쌓이고(정상은 ~13개), ai 세그먼트의 부모가 전부 dangling(190~208개), trace_id가 요청마다 재사용되는 비정상 상태.

**원인**: api가 ai를 호출할 때 **client span을 생성하지 않아**(원격 호출 subseg 없음) ai 세그먼트가 부모를 못 찾고 떠다님. 소스(api.zip)에는 fix가 다 들어가 있었음 — `AiForecastClient`(RestTemplateBuilder로 traceparent 전파), `ObservabilityConfig`(ObservedAspect 빈), `pom.xml`(micrometer-tracing-bridge-otel), `application.yml`(tracing.enabled=true, sampling 1.0). 그러나 **배포된 이미지에 이 fix가 반영되지 않음**(빌드 파이프라인 문제, 현수님 영역). api 빌드를 3번(91dd40c3→db7094d8→9e5a5a38) 바꿔도 동일하게 끊김.

**해결**: generate(prophet 직접 호출) 대신 **`/api/v1/ai/bedrock/assistant` 경로로 우회**. 이 경로는 내부에서 ai 예측을 부를 때 **계측된 `AiForecastClient`(@Observed → `ai-forecast-predict` span + `http post`)** 를 타기 때문에 trace가 정상 연결됨. 결과: `클라이언트 → stockops → [http post] → stockops-ai-module → Database` 4노드, **dangling 0**.

**★ forecast 툴 트리거 (assistant는 Bedrock 에이전트라 툴 호출이 비결정적)**:
- 일반 질문("발주 추천해줘") → `tool:get-forecast-recommendation` = **DB 캐시 읽음** (ai-module 안 탐, 3노드)
- 구체적 "카테고리/상품 + 미래기간 수요예측" → `tool:get-prophet-forecast` = **라이브 ai-module + DB SQL** (4노드!)
- "모델 실행/계산해줘" → 가드레일 거절("재고관리 범위 밖")
- 캐시 특성: 한 번 물은 카테고리/기간은 캐시 저장 → 다음엔 캐시 히트. **녹화 시 안 쓴 새 카테고리/기간**으로 질문해야 라이브 ai-module을 탄다.

**녹화 동선**:
1. 앱 챗 UI(app.siseon.live)에 안 쓴 카테고리 수요예측 질문(예: "라면 카테고리 상품들의 다음 달 수요 변화를 예측해서 발주 우선순위를 매겨줘") → ~40초
2. X-Ray 콘솔(서울) → **Traces 목록** → 필터 `service("stockops-ai-module") AND duration >= 15`
3. 개별 trace 클릭 → 4노드 연결 확인 → Waterfall에서 http post→ai-module→prophet→DB 펼침
4. **★ Service Map(시간 범위)은 보지 말 것** — health/metrics probe 58개가 섞여 ai-module이 client 직속 root로 찍혀 끊겨 보임. 개별 trace는 정상.

> 참고: assistant 한국어 body는 curl에서 UTF-8 깨짐(Invalid UTF-8 0xe7) → 프론트 챗 UI 또는 PowerShell `[Text.Encoding]::UTF8.GetBytes` 사용. product_id annotation이 없어 "대시보드 상품ID → X-Ray 필터" 시나리오는 불가(시간대/url/duration 필터로 대체).

**교훈**: 같은 ai를 호출해도 **경로에 따라 HTTP 클라이언트 계측이 다르면**(raw client vs RestTemplateBuilder @Observed) 한쪽은 trace가 끊기고 한쪽은 이어진다. "X-Ray를 붙였다"가 아니라 "왜 어떤 경로는 추적되고 어떤 경로는 안 되는지"를 추적해 우회 경로를 찾는 것이 분산 추적 디버깅의 핵심. 소스가 맞아도 배포 이미지가 다를 수 있으니, 끊긴 trace는 **빌드 산출물 vs 소스** 불일치도 의심해야 한다.