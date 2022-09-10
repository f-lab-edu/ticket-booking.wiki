## OAuth
### Features
- resource request
  - Third party Resource Server에 사용자 정보 요청 -> 사용자 검증
  - 클라이언트로부터 받은 OAuth Access_Token 사용
  - OAuth 토큰 정보는 사용자 정보를 받은 후 폐기
  - 이후 로그인시 서버 자체에서 생성한 JWT 사용

### Endpoint
- `api/v1/oauth/kakao [GET]`
  - `Header`
    ```json
    {
	"Authorization": "Bearer" + $access_token
	"Content-Type": "application/json"
	"Accept": "application/json"
    }
    ```
  - `Parameter`
    ```jsx
    없음
    ```
  - `Response Body`
    ```json
    {
        "data": {
            "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpYXQ..."
        }
    }
    ```
- `api/v1/oauth/google [GET]`
  - `Header`
    ```json
    {
	"Authorization": "Bearer" + $access_token
	"Content-Type": "application/json"
	"Accept": "application/json"
    }
    ```
  - `Parameter`
    ```jsx
    없음
    ```
  - `Response Body`
    ```json
    {
        "data": {
            "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpYXQ..."
        }
    }
    ```
## Auth
### Features
- create, recreate JWT
  - 서버 자체 JWT 생성
  - 서버 자체에서 생성한 JWT 만료시, 재발급
  - 토큰 유효 여부 validation
- OAuth 토큰 유효성 검사
  - 로직 자체는 Third party Autorization Server에서 진행하며, ticket-booking 서버는 검증 요청만 한다
- Refreshing access_token
  - 유효한 refresh_token을 이용하여 새로운 access_token을 발급받는다
- logout
  - 사용자의 is_out 상태 변경
  - 로그아웃시 받은 access_token은 blacklist 등록
  - 로그아웃된 사용자는 이후 사용시 재로그인 필요


### Endpoint
- `api/v1/auth/verification [GET]`
  - `Header`
    ```json
    {
	"Authorization": "Bearer" + $access_token
	"Content-Type": "application/json"
	"Accept": "application/json"
    }
    ```
  - `Parameter`
    ```jsx
    없음
    ```
  - `Response Body`
    ```json
    {
        "data": {
            "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpYXQ..."
        }
    }
    ```
- `api/v1/auth/refresh [GET]`
  - `Header`
    ```json
    {
	"Authorization": "Bearer" + $refresh_token
	"Content-Type": "application/json"
	"Accept": "application/json"
    }
    ```
  - `Parameter`
    ```jsx
    없음
    ```
  - `Response Body`
    ```json
    {
        "data": {
            "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpYXQ..."
        }
    }
    ```
- `api/v1/auth/logout [POST]`
  - `Header`
    ```json
    {
	"Authorization": "Bearer" + $access_token
	"Content-Type": "application/json"
	"Accept": "application/json"
    }
    ```
  - `Parameter`
    ```jsx
    없음
    ```
  - `Response Body`
    ```json
    {
        "data": {
            "blacklist_token" : "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpYXQ..."
            "expired_at": "Thu, 03 Jun 2021 18:07:13 GMT"
        }
    }
    ```
