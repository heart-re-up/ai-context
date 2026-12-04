# WebAssembly (WASM) — 브라우저에서 겪는 제약과 함정

## 멀티스레드 WASM은 Cross-Origin Isolation이 필요하다

pthread 기반 멀티스레드 빌드(예: `@ffmpeg/ffmpeg` 멀티스레드 코어)는 `SharedArrayBuffer`가 있어야 동작한다. `SharedArrayBuffer`는 Spectre 대응으로 Cross-Origin Isolation 상태에서만 열린다. 그래서 다음 두 응답 헤더가 필요하다.

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

헤더가 없으면 `SharedArrayBuffer is not defined` 런타임 오류가 난다. 싱글스레드 빌드는 이 헤더 없이 동작하지만 느리다.

**부작용**: 헤더를 켜면 `window.opener`가 `null`이 되고, `crossorigin` 속성 없는 다른 출처 리소스(`<img>`, `<script>`)가 차단된다. 소셜 로그인 팝업, 광고, 서드파티 스크립트와 충돌하므로 헤더를 WASM이 필요한 경로에만 거는 편이 안전하다.

## 개발 서버 헤더와 배포 헤더는 따로 설정해야 한다

Vite의 `server.headers`·`preview.headers`는 로컬에서만 적용된다. 로컬에서 되던 기능이 배포 후 `SharedArrayBuffer is not defined`로 깨지면 호스팅 쪽 헤더 설정이 빠진 경우다.

```typescript
export default defineConfig({
  server: {
    headers: {
      "Cross-Origin-Opener-Policy": "same-origin",
      "Cross-Origin-Embedder-Policy": "require-corp",
    },
  },
  preview: {
    headers: {
      "Cross-Origin-Opener-Policy": "same-origin",
      "Cross-Origin-Embedder-Policy": "require-corp",
    },
  },
  optimizeDeps: {
    // WASM을 포함한 패키지가 esbuild 사전 번들링에 들어가면 바이너리 경로가 깨진다
    exclude: ["<wasm-package-name>"],
  },
});
```

**Azure**: Blob Storage의 Static Website(`$web` 컨테이너)는 응답 헤더를 바꿀 수 없다. COOP/COEP가 필요하면 Azure Static Web Apps의 `staticwebapp.config.json` `globalHeaders`를 쓰거나, 앞단에 Front Door 규칙을 둬야 한다.

## 자주 발생하는 오류

| 오류 메시지 | 원인 | 해결 방법 |
|---|---|---|
| `SharedArrayBuffer is not defined` | COOP/COEP 헤더 누락 | 개발 서버와 배포 환경 양쪽 헤더 확인 |
| `Failed to fetch` (WASM 로딩 실패) | CORS 또는 COEP로 차단 | 배포 환경 헤더와 리소스 `crossorigin` 확인 |
| WASM 패키지가 `optimizeDeps`에 포함됨 | Vite가 WASM 패키지를 esbuild로 사전 번들링 | `optimizeDeps.exclude`에 패키지 추가 |
| `out of memory` | WASM 선형 메모리 초과 | 대용량은 청크로 처리하고 처리 후 메모리 해제(`deleteFile`, `free` 등) |
| Worker에서 WASM 로딩 실패 | Worker 컨텍스트에서 모듈 경로 불일치 | `new URL(..., import.meta.url)` 기반 경로 사용 |

## 참고 자료

- [MDN — SharedArrayBuffer 보안 요구사항](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer#security_requirements)
- [web.dev — Cross-Origin Isolation 가이드](https://web.dev/cross-origin-isolation-guide/)
