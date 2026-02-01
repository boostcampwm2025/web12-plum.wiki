> [!NOTE]
> - 작성자: J017_곽윤철
> - 작성 날짜: 2025.01.27

<br />

## 카메라 영상에서 사람과 배경을 분리하기
> `backgroundSegmentationWorker.ts`

### 사용 모델 결정

Mediapipe의 [SelfieSegmenter (landscape)](https://storage.googleapis.com/mediapipemodels/image_segmenter/selfie_segmenter_landscape/float16/latest/selfie_segmenter_landscape.tflite) 모델을 사용하였습니다. `background`와 `person`이라는 두가지 카테고리로만 라벨링됩니다.

<br />

### 모델 초기화

```tsx
segmenter = await ImageSegmenter.createFromOptions(vision, {
    baseOptions: { modelAssetPath: SEGMENTER_MODEL_URL },
    runningMode: 'VIDEO',
    outputCategoryMask: true,
    outputConfidenceMasks: false,
});
```

- `outputCategoryMask`: 결과값으로 카테고리 마스크를 생성할지 여부
→ 각 픽셀이 '사람'인지 '배경'인지 숫자로 구분된 데이터를 주는데 배경 처리를 위해 필요하여 `true`로 설정하였습니다.
- `outputConfidenceMasks`: 각 픽셀이 특정 카테고리에 속할 확률(0.0 ~ 1.0) 데이터를 생성할지 여부
→ 해당 정보를 활용하면 경계선을 더 부드럽게 처리할 수 있지만 빠른 개발을 위해 `false`로 설정하였습니다.

<br />

### MediaPipe 초기화 - `initTasks()`

```tsx
// 기존 방식
let isReady = false;

const initTasks = async () => {
  if (isReady) return;    // 이미 완료됐으면 스킵
  isReady = true;         // ← 비동기 작업 시작 전에 true로 설정
  try {
    await loadModel();
    segmenter = ...;
  } catch {
    isReady = false;      // 실패하면 되돌림
  }
};
```

기존 `gestureWorker.ts` 코드를 작성할 당시에는 `isReady`라는 boolean 플래그로 초기화 여부를 관리했습니다. 이를 통해 init이 중복 호출되는 경우를 방지하고자 했습니다. 
하지만 이 경우에 시작 시점에 true로 설정했기 때문에 중복 호출 방지는 되었지만, 이로 인해 두 번째 호출자가 완료를 await할 수 없었고 플래그가 실제 상태를 정확히 반영하지 못하게 되었습니다.
또한, init 실행되는 순간 `isReady = true`가 되는데 "초기화 시작"을 의미하는지 "초기화 완료"를 의미하는지 모호했습니다. 

<br />

```tsx
let initPromise: Promise<void> | null = null;

const initTasks = (): Promise<void> => {
  if (initPromise) return initPromise;  // 진행 중이면 같은 Promise 반환
  initPromise = (async () => {
    // ...실제 초기화
  })();
  return initPromise;
};
```

이를 해결하기 위해 Promise 캐싱을 도입하였습니다. 중복 호출 시 같은 Promise를 반환하므로, 두 번째 호출자도 await으로 완료를 기다릴 수 있게 되었습니다. 
또한, initPromise가 존재한다는 것은 초기화 진행 중 또는 완료라는 뜻이기에 이전 boolean 플래그처럼 "완료됐지만 실제론 아닌" 모호한 구간을 없앨 수 있었습니다.

<br />

### 카테고리 마스크 → 알파 채널
```tsx
const data = categoryMask.getAsUint8Array?.();
for (let i = 0; i < data.length; i += 1) {
  // 0(배경)이면 불투명(255), 아니면(1 = 인물) 투명
  const alpha = data[i] === 0 ? 255 : 0; 
  const offset = i * 4;
  out[offset] = alpha;      // R
  out[offset + 1] = alpha;  // G
  out[offset + 2] = alpha;  // B
  out[offset + 3] = alpha;  // A
}
```
배경을 합성을 위해 Canvas의 `globalCompositeOperation`를 사용해야 하는데 이를 위해 MediaPipe의 세그먼테이션 결과물인 Category Mask를 `ImageData`로 변환하는 과정을 거쳤습니다.
Canvas의 `globalCompositeOperation`은 [Porter-Duff 합성 모델을 기반으로 동작](https://www.w3.org/TR/compositing-1/#porterduffcompositingoperators_dstin)하며, 특히 마스킹 작업 시 알파 채널(투명도) 값을 결정적인 기준으로 참조합니다. 따라서 마스크 데이터의 인덱스 값을 알파 채널로 매핑하여, 인물 영역은 유지하고 배경 영역은 투명하게 처리하였습니다.

<br />

[리팩토링] 연산 최적화

위 코드와 같이 `Uint8ClampedArray`에서 R, G, B, A를 하나씩 넣는 방식은 메모리 쓰기 작업을 픽셀당 4번 수행합니다. 각각 따로쓰는 방법이 비효울적이라고 생각하여 `Uint32Array`를 사용하여 32비트 정수 하나로 4바이트(RGBA)를 한 번에 쓰도록 변경하였습니다.

```tsx
const out32 = new Uint32Array(imageData.data.buffer);
for (let i = 0; i < data.length; i += 1) {
  out32[i] = data[i] === 0 ? 0xff000000 : 0x00000000;
}
maskImage = imageData;
```

<div align="center">
<img width="800" alt="image" src="https://github.com/user-attachments/assets/706d2796-4829-4517-b221-a1658c7de7a9" />
</div>

<br />
<br />

## 배경 합성하기 
<div align="center">
<img width="600" alt="image" src="https://github.com/user-attachments/assets/0a745f28-d1c4-4966-992e-1b8f939f7ad5" />
</div>

### 라이프 사이클

[start - 파이프라인 시작]

```tsx
const start = useCallback(
  (rawTrack: MediaStreamTrack): Promise<MediaStreamTrack | null> => {
    if (startPromiseRef.current) {
      return startPromiseRef.current;
    }
    // ...
  }, [...]
);
```

호출 시점: `useMediaControlContext`의 `enableCamera()`에서 카메라 트랙을 획득한 직후 호출

**처리 순서:**

1. **중복 호출 방지** — `startPromiseRef`로 기존 Promise를 반환
2. **offscreen video 생성** — 카메라 트랙을 재생할 `<video>` 요소
3. **배경 이미지 프리로드** — `ensureBackgroundImage()`
4. **Worker 초기화** — `ensureWorker()`
5. **metadata 대기** — video의 `videoWidth/Height`가 확정될 때까지 await
6. **Canvas 생성 및 크기 설정** — `ensureCanvases()`
7. **processedStream 생성** — `outputCanvas.captureStream(30fps)`
8. **detectLoop 시작** — `requestAnimationFrame` 기반 루프

**반환값:** processedStream의 첫 번째 비디오 트랙 → mediasoup Producer에 전달

<br />

[renderFrame() - Canvas 합성]
```tsx
const renderFrame = useCallback(() => {
  // 1. 가드: canvas, video, canvasSize 확인
  // 2. mode === 'off' → 원본 비디오만 출력
  // 3. 마스크 없음 → 원본 비디오만 출력 (초기 프레임)
  // 4. 마스크 합성 → 배경 + 인물 합성
}, []);
```
<div align="center">
<img width="600"alt="image" src="https://github.com/user-attachments/assets/0b307ca3-7b2a-4bb4-94cd-9f92184350af" />
</div>

<br />

캔버스 | 역할
-- | --
rawMaskCanvas | Worker가 보낸 원본 마스크를 putImageData로 그림
maskCanvas | rawMask에 blur 필터를 적용한 부드러운 마스크
personCanvas | 비디오에서 사람 영역만 클리핑한 결과
outputCanvas | 최종 합성 결과 - captureStream()의 소스

<br />

[stop() — 파이프라인 정리]

```tsx
const stop = useCallback(() => {
  // 1. rAF 루프 취소
  // 2. Worker terminate
  // 3. video 요소 정리
  // 4. 모든 ref 초기화
  // 5. processedStream 트랙 정지
  // 6. canvas 참조 해제
  // 7. 스토어 상태 리셋
}, [setProcessedStream, setReady]);
```

**호출 시점:** `useMediaControlContext`의 `disableCamera()`에서 Producer 정리 후 호출

다른 참가자에게 끊김 없이 중단되도록 하기 위해 Producer → 배경효과 → 원본 트랙 순서로 정리되도록 하였습니다.