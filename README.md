# Design System Portfolio

> 깊이있는 프론트엔드 개발 역량을 보여주는 프로덕션급 디자인 시스템

[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue.svg)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-18.3-61dafb.svg)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-6.0-646cff.svg)](https://vitejs.dev/)
[![Turborepo](https://img.shields.io/badge/Turborepo-2.3-ef4444.svg)](https://turbo.build/)

## 🎯 프로젝트 목표

이 프로젝트는 **3년차 프론트엔드 개발자**가 다음을 증명하기 위한 포트폴리오입니다:

- ✅ **타입 안전성**: TypeScript strict mode + Polymorphic 패턴
- ✅ **접근성 우선**: WCAG 2.1 AA 기준 준수
- ✅ **고성능**: Tree-shaking, 번들 최적화
- ✅ **확장 가능한 아키텍처**: Monorepo, 디자인 토큰 시스템
- ✅ **협업 역량**: 문서화, 컨벤션, ADR

## 📦 패키지 구조

```
design-system-portfolio/
├── packages/
│   ├── core/          # React 컴포넌트 라이브러리
│   ├── tokens/        # 디자인 토큰 (색상, 타이포그래피 등)
│   └── utils/         # 공통 유틸리티 함수
├── apps/
│   └── docs/          # Storybook 문서화
└── docs/
    ├── architecture/  # 아키텍처 결정 기록 (ADR)
    ├── design-system-philosophy.md
    └── component-api-guidelines.md
```

## 🚀 빠른 시작

### 1. 의존성 설치

```bash
yarn install
```

### 2. 개발 서버 실행

```bash
# Storybook 실행 (http://localhost:6006)
yarn dev
```

### 3. 빌드

```bash
# 모든 패키지 빌드
yarn build

# 특정 패키지만 빌드
yarn workspace @yourname/design-system-core build
```

## 🛠️ 기술 스택

### 코어
- **React 18.3**: 최신 Concurrent 기능 활용
- **TypeScript 5.7**: Strict mode + 고급 타입 패턴
- **Vite 6.0**: 빠른 빌드 및 HMR

### 모노레포
- **Turborepo**: 빌드 캐싱 및 병렬 실행
- **Yarn Workspaces**: 패키지 관리

### 컴포넌트 아키텍처
- **Radix UI**: 접근성 기반 헤드리스 컴포넌트
- **CVA (class-variance-authority)**: 타입 안전한 variant 시스템
- **clsx**: className 병합

### 문서화 & 테스팅
- **Storybook 8**: 인터랙티브 문서화
- **Vitest**: 단위 테스트 (향후 추가)
- **Testing Library**: 컴포넌트 테스트 (향후 추가)

## 📖 주요 문서

### 아키텍처
- [ADR 001: Monorepo 구조](./docs/architecture/001-monorepo-structure.md)
- [ADR 002: TypeScript Strict Mode 전략](./docs/architecture/002-typescript-strict-mode.md)
- [ADR 003: Vite 빌드 도구](./docs/architecture/003-build-tooling.md)

### 설계 철학
- [디자인 시스템 철학](./docs/design-system-philosophy.md)
- [컴포넌트 API 가이드라인](./docs/component-api-guidelines.md)

## 🎨 핵심 기능 (개발 예정)

### Week 1-2: 기초 컴포넌트
- [ ] Button (Polymorphic + CVA)
- [ ] Input (Controlled/Uncontrolled)
- [ ] 디자인 토큰 시스템 (색상, 타이포그래피)

### Week 3-4: 복합 컴포넌트
- [ ] Select (Compound Component 패턴)
- [ ] Modal (Focus Trap, Portal)
- [ ] Accordion

### Week 5-6: 고급 기능
- [ ] Form (React Hook Form 통합)
- [ ] Table (가상 스크롤)
- [ ] Toast (상태 관리)

## 🧪 개발 워크플로우

### 1. 새 컴포넌트 추가

```bash
# packages/core/src/components/{ComponentName}/
├── ComponentName.tsx       # 컴포넌트 구현
├── ComponentName.stories.tsx  # Storybook 스토리
├── ComponentName.test.tsx  # 테스트 (향후)
└── index.ts                # Export
```

### 2. Storybook으로 개발

```bash
yarn dev
# http://localhost:6006 접속
```

### 3. 타입 체크 & 린트

```bash
# 모든 패키지 타입 체크
yarn type-check

# 린트
yarn lint
```

## 📊 성능 목표

### 번들 사이즈
- 전체 라이브러리: < 50KB (gzipped)
- Button (Tree-shaken): < 5KB
- Input: < 3KB
- Select: < 10KB

### 접근성
- Lighthouse Accessibility: 100점
- axe DevTools: 0 violations

### 빌드 속도
- 전체 빌드: < 10초
- 개발 서버 시작: < 2초

## 💡 학습 포인트

이 프로젝트를 통해 학습/증명하는 내용:

### TypeScript
- Polymorphic Component 패턴
- Generic을 활용한 타입 추론
- Utility Types (VariantProps 등)
- Conditional Types

### React
- Compound Component 패턴
- Controlled/Uncontrolled 패턴
- Custom Hooks
- Context API 최적화

### 성능
- Tree-shaking 최적화
- 번들 사이즈 분석
- React.memo, useMemo, useCallback

### 접근성
- ARIA 속성 올바른 사용
- 키보드 네비게이션
- Focus 관리
- 스크린 리더 지원

### 협업
- Monorepo 구조
- ADR (Architecture Decision Records)
- 일관성 있는 API 디자인
- 코드 컨벤션

## 🎓 면접 대비 질문 & 답변

### Q1: "왜 Monorepo를 선택했나요?"

> 디자인 시스템은 core, tokens, utils가 강하게 결합되어 있습니다.
> Turborepo를 사용하면 캐싱으로 빌드 속도가 5배 빨라지고,
> 타입 변경 시 모든 패키지에서 즉시 에러를 확인할 수 있어
> 개발 생산성이 크게 향상됩니다.

### Q2: "Polymorphic 패턴을 왜 사용하나요?"

> Button 컴포넌트를 a, button, Link 등 다양한 요소로 렌더링하면서도
> 타입 안전성을 유지하기 위해 사용했습니다.
> `<Button as="a" href="/link">`처럼 사용하면
> href가 필수로 타입 체크되어 런타임 에러를 방지합니다.

### Q3: "접근성을 어떻게 보장하나요?"

> 모든 컴포넌트는 Radix UI를 기반으로 WCAG 2.1 AA를 준수합니다.
> Storybook의 a11y addon으로 자동 검사하고,
> 키보드 네비게이션, ARIA 속성, Focus 관리를 모두 구현했습니다.

## 📚 참고 자료

### 영감을 받은 디자인 시스템
- [Radix UI](https://www.radix-ui.com/)
- [Shadcn/ui](https://ui.shadcn.com/)
- [Chakra UI](https://chakra-ui.com/)
- [Park UI](https://park-ui.com/)

### 학습 자료
- [TypeScript Deep Dive](https://basarat.gitbook.io/typescript)
- [React Aria - Accessibility](https://react-spectrum.adobe.com/react-aria/)
- [Turborepo Handbook](https://turbo.build/repo/docs/handbook)

## 🗓️ 개발 로드맵

### Phase 1: 기초 구축 (Week 1-2) ✅
- [x] Monorepo 설정
- [x] TypeScript, ESLint, Prettier
- [x] Storybook 설정
- [x] 아키텍처 문서 작성
- [ ] 디자인 토큰 시스템
- [ ] Button 컴포넌트

### Phase 2: 핵심 컴포넌트 (Week 3-4)
- [ ] Input, Textarea
- [ ] Select, Checkbox, Radio
- [ ] Modal, Dialog
- [ ] Accordion, Tabs

### Phase 3: 고급 기능 (Week 5-6)
- [ ] Form 통합
- [ ] Table (가상 스크롤)
- [ ] Toast, Tooltip
- [ ] 테스트 커버리지 80%+

### Phase 4: 최적화 & 배포 (Week 7-8)
- [ ] 번들 사이즈 최적화
- [ ] CI/CD 구축
- [ ] npm 패키지 배포
- [ ] 문서 사이트 배포

## 📝 라이선스

MIT

---

**제작자**: [Your Name]
**목적**: Doublt 및 유사 기업 프론트엔드 개발자 지원용 포트폴리오
**시작일**: 2025-12-05
