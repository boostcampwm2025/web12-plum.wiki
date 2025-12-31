> [!NOTE]
> - 작성자: J032_김동균
> - 작성일: 2025.12.31

<br />

## WebRTC(Web Real-Time Communication)란?

WebRTC는 별도의 소프트웨어 설치 없이 웹 브라우저 간에 P2P 방식으로 실시간 커뮤니케이션을 가능하게 하는 기술이다. 낮은 지연시간으로 실시간에 가까운 방송이 가능하며, 개발 진입장벽이 낮고 무료로 사용할 수 있다는 장점이 있다. 다만 크로스 브라우징 문제와 STUN/TURN 서버가 필요하다는 단점도 존재한다.

<br />

---

<br />

## WebRTC의 동작 원리

WebRTC는 서버 없이 피어 간의 직접 연결을 통해 데이터를 주고받지만, 연결을 설정하는 과정에서는 시그널링 서버와 STUN/TURN 서버의 도움이 필요하다. 전체적인 연결 과정은 다음과 같다.

```mermaid
sequenceDiagram
    participant A as Peer A
    participant Signal as 시그널링 서버
    participant STUN as STUN 서버
    participant B as Peer B

    A->>STUN: 공인 IP 주소 요청
    STUN->>A: 공인 IP 주소 반환
    B->>STUN: 공인 IP 주소 요청
    STUN->>B: 공인 IP 주소 반환

    A->>A: Offer SDP 생성 (미디어 정보 + ICE 후보)
    A->>Signal: Offer SDP 전송
    Signal->>B: Offer SDP 전달

    B->>B: Answer SDP 생성
    B->>Signal: Answer SDP 전송
    Signal->>A: Answer SDP 전달

    A<<-->>B: P2P 직접 연결 (미디어 스트림 교환)
```

<br />

### 시그널링(Signaling)

시그널링은 P2P 연결을 시작하기 위해 중계 서버를 통해 서로를 찾고 연결 정보를 교환하는 과정이다. 소개팅 주선자처럼 양쪽에서 서로의 정보를 제공해주는 역할을 한다. 시그널링 서버의 구현 방법은 개발자가 자유롭게 선택할 수 있으며, WebSocket이나 HTTP 등 적절한 프로토콜을 사용할 수 있다. 중요한 점은 시그널링 서버는 연결 과정에서만 필요하고, P2P 연결이 완료된 후에는 더 이상 필요하지 않다는 것이다.

<br />

### Offer와 Answer 교환

연결을 하기 위해 양쪽 피어들은 Offer와 Answer를 주고받으면서 서로 어떤 스펙으로 연결할지, 어떤 것들을 주고받을지에 대해 조율하고 최종적으로 결정한다. 먼저 피어 A가 연결을 시작하려고 할 때, 자신의 미디어 트랙과 네트워크 설정을 포함한 Offer를 생성하고 시그널링 서버를 통해 피어 B에게 전송한다. Offer에는 어떤 미디어 트랙(오디오, 비디오 등)을 사용할 것인지, 어떤 코덱을 사용할 것인지, 그리고 어떻게 네트워크 연결을 설정할 것인지에 대한 정보가 포함되어 있다.

<br />

피어 B는 피어 A로부터 Offer를 전달받으면, 이를 확인하고 자신의 미디어 트랙과 네트워크 설정을 고려해서 Answer를 생성한다. Answer는 Offer에서 제안된 내용을 수락하거나 거부할 수 있으며, 최종적으로 양쪽 피어 간의 연결 설정을 확정짓는 역할을 한다. 서로 요구사항이 맞아지면 그때서야 서로의 IP 주소로 진짜 연결을 시작할 수 있게 된다.

<br />

### SDP (Session Description Protocol)

SDP는 "나는 이런 오디오, 비디오를 지원해"라고 알려주는 자기소개서와 같다. 무엇으로 소통할지, 어떻게 소통할지에 대한 정보가 담겨있는 형식이다. 더 자세하게는 세션 정보, 네트워크 정보, 미디어 종류, 코덱, 스트림 속성 등 많은 내용이 담겨있다. 연결을 시작하는 쪽에서는 Offer SDP를 생성하고 받는 쪽에서는 Answer SDP로 응답한다. 이 정보들을 통해 양쪽 피어가 지원하는 코덱, 해상도 등을 협상하여 최적의 설정을 결정한다. 피어끼리 알아서 협상하므로 개발자 입장에서는 자세한 내용을 외울 필요는 없다.

<br />

### ICE (Interactive Connectivity Establishment)

ICE는 "나한테 연락하려면 이 주소로 연락해"라고 알려주는 과정이다. 즉, 두 피어 간의 최적의 통신 경로를 찾기 위해 사용되는 프레임워크로, NAT와 방화벽 등의 네트워크 장벽을 극복하고 직접적인 연결을 가능하게 하는 중요한 역할을 한다.

```mermaid
flowchart TD
    A[ICE 프레임워크 시작] --> B[연결 후보 수집]
    B --> C{직접 UDP 연결<br/>사설 IP}
    C -->|성공| Z[연결 완료]
    C -->|실패| D{HTTP 포트를 통한<br/>직접 TCP 연결}
    D -->|성공| Z
    D -->|실패| E{HTTPS 포트를 통한<br/>직접 TCP 연결}
    E -->|성공| Z
    E -->|실패| F{TURN 서버를 통한<br/>간접 연결}
    F --> Z
```

<br />

ICE 프레임워크 알고리즘은 두 피어를 연결하기 위해 지연 시간이 가장 짧은 경로를 찾는다. 먼저 가능한 모든 연결 방법(후보)을 수집하고, 각 후보에 대해 실제 연결 가능 여부를 테스트한 후, 가장 효율적인 연결 경로를 선택한다. 위 다이어그램처럼 직접 UDP 연결부터 시도하고, 실패할 경우 단계적으로 다른 방법을 시도한다.

<img width="850" height="480" alt="image" src="https://github.com/user-attachments/assets/0a0413ba-c4b6-4b28-bd95-bc7a1aaf7aee" /><br />

<br />

### STUN과 TURN 서버

일반적으로 같은 네트워크를 사용하는 상황보다 완전히 다른 환경에서 다른 피어와 연결하는 상황이 많다. 같은 네트워크 망에 있으면 사설 IP로 P2P 연결이 가능하지만, 서로 다른 네트워크 환경에서 각자의 사설 IP로는 연결이 불가능하다. WebRTC는 P2P 통신을 기반으로 하지만, 방화벽(Firewall)과 NAT(Network Address Translation)가 보안 및 네트워크 관리 목적으로 직접적인 연결을 차단한다. 이 문제를 해결하기 위해 WebRTC는 STUN과 TURN 서버를 활용한다.

```mermaid
flowchart LR
    A[클라이언트] -->|1. 연결 시도| B{STUN 서버로<br/>공인 IP 확인}
    B -->|2a. 성공| C[P2P 직접 연결]
    B -->|2b. 실패| D[TURN 서버로<br/>중계 연결]
    D --> E[데이터 전송]
    C --> E
```

<br />

> STUN(Session Traversal Utilities for NAT) 서버

컴퓨터가 "나 지금 어디 있는 거야?"라고 물어볼 때 대답해주는 서버다. NAT 환경에서 Private IP를 별도로 가지고 있기 때문에 P2P 통신이 불가능한데, 클라이언트는 자신의 Public IP를 확인하기 위해 STUN 서버로 요청을 보내고 서버로부터 자신의 Public IP를 받게 된다. STUN 서버의 특징으로는 가볍고 빠르게 주소를 확인할 수 있다는 점이다.

<img width="850" height="450" alt="image" src="https://github.com/user-attachments/assets/de3a67af-2fa6-4738-8d56-346ce67407be" /><br />

<br />

> TURN(Traversal Using Relays around NAT) 서버

"너희 둘이 만나기 어려우면, 내가 중간에서 메시지를 전해줄게"라는 역할을 한다. STUN 서버로 해결할 수 없는 상황에서 사용되며, 일부 NAT 구성에서는 외부 서버와의 직접적인 P2P 연결을 허용하지 않는 경우 완벽한 중계 서비스를 제공한다. 다만 상대적으로 느리고 리소스를 많이 사용한다는 단점이 있다.

<img width="850" height="450" alt="image" src="https://github.com/user-attachments/assets/6f410f23-2d1e-4682-bbd8-638607c037bc" /><br />

<br />

WebRTC는 보통 "먼저 STUN으로 해볼까? 오 잘되네 이걸로 가자!"라는 방식으로 시도하고, "STUN이 안 되네..? 그럼 TURN한테 부탁하자"라는 식으로 동작한다. 즉, STUN 서버로 먼저 시도하고 안 되면 TURN 서버로 시도하는 것이다.

```javascript
const peerConnection = new RTCPeerConnection({
  iceServers: [
    { urls: 'stun:stun.l.google.com:19302' }, // STUN 서버
    {
      urls: 'turn:your-turn-server.com',      // TURN 서버
      username: '유저네임',
      credential: '비밀번호'
    }
  ]
});
```

<br />

---

<br />

## P2P 연결의 한계와 해결 방안

P2P 연결은 WebRTC의 기본이지만 참가자가 많아지면 과부하가 오기 시작한다. 만약 N명이 참여하면 N(N-1)/2개의 연결이 필요하기 때문에 CPU에 과부하가 올 가능성이 매우 높다. 대신 P2P 구현은 서버에 별도의 부하가 없고 피어 간의 직접적인 연결로 실시간성이 보장된다는 장점이 있어, 매우 적은 사용자들만 필요로 할 때 사용되는 방식이다.

```mermaid
graph TD
    subgraph "순수 P2P (4명 참여)"
        A1[참가자 A] ---|연결| B1[참가자 B]
        A1 ---|연결| C1[참가자 C]
        A1 ---|연결| D1[참가자 D]
        B1 ---|연결| C1
        B1 ---|연결| D1
        C1 ---|연결| D1
    end
```

<br />

### SFU (Selective Forwarding Unit)

SFU는 영리한 미디어 라우터라고 생각하면 된다. 미디어 간의 트래픽을 중계하는 중앙 서버이며 서버와 클라이언트 간의 피어를 연결한다. 각 참가자로부터 하나의 스트림만 받아서 필요한 곳에 전달하는 방식으로, A가 영상을 SFU로 한 번만 전송하면 SFU가 이 영상을 B, C, D에게 각각 전달한다. 따라서 A는 업로드를 한 번만 하면 된다. 참가자들의 대역폭과 성능에 따라 영상 품질을 조절할 수 있으며, 확장성이 뛰어나고 지연 시간도 비교적 짧다는 장점이 있다. 그래서 1:N 형식 또는 소규모 N:M 형식의 실시간 스트리밍이 필요한 상황에서 주로 채택된다.

```mermaid
graph TD
    subgraph "SFU 방식"
        A2[참가자 A] -->|업로드 1번| S[SFU 서버]
        B2[참가자 B] -->|업로드 1번| S
        C2[참가자 C] -->|업로드 1번| S
        D2[참가자 D] -->|업로드 1번| S
        S -->|선택적 전달| A2
        S -->|선택적 전달| B2
        S -->|선택적 전달| C2
        S -->|선택적 전달| D2
    end
```

<br />

### MCU (Multipoint Control Unit)

MCU는 영상을 받아서 섞은 다음 하나의 스트림으로 만들어 보내는 방식이다. A, B, C가 각자의 영상을 MCU로 보내면, MCU가 이 영상들을 하나의 스트림으로 만들어서 통합된 스트림을 모든 참가자에게 보내준다. 클라이언트에 부담이 가장 적고 일관된 경험을 제공하지만 서버 리소스를 가장 많이 사용한다. 그리고 최대 단점으로는 WebRTC의 최대 장점인 실시간성이 보장되지 않을 수 있다는 점이다.


```mermaid
graph TD
    subgraph "MCU 방식"
        A3[참가자 A] -->|스트림 전송| M[MCU 서버]
        B3[참가자 B] -->|스트림 전송| M
        C3[참가자 C] -->|스트림 전송| M
        D3[참가자 D] -->|스트림 전송| M
        M -->|통합된 하나의 스트림| A3
        M -->|통합된 하나의 스트림| B3
        M -->|통합된 하나의 스트림| C3
        M -->|통합된 하나의 스트림| D3
    end
```

<br />

요약하자면 SFU는 유연하고 확장성이 좋아서 대규모 회의에 적합하고, MCU는 일관된 경험을 제공하고 클라이언트 부담이 적어서 작은 회의나 낮은 성능의 기기에 좋다. 우리가 알고 있는 서비스 중에서 Zoom은 SFU와 MCU의 하이브리드 방식을 사용하고, Google Meet는 SFU 방식을 사용하고 있다.

<br />

---

<br />

## 주요 API

WebRTC는 실시간 통신을 위한 세 가지 핵심 API를 제공한다.

- **MediaStream**: 카메라, 마이크 등 장치에서 데이터 스트림에 접근할 수 있게 해준다.
- **RTCPeerConnection**: 두 클라이언트 간의 음성 및 비디오 데이터를 안전하게 교환할 수 있도록 암호화 및 대역폭 관리를 제공한다.
- **RTCDataChannel**: 일반적인 데이터의 P2P 통신을 지원한다.

<br />

---

<br />

## 주요 용어

- **Data Streams**: 연결지향통신에서 연속적으로 흘러나오는 데이터들의 흐름으로, 데이터의 양이 한정되어 있지 않고 끊임없이 생성되고 변하는 데이터의 흐름을 의미한다.
- **NAT**: 네트워크 주소 변환으로 IP 패킷의 TCP/UDP 포트 숫자와 소스 및 목적지의 IP 주소 등을 재기록하면서 네트워크 트래픽을 주고받는 기술이다.
    <img width="850" height="480" alt="image" src="https://github.com/user-attachments/assets/b826eea2-2285-4cfe-b9f2-3cecdd3efa4a" /><br />
- **SRTP (Secure Real-time Transport Protocol)**: 정보의 신뢰성을 보장하기 위한 TCP보다는 빠른 대용량 전송에 적합한 UDP 기반 프로토콜이다.
- **SCTP (Stream Control Transmission Protocol)**: 파일의 경우 조금이라도 빠진 내용이 있으면 파일이 망가지기 때문에 UDP로는 곤란하다. UDP 기반이지만 TCP와 유사하게 신뢰성을 보장하도록 설계되어 있어서 파일 전송에서 사용된다.

<br />

---

<br />

## 참고자료

- [webRTC란 무엇일까요? 주요 개념들 쉽게 설명 해드립니다.](https://yong-nyong.tistory.com/99)
- [WebRTC offer 와 answer 가 뭐지](https://jsilver720.tistory.com/30)
- [알고 있으면 너무 좋은 프론트엔드 웹 기술 : WebRTC](https://www.youtube.com/watch?v=mojydI8Enqw)
- [WebRTC - 클라이언트끼리 소통하기](https://www.youtube.com/watch?v=bWcNEk0H4Y0&t=1s)