<h1>민원 댓글 생성</h1>
<p>관리자 권한을 가진 사용자는 민원에 댓글을 달아 민원 처리 결과를 고지할 수 있습니다.</p>
<p>프로필 액세스 토큰을 요청 헤더에 담고, 필수 파라미터를 포함해 POST로 요청합니다. 요청 성공 시 응답은 생성된 댓글의 ID를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">POST /api/v1/manager/comments/reports
Host: https://neighbor42.com:8181
Authorization: Bearer ${PROFILE_TOKEN}
</code></pre>
<h2>Request</h2>
<p><strong>Header</strong></p>


Name | Description | Required
-- | -- | --
Authorization | 프로필 인증 수단 <br> 액세스 토큰 값 | O |  
<h1>민원 댓글 조회</h1>
<p>계정을 가진 사용자는 민원에 달린 댓글 목록을 조회할 수 있습니다.</p>
<p>댓글 목록을 페이지로 조회할 수 있습니다.</p>
<p>계정 액세스 토큰을 요청 헤더에 담고, 필수 파라미터를 포함해 GET으로 요청합니다. 요청 성공 시 응답은 첫 페이지인지, 마지막 페이지인지의 정보, 댓글 리스트를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">GET /api/v1/manager/comments/reports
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
<pre><code class="language-bash">curl -v -X GET &quot;https://neighbor42.com:8181/api/v1/comments/reports?id=${id}&amp;page=${page}&amp;count=${count}&quot; \
-H &quot;Authorization: Bearer ${ACCOUNT_TOKEN}&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
  &quot;isFirstPage&quot;: ${isFirstPage},
  &quot;isLastPage&quot;: ${isLastPage},
  &quot;list&quot;: [
    {
      &quot;id&quot;: ${id},
      &quot;text&quot;: ${text},
      &quot;createdDate&quot;: ${createdDate},
      &quot;writer&quot;: {
        &quot;id&quot;: ${id},
        &quot;name&quot;: ${name},
        &quot;houseName&quot;: ${houseName},
        &quot;lineName&quot;: ${lineName}
      },
      &quot;isMine&quot;: ${isMine}
    }
  ]
}
</code></pre>


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X POST &quot;https://neighbor42.com:8181/api/v1/comments/reports&quot; \
-H &quot;Authorization: Bearer ${PROFILE_TOKEN}&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
	&quot;id&quot;: ${id}
}
</code></pre>
<h1>민원 댓글 삭제</h1>
<p>해당 댓글을 작성한 프로필의 사용자는 민원에 작성한 댓글을 삭제할 수 있습니다.</p>
<p>댓글의 ID는 댓글 조회로 얻을 수 있습니다.</p>
<p>프로필 액세스 토큰을 요청 헤더에 담고, 필수 파라미터를 포함해 DELETE로 요청합니다. 요청 성공 시 응답은 댓글 삭제 성공을 알리는 메시지를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">DELETE /api/v1/manager/comments/reports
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
<pre><code class="language-bash">curl -v -X DELETE &quot;https://neighbor42.com:8181/api/v1/comments/reports?id=${id}&quot; \
-H &quot;Authorization: Bearer ${PROFILE_TOKEN}&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
  &quot;삭제되었습니다.&quot;
}
</code></pre>

