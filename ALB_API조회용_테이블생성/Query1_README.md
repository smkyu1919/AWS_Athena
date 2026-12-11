# Athena ALB Access Log 테이블 정의

## 개요

Amazon S3에 저장된 ALB Access Log를 Amazon Athena에서 SQL로 조회하기 위한 외부 테이블을 정의한다. 날짜별 Partition Projection을 적용하여 조회 기간에 해당하는 로그만 스캔하도록 구성한다.

| 항목 | 정의 |
| --- | --- |
| 데이터 원본 | S3에 저장된 ALB Access Log (`.log.gz`) |
| 테이블 유형 | External Table |
| 메타데이터 | AWS Glue Data Catalog |
| 파싱 방식 | RegexSerDe |
| 파티션 | `day` (일 단위) |
| 조회 가능 기간 | 2026년 11월 1일 ~ 현재 |
| 적용 리전 | `ap-northeast-2` (서울, 환경에 따라 변경) |

## 테이블 생성

Athena 콘솔의 Query editor에서 다음 SQL을 실행한다. 대상 Database는 사전에 생성되어 있어야 한다.

```sql
CREATE EXTERNAL TABLE DB.TABLE_NAME (
    type string,
    time string,
    elb string,
    client_ip string,
    client_port int,
    target_ip string,
    target_port int,
    request_processing_time double,
    target_processing_time double,
    response_processing_time double,
    elb_status_code int,
    target_status_code string,
    received_bytes bigint,
    sent_bytes bigint,
    request_verb string,
    request_url string,
    request_proto string,
    user_agent string,
    ssl_cipher string,
    ssl_protocol string,
    target_group_arn string,
    trace_id string,
    domain_name string,
    chosen_cert_arn string,
    matched_rule_priority string,
    request_creation_time string,
    actions_executed string,
    redirect_url string,
    lambda_error_reason string,
    target_port_list string,
    target_status_code_list string,
    classification string,
    classification_reason string,
    conn_trace_id string,
    transformed_host string,
    transformed_uri string,
    request_transform_status string,
    ip_address string
)
PARTITIONED BY (day string)
ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.RegexSerDe'
WITH SERDEPROPERTIES (
    'serialization.format' = '1',
    'input.regex' = '([^ ]*) ([^ ]*) ([^ ]*) ([^ ]*):([0-9]*) ([^ ]*)[:-]([0-9]*) ([-.0-9]*) ([-.0-9]*) ([-.0-9]*) (|[-0-9]*) (-|[-0-9]*) ([-0-9]*) ([-0-9]*) \"([^ ]*) (.*) (- |[^ ]*)\" \"([^\"]*)\" ([A-Z0-9-_]+) ([A-Za-z0-9.-]*) ([^ ]*) \"([^\"]*)\" \"([^\"]*)\" \"([^\"]*)\" ([-.0-9]*) ([^ ]*) \"([^\"]*)\" \"([^\"]*)\" \"([^ ]*)\" \"([^\\s]+?)\" \"([^\\s]+)\" \"([^ ]*)\" \"([^ ]*)\" ?([^ ]*)?(?: \"([^\"]*)\" \"([^\"]*)\" \"([^\"]*)\")?(?: ([^ ]*))? ?( .*)?'
)
LOCATION 's3://BUCKET/AWSLogs/ACCOUNT_ID/elasticloadbalancing/ap-northeast-2/'
TBLPROPERTIES (
    'projection.enabled' = 'true',
    'projection.day.type' = 'date',
    'projection.day.range' = '2026/11/01,NOW',
    'projection.day.format' = 'yyyy/MM/dd',
    'projection.day.interval' = '1',
    'projection.day.interval.unit' = 'DAYS',
    'storage.location.template' = 's3://BUCKET/AWSLogs/ACCOUNT_ID/elasticloadbalancing/ap-northeast-2/${day}/'
);
```

### 사용자 입력 변수

| 변수 | 입력 내용 | 수정 횟수 |
| --- | --- | ---: |
| `DB` | 기존 Database 이름 | 1 |
| `TABLE_NAME` | 생성할 Table 이름 | 1 |
| `BUCKET` | S3 버킷명 및 선택적 Prefix (`s3://` 제외) | 2 |
| `ACCOUNT_ID` | ALB 소유 AWS 계정 ID (12자리) | 2 |
| `ap-northeast-2` | 실제 ALB 리전 | 2 |
| `2026/11/01` | 조회 허용 시작일 (필요 시 변경) | 1 |
| `${day}` | 날짜 파티션 치환 변수 (수정 금지) | 0 |

## 컬럼 정의

### 요청 및 리소스 정보

| 컬럼 | 자료형 | 정의 |
| --- | --- | --- |
| `type` | string | 요청 프로토콜 유형 |
| `time` | string | ALB 응답 생성 시각 (UTC, WebSocket은 연결 종료 시각) |
| `elb` | string | ALB 리소스 식별자 (`app/ALB명/고유ID`) |
| `client_ip` | string | ALB에 요청한 클라이언트 IP (프록시 경유 시 프록시 IP일 수 있음) |
| `client_port` | int | 클라이언트 포트 |
| `target_ip` | string | 요청을 처리한 대상 IP |
| `target_port` | int | 요청을 처리한 대상 포트 |
| `request_verb` | string | HTTP Method |
| `request_url` | string | 원본 요청 URL (Query String 포함 가능) |
| `request_proto` | string | HTTP 프로토콜 버전 |
| `user_agent` | string | 요청 클라이언트의 User-Agent |
| `request_creation_time` | string | ALB 요청 수신 시각 (UTC, ISO 8601) |

### 처리 시간 및 응답 정보

| 컬럼 | 자료형 | 정의 |
| --- | --- | --- |
| `request_processing_time` | double | ALB 요청 수신부터 대상 전달까지의 시간(초) |
| `target_processing_time` | double | 대상 전달부터 응답 헤더 전송 시작까지의 시간(초) |
| `response_processing_time` | double | ALB 응답 헤더 수신부터 클라이언트 응답 시작까지의 시간(초) |
| `elb_status_code` | int | ALB가 기록한 응답 상태 코드 |
| `target_status_code` | string | 대상의 HTTP 응답 상태 코드 |
| `received_bytes` | bigint | 클라이언트 요청 수신 바이트 수 |
| `sent_bytes` | bigint | 클라이언트 응답 전송 바이트 수 |

### TLS 및 라우팅 정보

| 컬럼 | 자료형 | 정의 |
| --- | --- | --- |
| `ssl_cipher` | string | TLS 암호화 스위트 |
| `ssl_protocol` | string | TLS 프로토콜 버전 |
| `target_group_arn` | string | 대상 그룹 ARN |
| `trace_id` | string | X-Amzn-Trace-Id 헤더 값 |
| `domain_name` | string | TLS 연결 시 요청한 SNI 도메인 |
| `chosen_cert_arn` | string | 선택된 TLS 인증서 ARN 또는 세션 재사용 표시 |
| `matched_rule_priority` | string | 매칭된 리스너 규칙 우선순위 |
| `actions_executed` | string | 실행된 ALB 처리 동작 (forward, redirect, waf 등) |
| `redirect_url` | string | 리다이렉트 대상 URL |
| `lambda_error_reason` | string | 인증 또는 Lambda 처리 등의 오류 사유 (원본 로그의 `error_reason`) |
| `target_port_list` | string | 처리 대상 IP 및 포트 목록 |
| `target_status_code_list` | string | 처리 대상의 응답 코드 목록 |

### 요청 보안 및 추적 정보

| 컬럼 | 자료형 | 정의 |
| --- | --- | --- |
| `classification` | string | HTTP 요청의 Desync Mitigation 분류 |
| `classification_reason` | string | 요청 분류 사유 코드 |
| `conn_trace_id` | string | 연결 로그와 연계 가능한 연결 추적 ID |
| `transformed_host` | string | 재작성 규칙 적용 후 Host 헤더 |
| `transformed_uri` | string | 재작성 규칙 적용 후 URI |
| `request_transform_status` | string | 요청 재작성 처리 상태 |
| `ip_address` | string | 요청을 처리한 ALB 노드 IP (클라이언트 IP와 구분) |

### 파티션 컬럼

| 컬럼 | 자료형 | 정의 |
| --- | --- | --- |
| `day` | string | S3 로그 전달 일자 (`yyyy/MM/dd`), 원본 로그 필드가 아닌 파티션 변수 |

## 파티션 및 S3 경로 설정

### Partition Projection

| 속성 | 설정값 | 정의 |
| --- | --- | --- |
| `projection.enabled` | `true` | 파티션 프로젝션 활성화 |
| `projection.day.type` | `date` | 날짜 기반 파티션 생성 |
| `projection.day.range` | `2026/11/01,NOW` | 조회 허용 날짜 범위 (UTC 기준) |
| `projection.day.format` | `yyyy/MM/dd` | S3 날짜 경로 형식 |
| `projection.day.interval` | `1` | 파티션 간격 |
| `projection.day.interval.unit` | `DAYS` | 간격 단위: 일 |
| `storage.location.template` | S3 리전 경로 + `${day}/` | 날짜별 실제 조회 경로 |

### LOCATION과 storage.location.template

| 구분 | 정의 |
| --- | --- |
| `LOCATION` | 외부 테이블의 기본 S3 위치 |
| `storage.location.template` | 파티션 값을 치환하여 실제 스캔할 S3 위치 결정 |

```text
LOCATION                 : s3://BUCKET/AWSLogs/ACCOUNT_ID/elasticloadbalancing/ap-northeast-2/
storage.location.template: s3://BUCKET/AWSLogs/ACCOUNT_ID/elasticloadbalancing/ap-northeast-2/${day}/
```

`day = '2026/12/09'` 조건을 사용하면 `${day}`는 `2026/12/09`로 치환된다.

```text
s3://BUCKET/AWSLogs/ACCOUNT_ID/elasticloadbalancing/ap-northeast-2/2026/12/09/
```

## 운영 및 주의 사항

| 항목 | 기준 |
| --- | --- |
| 날짜 조건 | 모든 대용량 조회에 `WHERE day` 조건 적용 |
| 조회 범위 초과 | 설정된 `projection.day.range` 밖의 날짜는 결과가 반환되지 않음 |
| 파티션 관리 | 수동 파티션 등록 불필요 |
| 비용 | 동일 기간의 GZIP 원본 로그에서 컬럼 또는 ALB 필터만 제한해도 스캔량은 줄지 않음 |
| 로그 구분 | `day`는 로그 전달 일자이며 `request_creation_time`은 실제 요청 시각 |
| 접근 권한 | Athena 실행, Glue 테이블 생성·조회, S3 원본 읽기 및 결과 저장 권한 필요 |
| 운영 영향 | 테이블 생성은 메타데이터 등록이며 원본 S3 로그 및 ALB 설정을 변경하지 않음 |
| 로그 형식 | 컬럼과 정규표현식의 순서를 함께 유지. 신규 로그 필드가 필요한 경우 스키마와 정규표현식을 함께 검토 |
| 스키마 범위 | 기존 생성 SQL의 38개 로그 컬럼 및 `day` 파티션을 유지. 이후 추가된 원본 로그 필드는 별도로 정의하지 않음 |
| 민감정보 | 원본 URL에 식별자 또는 Query String이 포함될 수 있으므로 조회 결과 접근 및 반출을 제한 |

### 기존 테이블의 조회 가능 기간 변경

```sql
ALTER TABLE DB.TABLE_NAME
SET TBLPROPERTIES (
    'projection.day.range' = '2026/11/01,NOW'
);
```

`DB`, `TABLE_NAME`을 실제 테이블 정보로 변경한다. 기존 테이블을 재생성할 필요는 없다.

## 참고 문서

| 문서 | 링크 |
| --- | --- |
| Athena ALB 테이블 생성 및 Partition Projection | [AWS 공식 문서](https://docs.aws.amazon.com/athena/latest/ug/create-alb-access-logs-table-partition-projection.html) |
| ALB Access Log 필드 정의 | [AWS 공식 문서](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-access-logs.html) |
