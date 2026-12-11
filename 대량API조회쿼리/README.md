/*
 * ALB Access Log - API Path 정규화 및 호출 통계
 *
 * 1. 조회 기준
 *    - 지정된 ALB의 Access Log를 대상으로 조회
 *    - 지정된 시작일 및 종료일 범위 내 데이터 조회
 *    - HTTP Method는 GET, POST만 포함
 *    - 응답 코드에 관계없이 전체 호출 건수 집계
 *
 * 2. URL 추출 기준
 *    - Scheme, Hostname, Port, Query String, Fragment 제외
 *    - URL의 Path 영역만 추출
 *
 * 3. API Path 정규화 기준
 *    - Path Segment 단위로 동적 식별자(Path Parameter) 치환
 *    - UUID 형식의 문자열은 :uuid로 치환
 *    - 숫자로만 구성된 문자열은 :id로 치환
 *      (상품번호, 카테고리번호, 회원번호 등)
 *    - 영문과 연속된 숫자 3자리 이상이 포함된 문자열은
 *      :id로 치환
 *    - 전체 길이가 8자리 이상이며 영문과 숫자가 혼합되고,
 *      숫자가 총 3개 이상 포함된 문자열은 :id로 치환
 *      (숫자의 연속 여부와 무관)
 *    - 혼합 문자열에 포함된 언더바(_) 및 하이픈(-) 허용
 *
 * 4. 정규화 예외 기준
 *    - HTTP 오류 코드 범위(400~599)는 원본 유지
 *    - 영문과 숫자가 혼합된 문자열 중 숫자가 총 2개
 *      이하인 경우 원본 유지
 *    - 영문으로만 구성된 일반 API 경로는 원본 유지
 *    - 위 정규화 조건에 해당하지 않는 경로는 원본 유지
 *
 * 5. 그룹핑 및 출력 기준
 *    - 정규화된 API Path 기준으로 그룹핑
 *    - 날짜, 시간, Client IP 구분 없이 합산
 *    - GET, POST 구분 없이 호출 건수 합산
 *    - 출력 컬럼: api_path, request_count
 *    - 전체 호출 건수 기준 내림차순 정렬
 *
 * 6. 정규화 예시
 *    [치환 대상]
 *    /api/product/1234567890       -> /api/product/:id
 *    /api/category/12345          -> /api/category/:id
 *    /api/order/LE1111111111_1111111111
 *                                 -> /api/order/:id
 *    /api/order/LO1111111111      -> /api/order/:id
 *    /api/order/BB1111111         -> /api/order/:id
 *    /api/order/PP0000000000006   -> /api/order/:id
 *    /api/order/EE3334444         -> /api/order/:id
 *    /api/session/B2BBCC2F792BBDDBBBB31
 *                                 -> /api/session/:id
 *
 *    [치환 제외 대상]
 *    /api/error/404               -> /api/error/404
 *    /api/error/501               -> /api/error/501
 *    /api/error/503               -> /api/error/503
 *    /api/v1/login                -> /api/v1/login
 *    /api/getProduct2             -> /api/getProduct2
 *    /api/searchV2                -> /api/searchV2
 *    /api/order/43abcnhn          -> /api/order/43abcnhn
 *    /api/order/yyzz7yjw          -> /api/order/yyzz7yjw
 *
 * 7. 목적
 *    - 동적 식별자로 인한 동일 API의 중복 분류 방지
 *    - API 단위의 호출 통계 산출
 *    - Athena 조회 결과 및 다운로드 파일 용량 최소화
 *
 * 8. 주의 사항
 *    - 실제 API 명세가 아닌 정규표현식 기반의 정규화 방식
 *    - 일부 고정 API 경로가 동적 식별자로 오인될 수 있음
 *    - 400~599에 해당하는 실제 식별자도 치환에서 제외됨
 *    - 정규화 전후 전체 호출 건수는 동일하게 유지
 *    - 결과 파일 용량은 감소하나 원본 로그 스캔 용량은
 *      감소하지 않음
 *    - 정확한 정규화 기준은 개발팀의 API 명세 확인 필요
 */
