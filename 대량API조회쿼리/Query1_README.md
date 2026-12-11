# ALB Access Log - API Path 정규화 및 호출 통계

## 목적

Amazon Athena에서 ALB Access Log를 조회하고, API 경로에 포함된 동적 식별자(Path Parameter)를 정규화하여 API별 호출 건수를 집계한다. 동일 API의 중복 분류를 줄이고 조회 결과 및 다운로드 파일 용량을 최소화한다.

## 조회 및 집계 기준

| 항목 | 적용 기준 |
| --- | --- |
| 조회 대상 | 지정된 ALB의 Access Log |
| 조회 기간 | 시작일 및 종료일을 포함한 S3 날짜 파티션 범위 |
| HTTP Method | GET, POST |
| HTTP 응답 코드 | 성공 및 실패 응답 모두 포함 |
| URL 추출 | Scheme, Hostname, Port, Query String, Fragment를 제외한 Path 추출 |
| 그룹핑 | 정규화된 API Path 기준 |
| 호출 건수 | 날짜, 시간, Method, Client IP 구분 없이 합산 |
| 출력 컬럼 | `api_path`, `request_count` |
| 정렬 | 호출 건수 내림차순 |

## API Path 정규화 기준

정규화는 `/`로 구분되는 개별 Path Segment에 대해 아래 순서대로 적용한다.

| 적용 순서 | 대상 | 적용 조건 | 치환값 |
| --- | --- | --- | --- |
| 1 | UUID | 16진수 8-4-4-4-12자리 형식, 대소문자 무관 | `:uuid` |
| 2 | 숫자형 식별자 | 숫자로만 구성된 문자열. 단, 400~599 제외 | `:id` |
| 3 | 영문·숫자 혼합 식별자 | 영문을 포함하고 숫자가 3자리 이상 연속된 문자열 | `:id` |
| 4 | 영문·숫자 혼합 난수형 식별자 | 전체 길이 8자 이상, 영문 포함, 숫자 총 3개 이상(연속 여부 무관) | `:id` |

혼합 식별자에는 영문, 숫자, 언더바(`_`), 하이픈(`-`)만 허용한다. 숫자 5~10자리로 구성된 `disp_cat_no`는 숫자형 식별자 규칙에 포함된다.

### 정규화 예외 기준

| 대상 | 처리 기준 | 예시 |
| --- | --- | --- |
| HTTP 오류 코드 범위 | 400~599에 해당하는 3자리 숫자 Segment 유지 | `404`, `501`, `503` |
| 숫자가 적은 혼합 문자열 | 영문·숫자 혼합 문자열에 숫자가 총 2개 이하인 경우 유지 | `43abcnhn`, `yyzz7yjw` |
| 일반 API 경로 | 영문으로만 구성된 문자열 유지 | `getProductList` |
| 버전 정보 | 정규화 조건에 해당하지 않는 버전 문자열 유지 | `v1`, `v2` |
| 기타 | 정규화 조건에 해당하지 않는 Segment 유지 | `abc12` |

## 정규화 예시

### 치환 대상

| 원본 API Path | 정규화 결과 |
| --- | --- |
| `/api/product/1234567890` | `/api/product/:id` |
| `/api/category/12345` | `/api/category/:id` |
| `/api/order/LE1111111111_1111111111` | `/api/order/:id` |
| `/api/order/LO1111111111` | `/api/order/:id` |
| `/api/order/BB1111111` | `/api/order/:id` |
| `/api/order/PP0000000000006` | `/api/order/:id` |
| `/api/order/EE3334444` | `/api/order/:id` |
| `/api/session/B2BBCC2F792BBDDBBBB31` | `/api/session/:id` |
| `/api/session/550e8400-e29b-41d4-a716-446655440000` | `/api/session/:uuid` |
| `/api/order/123456/detail` | `/api/order/:id/detail` |
| `/api/member?memberId=12345` | `/api/member` |

### 치환 제외 대상

| 원본 API Path | 정규화 결과 |
| --- | --- |
| `/api/error/404` | `/api/error/404` |
| `/api/error/501` | `/api/error/501` |
| `/api/error/503` | `/api/error/503` |
| `/api/v1/login` | `/api/v1/login` |
| `/api/getProduct2` | `/api/getProduct2` |
| `/api/searchV2` | `/api/searchV2` |
| `/api/order/43abcnhn` | `/api/order/43abcnhn` |
| `/api/order/yyzz7yjw` | `/api/order/yyzz7yjw` |

## Athena 조회 쿼리

```sql
SELECT
    regexp_replace(
        regexp_replace(
            regexp_replace(
                regexp_replace(
                    url_extract_path(request_url),
                    '(?i)/[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}(?=/|$)',
                    '/:uuid'
                ),
                '/(?![45][0-9]{2}(?=/|$))[0-9]+(?=/|$)',
                '/:id'
            ),
            '/(?=[A-Za-z0-9_-]*[A-Za-z])[A-Za-z0-9_-]*[0-9]{3,}[A-Za-z0-9_-]*(?=/|$)',
            '/:id'
        ),
        '/(?=[A-Za-z0-9_-]{8,}(?:/|$))(?=[A-Za-z0-9_-]*[A-Za-z])(?:[A-Za-z_-]*[0-9]){3}[A-Za-z0-9_-]*(?=/|$)',
        '/:id'
    ) AS api_path,
    COUNT(*) AS request_count
FROM DB.TABLE_NAME
WHERE day BETWEEN '2026/12/05' AND '2026/12/09'
  AND elb LIKE 'app/ALB_NAME/%'
  AND request_verb IN ('GET', 'POST')
GROUP BY 1
ORDER BY 2 DESC;
```

### 입력 변수

| 변수 | 설명 |
| --- | --- |
| `DB` | Athena Database 이름 |
| `TABLE_NAME` | ALB Access Log 테이블 이름 |
| `2026/12/05` | 조회 시작일(예시) |
| `2026/12/09` | 조회 종료일(예시) |
| `ALB_NAME` | 실제 ALB 이름. `app/` 및 `/%`는 유지 |

### 출력 결과 예시

| api_path | request_count |
| --- | ---: |
| `/api/product/:id` | 5200000 |
| `/api/category/:id` | 3500000 |
| `/api/session/:id` | 2100000 |
| `/api/order/:id` | 1200000 |
| `/api/v1/login` | 850000 |

## 주의 사항

| 항목 | 내용 |
| --- | --- |
| 정규화 정확성 | 실제 API 명세가 아닌 정규표현식 기반 추정 방식으로, 고정 경로도 동적 식별자로 오인될 수 있다. |
| 고정 경로 오인 | `SALE2026`, `v2026` 등은 정규화 조건에 해당하므로 치환될 수 있다. |
| 오류 코드 예외 | 400~599에 해당하는 실제 상품번호나 기타 식별자도 치환되지 않는다. |
| 호출 건수 | 동일 조회 조건에서 정규화 전후 전체 호출 건수의 합계는 유지된다. |
| 스캔 비용 | 동일 날짜 파티션을 조회하면 원본 GZIP 로그 스캔 용량은 감소하지 않는다. |
| 출력 용량 | 고유 API 경로 수가 감소함에 따라 출력 행 수 및 파일 용량이 줄어들 수 있다. |
| 상세 사고 조사 | 정규화 결과만으로 개별 식별자 및 호출 이력을 복원할 수 없으므로 원본 로그를 별도로 확인한다. |
| 기준 검증 | 최종 정규화 기준은 개발팀의 API 명세를 통해 확인한다. |
| 실행 검증 | 고객사 Athena 환경에서 이 개선 쿼리의 실행 여부는 확인되지 않았다. |
