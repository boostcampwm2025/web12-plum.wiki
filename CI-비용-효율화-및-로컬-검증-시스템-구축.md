> [!TIP]
> - [Upstream 워크플로우를 채택하면서](https://github.com/boostcampwm2025/web12-boostcamp/wiki/%EC%9B%8C%ED%81%AC%ED%94%8C%EB%A1%9C%EC%9A%B0-%EB%B9%84%EA%B5%90-%EB%B0%8F-%EC%84%A0%ED%83%9D), CI 비용을 절감하기 위해 개발자 실수를 최소화하는 방안을 마련했습니다.
> - 좀 더 자세한 내용은 [노션](https://determined-stocking-787.notion.site/Husky-lint-staged-2c48d7a2ae9b81d9a6b9e8f7d9661a50)에서 확인 가능합니다.

## CI 비용 효율화의 필요성
- 문제: CI 비용은 '총 실행 시간'과 '재실행 횟수'에 따라 증가합니다. `feature` 브랜치에 CI를 적용할 때, 코드 스타일 불일치나 간단한 린트 오류로 인해 CI가 불필요하게 실패하고 재실행되는 횟수를 줄여야 합니다.

- 목표: 코드 스타일 불일치나 간단한 린트 오류 같은 문제는 CI까지 갈 필요 없이 더 이른 단계(로컬)에서 잡는 것이 효율적입니다. 실제 버그나 로직 에러는 CI의 테스트 단계를 통해 검출합니다.

<br/>

## Git 훅(Hook) 시스템을 활용한 사전 검사
`Prettier`와 `ESLint` 같은 검사 도구를 Git의 훅(Hook) 시스템을 사용하여 개발자의 로컬 환경에서 실행합니다.
- Git 훅 스크립트의 단점: `.git/hooks/` 폴더에 직접 스크립트를 작성하고 관리해야 하므로, 팀 단위 프로젝트에서 일관성을 유지하기 어렵습니다.

<br/>

## Husky와 lint-staged를 통한 로컬 검증 표준화
Git 훅 관리의 단점을 보완하고 검증 효율을 극대화하기 위해 `Husky`와 `lint-staged`를 도입합니다.

### Husky 라이브러리

- Git 훅을 `.git/hooks/` 대신 프로젝트 레벨(`package.json`)에서 쉽게 정의하고 관리하여 팀 전체의 훅 설정 일관성을 확보합니다.
- 단독 사용 시 문제: `pre-commit` 시 전체 파일을 대상으로 검사하게 되어 속도가 느리고, 내가 커밋하지 않은 파일의 오류로 인해 커밋이 실패하는 문제가 발생합니다.

### lint-staged 라이브러리

- Husky 단독 사용 시의 단점을 보완하기 위해 사용합니다.
- Husky의 `pre-commit` 훅을 통해 실행되며, 이번 커밋에 포함된 파일들(Staged changes)만 대상으로 검사를 수행합니다.
> ESLint나 Prettier에 의해 수정된 파일이 있을 경우, lint-staged가 자동으로 해당 수정본을 다시 Staging Area에 반영(git add)한 후 커밋을 정상적으로 진행시켜 줍니다.

> [!NOTE]
> - **Husky → Git 훅 관리** (언제)
> - **lint-staged → 변경된 파일만 검사** (무엇을)

<br/>

## 최종 워크플로우

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/bb42603c-5e68-43e8-a741-37860e853427" />

<br/>
<br/>

1. 로컬 작업 후 커밋 시도 (`git commit`)
2. Husky 활성화: pre-commit 훅이 발동됩니다.
3. lint-staged 실행: Staging Area의 파일들을 대상으로 Prettier 포매팅 및 ESLint 검사를 실행합니다.
4. 검사 통과: 검사 통과 시에만 커밋이 완료됩니다.
5. 푸시 및 CI 시작(원격): 커밋된 코드를 푸시 (`git push`) 후 PR을 생성하면 CI가 시작됩니다.
> 로컬에서 대부분의 스타일/린트 오류를 걸러내므로, 원격 저장소에 푸시된 후 GitHub Actions의 최종 CI 테스트는 효율적으로 실행됩니다.