# pnpm + Turbo 모노레포의 Vitest 운용

실사용 검증(2026-05~12): 앱과 패키지 25개가 넘는 워크스페이스가 이 방식으로 테스트하고, PR CI에서 전체를 돌린다.

## 결정

| 결정 | 이유 |
|---|---|
| 패키지마다 `vitest.config.ts`를 둔다 | 각 패키지가 자기 `test` 스크립트를 갖는다. 그래서 turbo가 패키지 단위로 캐시하고, 바뀐 패키지와 그 소비자만 다시 돌린다. 루트 workspace 설정 하나로 돌리면 이 캐시를 쓰지 못한다. |
| turbo `test`는 `dependsOn: ["^build"]` | 패키지를 `exports`의 `dist`로 소비하는 구조라 의존 패키지의 빌드 산출물이 있어야 테스트가 import에 성공한다. |
| `environment: "node"`가 기본이다 | UI 패키지도 DOM과 분리한 순수 로직만 테스트해 node 환경에서 돈다. jsdom 같은 DOM 환경은 컴포넌트 렌더링을 테스트할 때만 켠다. |
| `include: ["src/**/*.test.ts"]`로 위치를 고정한다 | 빌드 산출물이나 실험용 디렉터리(lab 등)의 테스트가 섞이지 않는다. 별도 실험 테스트는 `test:lab` 같은 다른 스크립트와 turbo 태스크로 나눈다. |

```ts
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    environment: "node",
    include: ["src/**/*.test.ts"],
  },
});
```

```json
// turbo.json
{
  "tasks": {
    "test": { "dependsOn": ["^build"], "outputs": [] }
  }
}
```

## 함정

### 테스트 파일이 없으면 `vitest run`이 실패한다

`test` 스크립트는 있는데 테스트 파일이 없는 패키지에서 `vitest run`은 종료 코드 1을 낸다. CI에서 전체 `turbo test`가 이 패키지 하나 때문에 빨개진다. 아직 테스트가 없는 패키지는 `vitest run --passWithNoTests`로 둔다. 파일이 생기면 그대로 실행된다.

### 첫 테스트가 콜드 스타트로 기본 타임아웃(5초)을 넘긴다

WASM 인코더처럼 첫 호출에 초기화 비용이 큰 모듈은 CI 러너에서 첫 케이스만 5초를 넘긴다. 같은 파일의 나머지 케이스는 빠르게 끝난다. 그 케이스 하나만 타임아웃을 늘리면 실행 순서가 바뀔 때 다시 터진다. 패키지 설정의 `testTimeout`을 올린다.

```ts
test: {
  // CI 러너에서 인코더 첫 호출이 기본 5초를 넘긴다
  testTimeout: 20_000,
}
```
