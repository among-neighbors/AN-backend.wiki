<h1>커뮤니티 게시글 생성</h1>
<p>프로필을 가진 사용자는 커뮤니티 게시글을 작성할 수 있습니다.</p>
<p>게시글은 카테고리 및 공개범위를 설정할 수 있습니다.</p>
<p>프로필 액세스 토큰을 요청 헤더에 담고, 필수 파라미터를 포함해 POST로 요청합니다. 요청 성공 시 응답은 생성된 게시글의 ID를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">POST /api/v1/communities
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
<pre><code class="language-bash">curl -v -X POST &quot;https://neighbor42.com:8181/api/v1/communities&quot; \
-H &quot;Authorization: Bearer ${PROFILE_TOKEN}&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
  &quot;id&quot;: ${id}
}
</code></pre>
<h1>커뮤니티글 전체 조회</h1>
<p>커뮤니티 전체 조회 기능을 통해 커뮤니티 목록을 페이지로 조회할 수 있습니다.</p>
<p>공개범위 및 카테고리로 필터링하여 조회할 수 있습니다.</p>
<p>계정 액세스 토큰을 요청 헤더에 담고, 필수 파라미터를 포함해 GET으로 요청합니다. 요청 성공 시 응답은 첫 페이지인지, 마지막 페이지인지를 나타내는 정보, 게시글 리스트를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">GET /api/v1/manager/communities
Host: https://neighbor42.com:8181
Authorization: Bearer ${ACCOUNT_TOKEN}
</code></pre>
<h2>Request</h2>
<p><strong>Header</strong></p>


Name | Description | Required
-- | -- | --
Authorization | 프로필 인증 수단 <br> 액세스 토큰 값 | O |  


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X GET &quot;https://neighbor42.com:8181/api/v1/communities?page=${page}&amp;count=${count}&amp;scope=${scope}&amp;category=${category}&quot; \
-H &quot;Authorization: Bearer ${ACCOUNT_TOKEN}&quot; 
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
  &quot;isFirstPage&quot;: ${isFirstPage},
  &quot;isLastPage&quot;: ${isLastPage},
  &quot;list&quot;: [
    {
      &quot;id&quot;: ${id},
      &quot;title&quot;: ${title},
      &quot;content&quot;: ${content},
      &quot;category&quot;: ${category},
      &quot;scope&quot;: ${scope},
      &quot;writer&quot;: {
        &quot;id&quot;: ${id},
        &quot;name&quot;: ${name},
	&quot;houseName&quot;: ${houseName},
	&quot;lineName&quot;: ${lineName}
      },
      &quot;createdDate&quot;: ${createdDate},
      &quot;isMine&quot;: ${isMine}
    }
  ]
}
</code></pre>
<h1>내 커뮤니티글 전체 조회</h1>
<p>내 커뮤니티글 전체 조회 기능을 통해 해당 프로필이 작성한 글의 목록을 조회할 수 있습니다.</p>
<p>프로필 액세스 토큰을 요청 헤더에 담고, 필수 파라미터를 포함해 GET으로 요청합니다. 요청 성공 시 응답은 첫 페이지인지, 마지막 페이지인지를 나타내는 정보, 게시글 리스트를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">GET /api/v1/manager/communities/me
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
<pre><code class="language-bash">curl -v -X GET &quot;https://neighbor42.com:8181/api/v1/communities/e?page=${page}&amp;count=${count}&quot; \
-H &quot;Authorization: Bearer ${PROFILE_TOKEN}&quot; 
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
  &quot;isFirstPage&quot;: ${isFirstPage},
  &quot;isLastPage&quot;: ${isLastPage},
  &quot;list&quot;: [
    {
      &quot;id&quot;: ${id},
      &quot;title&quot;: ${title},
      &quot;content&quot;: ${content},
      &quot;category&quot;: ${category},
      &quot;scope&quot;: ${scope},
      &quot;writer&quot;: {
        &quot;id&quot;: ${id},
        &quot;name&quot;: ${name},
	&quot;houseName&quot;: ${houseName},
	&quot;lineName&quot;: ${lineName}
      },
      &quot;createdDate&quot;: ${createdDate},
      &quot;isMine&quot;: ${isMine}
    }
  ]
}
</code></pre>
<h1>커뮤니티글 상세 조회</h1>
<p>커뮤니티글 상세 조회 기능을 통해 게시글의 상세 정보를 조회할 수 있습니다.</p>
<p>커뮤니티글 전체 조회를 통해 게시글 ID를 얻을 수 있습니다.</p>
<p>계정 액세스 토큰을 요청 헤더에 담고, 필수 파라미터를 포함해 GET으로 요청합니다. 요청 성공 시 응답은 공지글의 ID, 제목, 내용, 카테고리, 공개 범위, 작성자, 생성 날짜, 내가 쓴 글인지의 정보를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">GET /api/v1/communities/${id}
Host: https://neighbor42.com:8181
Authorization: Bearer ${ACCOUNT_TOKEN}
</code></pre>
<h2>Request</h2>
<p><strong>Header</strong></p>


Name | Description | Required
-- | -- | --
Authorization | 프로필 인증 수단 <br> 액세스 토큰 값 | O |  


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X GET &quot;https://neighbor42.com:8181/api/v1/communities/${id}&quot; \
-H &quot;Authorization: Bearer ${ACCOUNT_TOKEN}&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{ 
  &quot;id&quot;: ${id},
  &quot;title&quot;: ${title},
  &quot;content&quot;: ${content},
  &quot;category&quot;: ${category},
  &quot;scope&quot;: ${scope},
  &quot;writer&quot;: {
    &quot;id&quot;: ${id},
    &quot;name&quot;: ${name},
    &quot;houseName&quot;: ${houseName},
    &quot;lineName&quot;: ${lineName}
  },
  &quot;createdDate&quot;: ${createdDate},
  &quot;isMine&quot;: ${isMine}
}
</code></pre>
<h1>커뮤니티글 수정</h1>
<p>해당 게시글을 작성한 프로필의 사용자는 커뮤니티글 수정 기능을 통해 게시글을 수정할 수 있습니다.</p>
<p>커뮤니티글 전체 조회를 통해 게시글 ID를 얻을 수 있습니다.</p>
<p>프로필 액세스 토큰을 요청 헤더에 담고, 필수 파라미터를 포함해 PUT으로 요청합니다. 요청 성공 시 응답은 수정된 게시글의 ID를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">PUT /api/v1/communities/${id}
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
<pre><code class="language-bash">curl -v -X PUT &quot;https://neighbor42.com:8181/api/v1/communities/${id}&quot; \
-H &quot;Authorization: Bearer ${PROFILE_TOKEN}&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{ 
  &quot;id&quot;: ${id}
}
</code></pre>
<h1>커뮤니티글 삭제</h1>
<p>해당 게시글을 작성한 프로필의 사용자는 커뮤니티글 삭제 기능을 통해 게시글을 삭제할 수 있습니다.</p>
<p>커뮤니티글 전체 조회를 통해 게시글 ID를 얻을 수 있습니다.</p>
<p>프로필 액세스 토큰을 요청 헤더에 담고, 필수 파라미터를 포함해 DELETE로 요청합니다. 요청 성공 시 응답은 게시글 삭제 성공을 알리는 메시지를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">DELETE /api/v1/communities/${id}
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
<pre><code class="language-bash">curl -v -X DELETE &quot;https://neighbor42.com:8181/api/v1/communities/${id}&quot; \
-H &quot;Authorization: Bearer ${PROFILE_TOKEN}&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{ 
  &quot;삭제되었습니다.&quot;
}
</code></pre>
