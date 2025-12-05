# ADR 003: Vite 기반 빌드 도구 선택

## 상태
✅ **Accepted** (2025-12-05)

## 컨텍스트

라이브러리 빌드 도구로는 Webpack, Rollup, esbuild, Vite 등이 있으며, 각각의 장단점이 있습니다.

## 결정

**Vite (+ Rollup)**를 빌드 도구로 채택합니다.

## 비교 분석

| 도구 | 빌드 속도 | 번들 최적화 | Tree-shaking | DX | 러닝 커브 |
|------|----------|------------|--------------|-----|----------|
| Webpack | 느림 | ⭐⭐⭐ | ⭐⭐ | 보통 | 높음 |
| Rollup | 빠름 | ⭐⭐⭐ | ⭐⭐⭐ | 좋음 | 중간 |
| esbuild | 매우 빠름 | ⭐⭐ | ⭐⭐ | 좋음 | 낮음 |
| **Vite** | **매우 빠름** | **⭐⭐⭐** | **⭐⭐⭐** | **최고** | **낮음** |

## Vite 선택 이유

### 1. 개발 경험 (DX)
```bash
# HMR 속도 비교
Webpack: ~3-5초
Vite: ~50-100ms (50배 빠름)
```

**디자인 시스템 개발 시나리오:**
- 컴포넌트 수정 → Storybook 즉시 반영
- CSS 변경 → 페이지 새로고침 없이 반영
- TypeScript 에러 → 즉시 피드백

### 2. 라이브러리 모드 최적화

```typescript
// vite.config.ts
export default defineConfig({
  build: {
    lib: {
      entry: resolve(__dirname, 'src/index.ts'),
      formats: ['es'],  // ESM만 지원 (모던 빌드)
    },
    rollupOptions: {
      external: ['react', 'react-dom'],  // Peer deps 제외
      output: {
        preserveModules: true,  // Tree-shaking 최적화
      },
    },
  },
});
```

**결과:**
- ✅ 사용자가 `import { Button }` 시 Button만 번들에 포함
- ✅ 미사용 컴포넌트는 자동 제거 (Tree-shaking)
- ✅ 번들 사이즈 최소화

### 3. 플러그인 생태계

```typescript
// 향후 추가 예정 플러그인
import react from '@vitejs/plugin-react';
import dts from 'vite-plugin-dts';  // .d.ts 파일 자동 생성
import { visualizer } from 'rollup-plugin-visualizer';  // 번들 분석

plugins: [
  react(),
  dts(),  // TypeScript 타입 정의 자동 생성
  visualizer(),  // 번들 사이즈 시각화
]
```

## 빌드 전략

### ESM Only (Modern Build)

**왜 CommonJS를 지원하지 않나?**

```json
{
  "이유": [
    "2025년 기준 모든 최신 도구는 ESM 지원",
    "Tree-shaking은 ESM에서만 완벽 동작",
    "번들 사이즈 20-30% 감소 효과",
    "Next.js, Vite 등 메이저 프레임워크 ESM 기본"
  ],
  "트레이드오프": "Node.js 12 이하 미지원 (무시 가능)"
}
```

### 번들 최적화 옵션

```typescript
// vite.config.ts (향후 고도화)
build: {
  rollupOptions: {
    output: {
      manualChunks: undefined,  // 청크 분리 없음 (라이브러리)
      preserveModules: true,    // 각 파일을 별도 모듈로 유지
    },
  },
  minify: false,  // 사용자 측에서 minify (디버깅 용이)
  sourcemap: true,  // 소스맵 제공
}
```

## 성능 벤치마크 (예상)

```
빌드 시간 (라이브러리 모드):
- Webpack: ~10-15초
- Vite: ~2-3초 (5배 빠름)

개발 서버 시작:
- Webpack: ~15-20초
- Vite: ~1-2초 (10배 빠름)
```

## 실무 연관성

### Doublt 같은 회사가 관심있는 이유

1. **빠른 개발 사이클**
   - 컴포넌트 수정 → 즉시 확인 → 빠른 이터레이션

2. **번들 사이즈 민감도**
   - B2B SaaS는 성능이 곧 사용자 경험
   - Tree-shaking으로 불필요한 코드 제거

3. **모던 스택 경험**
   - Vite는 2025년 프론트엔드 표준 도구
   - 최신 기술 트렌드 이해도 증명

## 모니터링 계획

### 번들 사이즈 추적
```bash
# 각 컴포넌트 사이즈 분석
npx vite-bundle-visualizer

# 목표:
# - Button: < 5KB
# - Input: < 3KB
# - Modal: < 10KB
```

### 빌드 성능
```bash
# Turbo 캐시 효과 측정
turbo run build --summarize
```

## 참고 사례

성공적인 Vite 기반 디자인 시스템:
- [Radix Themes](https://github.com/radix-ui/themes)
- [Park UI](https://github.com/cschroeter/park-ui)
- [shadcn/ui](https://ui.shadcn.com/) (Next.js + Vite)

## 다음 단계

- [ ] 번들 분석 자동화 (CI에 통합)
- [ ] 성능 벤치마크 실측 및 문서화
- [ ] Source map 최적화 (프로덕션 빌드)
