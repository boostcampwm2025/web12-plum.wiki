> [!NOTE]
> - 작성자: J032_김동균
> - 작성일: 2026.01.01

<br />

## 개요

Mediasoup-client는 브라우저 환경에서 mediasoup 라우터에 연결하여 미디어를 송수신하기 위한 클라이언트 측 라이브러리다. WebRTC를 활용하여 오디오, 비디오, 데이터를 실시간으로 주고받을 수 있으며, Device, Transport, Producer, Consumer 등의 핵심 클래스를 제공한다.

```mermaid
graph TD
    MC[mediasoup-client 모듈] --> D[Device]
    D --> ST[Send Transport<br/>송신]
    D --> RT[Receive Transport<br/>수신]
    ST --> P[Producer<br/>생산자]
    ST --> DP[DataProducer<br/>데이터 생산자]
    RT --> C[Consumer<br/>소비자]
    RT --> DC[DataConsumer<br/>데이터 소비자]
```

<br />

---

<br />

## 최상위 모듈 (mediasoupClient)

mediasoup-client 라이브러리의 진입점으로, 전역 유틸리티 함수와 속성을 제공한다.

<br />

### 속성

| 속성 | 타입 | 설명 |
|------|------|------|
| `version` | String | 현재 mediasoup-client의 버전 문자열 |
| `types` | Object | 모든 내보낸 클래스와 TypeScript 타입을 담고 있는 객체 |
| `debug` | Object | 디버깅을 위한 의존성을 프로그래밍 방식으로 제어 |

<br />

### 함수

| 함수 | 파라미터 | 반환값 | 설명 |
|------|----------|--------|------|
| `detectDevice(userAgent, userAgentData)` | `userAgent`: String (optional)<br/>`userAgentData`: Object (optional) | String | 브라우저/기기를 감지하고 핸들러 이름 반환 (Deprecated: `detectDeviceAsync` 사용 권장) |
| `detectDeviceAsync(userAgent)` | `userAgent`: String (optional) | Promise\<String\> | 비동기 방식으로 기기를 감지 |
| `parseScalabilityMode(scalabilityMode)` | `scalabilityMode`: String | Object | webrtc-svc 스펙에 따라 확장성 모드 문자열 파싱 |

<br />

---

<br />

## Device 클래스

Device는 mediasoup 라우터에 연결하여 미디어를 송수신하는 엔드포인트를 나타낸다. 클라이언트 애플리케이션은 Device 인스턴스를 생성하고, 라우터의 RTP 기능을 로드한 후, Transport를 생성하여 미디어를 주고받을 수 있다.

```mermaid
sequenceDiagram
    participant App as 애플리케이션
    participant Device as Device
    participant Router as Mediasoup 라우터

    App->>Device: Device.factory()
    Device->>App: device 인스턴스 반환
    App->>Router: routerRtpCapabilities 요청
    Router->>App: RTP 기능 반환
    App->>Device: device.load(routerRtpCapabilities)
    Device->>Device: 기능 협상
    App->>Device: device.createSendTransport()
    Device->>App: sendTransport 반환
    App->>Device: device.createRecvTransport()
    Device->>App: recvTransport 반환
```

<br />

### 생성

| 메서드 | 파라미터 | 반환값 | 설명 |
|--------|----------|--------|------|
| `Device.factory(options)` *(권장)* | `options`: Object (optional)<br/>- `handlerName`: String<br/>- `handlerFactory`: Function<br/>- `Handler`: Class | Promise\<Device\> | 비동기 팩토리 메서드로 Device 인스턴스 생성 |
| `new Device(options)` *(Deprecated)* | `options`: Object (optional) | Device | Device 인스턴스를 생성하는 생성자 (`Device.factory()` 사용 권장) |

<br />

### 속성

| 속성 | 타입 |  설명 |
|------|------|------|
| `handlerName` | String | 선택된 WebRTC 핸들러 클래스 이름 (브라우저별로 다름) |
| `loaded` | Boolean | Device가 로드되었는지 여부 |
| `rtpCapabilities` | RtpCapabilities | WebRTC와 라우터 RTP 기능이 결합된 객체 (`load()` 호출 후 사용 가능) |
| `sctpCapabilities` | SctpCapabilities | Device의 SCTP 기능 (DataChannel 사용 시 필요) |
| `observer` | EventEmitter | Device 이벤트를 관찰하기 위한 EventEmitter |

<br />

### 메서드

| 메서드 | 파라미터 | 반환값 | 설명 |
|--------|----------|--------|------|
| `load(options)` | `routerRtpCapabilities`: RtpCapabilities<br/>`preferLocalCodecsOrder`: Boolean (optional) | Promise\<void\> | 라우터의 RTP 기능으로 Device 로드 (클라이언트와 라우터 간 코덱 협상 수행) |
| `canProduce(kind)` | `kind`: "audio" \| "video" | Boolean | Device가 지정된 미디어 종류를 생산할 수 있는지 확인 |
| `createSendTransport(options)` | `options`: Object<br/>- `id`: String<br/>- `iceParameters`: IceParameters<br/>- `iceCandidates`: IceCandidate[]<br/>- `dtlsParameters`: DtlsParameters<br/>- `sctpParameters`: SctpParameters (optional)<br/>- `iceServers`: RTCIceServer[] (optional)<br/>- `appData`: Object (optional) | Transport | 미디어 전송을 위한 WebRTC Transport 생성 |
| `createRecvTransport(options)` | `options`: Object (createSendTransport와 동일) | Transport | 미디어 수신을 위한 WebRTC Transport 생성 |

<br />

### Observer 이벤트

| 이벤트 | 파라미터 | 설명 |
|--------|----------|------|
| `newtransport` | `transport`: Transport | 새로운 Transport가 생성될 때 발생 |

<br />

---

<br />

## Transport 클래스

Transport는 WebRtcTransport의 로컬 측면을 나타내며, Producer/Consumer를 통해 미디어 교환을 관리한다. Send Transport는 미디어를 전송하고, Receive Transport는 미디어를 수신한다.

```mermaid
graph LR
    subgraph "송신 Transport"
        ST[Send Transport] --> P1[Producer 1<br/>오디오]
        ST --> P2[Producer 2<br/>비디오]
        ST --> DP[DataProducer]
    end

    subgraph "수신 Transport"
        RT[Receive Transport] --> C1[Consumer 1<br/>오디오]
        RT --> C2[Consumer 2<br/>비디오]
        RT --> DC[DataConsumer]
    end

    P1 -.->|RTP| Router[Mediasoup 라우터]
    P2 -.->|RTP| Router
    DP -.->|SCTP| Router
    Router -.->|RTP| C1
    Router -.->|RTP| C2
    Router -.->|SCTP| DC
```

<br />

### 속성

| 속성 | 타입 | 설명 |
|------|-----|------|
| `id` | String | 서버 측 Transport와 일치하는 Transport 식별자 |
| `closed` | Boolean | Transport가 닫혔는지 여부 |
| `direction` | "send" \| "recv" | Transport의 방향 |
| `iceGatheringState` | RTCIceGatheringState | 현재 ICE 수집 상태 ("new", "gathering", "complete") |
| `connectionState` | RTCPeerConnectionState | 현재 RTCPeerConnection 상태 ("new", "connecting", "connected", "failed", "disconnected", "closed") |
| `appData` | Object | 사용자 정의 애플리케이션 데이터를 저장하는 객체 |
| `observer` | EventEmitter | Transport 이벤트를 관찰하기 위한 EventEmitter |

<br />

### 메서드

| 메서드 | 파라미터 | 반환값 | 설명 |
|--------|----------|--------|------|
| `close()` | - | void | Transport와 모든 관련된 Producer/Consumer 닫기 |
| `getStats()` | - | Promise\<RTCStatsReport\> | 기본 PeerConnection의 RTCStatsReport 반환 (연결 품질 모니터링) |
| `restartIce(options)` | `iceParameters`: IceParameters | Promise\<void\> | 새로운 ICE 매개변수로 ICE 재시작 (연결 끊김 복구) |
| `updateIceServers(options)` | `iceServers`: RTCIceServer[] | Promise\<void\> | TURN 서버 목록 업데이트 |
| `produce(options)` | `track`: MediaStreamTrack<br/>`encodings`: RTCRtpEncodingParameters[] (optional)<br/>`codecOptions`: ProducerCodecOptions (optional)<br/>`codec`: RtpCodecCapability (optional)<br/>`stopTracks`: Boolean (optional)<br/>`disableTrackOnPause`: Boolean (optional)<br/>`zeroRtpOnPause`: Boolean (optional)<br/>`appData`: Object (optional) | Promise\<Producer\> | 오디오/비디오 트랙을 라우터로 전송 |
| `consume(options)` | `id`: String<br/>`producerId`: String<br/>`kind`: "audio" \| "video"<br/>`rtpParameters`: RtpParameters<br/>`appData`: Object (optional) | Promise\<Consumer\> | 라우터로부터 오디오/비디오 트랙 수신 |
| `produceData(options)` | `ordered`: Boolean (optional, default: true)<br/>`maxPacketLifeTime`: Number (optional)<br/>`maxRetransmits`: Number (optional)<br/>`label`: String (optional)<br/>`protocol`: String (optional)<br/>`appData`: Object (optional) | Promise\<DataProducer\> | DataChannel을 통해 데이터 전송 |
| `consumeData(options)` | `id`: String<br/>`dataProducerId`: String<br/>`sctpStreamParameters`: SctpStreamParameters<br/>`label`: String (optional)<br/>`protocol`: String (optional)<br/>`appData`: Object (optional) | Promise\<DataConsumer\> | DataChannel을 통해 데이터 수신 |

<br />

### 이벤트

| 이벤트 | 파라미터 | 설명 |
|--------|----------|------|
| `connect` | `{ dtlsParameters }`, `callback`, `errback` | ICE+DTLS 연결 설정 시 발생 (서버에 Transport 연결 정보 전송 필요) |
| `produce` | `{ kind, rtpParameters, appData }`, `callback`, `errback` | Producer 생성 전 발생 (서버 측 Producer 생성 필요) |
| `producedata` | `{ sctpStreamParameters, label, protocol, appData }`, `callback`, `errback` | Data Producer 생성 전 발생 |
| `icegatheringstatechange` | `iceGatheringState`: RTCIceGatheringState | ICE 수집 상태 변경 시 발생 |
| `icecandidateerror` | `event`: RTCPeerConnectionIceErrorEvent | STUN/TURN 협상 오류 시 발생 |
| `connectionstatechange` | `connectionState`: RTCPeerConnectionState | 연결 상태 변경 시 발생 (연결 품질 모니터링) |

<br />

### Observer 이벤트

| 이벤트 | 파라미터 | 설명 |
|--------|----------|------|
| `close` | - | Transport가 닫힐 때 |
| `newproducer` | `producer`: Producer | 새 Producer가 생성될 때 |
| `newconsumer` | `consumer`: Consumer | 새 Consumer가 생성될 때 |
| `newdataproducer` | `dataProducer`: DataProducer | 새 Data Producer가 생성될 때 |
| `newdataconsumer` | `dataConsumer`: DataConsumer | 새 Data Consumer가 생성될 때 |

<br />

---

<br />

## Producer 클래스

Producer는 라우터로 전송되는 오디오 또는 비디오 소스를 나타낸다. 로컬 미디어 트랙(예: 카메라, 마이크)을 캡처하여 다른 참가자에게 전송할 때 사용된다.

<br />

### 속성

| 속성 | 타입 | 설명 |
|------|------|------|
| `id` | String | Producer 식별자 (서버 측 Producer와 매칭) |
| `closed` | Boolean | Producer가 닫혔는지 여부 |
| `kind` | "audio" \| "video" | 미디어 종류 |
| `rtpSender` | RTCRtpSender | 연결된 RTCRtpSender 인스턴스 |
| `track` | MediaStreamTrack | 전송 중인 MediaStreamTrack |
| `rtpParameters` | RtpParameters | RTP 전송 매개변수 |
| `paused` | Boolean | 일시정지 상태 |
| `maxSpatialLayer` | Number | 가장 높은 simulcast 스트림 인덱스 |
| `appData` | Object | 사용자 정의 애플리케이션 데이터 객체 |
| `observer` | EventEmitter | Producer 이벤트를 관찰하기 위한 EventEmitter |

<br />

### 메서드

| 메서드 | 파라미터 | 반환값 | 설명 |
|--------|----------|--------|------|
| `close()` | - | void | Producer를 닫고 트랙 중지 |
| `getStats()` | - | Promise\<RTCStatsReport\> | RTCRtpSender의 RTCStatsReport 반환 |
| `pause()` | - | Promise\<void\> | Producer 일시정지 (RTP 전송 중단) |
| `resume()` | - | Promise\<void\> | Producer 재개 (RTP 전송 재시작) |
| `replaceTrack(options)` | `track`: MediaStreamTrack | Promise\<void\> | 재협상 없이 현재 트랙 교체 (카메라 전환 시 유용) |
| `setMaxSpatialLayer(spatialLayer)` | `spatialLayer`: Number | Promise\<void\> | 전송되는 가장 높은 simulcast 스트림 제한 |
| `setRtpEncodingParameters(params)` | `params`: RTCRtpEncodingParameters | Promise\<void\> | 모든 RTP 인코딩에 매개변수 추가 |

<br />

### 이벤트

| 이벤트 | 파라미터 | 설명 |
|--------|----------|------|
| `transportclose` | - | 부모 Transport가 닫힐 때 발생 |
| `trackended` | - | 오디오/비디오 트랙이 외부에서 종료될 때 발생 |

<br />

### Observer 이벤트

| 이벤트 | 파라미터 | 설명 |
|--------|----------|------|
| `close` | - | Producer가 닫힐 때 |
| `pause` | - | Producer가 일시정지될 때 |
| `resume` | - | Producer가 재개될 때 |
| `trackended` | - | 트랙이 외부에서 종료될 때 |

<br />

---

<br />

## Consumer 클래스

Consumer는 라우터로부터 수신하는 원격 오디오 또는 비디오 소스를 나타낸다. 다른 참가자의 미디어를 수신하여 재생할 때 사용된다.

<br />

### 속성

| 속성 | 타입 | 설명 |
|------|------|------|
| `id` | String | Consumer 식별자 |
| `producerId` | String | 연결된 Producer의 식별자 |
| `closed` | Boolean | Consumer가 닫혔는지 여부 |
| `kind` | "audio" \| "video" | 미디어 종류 |
| `rtpReceiver` | RTCRtpReceiver | 연결된 RTCRtpReceiver 인스턴스 |
| `track` | MediaStreamTrack | 원격 MediaStreamTrack |
| `rtpParameters` | RtpParameters | RTP 수신 매개변수 |
| `paused` | Boolean | 일시정지 상태 |
| `appData` | Object | 사용자 정의 애플리케이션 데이터 객체 |
| `observer` | EventEmitter | Consumer 이벤트를 관찰하기 위한 EventEmitter |

<br />

### 메서드

| 메서드 | 파라미터 | 반환값 | 설명 |
|--------|----------|--------|------|
| `close()` | - | void | Consumer 닫기 |
| `getStats()` | - | Promise\<RTCStatsReport\> | RTCRtpReceiver의 RTCStatsReport 반환 |
| `pause()` | - | Promise\<void\> | Consumer 일시정지 (track.enabled를 false로 설정) |
| `resume()` | - | Promise\<void\> | Consumer 재개 (track.enabled를 true로 설정) |

<br />

### 이벤트

| 이벤트 | 파라미터 | 설명 |
|--------|----------|------|
| `transportclose` | - | 부모 Transport가 닫힐 때 발생 |
| `trackended` | - | 수신된 트랙이 종료될 때 발생 |

<br />

### Observer 이벤트

| 이벤트 | 파라미터 | 설명 |
|--------|----------|------|
| `close` | - | Consumer가 닫힐 때 |
| `pause` | - | Consumer 또는 Producer가 일시정지될 때 |
| `resume` | - | Consumer 또는 Producer가 재개될 때 |
| `trackended` | - | 트랙이 외부에서 종료될 때 |

<br />

---

<br />

## DataProducer 클래스

DataProducer는 DataChannel을 통해 라우터로 전송되는 데이터 소스를 나타낸다. 채팅 메시지, 파일 전송, 게임 상태 등의 임의 데이터를 전송할 때 사용된다.

<br />

### 속성

| 속성 | 타입 | 설명 |
|------|------|------|
| `id` | String | Data Producer 식별자 |
| `closed` | Boolean | 닫힘 상태 |
| `sctpStreamParameters` | SctpStreamParameters | SCTP 스트림 매개변수 |
| `readyState` | RTCDataChannelState | DataChannel의 준비 상태 ("connecting", "open", "closing", "closed") |
| `label` | String | DataChannel 레이블 |
| `protocol` | String | DataChannel 서브 프로토콜 |
| `bufferedAmount` | Number | 대기 중인 애플리케이션 데이터 바이트 수 |
| `bufferedAmountLowThreshold` | Number | - | 낮은 버퍼량 임계값 (이 값 이하로 떨어지면 `bufferedamountlow` 이벤트 발생) |
| `appData` | Object | 사용자 정의 애플리케이션 데이터 객체 |
| `observer` | EventEmitter | Data Producer 이벤트를 관찰하기 위한 EventEmitter |

<br />

### 메서드

| 메서드 | 파라미터 | 반환값 | 설명 |
|--------|----------|--------|------|
| `close()` | - | void | Data Producer 닫기 |
| `send(data)` | `data`: String \| Blob \| ArrayBuffer \| ArrayBufferView | void | DataChannel을 통해 데이터 전송 |

<br />

### 이벤트

| 이벤트 | 파라미터 | 설명 |
|--------|----------|------|
| `transportclose` | - | 부모 Transport가 닫힐 때 발생 |
| `open` | - | 기본 DataChannel이 열릴 때 발생 |
| `error` | `error`: Error | DataChannel 연결 실패 시 발생 |
| `close` | - | DataChannel이 닫힐 때 발생 |
| `bufferedamountlow` | - | 버퍼량이 임계값 이하로 떨어질 때 발생 |

<br />

### Observer 이벤트

| 이벤트 | 파라미터 | 설명 |
|--------|----------|------|
| `close` | - | Data Producer가 닫힐 때 |

<br />

---

<br />

## DataConsumer 클래스

DataConsumer는 DataChannel을 통해 라우터로부터 수신하는 데이터 소스를 나타낸다. 다른 참가자로부터 전송된 데이터를 수신할 때 사용된다.

<br />

### 속성

| 속성 | 타입 | 설명 |
|------|------|------|
| `id` | String | Data Consumer 식별자 |
| `dataProducerId` | String | 연결된 Data Producer의 식별자 |
| `closed` | Boolean | 닫힘 상태 |
| `sctpStreamParameters` | SctpStreamParameters | SCTP 스트림 매개변수 |
| `readyState` | RTCDataChannelState | DataChannel의 준비 상태 ("connecting", "open", "closing", "closed") |
| `label` | String | DataChannel 레이블 |
| `protocol` | String | DataChannel 서브 프로토콜 |
| `binaryType` | "blob" \| "arraybuffer" | 수신된 바이너리 데이터의 타입 |
| `appData` | Object | 사용자 정의 애플리케이션 데이터 객체 |
| `observer` | EventEmitter | Data Consumer 이벤트를 관찰하기 위한 EventEmitter |

<br />

### 메서드

| 메서드 | 파라미터 | 반환값 | 설명 |
|--------|----------|--------|------|
| `close()` | - | void | Data Consumer 닫기 |

<br />

### 이벤트

| 이벤트 | 파라미터 | 설명 |
|--------|----------|------|
| `transportclose` | - | 부모 Transport가 닫힐 때 발생 |
| `open` | - | 기본 DataChannel이 열릴 때 발생 |
| `error` | `error`: Error | DataChannel 연결 실패 시 발생 |
| `close` | - | DataChannel이 닫힐 때 발생 |
| `message` | `data`: String \| Blob \| ArrayBuffer | DataChannel 메시지를 수신했을 때 발생 (이벤트 객체의 `data` 속성에 수신된 데이터 포함) |

<br />

### Observer 이벤트

| 이벤트 | 파라미터 | 설명 |
|--------|----------|------|
| `close` | - | Data Consumer가 닫힐 때 |

<br />

---

<br />

## Observer API

대부분의 엔티티는 `observer` 속성(Node.js EventEmitter)을 노출하여 서드파티 라이브러리 모니터링을 지원한다. 이를 통해 애플리케이션이 직접 사용하지 않아도 Transport, Producer, Consumer의 생성/종료 및 상태 변화를 추적할 수 있다.

<br />

Observer API는 주로 다음과 같은 경우에 유용하다:

- 애플리케이션 로직과 분리된 모니터링 시스템 구축
- 통계 수집 및 분석
- 디버깅 및 로깅
- 서드파티 라이브러리 통합

```javascript
// Device observer 예제
device.observer.on('newtransport', (transport) => {
  console.log('New transport created:', transport.id);

  // Transport observer
  transport.observer.on('newproducer', (producer) => {
    console.log('New producer created:', producer.id);
  });

  transport.observer.on('newconsumer', (consumer) => {
    console.log('New consumer created:', consumer.id);
  });
});
```

<br />

---

<br />

## 사용 예제

### Device 생성 및 로드

```javascript
import * as mediasoupClient from 'mediasoup-client';

// Device 생성
const device = await mediasoupClient.Device.factory();

// 서버로부터 라우터 RTP 기능 가져오기
const routerRtpCapabilities = await signaling.request('getRouterRtpCapabilities');

// Device 로드
await device.load({ routerRtpCapabilities });

console.log('Device loaded:', device.loaded);
console.log('Can produce audio:', device.canProduce('audio'));
console.log('Can produce video:', device.canProduce('video'));
```

<br />

### Transport 생성 및 연결

```javascript
// Send Transport 생성
const sendTransport = device.createSendTransport({
  id: transportInfo.id,
  iceParameters: transportInfo.iceParameters,
  iceCandidates: transportInfo.iceCandidates,
  dtlsParameters: transportInfo.dtlsParameters
});

// Connect 이벤트 처리
sendTransport.on('connect', async ({ dtlsParameters }, callback, errback) => {
  try {
    // 서버에 DTLS 매개변수 전송
    await signaling.request('connectTransport', {
      transportId: sendTransport.id,
      dtlsParameters
    });
    callback();
  } catch (error) {
    errback(error);
  }
});

// Produce 이벤트 처리
sendTransport.on('produce', async ({ kind, rtpParameters }, callback, errback) => {
  try {
    // 서버에서 Producer 생성
    const { id } = await signaling.request('produce', {
      transportId: sendTransport.id,
      kind,
      rtpParameters
    });
    callback({ id });
  } catch (error) {
    errback(error);
  }
});
```

<br />

### Producer 생성

```javascript
// 카메라 및 마이크 접근
const stream = await navigator.mediaDevices.getUserMedia({
  audio: true,
  video: true
});

// 비디오 Producer 생성
const videoProducer = await sendTransport.produce({
  track: stream.getVideoTracks()[0],
  encodings: [
    { maxBitrate: 100000 },
    { maxBitrate: 300000 },
    { maxBitrate: 900000 }
  ],
  codecOptions: {
    videoGoogleStartBitrate: 1000
  }
});

// 오디오 Producer 생성
const audioProducer = await sendTransport.produce({
  track: stream.getAudioTracks()[0]
});

console.log('Video producer created:', videoProducer.id);
console.log('Audio producer created:', audioProducer.id);
```

<br />

### Consumer 생성

```javascript
// Receive Transport 생성 (위의 Send Transport와 유사)
const recvTransport = device.createRecvTransport({ ... });

// Consumer 생성
const consumer = await recvTransport.consume({
  id: consumerInfo.id,
  producerId: consumerInfo.producerId,
  kind: consumerInfo.kind,
  rtpParameters: consumerInfo.rtpParameters
});

// 수신된 트랙을 비디오 엘리먼트에 연결
const videoElement = document.getElementById('remoteVideo');
const stream = new MediaStream();
stream.addTrack(consumer.track);
videoElement.srcObject = stream;

// Consumer 이벤트 처리
consumer.on('trackended', () => {
  console.log('Remote track ended');
});
```

<br />

### DataChannel 사용

```javascript
// DataProducer 생성
const dataProducer = await sendTransport.produceData({
  ordered: true,
  label: 'chat',
  protocol: 'chat-protocol'
});

// 데이터 전송
dataProducer.send('Hello, World!');
dataProducer.send(JSON.stringify({ type: 'message', content: 'Hi!' }));

// DataConsumer 생성
const dataConsumer = await recvTransport.consumeData({
  id: dataConsumerInfo.id,
  dataProducerId: dataConsumerInfo.dataProducerId,
  sctpStreamParameters: dataConsumerInfo.sctpStreamParameters
});

// 메시지 수신
dataConsumer.on('message', (data) => {
  console.log('Received message:', data);
});
```
