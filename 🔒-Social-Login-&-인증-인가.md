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

<h2>📌 1. 문제 개요 </h2>

- **현상:**
    - 카카오 로그인 시도 후 서버 재시작 후 재접근하면 리디렉션된 URL(/login/oauth2/code/kakao?code=...)을 브라우저에서 새로고침하면, OAuth2AuthenticationException: Invalid credentials 예외 발생.
- **원인 분석:**
    - 카카오의 Authorization Code는 **1회용**이며, 재사용 시 인증 실패.
    - 새로고침 등으로 동일한 인가코드(code)가 다시 백엔드로 전달되어 오류 유발.
    - 세션에 로그인 기록이 저장되어 재 요청시 다시 카카오 서버로 사용한 인가 코드를 재사용하여 오류 발생

<br>

<h2>🛠 2. 조치 내용 및 개선 방법</h2>

<h3>✅ 2-1. 인가 코드 재사용 방지</h3>

- **인가 코드가 포함된 URL**은 최초 1회만 처리되어야 하며, 이후에는 클라이언트 측에서 해당 URL을 **절대로 재요청하거나 새로고침하지 않도록 제어**해야 함.
- 백엔드에서는 onAuthenticationSuccess() 메서드 내에서 request.getSession().invalidate() 호출을 통해 **서버 세션(JSESSIONID)을 제거**함으로써, 이미 처리된 인가 코드가 **재사용되지 않도록 보장**함.

```sql
public void onAuthenticationSuccess(HttpServletRequest request, HttpServletResponse response,
                                        Authentication authentication) throws IOException, ServletException {

        // 세션 무효화
        HttpSession session = request.getSession(false);
        if (session != null) {
            session.invalidate(); // JSESSIONID 제거
        }
        
// ...
```

<h3>✅ 2-2. JWT 기반 인증 흐름 정비** </h3>

- 카카오 로그인 성공 후에는 인가 코드로 사용자 정보를 받아 **JWT 토큰(access, refresh)을 최초 1회 발급**받고,
- 이후 모든 인증은 **세션이 아닌, 클라이언트 쿠키에 저장된 JWT를 기반으로 수행**되도록 구성해야 함.
- Access Token의 만료 시에는 쿠키에 저장된 Refresh Token을 바탕으로 **Access Token을 재발급**하고,
- 재발급 시에는 다시 인가 코드를 요청하거나 세션 인증을 사용할 필요가 없음.

<h3>✅ 2-3. yml 코드 수정</h3>

```java
client-authentication-method: client_secret_post
```

<br>

<h2>🔄 3. 기대하는 인증 흐름 (정상 플로우)</h2>

1. 사용자가 access_token 만료된 상태로 요청
2. 백엔드에서 쿠키 or DB에 있는 refresh_token 검사
3. ✅ refresh_token 유효 → access_token 재발급
4. ❌ refresh_token도 만료 → /oauth2/authorization/kakao 리디렉션

<br>

<h2>🔎 4. 점검 및 리팩토링 대상 클래스</h2>

역할 | 클래스명 | 주요 체크포인트
-- | -- | --
🔐 Access Token 인증 | JwtAuthenticationFilter | 쿠키에서 access_token 파싱 및 유효성 검증만료 시 401 응답
🔁 Refresh Token 재발급 | AuthController | refresh_token 검증 → access_token 재발급 및 쿠키 저장
🧾 Refresh Token 저장 | RefreshTokenService | 토큰 저장/조회, 만료 시간 검증 포함 여부
🛠 JWT 생성/검증 | JwtTokenProvider | Access/Refresh token 생성/검증 로직 구현 여부
✅ 로그인 성공 처리 | OAuth2SuccessHandler | 로그인 후 access/refresh token 생성 및 저장/리디렉션 처리
💻 프론트 재요청 처리 | fetchWithRefresh() 등 | 401 응답 시 refresh 시도 후 실패 시에만 재로그인

<hr>
<br>
<h2>📈 5. 개선 효과</h2>
<ul>
<li>인가코드 재사용으로 인한 인증 실패 방지</li>
<li>토큰 만료 시 자동 재발급 처리 완비</li>
<li>사용자 경험 개선 (불필요한 재로그인 루프 제거)</li>
<li>인증 흐름 일관성 확보 및 유지보수 용이</li>
</ul>

<br>

# 3. 브라우저 토큰 확인 role = null 예외 처리로 인한 로그인 유지 에러 해결</h1>
<h2>📌 1. 문제 배경</h2>
<p>서비스의 인증 과정에서 다음과 같은 이슈가 지속적으로 발생했다:</p>
<ul>
<li>서버를 재시작하면, <strong>브라우저에 유효한 access_token과 role이 있음에도 불구하고</strong> 서버 측에서 role == null로 판단되어 인증 실패.</li>
<li>결과적으로 사용자가 로그인 상태로 유지되어야 함에도, <strong>권한 정보 누락으로 SecurityContext가 설정되지 않아 로그인이 해제됨.</strong></li>
</ul>
<br>
<h2>🧨 2. 문제 원인</h2>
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