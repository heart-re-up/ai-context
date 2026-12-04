# ai-context

여러 프로젝트에서 재사용하는 AI용 팁 저장소다. 특정 프로젝트와 무관하게 유지한다. 담는 것은 두 가지뿐이다.

- **직접 겪고 검증한 함정**: 증상, 원인, 해결.
- **직접 정한 규약과 결정**: 무엇을 골랐고 왜 골랐는지.

## 쓰기 규칙

AI 에이전트가 이 저장소를 고칠 때도 이 규칙을 따른다.

1. **사용자가 요청했을 때만 고친다.** 프로젝트 작업 중에 「범용 지식 같다」는 판단만으로 문서를 추가하거나 고치지 않는다.
2. **프로젝트 이름·경로·구조를 쓰지 않는다.** 앱·패키지 이름은 `@project/*`, `apps/api`처럼 일반화한다. 「○○ 프로젝트에서 확인함」 대신 「실사용 검증됨」과 날짜를 쓴다.
3. **튜토리얼을 쓰지 않는다.** 설치 방법, 옵션 설명, 「빠른 시작」처럼 공식 문서를 요약한 내용은 넣지 않는다. 모델이 이미 알고, 버전이 바뀌면 낡는다.
4. **근거를 붙인다.** 결정에는 이유와 함께 실제 오픈소스 저장소의 설정 링크나 직접 검증한 기록을 붙인다. 함정에는 재현한 증상과 원인을 적는다. 근거가 없으면 쓰지 않는다.
5. **짧게 쓴다.** 문서 하나는 주제 하나만 다룬다.

## 구조

Cursor Project Rules로 바로 동작하도록 `docs/`(배경·상세)와 `rules/`(Cursor가 자동 로드하는 `.mdc` 라우터)로 나눈다. 그래서 컨슈머 프로젝트에서는 `.cursor/rules/` 아래(예: `.cursor/rules/ai-context`)에 서브모듈로 둔다. `.cursor/rules/` 밖에 두면 Cursor가 `rules/*.mdc`를 인식하지 못한다.

```
ai-context/
├── docs/
│   ├── automation/   # Renovate, Cursor Cloud Agent 함정
│   ├── conventions/  # 코드 주석·React 컴포넌트·훅 규약
│   ├── docker/       # 모노레포 Node 서버 이미지
│   ├── git/          # 개인 git 확장 명령
│   ├── monorepo/     # 설정 패키지 구조, 구성 중 겪은 문제
│   ├── node/         # NestJS·Prisma 런타임 함정
│   ├── quality/      # ESLint 설정
│   ├── vite/         # dev 서버·optimizeDeps·하이드레이션 함정
│   ├── vitest/       # 모노레포 Vitest 운용과 CI 함정
│   ├── vscode/       # 추천 확장과 설정
│   ├── wasm/         # COOP/COEP 제약과 함정
│   └── typescript.md
└── rules/            # 주제별 slim 라우터 (.mdc)
```

각 `rules/*.mdc`는 핵심만 몇 줄로 적고 상세는 `docs/`를 링크한다. 트리거는 그 주제를 얼마나 자주 참고해야 하는지로 고른다.

- 해당 파일을 다룰 때마다 필요하면 `globs`를 쓴다. 예: `comments.mdc`, `conventions.mdc`.
- 증상이 맞을 때만 필요하면 `description`을 쓴다. 예: `monorepo.mdc`, `node.mdc`.
- 온보딩 때 한 번 보는 주제는 라우터 없이 `docs/`만 둔다. 예: `vscode/`.

## 서브모듈 사용

```bash
# 추가
git submodule add https://github.com/heart-re-up/ai-context.git .cursor/rules/ai-context

# 최신으로 올리기
git submodule update --remote .cursor/rules/ai-context
```

서브모듈 안에서 고친 내용은 이 저장소에 먼저 커밋·푸시한다. 그다음 컨슈머 프로젝트에서 서브모듈 포인터를 커밋한다. 순서가 바뀌면 원격에 없는 커밋을 가리키게 되어 CI의 `git submodule update`가 실패한다.
