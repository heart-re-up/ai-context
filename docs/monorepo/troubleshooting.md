# 모노레포(pnpm + Turbo) 구성 때 겪은 문제

## TypeScript

### 공유 tsconfig를 extends하면 `TS18003: No inputs were found`

```bash
error TS18003: No inputs were found in config file
```

**원인**: `extends`한 설정의 `include`·`exclude`·`files`는 **기반 설정 파일 위치** 기준으로 해석된다. 공유 설정 패키지(`packages/tooling-typescript-config/lib.json` 등)에 `include: ["src"]`를 두면 각 패키지의 `src`가 아니라 설정 패키지의 `src`를 가리킨다.

**해결**: 공유 설정에는 `compilerOptions`만 두고, `include`·`exclude`는 각 패키지의 `tsconfig.json`에서 직접 선언한다.

```json
{
  "extends": "@project/typescript-config/lib",
  "include": ["src/**/*.ts", "src/**/*.tsx", "vite-env.d.ts"],
  "exclude": ["node_modules", "dist", "**/*.test.ts", "**/*.test.tsx"]
}
```

### `tsc -b --noEmit`과 project references 조합 — TS6310

```bash
tsconfig.json(24,5): error TS6310: Referenced project '.../packages/lib-shared' may not disable emit.
```

**원인**: `tsc -b`(빌드 모드)에 넘긴 `--noEmit`은 참조된 composite 프로젝트에도 전파된다. composite 프로젝트는 정의상 `.d.ts`를 emit해야 하므로 이 조합 자체가 실패한다. 참조 패키지를 먼저 빌드해도 해결되지 않는다(빌드 순서·캐시 문제가 아님).

**해결**: `references`가 있는 패키지의 `typecheck` 스크립트에서 `--noEmit`을 뺀다. `dist`는 `.gitignore` 대상이라 emit 자체는 부작용이 없다.

```json
{
  "scripts": {
    "typecheck": "tsc -b"
  }
}
```

`references`가 없는 패키지나 `-b` 없이 `tsc --noEmit`만 쓰는 앱은 영향이 없다.

### NestJS DTO·엔터티 프로퍼티에 `TS2564`

```bash
error TS2564: Property 'name' has no initializer and is not definitely assigned in the constructor
```

**원인**: `strictPropertyInitialization`이 켜진 상태에서, 생성자 없이 데코레이터와 프레임워크가 값을 채우는 클래스를 선언했다.

**해결**: 프레임워크가 채우는 프로퍼티에는 definite assignment(`!`)를 붙인다. 공유 설정에서 `strictPropertyInitialization`을 끄면 다른 패키지의 실수까지 가려지므로 끄지 않는다.

```typescript
export class User {
  @ApiProperty()
  id!: number;
}
```

## ESLint

### 공유 flat config에서 `globals is not defined`

공유 ESLint 설정 패키지의 환경별 파일(`node.mjs`, `browser.mjs`)에서 `globals.node`를 쓰면서 `import globals from "globals"`를 빠뜨리기 쉽다. 이때 `globals`는 설정 패키지 자신의 의존성으로 선언해야 한다. 소비하는 패키지에만 설치돼 있으면 pnpm의 엄격한 의존성 격리 때문에 설정 패키지 쪽에서 해석되지 않는다.
