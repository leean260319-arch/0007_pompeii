# EntCro App

안드로이드 자동화 앱 - 클릭어시스트, 오토마우스, Macrorify 벤치마킹

---

## 프로젝트 개요

| 항목 | 내용 |
|------|------|
| 프로젝트명 | EntCro App |
| 개발사 | 엔티티 |
| 버전 | 0.0.1 |
| 플랫폼 | 안드로이드 (API 26+) |
| 개발언어 | Kotlin 1.9.x |
| UI | Jetpack Compose + Material 3 |

---

## 파일 매칭 규칙 (중요)

### 코드와 문서 번호 체계

| 번호 범위 | 구분 | 설명 |
|-----------|------|------|
| d10000 | 메인 | Application, MainActivity 등 핵심 코드 |
| d11000 | 서비스 레이어 | AccessibilityService, FloatingOverlayService 등 |
| d12000 | UI 컴포넌트 | Compose 화면, 컴포넌트 |
| d13000 | 데이터 레이어 | Room DB, Repository |
| d20000 | 대规模 개편 | 향후 확장 기능 |

### 코드 파일명 규칙

```
d{번호}_{기능명}.kt

예:
d10000_Application.kt     # 메인 애플리케이션
d11000_AccessibilityService.kt  # 접근성 서비스
d12000_DashboardScreen.kt       # 대시보드 화면
d13000_MacroRepository.kt        # 매크로 저장소
```

### 문서 파일명 규칙

```
d{번호}_{파일명}.md

예:
d10000_app.md        # 앱 전체 개요
d11000_service.md    # 서비스 설계
d12000_ui.md         # UI 설계
d13000_database.md  # DB 설계
```

### 코드-문서 연동 원칙

1. **1:1 매핑**: 각 코드 파일은 대응하는 md 문서와 1:1로 매핑
2. **문서 먼저**: 코드 작성 전 먼저 md 문서로 설계 후 코딩
3. **문서로 리뷰**: 코드 리뷰 시 md 문서만 읽어 이해 가능해야 함
4. **동기화**: 코드 변경 시 반드시 해당 md 문서同步更新

---

## 핵심 기능

### Must Have (필수)
- 플로팅 컨트롤 패널 (다른 앱 위에 오버레이)
- 자동 클릭 (고정/랜덤 위치)
- 블록 스크립트 (드래그 앤 드롭)
- 가로/세로 모드 지원
- 게임별 매크로 관리
- 광고 수익화 (초기 + 12시간 주기)

### Should Have (권장)
- 이미지 트래킹 (Template Matching)
- 암호화 공유 (코드 + QR)
- AI 오류 검사 (Gemini API)
- 게임 보안 탐지 대응

---

## 문서 구조

| 문서 | 설명 |
|------|------|
| doc/d0001_prd.md | 요구사항 정의 (PRD) |
| doc/d0002_plan.md | 개발 계획 |
| doc/d0003_design.md | 화면 설계 |

---

## 개발 일정 (2026)

| 마일스톤 | 내용 | 목표 |
|----------|------|------|
| M1 | 프로젝트 셋업 | 3/1 |
| M2 | 플로팅 + 클릭 | 3/8 |
| M3 | 블록 스크립트 | 3/15 |
| M4 | 이미지 트래킹 | 3/22 |
| M5 | 암호화 공유 | 3/29 |
| M6 | 광고 시스템 | 4/5 |
| M7 | AI 오류 검사 | 4/12 |
| M8 | 테스트 + 배포 | 4/19 |

---

## 기술 스택

| 레이어 | 기술 |
|--------|------|
| Language | Kotlin 1.9.x |
| UI | Jetpack Compose |
| DI | Hilt |
| DB | Room |
| Network | Retrofit |
| Ads | GMA SDK 23.0 |
| AI | Gemini 1.5 Flash |

---

## 디자인

- **Bento Grid** 레이아웃
- **저자극 다크 모드** (#080909 배경)
- **Material 3** 기반

---

*Generated with Claude Code*
