# 소셜 로그인 (OAuth2 + Spring Security) 구현

## Spring Security + OAuth2를 활용해 카카오 소셜 로그인을 개발할 때의 이점

**(1) 표준화된 인증/인가 처리**

- **OAuth2 프로토콜 기반**으로 카카오 로그인을 구현하므로 보안성과 호환성이 검증됨.
- 다양한 소셜 로그인(Kakao, Google, Naver 등)과 구조적으로 유사하게 확장 가능.

**(2) Spring Security의 강력한 인증/인가 체계 연동**

- SecurityContextHolder와 인증 토큰(Authentication) 구조를 활용해 로그인 이후 권한 기반 인가 처리가 쉬움.
- 권한(ROLE_USER, ROLE_ADMIN)을 기반으로 접근 제어, 필터 처리, 예외 처리 등 **보안 전반을 통합 관리** 가능.

**(3) 간편한 OAuth2 연동**

- spring-boot-starter-oauth2-client 의존성만으로 카카오 로그인 연동 가능.
- application.yml에 클라이언트 정보만 설정하면 자동으로 OAuth2LoginAuthenticationFilter 가 등록되어 로그인 흐름 처리.

**(4) JWT 등 인증 토큰 기반 보안 아키텍처와 쉽게 통합**

- OAuth2 로그인 이후 JWT 토큰(access/refresh)을 발급하여 **쿠키 또는 헤더 기반 인증 처리** 가능.
- Stateless 인증 구조로 확장 가능 (ex. SPA 프론트엔드와 연동에 최적화).

**(5) CustomUserService, SuccessHandler 등 커스터마이징 유연**

- OAuth2UserService를 상속하여 **신규 유저 DB 저장, 추가 정보 요청(이메일 등)** 등의 후처리 구현 가능.
- 로그인 성공 시 AuthenticationSuccessHandler를 사용해 토큰 발급 및 리다이렉션 제어 가능.

**(6) 보안 취약점 자동 방지 기능**

- CSRF, 세션 하이재킹, 인증 우회 등의 공격에 대해 Spring Security가 기본적으로 방어 로직 제공.
- OAuth2 인증 흐름 내에서 인가 코드 재사용, 리디렉션 URL 위조 등에 대한 기본 검증 수행.

**(7) 테스트 및 유지보수 편의성**

- Spring 기반으로 유닛/통합 테스트 작성이 용이.
- 인증/인가 모듈 분리로 유지보수가 간편하고, 타 소셜 로그인도 쉽게 추가 가능.

**(8) OAuth2 인증 정보 자동 관리**

- Spring Security가 인증 상태, 로그인 세션(혹은 JWT), 유저 정보 등을 관리해줘 개발자가 직접 다루지 않아도 됨.

---

# 1. 카카오 developer 어플리케이션 생성

https://developers.kakao.com/console/app

## 1-1. 가져올 정보들 (yml 설정 값)

카카오 소셜 로그인 관련하여 build.gradle 및 yml 을 다음과 같이 작성해줘야 한다. (서버)

- OAuth2 사용 O vs. 사용 X
    
    카카오 서버로 부터 사용자 정보를 요청하는 과정
    
    1. 사용자가 카카오 로그인 버튼 클릭
    2. 카카오 인증 서버로 redirect → 사용자 로그인
    3. 로그인 후 인가 코드 수신 (프론트 or 백)
    4. 카카오 서버로 부터 받은 인가코드로 다시 엑세스 토큰(access_token) 요청
        
        전달 받은 인가코드를 가지고, 카카오 인증 서버에 토큰 발급 요청을 보냄
        
    5. 엑세스 토크으로 사용자 정보 조회 : 전달 받은 카카오 토큰을 가지고 카카오 리소스 서버에 유저 정보 요청을 보냄
    6. 백엔드에서 카카오로 부터 받은 사용자 정보 처리
    
    카카오 로그인 및 정보 요청에 대해 위와 같은 과정을 거쳐야 하는데,
    
    OAuth2 클라이언트를 사용하면 2~5의 과정을 OAuth2가 자동으로 해준다.
    

- build.gradle

```sql
// Oauth2
implementation 'org.springframework.boot:spring-boot-starter-oauth2-client'
```

- yml

```sql
spring:
  security:
    oauth2:
      client:
        registration:
          kakao:
            client-id: ${KAKAO_REST_API_KEY}
            client-name: Kakao
            redirect-uri: "{baseUrl}/login/oauth2/code/{registrationId}"
            authorization-grant-type: authorization_code
            scope: profile_nickname

        provider:
          kakao:
            authorization-uri: https://kauth.kakao.com/oauth/authorize
            token-uri: https://kauth.kakao.com/oauth/token
            user-info-uri: https://kapi.kakao.com/v2/user/me
            user-name-attribute: id
```

이 설정값들 중 카카오 디벨로퍼에서 가져와야 하거나 같이 설정해줘야하는 정보들은 다음과 같다.

(1) client-id

(2) scope

### (1) kakao client id

내 애플리케이션 > 앱 설정 > 앱 키

![Image](https://github.com/user-attachments/assets/11a7a9d2-e56d-49a9-819e-83b95e913a5e)

REST API 키 → kakao client id

### (2) scope

내 애플리케이션 > 제품 설정 > 카카오 로그인 > 동의항목

카카오로부터 어떤 사용자 정보를 요청할 것인지에 대해 설정할 수 있다.

![Image](https://github.com/user-attachments/assets/ae87884c-2a9e-4a8a-b307-ac5e445f694e)

여기서 동의하지 않은 항목을 .yml에서 받으려고 하면 인증 에러가 뜬다.

## 1-2. 카카오 디벨로퍼 설정

### (1) 카카오 로그인 활성화

내 애플리케이션 > 제품 설정 > 카카오 로그인

![Image](https://github.com/user-attachments/assets/01a5f035-c0db-4a5b-9b19-8878699772b6)

상태 ON

### (2) Redirect Uri 등록

![Image](https://github.com/user-attachments/assets/dac4a0a3-64ea-412a-a2ad-c165c51e7466)

로컬 localhost8080 → http://localhost:8080/login/oauth2/code/kakao

배포 https://api.ixiu.site/ → https://api.ixiu.site/login/oauth2/code/kakao

(다른 값들은 에러 해결 되나 확인하면서 이것저것 넣어본 것)

---

# Front-end

.env-dev

```
REACT_APP_KAKAO_REST_API_KEY=
REACT_APP_KAKAO_REDIRECT_URI=http://localhost:8080/login/oauth2/code/kakao
REACT_APP_API_BASE=http://localhost:8080
```

.jsx

```jsx
  const handleLogin = () => {
    const kakaoAuthUrl = `${process.env.REACT_APP_API_BASE}/oauth2/authorization/kakao?role=${selectedRole}`;
    window.location.href = kakaoAuthUrl;
```

카카오 소셜 로그인 요청에 대해 구현

`process.env.REACT_APP_API_BASE` : 로컬 주소 / 배포 주소를 동적으로 처리

---

# Back-end

## 0. build.gradle

```java
// Spring Security
implementation 'org.springframework.boot:spring-boot-starter-security'

implementation 'org.springframework.boot:spring-boot-starter-web'

// JWT
implementation 'io.jsonwebtoken:jjwt-api:0.11.5'
runtimeOnly 'io.jsonwebtoken:jjwt-impl:0.11.5'
runtimeOnly('io.jsonwebtoken:jjwt-jackson:0.11.5')

// Oauth2
implementation 'org.springframework.boot:spring-boot-starter-oauth2-client'

```

## 1. spring security

![Image](https://github.com/user-attachments/assets/f4671bee-aa3a-4826-9744-e5a8a8d2fd0b)

build.gradle 에 스프링 시큐리티 의존성을 주입하면 OAuth2의 의존성을 같이 가져와 자동으로 위와 같은 화면이 뜬다.

안뜨게 하기 위해 main application의 @SpringBootApplication 어노테이션에 다음과 같이 옵션을 추가해줘야 한다. 

```java
@SpringBootApplication(exclude = {SecurityAutoConfiguration.class})
```

### security config 코드
- Security Option 설정
- JWT 필터
- OAuth2 필터
- 인가 필터

## 2. 관련 구현 코드

### (1)  카카오로부터 사용자 정보 받아 처리 관련 코드

카카오에서 다음과 같은 정보를 넘겨준다.

1. kakao_id
2. 요청 정보 (닉네임, 프로필 이미지 등)

```java
CustomOAuth2UserService
```

카카오로부터 받은 사용자 정보에대해, 신규 유저/기존 유저를 파악하여 redirect 경로를 달리한다.
- 신규 유저 : /onboarding
- 기존 유저 : /plans

### (2) 로그인 성공 후 사용자 정보 기반으로 토큰 생성 관련 코드

```java
OAuth2SuccessHandler
```

- session 무효화
- jwt 생성 요청 후 쿠키에 토큰 정보 저장

### (3) jwt 토큰 생성 관련 코드

```java
JwtTokenProvider
```

- 사용자 정보를 바탕으로 access, refresh token 생성

### (4) jwt 인증 필터 관련 코드

```java
JwtAuthenticationFilter
```

- 요청 쿠키에 포함된 Access Token 유효성 검증
- Refresh Token 기반 Access Token 재발급
- 인증 정보 설정
- 인증 실패 관련 응답 반환