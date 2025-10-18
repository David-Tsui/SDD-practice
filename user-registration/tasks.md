---
description: "使用者註冊服務的測試任務清單"
---

# 任務清單：使用者註冊服務測試

**輸入**: 規格文件 (`/user-registration-spec.md`) 與計劃文件 (`/user-registration-plan.md`)
**前置條件**: 第 1 階段設計完成、API 契約與資料模型已定義

**組織方式**: 任務按優先級和測試層級分類（單元 → 集成 → E2E），支持並行執行

---

## 格式說明

`[ID] [P] [US] [層級] 描述`

- **[P]**: 可並行執行的標記 (P)
- **[US]**: 所屬使用者故事 (US1-US4)
- **[層級]**: 單元 (Unit) / 集成 (Integration) / E2E (E2E)
- **準確路徑**: 確切的文件位置

## 路徑約定

- **後端**: `backend/tests/unit/`, `backend/tests/integration/`
- **前端**: `frontend/tests/unit/`, `frontend/tests/e2e/`
- E2E 測試使用 Playwright

---

## 第 0 階段：測試基礎設施

**目的**: 建立測試環境和工具

- [ ] T001 [P] 配置後端 Jest 單元測試環境 (`backend/jest.config.js`)
- [ ] T002 [P] 配置後端 Supertest 集成測試框架 (`backend/tests/integration/setup.ts`)
- [ ] T003 [P] 配置前端 Jest 與 React Testing Library (`frontend/jest.config.js`)
- [ ] T004 [P] 配置 Playwright E2E 測試環境 (`frontend/playwright.config.ts`)
- [ ] T005 [P] 建立測試資料庫 (test 環境 PostgreSQL)
- [ ] T006 建立測試 fixtures 與 mock 數據工廠 (`backend/tests/fixtures/`)
- [ ] T007 [P] 建立 E2E 測試 fixtures (`frontend/tests/e2e/fixtures.ts`)
- [ ] T008 配置 GitHub Actions 測試 CI/CD pipeline

**檢查點**: 所有測試環境就緒，可以執行空測試

---

## 第 1A 階段：後端單元測試 - PasswordService

**目的**: 驗證密碼加密和驗證邏輯正確

### PasswordService 單元測試

- [ ] T010 [P] [US3] 單元測試 - PasswordService 初始化 (`backend/tests/unit/services/PasswordService.test.ts`)
  - 驗證 bcrypt 配置正確 (salt rounds ≥ 10)

- [ ] T011 [P] [US3] 單元測試 - `hashPassword()` 基礎功能
  - ✅ 密碼成功加密
  - ✅ 每次加密生成不同的 hash (salt 隨機)
  - ✅ 返回值符合 bcrypt hash 格式

- [ ] T012 [P] [US3] 單元測試 - `hashPassword()` 邊界情況
  - ✅ 處理超長密碼 (> 72 字元)
  - ✅ 處理特殊字元
  - ✅ 處理 Unicode 字元

- [ ] T013 [P] [US3] 單元測試 - `verifyPassword()` 基礎功能
  - ✅ 正確密碼驗證成功
  - ✅ 錯誤密碼驗證失敗
  - ✅ 返回值為 boolean

- [ ] T014 [P] [US3] 單元測試 - `verifyPassword()` 安全性
  - ✅ 拒絕明文密碼與 hash 的比較
  - ✅ 拒絕無效的 hash 格式
  - ✅ 性能驗證：驗證時間 < 100ms

- [ ] T015 [P] [US3] 單元測試 - `validatePasswordStrength()` 功能
  - ✅ 接受符合要求的密碼 (8+ 字元、大小寫、數字、特殊字元)
  - ✅ 拒絕太短的密碼 (< 8)
  - ✅ 拒絕缺少大寫字母的密碼
  - ✅ 拒絕缺少小寫字母的密碼
  - ✅ 拒絕缺少數字的密碼
  - ✅ 拒絕缺少特殊字元的密碼
  - ✅ 返回詳細的驗證結果 (passes: boolean, feedback: string[])

**檢查點**: PasswordService 所有邏輯路徑都被測試覆蓋

---

## 第 1B 階段：後端單元測試 - TokenService

**目的**: 驗證驗證權杖的生成、驗證和過期邏輯

### TokenService 單元測試

- [ ] T020 [P] [US2] 單元測試 - TokenService 初始化 (`backend/tests/unit/services/TokenService.test.ts`)
  - 驗證 token 配置正確 (過期時間 = 24 小時)

- [ ] T021 [P] [US2] 單元測試 - `generateToken()` 基礎功能
  - ✅ 成功生成 token
  - ✅ Token 格式正確 (256 位隨機字串)
  - ✅ 每次生成不同的 token

- [ ] T022 [P] [US2] 單元測試 - `generateToken()` 安全性
  - ✅ Token 具有足夠的熵 (無可預測性)
  - ✅ Token 長度符合要求

- [ ] T023 [P] [US2] 單元測試 - `validateToken()` 基礎功能
  - ✅ 有效的 token 驗證成功
  - ✅ 無效的 token 驗證失敗
  - ✅ 返回驗證結果和 payload

- [ ] T024 [P] [US2] 單元測試 - `validateToken()` 過期邏輯
  - ✅ 未過期的 token 驗證成功
  - ✅ 已過期的 token 驗證失敗
  - ✅ 正確計算過期時間

- [ ] T025 [P] [US2] 單元測試 - `revokeToken()` 功能
  - ✅ Token 成功撤銷
  - ✅ 撤銷後的 token 驗證失敗
  - ✅ 重複撤銷同一 token 不報錯

**檢查點**: TokenService 所有邏輯路徑都被測試覆蓋

---

## 第 1C 階段：後端單元測試 - 驗證服務

**目的**: 驗證輸入驗證邏輯

### 驗證單元測試

- [ ] T030 [P] [US1] 單元測試 - Email 驗證 (`backend/tests/unit/services/ValidationService.test.ts`)
  - ✅ 有效的 email 格式通過 (RFC 5322)
  - ✅ 無效的 email 格式拒絕
  - ✅ 邊界情況：長 email、特殊字元

- [ ] T031 [P] [US1] 單元測試 - 密碼驗證規則應用
  - ✅ 強密碼通過驗證
  - ✅ 弱密碼提供詳細反饋

- [ ] T032 [P] [US1] 單元測試 - 重複提交檢測
  - ✅ 相同 email 的重複註冊被檢測
  - ✅ 檢測時間窗口正確

**檢查點**: 所有客户端輸入都被驗證

---

## 第 2A 階段：後端集成測試 - 使用者故事 1（完成帳號註冊）

**目的**: 端到端驗證註冊流程，包括資料庫持久化和電郵寄送

### US1 集成測試

- [ ] T040 [US1] 集成測試 - 成功的註冊流程 (`backend/tests/integration/registration.integration.test.ts`)
  - **Given**: 未註冊的使用者
  - **When**: POST /api/auth/register (有效電郵和強密碼)
  - **Then**:
    - ✅ 返回 201 Created
    - ✅ User 記錄建立在資料庫 (isEmailVerified = false)
    - ✅ 密碼被加密存儲
    - ✅ EmailVerificationToken 記錄建立
    - ✅ 驗證電郵已寄出 (mock nodemailer)
    - ✅ 回應包含 userId 和 message

- [ ] T041 [US1] 集成測試 - 重複 email 拒絕
  - **Given**: email "test@example.com" 已存在於資料庫
  - **When**: POST /api/auth/register (相同 email，新密碼)
  - **Then**:
    - ✅ 返回 409 Conflict
    - ✅ 錯誤訊息：「此電子郵件已被使用」
    - ✅ 資料庫中沒有建立新記錄

- [ ] T042 [US1] 集成測試 - 弱密碼拒絕
  - **Given**: 有效 email
  - **When**: POST /api/auth/register (弱密碼)
  - **Then**:
    - ✅ 返回 400 Bad Request
    - ✅ 錯誤訊息包含密碼要求
    - ✅ 沒有建立 User 記錄

- [ ] T043 [US1] 集成測試 - 無效 email 拒絕
  - **Given**: 無效 email 格式
  - **When**: POST /api/auth/register
  - **Then**:
    - ✅ 返回 400 Bad Request
    - ✅ 錯誤訊息：「請輸入有效的電子郵件地址」

- [ ] T044 [US1] 集成測試 - 重複提交冪等性
  - **Given**: 首次註冊請求已發送
  - **When**: 快速重複發送相同請求
  - **Then**:
    - ✅ 第一個請求成功
    - ✅ 後續請求被拒絕 (429 Too Many Requests) 或返回相同結果

- [ ] T045 [US1] 集成測試 - 審計日誌記錄
  - **Given**: 成功的註冊
  - **When**: 檢查審計日誌
  - **Then**:
    - ✅ 記錄包含使用者 ID、時間戳、操作
    - ✅ 日誌中沒有敏感資訊 (密碼、token)

**檢查點**: 使用者故事 1 完全可功能運作

---

## 第 2B 階段：後端集成測試 - 使用者故事 2（電郵驗證）

**目的**: 端到端驗證電郵驗證流程

### US2 集成測試

- [ ] T050 [US2] 集成測試 - 成功驗證電郵 (`backend/tests/integration/email-verification.integration.test.ts`)
  - **Given**: User 已註冊，isEmailVerified = false，有有效的 token
  - **When**: POST /api/auth/verify-email (有效 token)
  - **Then**:
    - ✅ 返回 200 OK
    - ✅ User.isEmailVerified 更新為 true
    - ✅ EmailVerificationToken.usedAt 被記錄
    - ✅ 訊息：「電郵驗證成功！」

- [ ] T051 [US2] 集成測試 - 過期 token 拒絕
  - **Given**: User 有過期的驗證 token (> 24 小時)
  - **When**: POST /api/auth/verify-email (過期 token)
  - **Then**:
    - ✅ 返回 400 Bad Request
    - ✅ 錯誤訊息：「驗證連結已過期」
    - ✅ 提供重新寄送選項訊息

- [ ] T052 [US2] 集成測試 - 已使用的 token 拒絕
  - **Given**: EmailVerificationToken 已被使用 (usedAt 非 null)
  - **When**: POST /api/auth/verify-email (相同 token)
  - **Then**:
    - ✅ 返回 400 Bad Request
    - ✅ 錯誤訊息：「此驗證連結已被使用」

- [ ] T053 [US2] 集成測試 - 無效 token 拒絕
  - **Given**: 無效或不存在的 token
  - **When**: POST /api/auth/verify-email (無效 token)
  - **Then**:
    - ✅ 返回 400 Bad Request
    - ✅ 錯誤訊息：「無效的驗證連結」

- [ ] T054 [US2] 集成測試 - 重新寄送驗證電郵
  - **Given**: User 已註冊，電郵未驗證
  - **When**: POST /api/auth/resend-verification-email (email)
  - **Then**:
    - ✅ 返回 200 OK
    - ✅ 新的 EmailVerificationToken 建立
    - ✅ 舊 token 被撤銷
    - ✅ 新驗證電郵已寄出
    - ✅ 訊息：「驗證電郵已重新寄送」

- [ ] T055 [US2] 集成測試 - 防濫用：限制重新寄送次數
  - **Given**: User 短時間內多次請求重新寄送
  - **When**: 檢查 rate limiting
  - **Then**:
    - ✅ 第 N 次後返回 429 Too Many Requests
    - ✅ 提供重試時間提示

**檢查點**: 使用者故事 2 完全可功能運作

---

## 第 2C 階段：後端集成測試 - 使用者故事 3（密碼安全管理）

**目的**: 驗證密碼安全存儲和驗證

### US3 集成測試

- [ ] T060 [US3] 集成測試 - 密碼不存儲為明文 (`backend/tests/integration/password-security.integration.test.ts`)
  - **Given**: User 已建立
  - **When**: 檢查資料庫中的 passwordHash
  - **Then**:
    - ✅ passwordHash 符合 bcrypt 格式
    - ✅ 不包含明文密碼
    - ✅ 每個使用者的 hash 不同

- [ ] T061 [US3] 集成測試 - 密碼驗證流程
  - **Given**: User 已以正確密碼註冊
  - **When**: 嘗試進行密碼驗證
  - **Then**:
    - ✅ 正確的密碼驗證成功
    - ✅ 錯誤的密碼驗證失敗

- [ ] T062 [US3] 集成測試 - 日誌中無密碼信息
  - **Given**: 完整的註冊和驗證流程
  - **When**: 檢查所有日誌和審計記錄
  - **Then**:
    - ✅ 日誌中沒有明文密碼
    - ✅ 日誌中沒有 passwordHash
    - ✅ 只記錄操作和時間戳

**檢查點**: 密碼安全性驗證通過

---

## 第 3A 階段：前端單元測試

**目的**: 驗證 React 組件的邏輯和渲染

### 表單驗證單元測試

- [ ] T070 [P] [US1] 單元測試 - Email 輸入組件 (`frontend/tests/unit/components/EmailInput.test.tsx`)
  - ✅ 組件渲染正確
  - ✅ 即時驗證無效 email 格式
  - ✅ 顯示驗證提示訊息
  - ✅ 更新父組件狀態

- [ ] T071 [P] [US1] 單元測試 - 密碼輸入組件 (`frontend/tests/unit/components/PasswordInput.test.tsx`)
  - ✅ 組件渲染正確
  - ✅ 密碼被遮蔽顯示
  - ✅ 切換顯示/隱藏密碼功能
  - ✅ 更新父組件狀態

- [ ] T072 [P] [US1] 單元測試 - PasswordStrengthMeter 組件 (`frontend/tests/unit/components/PasswordStrengthMeter.test.tsx`)
  - ✅ 弱密碼顯示紅色
  - ✅ 中等密碼顯示黃色
  - ✅ 強密碼顯示綠色
  - ✅ 顯示詳細的密碼要求反饋

- [ ] T073 [P] [US1] 單元測試 - ErrorMessage 組件 (`frontend/tests/unit/components/ErrorMessage.test.tsx`)
  - ✅ 錯誤訊息正確顯示
  - ✅ 支持中文訊息
  - ✅ 自動關閉功能
  - ✅ 支持多個錯誤

### 表單和 Hook 單元測試

- [ ] T074 [P] [US1] 單元測試 - useFormValidation Hook (`frontend/tests/unit/hooks/useFormValidation.test.ts`)
  - ✅ 驗證 email 格式
  - ✅ 驗證密碼強度
  - ✅ 返回驗證狀態和錯誤訊息

- [ ] T075 [P] [US1] 單元測試 - useRegistration Hook (`frontend/tests/unit/hooks/useRegistration.test.ts`)
  - ✅ 處理註冊提交
  - ✅ 管理載入狀態
  - ✅ 處理 API 錯誤
  - ✅ 成功後導航到驗證頁面

**檢查點**: 所有前端組件單元測試通過

---

## 第 3B 階段：前端集成測試

**目的**: 驗證前端與後端 API 的交互

### 前端 - 後端集成測試

- [ ] T080 [US1] 集成測試 - 完整註冊流程 (`frontend/tests/unit/components/RegistrationForm.test.tsx`)
  - ✅ 表單輸入顯示
  - ✅ 表單驗證即時反饋
  - ✅ 提交後調用正確的 API
  - ✅ 成功時顯示成功訊息

- [ ] T081 [US1] 集成測試 - 錯誤處理
  - ✅ API 錯誤被捕獲
  - ✅ 錯誤訊息顯示給使用者
  - ✅ 表單保持可用狀態以重試

- [ ] T082 [US2] 集成測試 - 電郵驗證頁面
  - ✅ 頁面加載時自動驗證 token
  - ✅ 驗證成功時顯示確認訊息
  - ✅ 驗證失敗時顯示過期訊息和重新寄送選項

**檢查點**: 前端集成測試通過

---

## 第 4 階段：E2E 測試 - Playwright

**目的**: 真實瀏覽器中驗證完整的使用者流程

### E2E 測試場景

- [ ] T090 [US1] E2E 測試 - 成功註冊流程 (`frontend/tests/e2e/registration.success.spec.ts`)
  - **場景**: 新使用者成功完成註冊
  - ✅ 開啟應用首頁
  - ✅ 點擊「註冊」按鈕
  - ✅ 輸入有效的 email 和強密碼
  - ✅ 點擊「提交」按鈕
  - ✅ 查看成功訊息：「註冊成功！請檢查您的電郵」
  - ✅ 驗證「前往驗證頁面」連結
  - **預期**: 成功建立帳號，使用者被導向驗證頁面

- [ ] T091 [US1] E2E 測試 - 重複 email 拒絕
  - **場景**: 嘗試用已存在的 email 註冊
  - ✅ 使用已存在的 email 輸入
  - ✅ 提交表單
  - ✅ 檢查錯誤訊息：「此電子郵件已被使用」
  - **預期**: 表單保持顯示，可重新提交

- [ ] T092 [US1] E2E 測試 - 弱密碼提示
  - **場景**: 使用者輸入不符合要求的密碼
  - ✅ 輸入弱密碼 (如：123456)
  - ✅ 實時查看 PasswordStrengthMeter 變為紅色
  - ✅ 查看詳細的密碼要求提示
  - ✅ 提交按鈕被禁用
  - **預期**: 表單不允許提交

- [ ] T093 [US1] E2E 測試 - 無效 email 提示
  - **場景**: 使用者輸入無效的 email
  - ✅ 輸入無效 email (如：invalid-email)
  - ✅ 離開欄位
  - ✅ 查看錯誤訊息：「請輸入有效的電子郵件地址」
  - **預期**: 錯誤提示立即顯示

- [ ] T094 [US2] E2E 測試 - 電郵驗證流程
  - **場景**: 使用者點擊驗證電郵中的連結
  - ✅ 註冊成功後進入驗證頁面
  - ✅ 模擬點擊驗證電郵中的連結 (使用 test@example.com + token)
  - ✅ 驗證成功，顯示訊息：「電郵驗證成功！」
  - ✅ 查看「前往登入」連結
  - **預期**: 帳號完全激活

- [ ] T095 [US2] E2E 測試 - 過期 token 處理
  - **場景**: 使用者點擊過期的驗證連結
  - ✅ 使用已過期的 token 訪問驗證頁面
  - ✅ 顯示訊息：「驗證連結已過期」
  - ✅ 查看「重新寄送電郵」按鈕
  - ✅ 點擊按鈕，收到新的驗證電郵
  - **預期**: 提供友善的過期提示和恢復路徑

- [ ] T096 [US1] + [US2] E2E 測試 - 完整端到端流程
  - **場景**: 完整的使用者旅程：註冊 → 驗證 → 準備登入
  - ✅ 註冊新帳號
  - ✅ 收到驗證電郵 (mock 檢查)
  - ✅ 點擊驗證連結
  - ✅ 驗證成功
  - ✅ 查看登入提示
  - **預期**: 整個流程無縫運行，所有訊息清晰友善

- [ ] T097 [US1] E2E 測試 - 響應式設計驗證
  - **場景**: 在不同設備上測試
  - ✅ 手機視口 (375x667)：表單可用
  - ✅ 平板視口 (768x1024)：表單可用
  - ✅ 桌面視口 (1920x1080)：表單可用
  - **預期**: 所有裝置上表單都可用且可讀

- [ ] T098 [US1] E2E 測試 - 無障礙驗證 (基本)
  - **場景**: 使用鍵盤導航和螢幕閱讀器
  - ✅ 使用 Tab 鍵導航所有表單欄位
  - ✅ 使用 Enter 鍵提交表單
  - ✅ 所有按鈕有明確的標籤
  - ✅ 錯誤訊息與對應欄位關聯
  - **預期**: 基本的鍵盤和螢幕閱讀器支持

**檢查點**: 所有主要使用者旅程都已測試

---

## 第 5 階段：性能與安全測試

**目的**: 驗證非功能需求

### 性能測試

- [ ] T110 [US3] 性能測試 - 密碼驗證性能
  - **測試**: 測量 `verifyPassword()` 執行時間
  - **標準**: < 100ms
  - **工具**: backend/tests/performance/password.perf.test.ts
  - ✅ 平均執行時間
  - ✅ 95 百分位延遲
  - ✅ 最大延遲

- [ ] T111 [US1] 性能測試 - 註冊端點響應時間
  - **測試**: 測量 POST /api/auth/register 響應時間 (不含電郵寄送)
  - **標準**: < 200ms
  - **工具**: backend/tests/performance/registration.perf.test.ts
  - ✅ 平均響應時間
  - ✅ 95 百分位延遲

- [ ] T112 [US1] 性能測試 - 前端互動響應時間
  - **測試**: 測量表單輸入到驗證回饋的延遲
  - **標準**: < 100ms
  - **工具**: frontend/tests/performance/form-feedback.perf.test.ts
  - ✅ Email 驗證延遲
  - ✅ 密碼強度計算延遲

### 安全測試

- [ ] T120 [US1] [US3] 安全測試 - SQL 注入防護
  - **測試**: 嘗試在 email 和密碼欄位中注入 SQL
  - **預期**: 所有注入被正確轉義，無資料庫錯誤暴露
  - **工具**: backend/tests/security/sql-injection.test.ts

- [ ] T121 [US1] 安全測試 - XSS 防護
  - **測試**: 嘗試在前端注入 JavaScript
  - **預期**: 所有用戶輸入被正確轉義，腳本不執行
  - **工具**: frontend/tests/security/xss.test.tsx

- [ ] T122 [US1] [US2] 安全測試 - CSRF 防護
  - **測試**: 驗證 CSRF 令牌的正確使用
  - **預期**: 缺少或無效的 CSRF 令牌被拒絕
  - **工具**: backend/tests/security/csrf.test.ts

- [ ] T123 [US1] 安全測試 - 速率限制
  - **測試**: 短時間內發送多個註冊請求
  - **標準**: 每 IP 每小時最多 5 次
  - **預期**: 超過限制後返回 429 Too Many Requests
  - **工具**: backend/tests/security/rate-limit.test.ts

- [ ] T124 [US1] [US3] 安全測試 - 敏感信息日誌檢查
  - **測試**: 檢查所有日誌中是否包含密碼或 token
  - **預期**: 日誌中沒有任何敏感信息
  - **工具**: backend/tests/security/log-sanitization.test.ts

**檢查點**: 性能和安全需求都得到驗證

---

## 第 6 階段：邊界情況與邊緣情況測試

**目的**: 驗證系統在異常情況下的行為

### 邊界情況測試

- [ ] T130 [US1] 邊界測試 - 極限字元長度
  - 最短 email：a@b.c (驗證是否接受)
  - 最長 email：254 字元限制
  - 最短密碼：8 字元
  - 最長密碼：72 字元 (bcrypt 限制)
  - **工具**: backend/tests/boundary/string-limits.test.ts

- [ ] T131 [US1] 邊界測試 - Unicode 和特殊字元
  - emoji 在 email 中的行為
  - 中文字元在密碼中的行為
  - 特殊符號 (©, ™, 等) 處理
  - **工具**: backend/tests/boundary/unicode.test.ts

- [ ] T132 [US2] 邊界測試 - 時間邊界
  - Token 恰好在 24 小時時的行為
  - 系統時間變更的影響
  - 時區處理
  - **工具**: backend/tests/boundary/time-boundaries.test.ts

- [ ] T133 [US1] 邊界測試 - 併發註冊
  - 同時從同一 IP 註冊多個帳號
  - 同時用同一 email 註冊
  - **工具**: backend/tests/boundary/concurrency.test.ts

- [ ] T134 [US2] 邊界測試 - 網路中斷恢復
  - 電郵寄送超時 (> 5 秒)
  - 資料庫連接中斷
  - API 超時
  - **工具**: backend/tests/boundary/network-failures.test.ts

**檢查點**: 系統在邊界情況下行為符合預期

---

## 第 7 階段：測試覆蓋率驗證與報告

**目的**: 確保測試覆蓋率達到標準並生成報告

### 覆蓋率檢查

- [ ] T140 [P] 單元測試覆蓋率：後端服務
  - **目標**: ≥ 80% 覆蓋率
  - **工具**: Jest coverage report (`backend/coverage/`)
  - ✅ 生成 HTML 報告
  - ✅ 驗證是否達到目標
  - ✅ 識別未覆蓋的關鍵路徑

- [ ] T141 [P] 單元測試覆蓋率：前端組件
  - **目標**: ≥ 75% 覆蓋率
  - **工具**: Jest coverage report (`frontend/coverage/`)
  - ✅ 生成 HTML 報告
  - ✅ 驗證是否達到目標

- [ ] T142 集成測試覆蓋率：API 端點
  - **目標**: 所有公共端點都有集成測試
  - **檢查**:
    - POST /api/auth/register ✅
    - POST /api/auth/verify-email ✅
    - POST /api/auth/resend-verification-email ✅

- [ ] T143 E2E 測試覆蓋率：使用者旅程
  - **目標**: 所有主要使用者故事都有 E2E 測試
  - **檢查**:
    - US1: 完成帳號註冊流程 ✅
    - US2: 驗證電子郵件地址 ✅
    - US3: 密碼安全管理 ✅
    - US4: 驗證回饋 (部分在 E2E 中驗證) ✅

### 測試報告

- [ ] T150 生成綜合測試報告
  - **輸出**: `docs/test-report.md`
  - ✅ 單元測試結果
  - ✅ 集成測試結果
  - ✅ E2E 測試結果
  - ✅ 性能測試結果
  - ✅ 安全測試結果
  - ✅ 覆蓋率統計
  - ✅ 已知的失敗或限制

- [ ] T151 設定 CI/CD 測試閘道
  - **工具**: GitHub Actions
  - ✅ 所有測試在 PR 前必須通過
  - ✅ 覆蓋率必須 ≥ 80%
  - ✅ 性能測試必須通過
  - ✅ 安全測試必須通過

**檢查點**: 所有測試完成，報告已生成

---

## 任務優先級和依賴關係

### 依賴鏈

```
Phase 0 (測試基礎設施)
  ↓
Phase 1A, 1B, 1C (後端單元測試) - 可並行
  ↓
Phase 2A, 2B, 2C (後端集成測試) - 可並行
  ↓
Phase 3A, 3B (前端單元/集成測試) - 可並行
  ↓
Phase 4 (E2E 測試)
  ↓
Phase 5 (性能與安全)
  ↓
Phase 6 (邊界情況)
  ↓
Phase 7 (覆蓋率驗證)
```

### 可並行執行的階段

- **Phase 1A, 1B, 1C**: 三個 PasswordService、TokenService、ValidationService 測試可同時進行
- **Phase 2A, 2B, 2C**: 三個集成測試套件可同時進行
- **Phase 3A, 3B**: 前端單元和集成測試可同時進行

---

## 測試環境設定清單

### 必須的 npm 套件

**後端**:
```json
{
  "devDependencies": {
    "jest": "^29.x",
    "supertest": "^6.x",
    "@types/jest": "^29.x",
    "@types/supertest": "^2.x"
  }
}
```

**前端**:
```json
{
  "devDependencies": {
    "jest": "^29.x",
    "@testing-library/react": "^14.x",
    "@testing-library/jest-dom": "^6.x",
    "@playwright/test": "^1.x"
  }
}
```

### 環境變數設定

**後端 (.env.test)**:
```
NODE_ENV=test
DATABASE_URL=postgresql://test:test@localhost:5432/user_registration_test
JWT_SECRET=test-secret
SMTP_HOST=localhost
SMTP_PORT=1025
```

**前端 (.env.test)**:
```
REACT_APP_API_URL=http://localhost:3001
```

---

## 成功標準

✅ **所有測試通過**
- 單元測試：100% 通過
- 集成測試：100% 通過
- E2E 測試：100% 通過

✅ **覆蓋率達到目標**
- 後端服務：≥ 80%
- 前端組件：≥ 75%

✅ **性能需求滿足**
- 密碼驗證 < 100ms
- 註冊 API < 200ms
- 前端響應 < 100ms

✅ **安全測試通過**
- SQL 注入防護
- XSS 防護
- CSRF 防護
- 速率限制
- 敏感信息日誌檢查

✅ **文件完善**
- 測試報告已生成
- CI/CD 閘道已配置

---

**版本**: 1.0 | **建立**: 2025-10-18 | **狀態**: 準備就緒
