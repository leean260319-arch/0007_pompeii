# d0013_error_code.md - EntCro App 에러 코드 정의

## 문서 이력 관리

| 버전 | 날짜 | 변경 내용 | 작성자 |
|------|------|----------|--------|
| v01 | 2026-02-24 | 초기 작성 - 에러 코드 정의 | 엔티티 |

---

## 1. 에러 코드 개요

### 1.1 에러 코드 구조

```
[카테고리]-[번호]-[세부코드]

예: PERM_001_A
    │    │   │
    │    │   └── A: 상세 코드
    │    │
    │    └── 001: 에러 번호
    │
    └── 카테고리 (4글자)
```

### 1.2 카테고리 분류

| 카테고리 | 설명 | 범위 |
|----------|------|------|
| PERM | 권한 관련 | 000-099 |
| SVC | 서비스 관련 | 100-199 |
| MACRO | 매크로 실행 | 200-299 |
| AD | 광고 관련 | 300-399 |
| AI | AI 분석 | 400-499 |
| NET | 네트워크 | 500-599 |
| CRYPT | 암호화 | 600-699 |
| DB | 데이터베이스 | 700-799 |
| IMG | 이미지 처리 | 800-899 |
| SYS | 시스템 | 900-999 |

---

## 2. 권한 에러 (PERM)

| 에러 코드 | 메시지 | 심각도 | 해결 방법 |
|----------|--------|--------|----------|
| PERM_000_A | 권한이 필요합니다 | HIGH | 권한 요청 UI 표시 |
| PERM_001_A | 오버레이 권한이 없습니다 | HIGH | 설정에서 오버레이 권한 활성화 |
| PERM_001_B | 접근성 권한이 없습니다 | HIGH | 설정에서 접근성 권한 활성화 |
| PERM_002_A | 필수 권한이 거부되었습니다 | HIGH | 필수 권한 없이 진행 불가 |
| PERM_003_A | 시스템 설정에서 권한을 활성화해주세요 | MEDIUM | 설정 이동 가이드 |

---

## 3. 서비스 에러 (SVC)

| 에러 코드 | 메시지 | 심각도 | 해결 방법 |
|----------|--------|--------|----------|
| SVC_000_A | 서비스를 시작할 수 없습니다 | HIGH | 서비스 재시작 시도 |
| SVC_001_A | 포그라운드 서비스를 시작할 수 없습니다 | HIGH | 알림 권한 확인 |
| SVC_002_A | 플로팅 패널을 표시할 수 없습니다 | HIGH | 오버레이 권한 확인 |
| SVC_003_A | 서비스가 중단되었습니다 | MEDIUM | 서비스 재시작 |
| SVC_004_A | 서비스 연결이 끊어졌습니다 | HIGH | 접근성 서비스 재연결 |

---

## 4. 매크로 실행 에러 (MACRO)

| 에러 코드 | 메시지 | 심각도 | 해결 방법 |
|----------|--------|--------|----------|
| MACRO_000_A | 매크로를 찾을 수 없습니다 | HIGH | 매크로 목록 새로고침 |
| MACRO_001_A | 매크로가 비어있습니다 | HIGH | 블록 추가 필요 |
| MACRO_002_A | 유효하지 않은 블록입니다 | HIGH | 블록 설정 확인 |
| MACRO_003_A | 좌표가 화면 범위를 벗어났습니다 | MEDIUM | 좌표 재설정 |
| MACRO_004_A | 무한 루프가 감지되었습니다 | HIGH | 루프 조건 추가 |
| MACRO_005_A | 매크로 실행 중 오류가 발생했습니다 | HIGH | 로그 확인 |
| MACRO_006_A | 广告 시청이 필요합니다 | HIGH | 광고 시청 후 재시도 |
| MACRO_007_A | 광고 로드에 실패했습니다 | MEDIUM | 네트워크 확인 후 재시도 |

---

## 5. 광고 에러 (AD)

| 에러 코드 | 메시지 | 심각도 | 해결 방법 |
|----------|--------|--------|----------|
| AD_000_A | 광고를 로드할 수 없습니다 | MEDIUM | 재시도 |
| AD_001_A | 광고가 준비되지 않았습니다 | MEDIUM | 잠시 후 재시도 |
| AD_002_A | 광고 표시에 실패했습니다 | LOW | 로그 확인 |
| AD_003_A | 广告 시청이 완료되지 않았습니다 | HIGH | 광고 완전한 시청 필요 |
| AD_004_A | 광고 이용권이 만료되었습니다 | HIGH | 광고 시청으로 갱신 |
| AD_005_A | GDPR 동의가 필요합니다 | HIGH | UMP 동의 필요 |

---

## 6. AI 분석 에러 (AI)

| 에러 코드 | 메시지 | 심각도 | 해결 방법 |
|----------|--------|--------|----------|
| AI_000_A | API 키가 설정되지 않았습니다 | HIGH | 설정에서 API 키 입력 |
| AI_001_A | 네트워크 연결을 확인해주세요 | MEDIUM | 인터넷 연결 확인 |
| AI_002_A | AI 분석에 실패했습니다 | LOW | 재시도 |
| AI_003_A | API 할당량이 초과되었습니다 | MEDIUM | 다음날 재시도 |
| AI_004_A | 응답 파싱에 실패했습니다 | LOW | 재시도 |
| AI_005_A | 분석 결과를 불러올 수 없습니다 | LOW | 캐시 확인 |

---

## 7. 네트워크 에러 (NET)

| 에러 코드 | 메시지 | 심각도 | 해결 방법 |
|----------|--------|--------|----------|
| NET_000_A | 네트워크 연결이 없습니다 | MEDIUM | 인터넷 연결 확인 |
| NET_001_A | 서버 연결에 실패했습니다 | LOW | 재시도 |
| NET_002_A | 요청 시간이 초과되었습니다 | LOW | 재시도 |
| NET_003_A | 잘못된 응답입니다 | LOW | 재시도 |
| NET_004_A | 데이터 전송에 실패했습니다 | MEDIUM | 재시도 |

---

## 8. 암호화 에러 (CRYPT)

| 에러 코드 | 메시지 | 심각도 | 해결 방법 |
|----------|--------|--------|----------|
| CRYPT_000_A | 암호화에 실패했습니다 | HIGH | 재시도 |
| CRYPT_001_A | 복호화에 실패했습니다 | HIGH | 코드 확인 |
| CRYPT_002_A | 유효하지 않은 공유 코드입니다 | HIGH | 코드 재확인 |
| CRYPT_003_A | 체크섬이 일치하지 않습니다 | HIGH | 코드 무결성 확인 |
| CRYPT_004_A | QR 코드 생성에 실패했습니다 | LOW | 재시도 |
| CRYPT_005_A | QR 코드 스캔에 실패했습니다 | LOW | QR 코드 재확인 |

---

## 9. 데이터베이스 에러 (DB)

| 에러 코드 | 메시지 | 심각도 | 해결 방법 |
|----------|--------|--------|----------|
| DB_000_A | 데이터 저장에 실패했습니다 | HIGH | 재시도 |
| DB_001_A | 데이터 조회에 실패했습니다 | HIGH | 재시도 |
| DB_002_A | 데이터 삭제에 실패했습니다 | MEDIUM | 재시도 |
| DB_003_A | 데이터베이스 마이그레이션 실패 | HIGH | 앱 데이터 초기화 |
| DB_004_A | 저장 공간이 부족합니다 | HIGH | 캐시 삭제 |

---

## 10. 이미지 처리 에러 (IMG)

| 에러 코드 | 메시지 | 심각도 | 해결 방법 |
|----------|--------|--------|----------|
| IMG_000_A | 화면 캡처에 실패했습니다 | HIGH | 권한 확인 |
| IMG_001_A | 이미지를 찾을 수 없습니다 | MEDIUM | 템플릿 확인 |
| IMG_002_A | 유사도가 낮습니다 (현재: {value}%) | MEDIUM | 유사도 임계값 조정 |
| IMG_003_A | 이미지 저장에 실패했습니다 | MEDIUM | 저장 공간 확인 |
| IMG_004_A | 지원하지 않는 이미지 형식입니다 | MEDIUM | PNG/JPG 사용 |
| IMG_005_A | 이미지 로드에 실패했습니다 | MEDIUM | 파일 확인 |

---

## 11. 시스템 에러 (SYS)

| 에러 코드 | 메시지 | 심각도 | 해결 방법 |
|----------|--------|--------|----------|
| SYS_000_A | 앱이 충돌했습니다 | HIGH | 앱 재시작 |
| SYS_001_A | 메모리가 부족합니다 | HIGH | 백그라운드 앱 종료 |
| SYS_002_A | 처리 중 시간이 초과되었습니다 | MEDIUM | 재시도 |
| SYS_003_A | 알 수 없는 오류가 발생했습니다 | MEDIUM | 앱 재시작 |
| SYS_004_A | 앱 버전이 호환되지 않습니다 | HIGH | 앱 업데이트 |

---

## 12. 에러 처리 구현

### 12.1 에러 sealed class

```kotlin
sealed class AppException(
    val code: String,
    val message: String,
    val severity: ErrorSeverity,
    val recoveryAction: RecoveryAction? = null
) : Exception(message) {
    
    // 권한 에러
    sealed class Permission : AppException(...)
    
    // 서비스 에러
    sealed class Service : AppException(...)
    
    // 매크로 에러
    sealed class Macro : AppException(...)
    
    // 광고 에러
    sealed class Advertisement : AppException(...)
    
    // AI 에러
    sealed class AI : AppException(...)
    
    // 네트워크 에러
    sealed class Network : AppException(...)
    
    // 암호화 에러
    sealed class Encryption : AppException(...)
    
    // 데이터베이스 에러
    sealed class Database : AppException(...)
    
    // 이미지 에러
    sealed class Image : AppException(...)
    
    // 시스템 에러
    sealed class System : AppException(...)
}

enum class ErrorSeverity {
    LOW,    // 사용자에게 표시하지 않음
    MEDIUM, // 스낵바로 표시
    HIGH    // 다이얼로그로 표시
}

enum class RecoveryAction {
    OPEN_SETTINGS,      // 설정 열기
    RETRY,             // 재시도
    REFRESH,           // 새로고침
    WATCH_AD,          // 광고 시청
    CONTACT_SUPPORT    // 지원 문의
}
```

### 12.2 에러 핸들러

```kotlin
class ErrorHandler {
    
    fun handleError(error: AppException) {
        when (error.severity) {
            ErrorSeverity.LOW -> {
                // 스낵바로 표시
                showSnackbar(error.message)
            }
            ErrorSeverity.MEDIUM -> {
                // 스낵바 +Recovery
                showSnackbarWithAction(error.message, error.recoveryAction)
            }
            ErrorSeverity.HIGH -> {
                // 다이얼로그 표시
                showErrorDialog(error)
            }
        }
        
        // 로그 기록
        logError(error)
    }
}
```

---

## 13. 사용자 표시 메시지 매핑

| 에러 코드 | 표시 메시지 | 액션 버튼 |
|----------|------------|----------|
| PERM_001_A | 오버레이 권한이 필요합니다 | 설정으로 이동 |
| PERM_001_B | 접근성 권한이 필요합니다 | 설정으로 이동 |
| SVC_004_A | 서비스 연결이 끊어졌습니다 | 재연결 |
| MACRO_006_A | 광고 시청이 필요합니다 | 광고 보기 |
| CRYPT_002_A | 유효하지 않은 코드입니다 | 코드 확인 |
| DB_004_A | 저장 공간이 부족합니다 | 캐시 삭제 |

---

## 문서 종료

본 정의는 EntCro App 앱의 에러 코드 체계를 정의합니다.
