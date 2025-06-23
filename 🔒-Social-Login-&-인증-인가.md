# 1. 소셜 로그인 리다이렉트 주소 동적 처리로 확장성 증가
<h2>📌 1-1. 개선 배경</h2>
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
<br>
<h2>🔄 1-2. 개선 조치: 동적 Redirect URI 설정</h2>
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
<br>
<h2>✅ 1-3. 주요 확인 포인트</h2>

구성 요소 | 설명
-- | --
🔐 Spring Security OAuth2 | {baseUrl}와 {registrationId}를 자동 치환하여 리디렉션 URI 생성
⚙️ application.yml | 환경변수에 따라 client-id, redirect-uri 등의 값을 유연하게 주입
🌐 Redirect 처리 | 리디렉션 URL을 백엔드가 환경에 맞게 동적으로 생성, 프론트와 충돌 없음

<br>
<h2>📎 1-4. 요약 정리</h2>

구분 | 기존 방식 | 개선 방식
-- | -- | --
설정 형태 | 고정된 redirect URI | {baseUrl} + {registrationId}로 구성된 동적 URI
환경 전환 | 설정 수동 변경 필요 | 자동 반영
확장성 | 제한적 (1개 URI) | 무제한 (소셜 서비스마다 구분 가능)
중복 설정 | 다수 필요 | 한 줄로 통합 가능

<br>

<h2>✅ 1-5. 결론</h2>

동적 redirect-uri 설정 개선 작업을 통해 인증 시스템의 유연성과 유지보수성이 획기적으로 향상되었으며, 향후 소셜 로그인 제공자 추가 및 환경 변화 대응에 소요되는 개발 리소스를 최소화할 수 있게 되었습니다.

<br>

# 2. 카카오 서버 인가 코드 재사용으로 재로그인시 OAuth2 Invalid Crediential 에러 해결

<h2>⚠️ 1. 문제 개요 </h2>

- **현상:**
    - 카카오 로그인 시도 후 서버 재시작 후 재접근하면 리디렉션된 URL(/login/oauth2/code/kakao?code=...)을 브라우저에서 새로고침하면, OAuth2AuthenticationException: Invalid credentials 예외 발생.
    - 카카오 로그인 후 일정 시간이 지난 후 로그인 재시도 하면 OAuth2 Invalid credentials 에러 발생
- **원인 분석:**
    - Spring Security 는 OAuth2 요청 정보를 HttpSessionOAuth2AuthorizationRequestRepository 를 통해 서버 세션(HttpSession)에 저장하여, 세션이 만료되면 state나 redirect_uri 정보를 찾을 수 없어 발생

<br>

<h2>🛠 2. 조치 내용 및 개선 방법</h2>

<h3>세션 저장소 대신 HttpCookieOAuth2AuthorizationRequestRepository로 변경하여 커스텀 쿠키 기반 저장소 사용</h3>

```java
public class HttpCookieOAuth2AuthorizationRequestRepository
        implements AuthorizationRequestRepository<OAuth2AuthorizationRequest> {

    private static final String COOKIE_NAME = "OAUTH2_AUTH_REQUEST";

    @Override
    public OAuth2AuthorizationRequest loadAuthorizationRequest(HttpServletRequest request) {
        return CookieUtils.getCookie(request, COOKIE_NAME)
                .map(c -> deserialize(c.getValue()))
                .orElse(null);
    }

    @Override
    public void saveAuthorizationRequest(OAuth2AuthorizationRequest authorizationRequest,
                                         HttpServletRequest request, HttpServletResponse response) {
        if (authorizationRequest == null) {
            CookieUtils.deleteCookie(response, COOKIE_NAME);
            return;
        }
        String serialized = serialize(authorizationRequest);
        CookieUtils.addCookie(response, COOKIE_NAME, serialized, 180);
    }

    @Override
    public OAuth2AuthorizationRequest removeAuthorizationRequest(HttpServletRequest request, HttpServletResponse response) {
        return loadAuthorizationRequest(request); // 기본적으로 load + 삭제는 필요 시 별도 구현
    }

    // (serialize/deserialize 및 쿠키 유틸은 생략)
}
```

- OAuth2AuthorizationRequest를 Base64 인코딩하여 쿠키에 저장
- 서버 재시작 또는 세션 만료에도 인증 요청 상태가 유지됨
- redirect_uri, state, client_id 등 OAuth2 흐름이 보존됨

→ Security Config 에 적용

```java
@Bean
public AuthorizationRequestRepository<OAuth2AuthorizationRequest> authorizationRequestRepository() {
    return new HttpCookieOAuth2AuthorizationRequestRepository();
}

.oauth2Login(oauth2 -> oauth2
    .authorizationEndpoint(config -> config
        .authorizationRequestRepository(authorizationRequestRepository()))
)
```

<br>

<h2>🔄 3. 기대 흐름 (정상 플로우)</h2>

1. Spring Security에서 카카오 소셜 로그인 시 OAuth2 요청 정보를 쿠키에 저장
2. 세션 만료 문제나 서버 재시작 이후에도 OAuth2AuthorizationRequest 가 유지되어 invalid_request 어류 방지

<br>

<h2>📈 4. 개선 효과</h2>

쿠키에 저장함으로써, 다음 3가지로 인해 발생하는 Invalid Credential 문제 해결

- 서버 재시작 시 세션 정보 유실
- 일정 시간 후 세션 만료
- 브라우저 새로고침 시 state 정보 mismatch

<br>

# 3. 브라우저 토큰 확인 role = null 예외 처리로 인한 로그인 유지 에러 해결</h1>
<h2>📌 1. 문제 배경</h2>
<p>서비스의 인증 과정에서 다음과 같은 이슈가 지속적으로 발생했다:</p>
<ul>
<li>서버를 재시작하면, <strong>브라우저에 유효한 access_token과 role이 있음에도 불구하고</strong> 서버 측에서 role == null로 판단되어 인증 실패.</li>
<li>결과적으로 사용자가 로그인 상태로 유지되어야 함에도, <strong>권한 정보 누락으로 SecurityContext가 설정되지 않아 로그인이 해제됨.</strong></li>
</ul>
<br>
<h2>⚠️ 2. 문제 원인</h2>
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
<br>
<h2>✅ 3. 개선 조치</h2>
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
<h2>📈 4. 개선 효과</h2>
<ul>
<li>🔐 <strong>권한 정보 누락 문제 해결</strong>: refresh token에서 role을 추출하지 않도록 변경하면서 NullPointerException 및 인증 실패 방지</li>
<li>🔄 <strong>재로그인 없는 인증 유지 가능</strong>: 서버 재시작 후에도 브라우저의 토큰이 유효하면 정상 로그인 유지됨</li>
<li>🚫 <strong>예외 처리 개선</strong>: role 추출 실패 시 응답 차단 → 명확한 상태 코드 반환 및 로그 확인 가능</li>
</ul>
<br>
<h2>✅ 5. 결론</h2>
<p>이번 개선을 통해 <strong>JWT 인증 로직의 안정성과 예외 대응력을 높였으며</strong>, 특히 refresh token 인증 경로에서의 설계 미스를 제거함으로써 사용자 경험과 보안 모두를 강화.</p>
<!-- notionvc: ae44693d-710d-497c-9748-1add10fd3e39 -->