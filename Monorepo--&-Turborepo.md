> [!NOTE]
> - 작성자: J017_곽윤철, J105_박다미
> - 작성 날짜: 2025.12.18

<br />

## 현재 프로젝트 상황

- 구조: 모노레포 (Frontend + Backend 분리)
- 언어: TypeScript (전 계층 공통)
- 패키지 매니저: pnpm

<br />

### 고려해볼 사항

> 1. 빌드 시간 단축

pnpm을 단독으로 사용하는 경우, 매번 전체 패키지를 새로 빌드해야한다.

Turborepo는 이미 빌드된 결과물은 캐시로 저장된다. = 코드가 변하지 않았다면 빌드 프로세스를 아예 건너뛴다.

→ CI/CD 시간 단축

<br />

> [!NOTE]
> Vercel Remote Cache를 사용하면 원격 캐싱도 가능하다고 한다. (클라우드에 캐시 저장해서 사용)

<br />

> 2. 작업 파이프라인 (공용 패키지 관리)

공용 패키지를 수동으로 먼저 빌드할 필요없이 의존성 관계를 정의해두면 터보레포가 알아서 빌드를 해준다.

프론트와 백이 단순히 폴더만 나뉘어 있고 상호 참조가 아예 없으며, 빌드 속도에 민감하지 않으면 굳이 도입을 안해도 될 것 같기는 하다. 하지만, CI/CD 빌드 속도 최적화 측면에서 도입해볼만한 가치가 있다고 생각한다.

[Turborepo로 모노레포 개발 경험 향상하기](https://engineering.linecorp.com/ko/blog/monorepo-with-turborepo)

<br />

---

<br />

## Monorepo란

모노레포란 여러 프로젝트를 한 Git 저장소에서 관리하는 개발 방식이다.

각 프로젝트가 독립적인 패키지 처럼 동작하면서도 연결될수 있도록 관리하는 구조다.

<br />

### Monorepo 장점

공유코드/ 설정 재사용로 이 구조의 장점을 극대화할수 있다.

- shared-interfaces
- 공통 설정(ESLint, Prettier)재사용

<br />

---

<br />

## Monorepo에서 Configuration 관리

모노레포에서 각 프로젝트의 설정을 어떻게 관리하는지 중요하다.

실행단위/ 규칙단위를 구분해서 공통으로 사용할부분과 분리해서 사용할 부분을 쉽게 나눌 수 있다.

<br />

### Package.json

package.json은 의존성 목록을 나열하는 파일이 아닌 실행단위를 정의하는 메타데이터 파일이다.

각 워크스페이스는(패키지) 고유한 실행 환경과 라이프 사이클을 가지고 있기 때문에 분리해서 사용한다.

<br />

> [!NOTE]
> 프론트엔드  
> - 실행환경: 웹 브라우저 런타임
> - 주요 의존성
> - 개발/빌드 스크립트
> - 최종 아티팩트
> - 라이프 사이클

> [!NOTE]
> 백엔드  
> - 실행환경: Node.js 런타임 환경에서 서버 프로세스로 동작
> - 주요 의존성
> - 개발/빌드 스크립트
> - 최종 아티팩트
> - 라이프 사이클

<br />

⇒ 프론트 백엔드는 이렇게 구동런타임, 빌드 프로세스, 배포 아키텍처,실행 목적이 다르다. 그래서 각각의 워크스페이스의 독립적인 자율성을 보장해야한다.

<br />

### ESLint

> 의미, 실수, 품질, 팀 규칙
> 의미 / 실수 / 품질 → eslint

대부분 규칙 단위로 정의된다. 규칙도 두 레이어로 분리할수 있다. ⇒ 언어+코드 품질의 레벨 vs 환경+프레임워크 레벨의 규칙

<br />

> [!NOTE]
> [언어+코드 품질의 레벨] = base 공통 설정
>  
> 프론트든 백엔드든 같아야 좋다
> - const를 기본으로 쓰는지
> - 사용하지 않는 변수를 허용하는지
> - import 순서
> - 들여쓰기규칙…
>   
> 브라우저냐 서버냐”와 상관없이 어제 함께 정한 컨벤션 팀 코드 철학

<br />

> [!NOTE]
> [환경+프레임워크 레벨] = 한쪽만 사용되는 부분 확장규칙
>  
> 분리해서 사용하면 좋다.
> - 프론트엔드:
>    - jsx 문법
>    - react hooks 규칙
> - 백엔드:
>     - node 환경
>     - nest 데코레이터
>     - 클래스 패턴
>     - 서버 로그 정책
>  
> 근데 이걸 공통으로 묶으면 한쪽에서는 의미 없는 규칙이된다.
> ⇒ 그래서 공통 설정 후 + 확장한다

<br />

### Prettier

> 코드 모양만 담당
> 의미는 안본다.

<br />

eslint ⊃ prettier 역할 일부

- 의미 / 실수 / 품질 → eslint
- 포맷팅 → prettier
- 겹치는 eslint 스타일 룰 → 끈다.

<br />

prettier은 의도적으로 좁게 만든 도구다.

**기본 prettier 설정은 공통**

- 포맷
- 들여쓰기
- 로직이나 의미에는 관여하지 않는다.

⇒ 프론트 백엔드 다를 이유가 거의 없다.

<br />

**프로젝트별 분리**

예를 들 예외로는 프론트엔드에서  tailwind 쓰면 prettier-plugin-tailwindcss 필요한데

백엔드에서는 그 플러그인이 의미 없다.

- 플러그인만 각 프로젝트에서 추가
- package.json은 완전 분리

<br />

⇒ 즉 

eslint는 공통 base + 프로젝트별 확장

prettier는 거의 공통, 필요하면 확장

<br />

---

<br />

## Turborepo 동작 원리

> Turborepo는 단순히 빌드도구가 아니라  
> Monorepo 내에서 여러 Task(스크립트 명령)를 효율적으로 실행하고 관리하는 **작업 실행 오케스트레이터다.**  
> Task graph와 캐싱으로 시간을 단축시킬수 있다.

<br />

### **Turborepo 동작**

#### 전제 조건: 모노레포 루트 구성 확인

Turborepo가 Task를 정확히 관리하려면, 루트 디렉토리에 이 파일들이 꼭 존재 해야한다.

<br />

- **루트 package.json**
    - 워크스페이스 위치 정의
    
    ```
    "workspaces": [
        "frontend",
        "backend"
      ],
      "scripts": {
        "dev": "turbo run dev",
        "dev:backend": "turbo run dev --filter=backend",
        "dev:frontend": "turbo run dev --filter=frontend",
        "build": "turbo run build",
        
        ...
    ```
    
- **워크스페이스 package.json**
    - 워크스페이스 고유 이름, 외부/로컬 의존성
    - 실행할 Task 정의 (scripts)
    
    ```
    "scripts": {
        "build": "nest build",
        "dev": "nest start --watch",
        
        ...
    ```
    
- **루트 turbo.json**
    - Task 전역 설정: `dependsOn`, `outputs`, `cache`, `persistent`, `inputs` 등
    
    ```json
    "tasks": {
        "build": {
          "dependsOn": ["^build"],
          "outputs": ["dist/**", ".next/**", "build/**"],
          "cache": true
        },
        "dev": {
          "cache": false,
          "persistent": true
        },
        "lint": {
          "cache": true
        },
    ```
    
- **패키지 매니저 lock 파일**

<br />

#### 1단계. 명령 실행(Turborepo호출)

```jsx
<패키지매니저 명령> turbo run <Task_이름> [--filter=<필터_패턴>]

//(이 경우 루트 package.json -scriptrk "turbo run dev --filter=backend")해놓음
npm run dev:backend 
```

> 루트 package.json에 정의된 패키지 매니저로 <필터_패턴>에 해당하는 모든 워크스페이스에서  
> <Task_이름>이라는 Task를 turbo.json에 정의된 규칙에 따라서 실행해라

<br />

#### **2단계. 워크스페이스 탐색 (패키지 매니저 위임)**

Monorepo 내의 워크스페이스 목록을 **직접 탐색하지 않는다.**

구조 파악 방법 👇

1. 패키지 매니저 위임
2. 워크스페이스 정의 읽기
3. 워크스페이스 식별
4. Turborepo에게 전달

<br />

#### 3단계 **Task Graph 생성 (Task 실행 지도)**

워크 스페이스 목록과 Task실행 멸령으로 이 단계에서 모든 Task의 정확한 실행 순서가 결정한다.

<br />

사용정보:

- **각 워크스페이스의 package.json:**
    - scripts" 필드에서 해당 워크스페이스가 정의하는 Task들을 파악
    - frontend/package.json에 "build": "vite build"
- **루트 turbo.json**
    - tasks"필드에 정의된 dependsOn 속성(Task 간의 의존성)을 파악
    - "build": { "dependsOn": ["^build"] }는 
    이 Task가 의존하는 워크스페이스의 build Task가 먼저 실행되어야 함
- **각 워크스페이스의 package.json dependencies**
    - ^ (캐럿) 접두사가 붙은 dependsOn (예: ^build) 규칙을 해석하기 위해, 
    워크스페이스 간의 로컬 의존성 관계를 파악
    - apps/frontend/package.json의 dependencies에 shared-interfaces가 있다면 
    frontend는 shared-interfaces에 의존
- **-filter 옵션**
    - 명령에 -filter=<패턴> 옵션이 포함된 경우, 
    이 필터에 해당하는 워크스페이스만 Task Graph에 포함
    
    ⇒ **Task Graph가 나온다.**
    
    모든 Task가 최적화된 실행 순서로 정렬된 그래프 생성
    
    - 의존성 순서 보장
    - 병렬 실행: 의존성 없는 Task는 병렬로 실행될수있게 **Task Graph에 반영**
</aside>

<br />

#### 4단계 **Task별 Input 수집 및 해시 계산**

Task Graph에 정의된 순서에 따라 **각 Task 단위로** Task 실행에 영향을 미치는 **모든 Input 데이터**를 수집/조회해서  고유한 해시 값을 계산

<br />

- Input 요소
    - 해당하는 워크스페이스 context
        - 터보레포가 워크스페이스 디렉토리 내 모든 소스코드를 직접 분석한다.
    - Monorepo 루트 context
        - 패키지 매니저의 lock파일
        - turbo.json: 루트의 turbo.json 파일내용(Task정책변경으로 모든 Task결과에 영향)
        - 공통 설정 파일: 영향을 미칠수 있는 루트레벨의 공통파일들
    - turbo.json inputs 필드에 명시된 파일
        - inputs 속성으로 명시적으로 추가한 파일 패턴들
        - .env환경변수
    - **의존 Task의 최종 해시값 (Cache Chain)**
        - 선행 Task의 Input해시
            - 선행 값으로 의존된 input들에게도 영향을 줌
        
    
    ### 해시 계산
    
    ⇒ 위에서 나열된 모든 Input 요소들의 내용+메타데이터로 하나의 고유한 해시값을 계산한다.
    
    여러 Input들 중 단하나라도 변경이 있다면? ⇒ 최종 Task해시값은 달라진다.

<br />

#### 5단계 캐시 조회

4단계에서 계산된 Task의 고유 해시 값을 캐시키로 사용해서  
이전에 해당 Task가 실행된 기록과 결과물이 저장되어 있는지 조회

<aside>

- 캐시 키 개념

```jsx
[워크스페이스명 + Task명 + Input 해시]
```

<br />

조회 대상:

- 로컬 캐시
    - 루트 디렉토리의 `.turbo/` 폴더 내에 저장된 로컬 캐시를 우선적으로 조회
- 원격 캐시
    - `turbo.json`에 원격 캐시(Vercel, S3버킷, **NCP Object Storages)**가 설정되어있다면 
    **로컬 캐시 조회** 후 해당 원격 캐시 조회

<br />

#### 6단계 **실행 여부 결정 및 결과 처리**

캐시 조회 결과에 따라 Task실행 여부 결정

<br />

- **Cache Hit:** 계산된 Task 해시와같은 값이 `.turbo/`에 있다.
    - 실제 명령 생략
    - Output복원
    - Task 완료 처리
- **Cache Miss:**  계산된 Task 해시와같은 값이 `.turbo/`에 없다.
    - **실제 명령 실행**
        - Turborepo는 해당하는 워크스페이스의 package.json에 정의된 실제 스크립트 명령
        ( `nest build`같은)을 실행하도록 패키지 매니저에게 요청하고
        그 실행 결과를 기다린다
    - **Output 생성**
        - 명령이 성공적으로 실행되면, 
        `turbo.json`의 `outputs` 필드에 정의된 Task 결과물( `dist/` 폴더)이 생성
    - **캐시 저장**
        - 생성된 Task outputs과 4단계에서 계산된 Input 해시를 연결해서
         로컬 캐시(`.turbo/`) 및 설정된 원격 캐시에 저장
        - 이는 다음 번 Task 실행 시 캐시 히트를 가능하게 한다.

<br />

### 터보레터의 핵심

- **캐시는 'Task' 단위로 관리된다**
    - 캐싱의 최소 단위= Monorepo의 개별 워크스페이스가 정의하는 각 Task
    - frontend#build
- **캐시 키(Key) = [워크스페이스명 + Task명 + Task Input 해시]**
    - 캐시를 찾고 저장하는 기준은 이 세 가지 요소의 조합임
- **캐시 값(Value) = Task의 Output 결과물**
    - 캐시에 저장되는 건 Task 실행 후 생성되는 `outputs`에 명시된 파일들
- **Input 해시 계산에 의존 Task의 해시가 포함**
    - 변경사항이 Task Graph를 따라 **아래에서 위로 (의존하는 Task에서 의존받는 Task로)**
     정확하게 전파되서 영향을 받는 Task들만 재실행되는 **증분 빌드(Incremental Build)** 메커니즘
- **Turborepo는 '빌드 도구'가 아니다**
    - Turborepo는 실제 빌드, 테스트, 린팅을 직접 수행하는게 아니라 
    각 워크스페이스 package.json에 정의된 스크립트들을  **호출하고 결과를 캐싱해서**
     Monorepo의 Task 실행을 최적화하는 **"작업 실행 오케스트레이터"**

<br />

### **Turborepo 캐시의 저장 방식**

Turborepo의 캐싱 메커니즘은 휘발성인 RAM 기반이 아닌라 **지속성이 보장되는 스토리지 기반**으로 작동한다.

터보레포의 캐싱은 수명과 접근성이 중요하기 때문이다.

<br />

#### **로컬 캐시**

- **저장 위치**
    - 루트에 .turbo/ 숨김 디렉토리 내부에 저장
    - 각 TaskInput해시값 -Task결과물 연관지어서 관리
- 파일 구조
    - .turbo/ 디렉토리 내에 각 Task의 Input 해시 값을 키로 하는 서브디렉토리가 생성
    - `.turbo/<Task_해시값>/`
        - Task 실행 결과물이 압축된 형태로 저장
        - 실행 로그나 메타 데이터
- 저장방식
    - **Task 실행**
        - 캐시 미스 시, Task스크립트 실행
    - **Output 생성 및 수집**
        - Task완료되면 turbo.json의 outputs필드에 정의된 파일/디렉토리 식별되어 수집
    - **압축/저장**
        - 수집된 Output 파일들은 한 아카이브 파일에 압축해서 
        4단계에서 계산된 해시값을 이름으로 하는 서브디렉토리 아래에 둔다.
- 복원방식
    - **캐시 히트**
    - **압축 해제**
- 수명
    - 명시적으로 삭제되거나 Git 클린업 되지 않는 한 유지된다

<br />

#### **원격 캐시**

- 목적
    - 격 캐시는 로컬 캐시의 확장 개념으로, 캐시된 결과를 로컬 개발 환경을 넘어 팀원 간
     또는 CI/CD 파이프라인에서 공유하기 위해 사용한다.
- 저장위치
    - 클라우드 기반의 오브젝트 스토리지 서비스
- 동작 방식
    - **업로드**
        - 로컬에서 캐시 미스가 되서 Task실행 →결과물 생성되고, 로컬 캐시에 저장될때
        Turbo.json으로 설정되었다면 이 Output아카이브는 자동으로 원격 캐시 스토리지에 업로드
    - 다운로드
        - 다른 개발자나 CI/CD 환경에서 동일한 Task가 실행될 때,
         로컬 캐시 조회에 실패하면 
        Turborepo는 설정된 원격 캐시에서 해당 Task 해시를 가진 Output 아카이브를 요청하고 다운로드해서 로컬 파일 시스템에 복원
- 장점
    - **팀원 간 캐시 공유**
        - 한 개발자가 캐시 생성하면 다른 팀원은 원격캐시로 즉시 캐시 히트
    - **CI/CD 효율성**
        - CI/CD 파이프라인에서 매번 Task실행할 필요 없이 즉시 사용
    - **환경 독립성**
        - 로컬 환경이나 CICD가 초기화되어도 Task 결과물 지속

<br />

---

<br />

## 참고자료

https://turborepo.com/docs/crafting-your-repository/structuring-a-repository

https://www.ekino.fr/publications/monorepo-insights-nx-turborepo-and-pnpm-3-4/

https://turborepo.com/docs/crafting-your-repository/running-tasks#filtering-by-directory