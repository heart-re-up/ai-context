# TypeScript — 모노레포 tsconfig 결정과 함정

실사용 검증(2026-07~12): pnpm + Turbo 모노레포에서 라이브러리 30여 개를 `tsc -b`로 빌드하고, NestJS API와 Vite 앱이 그 `dist`를 소비한다.

## 라이브러리 패키지

```json
{
  "compilerOptions": {
    "composite": true,
    "tsBuildInfoFile": "./node_modules/.tmp/tsconfig.tsbuildinfo",
    "target": "ES2022",
    "lib": ["ES2023"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "outDir": "dist",
    "rootDir": "src",
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "strict": true,
    "isolatedModules": true,
    "moduleDetection": "force",
    "skipLibCheck": true
  },
  "include": ["src"],
  "exclude": ["src/**/*.test.ts"],
  "references": [{ "path": "../lib-shared" }]
}
```

| 결정 | 이유 |
|---|---|
| `composite` + `references` + `tsc -b` | 의존 패키지를 참조 순서대로 빌드하고, 바뀌지 않은 패키지는 건너뛴다. |
| `rootDir: "src"`, 테스트는 `exclude` | `dist`가 `src` 구조를 그대로 따르고, 테스트 파일이 산출물에 들어가지 않는다. |
| `declarationMap` | 소비하는 쪽에서 「정의로 이동」하면 `.d.ts`가 아니라 원본 `.ts`로 간다. |
| DOM이 필요한 패키지만 `lib`에 `"DOM"`을 넣는다 | 서버용 패키지가 브라우저 전역(`window` 등)을 실수로 쓰면 타입 단계에서 잡힌다. |

## 함정

### `moduleResolution: "bundler"` 라이브러리를 Node ESM이 로드하면 `ERR_MODULE_NOT_FOUND`

```
Error [ERR_MODULE_NOT_FOUND]: Cannot find module '.../dist/time/types'
  imported from '.../dist/time/index.js'
```

`bundler` 해석은 확장자 없는 상대 import(`./types`)를 허용하고, `tsc`는 그대로 emit한다. 번들러는 이를 보강하지만 Node ESM 로더는 `types.js`로 보강하지 않는다. 디스크에 `types.js`가 있어도 실패한다.

**해결**: Node가 직접 로드하는 패키지는 상대 import에 `.js`를 붙인다(`import { x } from "./types.js"`). 앱을 `module`·`moduleResolution: "nodenext"`로 두면 컴파일러가 확장자 누락을 오류로 잡는다. 기존 산출물을 고칠 수 없다면 `node --import tsx`로 띄워 해석을 맡기는 우회도 있다. 다만 런타임에 로더가 하나 더 붙는다.

### `tsc -b --noEmit`은 references와 함께 쓸 수 없다

`TS6310`이 난다. [monorepo/troubleshooting.md](./monorepo/troubleshooting.md#tsc--b---noemit과-project-references-조합--ts6310)를 본다.

### extends한 설정의 `include`는 기반 파일 기준이다

공유 tsconfig에 `include`를 두면 각 패키지가 아니라 공유 패키지의 경로를 가리킨다. [monorepo/troubleshooting.md](./monorepo/troubleshooting.md#공유-tsconfig를-extends하면-ts18003-no-inputs-were-found)를 본다.
