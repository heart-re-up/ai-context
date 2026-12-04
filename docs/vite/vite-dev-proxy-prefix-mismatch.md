# Vite 개발 서버 — `/api` 프록시가 항상 404

## 증상

프론트엔드가 `fetch('/api/...')`처럼 relative path로 요청하는데 응답이 항상 404다. 브라우저 Network 탭에는 요청이 dev 서버 포트(예: `localhost:3000`)로 찍힌다.

## 원인

dev proxy가 경로를 그대로 백엔드에 넘기는데, 백엔드 라우트에는 `/api` 접두사가 없다.

```typescript
// ❌ rewrite 없음: /api/auth/login → 백엔드에 /api/auth/login으로 도착
proxy: {
  '/api': {
    target: 'http://localhost:8080',
    changeOrigin: true,
  },
}

// ✅ rewrite로 접두사 제거: /api/auth/login → 백엔드에 /auth/login으로 도착
proxy: {
  '/api': {
    target: 'http://localhost:8080',
    changeOrigin: true,
    rewrite: (path) => path.replace(/^\/api/, ''),
  },
}
```

백엔드가 전역 접두사(예: NestJS `setGlobalPrefix('api')`)를 쓴다면 반대로 rewrite를 빼야 한다. 프론트엔드 경로, 프록시, 백엔드 라우트 세 곳의 접두사를 같이 확인한다.

## 헷갈리기 쉬운 점

Network 탭에 요청이 dev 서버 origin으로 보이는 것은 정상이다. relative path 요청은 브라우저가 항상 현재 페이지 origin으로 표시하고, 다른 호스트로 넘기는 일은 Vite dev 서버 안에서 일어나 브라우저에 보이지 않는다. 그래서 「프록시가 안 탄다」로 오진하기 쉽다.
