# ESLint(flat config) — 규칙 결정과 함정

실사용 검증(2026-07~12): ESLint 10 + `typescript-eslint` 8을 쓰는 pnpm 모노레포의 공유 설정. 공유 설정 패키지 구조는 [config-packages.md](../monorepo/config-packages.md)를 본다.

## 규칙 결정

| 규칙 | 설정 | 이유 |
|---|---|---|
| `@typescript-eslint/consistent-type-definitions` | `["error", "type"]`, `**/*.d.ts`만 `off` | 객체 모양은 `type` 하나로 통일한다. 전역 타입 확장(예: `HTMLVideoElement`)은 선언 병합이 필요해 `interface`여야 하므로 `.d.ts`는 뺀다. |
| `@typescript-eslint/prefer-nullish-coalescing` | `ignorePrimitives: { string: true }` | 문자열은 `value?.trim() \|\| 기본값`처럼 빈 문자열까지 「값 없음」으로 보는 경우가 많다. 이를 `??`로 바꾸면 빈 문자열이 통과하는 버그가 된다. |
| `@typescript-eslint/no-unused-vars` | `args`·`vars`·`caughtErrors` 모두 `^_` 무시 | 시그니처를 맞추려고 받는 인자는 `_` 접두사로 의도를 드러낸다. |
| `no-restricted-imports`·`no-restricted-syntax` | 메시지에 이유와 근거 문서 경로를 넣는다 | 사람과 AI 에이전트 모두 lint 메시지만 보고 고칠 수 있다. 에이전트 지시문에 적던 규칙을 lint로 옮기면 지시문이 짧아진다. |

## 함정

### 같은 규칙을 다시 선언하면 옵션이 통째로 바뀐다

flat config에서 뒤쪽 설정이 같은 규칙을 다시 선언하면 옵션이 합쳐지지 않고 교체된다. 공유 설정의 `no-restricted-imports` 패턴을 앱이 자기 패턴으로 덮으면 공유 패턴이 사라진다. 공유 패키지에서 패턴 배열을 따로 export하고, 앱은 그 배열을 펼쳐 넣는다.

```js
// 공유 패키지
export const restrictedImportPatterns = [/* ... */];

// 앱
"no-restricted-imports": ["error", { patterns: [...restrictedImportPatterns, /* 앱 전용 */] }]
```

### `eslint-plugin-react-hooks` v7의 recommended는 React Compiler 규칙까지 켠다

React Compiler를 쓰지 않는데 v7 `recommended`를 그대로 extends하면 컴파일러 전제 규칙이 대량으로 걸린다. 컴파일러를 쓰기 전까지는 `rules-of-hooks`(`error`)와 `exhaustive-deps`(`warn`)만 직접 켠다.

### 오래된 런타임 대상 코드는 API 사용을 lint로 막는다

TypeScript `target`을 낮춰도 런타임 API(`Promise.allSettled`, `String.prototype.replaceAll` 등)는 변환되지 않는다. 구형 임베디드 브라우저(CEF 등)에서 도는 코드는 `no-restricted-properties`로 해당 API를 막고, 메시지에 대체 방법을 적는다. 이런 가드는 그 대상 앱에서만 쓰도록 별도 진입점(예: `./chrome73`)으로 낸다.

### 타입 정보 규칙은 tsconfig에 없는 파일에서 실패한다

`projectService`를 켜면 빌드용 tsconfig에 없는 파일(테스트, 스토리, `*.config.ts`, `scripts/*.mjs`)에서 파싱 오류가 난다. 이런 파일은 `ignores`에 넣거나, JS 파일에는 `tseslint.configs.disableTypeChecked`를 적용해 문법 규칙만 돌린다.
