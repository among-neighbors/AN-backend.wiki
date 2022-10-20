<h1>인증 메일 발송</h1>
<p>계정 가입 시 메일로 인증 코드를 전송합니다.</p>
<p>필수 파라미터를 포함해 POST로 요청합니다. 요청 성공 시 응답은 인증 메일 발송 성공을 알리는 메시지를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-xml">POST /api/v1/mail/code
Host: https://neighbor42.com:8181
</code></pre>
<h2>Request</h2>
<p><strong><strong><strong><strong><strong><strong><strong><strong><strong>Parameter</strong></strong></strong></strong></strong></strong></strong></strong></strong></p>


Name | Type | Description | Required
-- | -- | -- | --
mail | string | 인증 코드를 보낼 메일 | O


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X POST &quot;https://neighbor42.com:8181/api/v1/mail/code&quot; \
-d &quot;email=${email}&quot; 
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
  &quot;성공적으로 메일이 발송되었습니다.&quot;
}
</code></pre>
<h1>인증 메일 재발송</h1>
<p>// 재발송 상황 + 제약조건 적기</p>
<p>필수 파라미터를 포함해 POST로 요청합니다. 요청 성공 시 응답은 인증 메일 재발송 성공을 알리는 메시지를 포함합니다.</p>
<h2>기본 정보</h2>
<pre><code class="language-xml">POST /api/v1/mail/code/resend
Host: https://neighbor42.com:8181
</code></pre>
<h2>Request</h2>
<p><strong><strong><strong><strong><strong><strong><strong><strong><strong>Parameter</strong></strong></strong></strong></strong></strong></strong></strong></strong></p>


Name | Type | Description | Required
-- | -- | -- | --
email | string | 인증 코드를 다시 보낼 메일 | O


<h2>Sample</h2>
<p><strong><strong><strong><strong><strong><strong><strong>Request</strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">curl -v -X POST &quot;https://neighbor42.com:8181/api/v1/mail/code/resend&quot; \
-d &quot;email=${email}&quot; 
</code></pre>
<p><strong><strong><strong><strong><strong><strong><strong><strong>Response: 성공</strong></strong></strong></strong></strong></strong></strong></strong></p>
<pre><code class="language-bash">{
  &quot;성공적으로 메일이 발송되었습니다.&quot;
}
</code></pre>
