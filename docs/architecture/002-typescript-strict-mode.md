# ADR 002: TypeScript Strict Mode 및 고급 타입 전략

## 상태
✅ **Accepted** (2025-12-05)

## 컨텍스트

프로덕션급 디자인 시스템은 **런타임 에러를 최소화**하고 **타입 안전성**을 보장해야 합니다.

## 결정

**TypeScript strict mode + 추가 엄격 옵션**을 사용합니다.

```json
{
  "compilerOptions": {
    // 기본 strict
    "strict": true,

    // 추가 안전성
    "noUncheckedIndexedAccess": true,    // 배열/객체 접근 시 undefined 체크 강제
    "noImplicitOverride": true,          // override 키워드 명시 강제
    "noUnusedLocals": true,              // 미사용 로컬 변수 금지
    "noUnusedParameters": true,          // 미사용 파라미터 금지
    "noFallthroughCasesInSwitch": true   // switch fallthrough 방지
  }
}
```

## 주요 타입 전략

### 1. Polymorphic Component Pattern

컴포넌트가 `as` prop으로 다른 HTML 요소로 렌더링될 때 타입 안전성 보장

```typescript
// 예정된 구현 (packages/core/src/types/polymorphic.ts)
type AsProp<C extends React.ElementType> = {
  as?: C;
};

type PropsToOmit<C extends React.ElementType, P> = keyof (AsProp<C> & P);

export type PolymorphicComponentProp<
  C extends React.ElementType,
  Props = {}
> = React.PropsWithChildren<Props & AsProp<C>> &
  Omit<React.ComponentPropsWithoutRef<C>, PropsToOmit<C, Props>>;
```

**효과:**
```typescript
// ✅ 타입 추론 완벽
<Button as="a" href="/link">Link</Button>  // href 필수
<Button as="button" type="submit">Submit</Button>  // type 자동완성
```

### 2. Compound Variants Type Safety

`class-variance-authority` (cva)로 variant 조합 시 타입 안전성

```typescript
// 예정된 구현
const buttonVariants = cva(
  'base-classes',
  {
    variants: {
      variant: {
        primary: 'primary-classes',
        secondary: 'secondary-classes',
      },
      size: {
        sm: 'sm-classes',
        lg: 'lg-classes',
      },
    },
    compoundVariants: [
      {
        variant: 'primary',
        size: 'lg',
        class: 'special-large-primary',
      },
    ],
  }
);

// 타입 추출
type ButtonVariants = VariantProps<typeof buttonVariants>;
```

### 3. Design Tokens Type Safety

CSS 변수와 TypeScript 타입 동기화

```typescript
// packages/tokens/src/colors.ts (예정)
export const colors = {
  primary: {
    50: '#f0f9ff',
    500: '#0ea5e9',
    900: '#0c4a6e',
  },
} as const;

// 자동 타입 추출
export type ColorToken = keyof typeof colors;
export type ColorShade = keyof typeof colors.primary;
```

## 타입 체킹 전략

### 빌드 타임 체크
```bash
# 모든 패키지 타입 체크
turbo run type-check

# 특정 패키지만
yarn workspace @yourname/design-system-core type-check
```

### CI/CD 통합
```yaml
# .github/workflows/ci.yml (향후 추가 예정)
- name: Type Check
  run: turbo run type-check --filter='!@yourname/design-system-docs'
```

## 트레이드오프

### 장점
- ✅ **런타임 에러 사전 방지**: 80% 이상의 버그를 컴파일 타임에 발견
- ✅ **뛰어난 DX**: VSCode 자동완성 및 인텔리센스 100% 활용
- ✅ **리팩토링 안전성**: 타입 변경 시 모든 영향 범위 즉시 파악
- ✅ **문서화 효과**: 타입 자체가 API 문서 역할

### 단점
- ⚠️ **초기 학습 곡선**: Generic, Conditional Types 등 고급 개념 필요
- ⚠️ **개발 속도 초반 저하**: 타입 에러 해결에 시간 소요
- ⚠️ **타입 복잡도**: Polymorphic 패턴 등은 타입 정의가 복잡

## 왜 이 수준의 엄격함이 필요한가?

### 면접/포트폴리오 관점
```
면접관: "타입 안전성을 어떻게 보장하나요?"

❌ 약한 답변: "TypeScript 사용합니다"
✅ 강한 답변:
   "strict mode + noUncheckedIndexedAccess 옵션을 사용하고,
    Polymorphic Component 패턴으로 as prop 타입 추론을 구현했습니다.
    이를 통해 런타임 에러를 사전에 방지하고,
    개발자가 잘못된 props를 전달하면 즉시 타입 에러가 발생합니다."
```

### 실무 역량 증명
- **Doublt 같은 B2B SaaS**는 안정성이 핵심
- 타입 안전성은 대규모 팀 협업의 기본
- 3년차 개발자가 보여줘야 할 "깊이"

## 학습 자료

실제 구현 시 참고할 자료:
1. [Matt Pocock - TypeScript Tips](https://www.totaltypescript.com/)
2. [Radix UI - Polymorphic 구현](https://github.com/radix-ui/primitives/blob/main/packages/react/slot/src/Slot.tsx)
3. [CVA - Compound Variants](https://cva.style/docs)

## 다음 단계

- [ ] Polymorphic type utility 구현 (Week 2)
- [ ] 첫 컴포넌트(Button)에 적용 및 검증
- [ ] Storybook에 타입 문서 자동 생성 추가
