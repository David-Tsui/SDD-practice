# 實施計劃：使用者註冊服務

**分支**: `feature/user-registration-service` | **日期**: 2025 年 10 月 18 日 | **規格**: `/user-registration-spec.md`

**輸入**: 來自 `/user-registration-spec.md` 的功能規格

---

## 摘要

使用者註冊服務是身份系統的基礎。本實施計劃涵蓋完整的棧實現：

- **後端 API**：使用 Express.js 和 TypeScript 的 REST 端點
- **前端**：使用 React.js 的響應式註冊表單
- **測試**：Playwright 端到端測試（E2E）+ TypeScript 單元測試
- **安全**：bcrypt 密碼加密、驗證權杖管理、速率限制

---

## 技術背景

**語言/版本**: TypeScript 5.x, Node.js 18.x+
**主要依賴（後端）**: Express.js 4.x, bcrypt, nodemailer, typeorm, PostgreSQL
**主要依賴（前端）**: React 18.x, TypeScript 5.x, Tailwind CSS, React Hook Form
**測試**: Playwright 1.x (E2E), Jest 29.x (單元測試), Supertest (API 集成測試)
**儲存**: PostgreSQL 14+ (關聯式資料庫)
**目標平台**: Web (瀏覽器 + 伺服器)

**性能目標**:

- 密碼驗證 < 100ms (bcrypt hash)
- 驗證電郵發送 < 5 秒
- 註冊 API 端點 < 200ms (不含電郵)
- 前端互動響應 < 100ms

**限制**:

- 電郵發送超時 5 秒（異步背景任務）
- 率限制：每 IP 每小時最多 5 次註冊嘗試
- 驗證權杖有效期：24 小時

**規模**: 初期支持 1000+ 使用者，可擴展至 100k+

---

## 憲章檢查

*門檻：必須在第 0 階段研究之前通過。在第 1 階段設計後重新檢查。*

✅ **核心原則一致性**:

- ✅ 不過度複雜：採用標準的 Express + React 架構
- ✅ 程式品質：明確的職責分離、類型安全（TypeScript）、規範的程式碼風格
- ✅ 中等測試標準：E2E + 單元測試，覆蓋關鍵路徑，不追求 100%
- ✅ UX 一致性：統一的錯誤訊息、清晰的表單驗證回饋、一致的設計語言

✅ **文件要求**:

- 繁體中文為主，技術名詞保留英文
- 清晰的 README 和 API 文件
- 程式碼註解說明 **為什麼**

⚠️ **無障礙考慮**:

- 不強制完整 WCAG 合規
- 但在合理範圍內支持改進（如語義 HTML、清晰的標籤）

---

### 專案結構

#### 文件結構（此功能）

```text
docs/user-registration/
├── plan.md                    # 此檔案
├── data-model.md              # 資料模型設計
├── contracts/
│   ├── user-api.contract.md   # API 契約
│   ├── user-model.contract.md # 資料模型契約
│   └── email.contract.md      # 電郵服務契約
└── quickstart.md              # 快速開始指南
```

#### 原始碼結構（儲存庫根目錄）

```text
project-root/
├── backend/
│   ├── src/
│   │   ├── models/
│   │   │   ├── User.ts           # User 實體
│   │   │   └── EmailVerificationToken.ts
│   │   ├── services/
│   │   │   ├── RegistrationService.ts     # 核心註冊邏輯
│   │   │   ├── PasswordService.ts         # 密碼加密/驗證
│   │   │   ├── EmailService.ts            # 電郵寄送
│   │   │   ├── TokenService.ts            # 權杖生成/驗證
│   │   │   └── AuditService.ts            # 審計日誌
│   │   ├── routes/
│   │   │   └── auth.routes.ts             # /api/auth/* 路由
│   │   ├── middleware/
│   │   │   ├── rateLimit.ts               # 速率限制
│   │   │   ├── errorHandler.ts            # 全局錯誤處理
│   │   │   └── validation.ts              # 請求驗證
│   │   ├── config/
│   │   │   └── database.ts                # 資料庫連接
│   │   └── index.ts                       # Express 應用入口
│   ├── tests/
│   │   ├── unit/
│   │   │   ├── PasswordService.test.ts
│   │   │   ├── TokenService.test.ts
│   │   │   └── ValidationService.test.ts
│   │   ├── integration/
│   │   │   └── registration.integration.test.ts
│   │   └── setup.ts                       # 測試設定
│   ├── .env.example               # 環境變數範本
│   ├── package.json
│   ├── tsconfig.json
│   └── jest.config.js
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── RegistrationForm.tsx       # 主要註冊表單
│   │   │   ├── EmailInput.tsx             # 電郵輸入組件
│   │   │   ├── PasswordInput.tsx          # 密碼輸入組件
│   │   │   ├── PasswordStrengthMeter.tsx  # 密碼強度計
│   │   │   ├── EmailVerificationPage.tsx  # 驗證頁面
│   │   │   └── ErrorMessage.tsx           # 錯誤訊息組件
│   │   ├── services/
│   │   │   ├── api.ts                     # API 客户端
│   │   │   └── validation.ts              # 客户端驗證
│   │   ├── hooks/
│   │   │   ├── useRegistration.ts         # 註冊邏輯 hook
│   │   │   └── useFormValidation.ts       # 表單驗證 hook
│   │   ├── pages/
│   │   │   ├── RegisterPage.tsx
│   │   │   └── EmailVerificationPage.tsx
│   │   ├── App.tsx
│   │   └── index.tsx
│   ├── tests/
│   │   ├── e2e/
│   │   │   ├── registration.spec.ts       # Playwright E2E 測試
│   │   │   └── fixtures.ts                # 測試 fixtures
│   │   └── unit/
│   │       ├── validation.test.ts
│   │       └── components/
│   │           └── RegistrationForm.test.tsx
│   ├── .env.example
│   ├── package.json
│   ├── tsconfig.json
│   └── playwright.config.ts
│
├── docs/
│   ├── user-registration/
│   │   ├── plan.md                # 此檔案
│   │   ├── data-model.md
│   │   ├── contracts/
│   │   │   ├── user-api.contract.md
│   │   │   ├── user-model.contract.md
│   │   │   └── email.contract.md
│   │   └── quickstart.md
│   ├── API.md                     # API 文件
│   └── ARCHITECTURE.md            # 架構文件
│
├── docker-compose.yml             # 本地開發環境
├── .gitignore
├── README.md
└── package.json                   # 根 package.json (workspace)
```

**結構決策**:

- **Monorepo 結構**（單一儲存庫）：便於共享類型定義和協調部署
- **前後端分離**：清晰的職責邊界，前端可獨立部署
- **共享 TypeScript 類型**：減少類型不同步的風險
- **測試分層**：單元測試 (快速) + 集成測試 (完整) + E2E 測試 (使用者流程)---

## 開發階段

### 第 0 階段：研究與準備 (1-2 天)

**交付物**:

- `research.md` - 技術決策、依賴選擇說明
- 環境設定指南
- 資料庫遷移計劃

**工作項**:

- [ ] 確認 PostgreSQL、bcrypt 選擇
- [ ] 評估電郵服務（nodemailer vs SendGrid）
- [ ] 驗證 React + Playwright 集成方案
- [ ] 定義共享類型結構

### 第 1 階段：設計 (2-3 天)

**交付物**:

- `data-model.md` - 資料庫架構、ER 圖
- `contracts/` - API、模型、服務契約
- `quickstart.md` - 開發環境快速開始

**工作項**:

- [ ] 設計資料庫表結構（User、EmailVerificationToken）
- [ ] 定義 REST API 契約（/api/auth/register、/api/auth/verify-email）
- [ ] 設計 React 組件結構
- [ ] 定義錯誤回應格式（中文訊息）
- [ ] 計劃 Playwright 測試場景

### 第 2 階段：實現 (5-7 天)

**優先順序**:

#### 優先級 1 - 核心後端 (2 天)

```text
◇ 建立 Express 應用、TypeScript 設定
◇ 實現 User 模型 + 資料庫遷移
◇ 實現 PasswordService (bcrypt)
◇ 實現 TokenService (驗證權杖)
◇ 實現 RegistrationService
◇ 建立 POST /api/auth/register 端點
◇ 建立 POST /api/auth/verify-email 端點
◇ 實現全局錯誤處理
◇ 實現輸入驗證
```

#### 優先級 2 - 電郵與安全 (1 天)

```text
◇ 實現 EmailService (nodemailer)
◇ 實現速率限制中間件
◇ 實現 AuditService
◇ 設定環境變數管理
```

#### 優先級 3 - 前端 (2 天)

```text
◇ 建立 React 專案、TypeScript 設定
◇ 實現 RegistrationForm 組件
◇ 實現表單驗證邏輯
◇ 實現 PasswordStrengthMeter 組件
◇ 實現 API 客户端服務
◇ 實現 EmailVerificationPage
◇ 套用 Tailwind CSS 樣式
◇ 測試整個使用者流程
```

#### 優先級 4 - 測試 (1-2 天)

```text
◇ 單元測試 - PasswordService
◇ 單元測試 - TokenService
◇ 集成測試 - 完整註冊流程
◇ E2E 測試 - Playwright 腳本
  ◇ 成功註冊場景
  ◇ 郵件驗證場景
  ◇ 邊界情況測試
  ◇ 錯誤訊息驗證
```

### 第 3 階段：最佳化與發佈 (1-2 天)

**工作項**:

- [ ] 性能測試（密碼驗證 < 100ms）
- [ ] 安全審計（密碼不應出現在日誌）
- [ ] 文件完善（API 文件、開發指南）
- [ ] 準備發佈檢查清單

---

## 關鍵技術決策

### 後端框架選擇

- **Express.js**：輕量級、成熟、生態豐富
- 替代方案已排除：Fastify (過度最佳化)、Nest.js (過度複雜)

### 密碼加密

- **bcrypt**：業界標準、salt round ≥ 10、防鹽漬攻擊

### 驗證權杖

- **方式**：安全隨機字串 (256 位) + 資料庫儲存
- **替代方案已排除**：JWT (無法撤銷)、加密 (複雜度高)

### 電郵寄送

- **初期**：nodemailer (SMTP)
- **後期可升級**：SendGrid、Mailgun (生產環保)

### 前端框架選擇

- **React.js**：生態成熟、組件化、開發體驗好
- **React Hook Form**：輕量級表單管理

### 測試策略

- **E2E**：Playwright (跨瀏覽器、穩定、可視化)
- **單元測試**：Jest (TypeScript 原生支持)
- **集成測試**：Supertest (API 測試)

---

## 複雜度追蹤

*僅當憲章檢查有違規時填寫，必須正當理由*

無違規項目。此設計遵循所有核心原則。

---

## 依賴項與後繼步驟

**前置依賴**:
- PostgreSQL 環境配置
- Node.js 18.x+ 安裝
- 電郵服務帳户（SMTP 或第三方）

**後繼步驟**:
- 實施登入服務 (基於此用戶模型)
- 實施密碼重置流程
- 整合 OAuth 2.0 (Google、GitHub)
- 多因子認證 (MFA)

---

## 參考資源

**憲章**: `/speckit.constitution` - 專案核心原則
**規格**: `/user-registration-spec.md` - 詳細功能需求
**範本**: `.specify/templates/` - Speckit 模板

---

**版本**: 1.0 | **建立**: 2025-10-18 | **狀態**: 就緒
