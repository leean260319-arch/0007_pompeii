# d0012_encryption.md - EntCro App 암호화 설계

## 문서 이력 관리

| 버전 | 날짜 | 변경 내용 | 작성자 |
|------|------|----------|--------|
| v01 | 2026-02-24 | 초기 작성 - 암호화 설계 | 엔티티 |

---

## 1. 암호화 개요

### 1.1 알고리즘

| 항목 | 내용 |
|------|------|
| 알고리즘 | AES-256-GCM |
| 키 길이 | 256비트 |
| 모드 | Galois/Counter Mode (인증 모드) |
| IV | 12바이트 (96비트) |
| 태그 | 16바이트 (128비트) |

---

## 2. 암호화 흐름

### 2.1 매크로 공유 코드 생성

```
매크로 데이터 (JSON)
        │
        ▼
AES-256-GCM 암호화 (앱 내장 키)
        │
        ▼
Base64 URL-safe 인코딩
        │
        ▼
체크섬 추가 (SHA-256 8자리)
        │
        ▼
공유 코드: AMPRO-V1-{base64}.{checksum}
```

### 2.2 매크로 복원

```
공유 코드 입력
        │
        ▼
체크섬 검증
        │
        ├── 실패 → 에러 반환
        │
        ▼
Base64 디코딩
        │
        ▼
AES-256-GCM 복호화
        │
        ▼
JSON 파싱 → 매크로 데이터
```

---

## 3. 구현 클래스

### 3.1 암호화 유틸리티

```kotlin
object EncryptionUtils {
    
    private const val ALGORITHM = "AES/GCM/NoPadding"
    private const val KEY_SIZE = 256
    private const val IV_SIZE = 12
    private const val TAG_SIZE = 128
    
    // 앱 내장 키 (보안상 실제 키는 하드코딩하지 않음)
    private val APP_KEY = "AutoMaticPro2026SecretKey!".toByteArray(Charsets.UTF_8)
    
    /**
     * 매크로 데이터를 암호화된 공유 코드로 변환
     */
    fun encryptMacro(macroData: MacroExportData): String {
        // 1. JSON 직렬화
        val json = Gson().toJson(macroData)
        val plaintext = json.toByteArray(Charsets.UTF_8)
        
        // 2. 키 생성
        val key = generateKey(APP_KEY)
        
        // 3. IV 생성
        val iv = ByteArray(IV_SIZE).apply {
            SecureRandom().nextBytes(this)
        }
        
        // 4. 암호화
        val cipher = Cipher.getInstance(ALGORITHM)
        val gcmSpec = GCMParameterSpec(TAG_SIZE, iv)
        cipher.init(Cipher.ENCRYPT_MODE, key, gcmSpec)
        val ciphertext = cipher.doFinal(plaintext)
        
        // 5. IV + Ciphertext 결합
        val combined = iv + ciphertext
        
        // 6. Base64 URL-safe 인코딩
        val base64 = Base64.getUrlEncoder().withoutPadding().encodeToString(combined)
        
        // 7. 체크섬 생성
        val checksum = generateChecksum(base64)
        
        // 8. 최종 코드 생성
        return "AMPRO-V1-$base64.$checksum"
    }
    
    /**
     * 공유 코드를 매크로 데이터로 복원
     */
    fun decryptMacro(encryptedCode: String): MacroExportData {
        // 1. 코드 파싱
        val parts = encryptedCode.removePrefix("AMPRO-V1-").split(".")
        require(parts.size == 2) { "유효하지 않은 공유 코드입니다" }
        
        val base64 = parts[0]
        val providedChecksum = parts[1]
        
        // 2. 체크섬 검증
        val expectedChecksum = generateChecksum(base64)
        require(providedChecksum == expectedChecksum) { "체크섬이 일치하지 않습니다" }
        
        // 3. Base64 디코딩
        val combined = Base64.getUrlDecoder().decode(base64)
        
        // 4. IV와 Ciphertext 분리
        val iv = combined.copyOfRange(0, IV_SIZE)
        val ciphertext = combined.copyOfRange(IV_SIZE, combined.size)
        
        // 5. 키 생성
        val key = generateKey(APP_KEY)
        
        // 6. 복호화
        val cipher = Cipher.getInstance(ALGORITHM)
        val gcmSpec = GCMParameterSpec(TAG_SIZE, iv)
        cipher.init(Cipher.DECRYPT_MODE, key, gcmSpec)
        val plaintext = cipher.doFinal(ciphertext)
        
        // 7. JSON 파싱
        val json = String(plaintext, Charsets.UTF_8)
        return Gson().fromJson(json, MacroExportData::class.java)
    }
    
    private fun generateKey(keyBytes: ByteArray): SecretKey {
        val digest = MessageDigest.getInstance("SHA-256")
        val hashedKey = digest.digest(keyBytes)
        return SecretKeySpec(hashedKey, "AES")
    }
    
    private fun generateChecksum(data: String): String {
        val digest = MessageDigest.getInstance("SHA-256")
        val hash = digest.digest(data.toByteArray(Charsets.UTF_8))
        return hash.take(8)
    }
}
```

### 3.2 공유 데이터 클래스

```kotlin
data class MacroExportData(
    val version: String = "V1",
    val macroName: String,
    val description: String = "",
    val blocks: List<BlockExportData>,
    val loopCount: Int = 1,
    val randomizeTouch: Boolean = false,
    val createdAt: Long = System.currentTimeMillis(),
    val authorId: String? = null
)

data class BlockExportData(
    val type: String,
    val orderIndex: Int,
    val params: Map<String, Any>,
    val nextBlockIndex: Int? = null,
    val failBlockIndex: Int? = null
)
```

---

## 4. QR 코드 생성

### 4.1 QR 생성 유틸리티

```kotlin
object QrCodeUtils {
    
    /**
     * 공유 코드からQR 코드 Bitmap 생성
     */
    fun generateQrCode(
        content: String,
        width: Int = 300,
        height: Int = 300
    ): Bitmap {
        val hints = hashMapOf<EncodeHintType, Any>().apply {
            put(EncodeHintType.CHARACTER_SET, "UTF-8")
            put(EncodeHintType.MARGIN, 1)
            put(EncodeHintType.ERROR_CORRECTION, ErrorCorrectionLevel.M)
        }
        
        val matrix = QRCodeWriter().encode(
            content,
            BarcodeFormat.QR_CODE,
            width,
            height,
            hints
        )
        
        val bitmap = Bitmap.createBitmap(width, height, Bitmap.Config.ARGB_8888)
        for (x in 0 until width) {
            for (y in 0 until height) {
                bitmap.setPixel(
                    x, y,
                    if (matrix[x, y]) Color.BLACK else Color.WHITE
                )
            }
        }
        
        return bitmap
    }
}
```

---

## 5. 사용 예시

### 5.1 공유하기

```kotlin
class ShareMacroUseCase(
    private val macroRepository: MacroRepository
) {
    
    suspend fun execute(macroId: Long): Result<MacroShareResult> {
        return try {
            // 1. 매크로 데이터 조회
            val macro = macroRepository.getMacroById(macroId)
                ?: return Result.failure(IllegalArgumentException("매크로를 찾을 수 없습니다"))
            
            // 2. 내보내기용 데이터 변환
            val exportData = MacroExportData(
                macroName = macro.name,
                description = macro.description,
                blocks = parseBlocks(macro.blocksJson),
                loopCount = macro.loopCount,
                randomizeTouch = macro.randomizeTouch
            )
            
            // 3. 암호화
            val encryptedCode = EncryptionUtils.encryptMacro(exportData)
            
            // 4. QR 코드 생성
            val qrBitmap = QrCodeUtils.generateQrCode(encryptedCode)
            
            Result.success(
                MacroShareResult(
                    code = encryptedCode,
                    qrCodeBitmap = qrBitmap,
                    preview = exportData
                )
            )
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
}
```

### 5.2 가져오기

```kotlin
class ImportMacroUseCase(
    private val macroRepository: MacroRepository
) {
    
    suspend fun execute(encryptedCode: String): Result<Long> {
        return try {
            // 1. 복호화
            val exportData = EncryptionUtils.decryptMacro(encryptedCode)
            
            // 2. 매크로 데이터 변환
            val macro = MacroEntity(
                name = exportData.macroName,
                description = exportData.description,
                blocksJson = Gson().toJson(exportData.blocks),
                loopCount = exportData.loopCount,
                randomizeTouch = exportData.randomizeTouch,
                createdAt = System.currentTimeMillis(),
                updatedAt = System.currentTimeMillis()
            )
            
            // 3. 저장
            val id = macroRepository.insertMacro(macro)
            
            Result.success(id)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
}
```

---

## 6. 보안 고려사항

### 6.1 키 관리

| 항목 | 현재 구현 | 향후 개선 |
|------|----------|----------|
| 키 저장 | 앱 내장 | Android Keystore 사용 |
| 키 보호 | 없음 | biometric 인증 추가 |
| 키 로테이션 | 미지원 | 버전 관리자 사용 |

### 6.2 검증 체크리스트

- [ ] AES-256-GCM으로 암호화
- [ ] IV는 매번 랜덤 생성
- [ ] 체크섬으로 데이터 무결성 검증
- [ ] QR 코드에 전체 코드 포함
- [ ] URL-safe Base64 인코딩 사용

---

## 문서 종료

본 설계는 EntCro App의 암호화 및 매크로 공유 기능을 정의합니다.
