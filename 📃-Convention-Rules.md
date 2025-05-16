<h2>Commit</h2>
<pre><code class="language-bash">&lt;type&gt; : &lt;subject&gt;(#issue number)    // 제목 행: 50자 이내 (최대 72자)
                                     // 제목과 본문 사이 빈 행
&lt;body&gt;                               // 본문: 72자마다 줄바꿈
</code></pre>
<h3>Commit Type</h3>

type | 설명
-- | --
feat | 기능 추가(코드 수정으로 인해 기능이 달라지는 경우 사용)
fix | 버그 수정
docs | 문서 작업(README 변경 등)
test | 테스트 코드 작성/변경
chore | 빌드 스크립트 변경 등 개발 환경 작업(코드 추가, 변경 외)


<h2>패키지 - 도메인 중심 구조</h2>
<pre><code class="language-bash">com.example.project
├── user
│   ├── controller
│   ├── service
│   ├── repository
│   ├── domain
│   ├── dto
├── product
│   ├── controller
│   ├── service
│   ├── repository
│   ├── domain
│   ├── dto
├── common
│   ├── config
│   ├── exception
│   └── util
└── Application.java
</code></pre>
<ul>
<li>기능/도메인 단위로 코드 응집 → 모듈화 및 유지보수 관리</li>
<li>신규 기능이 한 디렉토리에 모여있어 테스트 및 배포 단위로도 용이</li>
</ul>
<h2>코드</h2>
<h3>공통</h3>
<ul>
<li>탭 대신 공백 4줄 사용</li>
<li><code>boolean</code> 을 반환하는 메서드들은 조건에 부합하지 않을 경우 <code>true</code> 를 반환토록 작성 → <code>isInValid()</code></li>
<li><code>return</code> 문 바로 윗 줄은 빈 줄로</li>
<li>검증은 일괄적으로 <code>@Valid</code> 이용</li>
<li>한 메서드는 하나의 작업만 실행하게 설계</li>
</ul>
<h3>DTO Naming Rule</h3>
<ul>
<li>prefix : 도메인(<code>user</code> , <code>post</code>)</li>
<li>infix : 용도(<code>Login</code> , <code>Join</code>)</li>
<li>postfix : <code>Request</code> , <code>Response</code></li>
</ul>
<h3>예외 처리</h3>
<pre><code class="language-java">public interface BaseException {
	HttpStatus getStatus();
	String getMessage();
}

// 도메인별 예외 예시
@Getter
@RequiredArgsConstructor
public enum LoginException implements BaseException {

    LOGIN_FAIL(HttpStatuss.BAD_REQUEST, &quot;로그인 과정중 에러 발생, 재로그인 필요&quot;),
    INVALID_JWT(HttpStatus.BAD_REQUEST, &quot;유효하지 않은 JWT&quot;);

    private final HttpStatus status;
    private final String message;
}
</code></pre>
<ul>
<li>예외 정보는 도메인별로 ENUM으로 구분하여 관리한다.</li>
<li>모든 예외 ENUM은 <code>BaseException</code> 을 구현한다. → 공통된 포맷을 준수한다.</li>
</ul>
<!-- notionvc: 99037475-18cc-488a-932c-ee833a78daca -->