# 컴포넌트 API 가이드라인

> 일관성 있고 예측 가능한 API 설계를 위한 실무 가이드

## 목표

1. **일관성**: 모든 컴포넌트가 같은 패턴을 따름
2. **예측 가능성**: 한 컴포넌트를 배우면 다른 것도 쉽게 사용 가능
3. **타입 안전성**: 잘못된 사용을 컴파일 타임에 방지
4. **확장성**: 미래 요구사항에 유연하게 대응

---

## 1. Props 네이밍 규칙

### 1.1 상태 관련 Props

```typescript
// ✅ Boolean props: is-, has- 접두사
interface ButtonProps {
  isLoading?: boolean;      // 진행 중 상태
  isDisabled?: boolean;     // 비활성화 상태
  isActive?: boolean;       // 활성화 상태
  hasError?: boolean;       // 에러 존재
  hasIcon?: boolean;        // 아이콘 포함
}

// ❌ 피해야 할 패턴
interface BadProps {
  loading?: boolean;        // 동사 형태 혼란
  disabled?: boolean;       // HTML 속성과 혼동
  error?: boolean;          // 에러 객체와 혼동
}
```

### 1.2 이벤트 핸들러 Props

```typescript
// ✅ 이벤트: on- 접두사 + 명확한 동작
interface InputProps {
  onValueChange?: (value: string) => void;      // 값 변경
  onFocus?: (event: FocusEvent) => void;        // 포커스
  onBlur?: (event: FocusEvent) => void;         // 블러
  onKeyDown?: (event: KeyboardEvent) => void;   // 키 입력
}

// ✅ 복합 이벤트: on + 동작 + 명사
interface SelectProps {
  onOpenChange?: (isOpen: boolean) => void;     // 열림/닫힘
  onValueChange?: (value: string) => void;       // 값 변경
  onSelectionChange?: (items: string[]) => void; // 선택 변경
}

// ❌ 피해야 할 패턴
interface BadProps {
  onChange?: (e: any) => void;    // 너무 일반적
  handleClick?: () => void;       // handle 불필요
  clickHandler?: () => void;      // Handler 접미사 불필요
}
```

### 1.3 렌더링 커스터마이징 Props

```typescript
// ✅ 커스텀 렌더: render- 접두사
interface CardProps {
  renderHeader?: (props: HeaderProps) => ReactNode;
  renderFooter?: (props: FooterProps) => ReactNode;
  renderIcon?: (props: IconProps) => ReactNode;
}

// ✅ 대안: children as function
interface ListProps<T> {
  items: T[];
  children: (item: T, index: number) => ReactNode;
}
```

### 1.4 스타일 Variant Props

```typescript
// ✅ 명사형 variant
interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'ghost' | 'destructive';
  size?: 'sm' | 'md' | 'lg';
  color?: 'blue' | 'red' | 'green';
}

// ❌ 피해야 할 패턴
interface BadProps {
  isPrimary?: boolean;        // boolean으로 variant 표현
  buttonType?: 'primary';     // type은 HTML 속성과 혼동
}
```

---

## 2. 제어 패턴 (Controlled vs Uncontrolled)

### 2.1 항상 두 패턴 모두 지원

```typescript
interface SelectProps {
  // Uncontrolled: 내부 상태 관리
  defaultValue?: string;

  // Controlled: 외부 상태 관리
  value?: string;
  onValueChange?: (value: string) => void;
}

// 구현 예시
function Select({ defaultValue, value, onValueChange }: SelectProps) {
  const [internalValue, setInternalValue] = useState(defaultValue);

  // Controlled일 때는 value 사용, 아니면 internalValue 사용
  const currentValue = value !== undefined ? value : internalValue;

  const handleChange = (newValue: string) => {
    if (value === undefined) {
      setInternalValue(newValue);  // Uncontrolled
    }
    onValueChange?.(newValue);
  };

  return <div>{/* ... */}</div>;
}
```

### 2.2 네이밍 규칙

| 패턴 | Props | 예시 |
|------|-------|------|
| Uncontrolled | `default-` | `defaultValue`, `defaultChecked` |
| Controlled | 실제 값 + 이벤트 | `value`, `onValueChange` |

---

## 3. Polymorphic Component API

### 3.1 `as` Prop 패턴

```typescript
// 타입 정의 (packages/core/src/types/polymorphic.ts)
type AsProp<C extends React.ElementType> = {
  as?: C;
};

type PropsToOmit<C extends React.ElementType, P> = keyof (AsProp<C> & P);

export type PolymorphicComponentProp<
  C extends React.ElementType,
  Props = {}
> = React.PropsWithChildren<Props & AsProp<C>> &
  Omit<React.ComponentPropsWithoutRef<C>, PropsToOmit<C, Props>>;

// 사용 예시
interface ButtonOwnProps {
  variant?: 'primary' | 'secondary';
  isLoading?: boolean;
}

export type ButtonProps<C extends React.ElementType = 'button'> =
  PolymorphicComponentProp<C, ButtonOwnProps>;

export function Button<C extends React.ElementType = 'button'>({
  as,
  variant = 'primary',
  isLoading,
  children,
  ...rest
}: ButtonProps<C>) {
  const Component = as || 'button';
  return <Component {...rest}>{children}</Component>;
}
```

### 3.2 사용 예시

```tsx
// ✅ button 요소로 렌더링
<Button variant="primary" onClick={handleClick}>
  Click me
</Button>

// ✅ a 요소로 렌더링 (href 타입 체크됨)
<Button as="a" href="/link" variant="primary">
  Link Button
</Button>

// ✅ React Router Link로 렌더링
<Button as={Link} to="/route" variant="primary">
  Router Link
</Button>

// ❌ 타입 에러: a 요소인데 href 없음
<Button as="a" variant="primary">  // Error!
  Link Button
</Button>
```

---

## 4. Compound Component 패턴

### 4.1 언제 사용하나?

**적합한 경우:**
- 컴포넌트 간 강한 결합이 필요할 때
- 유연한 레이아웃 구성이 필요할 때
- 예: Select, Accordion, Tabs, Card

**부적합한 경우:**
- 단순 컴포넌트 (Button, Input)
- 단일 책임만 있는 경우

### 4.2 구현 패턴

```typescript
// Select 예시
const SelectContext = createContext<SelectContextValue | null>(null);

function Select({ children, value, onValueChange }: SelectProps) {
  return (
    <SelectContext.Provider value={{ value, onValueChange }}>
      {children}
    </SelectContext.Provider>
  );
}

function SelectTrigger({ children }: SelectTriggerProps) {
  const context = useContext(SelectContext);
  if (!context) {
    throw new Error('SelectTrigger must be used within Select');
  }
  return <button>{children}</button>;
}

// Export pattern
Select.Trigger = SelectTrigger;
Select.Content = SelectContent;
Select.Item = SelectItem;

export { Select };
```

### 4.3 사용 예시

```tsx
<Select value={value} onValueChange={setValue}>
  <Select.Trigger>
    <Select.Value placeholder="선택하세요" />
  </Select.Trigger>
  <Select.Content>
    <Select.Item value="1">Option 1</Select.Item>
    <Select.Item value="2">Option 2</Select.Item>
  </Select.Content>
</Select>
```

---

## 5. Variant 시스템 (CVA)

### 5.1 기본 패턴

```typescript
import { cva, type VariantProps } from 'class-variance-authority';

// Variant 정의
const buttonVariants = cva(
  // Base classes
  'inline-flex items-center justify-center rounded-md font-medium transition-colors',
  {
    variants: {
      variant: {
        primary: 'bg-blue-500 text-white hover:bg-blue-600',
        secondary: 'bg-gray-200 text-gray-900 hover:bg-gray-300',
        ghost: 'hover:bg-gray-100',
      },
      size: {
        sm: 'h-8 px-3 text-sm',
        md: 'h-10 px-4 text-base',
        lg: 'h-12 px-6 text-lg',
      },
    },
    // Compound variants: 조합별 특수 스타일
    compoundVariants: [
      {
        variant: 'primary',
        size: 'lg',
        class: 'shadow-lg',
      },
    ],
    defaultVariants: {
      variant: 'primary',
      size: 'md',
    },
  }
);

// 타입 추출
type ButtonVariants = VariantProps<typeof buttonVariants>;

interface ButtonProps extends ButtonVariants {
  children: ReactNode;
}

function Button({ variant, size, children }: ButtonProps) {
  return (
    <button className={buttonVariants({ variant, size })}>
      {children}
    </button>
  );
}
```

---

## 6. 접근성 필수 요소

### 6.1 모든 인터랙티브 컴포넌트

```typescript
interface AccessibleProps {
  // 레이블 (필수 또는 aria-label)
  'aria-label'?: string;
  'aria-labelledby'?: string;

  // 설명 (선택)
  'aria-describedby'?: string;

  // 상태
  'aria-disabled'?: boolean;
  'aria-expanded'?: boolean;  // 열림/닫힘 상태
  'aria-selected'?: boolean;  // 선택 상태
}
```

### 6.2 키보드 네비게이션

```typescript
function Dialog({ isOpen, onClose }: DialogProps) {
  useEffect(() => {
    if (!isOpen) return;

    // Escape 키로 닫기
    const handleKeyDown = (e: KeyboardEvent) => {
      if (e.key === 'Escape') {
        onClose();
      }
    };

    document.addEventListener('keydown', handleKeyDown);
    return () => document.removeEventListener('keydown', handleKeyDown);
  }, [isOpen, onClose]);

  // Focus trap 구현 (포커스 갇히기)
  // ...
}
```

---

## 7. Props 우선순위

컴포넌트 props 정의 순서:

```typescript
interface ComponentProps {
  // 1. 필수 props
  children: ReactNode;
  id: string;

  // 2. 주요 기능 props
  value?: string;
  onValueChange?: (value: string) => void;

  // 3. Variant props
  variant?: 'primary' | 'secondary';
  size?: 'sm' | 'md' | 'lg';

  // 4. 상태 props
  isDisabled?: boolean;
  isLoading?: boolean;

  // 5. 스타일 커스터마이징
  className?: string;
  style?: CSSProperties;

  // 6. 접근성 props
  'aria-label'?: string;
  'aria-describedby'?: string;

  // 7. 고급 커스터마이징
  renderIcon?: (props: IconProps) => ReactNode;
}
```

---

## 8. 에러 처리

### 8.1 Props 유효성 검사

```typescript
function Select({ value, defaultValue, children }: SelectProps) {
  // Development 환경에서만 경고
  if (process.env.NODE_ENV === 'development') {
    if (value !== undefined && defaultValue !== undefined) {
      console.warn(
        'Select: value와 defaultValue를 동시에 사용할 수 없습니다. ' +
        'Controlled 컴포넌트로 사용하려면 value만, ' +
        'Uncontrolled로 사용하려면 defaultValue만 사용하세요.'
      );
    }
  }

  // ...
}
```

### 8.2 Context 에러 처리

```typescript
function useSelectContext() {
  const context = useContext(SelectContext);

  if (!context) {
    throw new Error(
      'Select 하위 컴포넌트는 <Select> 내부에서만 사용할 수 있습니다.\n\n' +
      '올바른 사용:\n' +
      '<Select>\n' +
      '  <Select.Trigger>...</Select.Trigger>\n' +
      '</Select>'
    );
  }

  return context;
}
```

---

## 9. 실전 체크리스트

새 컴포넌트 개발 시 확인 사항:

### Props 설계
- [ ] Controlled/Uncontrolled 둘 다 지원하는가?
- [ ] Boolean props에 `is-`, `has-` 접두사 사용했는가?
- [ ] 이벤트 핸들러에 `on-` 접두사 사용했는가?
- [ ] Polymorphic이 필요하면 `as` prop 추가했는가?

### 타입 안전성
- [ ] TypeScript strict mode 통과하는가?
- [ ] Generic으로 타입 추론이 잘 되는가?
- [ ] VariantProps 타입 추출했는가?

### 접근성
- [ ] 키보드로 모든 기능 사용 가능한가?
- [ ] 적절한 ARIA 속성 제공하는가?
- [ ] Focus visible 스타일 있는가?

### 성능
- [ ] 불필요한 리렌더 없는가?
- [ ] 무거운 계산은 memoization 했는가?
- [ ] Event handler는 useCallback 사용했는가?

### 문서화
- [ ] Storybook story 작성했는가?
- [ ] Props 설명 JSDoc 추가했는가?
- [ ] 사용 예시 제공했는가?

---

## 10. 참고 사례

### 좋은 API 예시

**Radix UI**
```tsx
// 명확한 상태 관리
<Dialog open={isOpen} onOpenChange={setIsOpen}>
```

**Headless UI**
```tsx
// Compound component 활용
<Menu>
  <Menu.Button>Options</Menu.Button>
  <Menu.Items>...</Menu.Items>
</Menu>
```

**Chakra UI**
```tsx
// 직관적인 props
<Button colorScheme="blue" size="lg" isLoading>
```

### 피해야 할 패턴

```tsx
// ❌ 너무 많은 boolean props
<Button primary secondary large small loading disabled />

// ✅ 대신 variant 사용
<Button variant="primary" size="lg" isLoading isDisabled />
```

---

## 다음 단계

이 가이드라인을 바탕으로:
1. Button 컴포넌트 구현 (Week 2)
2. 실제 사용하며 가이드라인 검증
3. 필요시 가이드라인 업데이트
