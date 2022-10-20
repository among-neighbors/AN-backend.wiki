<h1>커뮤니티글 좋아요 누르기</h1>
<p>프로필을 가지는 사용자는 커뮤니티 게시글에 좋아요(감정표현)를 남기거나 취소할 수 있습니다.</p>
<p>좋아요를 누르지 않은 경우에는 좋아요가 추가되고, 이미 누른 경우에는 취소됩니다.</p>
<p>프로필 액세스 토큰을 요청 헤더에 담고, 필수 파라미터를 포함해 POST로 요청합니다. 요청 성공 시 응답은 좋아요 누르기 성공을 알리는 메시지를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">POST /api/v1/expressions
Host: https://neighbor42.com:8181
Authorization: Bearer ${PROFILE_TOKEN}
</code></pre>
<h2>Request</h2>
<p><strong>Header</strong></p>


Name | Description | Required
-- | -- | --
Authorization | 프로필 인증 수단 <br> 액세스 토큰 값 | O |  


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X POST &quot;https://neighbor42.com:8181/api/v1/expressions?id=${id}&quot; \
-H &quot;Authorization: Bearer ${PROFILE_TOKEN}&quot; \
-d &quot;communityId=${communityId}&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
  &quot;좋아요가 업데이트 되었습니다.&quot;
}
</code></pre>
<h1>커뮤니티글 좋아요 조회</h1>
<p>프로필을 가지는 사용자는 커뮤니티 게시글에 남겨진 좋아요에 대한 정보를 조회할 수 있습니다.</p>
<p>프로필 액세스 토큰을 요청 헤더에 담고, 필수 파라미터를 포함해 GET으로 요청합니다. 요청 성공 시 응답은 해당 게시글에 남겨진 좋아요 개수와 내가 눌렀는지의 정보를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">GET /api/v1/expressions
Host: https://neighbor42.com:8181
Authorization: Bearer ${PROFILE_TOKEN}
</code></pre>
<h2>Request</h2>
<p><strong>Header</strong></p>


Name | Description | Required
-- | -- | --
Authorization | 프로필 인증 수단 <br> 액세스 토큰 값 | O |  


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X GET &quot;https://neighbor42.com:8181/api/v1/expressions/${id}&quot; \
-H &quot;Authorization: Bearer ${PROFILE_TOKEN}&quot; 
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
  &quot;count&quot;: ${count},
  &quot;didILiked&quot;: ${didILiked}
}
</code></pre>
