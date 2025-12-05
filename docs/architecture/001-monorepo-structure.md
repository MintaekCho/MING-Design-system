# ADR 001: Monorepo 구조 선택

## 상태
✅ **Accepted** (2025-12-05)

## 컨텍스트

디자인 시스템은 여러 독립적인 패키지(컴포넌트, 토큰, 유틸리티)로 구성되며, 이들이 서로 의존하면서도 독립적으로 배포 가능해야 합니다.

### 고려한 옵션

1. **Monorepo (Turborepo)** ✅ 선택
2. Polyrepo (별도 저장소)
3. Monorepo (Nx)
4. Monorepo (Lerna)

## 결정

**Turborepo 기반 Monorepo 구조**를 채택합니다.

### 선택 이유

#### 1. **Turborepo 선택 이유**

```json
{
  "장점": [
    "빠른 빌드 속도 (캐싱 및 병렬 실행)",
    "간단한 설정 (Nx 대비 낮은 진입장벽)",
    "Vercel의 적극적인 지원 및 업데이트",
    "원격 캐싱 지원 (팀 협업 시 유리)"
  ],
  "단점": [
    "Nx 대비 적은 플러그인 생태계",
    "복잡한 빌드 오케스트레이션은 Nx가 우세"
  ]
}
```

**우리 프로젝트에 적합한 이유:**
- 디자인 시스템은 복잡한 빌드 오케스트레이션보다 **빠른 개발 피드백**이 중요
- Vite와의 조합으로 최고의 DX 제공
- 포트폴리오 프로젝트로서 **트렌디하고 현대적인 스택** 어필

#### 2. **Monorepo vs Polyrepo**

| 요소 | Monorepo | Polyrepo |
|------|----------|----------|
| 의존성 관리 | ⭐ 쉬움 | 복잡함 |
| 코드 재사용 | ⭐ 즉시 가능 | npm publish 필요 |
| 빌드 속도 | ⭐ 캐싱 활용 | 각각 빌드 |
| 리팩토링 | ⭐ 쉬움 | 여러 PR 필요 |
| 배포 독립성 | 가능 (changesets) | ⭐ 기본 제공 |

**결론**: 디자인 시스템처럼 강하게 결합된 패키지들은 Monorepo가 압도적으로 유리

## 패키지 구조

```
design-system-portfolio/
├── packages/
│   ├── core/          # React 컴포넌트 라이브러리
│   ├── tokens/        # 디자인 토큰 (색상, 타이포그래피 등)
│   └── utils/         # 공통 유틸리티 함수
├── apps/
│   └── docs/          # Storybook 문서화
└── docs/              # 아키텍처 문서 (ADR 등)
```

### 패키지 분리 철학

#### **core**: 컴포넌트 로직
- UI 컴포넌트 구현
- 접근성 로직
- 인터랙션 핸들링

#### **tokens**: 디자인 결정
- 색상, 타이포그래피, 간격 등
- CSS Custom Properties 생성
- 타입 안전한 토큰 export

#### **utils**: 공통 로직
- className 병합 (`cn`)
- 타입 유틸리티
- 비즈니스 로직 없는 순수 함수

## 결과

### 긍정적 영향
- ✅ 모든 패키지를 한 번에 타입 체크 가능
- ✅ 컴포넌트 변경 시 즉시 Storybook에 반영 (HMR)
- ✅ 통합 린팅/테스팅 파이프라인

### 트레이드오프
- ⚠️ 초기 설정 복잡도 증가
- ⚠️ 저장소 크기 증가 (모든 패키지 포함)

## 참고 자료
- [Turborepo Documentation](https://turbo.build/repo/docs)
- [Vercel's Monorepo Handbook](https://vercel.com/blog/monorepos)
- [React Aria - Monorepo 사례](https://github.com/adobe/react-spectrum)
