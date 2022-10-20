<h1>계정 정보 조회</h1>
<p>계정 액세스 토큰을 요청 헤더에 담아 GET으로 요청합니다. 
<br/>요청 성공 시 응답은 계정 ID, 이메일, 계정 명, 단지명, 세대명, 권한을 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">GET /api/v1/accounts
Host: https://neighbor42.com:8181
Authorization: Bearer ${ACCOUNT_TOKEN}
</code></pre>
<h2>Request</h2>
<p><strong>Header</strong></p>


Name | Description | Required
-- | -- | --
Authorization | 계정 인증 수단<br/>액세스 토큰 값 | O |  


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X GET &quot;https://neighbor42.com:8181/api/v1/accounts&quot; \
-H &quot;Authorization: Bearer ${ACCOUNT_TOKEN}&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
	&quot;id&quot;: ${id},
	&quot;email&quot;: ${email},
	&quot;username&quot;: ${username},
	&quot;lineName&quot;: ${lineName},
	&quot;houseName&quot;: ${houseName},
	&quot;role&quot;: ${role}
}
</code></pre>
<h1>프로필 목록 조회</h1>
<p>계정 액세스 토큰을 요청 헤더에 담아 GET으로 요청합니다. <br/>
요청 성공 시 응답은 해당 계정에 포함되어 있는 프로필의 ID, 프로필 명, 나이, 성별, 단지 이름, 세대 이름, 생성 날짜, 프로필 사진 url을 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">GET /api/v1/accounts/profiles
Host: https://neighbor42.com:8181
Authorization: Bearer ${ACCOUNT_TOKEN}
</code></pre>
<h2>Request</h2>
<p><strong>Header</strong></p>


Name | Description | Required
-- | -- | --
Authorization | 계정 인증 수단<br/>액세스 토큰 값 | O |  


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X GET &quot;&lt;https://neighbor42.com:8181/api/v1/accounts/profiles&gt;&quot; \
-H &quot;Authorization: Bearer ${ACCOUNT_TOKEN}&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
	&quot;list&quot;: [
		{
			&quot;id&quot;: ${id},
			&quot;name&quot;: ${name},
			&quot;age&quot;: ${age},
			&quot;gender&quot;: ${gender},
			&quot;lineName&quot;: ${lineName},
			&quot;houseName&quot;: ${houseName},
			&quot;createdDate&quot;: ${createdDate},
			&quot;imgUrl&quot;: ${imgUrl}
		}
	]
}
</code></pre>
<h1>내 프로필 조회</h1>
<p>프로필 액세스 토큰을 요청 헤더에 담아 GET으로 요청합니다. <br/>
요청 성공 시 응답은 해당 프로필의 ID, 프로필 명, 나이, 성별, 단지 이름, 세대 이름, 생성 날짜, 프로필 사진 url을 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">GET /api/v1/profiles/me
Host: https://neighbor42.com:8181
Authorization: Bearer ${ACCOUNT_TOKEN}
</code></pre>
<h2>Request</h2>
<p><strong>Header</strong></p>


Name | Description | Required
-- | -- | --
Authorization | 계정 인증 수단<br/>액세스 토큰 값 | O |   


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X GET &quot;&lt;https://neighbor42.com:8181/api/v1/profiles/me&gt;&quot; \\
-H &quot;Authorization: Bearer ${PROFILE_TOKEN}&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
	&quot;id&quot;: ${id},
	&quot;name&quot;: ${name},
	&quot;age&quot;: ${age},
	&quot;gender&quot;: ${gender},
	&quot;lineName&quot;: ${lineName},
	&quot;houseName&quot;: ${houseName},
	&quot;createdDate&quot;: ${createdDate},
	&quot;imgUrl&quot;: ${imgUrl}
}
</code></pre>
