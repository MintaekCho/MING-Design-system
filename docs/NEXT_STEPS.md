# 다음 단계 가이드

> 프로젝트 초기 설정이 완료되었습니다. 이제 실제 컴포넌트 개발을 시작합니다.

## ✅ 완료된 작업

- [x] Monorepo 구조 설정 (Turborepo + Yarn)
- [x] TypeScript strict mode 설정
- [x] Vite 빌드 도구 설정
- [x] Storybook 8 설정
- [x] ESLint, Prettier 설정
- [x] 아키텍처 설계 문서 (ADR) 3개 작성
- [x] 디자인 시스템 철학 문서
- [x] 컴포넌트 API 가이드라인
- [x] README.md

## 📋 Week 2 Todo List (다음 주)

### 1. 의존성 설치 및 초기화

```bash
# 1단계: 모든 패키지 의존성 설치
cd /Users/mintaek/Desktop/mintaek/design-system-portfolio
yarn install

# 2단계: Vite React 플러그인 추가
yarn workspace @yourname/design-system-core add -D @vitejs/plugin-react

# 3단계: 빌드 테스트
yarn build

# 4단계: Storybook 실행 테스트
yarn dev
```

### 2. 디자인 토큰 시스템 구축

**목표**: 타입 안전한 디자인 토큰 시스템

#### 파일 구조
```
packages/tokens/src/
├── colors.ts           # 색상 팔레트
├── typography.ts       # 폰트, 사이즈 등
├── spacing.ts          # 여백 시스템
├── shadows.ts          # 그림자
├── transitions.ts      # 애니메이션
└── index.ts            # 통합 export
```

#### 구현 예시

**colors.ts**
```typescript
export const colors = {
  // Primitive colors (원시 색상)
  gray: {
    50: '#f9fafb',
    100: '#f3f4f6',
    200: '#e5e7eb',
    300: '#d1d5db',
    400: '#9ca3af',
    500: '#6b7280',
    600: '#4b5563',
    700: '#374151',
    800: '#1f2937',
    900: '#111827',
  },
  blue: {
    50: '#eff6ff',
    100: '#dbeafe',
    200: '#bfdbfe',
    300: '#93c5fd',
    400: '#60a5fa',
    500: '#3b82f6',
    600: '#2563eb',
    700: '#1d4ed8',
    800: '#1e40af',
    900: '#1e3a8a',
  },
  red: {
    50: '#fef2f2',
    500: '#ef4444',
    900: '#7f1d1d',
  },
  green: {
    50: '#f0fdf4',
    500: '#22c55e',
    900: '#14532d',
  },
} as const;

// Semantic colors (의미론적 색상)
export const semanticColors = {
  background: {
    default: colors.gray[50],
    subtle: colors.gray[100],
    muted: colors.gray[200],
  },
  text: {
    primary: colors.gray[900],
    secondary: colors.gray[600],
    disabled: colors.gray[400],
  },
  primary: colors.blue[500],
  success: colors.green[500],
  error: colors.red[500],
} as const;

// Type extraction
export type ColorPalette = typeof colors;
export type ColorName = keyof ColorPalette;
export type ColorShade = keyof ColorPalette['gray'];
```

**typography.ts**
```typescript
export const typography = {
  fontFamily: {
    sans: 'system-ui, -apple-system, sans-serif',
    mono: 'ui-monospace, monospace',
  },
  fontSize: {
    xs: '0.75rem',    // 12px
    sm: '0.875rem',   // 14px
    base: '1rem',     // 16px
    lg: '1.125rem',   // 18px
    xl: '1.25rem',    // 20px
    '2xl': '1.5rem',  // 24px
  },
  fontWeight: {
    normal: 400,
    medium: 500,
    semibold: 600,
    bold: 700,
  },
  lineHeight: {
    tight: 1.25,
    normal: 1.5,
    relaxed: 1.75,
  },
} as const;
```

#### 학습 포인트
- `as const`로 타입 추론 정확도 향상
- Primitive → Semantic → Component 계층 구조
- Type extraction으로 타입 안전성 보장

### 3. Polymorphic Component 유틸리티 타입

**파일**: `packages/core/src/types/polymorphic.ts`

```typescript
import React from 'react';

type AsProp<C extends React.ElementType> = {
  as?: C;
};

type PropsToOmit<C extends React.ElementType, P> = keyof (AsProp<C> & P);

export type PolymorphicComponentProp<
  C extends React.ElementType,
  Props = {}
> = React.PropsWithChildren<Props & AsProp<C>> &
  Omit<React.ComponentPropsWithoutRef<C>, PropsToOmit<C, Props>>;

export type PolymorphicRef<C extends React.ElementType> =
  React.ComponentPropsWithRef<C>['ref'];
```

#### 학습 포인트
- Generic type parameters로 타입 추론
- Conditional types로 props 병합
- ref forwarding 타입 처리

### 4. 첫 컴포넌트: Button

**목표**: 프로덕션급 Button 컴포넌트 구현

#### 파일 구조
```
packages/core/src/components/Button/
├── Button.tsx
├── Button.stories.tsx
├── button.styles.ts    # CVA variants
└── index.ts
```

#### 구현 단계

**Step 1: CVA Variants 정의** (`button.styles.ts`)
```typescript
import { cva, type VariantProps } from 'class-variance-authority';

export const buttonVariants = cva(
  // Base styles
  [
    'inline-flex items-center justify-center',
    'rounded-md font-medium',
    'transition-colors duration-200',
    'focus-visible:outline-none focus-visible:ring-2',
    'disabled:pointer-events-none disabled:opacity-50',
  ],
  {
    variants: {
      variant: {
        primary: [
          'bg-blue-500 text-white',
          'hover:bg-blue-600',
          'focus-visible:ring-blue-500',
        ],
        secondary: [
          'bg-gray-200 text-gray-900',
          'hover:bg-gray-300',
          'focus-visible:ring-gray-500',
        ],
        ghost: [
          'hover:bg-gray-100',
          'focus-visible:ring-gray-500',
        ],
        destructive: [
          'bg-red-500 text-white',
          'hover:bg-red-600',
          'focus-visible:ring-red-500',
        ],
      },
      size: {
        sm: 'h-8 px-3 text-sm',
        md: 'h-10 px-4 text-base',
        lg: 'h-12 px-6 text-lg',
      },
    },
    defaultVariants: {
      variant: 'primary',
      size: 'md',
    },
  }
);

export type ButtonVariants = VariantProps<typeof buttonVariants>;
```

**Step 2: Button 컴포넌트** (`Button.tsx`)
```typescript
import React from 'react';
import { Slot } from '@radix-ui/react-slot';
import { type VariantProps } from 'class-variance-authority';
import { cn } from '@yourname/design-system-utils';
import { buttonVariants } from './button.styles';
import type { PolymorphicComponentProp } from '../../types/polymorphic';

interface ButtonOwnProps extends VariantProps<typeof buttonVariants> {
  /**
   * Merge with slotted component
   * @see https://www.radix-ui.com/primitives/docs/utilities/slot
   */
  asChild?: boolean;
  /**
   * Loading state
   */
  isLoading?: boolean;
}

export type ButtonProps<C extends React.ElementType = 'button'> =
  PolymorphicComponentProp<C, ButtonOwnProps>;

export const Button = React.forwardRef(
  <C extends React.ElementType = 'button'>(
    {
      as,
      asChild,
      variant,
      size,
      isLoading,
      className,
      children,
      ...rest
    }: ButtonProps<C>,
    ref?: React.Ref<HTMLButtonElement>
  ) => {
    const Component = asChild ? Slot : (as || 'button');

    return (
      <Component
        ref={ref}
        className={cn(buttonVariants({ variant, size }), className)}
        disabled={isLoading}
        {...rest}
      >
        {isLoading ? 'Loading...' : children}
      </Component>
    );
  }
) as <C extends React.ElementType = 'button'>(
  props: ButtonProps<C>
) => React.ReactElement | null;

Button.displayName = 'Button';
```

**Step 3: Storybook Stories** (`Button.stories.tsx`)
```typescript
import type { Meta, StoryObj } from '@storybook/react';
import { Button } from './Button';

const meta: Meta<typeof Button> = {
  title: 'Components/Button',
  component: Button,
  tags: ['autodocs'],
  argTypes: {
    variant: {
      control: 'select',
      options: ['primary', 'secondary', 'ghost', 'destructive'],
    },
    size: {
      control: 'select',
      options: ['sm', 'md', 'lg'],
    },
    isLoading: {
      control: 'boolean',
    },
  },
};

export default meta;
type Story = StoryObj<typeof Button>;

export const Primary: Story = {
  args: {
    children: 'Primary Button',
    variant: 'primary',
  },
};

export const Secondary: Story = {
  args: {
    children: 'Secondary Button',
    variant: 'secondary',
  },
};

export const AllSizes: Story = {
  render: () => (
    <div className="flex gap-4 items-center">
      <Button size="sm">Small</Button>
      <Button size="md">Medium</Button>
      <Button size="lg">Large</Button>
    </div>
  ),
};

export const AsLink: Story = {
  args: {
    as: 'a',
    href: 'https://example.com',
    children: 'Link Button',
  },
};

export const Loading: Story = {
  args: {
    children: 'Loading Button',
    isLoading: true,
  },
};
```

#### 학습 포인트
- Radix UI Slot으로 asChild 패턴 구현
- CVA로 variant 시스템 구축
- forwardRef로 ref 전달
- Storybook autodocs로 자동 문서화

### 5. 유틸리티 함수 개선

**파일**: `packages/utils/src/index.ts`

```typescript
import { clsx, type ClassValue } from 'clsx';

/**
 * Merge className strings with clsx
 * @example
 * cn('text-base', isActive && 'text-blue-500', className)
 */
export function cn(...inputs: ClassValue[]): string {
  return clsx(inputs);
}

/**
 * Type-safe object keys
 * @example
 * const obj = { a: 1, b: 2 };
 * keys(obj) // ('a' | 'b')[]
 */
export function keys<T extends object>(obj: T): (keyof T)[] {
  return Object.keys(obj) as (keyof T)[];
}
```

### 6. Storybook에서 확인

```bash
yarn dev
# http://localhost:6006 접속
# Components/Button 스토리 확인
```

## 🎯 Week 2 학습 목표

완료 후 다음을 설명할 수 있어야 합니다:

### TypeScript
- [ ] Polymorphic 패턴이 무엇이고 왜 사용하는지
- [ ] `as const`의 역할과 타입 추론 개선 효과
- [ ] VariantProps 타입 추출 원리

### React
- [ ] forwardRef 사용 이유와 ref 전달 패턴
- [ ] Radix UI Slot의 asChild 패턴
- [ ] Compound variants의 장점

### 성능
- [ ] CVA의 런타임 성능 특징
- [ ] clsx를 사용하는 이유 (vs template literal)

### 접근성
- [ ] disabled vs aria-disabled 차이
- [ ] focus-visible의 중요성
- [ ] 키보드 사용자를 위한 고려사항

## 📚 학습 자료

### 필수 읽기
1. [Radix UI - Slot 문서](https://www.radix-ui.com/primitives/docs/utilities/slot)
2. [CVA - Getting Started](https://cva.style/docs/getting-started)
3. [Polymorphic Components in React](https://blog.logrocket.com/build-strongly-typed-polymorphic-components-react-typescript/)

### 실습 과제
1. Button에 `leftIcon`, `rightIcon` props 추가
2. Loading 시 spinner 아이콘 표시
3. Tooltip 추가 (향후 Tooltip 컴포넌트와 통합 준비)

## 🐛 예상 문제 & 해결

### 문제 1: Storybook 실행 안됨
```bash
# 해결: 필요한 패키지 추가
yarn workspace @yourname/design-system-docs add -D @types/node
```

### 문제 2: TypeScript 에러 - Module not found
```bash
# 해결: 빌드 후 다시 시도
yarn build
yarn dev
```

### 문제 3: clsx, cva 설치 안됨
```bash
yarn workspace @yourname/design-system-core add clsx class-variance-authority
```

## ✅ Week 2 완료 체크리스트

- [ ] `yarn install` 성공
- [ ] `yarn build` 모든 패키지 빌드 성공
- [ ] 디자인 토큰 시스템 구현 (colors, typography)
- [ ] Polymorphic 타입 유틸리티 구현
- [ ] Button 컴포넌트 구현
- [ ] Button Storybook stories 작성
- [ ] `yarn dev`로 Storybook 확인
- [ ] 모든 variant, size 조합 테스트
- [ ] as="a"로 링크 버튼 동작 확인

## 🎓 면접 대비: Week 2 이후 답변 가능한 질문

### Q: "디자인 토큰을 어떻게 구현했나요?"
> Primitive → Semantic → Component 3단계 계층으로 구현했습니다.
> `as const`로 타입을 추출해 자동완성과 타입 체크를 지원하고,
> 색상 변경 시 한 곳만 수정하면 전체에 반영되도록 설계했습니다.

### Q: "Polymorphic 패턴의 장점은?"
> Button을 a, button, Link 등으로 렌더링하면서도 타입 안전성을 유지합니다.
> `<Button as="a" href="/link">`처럼 사용하면 href가 필수로 타입 체크되어
> 런타임 에러를 사전에 방지할 수 있습니다.

### Q: "CVA를 사용하는 이유는?"
> variant 조합을 타입 안전하게 관리하고,
> compound variants로 특정 조합에 대한 스타일을 선언적으로 정의할 수 있습니다.
> 또한 VariantProps로 타입을 자동 추출해 props 정의가 간결해집니다.

## 📞 도움이 필요하면

각 단계에서 막히거나 질문이 있으면 언제든 물어보세요:
- 타입 에러 해결
- 컴포넌트 구현 리뷰
- 다음 단계 제안

**화이팅! 🚀**
