<h2>Branch Convention</h2>
<pre><code class="language-bash">&lt;타입&gt;/&lt;Jira Ticket ID&gt; # ex. feat/JE-7
</code></pre>

타입 | 설명
-- | --
dev | 최종 개발 버전만이 존재하는 디폴트 브랜치
feat | 신규 기능 개발 브랜치
fix | 버그 수정
chore | 설정/문서 등 개발 환경 작업
test | 테스트 코드 작성/변경
refactor | 코드 리팩토링

## PR Convention

`.github/PULL_REQUEST_TEMPLATE.md`

- PR title format : `[작업 타입]:[Jira Ticket ID] 작업 내용 요약`

```markdown
## 📌 작업 개요
<!-- 어떤 기능/버그를 작업했는지 간단히 설명해주세요 -->
- 

## ✨ 기타 참고 사항
<!-- 리뷰어가 참고해야 할 사항이나, 보완 예정인 내용이 있다면 작성해주세요 -->
- 
```

<h2>Commit Convention</h2>
<ul>
<li>제목 글자 수 제한 : 50자 이내</li>
<li>본문 글자 수 제한 : 72자마다 줄바꿈</li>
</ul>
<pre><code class="language-java">&lt;타입&gt;: &lt;Jira ticket ID&gt; &lt;커밋 작업 내역 요약&gt;

&lt;커밋 작업 내역 상세&gt;

ex) feat: JE-4 로그인 기능 구현
</code></pre>
<h3>Commit Type</h3>

type | 설명
-- | --
feat | 기능 추가(코드 수정으로 인해 기능이 달라지는 경우 사용)
fix | 버그 수정
docs | 문서 작업(README 변경 등)
chore | 빌드 스크립트 변경 등 개발 환경 작업(코드 추가, 변경 외)
refactor | 코드 리팩토링
style | 코드 스타일 수정
test | 테스트 코드 작성/변경

## Code Convention

### 공통

- 파일 마지막줄 개행문자 포함
- 클래스/메서드 시작 후, return문 전에 개행

### 변수명, 클래스명

- repository save 결과 받을 때, saved + 엔티티 ex) savedUser
- repository 복수 건 조회 시, s 붙여서 받기 ex) users
- 전체조회 결과 받을 때는 all + 엔티티 ex) allUser

### 메서드 네이밍 컨벤션

- 컨트롤러, 서비스
    - 생성할 때 : create
    - 조회할 때 : 컨트롤러에서는 get, 서비스는 find
    - 단건 조회 : get + 목적어 + by + 필드
    - 여러건 조회 : get + 목적어s + by + 필드
    - 전체 조회 : getAll + 목적어
    - 수정할 때 : update
    - 삭제할 때 : delete
    - 엔티티 변경감지 관련 메소드는 set 말고 행위 명시, ex) updateName(String name)

### 정적 팩토리 메서드

- 메서드 내부 :
    - 단순 Entity 생성 메서드(of, from) 경우 Builder를 이용해 생성한다.
    - Request/Response 경우 new를 이용해 생성한다.
    - 네이밍 :
        - 파라미터 1개 : from파라미터()
        - 파라미터 2개 이상 : of()
        - from(), of() 모두 오버로드

```java
**// 정적 팩토리 메서드 선언법

/* Entity */
@Builder(private)
	private Auth(Provider provider, AuthStatus status, Member member) {
		this.provider = provider;
		this.status = status;
		this.member = member;
	}

	public static Auth of(Provider provider, AuthStatus status, Member member) {
		return Auth.builder()
			.provider(provider)
			.status(status)
			.member(member)
			.build();
	}
	
/* Rquest/Response Dto */**
public record QuestionPostDetailResponse(
	Long questionPostId,
	String title,
	String content,
	List<String> imageUrls,
	int reward,
	String targetJobGroup,
	MemberInfo memberInfo
) {
	public static QuestionPostDetailResponse of(
		Long questionPostId,
		String title,
		String content,
		List<String> imageUrls,
		int reward,
		String targetJobGroup,
		Long memberId,
		String nickname,
		String memberJobGroup
	) {
		return new QuestionPostDetailResponse(
			questionPostId,
			title,
			content,
			imageUrls,
			reward,
			targetJobGroup,
			MemberInfo.of(memberId, nickname, memberJobGroup)
		);
	}
}
```

### DTO

- 컨트롤러 ↔ 서비스 계층 데이터 전달 시 사용
    - Record 클래스
    - 네이밍 → 동사 + 목적어 + request or response, ex) CreateMemberRequest
- Request, Response 패키지 나누기

```java
@Service
@Transactional
public class OrderService{
	public **SaveOrderResponse** order(**SaveOrderRequest** request){
		
	}
}
```

## 예외처리 방식

### BaseException

```java
package com.ixi_U.common.exception;

import org.springframework.http.HttpStatus;

public interface BaseException {

    String getExceptionName();
    HttpStatus getHttpStatus();
    String getMessage();
}
```

### GeneralException

```java
package com.ixi_U.common.exception;

import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;

@RequiredArgsConstructor
public class GeneralException extends RuntimeException {

    private final BaseException exception;

    public String getExceptionName() {

        return exception.getExceptionName();
    }

    public HttpStatus getHttpStatus() {

        return exception.getHttpStatus();
    }

    public String getMessage() {

        return exception.getMessage();
    }
}
```

### 도메인 예외 예시 - UserException

```java
package com.ixi_U.user.exception;

import com.ixi_U.common.exception.BaseException;
import lombok.Getter;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;

@Getter
@RequiredArgsConstructor
public enum UserException implements BaseException {

    USER_NOT_FOUND(HttpStatus.NOT_FOUND, "사용자를 찾을 수 없습니다.");

	    private final HttpStatus httpStatus;
	    private final String message;
	
	    @Override
	    public String getExceptionName() {
	
	        return this.name();
	    }
}
```

### 커스텀 예외 사용

```java
User user = userRepository.findById(userId)
	.orElseThrow(new GeneralException(UserException.USER_NOT_FOUND));
```

### ExceptionResponse

```java
package com.ixi_U.common.exception;

/**
 * 공통 예외 응답 DTO
 * @param name 발생한 예외 ENUM의 이름(ex. USER_NOT_FOUND)
 * @param message 발생한 예외 메시지
 */
public record ExceptionResponse(String name, String message) {

}
```

### 예외 핸들링

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(GeneralException.class)
    public ResponseEntity<ExceptionResponse> handleGeneralException(GeneralException e) {

        return ResponseEntity.status(e.getHttpStatus())
                .body(new ExceptionResponse(e.getExceptionName(), e.getMessage()));
    }
}

```

## 테스트 코드

```java
src
 └── test
     └── java
         └── com.example.user.service
             └── UserServiceTest.java
```

- 테스트 폴더 구조는 프로덕션 코드 구조와 동일하게 맞추기

```java
class UserServiceTest {

    @Nested
    class WhenUserExists {

        @Test
        void shouldReturnUser() { ... }
    }

    @Nested
    class WhenUserDoesNotExist {

        @Test
        void shouldThrowException() { ... }
    }
}
```

- `@Nested` 어노테이션 적극 활용하여 메서드마다 해피 케이스/예외 케이스 묶을 것 → 관리 용이

```java
@Test
void givenValidUserId_whenFindById_thenReturnsUser() {

    // given
    User user = new User("alice", "alice@example.com");
    userRepository.save(user);

    // when
    User result = userService.findById(user.getId());

    // then
    assertThat(result.getName()).isEqualTo("alice");
}
```

- 테스트 구조 컨벤션은 BDD 스타일로 작성