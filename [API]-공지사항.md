<h1>공지사항 생성</h1>
<p>관리자 권한을 가진 사용자는 공지글을 생성할 수 있습니다.</p>
<p>프로필 액세스 토큰을 요청 헤더에 담고, 필수 파라미터를 포함해 POST로 요청합니다. 요청 성공 시 응답은 생성된 공지글의 ID를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">POST /api/v1/manager/notices
Host: https://neighbor42.com:8181
Authorization: Bearer ${PROFILE_TOKEN}
</code></pre>
<h2>Request</h2>
<p><strong>Header</strong></p>


Name | Description | Required
-- | -- | --
Authorization | 프로필 인증 수단 <br> 액세스 토큰 값 | O |  

<h1>공지사항 전체 조회</h1>
<p>공지사항 전체 조회 기능을 통해 공지사항 목록을 페이지로 조회할 수 있습니다.</p>
<p>전체 또는 해당 단지에만 공개된 글들을 필터링하여 조회할 수 있습니다.</p>
<p>계정 액세스 토큰을 요청 헤더에 담고, 필수 파라미터를 포함해 GET으로 요청합니다. 요청 성공 시 응답은 첫 페이지인지, 마지막 페이지인지를 나타내는 정보, 공지사항 리스트를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">GET /api/v1/manager/notices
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
<pre><code class="language-bash">curl -v -X GET &quot;https://neighbor42.com:8181/api/v1/notices?page=${page}&amp;count=${count}&amp;scope=${scope}&quot; \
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
      &quot;expiredDate&quot;: ${expiredDate},
      &quot;scope&quot;: ${scope},
      &quot;createdDate&quot;: ${createdDate},
      &quot;writer&quot;: {
        &quot;id&quot;: ${id},
        &quot;name&quot;: ${name}
      },
      &quot;releaseLine&quot;: ${releaseLine},
      &quot;isMine&quot;: ${isMine}
    }
  ]
}
</code></pre>
<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X POST &quot;https://neighbor42.com:8181/api/v1/notices&quot; \
-H &quot;Authorization: Bearer ${PROFILE_TOKEN}&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
	&quot;noticeId&quot;: ${noticeId}
}
</code></pre>
<h1>공지사항 상세 조회</h1>
<p>공지사항 상세 조회 기능을 통해 공지글의 상세 정보를 조회할 수 있습니다.</p>
<p>공지사항 전체 조회를 통해 공지글 ID를 얻을 수 있습니다.</p>
<p>계정 액세스 토큰을 요청 헤더에 담고, 필수 파라미터를 포함해 GET으로 요청합니다. 요청 성공 시 응답은 공지글의 ID, 제목, 내용, 유효 기간, 공개 범위, 생성날짜, 작성자, 대상 단지, 내가 쓴 글인지의 정보를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">GET /api/v1/notices/${id}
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
<pre><code class="language-bash">curl -v -X GET &quot;https://neighbor42.com:8181/api/v1/notices/${id}&quot; \
-H &quot;Authorization: Bearer ${ACCOUNT_TOKEN}&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{ 
  &quot;id&quot;: ${id},
  &quot;title&quot;: ${title},
  &quot;content&quot;: ${content},
  &quot;expiredDate&quot;: ${expiredDate},
  &quot;scope&quot;: ${scope},
  &quot;createdDate&quot;: ${createdDate},
  &quot;writer&quot;: {
    &quot;id&quot;: ${id},
    &quot;name&quot;: ${name}
  },
  &quot;releaseLine&quot;: ${releaseLine},
  &quot;isMine&quot;: ${isMine}
}
</code></pre>
<h1>공지사항 수정</h1>
<p>해당 공지글을 작성한 관리자는 공지사항 수정 기능을 통해 공지글을 수정할 수 있습니다.</p>
<p>공지사항 전체 조회를 통해 공지글 ID를 얻을 수 있습니다.</p>
<p>프로필 액세스 토큰을 요청 헤더에 담고, 필수 파라미터를 포함해 PUT으로 요청합니다. 요청 성공 시 응답은 수정된 공지글의 ID를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">PUT /api/v1/manager/notices/${id}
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
<pre><code class="language-bash">curl -v -X PUT &quot;https://neighbor42.com:8181/api/v1/manager/notices/${id}&quot; \
-H &quot;Authorization: Bearer ${PROFILE_TOKEN}&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{ 
  &quot;id&quot;: ${id}
}
</code></pre>
<h1>공지사항 삭제</h1>
<p>관리자 권한을 가진 사용자는 공지사항 삭제 기능을 통해 공지글을 삭제할 수 있습니다.</p>
<p>공지사항 전체 조회를 통해 공지글 ID를 얻을 수 있습니다.</p>
<p>계정 액세스 토큰을 요청 헤더에 담고, 필수 파라미터를 포함해 DELETE로 요청합니다. 요청 성공 시 응답은 공지글 삭제 성공을 알리는 메시지를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">DELETE /api/v1/manager/notices/${id}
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
<pre><code class="language-bash">curl -v -X DELETE &quot;https://neighbor42.com:8181/api/v1/manager/notices/${id}&quot; \
-H &quot;Authorization: Bearer ${ACCOUNT_TOKEN}&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{ 
  &quot;삭제되었습니다.&quot;
}
</code></pre>
