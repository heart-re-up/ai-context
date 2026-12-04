# Renovate — pnpm 모노레포 설정 결정과 함정

설치법과 옵션 설명은 [공식 문서](https://docs.renovatebot.com/configuration-options/)를 본다. 이 문서는 무엇을 고를지와 그 근거만 다룬다.

근거로 삼은 설정(2026-12 확인):
[vitejs/vite](https://github.com/vitejs/vite/blob/main/.github/renovate.json5) ·
[vuejs/core](https://github.com/vuejs/core/blob/main/.github/renovate.json5) ·
[vitest-dev/vitest](https://github.com/vitest-dev/vitest/blob/main/.github/renovate.json5)

## 출발점

세 저장소가 공통으로 쓰는 뼈대다.

```json5
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["config:recommended", "schedule:weekly", "group:allNonMajor"],
  "rangeStrategy": "bump",
  "postUpdateOptions": ["pnpmDedupe"], // vite, vitest
  "minimumReleaseAge": "24 hours",     // vue는 24 hours, vite는 npm에만 1440 minutes, vitest는 7 days
  "packageRules": [
    { "matchDepTypes": ["peerDependencies"], "enabled": false }
  ]
}
```

| 결정 | 이유 |
|---|---|
| `schedule:weekly` + `group:allNonMajor` | 마이너·패치는 일주일에 PR 하나로 모은다. 메이저만 따로 PR이 열려 리뷰할 곳이 분명해진다. |
| `rangeStrategy: "bump"` | 기본값 `auto`는 범위 안의 업데이트면 lockfile만 바꾸고 `^1.0.0`을 그대로 둔다. `bump`는 `^1.2.0`으로 올려 `package.json`이 실제로 쓰는 최소 버전을 드러낸다. |
| `pnpmDedupe` | 업데이트 뒤 `pnpm dedupe`를 돌려 lockfile에 같은 패키지의 여러 버전이 쌓이지 않게 한다. |
| `minimumReleaseAge` | 공개 직후 회수되거나 오염된 버전을 피한다. vitest는 pnpm의 `minimumReleaseAge`(`pnpm-workspace.yaml`)와 값을 맞춘다. 맞추지 않으면 Renovate가 pnpm이 거부할 버전을 제안한다. |
| peer 의존성 업데이트 끄기 | 라이브러리의 peer 범위는 지원 범위 선언이다. 자동으로 올리면 사용자 쪽 호환 범위가 이유 없이 좁아진다. |

## 그룹은 경로보다 도구 계열로 묶는다

vue는 `test`, `build`, `lint`, `compiler`처럼 함께 깨지고 함께 고치는 패키지끼리 묶는다(`matchPackageNames`의 glob, 예: `"@vitest{/,}**"`). 경로(`apps/**`, `packages/**`)로 묶으면 서로 무관한 업데이트가 한 PR에 섞인다. 그러면 CI가 실패했을 때 원인 패키지를 찾기 어렵다.

## `ignoreDeps`에는 이유 주석을 단다

세 저장소 모두 `node`, `typescript`, 번들러처럼 **직접 올리는** 의존성과, 패치했거나 고정한 의존성을 `ignoreDeps`에 둔다. 항목마다 왜 막았는지 주석이나 이슈 링크를 붙인다. 그래야 나중에 풀어도 되는 시점을 판단할 수 있다.

## GitHub Actions는 digest로 고정한다

vite와 vitest는 `matchDepTypes: ["action"]`에 `pinDigests: true`를 건다. 태그는 다시 가리킬 수 있어서 공급망 공격에 취약하기 때문이다. vitest는 `actions/*`, `github/*` 공식 액션만 예외로 둔다.

## 함정

- **`ignoreDeps`는 정확한 이름만 받는다.** `"@scope/*"` 같은 패턴은 동작하지 않는다. 공식 문서 표현은 "Currently it supports only "exact match" dependency names and not any patterns."이다. 패턴으로 막으려면 `packageRules`에서 `matchPackageNames: ["@scope/**"]`에 `enabled: false`를 쓴다.
- **옵션 이름이 바뀌었다.** `baseBranches`는 `baseBranchPatterns`로 이름이 바뀌었다. `matchPaths`와 `matchPackagePatterns`는 현재 문서에 없다. 대신 `matchFileNames`와 `matchPackageNames`를 쓰고, 둘 다 glob과 정규식을 받는다. 오래된 블로그나 예시를 복사할 때 특히 주의한다.
- **`minimumReleaseAge`는 릴리스 시각이 있어야 동작한다.** 데이터소스가 타임스탬프를 주지 않으면 기본 동작(`minimumReleaseAgeBehaviour: "timestamp-required"`)에서 해당 업데이트가 보류된다. PR에는 `renovate/stability-days` 상태 검사가 붙는다.
- **`timezone`을 두지 않으면 `schedule`이 UTC 기준이다.** `"before 3am on monday"` 같은 스케줄은 `timezone`과 함께 쓴다.
