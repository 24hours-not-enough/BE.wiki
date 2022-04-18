# 정의
WebSocket은 서버와 클라이언트 간에 Socket Connection을 유지해서 언제든 양방향 통신 또는 데이터 전송이 가능하도록 하는 기술이다.
실시간 웹 애플리케이션 구현을 위해 널리 사용되어지고 있다.

Web Socket은  마지막으로  Web Socket은 HTTP와 같은 포트(80)을 사용하기에 기업용 어플리케이션에 적용할 때 방화벽은 재설정 하지 않아도 되는 장점이 있다. 

# 사용 이유
HTTP는 Request/response기반의 Stateless protocol이다. 서버와 클라이언트 간의 Socket connection같은 영구적인 연결이 되어있지 않고 클라이언트 쪽에서 필요할때 Request를 할때만 서버가 Response를 하는 방식으로 통신이 진행되는 한방향 통신이다.
이러한 경우, 채팅 기능 같은 실시간 기능을 구현하는데 한계점이 있어서, Socket Connection을 통해 실시간 통신에 유리한 Web Socket을 도입하게 되었다.

#특징
- Stateful protocol이기 때문에 클라이언트와 한 번 연결이 되면 계속 같은 라인을 사용해서 통신하기 때문에 HTTP 사용시 필요없이 발생되는 HTTP와 TCP연결 트래픽을 피할 수 있다.

# 문제점

# 해결책