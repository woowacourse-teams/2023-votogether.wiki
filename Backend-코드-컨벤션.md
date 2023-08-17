### 도메인 용어

- `Member` : 회원
- `Category`: 카테고리
- `Post` : 게시글
- `PostOption` : 선택지
- `Comment` : 댓글
- `Vote` : 투표
- `Report` : 신고

### 패키지

```java
memeber
ㄴ controller
ㄴ dto
ㄴ exception
ㄴ entity
ㄴ service
ㄴ repository
```

- 패키지는 도메인 별로 구분한다.

### var

- `var` 는 사용하지 않는다.

### final

- `final` 는 파라미터, 클래스변수, 인스턴스변수, 지역변수에 붙인다.
- 테스트 코드에는 `final` 를 붙이지 않는다.

### 테스트코드

```java
@Nested
@DisplayName("회원가입 요청 시 ")
class SignUp {

    @Test
    @DisplayName("올바른 요청이라면 회원가입이 성공한다.")
    void signUp() {
        // given
        Long id = 1

        // when

        // then
    }

    @Test
    @DisplayName("잘못된 요청이라면 회원가입이 실패한다.")
    void signUpfail() {
        // given

        // when, then
    }

}

```

- 테스트코드에는 `private` , `final`을 붙이지 않는다.
- 주석으로 given, when, then을 명시해준다.
- when, then이 같이 있는 경우 //when, then 으로 명시한다.
- 테스트코드의 어노테이션 순서는 `@Test`, `@DisplayName` 순으로 한다.
- `@DisplayName` 는 완성형 문장으로 작성한다.  (`@Nested` 제외)
- 메서드 이름은 `CamelCase`를 사용한다.

### 개행

`Formatter`는 우테코 포맷터를 사용한다.

```java
public class example {
    // 개행
    private final String hello;

    public static void main(String[] args) {
        ...
    }
    // 개행
}
```

- 클래스 블럭 앞 뒤로는 개행을 한다.

```java
void test(
    final int number1,
    final int number2,
    final int number3
) {
    ...
}

```

- 파라미터가 3개 이상이면 개행을 한다.

### 어노테이션

```java
@Tag(name = "회원", description = "회원 API")
@RequiredArgsConstructor
@RequestMapping("/members")
@RestController
public class MemberController {
    ...
}
```

- 클래스 계층 어노테이션

```java
@PostMapping("/posts/{postId}/options/{optionId}")
public ResponseEntity<Void> vote(
    @PathVariable final Long postId,
    @PathVariable("optionId") final Long postOptionId,
    @Auth final Member member
) {
    voteService.vote(member, postId, postOptionId);
    return ResponseEntity.status(HttpStatus.CREATED).build();
}
```

- `@Auth` 는 파라미터를 마지막에 둔다.

### Swagger

```java
@Operation(summary = "카카오 로그인 하기", description = "카카오 계정으로 로그인을 한다.")
@ApiResponses({
    @ApiResponse(responseCode = "200", description = "카카오 로그인 성공"),
    @ApiResponse(responseCode = "400", description = "올바르지 않은 요청"),
    @ApiResponse(responseCode = "401", description = "올바르지 않은 인증코드")
})
```

- `description` 에는 완성형문장보다 보다 간단하게 기술한다.