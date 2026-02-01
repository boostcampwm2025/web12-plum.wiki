> [!NOTE]
> - 작성자: J017_곽윤철
> - 작성 날짜: 2025.12.18

<br />

## 성능 최적화
> 제스처 인식 도입 후 발생한 애니메이션 끊김, Web Worker로 해결하기

### 1. 문제 발생

제스처 인식을 위해 MediaPipe 모델을 연동하자마자 프레임 드랍이 발생했고, 부드럽게 작동하던 UI 애니메이션이 툭툭 끊기기 시작했습니다. 브라우저의 메인 스레드에서 실시간 영상 프레임을 처리하고 AI 모델의 복잡한 연산을 수행하다 보니, 브라우저가 화면을 그릴 시간이 부족해진 것이였습니다.

<br />

### 2. 원인 분석

추측을 확신으로 바꾸기 위해 Chrome 개발자 도구의 Performance 탭을 활용했습니다.

<p align="center">
<img width="562" height="515" alt="image" src="https://github.com/user-attachments/assets/3b3c7a89-943c-4cf3-954f-511e15275572" />
</p>


제스처 감지 로직이 담긴 커스텀 훅 useGestureRecognition 내의 연산 시간이 메인 스레드의 가용 시간을 반복적으로 초과하고 있었습니다. 

자바스크립트는 싱글 스레드로 동작하기 때문에, 모델이 추론하는 동안 UI 업데이트는 멈춰 있을 수밖에 없었습니다. Call Stack에 AI 연산 함수들이 쌓여 이벤트 루프가 순환하지 못하고 정체되어 버리는 것입니다.

<br />

### 3. 해결 전략

이런 병목현상을 처리하기 위해 Web Worker 도입을 결정했습니다.

화면을 그리는 UI 작업은 메인 스레드에 맡기고, 무거운 모델 추론 로직은 별도의 백그라운드 스레드로 분리하였습니다.

**데이터 흐름 설계:**

- **Main Thread:** 영상 소스(Video) 획득 및 워커로 전송 ↔ 워커로부터 최종 결과 수신 및 UI 업데이트
- **Web Worker:** 영상 데이터 수신 → MediaPipe 추론(손/포즈 랜드마크 분석) → 제스처 분류 → 최종 결과만 전송

여기서 고민한 지점은 "워커가 어디까지 담당할 것인가?"였습니다. 매 프레임마다 손/포즈의 모든 좌표(Landmarks)를 메인 스레드로 보내면 통신 비용이 커질 수 있다고 판단했습니다. 따라서 워커 내부에서 제스처 판단까지 완료한 후, 최종 제스처명과 신뢰도 점수만 가볍게 전달하도록 설계했습니다.

<p align="center">
<img width="555" height="578" alt="image" src="https://github.com/user-attachments/assets/20abdcc8-832a-4fdb-9c4b-35b6745faeaf" />
</p>

<br />

### 4. 기술적 난관

Web Worker는 DOM에 접근할 수 없습니다. 따라서 기존 방식대로 `HTMLVideoElement` 자체를 넘길 수는 없었습니다. 효율적인 데이터 전달을 위해 추론 모델에 전달 가능한 `TexImageSource` 타입들을 비교해 보았습니다.

데이터 타입 | 특징 | 선정 결과
-- | -- | --
ImageData | 모든 픽셀 값을 복사하여 전달 | 탈락 (복사 비용이 크고 CPU 부하 발생)
ImageBitmap | 이미지 데이터의 소유권 이전 가능 | 후보 (효율적임)
VideoFrame | 최신 WebCodecs API, 메모리 주소만 넘김 | 최종 선정

VideoFrame은 데이터 복사 없이 메모리 주소(소유권)만 넘기는 방식을 지원합니다. 덕분에 워커로 데이터를 보낼 때의 비용을 거의 0ms에 가깝게 최적화할 수 있었습니다.

```tsx
worker.postMessage({ type: 'frame', frame, timestamp }, [frame]);
```

`TexImageSource` 은 다른 타입들도 지원을 합니다. 하지만 다음과 같은 이유로 비교 대상에서 제외하였습니다

- `HTMLCanvasElement`, `HTMLImageElement`, `SVGImageElement`: DOM 요소라 `HTMLVideoElement`과 동일하게 사용 불가
- `ImageData`: 모든 픽셀 값을 하나하나 복사해서 전달하여 매우 느리고 CPU 부하가 큼


<br />

## 제스처 인식 UI
> 사용성을 고려한 UI 설계하기
### 1. 인식 진행률

사용자는 제스처를 취할 때 본능적으로 웹캠 속 자신의 모습을 확인합니다. 따라서 피드백은 반드시 웹캠 화면 위에 오버레이(Overlay) 되어야 한다고 판단했습니다.

- 기존 방식의 문제: 보통 제스처 아이콘 옆에 별도의 라인(Line)이나 서클(Circle) 형태의 프로그레스 바를 둡니다. 하지만 이는 사용자의 시선을 분산시키는 요소가 된다고 생각했습니다.
- 해결: 아이콘과 진행률을 하나로 합쳤습니다. 제스처를 유지하면 제스처 이모지 자체가 왼쪽부터 서서히 채워지는 방식을 채택했습니다.

<br />

### 2. 제스처 알림

초기 기획에서는 Zoom처럼 각 사용자의 화면 위에 제스처 아이콘을 띄우는 방식을 고려했습니다. 하지만 실제 강의 상황을 가정했을 때 문제가 있었습니다. 참여자가 많아지면 강의자가 모든 학생의 캠 화면을 일일이 확인하기 어렵습니다. 이는 참여자의 반응을 놓치는 결과로 이어지게 됩니다.

- 해결: 캠 화면을 보고 있지 않아도 즉각 인지할 수 있도록 화면 구석에 토스트 메시지를 띄우는 방식을 채택했습니다. 이때, 단순히 텍스트만 띄우는 것이 아니라, 제스처의 의미에 따라 배경색을 다르게 설정했습니다. (팀원 피드백 반영)

<br />

## 이슈
### 1. ESM 호환성

가장 먼저 마주한 에러는 Worker 내부에서의 모듈 로드 방식이었습니다.

```tsx
[ERROR] MediaPipe Worker 오류 Failed to execute 'importScripts' on 'WorkerGlobalScope': Module scripts don't support importScripts().
```

- 원인: 프로젝트의 빌드 환경에 맞춰 Web Worker 역시 모듈 워커로 설정하여 관리하려고 했습니다. 하지만, MediaPipe는 내부적으로 필요한 종속성들을 로드할 때 `importScripts()` 방식을 호출하고 있었습니다. 브라우저 규격상 모듈 워커에서는 `importScripts()`를 사용할 수 없기 때문에 발생하는 충돌이었습니다.
- **결정:** 결국 ESM 사용을 포기하고, `importScripts()`가 허용되는 Classic Worker와 CJS 번들을 사용해야만 했습니다.

<br />

### 2. 배포 환경의 MIME 타입 차단

```bash
gestureWorker-Bfy1rx3v.js:1 Refused to execute script from 'https://web12-plum-dev.vercel.app/assets/vision_bundle-3iLOEpxv.cjs' because its MIME type ('application/node') is not executable.
```

- 원인: MediaPipe의 CJS 번들 파일(`.cjs`)을 서버에서 불러올 때, 서버가 이 파일의 타입을 `text/javascript`가 아닌 `application/node`로 해석하여 응답했습니다. 브라우저는 보안상의 이유로 `importScripts`를 통해 가져오는 파일이 올바른 자바스크립트 MIME 타입이 아닐 경우 실행을 차단합니다. Vercel이나 jsdelivr의 특정 경로에서 `.cjs` 확장자를 노드용 파일로 오인한 것이 화근이었습니다.
- 해결
    - MIME 타입 문제 해결: `.cjs` 확장자를 `text/javascript` 타입으로 정확하게 서빙해 주는 unpkg CDN으로 라이브러리 공급처를 변경했습니다.
    - WASM 로더 경로 통일: 내부 연산에 필요한 WASM 파일 역시 경로 인식 문제가 발생할 수 있으므로, WASM Base 경로를 unpkg로 통일하여 런타임 환경의 안정성을 확보했습니다.

