# 1. 문제 발견

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/8fb5eb98-2e54-4ff9-aedd-51ecdc3b1534" />

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/c9396225-8671-408a-b190-fdbb63c3a239" />

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/63d25092-45e6-4ba4-8abf-5d1defec3553" />

### 상황

CI를 통과하고 develop 브랜치에 머지되었습니다.

### CD 실패 로그 확인

```jsx
#18 4.865 .../node_modules/mediasoup postinstall: npm-scripts.mjs [INFO] [postinstall] 
       downloadPrebuiltWorker() | got mediasoup-worker prebuilt binary

#18 4.871 .../node_modules/mediasoup postinstall: npm-scripts.mjs [ERROR] [postinstall] 
       downloadPrebuiltWorker() | fetched mediasoup-worker prebuilt binary 
       fails to run in this host [status:127]

#18 4.875 .../node_modules/mediasoup postinstall: npm-scripts.mjs [INFO] [postinstall] 
       couldn't fetch any mediasoup-worker prebuilt binary, building it locally

#18 4.880 .../node_modules/mediasoup postinstall: npm-scripts.mjs [INFO] [postinstall] 
       executeCmd(): "python" -m pip install ...

#18 4.885 .../node_modules/mediasoup postinstall: /bin/sh: python: not found

#18 4.902 .../node_modules/mediasoup postinstall: Failed
#18 4.906  ELIFECYCLE  Command failed with exit code 1.
```

### 로그 분석 - 무슨 일이 일어났는가?

| 로그 | 의미 | 상태 |
| --- | --- | --- |
| `got mediasoup-worker prebuilt binary` | prebuilt 바이너리 다운로드 성공 | ✅ |
| `fails to run in this host [status:127]` | 바이너리 실행 테스트 실패 | ❌ |
| `building it locally` | 소스에서 직접 빌드하기로 결정 |  |
| `"python" -m pip install` | Python 실행 시도 |  |
| `python: not found` | Python이 설치되어 있지 않음 | ❌ |
| `ELIFECYCLE Command failed` | 전체 설치 실패 | ❌ |

### mediasoup의 설치 흐름

<aside>

[mediasoup 공식문서의 설치 흐름 코드(github 링크)](https://github.com/versatica/mediasoup/blob/v3/npm-scripts.mjs) 

<img width="700" alt="image" src="https://github.com/user-attachments/assets/bb2dc157-aa00-405a-9888-5d2bd4fb7e42" />
<img width="700" alt="image" src="https://github.com/user-attachments/assets/47701053-c1f0-4b74-8d6d-3d9a9b84ba19" />

- Prebuilt Binary가 성공하면 바로 끝 → 설치 완료
- Prebuilt Binary가 실패하면 Source Build fallback → 성공하면 설치 완료, 실패하면 프로세스 종료

### 기본 패키지 차이

**Alpine (musl libc)**

- 최소주의 철학
- 기본 패키지 거의 없음
- apk add로 수동 설치 필요

**Debian (glibc):**

- build-essential 패키지 포함 가능
- 많은 Node.js 이미지에 기본 포함

</aside>

**exit code 127**

<aside>

127 = "command not found" 또는 "실행 파일을 찾을 수 없음"

파일은 존재하지만 실행이 안 되는 상황
→ 동적 링커(ld-linux)를 찾을 수 없어서 실행 불가
→ libc 호환성 문제의 전형적인 증상

⇒ 결국 호환성의 문제로 실행을 할수 없었고 그 fallback 방식으로 진행할때는
Python으로 직접 소스로 빌드하는 방식에서는 python이 설치가 되어있지 않아서 실패했습니다.

</aside>

---

# 2. 배포 후의 문제 발견

### 그런데 이 문제를 해결하기전에 수정과정에 있어 문제가 있었습니다.

<aside>

- develop 브랜치가 이미 깨진 상태
- 다른 팀원들이 develop에서 브랜치를 따면 배포 불가
- CI에서는 이 문제를 감지하지 못했음
- 머지 전에 발견했어야 하는 문제

<img width="700" alt="image" src="https://github.com/user-attachments/assets/81703639-b0a3-445c-ac8a-861372bcc2fa" />

</aside>

## 왜 CI에서 못 잡았는가?

### **문제 분석: CI 파이프라인 구조 확인**

<aside>

.github/workflows/ci.yml

```jsx
backend-ci:
  steps:
    - name: Install dependencies
      run: pnpm install --frozen-lockfile    # GitHub Actions Ubuntu에서 실행
    
    - name: Lint Backend
      run: pnpm --filter @plum/backend run lint
    
    - name: Build Backend
      run: pnpm --filter @plum/backend... run build
    
    - name: Test Backend
      run: pnpm --filter @plum/backend run test
    
    # Docker 빌드 테스트 없음!
```

</aside>

### **CI vs CD 환경 차이 분석**

<aside>

**의문점**

> "CI에서 pnpm install이 성공했는데, 왜 CD의 Docker에서는 실패하지?"
> 

**환경 비교**

| 항목 | CI (GitHub Actions) | CD (Docker) |
| --- | --- | --- |
| 실행 환경 | Ubuntu 22.04 | Alpine Linux |
| C 라이브러리 | **glibc** | **musl libc** |
| mediasoup 설치 | prebuilt 사용 ✅ | prebuilt 실패 ❌ |

즉 문제를 다시 정리해보면

**mediasoup 공식 배포: Linux x86_64: glibc 기반으로 빌드됨**

<aside>

CI 환경 (Ubuntu/glibc):

- mediasoup prebuilt binary 다운로드
- **glibc** 환경에서 실행 테스트
- ✅ 성공 → 설치 완료

⇒ 문제 없었음

CD 환경 (Alpine/musl)

- mediasoup prebuilt binary 다운로드 (같은 바이너리)
- **musl** 환경에서 실행 테스트
- ❌ 실패 (glibc 바이너리가 musl에서 안 돌아감) ⇒ 환경 호환성으로 실패
- 소스 빌드 시도 ⇒ (fallback제공)
- ❌ python 없음 → 실패
</aside>

- CI: Ubuntu(glibc)에서 테스트 → prebuilt 동작 ✅
- CD: Docker Alpine(musl)에서 실행 → prebuilt 동작 ❌

⇒ CI가 실제 배포 환경(Docker)을 검증하지 않았음

</aside>

---

## CI에 Docker 빌드 테스트 추가

<img width="700" alt="image" src="https://github.com/user-attachments/assets/495a4c7e-a030-4205-9e26-fc4d2ec5a087" />


### **사고 과정**

- 머지 후에 CD에서 실패하면 너무 늦다.
- 앞으로는 머지 전에 Docker 빌드 문제를 발견해야 한다.
- CI에 Docker 빌드 테스트를 추가하자.

⇒ 이제 PR을 올리면 Docker 빌드도 검증을 해서 도커 환경의 실패 여부를 CI에서 확인해서 
fast fail 할수 있도록 했습니다. 

> 현재는 CI의 빌드된 이미지를 registry에 넣어서 CD때 같은 환경의 같은 이미지에서 배포되도록 진행하도록 수정했습니다.
> 

---

# 3. 본격 트러블슈팅 해결 - 이미지 환경 유지 + 파이썬 설치

## Python과 빌드 도구를 설치하면 소스 빌드가 성공하지 않을까?

1. **최소한의 변경** : 기존에 잘 동작하던 Alpine 기반 설정을 유지하면서 문제만 해결 하고 싶었다.
2. **Alpine의 장점 유지**: Alpine 이미지가 Debian보다 훨씬 작아서 빌드 속도와 이미지 크기가 더 좋았다.
3. **빠른 해결 시도**: 이미지를 바꾸는 것보다 패키지 몇 개 추가하는 게 더 간단해 보였다.

### 방식 비교하기 **COPY node_modules vs pnpm install --prod**

<aside>

**COPY node_modules**

→ CI에서 Builder 스테이지에서 이미 설치/컴파일한 node_modules 전체를 **그대로 복사**

- devDependencies까지 포함되어 있어서 **이미 다 설치돼 있음**
- 이미지 안에서는 다시 설치할 필요 없음 → 빌드 빠름
- 단점: 이미지 크기가 큼

**pnpm install --prod**

→ CI에서 일부만 설치하고, Production 단계에서 **dependencies만 다시 설치**

- devDependencies는 설치 안 함 → 이미지 가벼움
- 단점: 설치/컴파일을 **또 해야 함 → 빌드 시간이 길어짐**

즉, 요약하면

> CI에서 만든 node_modules를 그대로 복사할지, 
아니면 Production에서 새로 최소한만 설치할지 선택
> 

**빌드 시간 vs 이미지 크기 trade-off**

- **빠른 빌드: COPY node_modules**
- **작은 이미지: — prod**
</aside>

### 방식 결정: **COPY node_modules**

<aside>

```mermaid
flowchart LR
    A[prebuilt 다운로드] --> B[실행 테스트]
    B -->|❌ musl 비호환| C[소스 빌드]
    C --> D["[1/1414] 컴파일"]
    D --> E["..."]
    E --> F["[1414/1414] 링크"]
    F --> G[✅ 완료]
    
    G --> H["⏱️ 7분 30초"]
    
    style H fill:#FFE4B5

```

1. **기존 상태는 —prod방식이였고, 이 방식을 유지했었다.**

하지만 mediasoup를 설치할때 이 방법은 아래 단점이 부각되었다.

- ⚠️ Production 이미지에 빌드 도구가 들어갔다. (python3, make, g++)
- ⚠️ 빌드할 때마다 소스 컴파일시간도 길었다 → prebuilt 시간 낭비

 **2. Builder에서 빌드된 node_modules를 복사로 수정**

- Production에 빌드 도구 불필요했고,  postinstall 재실행을 하지 않았다.
- ⚠️ devDependencies도 복사가 된다는 단점이 있었지만 (typescript, eslint 등)
   → 최적화 필요하지만, 일단 빌드 성공

그래서 

기존 prod 사용 시:

- pnpm install --prod 실행됨
- mediasoup postinstall 실행됨
- prebuilt 실패 → 소스 빌드 시도 → 빌드 도구 없음 → 실패

prod 제거 + 복사

- pnpm install 자체를 실행하지 않음
- Builder에서 이미 빌드된 결과물 복사
- postinstall 건너뜀
</aside>

# 4. CI 결과:  ⚠️ 성공하지만... (8m 43s)

**빌드 로그**

<aside>

<img width="700" alt="image" src="https://github.com/user-attachments/assets/2ce32d35-2a46-4df8-8b12-59101971e51f" />


</aside>

### 문제점

Docker layer 캐시가 있어도, pnpm-lock 변경되면 재빌드를 해야했고

매번 musl 환경에서 이 많은 양의 소스 빌드해야 했고, 그럼 시간 비용이 많이 소모되는 문제가 있었습니다.

---

# 5. 근본 원인 재분석

<aside>

- Alpine+ 매번 빌드
    - 8분/ 불안정 다른 호환성
- Debian 전환
    - ~1분 안정적 ⇒ 선택

→ 파이썬으로 소스코드를 직접 빌드하는게 문제였습니다.

소스 빌드(fallback) 방식이 길고 느려서, Production 단계에서 빌드 시간을 줄이기 위해

**Builder 단계에서 미리 설치된 node_modules를 복사** 하거나**-prod 설치**로 최소화하는 전략을 검토했습니다.

하지만 안정성을 따졌을때는 

- mediasoup은 **glibc 기반 prebuilt binary**
- Alpine은 **musl libc**

CI는 Ubuntu(glibc)니까 빌드는 되지만:

- **Alpine 컨테이너에서 실행할 때**
- glibc로 빌드된 바이너리를
- musl 환경에서 돌리는 구조

⇒지금은 되는 것 같아도

⇒환경이 바뀌면 언제 터질지 모르는 불안정한 상황이였습니다.

</aside>

### Alpine → **Debian**이미지 환경을 바꾸는걸로 해결해볼까?

<aside>

**Trade-off 분석**

<aside>

**Alpine 유지 + install할때 매번 직접 소스코드로 빌드** 

- 빌드 시간: 8분+
- 이미지 크기: ~150MB (빌드 도구 없이)
- 안정성: ⚠️ (빌드 환경 의존)
- 유지보수: ❌ (매번 빌드 = 실패 가능성도 높고 받아야하는 파일이 많아서 오래걸림)

**Debian으로 전환**

- 빌드 시간: ~1분 (prebuilt 다운로드만)
- 이미지 크기: ~250MB (node:20-slim)
- 안정성: 공식 prebuilt 사용
- 유지보수: mediasoup 업데이트해도 안정적

 **결정**

- 현재 방식으론 CI 시간이 너무 길다.
- 이미지 크기가 100MB 정도 늘어나는 건 감수할 만하다.
- Debian으로 전환
</aside>

</aside>

---

# 6. Alpine → Debian 전환 후 빌드 시간 단축 성공

### CI 결과: 시간비용 **82% 단축 성공**

<aside>

Alpine 소스 빌드: 8분 43초 (523초)
Debian prebuilt:  1분 22초 (82초)

단축률: (523 - 82) / 523 = 84.3% 단축!

**⇒ Docker Build만: 7분 55초 → 42초 = 91.2% 단축**

⇒ → **CI 시간 약 82% 단축**

</aside>

<img width="917" height="219" alt="image" src="https://github.com/user-attachments/assets/4e5bfdce-4b25-494f-b06f-15eaeef38fce" />

---

# 7. --prod 복구 (최적화)

<aside>

<img width="700" alt="image" src="https://github.com/user-attachments/assets/0aff2e45-93f0-486a-a0c4-6ddef7e1f99a" />


**현재 상태의 문제점**

devDependencies도 복사가 되고 있어서

- typescript,eslint, prettier… 이미지 크기 불필요하게 증가
- 보안상 불필요한 패키지가 프로덕션에 존재하게 된다.

**가설**

Production도 이제 Debian이니까, --prod로 설치해도 prebuilt가 동작하면 

**우려했던 빌드시간도 크게 늘지 않을거고, 이미지 크기도 최소화** 할수 있지 않을까? 

</aside>

### ci단계의 빌드를 COPY + ALPINE / —prod + Debian 이미지 크기 비교

<aside>

**Test를 통해서 빌드시간과 이미지의 크기를 비교해서 최적의 방법을 탐색했습니다.**

[**Docker 이미지 빌드 방식 비교 테스트 보고서**](https://github.com/boostcampwm2025/web12-plum/wiki/Docker-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EB%B9%8C%EB%93%9C-%EB%B0%A9%EC%8B%9D-%EB%B9%84%EA%B5%90-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EB%B3%B4%EA%B3%A0%EC%84%9C#%EB%AA%A9%EC%A0%81) 

<img width="600" alt="image" src="https://github.com/user-attachments/assets/3cb0d6f9-280c-4063-beb8-b86a5cade8e5" />


</aside>

### **--prod로 재 수정 CI 결과 성공 (1m 22s)**

<aside>

<img width="600" alt="image" src="https://github.com/user-attachments/assets/1ce6ba9c-cf54-44cb-a8bf-706554b7308a" />

<img width="600" alt="image" src="https://github.com/user-attachments/assets/c0fdab69-8009-4153-905e-4eb80c065dc6" />


**Docker Build: 50초 → 39초**

시도할때마다 달라질수 있겠지만 COPY noe_moduels사용하는것 보다 빌드 시간이 길어지지 않았습니다.

- 네트워크 줄어듦 → 설치 단계 빠름
- 빌드 복사 → Production 단계 빠름 (C/C++ 컴파일 생략)

**네트워크 시간 단축과 빌드 복사 시간 단축은 서로 다른 단계에서 일어났고, 결과적으로 단축으로 이어졌습니다.
python3, python3-pip, build-essentia도 제거 후 성공 확인**

</aside>

# 환경적인 요인만 봐도 —prod를 사용하는게 사실 적절했다.

<aside>

## 이전 상황

<aside>

1. **CI 환경**: Ubuntu에서 빌드
2. **Docker**: Alpine 베이스 이미지 사용
3. **문제점**: Ubuntu에서 생성된 `node_modules` (glibc 기반)를 Alpine (musl 기반)에 복사 → 호환성 문제 발생
4. **이 상태로 CD 진행** → 배포된 컨테이너가 제대로 작동 안 할 가능성이 높았습니다.

- **Docker 내부에서 빌드를 하지 않고**
- **CI artifact 복사를 복사하기 때문에**  - Ubuntu 환경의 `node_modules` 복사
- **환경 불일치 위험이 아주 높은 구조였습니다.** - Ubuntu(glibc) → Alpine(musl) 충돌
</aside>

## 현재 상황 (--prod 브랜치)

<aside>

1. **Ubuntu 환경 테스트는 폐기**
2. **Docker**: Debian 베이스로 변경해서 빌드
3. **멀티스테이지**: 도커 내부에서 빌드 → 프로덕션 이미지로 복사
4. **이 상태로 CD까지 완료하기**
</aside>

**Alpine-copy**: 단일 스테이지 + CI 빌드 복사 방식 → 환경 불일치 문제

**Debian-prod: 멀티 스테이지 + Docker 내부 빌드 → 환경 일치 + 최적화**

</aside>

> 도커 환경과 어떤 환경에서 프로젝트를 진행할지에 대한 고민을 해야한다는것을 깨달았습니다.
단순히 시간과 이미지 크기를 직접 테스트 해보기 전까지는 더 최적화된 방식을 확실할수 없었고,
무엇보다도 중요한것은 안정성임을 생각하게 되었습니다.
>