# 모노레포 공유 설정 패키지(`packages/tooling-*`)

실사용 검증(2026-07~12): 30개가 넘는 워크스페이스가 이 구조로 ESLint·TypeScript·Prettier 설정을 공유한다.
비교 근거: [Turborepo 기본 예제](https://github.com/vercel/turborepo/tree/main/examples/basic/packages)의 `eslint-config`·`typescript-config`.

## 구조

```
packages/
├── tooling-eslint-config/       # base.mjs, react.mjs, package.mjs(팩토리)
├── tooling-typescript-config/   # base.json, app.json, lib.json
└── tooling-prettier-config/     # index.mjs
```

| 결정 | 이유 |
|---|---|
| 이름을 `tooling-*`로 묶는다 | 라이브러리(`lib-*`, `ui-*`)와 한눈에 구분된다. lint·typecheck 대상에서 뺄 때도 glob 하나로 고를 수 있다. |
| 빌드 없이 `.mjs`·`.json`을 그대로 둔다 | 설정 파일은 도구가 직접 읽는다. 빌드 단계가 없어야 `pnpm install` 직후 바로 쓸 수 있고, turbo 의존 그래프에도 끼지 않는다. |
| `exports`로 진입점을 이름 붙인다 | `"./react": "./react.mjs"`, `"./lib": "./lib.json"`처럼 쓴다. 그러면 소비 쪽은 `@project/tooling-typescript-config/lib`로 가져오고, 파일을 옮겨도 소비 쪽 import는 바뀌지 않는다. |
| 플러그인은 설정 패키지 자신의 의존성으로 둔다 | `globals`, `typescript-eslint` 같은 플러그인은 설정 파일이 import하는 것이다. pnpm은 의존성을 엄격하게 격리하므로, 소비 패키지에만 설치돼 있으면 설정 패키지 쪽에서 해석되지 않는다. `eslint`·`typescript` 본체는 소비 쪽과 버전을 맞추려고 `peerDependencies`로 둔다. |

## ESLint: 배열 대신 팩토리를 내보낸다

타입 정보를 쓰는 규칙(`projectService`)은 `tsconfigRootDir`이 **호출하는 쪽의 디렉터리**여야 한다. 공유 패키지가 이 값을 미리 정할 수 없으므로, 설정 배열 대신 팩토리를 내보낸다.

```js
// packages/tooling-eslint-config/package.mjs
export function createPackageConfig({ tsconfigRootDir, react = false, ignores = [] }) {
  return [
    { ignores: [...nonSourceIgnores, ...ignores] },
    ...(react ? reactConfig : baseConfig),
    { languageOptions: { parserOptions: { projectService: true, tsconfigRootDir } } },
    // tsconfig에 없는 JS 스크립트는 타입 정보를 못 얻으므로 문법 규칙만 적용한다
    { files: ["**/*.{js,mjs,cjs}"], ...tseslint.configs.disableTypeChecked },
  ];
}

// apps/api/eslint.config.mjs
export default createPackageConfig({ tsconfigRootDir: import.meta.dirname });
```

테스트·스토리·도구 설정 파일처럼 빌드용 tsconfig에서 빠진 파일은 타입 정보 규칙이 읽지 못해 오류가 난다. 팩토리의 기본 `ignores`에 넣어 둔다.

## TypeScript: `compilerOptions`만 공유한다

`base.json`에 공통 엄격 옵션을 두고, `app.json`(번들러 앱)과 `lib.json`(`declaration`·`outDir`)이 그것을 extends한다. `include`·`exclude`는 공유하지 않는다. extends한 설정의 경로는 기반 파일 위치 기준으로 해석되기 때문이다([troubleshooting](./troubleshooting.md#공유-tsconfig를-extends하면-ts18003-no-inputs-were-found)).
