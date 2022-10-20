<h1>민원 생성</h1>
<p>계정을 가지는 사용자는 민원을 작성할 수 있습니다.</p>
<p>작성된 민원은 해당 계정과 관리자만 조회할 수 있습니다.</p>
<p>계정 액세스 토큰을 요청 헤더에 담고, 필수 파라미터를 포함해 POST로 요청합니다. 요청 성공 시 응답은 생성된 민원의 ID를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">POST /api/v1/reports/new
Host: https://neighbor42.com:8181
Authorization: Bearer ${ACCOUNT_TOKEN}
</code></pre>
<h2>Request</h2>
<p><strong>Header</strong></p>


Name | Description | Required
-- | -- | --
Authorization | 계정 인증 수단 <br> 액세스 토큰 값 | O |  


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X POST &quot;https://neighbor42.com:8181/api/v1/reports/new&quot; \
-H &quot;Authorization: Bearer ${ACCOUNT_TOKEN}&quot; \
-d &quot;title=${title}&quot; \
-d &quot;content=${content}&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{ 
  &quot;id&quot;: ${id}
}
</code></pre>
<h1>민원 전체 조회</h1>
<p>관리자 권한을 가진 사용자는 해당 단지 주민들이 작성한 모든 민원을 조회할 수 있습니다.</p>
<p>민원 목록은 페이지로 조회할 수 있습니다.</p>
<p>계정 액세스 토큰을 요청 헤더에 담고, 필수 파라미터를 포함해 GET으로 요청합니다. 요청 성공 시 응답은 해당 페이지가 첫 페이지인지, 마지막 페이지인지의 정보와 민원 리스트를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">GET /api/v1/manager/reports
Host: https://neighbor42.com:8181
Authorization: Bearer ${ACCOUNT_TOKEN}
</code></pre>
<h2>Request</h2>
<p><strong>Header</strong></p>


Name | Description | Required
-- | -- | --
Authorization | 계정 인증 수단 <br> 액세스 토큰 값 | O |  


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X GET &quot;https://neighbor42.com:8181/api/v1/manager/reports?page=${page}&amp;count=${count}&quot; \
-H &quot;Authorization: Bearer ${ACCOUNT_TOKEN}&quot; 
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{ 
  &quot;isLastPage&quot;: ${isLastPage},
  &quot;isFirstPage&quot;: ${isFirstPage},
  &quot;list&quot;: [
    {
      &quot;id&quot;: ${id},
      &quot;title&quot;: ${title},
      &quot;content&quot;: ${content},
      &quot;writer&quot;: {
        &quot;id&quot;: ${id},
        &quot;name&quot;: ${name},
        &quot;houseName&quot;: ${houseName},
        &quot;lineName&quot;: ${lineName}
      },
      &quot;createdDate&quot;: ${createdDate}
    }
  ]
}
</code></pre>
<h1>내 민원 전체 조회</h1>
<p>계정을 가진 사용자는 내 계정이 작성한 민원의 목록을 조회할 수 있습니다.</p>
<p>민원 목록은 페이지로 조회할 수 있습니다.</p>
<p>계정 액세스 토큰을 요청 헤더에 담고, 필수 파라미터를 포함해 GET으로 요청합니다. 요청 성공 시 응답은 해당 페이지가 첫 페이지인지, 마지막 페이지인지의 정보와 민원 리스트를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">GET /api/v1/reports
Host: https://neighbor42.com:8181
Authorization: Bearer ${ACCOUNT_TOKEN}
</code></pre>
<h2>Request</h2>
<p><strong>Header</strong></p>


Name | Description | Required
-- | -- | --
Authorization | 계정 인증 수단 <br> 액세스 토큰 값 | O |  


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X GET &quot;https://neighbor42.com:8181/api/v1/reports?page=${page}&amp;count=${count}&quot; \
-H &quot;Authorization: Bearer ${ACCOUNT_TOKEN}&quot; 
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{ 
  &quot;isLastPage&quot;: ${isLastPage},
  &quot;isFirstPage&quot;: ${isFirstPage},
  &quot;list&quot;: [
    {
      &quot;id&quot;: ${id},
      &quot;title&quot;: ${title},
      &quot;content&quot;: ${content},
      &quot;writer&quot;: {
        &quot;id&quot;: ${id},
        &quot;name&quot;: ${name},
        &quot;houseName&quot;: ${houseName},
        &quot;lineName&quot;: ${lineName}
      },
      &quot;createdDate&quot;: ${createdDate}
    }
  ]
}
</code></pre>
<h1>민원 상세 조회</h1>
<p>민원 상세 조회 기능을 통해 민원의 상세 정보를 조회할 수 있습니다.</p>
<p>민원 전체 조회를 통해 민원글 ID를 얻을 수 있습니다.</p>
<p>계정 액세스 토큰을 요청 헤더에 담고, 필수 파라미터를 포함해 GET으로 요청합니다. 요청 성공 시 응답은 민원의 ID, 제목, 내용, 작성자, 생성날짜를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">GET /api/v1/reports/${id}
Host: https://neighbor42.com:8181
Authorization: Bearer ${ACCOUNT_TOKEN}
</code></pre>
<h2>Request</h2>
<p><strong>Header</strong></p>


Name | Description | Required
-- | -- | --
Authorization | 계정 인증 수단 <br> 액세스 토큰 값 | O |  


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X GET &quot;https://neighbor42.com:8181/api/v1/reports/${id}&quot; \
-H &quot;Authorization: Bearer ${ACCOUNT_TOKEN}&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{ 
  &quot;id&quot;: ${id},
  &quot;title&quot;: ${title},
  &quot;content&quot;: ${content},
  &quot;writer&quot;: {
    &quot;id&quot;: ${id},
    &quot;name&quot;: ${name},
    &quot;houseName&quot;: ${houseName},
    &quot;lineName&quot;: ${lineName}
  },
  &quot;createdDate&quot;: ${createdDate},
}
</code></pre>
