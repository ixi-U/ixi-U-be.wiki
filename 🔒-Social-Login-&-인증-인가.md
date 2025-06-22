# 소셜 로그인 (OAuth2 + Spring Security)

## 1. Spring Security + OAuth2를 활용해 카카오 소셜 로그인을 개발할 때의 이점

(1) 표준화된 인증/인가 처리

- **OAuth2 프로토콜 기반**으로 카카오 로그인을 구현하므로 보안성과 호환성이 검증됨.
- 다양한 소셜 로그인(Kakao, Google, Naver 등)과 구조적으로 유사하게 확장 가능.

(2) Spring Security의 강력한 인증/인가 체계 연동

- SecurityContextHolder와 인증 토큰(Authentication) 구조를 활용해 로그인 이후 권한 기반 인가 처리가 쉬움.
- 권한(ROLE_USER, ROLE_ADMIN)을 기반으로 접근 제어, 필터 처리, 예외 처리 등 **보안 전반을 통합 관리** 가능.

(3) 간편한 OAuth2 연동

- spring-boot-starter-oauth2-client 의존성만으로 카카오 로그인 연동 가능.
- application.yml에 클라이언트 정보만 설정하면 자동으로 OAuth2LoginAuthenticationFilter 가 등록되어 로그인 흐름 처리.

(4) JWT 등 인증 토큰 기반 보안 아키텍처와 쉽게 통합

- OAuth2 로그인 이후 JWT 토큰(access/refresh)을 발급하여 **쿠키 또는 헤더 기반 인증 처리** 가능.
- Stateless 인증 구조로 확장 가능 (ex. SPA 프론트엔드와 연동에 최적화).

(5) CustomUserService, SuccessHandler 등 커스터마이징 유연

- OAuth2UserService를 상속하여 **신규 유저 DB 저장, 추가 정보 요청(이메일 등)** 등의 후처리 구현 가능.
- 로그인 성공 시 AuthenticationSuccessHandler를 사용해 토큰 발급 및 리다이렉션 제어 가능.

(6) 보안 취약점 자동 방지 기능

- CSRF, 세션 하이재킹, 인증 우회 등의 공격에 대해 Spring Security가 기본적으로 방어 로직 제공.
- OAuth2 인증 흐름 내에서 인가 코드 재사용, 리디렉션 URL 위조 등에 대한 기본 검증 수행.

(7) 테스트 및 유지보수 편의성

- Spring 기반으로 유닛/통합 테스트 작성이 용이.
- 인증/인가 모듈 분리로 유지보수가 간편하고, 타 소셜 로그인도 쉽게 추가 가능.

(8) OAuth2 인증 정보 자동 관리

- Spring Security가 인증 상태, 로그인 세션(혹은 JWT), 유저 정보 등을 관리해줘 개발자가 직접 다루지 않아도 됨.

<br>

## 2. 구현 과정

1. 카카오 developer 어플리케이션 생성

https://developers.kakao.com/console/app

1-1. 가져올 정보들 (yml 설정 값)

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

<br>

**(1) kakao client id**

내 애플리케이션 > 앱 설정 > 앱 키

![Image](https://github.com/user-attachments/assets/11a7a9d2-e56d-49a9-819e-83b95e913a5e)

REST API 키 → kakao client id

<br>

**(2) scope**

내 애플리케이션 > 제품 설정 > 카카오 로그인 > 동의항목

카카오로부터 어떤 사용자 정보를 요청할 것인지에 대해 설정할 수 있다.

![Image](https://github.com/user-attachments/assets/ae87884c-2a9e-4a8a-b307-ac5e445f694e)

여기서 동의하지 않은 항목을 .yml에서 받으려고 하면 인증 에러가 뜬다.

<br>

1-2. 카카오 디벨로퍼 설정

(1) 카카오 로그인 활성화

내 애플리케이션 > 제품 설정 > 카카오 로그인

![Image](https://github.com/user-attachments/assets/01a5f035-c0db-4a5b-9b19-8878699772b6)

상태 ON

<br>

(2) Redirect Uri 등록

![Image](https://github.com/user-attachments/assets/dac4a0a3-64ea-412a-a2ad-c165c51e7466)

로컬 localhost8080 → http://localhost:8080/login/oauth2/code/kakao

배포 https://api.ixiu.site/ → https://api.ixiu.site/login/oauth2/code/kakao

(다른 값들은 에러 해결 되나 확인하면서 이것저것 넣어본 것)

---

## Front-end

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

## Back-end

0. build.gradle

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

<br>

1. spring security

![Image](https://github.com/user-attachments/assets/f4671bee-aa3a-4826-9744-e5a8a8d2fd0b)

build.gradle 에 스프링 시큐리티 의존성을 주입하면 OAuth2의 의존성을 같이 가져와 자동으로 위와 같은 화면이 뜬다.

안뜨게 하기 위해 main application의 @SpringBootApplication 어노테이션에 다음과 같이 옵션을 추가해줘야 한다. 

```java
@SpringBootApplication(exclude = {SecurityAutoConfiguration.class})
```
<br>

security config 코드
- Security Option 설정
- JWT 필터
- OAuth2 필터
- 인가 필터

<br>

2. 관련 구현 코드

(1)  카카오로부터 사용자 정보 받아 처리 관련 코드

카카오에서 다음과 같은 정보를 넘겨준다.

1. kakao_id
2. 요청 정보 (닉네임, 프로필 이미지 등)

```java
CustomOAuth2UserService
```

카카오로부터 받은 사용자 정보에대해, 신규 유저/기존 유저를 파악하여 redirect 경로를 달리한다.
- 신규 유저 : /onboarding
- 기존 유저 : /plans

<br>

(2) 로그인 성공 후 사용자 정보 기반으로 토큰 생성 관련 코드

```java
OAuth2SuccessHandler
```

- session 무효화
- jwt 생성 요청 후 쿠키에 토큰 정보 저장

<br>

(3) jwt 토큰 생성 관련 코드

```java
JwtTokenProvider
```

- 사용자 정보를 바탕으로 access, refresh token 생성

<br>

(4) jwt 인증 필터 관련 코드

```java
JwtAuthenticationFilter
```

- 요청 쿠키에 포함된 Access Token 유효성 검증
- Refresh Token 기반 Access Token 재발급
- 인증 정보 설정
- 인증 실패 관련 응답 반환

<br>
<br>

# 소셜 로그인 인증 인가 관련 한계 및 문제 해결

## 1. 소셜 로그인 리다이렉트 주소 동적 처리로 확장성 증가
<h2><strong>📌</strong> 1-1. <strong>개선 배경</strong></h2>
<ul>
<li>기존에는 소셜 로그인(OAuth2) 설정에서 <strong>redirect URI를 하드코딩</strong>하거나 고정된 도메인/서비스 환경에만 의존했음.</li>
<li>이로 인해 다음과 같은 문제가 발생:
<ul>
<li><strong>운영/개발/테스트 환경 전환 시 설정 변경 필요</strong></li>
<li>신규 소셜 로그인 제공자 추가 시 <strong>중복 설정 증가</strong></li>
<li>이후 다른 소셜 로그인 추가 시 추가 설정 필요</li>
</ul>
</li>
</ul>
<h2><strong>🔄</strong> 1-<strong>2. 개선 조치: 동적 Redirect URI 설정</strong></h2>
<h3><strong>🔧 변경 내용</strong></h3>
<pre><code>kakao:
  client-id: ${KAKAO_REST_API_KEY}
  client-name: Kakao
  redirect-uri: &quot;{baseUrl}/login/oauth2/code/{registrationId}&quot;
  authorization-grant-type: authorization_code
  scope: profile_nickname

</code></pre>
<ul>
<li>{baseUrl}: 현재 서비스가 동작하는 환경의 base URL로 자동 대체됨</li>
<li>{registrationId}: kakao, google, naver 등 소셜 로그인 식별자에 따라 동적 지정됨</li>
</ul>
<h2><strong>✅ 1</strong>-3. 주요 확인 포인트</h2>

구성 요소 | 설명
-- | --
🔐 Spring Security OAuth2 | {baseUrl}와 {registrationId}를 자동 치환하여 리디렉션 URI 생성
⚙️ application.yml | 환경변수에 따라 client-id, redirect-uri 등의 값을 유연하게 주입
🌐 Redirect 처리 | 리디렉션 URL을 백엔드가 환경에 맞게 동적으로 생성, 프론트와 충돌 없음

<h2><strong>📎 1-4. 요약 정리</h2>

구분 | 기존 방식 | 개선 방식
-- | -- | --
설정 형태 | 고정된 redirect URI | {baseUrl} + {registrationId}로 구성된 동적 URI
환경 전환 | 설정 수동 변경 필요 | 자동 반영
확장성 | 제한적 (1개 URI) | 무제한 (소셜 서비스마다 구분 가능)
중복 설정 | 다수 필요 | 한 줄로 통합 가능

<h2><strong>✅ 1-5. 결론</h2>

동적 redirect-uri 설정 개선 작업을 통해 인증 시스템의 유연성과 유지보수성이 획기적으로 향상되었으며, 향후 소셜 로그인 제공자 추가 및 환경 변화 대응에 소요되는 개발 리소스를 최소화할 수 있게 되었습니다.


<hr>
<h2><strong>📈</strong> <strong>5. 개선 효과</strong></h2>
<ul>
<li>인가코드 재사용으로 인한 인증 실패 방지</li>
<li>토큰 만료 시 자동 재발급 처리 완비</li>
<li>사용자 경험 개선 (불필요한 재로그인 루프 제거)</li>
<li>인증 흐름 일관성 확보 및 유지보수 용이</li>
</ul>

## 3. 브라우저 토큰 확인 role = null 예외 처리로 인한 로그인 유지 에러 해결
<h2><strong>📌</strong> 1. <strong>문제 배경</strong></h2>
<p>서비스의 인증 과정에서 다음과 같은 이슈가 지속적으로 발생했다:</p>
<ul>
<li>서버를 재시작하면, <strong>브라우저에 유효한 access_token과 role이 있음에도 불구하고</strong> 서버 측에서 role == null로 판단되어 인증 실패.</li>
<li>결과적으로 사용자가 로그인 상태로 유지되어야 함에도, <strong>권한 정보 누락으로 SecurityContext가 설정되지 않아 로그인이 해제됨.</strong></li>
</ul>
<h2><strong>🧨 2. 문제 원인</strong></h2>
<p>기존 코드에서는 access token이 유효하지 않을 경우 refresh token을 이용해 인증을 재시도했으나, 다음과 같은 구조적 결함이 있었다:</p>
<h3><strong>문제 코드 요약</strong></h3>
<pre><code>String roleString = jwtTokenProvider.getRoleFromToken(refreshToken);
if (roleString == null) {
    log.warn(&quot;❗ refresh token에서 role 정보 누락됨: {}&quot;, refreshToken);
    response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
    return;
}

</code></pre>
<ul>
<li>refresh_token은 발급 시점에 사용자 권한 정보를 포함하지 않도록 설계되어 있음 (role 없음).</li>
<li>그럼에도 불구하고 role을 추출하려는 시도를 했고, null이 되어 인증이 중단됨.</li>
<li><strong>결과적으로 유효한 리프레시 토큰이 있어도 사용자 인증이 되지 않음.</strong></li>
</ul>
<h2><strong>✅ 3. 개선 조치</strong></h2>
<p>다음과 같이 인증 흐름을 <strong>access_token 기반으로 우선 처리</strong>하고, refresh token 사용 시에는 <strong>DB 조회를 통해 role을 확보</strong>하는 방식으로 구조를 개선하였다:</p>
<h3><strong>변경된 처리 흐름</strong></h3>
<ol>
<li><strong>access_token</strong>이 유효하면:
<ul>
<li>토큰에서 userId와 role을 직접 추출</li>
<li>SecurityContext에 설정</li>
</ul>
</li>
</ol>
<pre><code>String role = jwtTokenProvider.getRoleFromToken(token);
if (role == null) {
    log.error(&quot;❌ JWT에서 role을 추출하지 못했습니다. token: {}&quot;, token);
    response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
    return;
}

</code></pre>
<ol>
<li><strong>refresh_token</strong>이 유효하고 DB에 저장된 값과 일치할 경우:
<ul>
<li>DB에서 UserRole을 조회 (user.getUserRole())</li>
<li>새 access_token을 생성하고 쿠키에 저장</li>
<li>SecurityContext에 권한 설정</li>
</ul>
</li>
</ol>
<pre><code>User user = userRepository.findById(userId).orElse(null);
UserRole role = user.getUserRole();
String newAccessToken = jwtTokenProvider.generateAccessToken(userId, role);

</code></pre>
<h2><strong>📈 4. 개선 효과</strong></h2>
<ul>
<li>🔐 <strong>권한 정보 누락 문제 해결</strong>: refresh token에서 role을 추출하지 않도록 변경하면서 NullPointerException 및 인증 실패 방지</li>
<li>🔄 <strong>재로그인 없는 인증 유지 가능</strong>: 서버 재시작 후에도 브라우저의 토큰이 유효하면 정상 로그인 유지됨</li>
<li>🚫 <strong>예외 처리 개선</strong>: role 추출 실패 시 응답 차단 → 명확한 상태 코드 반환 및 로그 확인 가능</li>
</ul>
<h2><strong>✅ 5. 결론</strong></h2>
<p>이번 개선을 통해 <strong>JWT 인증 로직의 안정성과 예외 대응력을 높였으며</strong>, 특히 refresh token 인증 경로에서의 설계 미스를 제거함으로써 사용자 경험과 보안 모두를 강화.</p>
<!-- notionvc: 5e53c8d5-da47-4f34-b4df-809e5d273439 -->