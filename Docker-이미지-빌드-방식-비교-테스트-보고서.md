### 목적

mediasoup 패키지를 사용하면서 최적의 Docker 이미지 빌드 방식을 사용하기위해서

 Alpine과 Debian 기반 이미지의 크기 및 빌드 시간을 비교했습니다.

### 배경

- mediasoup은 native binding을 포함한 패키지로, prebuilt binary를 제공한다.
- Alpine Linux는 musl libc를 사용해서 glibc 기반인 prebuilt binary와 호환되지 않는다.
- Debian은 glibc를 사용해서 prebuilt binary가 정상 작동한다.

---

# **1. 테스트 환경**

### 테스트 환경

CI 환경: GitHub Actions (ubuntu-latest)

Node.js: 20

패키지 매니저: pnpm 9.15.0

Docker: Buildx

# **2. 비교 대상**

### **Alpine + CI빌드 COPY**

<img width="700" alt="image" src="https://github.com/user-attachments/assets/52a0cf4b-abf1-40bd-a51f-b238fe8f50e2" />


- CI(Ubuntu)에서 전체 의존성 설치 및 빌드 완료
- Docker에서는 결과물만 COPY (install 없음)
- devDependencies 포함된 상태로 이미지 생성

### **Debian-slim + prod install**

<img width="700" alt="image" src="https://github.com/user-attachments/assets/98e6dbd8-9e9b-4699-bee1-33cb1e3ea180" />


- Docker 내에서 multi-stage 빌드
- 1단계: 전체 의존성으로 빌드
- 2단계: production 의존성만 설치, dist 복사
- devDependencies 제외

# **3. 테스트 방법**

### **테스트 실행 방식**

GitHub Actions에서 `workflow_dispatch`로 수동 실행되는 workflow를 생성해서 테스트했다.

### 측정 항목 및 방법

| 측정 항목 | 측정 방법 |
| --- | --- |
| 이미지 크기 | `docker image inspect` 명령으로 바이트 단위 조회 후 MB 변환 |
| 빌드 시간 | 빌드 시작/종료 시점의 Unix timestamp 차이 계산 |
| node_modules 전체 크기 | `du -sm node_modules` 명령으로 측정 |
| node_modules prod 크기 | `pnpm install --prod` 후 동일 명령으로 측정 |
| devDependencies 크기 | 전체 - prod 계산 |

---

# **4. 테스트 결과**

<img width="700" alt="image" src="https://github.com/user-attachments/assets/b6176312-8a16-452a-8a2e-59804b0323c5" />


### 이미지 크기 및 빌드 시간

| 항목 | Alpine+COPY | Debian+prod | 차이 |
| --- | --- | --- | --- |
| **최종 이미지 크기** | 332.88 MB | 264.42 MB | **-68.46 MB** |
| **Docker 빌드 시간** | 21초 | 29초 | +8초 |

### node_modules 크기 분석

| 구분 | 크기 |
| --- | --- |
| 전체 (devDeps 포함) | 280 MB |
| prod만 | 65 MB |
| devDependencies | 215 MB |

---

# **5. 분석**

### **차이: -68.46 MB (20.6% 감소)**

### 이미지 구성 분해

| 구성 요소 | 방식 A (Alpine) | 방식 B (Debian) |
| --- | --- | --- |
| 베이스 이미지 | ~53 MB | ~199 MB |
| node_modules | 280 MB | 65 MB |
| **합계** | **332.88 MB** | **264.42 MB** |
- Debian 베이스가 약 146MB 더 크지만
- devDependencies 제외로 215MB 절약
- **순 이익: 68.46MB 절약**

### 장단점 비교

| 항목 | 방식 A (Alpine+COPY) | 방식 B (Debian+prod) |
| --- | --- | --- |
| 이미지 크기 | ❌ 332.88 MB | ✅ 264.42 MB |
| **빌드 속도** | ✅ 21초 | ❌ 29초 |
| devDeps 포함 | ❌ 포함 (215MB) | ✅ 제외 |
| mediasoup 호환 | ❌ musl/glibc 불일치 가능 | ✅ glibc 호환 |
| 보안 | ❌ 불필요한 패키지 포함 | ✅ 최소 패키지 |

---

# **6. 결론**

**Debian-slim + prod install로 결정!**

이미지 크기와 보안 호환성 면에서 더 뛰어났고, 빌드시간의 8초정도는 허용가능한 수준이라 판단했다.

> 그리고 사실상 
Ubuntu에서 생성된 node_modules (glibc 기반)를 Alpine (musl 기반)에 복사하는것은 호환성 문제가 일어날수 있는 문제라 
비교정도로 보면 좋을거 같다.
> 

---