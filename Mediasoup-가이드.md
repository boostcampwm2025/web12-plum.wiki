> [!NOTE]
> - 작성자: J032_김동균
> - 작성일: 2026.01.01

<br />

## Mediasoup 이란?

Mediasoup은 SFU 방식으로 동작하는 WebRTC 미디어 서버 라이브러리다. 엔드포인트로부터 오디오 및 비디오 스트림을 수신하여 다른 모든 사용자에게 중계하는 방식으로 작동한다. 각 참가자는 하나의 스트림만 업로드하고 여러 개의 스트림을 받을 수 있으며, 각 수신 엔드포인트는 수신할 스트림과 공간/시간 계층을 선택할 수 있다.

<br />

일반적인 P2P 방식에서는 모든 참가자가 서로에게 직접 연결해야 한다. 예를 들어 4명이 화상 회의를 한다면 6개의 연결(A-B, A-C, A-D, B-C, B-D, C-D)이 필요하지만, Mediasoup을 사용하면 각자 서버에 1개씩만 연결하면 된다.

<br />

MCU와 비교할 때, Mediasoup은 더 나은 성능, 더 높은 처리량, 낮은 지연 시간을 제공한다. 트랜스코딩이나 미디어 혼합을 하지 않기 때문에 확장성이 높고 서버 자원을 훨씬 적게 사용한다. 엔드포인트들은 서로 별도로 미디어를 받기 때문에, 개인화된 레이아웃을 가지고 어떤 스트림을 렌더링하고 어떻게 표시할지 선택할 수 있다.

<br />

---

<br />

## Mediasoup 내부 구조

Mediasoup은 워커(Worker), 라우터(Router), 전송(Transport), 생산자(Producer), 소비자(Consumer)를 관리하는 JavaScript API를 제공하는 Node.js 라이브러리다.

```mermaid
graph TD
    subgraph Host["물리적 호스트"]
        subgraph Worker1["워커 1 (CPU 코어 1)"]
            Router1["라우터 1<br/>(회의실 1)"]
            Router2["라우터 2<br/>(회의실 2)"]
        end
        subgraph Worker2["워커 2 (CPU 코어 2)"]
            Router3["라우터 3<br/>(회의실 3)"]
        end
    end

    Client1[클라이언트 1] -.->|WebRTC| Router1
    Client2[클라이언트 2] -.->|WebRTC| Router1
    Client3[클라이언트 3] -.->|WebRTC| Router3
```

<br />

### Worker

Worker는 단일 CPU 코어에서 실행되는 Mediasoup C++ 서브프로세스를 나타내며, 많은 라우터를 처리할 수 있다. 컴퓨터에 4개의 코어가 있다면 4개의 Worker를 운영할 수 있다.

<br />

### Router

Router는 생산자와 소비자가 오디오/비디오 RTP를 교환하는 공간으로, 여러 사용자의 회의실로 이해할 수 있다. 라우터는 워커에 속하기 때문에 단일 CPU를 사용하며 같은 워커 내 다른 라우터들과 자원을 공유할 수도 있다.

라우터는 SFU처럼 동작한다. 생산자와 소비자 간에 RTP 패킷을 전달하고, 소비자 설정과 네트워크 능력에 따라 어떤 공간 및 시간적 계층을 전달할지 선택한다. 패킷 손실이 발생하면 RTP 패킷 재전송을 생산 엔드포인트에 요청하고, 생산자 엔드포인트에서 패킷을 버퍼로 저장하여 소비자 엔드포인트가 요청하면 재전송한다.

<br />


### Transport

Transport는 미디어를 송수신하기 위한 WebRTC 전송 채널이다. 송수신을 위해 별도의 Transport가 필요하다.

- **Send Transport**: 로컬 미디어를 라우터로 전송
- **Receive Transport**: 라우터로부터 미디어를 수신

<br />

### Producer와 Consumer

- **Producer**: 로컬 미디어 소스(카메라, 마이크)를 라우터로 전송하는 주체
- **Consumer**: 원격 미디어 소스를 라우터로부터 수신하는 주체

한 클라이언트가 동시에 Producer와 Consumer를 모두 가질 수 있다.

<br />

---

<br />

## Mediasoup-client 통신 흐름

클라이언트 측 애플리케이션이 mediasoup-client Device를 사용하여 서버의 mediasoup 라우터에 연결하고 WebRTC를 통해 미디어를 송수신하는 전체 과정을 살펴보자.

```mermaid
sequenceDiagram
    participant Client as 클라이언트 앱
    participant Device as Mediasoup 디바이스
    participant Signal as 시그널링 서버
    participant Router as Mediasoup 라우터

    Note over Client,Router: 1. 디바이스 로딩
    Client->>Signal: 라우터 RTP Capabilities 요청
    Signal->>Router: RTP Capabilities 가져오기
    Router->>Signal: RTP Capabilities 반환
    Signal->>Client: RTP Capabilities 전송
    Client->>Device: device.load(routerRtpCapabilities)

    Note over Client,Router: 2. Transport 생성
    Client->>Signal: Transport 생성 요청
    Signal->>Router: router.createWebRtcTransport()
    Router->>Signal: Transport 파라미터 반환
    Signal->>Client: Transport 파라미터 전송
    Client->>Device: device.createSendTransport()
    Client->>Device: device.createRecvTransport()

    Note over Client,Router: 3. 미디어 생산
    Client->>Client: 미디어 트랙 가져오기 (getUserMedia)
    Client->>Device: transport.produce(track)
    Device->>Signal: Producer 파라미터 전송
    Signal->>Router: transport.produce()
    Router->>Signal: Producer ID 반환
    Signal->>Device: Producer 생성 확인

    Note over Client,Router: 4. 미디어 소비
    Client->>Signal: device.rtpCapabilities 전송
    Signal->>Router: router.canConsume()?
    Router->>Signal: 검증 결과
    Signal->>Router: transport.consume()
    Router->>Signal: Consumer 파라미터 반환
    Signal->>Client: Consumer 파라미터 전송
    Client->>Device: transport.consume()
    Device->>Client: Consumer + 미디어 트랙 반환
```

<br />

### 시그널링과 피어

애플리케이션은 WebSocket을 사용하여 인증된 각 WebSocket 연결을 "피어"와 연결할 수 있다. Mediasoup에는 엄밀히 말해 '피어' 개념이 없지만, 애플리케이션은 특정 사용자 계정, WebSocket 연결, 메타데이터, 그리고 mediasoup 전송자, 생산자, 소비자 집합을 식별하고 연관시킬 수 있는 '피어' 개념을 정의할 수 있다.

<br />

> Mediasoup과 피어의 관계

Mediasoup 라이브러리는 저수준 WebRTC 미디어 처리에 집중하며, "피어"라는 추상화를 제공하지 않는다. 대신 Transport, Producer, Consumer 같은 개별 구성 요소만 제공한다. 하지만 실제 화상 회의 애플리케이션을 구현할 때는 "사용자"라는 단위로 이 모든 것을 관리해야 하므로, 개발자가 직접 피어 개념을 정의한다.

<br />

> 실제 동작 흐름

```mermaid
sequenceDiagram
    participant User as 사용자 A
    participant WS as WebSocket
    participant Peer as Peer 객체
    participant Room as Room
    participant Router as Mediasoup Router

    Note over User,Router: 1. 사용자 입장
    User->>WS: 연결 요청
    WS->>Room: 새 사용자 알림
    Room->>Peer: Peer 객체 생성
    Peer->>Room: Peer 등록

    Note over User,Router: 2. 미디어 송신 설정
    User->>Peer: Transport 생성 요청
    Peer->>Router: createWebRtcTransport()
    Router->>Peer: Transport 반환
    Peer->>Peer: transports.set(id, transport)

    User->>Peer: Producer 생성 (카메라)
    Peer->>Router: transport.produce()
    Router->>Peer: Producer 반환
    Peer->>Peer: producers.set(id, producer)

    Note over User,Router: 3. 다른 사용자의 미디어 수신
    Room->>Peer: 사용자 B의 미디어 전달 요청
    Peer->>Router: transport.consume()
    Router->>Peer: Consumer 반환
    Peer->>Peer: consumers.set(id, consumer)

    Note over User,Router: 4. 사용자 퇴장
    User->>WS: 연결 종료
    WS->>Peer: close()
    Peer->>Peer: 모든 리소스 정리
    Peer->>Room: Peer 제거
    Room->>Room: 다른 사용자에게 알림
```

<br />

> 왜 피어 개념이 필요한가?

1. 한 사용자와 관련된 모든 mediasoup 객체를 한 곳에서 관리
2. 사용자가 나가면 관련된 모든 리소스를 한 번에 정리
3. 각 사용자의 현재 상태(음소거, 비디오 on/off 등)를 쉽게 파악
4. 사용자 정보와 WebRTC 연결을 논리적으로 연결
5. 문제 발생 시 특정 사용자의 모든 연결 상태를 한눈에 확인

<br />

> 피어 없이 구현하면?

```javascript
// 피어 개념 없이 개별 관리 (비추천)
const transports = new Map();        // Transport ID -> Transport
const producers = new Map();         // Producer ID -> Producer
const consumers = new Map();         // Consumer ID -> Consumer
const sockets = new Map();           // Socket ID -> Socket

// 문제: 어떤 Transport가 어떤 사용자의 것인지 알기 어려움
// 문제: 사용자가 나갈 때 어떤 리소스를 정리해야 하는지 찾기 어려움
// 문제: 사용자별 상태 관리가 복잡함
```

이처럼 피어 개념은 Mediasoup의 기술적 구성 요소들을 "사용자" 단위로 추상화하여, 실제 화상 회의 애플리케이션 개발을 훨씬 간편하고 직관적으로 만들어준다.

<br />

### Device Loading

클라이언트 측 애플리케이션은 서버 측 Mediasoup 라우터의 RTP 기능을 제공받아 Mediasoup 장치를 로드한다. 이 과정에서 라우터가 지원하는 코덱, 헤더 확장 등의 정보를 클라이언트가 받아 자신의 기능과 협상할 수 있도록 준비한다.

```mermaid
sequenceDiagram
    participant Client as 클라이언트 앱
    participant Device as Mediasoup 디바이스
    participant Signal as 시그널링 서버
    participant Router as Mediasoup 라우터

    Note over Client,Router: 1. 디바이스 로딩
    Client->>Signal: 라우터 RTP Capabilities 요청
    Signal->>Router: RTP Capabilities 가져오기
    Router->>Signal: RTP Capabilities 반환
    Signal->>Client: RTP Capabilities 전송
    Client->>Device: device.load(routerRtpCapabilities)
```

<br />

### Transport 생성

Mediasoup-client는 송수신을 위해 별도의 WebRTC 전송(Transport)이 필요하다. 일반적으로 클라이언트 애플리케이션은 미디어를 송수신하기 전에 미리 transport를 생성한다.

<br />

**미디어 전송 (Send Transport)**:
1. 서버: `router.createWebRtcTransport()`로 WebRTC 전송 생성
2. 클라이언트: `device.createSendTransport()`로 로컬 전송 생성
3. "connect" 및 "produce" 이벤트 구독 필요

<br />

**미디어 수신 (Receive Transport)**:
1. 서버: `router.createWebRtcTransport()`로 WebRTC 전송 생성
2. 클라이언트: `device.createRecvTransport()`로 로컬 전송 생성
3. "connect" 이벤트 구독 필요

```mermaid
sequenceDiagram
    participant Client as 클라이언트 앱
    participant Device as Mediasoup 디바이스
    participant Signal as 시그널링 서버
    participant Router as Mediasoup 라우터

    Note over Client,Router: 2. Transport 생성
    Client->>Signal: Transport 생성 요청
    Signal->>Router: router.createWebRtcTransport()
    Router->>Signal: Transport 파라미터 반환
    Signal->>Client: Transport 파라미터 전송
    Client->>Device: device.createSendTransport()
    Client->>Device: device.createRecvTransport()
```

<br />

### 미디어 생산 (Producing Media)

Transport가 생성되면, 클라이언트는 여러 오디오 및 비디오 트랙을 생성할 수 있다.

1. `navigator.mediaDevices.getUserMedia()`로 미디어 트랙 획득
2. `transport.produce()`에 대한 첫 호출 시 "connect" 이벤트 발생
3. "produce" 이벤트 발생 → 서버에 매개변수 전송 → 서버 측 Producer 생성
4. 클라이언트 측 Producer 인스턴스 반환

```mermaid
sequenceDiagram
    participant Client as 클라이언트 앱
    participant Device as Mediasoup 디바이스
    participant Signal as 시그널링 서버
    participant Router as Mediasoup 라우터

    Note over Client,Router: 3. 미디어 생산
    Client->>Client: 미디어 트랙 가져오기 (getUserMedia)
    Client->>Device: transport.produce(track)
    Device->>Signal: Producer 파라미터 전송
    Signal->>Router: transport.produce()
    Router->>Signal: Producer ID 반환
    Signal->>Device: Producer 생성 확인
```

<br />

### 미디어 소비 (Consuming Media)

수신 전송이 생성되면, 클라이언트는 여러 오디오 및 비디오 트랙을 소비할 수 있다. 생산과 달리 소비자는 먼저 서버에서 생성되어야 한다.

1. 클라이언트가 `device.rtpCapabilities`를 서버에 전송
2. 서버가 `router.canConsume()`으로 소비 가능 여부 확인
3. 서버 측 Consumer를 `paused: true`로 생성 (권장)
4. 서버가 `transport.consume()`로 Consumer 생성
5. 첫 호출 시 "connect" 이벤트 발생
6. 클라이언트가 `transport.consume()`로 로컬 Consumer 생성
7. 클라이언트 측 Consumer 인스턴스 및 미디어 트랙 반환

```mermaid
sequenceDiagram
    participant Client as 클라이언트 앱
    participant Device as Mediasoup 디바이스
    participant Signal as 시그널링 서버
    participant Router as Mediasoup 라우터

    Note over Client,Router: 4. 미디어 소비
    Client->>Signal: device.rtpCapabilities 전송
    Signal->>Router: router.canConsume()?
    Router->>Signal: 검증 결과
    Signal->>Router: transport.consume()
    Router->>Signal: Consumer 파라미터 반환
    Signal->>Client: Consumer 파라미터 전송
    Client->>Device: transport.consume()
    Device->>Client: Consumer + 미디어 트랙 반환
```

<br />

### DataChannel을 통한 데이터 송수신

영상과 음성 외에도 DataChannel을 통해 텍스트 메시지나 파일을 전송할 수 있다.

```mermaid
graph LR
    Browser1[브라우저 A] -->|DataChannel| DT[Direct Transport]
    DT -->|메시지 중계| Server[Mediasoup 서버]
    Server -->|메시지 중계| DT2[Direct Transport]
    DT2 -->|DataChannel| Browser2[브라우저 B]
```

**데이터 생산**: `transport.produceData()`로 DataProducer 생성
**데이터 소비**: `transport.consumeData()`로 DataConsumer 생성 (서버에서 먼저 생성)

<br />

---

<br />

## 확장성 전략

### 다수의 독립적인 Mediasoup 라우터

```mermaid
graph TD
    subgraph Host["단일 호스트"]
        subgraph W1["워커 1 (CPU 1)"]
            R1["방 1"]
            R2["방 2"]
        end
        subgraph W2["워커 2 (CPU 2)"]
            R3["방 3"]
            R4["방 4"]
        end
    end
```

각 회의실(Router)은 단일 mediasoup 라우터를 사용하며, 단일 CPU를 사용하는 mediasoup 워커는 여러 개의 회의실을 가질 수 있다.

<br />

**성능 지표**: 한 Worker는 일반적으로 총 ~500명 이상의 Consumer를 처리할 수 있다.

**예시 계산**:
- 회의실에 4명, 모두 영상+음성 송수신
- 각 사람이 3명의 영상 수신 → 3명 × 2개(영상+음성) = 6개 Consumer
- 4명 전체 → 4 × 6 = 24개 Consumer

필요한 처리량에 따라 서버 측 애플리케이션은 호스트 내 CPU 코어 수를 넘지 않는 만큼 워커를 실행하고, 그 위에 라우터를 분배해야 한다.

<br />

### One-To-Many Broadcasting

```mermaid
graph TD
    Broadcaster[방송자] -->|Produce| R1[라우터 1]

    R1 -->|pipeToRouter| R2[라우터 2]
    R1 -->|pipeToRouter| R3[라우터 3]

    R2 --> V1[시청자 1-200]
    R3 --> V2[시청자 201-400]
```

단일 방송사 엔드포인트가 오디오와 비디오를 생산하고, 서버 백엔드는 미디어를 수백 또는 수천 명의 시청자에게 실시간으로 스트리밍한다. 뷰어가 200-300명 이상이라면 단일 mediasoup 라우터의 역량을 초과할 수 있다.

<br />

**해결 방법**: `router.pipeToRouter()` API를 사용하여 서로 다른 mediasoup 라우터들을 상호 연결한다.

1. 방송 엔드포인트는 router1에 오디오/비디오를 producer로 생성
2. 서버는 worker2, worker3 등을 생성하고, 각각에 라우터 생성
3. producer를 router1에서 router2, router3로 파이프
4. 시청자는 각자의 라우터에서 producer를 소비

<br />

### 대규모 broadcasting 시 고려사항

수백에서 수천 명의 시청자에게 비디오 스트림을 방송할 때 **키 프레임 요청 문제**가 발생할 수 있다.

<br />

#### 키 프레임(Key Frame)이란?

비디오 스트림에서 키 프레임(I-Frame)은 완전한 이미지를 포함하는 프레임이다. 이후의 프레임들(P-Frame, B-Frame)은 키 프레임을 기준으로 차이만 저장하여 대역폭을 절약한다.

- **키 프레임**: 독립적으로 디코딩 가능한 완전한 프레임 (크기가 큼)
- **델타 프레임**: 이전 프레임과의 차이만 포함 (크기가 작음)

새로운 시청자가 스트림에 접속하면 비디오를 렌더링하기 위해 키 프레임이 필요하다.

<br />

#### 문제 상황

```mermaid
sequenceDiagram
    participant B as 방송자
    participant S as 서버
    participant V1 as 시청자 1
    participant V2 as 시청자 2
    participant V3 as 시청자 3

    B->>S: 비디오 스트림 (키프레임 생성)
    S->>V1: 스트림
    Note over V1: 접속 시 키프레임 요청
    V1->>S: PLI (Picture Loss Indication)
    S->>B: 키프레임 요청
    B->>S: 키프레임 생성 (비트레이트 ↑)

    S->>V2: 스트림
    Note over V2: 접속 시 키프레임 요청
    V2->>S: PLI
    S->>B: 키프레임 요청
    B->>S: 키프레임 생성 (비트레이트 ↑↑)

    S->>V3: 스트림
    Note over V3: 접속 시 키프레임 요청
    V3->>S: PLI
    S->>B: 키프레임 요청
    B->>S: 키프레임 생성 (비트레이트 ↑↑↑)

    Note over B: 인코더 과부하!<br/>비트레이트 2-3배 증가<br/>품질 저하
```

<br />

**시나리오 예시:**
- 방송자가 1Mbps로 스트리밍 중
- 100명의 시청자가 동시에 접속 또는 네트워크 문제로 재접속
- 각 시청자가 키 프레임 요청 (PLI - Picture Loss Indication)
- 방송자의 인코더가 100개의 키 프레임 요청에 대응
- 비트레이트가 2-3Mbps로 급증 → 인코더 과부하 → 품질 저하 → 더 많은 재접속 → 악순환

<br />

#### 해결책: 재인코더(Re-encoder) 아키텍처

```mermaid
graph TB
    subgraph Broadcasting["방송자 영역"]
        B[방송자<br/>원본 스트림 1Mbps]
    end

    subgraph ReEncoder["재인코더 서버"]
        RE[재인코더<br/>키프레임 요청 흡수]
        Cache[키프레임 캐시]
        RE --> Cache
    end

    subgraph Distribution["배포 영역"]
        R1[라우터 1<br/>워커 1]
        R2[라우터 2<br/>워커 2]
        R3[라우터 3<br/>워커 3]
    end

    subgraph Viewers["시청자"]
        V1[시청자 1-500]
        V2[시청자 501-1000]
        V3[시청자 1001-1500]
    end

    B -->|원본 스트림| RE
    RE -->|안정화된 스트림| R1
    RE -->|안정화된 스트림| R2
    RE -->|안정화된 스트림| R3

    R1 --> V1
    R2 --> V2
    R3 --> V3

    V1 -.->|키프레임 요청| R1
    V2 -.->|키프레임 요청| R2
    V3 -.->|키프레임 요청| R3
    R1 -.->|흡수됨| RE
    R2 -.->|흡수됨| RE
    R3 -.->|흡수됨| RE
```

<br />

#### 재인코더의 동작 원리

**1. 원본 스트림 소비**
```javascript
// 재인코더 서버에서 방송자의 스트림을 소비
const consumer = await transport.consume({
  producerId: broadcasterProducerId,
  rtpCapabilities: device.rtpCapabilities
});

// MediaStream 생성
const stream = new MediaStream([consumer.track]);
```

<br />

**2. 재인코딩 및 키프레임 관리**
```javascript
// Canvas를 사용한 재인코딩
const canvas = document.createElement('canvas');
const ctx = canvas.getContext('2d');
const video = document.createElement('video');
video.srcObject = stream;

// 일정 주기로 키프레임 생성 (예: 2초마다)
const KEYFRAME_INTERVAL = 2000; // ms

setInterval(() => {
  // 캔버스에 비디오 프레임 그리기
  ctx.drawImage(video, 0, 0, canvas.width, canvas.height);

  // 캔버스에서 새로운 스트림 생성 (키프레임 포함)
  const reEncodedStream = canvas.captureStream(30);

  // 이 스트림을 여러 라우터로 배포
  distributeToRouters(reEncodedStream);
}, KEYFRAME_INTERVAL);
```

<br />

**3. 여러 라우터로 배포**
```javascript
// 재인코딩된 스트림을 여러 라우터로 파이프
const track = reEncodedStream.getVideoTracks()[0];

// Router 1에 Producer 생성
const producer1 = await transport1.produce({ track });

// Router 1에서 Router 2, 3으로 파이프
await router1.pipeToRouter({
  producerId: producer1.id,
  router: router2
});

await router1.pipeToRouter({
  producerId: producer1.id,
  router: router3
});
```

<br />

#### 재인코더의 이점

| 측면 | 재인코더 없이 | 재인코더 사용 |
|-----|------------|------------|
| **방송자 부하** | 모든 키프레임 요청에 직접 대응 | 단일 스트림만 전송 |
| **비트레이트** | 시청자 증가 시 2-3배 증가 | 일정하게 유지 |
| **품질** | 키프레임 폭증 시 저하 | 안정적 유지 |
| **확장성** | 제한적 (수백 명) | 높음 (수천 명) |
| **키프레임 빈도** | 불규칙 (요청 시) | 규칙적 (2초마다) |

<br />

#### 추가 최적화 전략

**1. 키프레임 캐싱**
```javascript
class KeyFrameCache {
  constructor() {
    this.cache = null;
    this.cacheTime = 0;
    this.CACHE_DURATION = 2000; // 2초
  }

  setKeyFrame(frame) {
    this.cache = frame;
    this.cacheTime = Date.now();
  }

  getKeyFrame() {
    // 캐시가 유효하면 반환
    if (this.cache && (Date.now() - this.cacheTime) < this.CACHE_DURATION) {
      return this.cache;
    }
    return null;
  }

  // 새 시청자가 접속하면 캐시된 키프레임 즉시 전송
  sendCachedKeyFrameToNewViewer(viewer) {
    const keyFrame = this.getKeyFrame();
    if (keyFrame) {
      viewer.send(keyFrame);
    }
  }
}
```

<br />

**2. 적응형 키프레임 간격**
```javascript
class AdaptiveKeyFrameInterval {
  constructor() {
    this.baseInterval = 2000; // 기본 2초
    this.minInterval = 1000;  // 최소 1초
    this.maxInterval = 5000;  // 최대 5초
    this.viewerJoinRate = 0;  // 초당 접속자 수
  }

  calculateInterval() {
    // 접속자가 많으면 간격 줄임, 적으면 간격 늘림
    if (this.viewerJoinRate > 10) {
      return this.minInterval; // 자주 생성
    } else if (this.viewerJoinRate < 1) {
      return this.maxInterval; // 드물게 생성
    }
    return this.baseInterval;
  }

  updateViewerJoinRate(newViewersLastSecond) {
    this.viewerJoinRate = newViewersLastSecond;
  }
}
```

<br />

**3. 다단계 재인코더 (CDN 방식)**
```mermaid
graph TB
    B[방송자] --> RE1[주 재인코더<br/>서울]

    RE1 --> RE2[보조 재인코더<br/>부산]
    RE1 --> RE3[보조 재인코더<br/>대전]
    RE1 --> RE4[보조 재인코더<br/>광주]

    RE2 --> V1[시청자<br/>부산 지역]
    RE3 --> V2[시청자<br/>대전 지역]
    RE4 --> V3[시청자<br/>광주 지역]
```

이렇게 재인코더를 사용하면 방송자는 안정적으로 스트리밍할 수 있고, 수천 명의 시청자에게도 고품질의 방송을 제공할 수 있다.

<br />

---

<br />

## 각 Producer별로 다른 비디오 코덱 사용

웹캠에는 H264, 화면 공유에는 VP8을 사용하는 것이 유용할 때가 있다. mediasoup-client 3.6.0부터는 ProducerOptions의 `codec` 옵션을 사용할 수 있다.

```javascript
// 웹캠은 H264로
const webcamProducer = await sendTransport.produce({
  track: videoTrack,
  codec: device.rtpCapabilities.codecs
    .find((codec) => codec.mimeType.toLowerCase() === 'video/h264')
});

// 화면 공유는 VP8로
const sharingProducer = await sendTransport.produce({
  track: sharingTrack,
  codec: device.rtpCapabilities.codecs
    .find((codec) => codec.mimeType.toLowerCase() === 'video/vp8')
});
```

<br />

---

<br />

## RTP Capabilities 필터링

일부 RTP 헤더 확장은 클라이언트의 동작에 영향을 줄 수 있다. 예를 들어 "urn:3gpp:video-orientation" 확장은 Chrome과 libwebrtc 기반 엔드포인트에서 지원되지만, Firefox나 FFmpeg는 지원하지 않는다.

**문제**: 송신자가 영상을 회전시킬 때 수신자가 이를 인식하지 못하면 영상이 90º 또는 -90º 방향으로 렌더링된다.

**해결**: 특정 헤더 확장을 제거하여 클라이언트가 영상 자체를 회전시켜 전송하도록 설정한다.

```javascript
let routerRtpCapabilities = await mySignaling.request("getRouterRtpCapabilities");

if (supportsVideoOrientationHeaderExtension) {
  routerRtpCapabilities.headerExtensions =
    routerRtpCapabilities.headerExtensions
      .filter((ext) => ext.uri !== 'urn:3gpp:video-orientation');
}

await device.load({ routerRtpCapabilities });
```

<br />

---

<br />

## 이벤트와 생명주기

Mediasoup의 중요한 원칙: **메서드 호출이 자동으로 이벤트를 생성하지 않는다.**

라우터, 전송, 생산자, 소비자에서 `close()`를 호출해도 어떤 이벤트도 발생하지 않는다. 전송, 생산자, 소비자가 클라이언트 또는 서버 측에서 닫히면, 애플리케이션은 상대방에 종료 신호를 보내야 하며, 해당 엔터티에 대해 `close()`를 호출해야 한다.

```javascript
// 로컬에서 Producer 종료
producer.close();

// 서버에 알림 전송 (필수)
await signaling.request('closeProducer', { producerId: producer.id });
```

서버 측 애플리케이션은 다양한 폐쇄 이벤트를 감지하고 클라이언트에 알려야 한다. 클라이언트 또는 서버 측에서 RTP 생산자나 소비자를 일시정지할 때도 마찬가지로, 동작은 상대방에 신호를 보내야 한다.

<br />

---

<br />

## Node.js에서 DataChannel 사용

Node.js 애플리케이션에서 WebRTC 엔드포인트와 DataChannel을 통해 데이터를 주고받으려면 Direct Transport를 사용한다.

```mermaid
graph LR
    WebRTC[WebRTC 엔드포인트] -->|DataChannel| DT[Direct Transport]
    DT -->|DataConsumer| Node[Node.js 앱]
    Node -->|DataProducer| DT
    DT -->|DataChannel| WebRTC
```

**사용 방법**:
1. `router.createDirectTransport()`로 Direct Transport 생성
2. `directTransport.consumeData()`로 DataConsumer 생성하여 데이터 수신
3. `dataConsumer.on('message')` 이벤트로 메시지 처리
4. `directTransport.produceData()`로 DataProducer 생성
5. `dataProducer.send()`로 메시지 전송
