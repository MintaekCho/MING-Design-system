# 디자인 시스템 철학

> 이 문서는 모든 설계 결정의 근간이 되는 핵심 철학을 정의합니다.

## 핵심 원칙

### 1. 접근성 우선 (Accessibility First)

```
모든 사람이 사용할 수 있는 컴포넌트가 좋은 컴포넌트다.
```

**실천 사항:**
- ✅ 모든 인터랙티브 요소는 키보드로 조작 가능
- ✅ 스크린 리더 지원 (ARIA 속성 기본 제공)
- ✅ WCAG 2.1 AA 기준 준수
- ✅ Focus visible 상태 명확히 표시
- ✅ 충분한 색상 대비 (4.5:1 이상)

**예시:**
```tsx
// ❌ 나쁜 예
<div onClick={handleClick}>Click me</div>

// ✅ 좋은 예
<button
  onClick={handleClick}
  aria-label="Submit form"
  type="button"
>
  Click me
</button>
```

### 2. 타입 안전성 (Type Safety)

```
컴파일 타임에 발견하지 못한 버그는 사용자가 발견한다.
```

**실천 사항:**
- ✅ TypeScript strict mode 사용
- ✅ Polymorphic 패턴으로 `as` prop 타입 추론
- ✅ Generic으로 컴포넌트 props 타입 추론
- ✅ 디자인 토큰도 타입으로 관리

**예시:**
```tsx
// ✅ as="a"일 때 href 필수
<Button as="a" href="/link">Link</Button>

// ❌ 타입 에러 발생
<Button as="a">Link</Button>  // Error: href is required
```

### 3. 조합 가능성 (Composability)

```
복잡한 하나보다 조합 가능한 여럿이 낫다.
```

**실천 사항:**
- ✅ Compound Component 패턴 활용
- ✅ 단일 책임 원칙 (SRP) 준수
- ✅ 재사용 가능한 작은 단위로 분해

**예시:**
```tsx
// ✅ 조합 가능한 구조
<Select>
  <Select.Trigger>
    <Select.Value placeholder="선택하세요" />
  </Select.Trigger>
  <Select.Content>
    <Select.Item value="1">Option 1</Select.Item>
    <Select.Item value="2">Option 2</Select.Item>
  </Select.Content>
</Select>

// ❌ 모놀리식 구조
<Select
  options={[{value: '1', label: 'Option 1'}]}
  placeholder="선택하세요"
/>
```

### 4. 성능 (Performance)

```
불필요한 리렌더는 없고, 불필요한 코드는 번들에 없다.
```

**실천 사항:**
- ✅ Tree-shaking 최적화 (ESM)
- ✅ React.memo, useMemo, useCallback 적재적소 사용
- ✅ 가상 스크롤 (대용량 리스트)
- ✅ Code splitting (React.lazy)

**번들 사이즈 목표:**
```
Button: < 5KB
Input: < 3KB
Select: < 10KB
Modal: < 8KB
```

### 5. 개발자 경험 (Developer Experience)

```
좋은 API는 잘못 사용하기 어렵다.
```

**실천 사항:**
- ✅ 명확한 prop 이름 (onValueChange vs onChange)
- ✅ 합리적인 기본값 제공
- ✅ 자동완성 친화적 API
- ✅ 상세한 Storybook 문서

**예시:**
```tsx
// ✅ 명확한 API
<Input
  value={value}
  onValueChange={setValue}  // 명확함
  placeholder="Enter text"
/>

// ❌ 모호한 API
<Input
  value={value}
  onChange={e => setValue(e.target.value)}  // 보일러플레이트
/>
```

## 디자인 토큰 철학

### 계층 구조

```
Primitive → Semantic → Component
```

**1. Primitive Tokens (원시 토큰)**
```typescript
// 색상 팔레트 정의
const primitives = {
  blue50: '#f0f9ff',
  blue500: '#0ea5e9',
  blue900: '#0c4a6e',
};
```

**2. Semantic Tokens (의미 토큰)**
```typescript
// 용도 기반 매핑
const semantic = {
  colorPrimary: primitives.blue500,
  colorBackground: primitives.gray50,
  colorText: primitives.gray900,
};
```

**3. Component Tokens (컴포넌트 토큰)**
```typescript
// 컴포넌트별 특화
const button = {
  colorPrimaryBg: semantic.colorPrimary,
  colorPrimaryText: 'white',
};
```

## 컴포넌트 API 원칙

### 1. Props 네이밍 규칙

| 용도 | 패턴 | 예시 |
|------|------|------|
| 상태 | `is-`, `has-` | `isOpen`, `hasError` |
| 이벤트 | `on-` | `onClick`, `onValueChange` |
| 렌더 커스터마이징 | `render-` | `renderIcon`, `renderTrigger` |
| 스타일 variant | 명사 | `variant`, `size`, `color` |

### 2. 제어 패턴 (Controlled vs Uncontrolled)

**둘 다 지원하기:**
```tsx
// Uncontrolled (내부 상태)
<Select defaultValue="1">...</Select>

// Controlled (외부 상태)
<Select value={value} onValueChange={setValue}>...</Select>
```

### 3. Polymorphic API

모든 인터랙티브 컴포넌트는 `as` prop 지원:

```tsx
<Button as="a" href="/link">Link</Button>
<Button as="button" type="submit">Submit</Button>
<Button as={Link} to="/route">Router Link</Button>
```

## 접근성 체크리스트

모든 컴포넌트는 다음을 만족해야 합니다:

### 키보드 네비게이션
- [ ] Tab으로 포커스 이동 가능
- [ ] Enter/Space로 활성화 가능
- [ ] Esc로 닫기 가능 (모달, 드롭다운 등)
- [ ] 화살표 키로 옵션 탐색 (Select, Menu 등)

### 스크린 리더
- [ ] 적절한 ARIA role 제공
- [ ] aria-label 또는 aria-labelledby 제공
- [ ] aria-describedby로 추가 설명 제공
- [ ] 상태 변화 시 aria-live 영역 업데이트

### 시각적 피드백
- [ ] Focus visible 스타일 명확
- [ ] Hover 상태 구분 가능
- [ ] Disabled 상태 시각적으로 명확
- [ ] Loading 상태 표시

## 테스트 전략

### 1. 단위 테스트 (Vitest)
```typescript
// 각 컴포넌트의 핵심 로직 테스트
describe('Button', () => {
  it('should call onClick when clicked', () => {});
  it('should be disabled when disabled prop is true', () => {});
});
```

### 2. 접근성 테스트 (Testing Library + jest-axe)
```typescript
import { axe } from 'jest-axe';

it('should have no accessibility violations', async () => {
  const { container } = render(<Button>Click</Button>);
  const results = await axe(container);
  expect(results).toHaveNoViolations();
});
```

### 3. 시각적 회귀 테스트 (Chromatic)
- Storybook 스냅샷 자동 비교
- 의도하지 않은 UI 변경 감지

## 성공 지표

### 번들 사이즈
- 전체 라이브러리: < 50KB (gzipped)
- Tree-shaking 후 Button만: < 5KB

### 접근성
- Lighthouse Accessibility 점수: 100점
- axe DevTools: 0 violations

### 개발자 경험
- Storybook 문서화: 100% 커버리지
- TypeScript 타입 에러: 0
- 평균 컴포넌트 개발 시간: < 1일

## 영감을 받은 디자인 시스템

이 철학은 다음 시스템들의 best practice를 참고했습니다:

- **Radix UI**: 접근성 우선 접근
- **Shadcn/ui**: 복사 가능한 컴포넌트 철학
- **Chakra UI**: 개발자 경험 중심
- **Material UI**: 포괄적인 컴포넌트 API
- **Ant Design**: 엔터프라이즈급 완성도

## 다음 단계

이 철학을 바탕으로:
1. 첫 컴포넌트 (Button) 구현
2. 실제 사용 사례에서 검증
3. 필요시 철학 업데이트 (Living Document)
