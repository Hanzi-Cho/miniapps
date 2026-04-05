# PWA 플랫폼 설계서 (Core Platform Design)

본 문서는 `miniapps` 프로젝트의 기반이 되는 프로그레스 웹 앱(PWA) 플랫폼의 핵심 구조와 미니앱 관리 체계를 정의합니다.

## 1. 플랫폼 레이어 구조 (Layered Architecture)

플랫폼은 크게 3개의 레이어로 구분됩니다:

| 레이어 | 역할 | 핵심 기술 |
| :--- | :--- | :--- |
| **Host Shell** | 기본적인 네비게이션, PWA 설정, 전체 테마 관리 | Vite, React, PWA Manifest |
| **Shared Features** | 모든 미니앱에서 공통으로 사용하는 서비스 (모듈형) | Firebase, AI Agent SDK, Auth |
| **Mini-App Layer** | 독립적으로 작동하는 기능 단위 (샌드박스 형태) | Dynamic Import, React Lazy |

## 2. PWA 기술 전략

### 2.1 오프라인 우선 (Offline-First)
- **Service Worker**: `vite-plugin-pwa`를 사용하여 스태틱 애셋과 미니앱 번들을 로컬에 캐싱합니다.
- **캐싱 전략**: 
    - 플랫폼 코어: `StaleWhileRevalidate` (업데이트 체크 후 기존 파일 즉시 서빙)
    - 미니앱 모듈: `CacheFirst` (버전 기반 캐싱으로 네트워크 비용 최소화)

### 2.2 설치 및 UX
- **Web App Manifest**: 독립형(Standalone) 모드로 실행되어 네이티브 앱과 유사한 경험을 제공합니다.
- **Splash Screen**: 다크 모드 기반의 고품질 로딩 화면을 구성합니다.

## 3. 미니앱 레지스트리 (Registry System)

미니앱은 중앙 레지스트리에 등록되어 동적으로 로드됩니다.

```typescript
// src/core/registry.ts 
export const miniAppRegistry = [
  {
    id: "mini-hal-barcode",
    name: "바코드 스캐너",
    component: () => import("@apps/miniHALs/BarcodeScanner"),
    icon: "Scan",
    category: "HAL"
  },
  // 새로운 미니앱 추가 시 이곳에 등록만 하면 자동 반영
];
```

## 4. 공유 피처 (Shared Features) 상세

각 미니앱은 플랫폼에서 제공하는 `usePlatform()` 훅을 통해 다음 기능을 즉시 사용할 수 있습니다.

1.  **Auth (인증)**: 로그인 상태 및 사용자 정보 연동.
2.  **Analytics (Firebase)**: 사용자 행동 로그 및 대시보드 데이터 전송.
3.  **AI Orchestrator**: LLM 연동 및 프롬프트 처리 엔진.
4.  **Hardware Sync**: miniHALs를 통해 연결된 계측기 데이터 접근.

## 5. UI/UX 아이덴티티

- **디자인 컨셉**: 고성능 장비 제어판 느낌의 **Neo-Industrial** 디자인.
- **색상 팔레트**: Deep Charcoal (#1A1A1A), Electric Blue (#007AFF), Signal Green (#34C759).
- **효과**: Glassmorphism (배경 흐림), Subtle Micro-animations (Framer Motion).

## 6. 개발 단계 (Next Steps)

1.  **Vite 프로젝트 생성** (TypeScript 기반)
2.  **PWA 환경 구축** (`manifest.json`, Service Worker 등록)
3.  **Shared Features 모듈화** (Firebase, AI 모듈 뼈대)
4.  **미니앱 로더 구현** (Lazy loading)
