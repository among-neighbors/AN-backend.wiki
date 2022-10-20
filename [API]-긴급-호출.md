긴급 호출 API 는 WebSocket 연결 환경에서 STOMP 를 통한 sub/pub 방식으로 브라우저와 데이터를 주고받습니다.

따라서 사전에 WebSockek 연결과 STOMP 메세징 환경을 구축하여야 합니다.

# 웹소켓 연결

클라이언트와 서버의 웹소켓을 연결합니다.

```xml
GET /an-ws
Host: [h](https://neighbor42.com:8181/)ost-addr ex)https://neighbor42.com:8181
Upgrade: WebSocket
Connection: Upgrade
Sec-WebSocket-Key: Random key (16Bytes, base64 encoded)
Origin: client-addr
Sec-WebSocket-Version: 13
```

# 사용자 등록

토큰을 사용해 사용자의 정보를 서버에 등록합니다. 해당 과정을 통해 등록된 사용자 정보를 통해 서버는 사용자를 식별합니다.

```xml
CONNECT
Authorization: Bearer ${ACCESS_TOKEN}
```

# 동/단지 그룹 참여

사용자는 소속된 동/단지 그룹에 참여하여 같은 동/단지 이웃들의 긴급 호출 알림을 받을 수 있습니다.

또한 사용자는 동/단지 그룹에 참여해야 같은 동/단지 이웃들에게 긴급 호출을 발송할 수 있습니다.

```xml
SUBSCRIBE
destination: /sub/line/${동/단지 이름}
```

# 긴급 호출

같은 동/단지 이웃들에게 긴급 호출 알림을 전송합니다.

```xml
SEND
destination: /pub/alert
```

Name | Type | Description | Required
-- | -- | -- | --
text | string | 메세지 <br> 긴급 호출에 포함되는 메세지 | O |   |  
lat | string | 사용자 위도 정보 | O |   |  
lng | string | 사용자 경도 정보 | O









