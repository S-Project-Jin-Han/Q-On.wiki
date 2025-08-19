<html>
<head>

</head>
<body>
<p class="p3"><span class="s3"><hr></span></p>
<p class="p3"><span class="s3"><h1><b>📑 API 응답 규약</b></h1></span></p>

구분 | 형태 | 필드 | 설명 | 예시
-- | -- | -- | -- | --
성공 응답 | JSON | success: true | 항상 true | { "success": true, "data": {...}, "message": "성공" }
  |   | data | 실제 응답 데이터 | { id: 1, name: "Alice" }
  |   | message? | 선택적 안내 메시지 (토스트 등) | "프로필 목록 조회 성공"
  |   | meta? | 페이징·추가정보 | { page: 1, size: 20, total: 150 }
실패 응답 | JSON | success: false | 항상 false | { "success": false, "error": {...} }
  |   | error.code | 기계 가독성 코드 | "BAD_REQUEST", "UNAUTHORIZED"
  |   | error.message | 사용자/로그용 메시지 | "잘못된 요청입니다."
  |   | error.details? | 추가 디버그 정보 | { field: "email", issue: "invalid" }
HTTP 코드 매핑 | 상태코드 | 200 OK | supaResponse.ok() | 성공 응답
  |   | 201 Created | supaResponse.created() | 리소스 생성 성공
  |   | 204 No Content | supaResponse.noContent() | 바디 없음
  |   | 400 Bad Request | supaResponse.badRequest() | 파라미터/검증 실패
  |   | 401 Unauthorized | supaResponse.unauthorized() | 인증 실패
  |   | 403 Forbidden | supaResponse.forbidden() | 권한 없음
  |   | 404 Not Found | supaResponse.notFound() | 대상 없음
  |   | 429 Too Many Requests | supaResponse.rateLimited() | 레이트 제한
  |   | 500 Internal Server Error | supaResponse.error() | 서버 내부 오류
페이징 규약 | 요청 | ?page=number&size=number | 기본 page=1, size=50, size ≤ 200 | /api/home?page=2&size=20
  | 응답 | meta.page, meta.size, meta.total? | 페이징 정보 포함 | "meta": { "page":2,"size":20,"total":150 }
프론트 소비 패턴 | 타입 | ApiResponse<T> | SuccessApiResponse<T> \| FailureApiResponse | const json: ApiResponse<User> = await res.json();
  | 사용 | if (json.success) | 성공/실패 분기 | setUser(json.data) or toast.error(json.error.message)

</body>
</html>