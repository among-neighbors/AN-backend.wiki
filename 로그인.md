<h1>계정 가입</h1>
<p>이웃사이에는 계정과 프로필이 존재합니다. 계정 가입 기능을 통해 계정을 생성할 수 있습니다.</p>
<p>필수 파라미터를 포함해 POST로 요청합니다. 요청 성공 시 응답은 생성된 계정의 ID를 포함합니다.</p>
<p><strong>[필수]</strong></p>
<p><strong>계정 가입 시 이메일 인증을 진행해야 합니다.</strong></p>
<h2>기본 정보</h2>
<pre><code class="language-xml">POST /api/v1/auth/accounts/new
Host: https://neighbor42.com:8181
</code></pre>
<h2>Request</h2>
<p><strong><strong><strong><strong><strong><strong><strong><strong><strong>Parameter</strong></strong></strong></strong></strong></strong></strong></strong></strong></p>


Name | Type | Description | Required
-- | -- | -- | --
lineName | string | 단지 이름 <br> 기존에 등록되어 있는 단지 이름만 가능 | O |   |  
houseName | string | 세대 명 <br> 기존에 등록되어 있는 세대 명만 가능 | O |   |  
username | string | 계정 명 <br> 로그인 시 사용되는 계정 명 | O |   |  
email | string | 이메일 | O
passwd | string | 비밀번호 <br> 로그인 시 사용되는 비밀번호 | O |   |  


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X POST &quot;https://neighbor42.com:8181/api/v1/auth/accounts/new&quot; \
-d &quot;lineName=${lineName}&quot; \
-d &quot;houseName=${houseName}&quot; \
-d &quot;username=${username}&quot; \
-d &quot;email=${email}&quot; \
-d &quot;passwd=${passwd}&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
	&quot;accoundId&quot;: ${accountID}
}
</code></pre>
<h1>이메일 인증 코드 입력</h1>
<p>계정 가입 시 이메일 인증을 진행해야 합니다.</p>
<p>필수 파라미터를 포함해 POST로 요청합니다. 요청 성공 시 응답은 인증 성공을 알리는 메시지를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-xml">POST /api/v1/auth/verify-code
Host: https://neighbor42.com:8181
</code></pre>
<h2>Request</h2>
<p><strong><strong><strong><strong><strong><strong><strong><strong><strong>Parameter</strong></strong></strong></strong></strong></strong></strong></strong></strong></p>


Name | Type | Description | Required
-- | -- | -- | --
email | string | 인증 코드를 보낸 이메일 | O
code | string | 이메일로 받은 인증 코드 | O


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X POST &quot;https://neighbor42.com:8181/api/v1/auth/accounts/login&quot; \
-d &quot;username=${username}&quot; \
-d &quot;passwd=${passwd}&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
	&quot;accountId&quot;: ${accountId},
	&quot;lineId&quot;: ${lineId},
	&quot;houseId&quot;: ${houseId},
	&quot;accessToken&quot;: ${accessToken},
	&quot;refreshToken&quot;: ${refreshToken}
}
</code></pre>
<h1>계정 로그인</h1>
<p>계정 로그인 기능을 통해 계정 로그인을 할 수 있습니다.</p>
<p>필수 파라미터를 포함해 POST로 요청합니다. 요청 성공 시 응답은 생성된 계정의 ID, 단지의 ID, 세대의 ID, 계정 ACCESS_TOKEN, 계정 REFRESH_TOKEN을 포함합니다. 또한 REFRESH_TOKEN이 포함된 쿠키가 발행됩니다.</p>
<p>발급된 ACCESS_TOKEN으로 계정 토큰이 필요한 API를 호출할 수 있습니다.</p>
<p>FEFRESH_TOKEN으로 ACCESS_TOKEN을 재발급할 수 있습니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-xml">POST /api/v1/auth/accounts/login
Host: https://neighbor42.com:8181
</code></pre>
<h2>Request</h2>
<p><strong><strong><strong><strong><strong><strong><strong><strong><strong>Parameter</strong></strong></strong></strong></strong></strong></strong></strong></strong></p>


Name | Type | Description | Required
-- | -- | -- | --
username | string | 가입 시 기입한 계정 명 | O
passwd | string | 가입 시 기입한 비밀번호 | O


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X POST &quot;https://neighbor42.com:8181/api/v1/auth/account-token&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
	&quot;accessToken&quot;: ${accessToken},
	&quot;refreshToken&quot;: ${refreshToken}
}
</code></pre>
<h1>계정 토큰 재발급</h1>
<p>계정 토큰 재발급 기능을 통해 계정 토큰을 재발급 받을 수 있습니다.</p>
<p>쿠키에 포함된 REFRESH_TOKEN으로부터 ACCESS_TOKEN을 발급합니다.</p>
<p>REFRESH_TOKEN의 유효기간이 반 이상 지난 경우 REFRESH TOKEN도 재발급합니다.</p>
<p>파라미터를 포함하지 않고 POST로 요청합니다. 요청 성공 시 응답은 계정의 ACCESS_TOKEN, REFRESH_TOKEN을 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-xml">POST /api/v1/auth/account-token
Host: https://neighbor42.com:8181
</code></pre>
<h2>Response</h2>


Name | Type | Description
-- | -- | --
accessToken | string | 계정 액세스 토큰
커뮤니티 조회 등 API 호출 시 사용 |   |  
refreshToken | string | 계정 리프레시 토큰
계정 액세스 토큰 재발급 시 사용 |   |  
messages | string | 계정 로그인 실패 시 반환되는 에러 메시지
status | number | 계정 로그인 실패 시 반환되는 에러 코드


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X POST &quot;https://neighbor42.com:8181/api/v1/auth/account-token&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
	&quot;accessToken&quot;: ${accessToken},
	&quot;refreshToken&quot;: ${refreshToken}
}
</code></pre>
<h1>계정 로그아웃</h1>
<p>계정 로그아웃 기능을 통해 계정 로그아웃을 할 수 있습니다.</p>
<p>파라미터를 포함하지 않고 GET으로 요청합니다. 요청 성공 시 응답은 계정 로그아웃 성공을 알리는 메시지를 포함합니다.</p>
<p>계정 및 프로필 ACCESS_TOKEN과 REFRESH_TOKEN을 모두 만료시킵니다. 더 이상 해당 정보로 이웃사이 API를 호출할 수 없도록 합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-xml">GET /api/v1/auth/accounts/logout
Host: https://neighbor42.com:8181
</code></pre>
<h2>Response</h2>


Name | Type | Description
-- | -- | --
  | string | 계정 로그아웃 성공 메시지
messages | string | 계정 로그인 실패 시 반환되는 에러 메시지
status | number | 계정 로그인 실패 시 반환되는 에러 코드


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X GET &quot;https://neighbor42.com:8181/api/v1/auth/accounts/logout&quot; 
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
	&quot;성공적으로 로그아웃 했습니다.&quot;
}
</code></pre>
<h1>프로필 추가</h1>
<p>계정 로그인 후 프로필 추가 기능을 통해 프로필을 추가할 수 있습니다.</p>
<p>계정 액세스 토큰을 요청 헤더에 담고, 필수 파라미터를 포함해 POST로 요청합니다. 요청 성공 시 응답은 생성된 프로필의 ID를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">POST /api/v1/auth/profiles/new
Host: https://neighbor42.com:8181
Authorization: Bearer ${ACCOUNT_TOKEN}
</code></pre>
<h2>Request</h2>
<p><strong>Header</strong></p>


Name | Description | Required
-- | -- | --
Authorization | 계정 인증 수단 |  
액세스 토큰 값 | O |  


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X POST &quot;https://neighbor42.com:8181/api/v1/auth/profiles/new&gt;&quot; \
-H &quot;Authorization: Bearer ${ACCOUNT_TOKEN}&quot; \
-d &quot;name=${name}&quot; \
-d &quot;age=${age}&quot; \
-d &quot;pin=${pin}&quot; \
-d &quot;gender=${gender}&quot; \
-d &quot;img=${img}&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
	&quot;profileId&quot;: ${profileId}
}
</code></pre>
<h1>프로필 로그인</h1>
<p>계정 로그인 후 프로필 로그인 기능을 통해 프로필 로그인을 할 수 있습니다.</p>
<p>계정 액세스 토큰을 요청 헤더에 담고, 필수 파라미터를 포함해 POST로 요청합니다. 요청 성공 시 응답은 계정의 ID, 프로필의 ID, 이름, 프로필 ACCESS_TOKEN, 프로필 REFRESH_TOKEN을 포함합니다.</p>
<p>프로필 목록 조회를 통해 프로필 ID를 얻을 수 있습니다.</p>
<p>발급된 ACCESS_TOKEN으로 프로필 토큰이 필요한 API를 호출할 수 있습니다.</p>
<p>FEFRESH_TOKEN으로 ACCESS_TOKEN을 재발급할 수 있습니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-bash">POST /api/v1/auth/profiles/login
Host: https://neighbor42.com:8181
Authorization: Bearer ${ACCOUNT_TOKEN}
</code></pre>
<h2>Request</h2>
<p><strong>Header</strong></p>


Name | Description | Required
-- | -- | --
Authorization | 계정 인증 수단 |  
액세스 토큰 값 | O |  


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X POST &quot;https://neighbor42.com:8181/api/v1/auth/accounts/login&quot; \
-d &quot;username=${username}&quot; \
-d &quot;passwd=${passwd}&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
	&quot;accountId&quot;: ${accountId},
	&quot;profileId&quot;: ${profileId},
	&quot;name&quot;: ${name},
	&quot;accessToken&quot;: ${accessToken},
	&quot;refreshToken&quot;: ${refreshToken}
}
</code></pre>
<h1>프로필 토큰 재발급</h1>
<p>프로필 토큰 재발급 기능을 통해 프로필 토큰을 재발급 받을 수 있습니다.</p>
<p>쿠키에 포함된 REFRESH_TOKEN으로부터 ACCESS_TOKEN을 발급합니다.</p>
<p>REFRESH_TOKEN의 유효기간이 반 이상 지난 경우 REFRESH TOKEN도 재발급합니다.</p>
<p>파라미터를 포함하지 않고 POST로 요청합니다. 요청 성공 시 응답은 프로필의 ACCESS_TOKEN, REFRESH_TOKEN을 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-xml">POST /api/v1/auth/profile-token
Host: https://neighbor42.com:8181
</code></pre>
<h2>Response</h2>


Name | Type | Description
-- | -- | --
accessToken | string | 프로필 액세스 토큰
커뮤니티 작성 등 API 호출 시 사용 |   |  
refreshToken | string | 프로필 리프레시 토큰
프로필 액세스 토큰 재발급 시 사용 |   |  
messages | string | 계정 로그인 실패 시 반환되는 에러 메시지
status | number | 계정 로그인 실패 시 반환되는 에러 코드


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X POST &quot;https://neighbor42.com:8181/api/v1/auth/profile-token&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
	&quot;accessToken&quot;: ${accessToken},
	&quot;refreshToken&quot;: ${refreshToken}
}
</code></pre>
<h1>프로필 로그아웃</h1>
<p>프로필 로그아웃 기능을 통해 프로필 로그아웃을 할 수 있습니다.</p>
<p>파라미터를 포함하지 않고 GET으로 요청합니다. 요청 성공 시 응답은 프로필 로그아웃 성공을 알리는 메시지를 포함합니다.</p>
<p>프로필 ACCESS_TOKEN과 REFRESH_TOKEN을 모두 만료시킵니다. 더 이상 해당 정보로 이웃사이 API를 호출할 수 없도록 합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-xml">GET /api/v1/auth/profiles/logout
Host: https://neighbor42.com:8181
</code></pre>
<h2>Response</h2>


Name | Type | Description
-- | -- | --
  | string | 프로필 로그아웃 성공 메시지
messages | string | 프로필 로그인 실패 시 반환되는 에러 메시지
status | number | 프로필 로그인 실패 시 반환되는 에러 코드


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X GET &quot;https://neighbor42.com:8181/api/v1/auth/profiles/logout&quot; \
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
	&quot;성공적으로 로그아웃 했습니다.&quot;
}
</code></pre>
<h1>매니저 로그인</h1>
<p>매니저 로그인 기능을 통해 매니저 페이지에 로그인하여 공지사항 작성 등 매니저 전용 기능을 사용할 수 있습니다.</p>
<p>매니저 계정은 이웃사이에 문의하여 등록할 수 있습니다.</p>
<p>매니저 로그인 시 계정 토큰과 프로필 토큰이 모두 발행됩니다.</p>
<p>필수 파라미터를 포함해 POST로 요청합니다. 요청 성공 시 응답은 계정 ACCESS_TOKEN, 계정 REFRESH_TOKEN, 프로필 ACCESS_TOKEN, 프로필 REFRESH_TOKEN을 포함합니다.</p>
<p>이 때 발급된 계정과 프로필 ACCESS_TOKEN으로 각 토큰이 필요한 API를 호출할 수 있습니다.</p>
<p>각 FEFRESH_TOKEN으로 ACCESS_TOKEN을 재발급할 수 있습니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-xml">POST /api/v1/auth/manager/login
Host: https://neighbor42.com:8181
</code></pre>
<h2>Request</h2>
<p><strong><strong><strong><strong><strong><strong><strong><strong><strong>Parameter</strong></strong></strong></strong></strong></strong></strong></strong></strong></p>


Name | Type | Description | Required
-- | -- | -- | --
username | string | 가입 시 기입한 계정 명 | O
passwd | string | 가입 시 기입한 비밀번호 | O


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X POST &quot;https://neighbor42.com:8181/api/v1/auth/manager/login&quot; \
-d &quot;username=${username}&quot; \
-d &quot;passwd=${passwd}&quot;
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
	&quot;profile&quot;: {
		&quot;accessToken&quot;: ${accessToken},
		&quot;refreshToken&quot;: ${refreshToken}
	},
	&quot;account&quot;: {
		&quot;accessToken&quot;: ${accessToken},
		&quot;refreshToken&quot;: ${refreshToken}
	}
}
</code></pre>
