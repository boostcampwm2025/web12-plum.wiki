> [!NOTE]
> - 작성자: J017_곽윤철
> - 작성일: 2026.01.27

<br />

## 1. Web Worker의 기본 개념

### 1.1 왜 필요한가?

<div align="center">
<img width="800" alt="image" src="https://github.com/user-attachments/assets/124f0e3b-2a70-4ac1-a5f1-ab1709e3f1a1" />
</div>

JavaScript는 단일 스레드(Single Thread) 언어입니다. 브라우저의 메인 스레드에서 모든 작업(UI 렌더링, 이벤트 처리, JavaScript 실행)이 순차적으로 실행됩니다. 무거운 연산이 실행되면 UI가 멈추는(blocking) 현상이 발생합니다.

```jsx
// 메인 스레드를 블로킹하는 예시
function heavyCalculation() {
  let result = 0;
  for (let i = 0; i < 10000000000; i++) {
    result += i;
  }
  return result;
}

// 이 함수 실행 중에는 버튼 클릭, 스크롤 등 모든 UI가 멈춥니다
const answer = heavyCalculation();

```

<div align="center">
<img width="800" alt="image" src="https://github.com/user-attachments/assets/aab74c66-e0bf-44e3-b483-9f16456d6275" />
</div>

Web Worker는 **별도의 백그라운드 스레드**를 생성하여 메인 스레드를 블로킹하지 않고 무거운 작업을 처리할 수 있게 해줍니다.

### 1.2 Web Worker의 특징

- **진정한 멀티스레딩**: setTimeout이나 Promise와 달리 실제로 별도 스레드에서 동작
- **DOM 접근 불가**: Worker 내부에서는 `window`, `document`, `DOM API` 사용 불가
- **제한된 API**: `navigator`, `location`(읽기 전용), `XMLHttpRequest`, `fetch` 등만 사용 가능
- **메시지 기반 통신**: 메인 스레드와 Worker는 `postMessage()`와 `onmessage`로 통신
- **별도의 전역 스코프**: Worker는 `WorkerGlobalScope`를 가지며 메인 스레드와 격리됨

## 2. Web Worker의 종류

### 2.1 Dedicated Worker (전용 워커)

가장 기본적인 형태로, 생성한 스크립트에서만 접근 가능합니다.

```jsx
// main.js (메인 스레드)
const worker = new Worker('worker.js');

worker.postMessage({ type: 'START', data: [1, 2, 3] });

worker.onmessage = function(event) {
  console.log('Worker로부터 받은 데이터:', event.data);
};

worker.onerror = function(error) {
  console.error('Worker 에러:', error.message);
};

```

```jsx
// worker.js (Worker 스레드)
self.onmessage = function(event) {
  console.log('메인 스레드로부터 받은 데이터:', event.data);

  // 무거운 작업 수행
  const result = heavyComputation(event.data.data);

  // 결과를 메인 스레드로 전송
  self.postMessage({ result: result });
};

function heavyComputation(data) {
  // 복잡한 연산...
  return data.reduce((a, b) => a + b, 0);
}

```

### 2.2 Shared Worker (공유 워커)

여러 브라우저 컨텍스트(탭, iframe, 다른 Worker)에서 **공유**할 수 있는 워커입니다.

```jsx
// main.js
const sharedWorker = new SharedWorker('shared-worker.js');

sharedWorker.port.start(); // 포트 시작

sharedWorker.port.postMessage('Hello from tab 1');

sharedWorker.port.onmessage = function(event) {
  console.log('Shared Worker 응답:', event.data);
};

```

```jsx
// shared-worker.js
const connections = [];

self.onconnect = function(event) {
  const port = event.ports[0];
  connections.push(port);

  port.onmessage = function(e) {
    console.log('메시지 받음:', e.data);

    // 모든 연결된 포트에 브로드캐스트
    connections.forEach(p => {
      p.postMessage(`브로드캐스트: ${e.data}`);
    });
  };

  port.start();
};
```

### 2.3 Service Worker

네트워크 요청을 가로채고 캐싱을 관리하는 특수한 Worker로, PWA의 핵심 기술

## 3. Web Worker 생성 방법

### 3.1 별도 파일로 생성 (일반적인 방법)

```jsx
const worker = new Worker('worker.js');
```

### 3.2 Inline Worker (Blob URL 사용)

별도 파일 없이 코드를 문자열로 작성하여 Worker 생성:

```jsx
const workerCode = `
  self.onmessage = function(e) {
    const result = e.data * 2;
    self.postMessage(result);
  };
`;

const blob = new Blob([workerCode], { type: 'application/javascript' });
const workerUrl = URL.createObjectURL(blob);
const worker = new Worker(workerUrl);

worker.postMessage(10);
worker.onmessage = (e) => console.log('결과:', e.data); // 20

```

### 3.3 Module Worker (ES6 모듈 지원)

```jsx
const worker = new Worker('worker.js', { type: 'module' });
```

```jsx
// worker.js
import { heavyFunction } from './utils.js';

self.onmessage = function(e) {
  const result = heavyFunction(e.data);
  self.postMessage(result);
};
```

## 4. 메시지 통신 상세

### 4.1 구조화된 복제 (Structured Clone)

Worker와 메인 스레드 간 데이터 전송 시 **구조화된 복제 알고리즘**을 사용합니다.

**복제 가능한 타입:**

- 원시값 (string, number, boolean, null, undefined)
- Object, Array
- Date, RegExp, Map, Set
- ArrayBuffer, Blob, File
- ImageData

**복제 불가능한 타입:**

- Function
- DOM 노드
- Error 객체 (일부 브라우저에서만 가능)
- Symbol

```jsx
// 가능
worker.postMessage({
  name: 'Yundogi',
  data: [1, 2, 3],
  date: new Date(),
  buffer: new ArrayBuffer(8)
});

// 불가능 - Error 발생
worker.postMessage({
  callback: function() { console.log('test'); } // ❌
});

```

### 4.2 Transferable Objects (소유권 이전)

큰 데이터(ArrayBuffer 등)를 복사 없이 **소유권을 이전**하여 성능을 향상시킬 수 있습니다.

```jsx
const buffer = new ArrayBuffer(1024 * 1024 * 100); // 100MB
const uint8Array = new Uint8Array(buffer);

// 복사 방식 (느림, 메모리 2배 사용)
worker.postMessage(uint8Array);

// 소유권 이전 방식 (빠름, 메모리 1배만 사용)
worker.postMessage(uint8Array, [uint8Array.buffer]);

// 이제 메인 스레드에서는 buffer를 사용할 수 없음
console.log(buffer.byteLength); // 0

```

**Transferable한 객체:**

- ArrayBuffer
- MessagePort
- ImageBitmap
- OffscreenCanvas

## 5. Worker 내부에서 사용 가능한 API

### 5.1 사용 가능한 전역 객체 및 API

```jsx
// worker.js 내부

// 전역 객체
self; // Worker 자신을 가리킴 (window 대신)
location; // 읽기 전용
navigator;

// 네트워크
fetch('https://api.example.com/data');
new XMLHttpRequest();
new WebSocket('ws://example.com');

// 타이머
setTimeout(() => {}, 1000);
setInterval(() => {}, 1000);

// 데이터 처리
atob(), btoa(); // Base64 인코딩/디코딩
crypto; // 암호화 API

// 다른 Worker 생성
const subWorker = new Worker('sub-worker.js');

// 스크립트 가져오기
importScripts('library1.js', 'library2.js');

```

### 5.2 사용 불가능한 API

```jsx
// worker.js 내부 - 모두 에러 발생

window; // ❌ undefined
document; // ❌ undefined
document.querySelector(); // ❌
localStorage; // ❌
alert(); // ❌

```

## 6. importScripts() - 외부 라이브러리 로드

Worker 내부에서 외부 스크립트를 동기적으로 로드:

```jsx
// worker.js
importScripts(
  'https://cdn.jsdelivr.net/npm/lodash@4.17.21/lodash.min.js',
  'utils.js'
);

self.onmessage = function(e) {
  // lodash 사용 가능
  const result = _.uniq(e.data);
  self.postMessage(result);
};

```

**주의사항:**

- 동기적으로 실행되므로 로드가 완료될 때까지 Worker 실행이 멈춤
- CORS 정책을 따름 (다른 도메인의 스크립트는 CORS 허용 필요)

## 7. Worker 종료

### 7.1 메인 스레드에서 종료

```jsx
const worker = new Worker('worker.js');

// Worker 즉시 종료
worker.terminate();

// 종료 후에는 재사용 불가, 새로 생성해야 함

```

### 7.2 Worker 내부에서 자체 종료

```jsx
// worker.js
self.onmessage = function(e) {
  if (e.data === 'STOP') {
    self.close(); // Worker 자체 종료
  }
};

```

## 8. 에러 처리

```jsx
const worker = new Worker('worker.js');

// 에러 이벤트 리스너
worker.onerror = function(error) {
  console.error('파일명:', error.filename);
  console.error('라인:', error.lineno);
  console.error('메시지:', error.message);

  // 에러 전파 방지
  error.preventDefault();
};

// 처리되지 않은 에러 (unhandled rejection 등)
worker.onmessageerror = function(error) {
  console.error('메시지 역직렬화 에러:', error);
};

```

```jsx
// worker.js
self.onerror = function(error) {
  console.error('Worker 내부 에러:', error);
  return true; // 에러 전파 방지
};

```

## 9. 디버깅

### Chrome DevTools에서 Worker 디버깅

1. DevTools 열기 (F12)
2. Sources 탭 → Threads 패널에서 Worker 선택
3. Breakpoint 설정 및 일반 JavaScript와 동일하게 디버깅 가능
4. Console에서 Worker 컨텍스트 선택하여 로그 확인

```jsx
// worker.js
console.log('Worker 시작됨'); // Worker 컨텍스트의 콘솔에 출력
debugger; // 브레이크포인트 설정 가능
```

## 10. 적절한 사용 시점

**Worker 사용이 적합한 경우:**

- 무거운 연산 (암호화, 압축, 이미지/비디오 처리)
- 대용량 데이터 파싱/변환
- 복잡한 수학 연산
- 백그라운드 폴링/동기화

**Worker 사용이 부적합한 경우:**

- 간단한 연산 (Worker 생성/통신 오버헤드가 더 클 수 있음)
- DOM 조작이 필요한 작업
- 빈번한 메인-Worker 간 통신이 필요한 경우

## 참고자료
- [브라우저 Web Worker 다루기 with 오피스 문서 텍스트 추출 및 암호해제](https://tech.kakao.com/posts/455)
- [Web Worker API](https://developer.mozilla.org/ko/docs/Web/API/Web_Workers_API)