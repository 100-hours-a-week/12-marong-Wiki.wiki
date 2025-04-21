# REST API 명세서
[KTB 12조-마롱 REST API 명세서](https://docs.google.com/spreadsheets/d/1EpjYg_HjxjtsneDOru40NtU0bh3RcQsfywRV66hDpyE/edit?usp=sharing)
<hr>

<h1>REST API 설계서</h1>

<h2>OAuth 관련 API</h2>
<p>카카오 OAuth 기반 로그인 및 회원가입 플로우를 위한 API이다. 클라이언트는 카카오에서 발급된 Access Token을 통해 인증하고, 서버는 JWT를 발급하여 이후 인증에 사용한다.</p>
<h2>✅ 1. 카카오 로그인 리디렉션 URL 요청</h2>
<ul>
<li><strong>URL</strong>: <code>/api/auth/kakao/redirect-url</code></li>
<li><strong>Method</strong>: <code>GET</code></li>
<li><strong>Description</strong>: 카카오 로그인 인증 페이지로 이동하기 위한 URL을 클라이언트에 전달한다.</li>
</ul>
<h3>🔸 요청 파라미터</h3>
<p>없음</p>
<h3>🔸 응답 예시</h3>
<pre><code class="language-json">{
  &quot;redirectUrl&quot;: &quot;&lt;https://kauth.kakao.com/oauth/authorize?client_id=abc123&amp;redirect_uri=https://marong.app/api/v1/auth/kakao/callback&amp;response_type=code&gt;&quot;
}
</code></pre>
<h3>🔸 상태 코드 및 응답 메시지</h3>

Code | 의미 | 예시 응답
-- | -- | --
200 | URL 발급 성공 | { "redirectUrl": "..." }
500 | 서버 오류 | { "message": "internal_server_error", "data": null }


<h3>🔸 설계 근거</h3>
<p>클라이언트에서 로그인 버튼 클릭 시 카카오 인증 페이지로 이동하기 위한 URL을 제공하기 위함. OAuth 인증 절차를 시작하기 위해 사용자가 카카오 로그인 페이지로 이동해야 하며, 이 URL은 매번 다르게 구성될 수 있기 때문에 유지보수와 확장성 측면에서 서버에서 클라이언트로 전달하는 방식으로 구현함. 클라이언트에서 인증 버튼 클릭 시 사용되며, 백엔드에서 동적으로 생성하여 환경에 따라 유연하게 대응할 수 있도록 함.</p>
<p>서버에서 카카오 개발자 콘솔의 설정값에 따라 인증 URL을 생성해주기 때문에 클라이언트는 별도 설정 없이 해당 URL만 요청하여 사용하면 된다.</p>

<h2>✅ 2. 카카오 로그인 콜백 처리 (토큰 발급)</h2>
<ul>
<li><strong>URL</strong>: <code>/api/auth/kakao/callback</code></li>
<li><strong>Method</strong>: <code>GET</code></li>
<li><strong>Description</strong>: 카카오 로그인 후 인가 코드(code)를 받아 JWT를 발급하고 신규 유저 여부를 판단한다. 이 API는 클라이언트가 카카오 인증을 마친 뒤 최종적으로 호출되며, 내부적으로 AccessToken과 RefreshToken을 생성하여 클라이언트에 전달한다.</li>
</ul>
<h3>🔸 요청 파라미터</h3>

이름 | 타입 | 설명
-- | -- | --
code | string | 카카오에서 전달된 인가 코드


<h3>🔸 설계 근거</h3>
<p>이 API는 카카오 OAuth 인증 플로우의 핵심 단계로, 인가 코드를 전달받아 서버가 카카오로부터 access token을 요청하고 사용자 정보를 가져오는 역할을 한다. 이후 자체 JWT 및 refresh token을 생성하여 클라이언트에 전달한다. 이때 <code>isNewUser</code> 값을 통해 설문조사 페이지로의 분기 처리를 할 수 있다.</p>
<p>이 API는 전통적인 의미의 &quot;로그인 API&quot;이자 동시에 &quot;토큰 발급 API&quot; 역할을 수행한다. 외부 인증(Kakao) 후 내부 인증(JWT)으로 전환하며, 자체 회원가입 없이 소셜 로그인으로 통합된 사용자 경험을 제공한다. Refresh token은 이후 장기 세션 유지를 위해 별도의 API로 재사용된다.</p>

<h2>✅ 3. 로그인 사용자 정보 조회</h2>
<ul>
<li><strong>URL</strong>: <code>/api/auth/me</code></li>
<li><strong>Method</strong>: <code>GET</code></li>
<li><strong>Description</strong>: 현재 로그인된 사용자의 정보를 반환한다.</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 응답 예시</h3>
<pre><code class="language-json">{
  &quot;userId&quot;: &quot;1&quot;,
  &quot;kakaoName&quot;: &quot;홍길동&quot;,
  &quot;profileImage&quot;: &quot;&lt;https://k.kakaocdn.net/dn/profile.jpg&gt;&quot;,
  &quot;nickname&quot;: &quot;상큼한 고래&quot;,
  &quot;hasCompletedSurvey&quot;: false
}
</code></pre>
<h3>🔸 상태 코드 및 응답 메시지</h3>

Code | 의미 | 응답 예시
-- | -- | --
200 | 조회 성공 | { "userId": "...", "kakaoName": "..." }
401 | 토큰 누락 | { "error": "MissingToken", "message": "인증 토큰이 필요합니다." }
403 | 유효하지 않은 토큰 | { "error": "InvalidToken", "message": "토큰이 유효하지 않거나 만료되었습니다." }


<h3>🔸 설계 근거</h3>
<p>클라이언트가 JWT를 통해 서버에 인증 요청을 하면, 서버는 이를 디코드하여 현재 로그인된 사용자의 정보를 반환한다. 이 API는 로그인 후 마이페이지 초기 진입 시 또는 사용자 인증 상태 확인 시 주로 사용된다. 설문조사 진행 여부(<code>hasCompletedSurvey</code>)를 함께 포함하여 UX 흐름 제어에 활용된다.</p>
<p>JWT 기반 인증이 완료된 사용자에 한해 현재 로그인된 유저의 정보를 프론트엔드에 제공함. 설문조사 완료 여부를 함께 반환함으로써 사용자에게 첫 로그인 이후 어떤 화면을 보여줄지 클라이언트에서 결정할 수 있다. 클라이언트는 로그인 후 사용자의 정보(설문조사 여부 포함)를 기반으로 피드 이동 여부를 판단해야 하며, 사용자명을 UI에 노출할 필요가 있으므로 서버에서 별도 요청 API 제공. 토큰이 만료되었거나 유효하지 않으면 refresh 흐름으로 이어질 수 있다.</p>

<h2>✅ 4. 로그아웃</h2>
<ul>
<li><strong>URL</strong>: <code>/api/auth/logout</code></li>
<li><strong>Method</strong>: <code>POST</code></li>
<li><strong>Description</strong>: JWT 로그아웃 처리 (토큰 블랙리스트 등록 또는 클라이언트 삭제) (선택적으로 카카오 연동 해제도 가능)</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 응답 예시</h3>
<pre><code class="language-json">{
  &quot;message&quot;: &quot;Successfully logged out.&quot;
}
</code></pre>
<h3>🔸 상태 코드 및 응답 메시지</h3>

Code | 의미 | 응답 예시
-- | -- | --
200 | 로그아웃 성공 | { "message": "Successfully logged out." }
401 | 토큰 누락 (인증 실패) | { "error": "MissingToken", "message": "인증 토큰이 필요합니다." }
403 | 유효하지 않은 토큰 | { "error": "InvalidToken", "message": "토큰이 유효하지 않거나 만료되었습니다." }


<h3>🔸 설계 근거</h3>
<p>JWT 기반 인증 시스템에서는 클라이언트가 토큰을 보유하고 있는 한 인증 상태가 유지된다. 따라서 로그아웃은 토큰을 클라이언트에서 제거하거나, 서버 측에서 블랙리스트에 등록하는 방식으로 처리한다. (JWT 기반 로그아웃은 클라이언트에서 토큰 삭제로 충분하지만, 추가적으로 보안을 강화하려면 서버에 블랙리스트 등록하거나 refreshToken을 만료 처리할 수 있다.)</p>
<p>카카오 사용자 연동 해제를 위한 Kakao unlink API를 호출할 수 있도록 선택적 옵션으로 제공 가능하다.</p>
<hr>

<h2>사용자 성향 정보 (설문조사) 관련 API</h2>
<p>회원가입 후 최초 로그인 시 또는 사용자가 직접 마이페이지에서 입력/수정할 수 있는 성향 설문 데이터를 저장하거나 조회하는 데 사용. 이 정보는 마니또 매칭, 미션 추천, 선물 추천 등에 사용되는 핵심 데이터.</p>
<h2>✅ 1. 사용자 설문 제출</h2>
<ul>
<li><strong>URL</strong>: <code>/api/survey</code></li>
<li><strong>Method</strong>: <code>POST</code></li>
<li><strong>Description</strong>: 사용자의 MBTI, 취미, 좋아하는 음식, 싫어하는 음식 정보를 저장</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 요청 바디 예시</h3>
<pre><code class="language-json">{
  &quot;mbti&quot;: &quot;ENFP&quot;,
  &quot;hobbies&quot;: [&quot;축구&quot;, &quot;야구&quot;],
  &quot;likedFoods&quot;: [&quot;양꼬치&quot;, &quot;떡볶이&quot;],
  &quot;dislikedFoods&quot;: [&quot;오이&quot;]
}
</code></pre>
<h3>🔸 필드 설명</h3>

필드 | 타입 | 필수 | 설명
-- | -- | -- | --
mbti | string | ✅ | MBTI 유형 (예: ENFP)
hobbies | array[string] | ✅ | 취미 리스트 (최소 1개, 최대 5개까지 가능)
likedFoods | array[string] | ✅ | 좋아하는 음식 리스트
dislikedFoods | array[string] | ✅ | 싫어하는 음식 리스트


<h3>🔸 설계 근거</h3>
<ul>
<li>사용자 성향 정보는 마니또 매칭, 선물 추천, 장소 추천 등 전반적인 서비스 개인화에 사용되며, 반드시 회원가입 후 입력되어야 하는 필수 정보</li>
<li>JWT를 통해 인증된 사용자만 본인의 설문을 저장할 수 있으며, 이미 입력한 정보는 이후 수정 가능</li>
</ul>

<h2>✅ 2. 사용자 설문 정보 조회</h2>
<ul>
<li><strong>URL</strong>: <code>/api/survey</code></li>
<li><strong>Method</strong>: <code>GET</code></li>
<li><strong>Description</strong>: 현재 로그인된 사용자의 설문 정보를 조회</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 응답 예시</h3>
<pre><code class="language-json">{
  &quot;mbti&quot;: &quot;ENFP&quot;,
  &quot;hobbies&quot;: [&quot;축구&quot;, &quot;야구&quot;],
  &quot;likedFoods&quot;: [&quot;양꼬치&quot;, &quot;떡볶이&quot;],
  &quot;dislikedFoods&quot;: [&quot;오이&quot;]
}
</code></pre>
<h3>🔸 상태 코드</h3>

Code | 의미 | 응답 예시
-- | -- | --
200 | 조회 성공 | 위의 예시 참고
401 | 인증 실패 | { "message": "unauthorized", "data": null }
404 | 설문 정보 없음 | { "message": "survey_not_found", "data": null }
500 | 서버 오류 | { "message": "internal_server_error", "data": null }


<h3>🔸 설계 근거</h3>
<ul>
<li>마이페이지, 마니또 매칭, 추천 알고리즘 등에서 사용자 성향 정보가 필요할 때 사용됨.</li>
<li>사용자가 설문을 제출하지 않았을 경우 404 응답을 통해 상태를 알려주며, 설문 작성을 유도할 수 있음.</li>
</ul>

<h2>✅ 3. 사용자 설문 정보 수정</h2>
<ul>
<li><strong>URL</strong>: <code>/api/survey</code></li>
<li><strong>Method</strong>: <code>PUT</code></li>
<li><strong>Description</strong>: 기존에 작성한 설문 정보를 수정</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 요청 바디 예시</h3>
<pre><code class="language-json">{
  &quot;mbti&quot;: &quot;INTP&quot;,
  &quot;hobbies&quot;: [&quot;게임&quot;, &quot;러닝&quot;],
  &quot;likedFoods&quot;: [&quot;김치찌개&quot;],
  &quot;dislikedFoods&quot;: [&quot;파인애플피자&quot;]
}
</code></pre>
<h3>🔸 응답 예시</h3>
<pre><code class="language-json">{
  &quot;message&quot;: &quot;survey_updated&quot;,
  &quot;data&quot;: {
    &quot;userId&quot;: &quot;1&quot;
  }
}
</code></pre>
<h3>🔸 상태 코드</h3>

Code | 의미 | 응답 예시
-- | -- | --
200 | 수정 성공 | { "message": "survey_updated", "data": { "userId": "1" } }
400 | 잘못된 형식 | { "message": "invalid_survey_format", "data": null }
401 | 인증 실패 | { "message": "unauthorized", "data": null }
404 | 설문 정보 없음 | { "message": "survey_not_found", "data": null }
500 | 서버 오류 | { "message": "internal_server_error", "data": null }


<h3>🔸 설계 근거</h3>
<ul>
<li>설문은 사용자 본인이 직접 수정할 수 있도록 하며, 마이페이지를 통해 수정 트리거가 발생.</li>
<li>사용자의 취향 변화에 따라 개인화된 추천 및 매칭 경험도 지속적으로 개선될 수 있도록 설계됨.</li>
</ul>
<hr>

<h2>그룹 관련 API</h2>
<p>사용자는 하나 이상의 그룹에 소속될 수 있으며, 그룹은 마니또 매칭의 단위가 된다. 그룹은 관리자(생성자)에 의해 생성되고, 링크 또는 코드로 가입할 수 있으며, 마이페이지나 그룹 피드에서 정보 조회가 가능하다.</p>
<h2>✅ 1. 그룹 생성</h2>
<ul>
<li><strong>URL</strong>: <code>/api/groups</code></li>
<li><strong>Method</strong>: <code>POST</code></li>
<li><strong>Description</strong>: 새로운 그룹을 생성. 생성한 사용자가 그룹의 관리자(Owner)가 된다.</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 요청 Body</h3>
<pre><code class="language-json">{
  &quot;groupName&quot;: &quot;카테부&quot;,
  &quot;description&quot;: &quot;카카오테크캠퍼스 내 친목 그룹입니다.&quot;
}
</code></pre>
<h3>🔸 응답 예시</h3>
<pre><code class="language-json">{
  &quot;message&quot;: &quot;group_created&quot;,
  &quot;data&quot;: {
    &quot;groupId&quot;: &quot;1&quot;,
    &quot;groupName&quot;: &quot;카테부&quot;
  }
}
</code></pre>
<h3>🔸 상태 코드 및 메시지</h3>

Code | 의미 | 예시 응답
-- | -- | --
201 | 그룹 생성 성공 | { "message": "group_created", "data": { "groupId": "..." } }
400 | 필수 필드 누락 | { "message": "invalid_request", "data": null }
401 | 인증 실패 | { "message": "unauthorized", "data": null }
409 | 동일 이름의 그룹 존재 | { "message": "group_name_exists", "data": null }
500 | 서버 오류 | { "message": "internal_server_error", "data": null }


<h3>🔸 설계 근거</h3>
<p>모든 유저는 그룹을 생성할 수 있으며, 그룹 이름은 중복을 방지하기 위해 고유하게 관리됨. 그룹은 마니또 매칭 단위이며, 관리자 권한을 통해 매칭 재시작, 멤버 조회 등의 기능 확장에 활용됨.</p>

<h2>✅ 2. 그룹 가입</h2>
<ul>
<li><strong>URL</strong>: <code>/api/groups/join</code></li>
<li><strong>Method</strong>: <code>POST</code></li>
<li><strong>Description</strong>: 사용자가 초대 코드를 통해 그룹에 가입한다.</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 요청 Body</h3>
<pre><code class="language-json">{
  &quot;inviteCode&quot;: &quot;2025&quot;
}
</code></pre>
<h3>🔸 응답 예시</h3>
<pre><code class="language-json">{
  &quot;message&quot;: &quot;group_joined&quot;,
  &quot;data&quot;: {
    &quot;groupId&quot;: &quot;1&quot;,
    &quot;groupName&quot;: &quot;카테부&quot;
  }
}
</code></pre>
<h3>🔸 상태 코드 및 메시지</h3>

Code | 의미 | 예시 응답
-- | -- | --
200 | 그룹 가입 성공 | { "message": "group_joined", "data": { ... } }
400 | 코드 누락 | { "message": "invalid_request", "data": null }
404 | 존재하지 않는 코드 | { "message": "group_not_found", "data": null }
409 | 이미 가입한 그룹 | { "message": "already_joined", "data": null }
500 | 서버 오류 | { "message": "internal_server_error", "data": null }


<h3>🔸 설계 근거</h3>
<p>초대 코드는 오프라인 또는 초대 링크를 통해 유통되며, 하나의 유저는 여러 그룹에 소속될 수 있으므로 가입 가능 여부를 서버가 체크해야 한다.</p>

<h2>✅ 3. 내가 속한 그룹 목록 조회</h2>
<ul>
<li><strong>URL</strong>: <code>/api/groups/my</code></li>
<li><strong>Method</strong>: <code>GET</code></li>
<li><strong>Description</strong>: 현재 로그인된 사용자가 속한 모든 그룹 정보를 조회.</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 응답 예시</h3>
<pre><code class="language-json">{
  &quot;groups&quot;: [
    {
      &quot;groupId&quot;: &quot;1&quot;,
      &quot;groupName&quot;: &quot;카테부&quot;,
      &quot;memberCount&quot;: 150
    },
    {
      &quot;groupId&quot;: &quot;2&quot;,
      &quot;groupName&quot;: &quot;12조&quot;,
      &quot;memberCount&quot;: 150
    }
  ]
}

</code></pre>
<h3>🔸 상태 코드 및 메시지</h3>

Code | 의미 | 예시 응답
-- | -- | --
200 | 조회 성공 | { "groups": [...] }
401 | 인증 실패 | { "message": "unauthorized", "data": null }
500 | 서버 오류 | { "message": "internal_server_error", "data": null }


<h3>🔸 설계 근거</h3>
<p>마이페이지 또는 그룹 선택 화면에서 사용자가 속한 그룹 리스트를 표시하기 위해 필요. 추후 그룹 이름 또는 ID를 기준으로 상세 조회, 탈퇴 등의 기능으로 확장 가능함.</p>
<hr>

<h2>게시글 관련 API</h2>
<p>이 API는 마니또 미션 수행 결과를 게시글로 업로드하고, 그룹 내 사용자 간 상호작용(좋아요)을 통해 활발한 커뮤니티 활동을 유도하는 핵심 기능이다. 게시글은 익명으로 업로드되며, 마니또 기록 보존, 미션 성공 판단, 피드 기반 소통을 위한 기능을 제공한다.</p>
<p>게시글은 미션 수행의 결과를 업로드하는 기능으로, 텍스트 + 이미지 + 그룹 + 미션 정보가 필수이다. 좋아요 기능은 피드 상에서 마니또 활동에 대한 반응으로 구현된다.</p>
<h2>✅ 1. 게시글 업로드</h2>
<ul>
<li><strong>URL</strong>: <code>/api/feeds</code></li>
<li><strong>Method</strong>: <code>POST</code></li>
<li><strong>Description</strong>: 사용자가 미션을 수행한 결과를 텍스트와 사진으로 업로드. 그룹, 미션, 마니또와 연계되어야 함.</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
Content-Type: multipart/form-data
</code></pre>
<h3>🔸 요청 Body (multipart/form-data)</h3>

필드 | 타입 | 필수 | 설명
-- | -- | -- | --
groupId | string | ✅ | 소속 그룹 ID
missionId | string | ✅ | 수행한 미션 ID
manittoName | string | ✅ | 마니또 실명 표시용 (해당 마니또의 카카오 이름)
content | string | ✅ | 게시글 텍스트 내용 (최대 300자)
image | file | ✅ | 미션 수행 인증 이미지 (.jpg, .png 최대 2MB)


<h3>🔸 설계 근거</h3>
<p>마니또 시스템은 미션 수행이 핵심이며, 해당 미션이 실제 수행되었는지 검증하는 방법으로 게시글을 활용함. 익명성과 실제 실명 마니또 이름을 분리하여 프라이버시를 유지하면서도 정서적 연결을 형성할 수 있다. 이미지 업로드는 AWS S3 또는 클라우드 스토리지를 통해 저장되며, 게시글은 해당 주간 미션의 성공 판단 기준으로도 사용됨.</p>
<p>미션 성공 여부를 게시글로 판단하기 때문에 게시글 업로드는 단일 미션 완료의 기준이다. 텍스트와 이미지를 조합하여 생생한 피드백 제공. 이미지 용량 제한은 업로드 효율성과 비용 고려.</p>

<h2>✅ 2. 게시글 좋아요 등록</h2>
<ul>
<li><strong>URL</strong>: <code>/api/feeds/{feedId}/like</code></li>
<li><strong>Method</strong>: <code>POST</code></li>
<li><strong>Description</strong>: 특정 게시글에 좋아요를 등록.</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 응답 예시</h3>
<pre><code class="language-json">{
  &quot;message&quot;: &quot;like_success&quot;,
  &quot;data&quot;: {
    &quot;likes&quot;: 17
  }
}
</code></pre>
<h3>🔸 상태 코드 및 메시지</h3>

Code | 의미 | 예시
-- | -- | --
200 | 좋아요 성공 | { "message": "like_success", "data": { "likes": 17 } }
401 | 인증 실패 | { "message": "unauthorized", "data": null }
404 | 게시글 없음 | { "message": "feed_not_found", "data": null }
409 | 중복 좋아요 (이미 좋아요를 한 경우) | { "message": "already_liked", "data": null }
500 | 서버 오류 | { "message": "internal_server_error", "data": null }


<h3>🔸 설계 근거</h3>
<p>피드 상에서 사용자 간 상호작용을 유도하기 위한 핵심 기능이다. 피드에 생동감을 부여하며, 좋아요 수에 따라 게시글 인기 정렬 등 부가 기능 구현도 가능하게 된다. 중복 좋아요 방지를 위해 서버에서 사용자별 좋아요 상태를 기록한다. 프론트에서 실시간 좋아요 수 반영 가능하도록 현재 좋아요 수 반환.</p>

<h2>✅ 3. 게시글 좋아요 취소</h2>
<ul>
<li><strong>URL</strong>: <code>/api/feeds/{feedId}/unlike</code></li>
<li><strong>Method</strong>: <code>DELETE</code></li>
<li><strong>Description</strong>: 사용자가 이전에 좋아요를 눌렀던 게시글에 대해 좋아요를 취소.</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 응답 예시</h3>
<pre><code class="language-json">{
  &quot;message&quot;: &quot;unlike_success&quot;,
  &quot;data&quot;: {
    &quot;likes&quot;: 16
  }
}
</code></pre>
<h3>🔸 상태 코드 및 메시지</h3>

Code | 의미 | 예시
-- | -- | --
200 | 좋아요 취소 성공 | { "message": "unlike_success", "data": { "likes": 16 } }
401 | 인증 실패 | { "message": "unauthorized", "data": null }
404 | 게시글 없음 | { "message": "feed_not_found", "data": null }
409 | 좋아요하지 않은 상태 | { "message": "not_liked", "data": null }


<h3>🔸 설계 근거</h3>
<p>좋아요 등록이 토글 기능이 아니므로 명시적인 취소 엔드포인트 제공. 사용자별 좋아요 기록을 유지하고 있어야 하며, UX 흐름 상 확실한 피드백을 제공할 수 있다.</p>

<h2>✅ 4. 게시글 목록 조회 (그룹 기반(그룹별))</h2>
<ul>
<li><strong>URL</strong>: <code>/api/feeds?groupId={groupId}</code></li>
<li><strong>Method</strong>: <code>GET</code></li>
<li><strong>Description</strong>: 특정 그룹의 피드 게시글 목록을 조회.</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 응답 예시</h3>
<pre><code class="language-json">{
  &quot;feeds&quot;: [
    {
      &quot;feedId&quot;: &quot;3&quot;,
      &quot;author&quot;: &quot;익명의 수달&quot;,
      &quot;missionTitle&quot;: &quot;인사하기&quot;,
      &quot;content&quot;: &quot;오늘도 화이팅!&quot;,
      &quot;imageUrl&quot;: &quot;&lt;https://cdn.example.com/post123.jpg&gt;&quot;,
      &quot;likes&quot;: 10,
      &quot;createdAt&quot;: &quot;2025-04-21T14:00:00Z&quot;
    },
    ...
  ]
}
</code></pre>
<h3>🔸 상태 코드 및 메시지</h3>

Code | 의미 | 예시 응답
-- | -- | --
200 | 조회 성공 | { "feeds": [ ... ] }
401 | 인증 실패 | { "message": "unauthorized", "data": null }
404 | 그룹 없음 | { "message": "group_not_found", "data": null }
500 | 서버 오류 | { "message": "internal_server_error", "data": null }


<h3>🔸 설계 근거</h3>
<p>같은 그룹 내 유저들이 미션을 수행하며 사용자들의 활동을 공유하는 피드 기능. 최근 순 정렬을 기본으로 제공하며, 향후 필터/검색 기능 확장이 용이하도록 구성됨. 익명 게시글 이름은 서버에서 랜덤 조합으로 고정 생성해 사용자당 매칭 된다. 피드 구조를 통해 익명성과 활동 기록을 연결할 수 있다.</p>

<h2>✅ 5. 게시글 상세 조회</h2>
<ul>
<li><strong>URL</strong>: <code>/api/feeds/{feedId}</code></li>
<li><strong>Method</strong>: <code>GET</code></li>
<li><strong>Description</strong>: 특정 게시글의 상세 정보를 조회.</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 응답 예시</h3>
<pre><code class="language-json">{
  &quot;feedId&quot;: &quot;2&quot;,
  &quot;author&quot;: &quot;익명의 수달&quot;,
  &quot;missionTitle&quot;: &quot;인사하기&quot;,
  &quot;manitoName&quot;: &quot;김마니또&quot;,
  &quot;content&quot;: &quot;오늘도 화이팅!&quot;,
  &quot;imageUrl&quot;: &quot;&lt;https://cdn.example.com/post123.jpg&gt;&quot;,
  &quot;likes&quot;: 10,
  &quot;createdAt&quot;: &quot;2025-04-21T14:00:00Z&quot;
}

</code></pre>
<h3>🔸 상태 코드 및 메시지</h3>

Code | 의미 | 예시
-- | -- | --
200 | 조회 성공 | 위 예시 참조
401 | 인증 실패 | { "message": "unauthorized", "data": null }
404 | 게시글 없음 | { "message": "feed_not_found", "data": null }


<h3>🔸 설계 근거</h3>
<p>피드에서 클릭 시 게시글 내용을 전체 확인하거나 상세 페이지 진입 시 필요. 좋아요 여부, 이미지 확대 등 UI 인터랙션을 위해 세부 정보 제공.</p>

<h2>✅ 6. 게시글 삭제 (작성자 본인만)</h2>
<ul>
<li><strong>URL</strong>: <code>/api/feeds/{feedId}</code></li>
<li><strong>Method</strong>: <code>DELETE</code></li>
<li><strong>Description</strong>: 사용자가 본인이 작성한 게시글을 삭제.</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 응답 예시</h3>
<pre><code class="language-json">{
  &quot;message&quot;: &quot;feed_deleted&quot;
}
</code></pre>
<h3>🔸 상태 코드 및 메시지</h3>

Code | 의미 | 예시 응답
-- | -- | --
200 | 삭제 성공 | { "message": "feed_deleted" }
401 | 인증 실패 | { "message": "unauthorized", "data": null }
403 | 작성자 외 삭제 불가(권한 없음) | { "message": "forbidden", "data": null }
404 | 게시글 없음 | { "message": "feed_not_found", "data": null }
500 | 서버 오류 | { "message": "internal_server_error", "data": null }


<h3>🔸 설계 근거</h3>
<p>작성자가 본인의 게시글만 삭제 가능하며, 삭제 시 미션 수행 기록도 함께 무효화될 수 있음. 이미지 파일 및 좋아요 기록도 함께 삭제되도록 설계 필요. 관리자 권한에서 대리 삭제 기능도 확장 가능.</p>
<p>익명성 유지에도 불구하고 작성자 본인의 활동 삭제가 필요한 경우를 고려. 권한 체크 로직 포함 필요. 삭제 시 연관된 좋아요, 이미지, 미션 성공 여부까지 후처리 고려.</p>
<hr>

<h2>마니또 관련 API (정보 조회 및 미션 상태)</h2>
<p>마니또 API는 현재 로그인된 사용자가 어떤 마니또에게 배정되었는지 확인하고, 해당 마니또와 관련된 정보(실명, 사진), 추천 선물, 그리고 미션 수행 상태를 확인할 수 있는 기능을 제공한다. 이 기능은 매주 마니또가 재배정되는 구조와 익명 기반 커뮤니케이션을 전제로 작동한다.</p>
<h2>✅ 1. 현재 마니또 정보 조회</h2>
<ul>
<li><strong>URL</strong>: <code>/api/manitto</code></li>
<li><strong>Method</strong>: <code>GET</code></li>
<li><strong>Description</strong>: 현재 사용자의 그룹 내 마니또 정보를 조회한다. (이름, 사진, 다음 매칭까지 남은 시간 포함)</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 요청 파라미터</h3>

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
groupId | string | ✅ | 대상 그룹 ID


<h3>🔸 설계 근거</h3>
<p>마니또는 일주일 단위로 자동 매칭되며, 사용자는 해당 기간 동안 한 명의 마니또만 갖는다. 이 API는 피드 상단이나 마니또 정보 페이지에서 사용되며, 남은 시간이 표시되어 긴장감 있는 상호작용을 유도한다.</p>

<h2>✅ 2. 마니또 추천 선물 조회</h2>
<ul>
<li><strong>URL</strong>: <code>/api/manitto/gift</code></li>
<li><strong>Method</strong>: <code>GET</code></li>
<li><strong>Description</strong>: 마니또의 성향 정보(MBTI, 취미, 음식 등)를 기반으로 AI가 추천하는 선물 정보를 조회한다.</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 요청 파라미터</h3>

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
groupId | string | ✅ | 대상 그룹 ID


<h3>🔸 설계 근거</h3>
<p>선물 추천은 마니또의 성향에 기반한 맞춤형 큐레이션이다. AI 기반 추천 엔진이 주기적으로 선물을 분석하고, 사용자는 이를 참고하여 익명 선물을 준비할 수 있다. 추천 결과는 매칭 기간마다 1회 새로 생성된다.</p>

<h2>✅ 3. 마니또 미션 상태 조회</h2>
<ul>
<li><strong>URL</strong>: <code>/api/manitto/missions</code></li>
<li><strong>Method</strong>: <code>GET</code></li>
<li><strong>Description</strong>: 현재 마니또 주기 내에서 진행 중/완료된 미션 목록과 달성률을 조회.</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 요청 파라미터</h3>

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
groupId | string | ✅ | 대상 그룹 ID


<h3>🔸 설계 근거</h3>
<p>하루 1개의 미션만 수행할 수 있고, 완료 여부는 게시글 업로드를 기준으로 판단된다. 미션은 주차별로 초기화되며, 유저는 '진행 중' 또는 '완료됨'으로 나뉜 미션 리스트를 통해 성과를 시각적으로 확인할 수 있다. 이는 동기 부여와 게임적 재미를 동시에 제공한다.</p>
<hr>

<h2>미션 관련 API (선택, 수행, 완료)</h2>
<p>이 API는 사용자가 매칭된 마니또를 위해 하루에 한 개의 미션을 선택하고 수행하며, 수행 여부는 게시글 업로드를 통해 자동으로 판단된다. 제한된 미션 수, 하루 1개 선택 룰, 미션 상태 확인, 완료 여부 판정 등 마니또 게임의 핵심 메커니즘을 책임지는 API이다.</p>
<h2>✅ 1. 선택 가능한 미션 목록 조회</h2>
<ul>
<li><strong>URL</strong>: <code>/api/missions/available</code></li>
<li><strong>Method</strong>: <code>GET</code></li>
<li><strong>Description</strong>: 현재 로그인한 사용자가 선택 가능한 미션 목록을 조회. 잔여 개수가 0인 미션은 선택 불가 처리됨.</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 요청 파라미터</h3>

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
groupId | string | ✅ | 대상 그룹 ID


<h3>🔸 설계 근거</h3>
<p>각 미션은 전체 그룹 기준으로 잔여 개수(인원 제한)를 갖고 있으며, 서버는 이미 소진된 미션을 비활성화 처리하여 클라이언트에서 선택 불가능하도록 안내한다. 난이도는 '상/중/하'로 구분되며, 사용자가 선택 시 참고할 수 있도록 포함된다.</p>

<h2>✅ 2. 오늘 미션 선택</h2>
<ul>
<li><strong>URL</strong>: <code>/api/missions/select</code></li>
<li><strong>Method</strong>: <code>POST</code></li>
<li><strong>Description</strong>: 사용자가 오늘 하루 수행할 미션을 1개 선택한다.</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 요청 Body</h3>
<pre><code class="language-json">{
  &quot;groupId&quot;: &quot;2&quot;,
  &quot;missionId&quot;: &quot;3&quot;
}
</code></pre>
<h3>🔸 응답 예시</h3>
<pre><code class="language-json">{
  &quot;message&quot;: &quot;mission_selected&quot;,
  &quot;data&quot;: {
    &quot;missionId&quot;: &quot;3&quot;,
    &quot;title&quot;: &quot;인사하기&quot;
  }
}
</code></pre>
<h3>🔸 상태 코드 및 메시지</h3>

Code | 의미 | 예시 응답
-- | -- | --
201 | 선택 성공 | { "message": "mission_selected", "data": { ... } }
400 | 필드 누락 | { "message": "invalid_request", "data": null }
401 | 인증 실패 | { "message": "unauthorized", "data": null }
403 | 하루 1개 제한 초과 | { "message": "already_selected_today", "data": null }
409 | 잔여 미션 없음 | { "message": "mission_unavailable", "data": null }
500 | 서버 오류 | { "message": "internal_server_error", "data": null }


<h3>🔸 설계 근거</h3>
<p>한 사용자는 하루에 하나의 미션만 수행할 수 있으며, 같은 그룹 내에서 인원 수 제한이 있는 미션은 선착순으로 소진된다. 서버는 하루 단위로 선택 기록을 저장하고, 이미 선택한 경우 제한을 반환한다.</p>

<h2>✅ 3. 오늘 선택한 미션 조회</h2>
<ul>
<li><strong>URL</strong>: <code>/api/missions/today</code></li>
<li><strong>Method</strong>: <code>GET</code></li>
<li><strong>Description</strong>: 오늘 선택한 미션이 있는 경우 해당 정보를 반환한다.</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 요청 파라미터</h3>

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
groupId | string | ✅ | 그룹 ID


<h3>🔸 설계 근거</h3>
<p>하루에 1개의 미션만 허용되는 구조이므로, 사용자가 오늘 어떤 미션을 선택했는지 UI에서 확인하거나 게시글 작성 시 자동 연결될 수 있도록 제공한다. 선택 시각이 포함된다.</p>

<h2>✅ 4. 특정 미션 상세 정보 조회</h2>
<ul>
<li><strong>URL</strong>: <code>/api/missions/{missionId}</code></li>
<li><strong>Method</strong>: <code>GET</code></li>
<li><strong>Description</strong>: 특정 미션의 상세 설명 및 조건을 조회.</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 응답 예시</h3>
<pre><code class="language-json">{
  &quot;missionId&quot;: &quot;2&quot;,
  &quot;title&quot;: &quot;인사하기&quot;,
  &quot;difficulty&quot;: &quot;하&quot;,
  &quot;description&quot;: &quot;마니또에게 먼저 인사를 건네보세요!&quot;,
  &quot;remaining&quot;: 3
}
</code></pre>
<h3>🔸 상태 코드 및 메시지</h3>

Code | 의미 | 예시
-- | -- | --
200 | 조회 성공 | { "missionId": ..., "title": ... }
401 | 인증 실패 | { "message": "unauthorized", "data": null }
404 | 미션 없음 | { "message": "mission_not_found", "data": null }


<h3>🔸 설계 근거</h3>
<p>선택 전에 미션 상세 설명 확인 또는 마니또 피드백 맥락 전달에 활용 가능. 난이도와 잔여 개수도 포함하여 유저가 전략적으로 선택할 수 있게 지원한다.</p>
<hr>

<h2>장소 및 선물 추천 관련 API</h2>
<p>이 API는 마니또와 마니띠의 성향 데이터를 바탕으로 함께 가기 좋은 밥집/카페를 추천하고, 마니또에게 줄 선물을 제안하는 기능이다. 추천은 AI 엔진 또는 룰 기반 추천 로직을 통해 이루어지며, 마니또 활동의 몰입감을 높이기 위한 정서적 연결 도구로 사용된다.</p>
<h2>✅ 1. 장소 추천 조회 (밥집 &amp; 카페)</h2>
<ul>
<li><strong>URL</strong>: <code>/api/recommendations/places</code></li>
<li><strong>Method</strong>: <code>GET</code></li>
<li><strong>Description</strong>: 마니또와 함께 가기 좋은 장소(밥집/카페)를 추천한다. 성향 유사도 + 현재 위치 기반 필터링 결과 제공.</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 요청 파라미터</h3>

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
groupId | string | ✅ | 대상 그룹 ID
lat | number | ✅ | 현재 사용자 위도
lng | number | ✅ | 현재 사용자 경도


<h3>🔸 설계 근거</h3>
<p>마니또 활동을 보다 실생활에 연결하기 위한 핵심 기능이다. 밥집/카페 추천은 두 사용자(MBTI, 음식 취향 등)의 성향 유사도 + 사용자의 현재 위치 + 인기 장소 데이터를 기반으로 필터링된다. 사용자 경험을 극대화하기 위해 사진, 운영시간, 거리 정보를 함께 제공한다.</p>

<h2>✅ 2. 마니또 선물 추천 조회</h2>
<ul>
<li><strong>URL</strong>: <code>/api/recommendations/gift</code></li>
<li><strong>Method</strong>: <code>GET</code></li>
<li><strong>Description</strong>: 마니또의 성향을 기반으로 AI가 추천하는 선물 정보를 조회.</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 요청 파라미터</h3>

이름 | 타입 | 필수 | 설명
-- | -- | -- | --
groupId | string | ✅ | 대상 그룹 ID


<h3>🔸 설계 근거</h3>
<p>선물 추천은 마니또의 MBTI, 취미, 좋아하는 음식 등을 기반으로 기계학습 모델 혹은 사전 정의된 매핑 로직을 통해 출력된다. 추천된 선물은 실물 구매 유도를 위한 링크와 이미지, 가격 정보를 함께 제공하며, 사용자는 이를 참고해 익명 선물을 준비할 수 있다. 선물은 추천 주기마다 고정되며, 1회 조회로 캐싱되어 사용자 경험을 일관성 있게 유지한다.</p>
<hr>

<h2>사용자 관련 API</h2>
<p>마이페이지는 사용자의 프로필, 성향 설문 정보, 그룹 가입 현황, 익명 이름 등을 한눈에 볼 수 있는 개인화 공간이다. 사용자 본인의 정보를 확인하고 수정하며, 그룹별 익명 이름 등 마니또 활동에 필요한 정보를 편리하게 조회할 수 있는 UI를 지원한다.</p>
<h2>✅ 1. 마이페이지 정보 조회</h2>
<ul>
<li><strong>URL</strong>: <code>/api/users/me</code></li>
<li><strong>Method</strong>: <code>GET</code></li>
<li><strong>Description</strong>: 로그인한 사용자의 프로필, 설문 정보, 소속 그룹 리스트 및 각 그룹 내 익명 이름을 반환한다.</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 응답 예시</h3>
<pre><code class="language-json">{
  &quot;profile&quot;: {
    &quot;kakaoName&quot;: &quot;홍길동&quot;,
    &quot;profileImage&quot;: &quot;&lt;https://k.kakaocdn.net/profile.jpg&gt;&quot;
  },
  &quot;survey&quot;: {
    &quot;mbti&quot;: &quot;ENFP&quot;,
    &quot;hobbies&quot;: [&quot;독서&quot;, &quot;게임&quot;],
    &quot;likedFoods&quot;: [&quot;파스타&quot;, &quot;김밥&quot;],
    &quot;dislikedFoods&quot;: [&quot;고수&quot;]
  },
  &quot;groups&quot;: [
    {
      &quot;groupId&quot;: &quot;2&quot;, // string (from bigint in DB)
      &quot;groupName&quot;: &quot;12조&quot;,
      &quot;memberCount&quot;: 18,
      &quot;anonymousName&quot;: &quot;익명의 너구리&quot;
    },
    {
      &quot;groupId&quot;: &quot;5&quot;,
      &quot;groupName&quot;: &quot;마롱조&quot;,
      &quot;memberCount&quot;: 14,
      &quot;anonymousName&quot;: &quot;상큼한 수달&quot;
    }
  ]
}
</code></pre>
<h3>🔸 상태 코드 및 메시지</h3>

Code | 의미 | 예시 응답
-- | -- | --
200 | 조회 성공 | 위 JSON 참고
401 | 인증 실패 | { "message": "unauthorized", "data": null }
500 | 서버 오류 | { "message": "internal_server_error", "data": null }


<h3>🔸 설계 근거</h3>
<ul>
<li>설문 정보는 사용자 성향을 보여주며, 이후 수정 기능과 연계된다.</li>
<li>각 그룹의 익명 이름은 서버에서 고정된 조합으로 생성되며, 마니또 피드/게시글에 사용됨.</li>
<li>그룹별 memberCount는 UX상 내가 속한 그룹의 규모를 파악하는 데 유용하며, 참여도에 대한 심리적 동기를 제공할 수 있다.</li>
</ul>

<h2>✅ 2. 마이페이지 내 성향 정보 수정 (설문 재작성)</h2>
<ul>
<li><strong>URL</strong>: <code>/api/users/preferences</code></li>
<li><strong>Method</strong>: <code>PUT</code></li>
<li><strong>Description</strong>: 기존에 저장된 설문 정보를 수정한다. (MBTI, 취미, 음식 취향 등)</li>
</ul>
<h3>🔸 요청 헤더</h3>
<pre><code>Authorization: Bearer &lt;jwt&gt;
</code></pre>
<h3>🔸 요청 Body</h3>
<pre><code class="language-json">{
  &quot;mbti&quot;: &quot;INTP&quot;,
  &quot;hobbies&quot;: [&quot;등산&quot;, &quot;영화 감상&quot;],
  &quot;likedFoods&quot;: [&quot;라멘&quot;],
  &quot;dislikedFoods&quot;: [&quot;굴&quot;]
}
</code></pre>
<h3>🔸 응답 예시</h3>
<pre><code class="language-json">{
  &quot;message&quot;: &quot;preferences_updated&quot;,
  &quot;data&quot;: {
    &quot;userId&quot;: &quot;21&quot;
  }
}
</code></pre>
<h3>🔸 상태 코드 및 메시지</h3>

Code | 의미 | 예시 응답
-- | -- | --
200 | 수정 성공 | { "message": "preferences_updated", "data": { "userId": "u12345" } }
400 | 형식 오류 | { "message": "invalid_request", "data": null }
401 | 인증 실패 | { "message": "unauthorized", "data": null }
500 | 서버 오류 | { "message": "internal_server_error", "data": null }


<h3>🔸 설계 근거</h3>
<p>사용자는 시간이 지남에 따라 성향이 달라질 수 있으므로, 설문을 다시 작성할 수 있어야 한다. 이 API를 통해 수정된 정보는 자동으로 추천 시스템 및 마니또 매칭 알고리즘에 반영된다. 서버는 수정 시 기존 추천 캐시를 무효화하여 새로운 추천이 반영되도록 처리한다.</p>

