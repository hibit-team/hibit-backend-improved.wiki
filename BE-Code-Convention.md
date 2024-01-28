# 일반
- 클래스 선언부와 필드 사이에 **공백** 하나를 추가한다.
- 어노테이션은 **클래스 혹은 메서드와 가장 관련된 것을 선언부**와 가깝게 위치한다.
- 객체 필드와 메소드 파라미터에 `final` 무조건 붙인다.
- 메서드가 **한가지 일**만 담당하도록 구현한다.
- 패키지명은 **단수**로 한다.
- DTO는 매개변수가 3개 이상일 경우 생성한다.
  - DTO 이름은 REST의 CRUD operation과 같게 한다. (Create, Read, Update, Delete)
  - ex) 게시글 등록에 관한 DTO -> `PostCreateRequest` / 게시글 수정에 관한 DTO -> `PostUpdateRequest`
- **getter/setter** 없이 구현한다.
  - 핵심 로직을 구현하는 도메인 객체에 getter/setter를 쓰지 않고 구현한다.
  - 단, DTO는 허용한다. 
- 도메인 객체 - 생성자 선언 순서
  - 기본 생성자
  - 모든 파라미터를 받는 생성자
  - 이후 파라미터가 많은 생성자가 상단에 오도록 선언

# JPA
- 클래스 이름이 MySQL 예약어와 겹치면 매핑되는 테이블 이름은 **복수형**으로 지정한다.
  - ex) Entity Class 이름 = Member -> `@Table(name = "members")`
- 엔티티의 no-args constructor 는 protected 로 지정하고, 최상단에 선언
- `@Column` 어노테이션의 맨 마지막에 nullable 옵션 추가

# 디렉토리 구조
- 도메인형(기능별 패키지 분리) - 기능별 안에 계층별로 구성한다.
  - ex) 회원(Member), 프로필(Profile), 게시글(Post)이라는 기능이 있다면
  - 회원(Member)이라는 패키지 안에 `controller`, `service`, `repository`, `dto`, `exception` 가 있다.

# 예외 처리

- `엔티티` 단위로 예외 클래스를 생성한다. (예외 존재)

# 테스트

## 공통

- 테스트 메서드명은 `한글`로 작성한다.
- (**중요**) given, when, then 주석을 명시적으로 붙인다.
  - 나누기 곤란한 경우에는 given, when & then과 같이 `&`으로 합쳐서 작성한다.

```markdown
// given & when
// when & then
// given & when & then
```

- 예외 케이스에 대한 테스트 메서드 명은 `~하면 예외가 발생한다.` 같이 통일한다.
  - 메서드 명을 작성할 때, 띄어쓰는 경우 `_`으로 구분한다.

```java
@Test
void 회원의_email_형식이_맞지_않으면_예외가_발생한다.(final String email) {
      // given
      String name = "Moon Junyong";
      String nickname = "Moon Junyong";
      private SocialType socialType;

      // when & then
      assertThatThrownBy(() -> new Member(email, nickname, SocialType.GOOGLE))
          .isInstanceOf(InvalidMemberException.class)
          .hasMessage("이메일 형식이 올바르지 않습니다.");
    }
}
```
- 생성 로직에 대한 테스트 명은 `~ 생성한다.`로 통일한다.

```java
@Test
void 회원을_생성한다() {
    //given
    String email = "fancy.junyongmoon@gmail.com";
    String nickname = "Moon Junyong";
    private SocialType socialType;


    // when & then
    assertDoesNotThrow(() -> new Member(email, nickname, SocialType.GOOGLE));
}
```

## 통합 테스트

```java
class PostServiceTest extends IntegrationTestSupport {

    @Autowired
    private PostRepository postRepository;

    @Autowired
    private ProfileRepository profileRepository;

    @Autowired
    private MemberRepository memberRepository;

    @Autowired
    private PostService postService;

    @AfterEach
    void tearDown() {
        postRepository.deleteAllInBatch();
        profileRepository.deleteAllInBatch();
        memberRepository.deleteAllInBatch();
    }

    @DisplayName("게시글을 등록한 페이지를 반환한다.")
    @Test
    void 게시글을_등록한_페이지를_반환한다() {
        // given
        Member 팬시 = 팬시();
        memberRepository.save(팬시);
        Member member = memberRepository.getById(팬시.getId());

        Profile 팬시_프로필 = 팬시_프로필(member);
        profileRepository.save(팬시_프로필);

        // when
        PostCreateRequest request = getPostCreateRequest();
        Long newPostId = postService.save(팬시_프로필.getMember().getId(), request);
        Post savedPost = postRepository.findByMemberId(팬시.getId()).orElse(null);

        // then
        assertThat(newPostId).isNotNull();
        assertAll(
                () -> assertEquals(게시글제목1, savedPost.getTitle()),
                () -> assertEquals(게시글내용1, savedPost.getContent()),
                () -> assertEquals(전시회제목1, savedPost.getExhibition()),
                () -> assertEquals(전시관람인원1, savedPost.getExhibitionAttendance()),
                () -> assertEquals(전시관람희망날짜1, savedPost.getPossibleTime()),
                () -> assertEquals(오픈채팅방Url1, savedPost.getOpenChatUrl()),
                () -> assertEquals(함께하고싶은활동1, savedPost.getTogetherActivity()),
                () -> assertEquals(전시관람인원1, savedPost.getExhibitionAttendance()),
                () -> assertEquals(게시글이미지1, savedPost.getImageName())
        );
    }
    private static PostCreateRequest getPostCreateRequest() {
        PostCreateRequest request = PostCreateRequest.builder()
                .title(게시글제목1)
                .content(게시글내용1)
                .exhibition(전시회제목1)
                .exhibitionAttendance(전시관람인원1)
                .possibleTime(전시관람희망날짜1)
                .openChatUrl(오픈채팅방Url1)
                .togetherActivity(함께하고싶은활동1)
                .imageName(게시글이미지1)
                .postStatus(모집상태1)
                .build();
        return request;
    }
}
```

- `@AfterEach` 어노테이션을 활용한다. -> 테스트 속도와 성능면에서 `deleteAllInBach()`를 하용한다. (테이블의 연관관계를 고려해서, 메서드 순서를 지정해줘야 한다)
- `Classicist` 방식(진짜 객체)으로 테스트한다. -> **상태 검증**을 통한 의존 객체의 구현보다는 **실제 입/출력 값**을 통해 검증하는 테스트