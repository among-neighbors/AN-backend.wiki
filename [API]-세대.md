<h1>세대 추가</h1>
<p>관리자 권한을 가진 사용자는 세대를 추가할 수 있습니다.</p>
<p>계정 액세스 토큰을 요청 헤더에 담고, 필수 파라미터를 포함해 POST으로 요청합니다. 요청 성공 시 응답은 생성된 세대의 ID를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">POST /api/v1/manager/houses/new
Host: https://neighbor42.com:8181
Authorization: Bearer ${ACCOUNT_TOKEN}
</code></pre>
<h2>Request</h2>
<p><strong>Header</strong></p>


Name | Description | Required
-- | -- | --
Authorization | 계정 인증 수단 <br>액세스 토큰 값 | O |  


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X POST &quot;https://neighbor42.com:8181/api/v1/manager/houses/new&quot; \
-H &quot;Authorization: Bearer ${ACCOUNT_TOKEN}&quot; \
-d &quot;lineName: ${lineName}&quot; \
-d &quot;houseName: ${houseName}&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
  &quot;houseId&quot;: ${houseId}
}
</code></pre>
<h1>세대 목록 조회</h1>
<p>특별한 파라미터 없이 GET으로 요청합니다. 요청 성공 시 응답은 서비스에 등록되어 있는 모든 세대의 목록을 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">GET /api/v1/houses
Host: https://neighbor42.com:8181
</code></pre>
<h2>Response</h2>


Name | Type | Description
-- | -- | --
houses | list | 단지 ID, 세대 ID와 이름을 포함하는 세대 정보 리스트
message | object | 세대 목록 조회 실패 시 반환되는 에러 메시지
status | number | 세대 목록 조회 실패 시 반환되는 에러 코드


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X GET &quot;https://neighbor42.com:8181/api/v1/houses&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
  &quot;houses&quot;: [
    {
	&quot;houseId&quot;: ${houseId},
	&quot;lineId&quot;: ${lineId},
	&quot;name&quot;: ${name}
    }
  ]
}
</code></pre>

