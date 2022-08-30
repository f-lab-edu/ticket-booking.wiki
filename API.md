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