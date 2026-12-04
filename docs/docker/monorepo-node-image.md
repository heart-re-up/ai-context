# pnpm + Turbo 모노레포의 Node 서버 이미지

실사용 검증(2026-07~09): NestJS API 3개와 백그라운드 워커 4개를 Azure Container Apps에 이 방식으로 배포한다.

## 결정: `turbo prune --docker` 멀티스테이지

```dockerfile
FROM node:22-slim AS pruner
WORKDIR /app
RUN corepack enable
COPY . .
RUN npx turbo prune --scope=@project/api --docker

FROM node:22-slim AS builder
WORKDIR /app
RUN corepack enable
COPY --from=pruner /app/out/json/ .
COPY --from=pruner /app/out/pnpm-lock.yaml ./pnpm-lock.yaml
RUN pnpm install --frozen-lockfile --ignore-scripts
COPY --from=pruner /app/out/full/ .
RUN pnpm turbo build --filter=@project/api

FROM node:22-slim AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app .
WORKDIR /app/apps/api
CMD ["node", "./dist/main.js"]
```

| 결정 | 이유 |
|---|---|
| `turbo prune --docker` | 대상 앱이 실제로 의존하는 워크스페이스 패키지만 남긴다. `out/json`(package.json들)과 `out/full`(소스)로 나뉘어 나온다. 그래서 의존성 설치 레이어가 소스 변경에 무효화되지 않는다. [Turborepo Docker 가이드](https://turborepo.com/docs/guides/tools/docker) |
| 이미지 안에서 빌드 | CI 러너와 이미지의 Node·OS가 달라도 산출물이 이미지 환경에서 만들어진다. 로컬에서 `docker build` 하나로 같은 결과를 재현할 수 있다. |
| `--ignore-scripts` | 설치 단계에서 의존성의 postinstall이 돌지 않게 한다. 네이티브 모듈이 없을 때만 쓴다(아래 함정). |
| 설정값은 이미지에 굽지 않는다 | 연결 문자열·스테이지 같은 값은 컨테이너 런타임 env로 주입한다. 이미지 하나를 여러 환경에 그대로 올린다. |

## 함정

### runner에서 `pnpm`으로 기동하면 콜드 스타트가 레지스트리에 의존한다

`CMD ["pnpm", "--filter", "...", "exec", "node", ...]`처럼 띄우면 corepack이 컨테이너 시작 때 pnpm을 내려받는다. 레지스트리가 느리거나 막히면 기동이 늦어지거나 실패한다. runner에서는 `corepack enable`을 빼고, 앱 디렉터리로 `WORKDIR`을 옮긴 뒤 `node`로 바로 띄운다.

### 빌드 중 코드 생성 단계가 env 존재를 검증한다

ORM 클라이언트 생성처럼 빌드에 포함된 코드 생성 단계가 설정을 로드하면서 DB URL 같은 env가 있는지 검사할 수 있다. 이미지 빌드에는 실제 값이 없으므로 builder 단계에만 접속하지 않는 더미 값을 `ENV`로 넣는다. 실제 값은 런타임 env로 덮는다.

### 네이티브 모듈이 있으면 `--ignore-scripts`를 쓸 수 없다

`better-sqlite3` 같은 네이티브 모듈은 install 스크립트에서 바이너리를 빌드한다. 이런 앱은 `--ignore-scripts`를 빼고, `-slim` 이미지에는 빌드 도구가 없으므로 builder 단계에 설치한다.

```dockerfile
RUN apt-get update \
  && apt-get install -y --no-install-recommends python3 make g++ \
  && rm -rf /var/lib/apt/lists/*
```

`-alpine`(musl)으로 바꾸면 glibc용 prebuilt 바이너리를 쓰지 못하는 네이티브 모듈이 있다. 베이스 이미지를 바꿀 때는 네이티브 의존성부터 확인한다.

## 남은 선택지

runner가 builder의 `/app`을 통째로 복사해 devDependencies까지 이미지에 들어간다. 이미지 크기가 문제가 되면 `pnpm deploy --prod`로 대상 앱만 따로 떼어내는 방식을 검토한다. 아직 실사용으로 검증하지 않았다.
