---
name: login-page-design
description: Complete login page functionality and implementation design
status: draft
version: 1.0
created: 2025-01-01T00:00:00Z
---

# 登录页面设计方案

## 1. 概述

本文档提供登录页面的完整设计方案，包含功能拆分、异常场景处理、技术实现建议和架构设计。

**核心假设：**
- 前后端采用 RESTful API 通信
- 登录页面包含"记住我"功能
- 提供验证码获取和校验接口

---

## 2. 功能点完整拆分

### 2.1 前端页面交互层

#### 2.1.1 表单输入管理
- **用户名输入框**
  - 输入状态管理（聚焦/失焦/有内容/空值）
  - 实时字符长度限制（如 1-20 字符）
  - 输入防抖（debounce）处理，防止频繁状态变化
  - 特殊字符过滤或提示
  - 清空按钮显示/隐藏逻辑

- **密码输入框**
  - 密码显隐切换功能
  - 密码长度限制（如 6-50 字符）
  - 实时强度指示（可选）
  - 粘贴行为处理
  - 大写锁定提示（针对物理键盘）

- **验证码输入框**
  - 验证码长度限制（通常 4-6 位数字）
  - 仅允许数字输入
  - 自动焦点管理（数字输完后可自动提交或焦点移动）
  - 复制/粘贴内容自动清理

- **记住我复选框**
  - 复选框选中状态管理
  - 关联文本点击联动
  - 配合输入框的预填充交互

#### 2.1.2 验证码获取交互
- **验证码图片显示**
  - 验证码图片加载状态（未加载/加载中/加载成功/加载失败）
  - 图片清晰度适配（高 DPI 屏幕支持）
  - 容错机制（验证码过期、服务故障）

- **刷新验证码**
  - 刷新按钮点击防抖（防止频繁刷新）
  - 刷新频率限制提示（如 3 秒内不可刷新）
  - 加载动画显示
  - 刷新计数器（可选）

- **验证码有效期管理**
  - 验证码过期倒计时显示（可选）
  - 验证码自动失效处理
  - 用户主动刷新后重置计时

#### 2.1.3 表单提交交互
- **提交按钮状态管理**
  - 正常状态：可点击
  - 禁用状态：表单不完整/提交中/频繁提交
  - 加载状态：显示加载指示器、禁用用户交互
  - 成功状态：反馈提示（可选，之后跳转）
  - 错误状态：显示错误信息（可选）

- **表单完整性验证**
  - 用户名非空检查
  - 密码非空检查
  - 验证码非空检查
  - 所有字段校验通过后启用提交按钮
  - 实时检查（每个字段变化时更新按钮状态）

- **提交防抖**
  - 防止重复提交（同一表单数据连续提交）
  - 提交中状态下禁用重复点击
  - 服务器响应超时后恢复按钮状态

#### 2.1.4 页面级交互
- **页面加载初始化**
  - 获取新的验证码
  - 检查记住我信息（从本地存储）
  - 预填充用户名（如果有记住我）
  - 焦点管理（首次加载时焦点在用户名字段）

- **键盘快捷操作**
  - Enter 键提交表单（任意字段按 Enter 都可提交）
  - Tab 键在字段间导航
  - Escape 键清空表单（可选）

- **页面切换与销毁**
  - 页面离开时的状态保存（暂未完成的输入）
  - 页面销毁时清理定时器/监听器

---

### 2.2 状态管理层

#### 2.2.1 表单数据状态
```
FormState = {
  username: string        // 用户输入的用户名
  password: string        // 用户输入的密码
  captcha: string         // 用户输入的验证码
  rememberMe: boolean     // 记住我复选框状态
}
```

#### 2.2.2 验证码状态
```
CaptchaState = {
  image: string          // 验证码图片 Base64 或 URL
  id: string             // 验证码 ID（服务器返回，用于校验）
  isLoading: boolean     // 验证码加载中状态
  error: string | null   // 验证码获取错误信息
  lastRefreshTime: number // 最后刷新时间戳
  expiresAt: number      // 验证码过期时间戳（可选）
}
```

#### 2.2.3 提交状态
```
SubmitState = {
  isLoading: boolean     // 提交中状态
  error: string | null   // 提交错误信息
  success: boolean       // 提交成功标志
}
```

#### 2.2.4 表单验证状态
```
ValidationState = {
  username: {
    isValid: boolean
    errorMsg: string | null
  }
  password: {
    isValid: boolean
    errorMsg: string | null
  }
  captcha: {
    isValid: boolean
    errorMsg: string | null
  }
  isFormValid: boolean   // 综合状态：所有字段都有效
}
```

#### 2.2.5 UI 交互状态
```
UIState = {
  passwordVisible: boolean           // 密码可见状态
  isRefreshCooldown: boolean        // 验证码刷新冷却中
  refreshCooldownRemain: number     // 冷却剩余时间（毫秒）
  submitButtonEnabled: boolean      // 提交按钮是否可用
}
```

---

### 2.3 数据流与异步处理层

#### 2.3.1 获取验证码流程
```
用户打开页面 / 点击刷新
    ↓
[UI 更新] CaptchaState.isLoading = true
    ↓
[网络请求] GET /api/captcha
    ↓
┌─── 成功响应 ───────────────────────┐
│ [UI 更新]                          │
│ - CaptchaState.image = response    │
│ - CaptchaState.id = response.id    │
│ - CaptchaState.error = null        │
│ - CaptchaState.isLoading = false   │
│ - UIState.isRefreshCooldown = true │
│ - 启动冷却计时器                    │
└────────────────────────────────────┘

┌─── 失败响应 ───────────────────────┐
│ [UI 更新]                          │
│ - CaptchaState.error = 错误信息    │
│ - CaptchaState.isLoading = false   │
│ - 显示重试提示                      │
└────────────────────────────────────┘

┌─── 请求超时 ───────────────────────┐
│ [UI 更新]                          │
│ - CaptchaState.error = "超时"      │
│ - CaptchaState.isLoading = false   │
│ - 提供重试选项                      │
└────────────────────────────────────┘
```

#### 2.3.2 登录请求流程
```
用户填写表单 + 点击登录
    ↓
[前端验证] 检查表单完整性
    ├─ 不完整 → 显示具体错误提示，不发送请求
    └─ 完整 → 继续
    ↓
[UI 更新] SubmitState.isLoading = true
[UI 更新] 禁用提交按钮和表单输入
    ↓
[数据处理] 
- 清理输入数据（trim 空白)
- 密码加密（可选的客户端 hash）
    ↓
[网络请求] POST /api/login
{
  "username": "...",
  "password": "...",
  "captchaId": "...",
  "captchaValue": "...",
  "rememberMe": boolean
}
    ↓
┌─── 成功响应 ────────────────────────┐
│ [数据处理]                         │
│ - 保存 token 到本地存储            │
│ - 处理"记住我"功能                  │
│ - 清理敏感数据（密码/验证码）      │
│ [UI 更新]                         │
│ - SubmitState.success = true       │
│ - 显示成功提示（可选）              │
│ - 跳转到首页（延迟 1-2 秒）        │
└────────────────────────────────────┘

┌─── 认证失败 ────────────────────────┐
│ [UI 更新]                         │
│ - SubmitState.error = "用户名或    │
│   密码错误" / "验证码错误"         │
│ - SubmitState.isLoading = false    │
│ - 启用表单输入                      │
│ - 清空验证码输入框                  │
│ - 自动刷新验证码                    │
│ - 清空密码输入框（安全考虑）       │
└────────────────────────────────────┘

┌─── 网络错误 ────────────────────────┐
│ [UI 更新]                         │
│ - SubmitState.error = 错误信息     │
│ - SubmitState.isLoading = false    │
│ - 启用表单输入                      │
│ - 提供重试选项                      │
└────────────────────────────────────┘

┌─── 请求超时 ────────────────────────┐
│ [UI 更新]                         │
│ - SubmitState.error = "请求超时"   │
│ - SubmitState.isLoading = false    │
│ - 启用表单输入                      │
│ - 提供重试或返回选项               │
└────────────────────────────────────┘
```

#### 2.3.3 记住我功能流程
```
初始化页面
    ↓
检查本地存储中的记住我信息
    ├─ 找到有效记录
    │  ├─ 从本地存储读取用户名
    │  ├─ FormState.username = 存储的用户名
    │  ├─ UIState.rememberMe = true
    │  └─ 焦点定位到密码字段
    │
    └─ 未找到或已过期
       └─ 焦点定位到用户名字段

用户勾选"记住我"并成功登录
    ↓
[数据处理]
- 从 FormState.username 获取用户名
- 设置过期时间（如 30 天）
    ↓
[本地存储] localStorage.setItem('rememberedUsername', {
  username: string
  expiresAt: timestamp
})
    ↓
[清理] 下次初始化时检查过期时间，清理过期数据

用户未勾选"记住我"但之前勾选过
    ↓
[本地存储] 清空记忆的用户名数据
```

---

### 2.4 存储层

#### 2.4.1 本地存储（LocalStorage）
```javascript
// 记住我功能
localStorage.setItem('app:rememberedUsername', JSON.stringify({
  username: string
  expiresAt: number
}))

// Token 存储（登录成功后）
localStorage.setItem('app:token', string)
localStorage.setItem('app:tokenExpiresAt', number)

// 可选：保存登录时间和会话信息
localStorage.setItem('app:loginSession', JSON.stringify({
  username: string
  loginAt: number
  expiresAt: number
}))
```

#### 2.4.2 会话存储（SessionStorage）
```javascript
// 临时数据，页面刷新后清除
sessionStorage.setItem('app:captchaId', string)
sessionStorage.setItem('app:formDraft', JSON.stringify({
  username: string
  // 不存储密码和验证码
}))
```

#### 2.4.3 Cookie（可选）
```
Set-Cookie: token=xxxxx; HttpOnly; Secure; SameSite=Strict; Max-Age=2592000
Set-Cookie: username=xxxxx; SameSite=Strict; Max-Age=2592000 (如果记住我)
```

**说明**：
- `HttpOnly` 防止 XSS 攻击访问 token
- `Secure` 仅在 HTTPS 下发送
- `SameSite` 防止 CSRF 攻击

---

### 2.5 用户交互细节

#### 2.5.1 输入框交互
- **用户名输入框**
  - 字符限制：1-20 个字符
  - 允许的字符：字母、数字、下划线、中文
  - 实时反馈：字数提示（如"3/20"）
  - 清空按钮：输入内容后显示，点击清空并焦点保持

- **密码输入框**
  - 字符限制：6-50 个字符
  - 显隐切换：点击眼睛图标切换密码显隐
  - 密码强度提示（可选）：实时显示强度等级
  - 粘贴行为：允许粘贴，但粘贴超长内容时截断

- **验证码输入框**
  - 仅允许数字输入（自动过滤非数字字符）
  - 长度限制：4 位数字（或根据服务器配置）
  - 自动提交（可选）：输入完整后自动验证，或需要用户确认

#### 2.5.2 验证码交互
- **验证码图片**
  - 点击可刷新验证码
  - 悬停显示"点击刷新"提示
  - 加载中显示 loading 指示器

- **刷新限制**
  - 连续刷新防抖：3 秒内不可再次刷新
  - 刷新按钮在冷却中显示禁用状态
  - 显示剩余冷却时间（如"请等待 2 秒后重试"）

#### 2.5.3 记住我交互
- **复选框**
  - 点击复选框切换状态
  - 点击"记住我"文本也可切换
  - 已选中时显示勾选图标

- **预填充**
  - 加载页面时检查记忆的用户名
  - 如果存在，自动填充用户名字段
  - 焦点自动跳到密码字段
  - 清晰提示"已记忆此用户"（可选）

#### 2.5.4 键盘支持
- **Tab 导航**
  - 用户名 → 密码 → 验证码 → 记住我 → 登录按钮 → 用户名

- **Enter 键提交**
  - 从任何输入字段按 Enter 均可提交
  - 如果表单不完整，显示相应的验证错误

- **Escape 键**（可选）
  - 关闭错误提示
  - 或清空表单数据

---

## 3. 异常场景完整设计

### 3.1 网络层异常

#### 3.1.1 网络连接失败
**场景**: 用户网络完全断开或服务器不可达

**触发条件**:
- 调用 API 时无网络连接
- DNS 解析失败
- 服务器无响应

**处理方案**:
```javascript
// 前端代码伪示意
try {
  const response = await fetch('/api/captcha', {
    timeout: 10000  // 10 秒超时
  })
} catch (error) {
  if (error instanceof NetworkError) {
    showError('网络连接失败，请检查网络状态')
    enableFormInput()
    showRetryButton()
  }
}
```

**用户界面反馈**:
- 显示清晰的错误提示："网络连接失败，请检查你的网络设置"
- 禁用表单输入，显示"重试"按钮
- 可选：显示离线指示器

**恢复策略**:
- 提供"重试"按钮
- 自动重试（指数退避，如 1s、2s、4s）
- 用户手动刷新页面

---

#### 3.1.2 请求超时
**场景**: 请求发送成功但长时间未收到响应

**触发条件**:
- 网络延迟严重（>15 秒）
- 服务器处理缓慢
- 中间路由器阻止连接

**处理方案**:
```javascript
const timeoutPromise = new Promise((_, reject) =>
  setTimeout(() => reject(new TimeoutError()), 15000)
)

const response = await Promise.race([
  fetch(url),
  timeoutPromise
]).catch(error => {
  if (error instanceof TimeoutError) {
    // 处理超时
  }
})
```

**用户界面反馈**:
- 显示超时提示："请求超时，请稍后重试"
- 加载指示器停止旋转
- 显示"重试"按钮

**恢复策略**:
- 允许用户手动重试
- 可选：自动重试一次
- 清理未完成的请求（abort）

---

#### 3.1.3 服务器错误（5xx）
**场景**: 服务器返回 500、502、503 等错误

**触发条件**:
- 后端服务崩溃
- 数据库连接故障
- 负载均衡器问题

**处理方案**:
```javascript
if (response.status >= 500) {
  showError('服务器暂时不可用，请稍后重试')
  logErrorToMonitoring({
    status: response.status,
    url: response.url,
    timestamp: new Date()
  })
}
```

**用户界面反馈**:
- 显示通用错误提示："服务器暂时不可用"
- 建议用户稍后重试
- 不泄露具体技术细节

**恢复策略**:
- 自动重试（可选）
- 显示重试按钮
- 提供反馈通道（如"报告问题"）

---

#### 3.1.4 请求被中断（Abort）
**场景**: 用户切换页面、关闭标签页或手动停止请求

**触发条件**:
- 用户快速点击返回/离开页面
- 浏览器停止页面加载
- 用户手动点击"取消"按钮

**处理方案**:
```javascript
const controller = new AbortController()

const submitButton = document.querySelector('button[type=submit]')
submitButton.addEventListener('click', () => {
  // 设置自动取消超时
  setTimeout(() => controller.abort(), 30000)
})

// 页面离开时
window.addEventListener('beforeunload', () => {
  controller.abort()
  clearAllTimers()
})
```

**用户界面反馈**:
- 静默处理（不显示错误提示）
- 清理 loading 状态
- 恢复表单交互

**恢复策略**:
- 无需恢复（用户主动中断）
- 清理定时器和监听器

---

### 3.2 应用层异常

#### 3.2.1 验证码获取失败
**场景**: 验证码接口返回错误或无效响应

**触发条件**:
- 服务端生成验证码失败
- 数据库存储验证码失败
- 响应格式错误

**处理方案**:
```javascript
async function fetchCaptcha() {
  try {
    const response = await fetch('/api/captcha')
    const data = await response.json()
    
    if (!data.image || !data.id) {
      throw new Error('Invalid captcha response')
    }
    
    return data
  } catch (error) {
    captchaState.error = '验证码加载失败'
    captchaState.isLoading = false
  }
}
```

**用户界面反馈**:
- 验证码区域显示错误图标或占位图
- 显示提示："验证码加载失败，请刷新重试"
- 提供"重新加载"按钮

**恢复策略**:
- 点击"重新加载"重新获取验证码
- 自动重试（指数退避）
- 若多次失败，提示"请稍后重试"

---

#### 3.2.2 验证码过期
**场景**: 用户长时间未提交，验证码已过期

**触发条件**:
- 验证码有效期通常 5-10 分钟
- 用户接近过期时间才提交

**处理方案**:
```javascript
// 服务端返回 HTTP 400 Bad Request
{
  "error": "CAPTCHA_EXPIRED",
  "message": "验证码已过期"
}

// 前端处理
if (error.code === 'CAPTCHA_EXPIRED') {
  refreshCaptcha()  // 自动刷新
  showError('验证码已过期，已自动刷新，请重新输入')
  clearCaptchaInput()
}
```

**用户界面反馈**:
- 验证码框显示过期提示
- 自动刷新新的验证码
- 清空验证码输入框
- 显示提示："验证码已过期，请重新输入新的验证码"

**恢复策略**:
- 自动刷新验证码
- 清空验证码输入框
- 焦点移回验证码输入字段

---

#### 3.2.3 用户不存在
**场景**: 输入的用户名在系统中不存在

**触发条件**:
- 服务端查询数据库未找到用户
- 用户输入错误的用户名

**处理方案**:
```javascript
// 服务端返回 HTTP 401 Unauthorized
{
  "error": "INVALID_CREDENTIALS",
  "message": "用户名或密码错误"
}

// 前端处理
if (response.status === 401) {
  showError('用户名或密码错误')
  clearPasswordInput()
  clearCaptchaInput()
  refreshCaptcha()
}
```

**用户界面反馈**:
- 显示通用错误："用户名或密码错误"
- 不提示"用户不存在"（安全考虑，防止用户枚举）

**恢复策略**:
- 清空密码和验证码字段
- 自动刷新验证码
- 焦点回到用户名或密码字段
- 提供"注册"链接（如果支持）

---

#### 3.2.4 密码错误
**场景**: 用户输入的密码不匹配

**触发条件**:
- 密码加密后与数据库存储的不匹配
- 用户多次尝试登录

**处理方案**:
```javascript
// 同上，服务端返回 401
// 同时可以计数失败尝试
if (failureCount >= 5) {
  // 触发账户锁定或图形验证码升级
  showError('登录失败次数过多，账户已锁定 10 分钟')
  lockForm(600000)  // 锁定 10 分钟
}
```

**用户界面反馈**:
- 显示错误："用户名或密码错误"
- 若失败次数过多，显示账户锁定提示

**恢复策略**:
- 清空敏感字段（密码、验证码）
- 自动刷新验证码
- 若账户锁定，显示"X 分钟后可重试"提示

---

#### 3.2.5 验证码错误
**场景**: 用户输入的验证码与后端记录不匹配

**触发条件**:
- 用户输入错误的数字
- 验证码已被使用过
- 验证码大小写不匹配（如果适用）

**处理方案**:
```javascript
// 服务端返回 HTTP 400 Bad Request
{
  "error": "INVALID_CAPTCHA",
  "message": "验证码错误"
}

// 前端处理
if (error.code === 'INVALID_CAPTCHA') {
  clearCaptchaInput()
  refreshCaptcha()
  showError('验证码错误，已刷新，请重新输入')
  focusCaptchaInput()
}
```

**用户界面反馈**:
- 显示错误提示："验证码错误"
- 自动清空验证码输入框
- 自动刷新验证码
- 焦点移回验证码输入字段

**恢复策略**:
- 自动刷新验证码
- 保留用户名和密码（让用户快速重试）
- 焦点快速跳回验证码字段

---

#### 3.2.6 账户被禁用或已过期
**场景**: 用户账户被管理员禁用或订阅已过期

**触发条件**:
- 账户状态为"禁用"
- 免费试用期已过期且未付费
- 账户违反条款被冻结

**处理方案**:
```javascript
// 服务端返回 HTTP 403 Forbidden
{
  "error": "ACCOUNT_DISABLED",
  "message": "账户已被禁用，请联系管理员",
  "contactEmail": "support@example.com"
}

// 前端处理
if (response.status === 403) {
  showError(error.message)
  disableForm()
  showContactOption(error.contactEmail)
}
```

**用户界面反馈**:
- 显示具体错误信息（已禁用/已过期等）
- 禁用表单所有输入
- 提供联系支持的方式

**恢复策略**:
- 无自动恢复
- 显示联系方式或帮助文档链接
- 可选：显示"申请重新激活"按钮

---

### 3.3 业务逻辑异常

#### 3.3.1 频繁登录尝试（暴力破解防护）
**场景**: 检测到多次失败的登录尝试

**触发条件**:
- 同一用户 10 分钟内失败 5 次
- 同一 IP 短时间内多个用户名尝试

**处理方案**:
```javascript
// 后端实现
loginAttempts.increment(username)
if (loginAttempts.get(username) > 5) {
  lockoutUntil = now + 10 * 60 * 1000  // 10 分钟
  return HTTP 429 Too Many Requests
}

// 前端处理
if (response.status === 429) {
  lockoutTime = JSON.parse(response.body).lockoutUntil
  remainingMinutes = Math.ceil((lockoutTime - now) / 60000)
  showError(`登录尝试过多，请在 ${remainingMinutes} 分钟后重试`)
  lockForm(lockoutTime - now)
}
```

**用户界面反馈**:
- 显示错误："登录尝试次数过多，请在 X 分钟后重试"
- 表单完全禁用（所有输入不可用）
- 显示倒计时或重试按钮

**恢复策略**:
- 等待锁定期结束
- 可选：显示"忘记密码"链接帮助用户

---

#### 3.3.2 并发登录冲突
**场景**: 用户快速提交多个登录请求

**触发条件**:
- 用户快速双击提交按钮
- 网络延迟导致用户重复提交

**处理方案**:
```javascript
// 前端防抖
let isSubmitting = false

form.addEventListener('submit', async (e) => {
  e.preventDefault()
  
  if (isSubmitting) return  // 防止重复提交
  
  isSubmitting = true
  submitButton.disabled = true
  
  try {
    await login()
  } finally {
    isSubmitting = false
    submitButton.disabled = false
  }
})

// 或使用请求去重
const requestMap = new Map()
const key = `${username}-${captchaId}`
if (requestMap.has(key)) {
  return requestMap.get(key)  // 返回已有的请求 Promise
}
```

**用户界面反馈**:
- 提交按钮在提交中显示禁用状态
- 显示加载指示器
- 防止用户再次点击

**恢复策略**:
- 自动处理，无需用户操作
- 只处理第一个请求

---

#### 3.3.3 记住我信息过期或损坏
**场景**: 本地存储的记住我信息无效或过期

**触发条件**:
- 本地存储数据损坏
- 记忆的用户名已被删除
- 本地数据格式不兼容

**处理方案**:
```javascript
try {
  const stored = localStorage.getItem('app:rememberedUsername')
  const parsed = JSON.parse(stored)
  
  if (!parsed.username || !parsed.expiresAt) {
    throw new Error('Invalid format')
  }
  
  if (parsed.expiresAt < Date.now()) {
    localStorage.removeItem('app:rememberedUsername')
    return null
  }
  
  return parsed.username
} catch (error) {
  // 清理损坏的数据
  localStorage.removeItem('app:rememberedUsername')
  return null
}
```

**用户界面反馈**:
- 静默处理（不显示错误提示）
- 清空预填充的用户名
- 焦点定位到用户名字段

**恢复策略**:
- 自动删除损坏数据
- 用户重新输入并勾选"记住我"

---

### 3.4 安全相关异常

#### 3.4.1 XSS 攻击防护
**场景**: 用户输入包含恶意脚本

**触发条件**:
- 用户输入 HTML/JavaScript 代码
- 第三方库注入恶意内容

**处理方案**:
```javascript
// 输入过滤
function sanitizeInput(input) {
  // 移除所有 HTML 标签
  return input.replace(/<[^>]*>/g, '')
}

// 输出编码
function escapeHTML(text) {
  const map = {
    '&': '&amp;',
    '<': '&lt;',
    '>': '&gt;',
    '"': '&quot;',
    "'": '&#39;'
  }
  return text.replace(/[&<>"']/g, c => map[c])
}

// 在提交前清理
const cleanedUsername = sanitizeInput(username.value)
```

**用户界面反馈**:
- 静默清理输入内容
- 不显示错误信息（避免惊吓用户）

**恢复策略**:
- 自动清理
- 用户可重新输入

---

#### 3.4.2 CSRF 攻击防护
**场景**: 来自第三方网站的伪造请求

**处理方案**:
```javascript
// 前端生成或读取 CSRF Token
const token = document.querySelector('meta[name="csrf-token"]').content

fetch('/api/login', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'X-CSRF-Token': token  // 添加 CSRF Token
  },
  body: JSON.stringify(loginData)
})

// 后端验证 CSRF Token
app.post('/api/login', (req, res) => {
  if (req.headers['x-csrf-token'] !== req.session.csrfToken) {
    return res.status(403).send('CSRF token invalid')
  }
  // 处理登录
})
```

**用户界面反馈**:
- 无需特殊处理（由后端验证）

**恢复策略**:
- 无需恢复

---

#### 3.4.3 SQL 注入防护（后端）
**场景**: 用户输入包含 SQL 语句

**处理方案**:
```javascript
// 后端使用参数化查询
const query = 'SELECT * FROM users WHERE username = ?'
const result = await db.query(query, [username])

// 不要这样做
const unsafeQuery = `SELECT * FROM users WHERE username = '${username}'`
```

**用户界面反馈**:
- 无需特殊处理（由后端验证）

---

### 3.5 边界异常

#### 3.5.1 表单字段为空
**场景**: 用户尝试提交空表单

**处理方案**:
```javascript
function validateForm() {
  const errors = {}
  
  if (!formState.username.trim()) {
    errors.username = '请输入用户名'
  }
  
  if (!formState.password.trim()) {
    errors.password = '请输入密码'
  }
  
  if (!formState.captcha.trim()) {
    errors.captcha = '请输入验证码'
  }
  
  return errors
}

// 提交前检查
if (!isFormValid()) {
  showValidationErrors()
  return
}
```

**用户界面反馈**:
- 在对应字段下显示错误提示
- 突出显示空字段（红色边框）
- 不发送 API 请求

---

#### 3.5.2 输入超长
**场景**: 用户粘贴超长内容

**处理方案**:
```javascript
// 限制输入长度
usernameInput.addEventListener('input', (e) => {
  const value = e.target.value
  if (value.length > 20) {
    e.target.value = value.slice(0, 20)
    showWarning('用户名最多 20 个字符')
  }
})

// 或者服务端验证
if (username.length > 20) {
  return res.status(400).json({
    error: 'USERNAME_TOO_LONG'
  })
}
```

**用户界面反馈**:
- 自动截断多余字符
- 显示字符计数（如"20/20"）
- 可选：显示警告提示

---

#### 3.5.3 特殊字符输入
**场景**: 用户输入数字、特殊符号或非 ASCII 字符

**处理方案**:
```javascript
// 仅允许特定字符
usernameInput.addEventListener('input', (e) => {
  const value = e.target.value
  const cleaned = value.replace(/[^\w\u4e00-\u9fa5]/g, '')
  if (cleaned !== value) {
    e.target.value = cleaned
  }
})

// 或服务端验证
const usernameRegex = /^[\w\u4e00-\u9fa5]{1,20}$/
if (!usernameRegex.test(username)) {
  return res.status(400).json({
    error: 'INVALID_USERNAME_FORMAT'
  })
}
```

**用户界面反馈**:
- 自动过滤不允许的字符
- 显示错误提示（可选）
- 显示可接受字符类型的提示

---

#### 3.5.4 国际化/多语言
**场景**: 用户输入的用户名包含中文、其他语言等

**处理方案**:
```javascript
// Unicode 处理
const username = '用户名'
const encoded = encodeURIComponent(username)

// 或使用 UTF-8 编码
const encoded = new TextEncoder().encode(username)

// 后端支持 UTF-8
POST /api/login HTTP/1.1
Content-Type: application/json; charset=utf-8

{"username": "用户名"}
```

**用户界面反馈**:
- 正常支持，无特殊处理

---

## 4. 技术实现方案

### 4.1 架构设计图

```
┌─────────────────────────────────────────────────────────────┐
│                        User Browser                         │
├─────────────────────────────────────────────────────────────┤
│                    Login Page (Vue 3)                       │
├─────────────────────────────────────────────────────────────┤
│  ┌─ UI 层 ────────────────────────────────────────────────┐ │
│  │ · 表单输入组件（用户名、密码、验证码）                  │ │
│  │ · 验证码图片显示                                        │ │
│  │ · 错误/成功提示                                        │ │
│  │ · 加载指示器                                           │ │
│  └─────────────────────────────────────────────────────────┘ │
│                           ↑↓                               │
│  ┌─ 状态管理层 (Reactive State) ─────────────────────────┐ │
│  │ · FormState: 表单数据                                  │ │
│  │ · CaptchaState: 验证码状态                             │ │
│  │ · SubmitState: 提交状态                               │ │
│  │ · ValidationState: 验证状态                            │ │
│  │ · UIState: UI 交互状态                                │ │
│  └─────────────────────────────────────────────────────────┘ │
│                           ↑↓                               │
│  ┌─ 业务逻辑层 (Composable) ─────────────────────────────┐ │
│  │ · useLogin(): 登录逻辑                                │ │
│  │ · useCaptcha(): 验证码逻辑                            │ │
│  │ · useValidation(): 表单验证                           │ │
│  │ · useRememberMe(): 记住我逻辑                         │ │
│  └─────────────────────────────────────────────────────────┘ │
│                           ↑↓                               │
│  ┌─ 网络请求层 (Axios/Fetch) ────────────────────────────┐ │
│  │ · POST /api/login                                     │ │
│  │ · GET /api/captcha                                    │ │
│  │ · 错误处理、重试、超时                                │ │
│  └─────────────────────────────────────────────────────────┘ │
│                           ↑↓                               │
│  ┌─ 存储层 (LocalStorage/SessionStorage) ────────────────┐ │
│  │ · 记住我信息                                          │ │
│  │ · Token 存储                                          │ │
│  │ · 会话数据                                            │ │
│  └─────────────────────────────────────────────────────────┘ │
│                           ↑↓                               │
└─────────────────────────────────────────────────────────────┘
                           ↓↓↓
┌─────────────────────────────────────────────────────────────┐
│                    Backend API Server                      │
├─────────────────────────────────────────────────────────────┤
│  ┌─ 认证服务 ──────────────────────────────────────────────┐ │
│  │ POST /api/login        - 登录                          │ │
│  │ GET /api/captcha       - 获取验证码                    │ │
│  │ POST /api/refresh      - 刷新 Token                    │ │
│  │ POST /api/logout       - 登出                          │ │
│  └─────────────────────────────────────────────────────────┘ │
│  ┌─ 业务逻辑 ──────────────────────────────────────────────┐ │
│  │ · 用户身份验证                                         │ │
│  │ · 验证码生成和校验                                     │ │
│  │ · 账户状态检查                                         │ │
│  │ · 速率限制（防暴力破解）                               │ │
│  └─────────────────────────────────────────────────────────┘ │
│  ┌─ 数据访问层 ────────────────────────────────────────────┐ │
│  │ · 用户表查询                                           │ │
│  │ · 验证码表操作                                         │ │
│  │ · 登录日志记录                                         │ │
│  └─────────────────────────────────────────────────────────┘ │
│                           ↑↓                               │
└─────────────────────────────────────────────────────────────┘
                           ↓↓↓
┌─────────────────────────────────────────────────────────────┐
│                      Database                              │
├─────────────────────────────────────────────────────────────┤
│  · users 表                                                 │
│  · captcha 表                                               │
│  · login_logs 表                                            │
└─────────────────────────────────────────────────────────────┘
```

---

### 4.2 核心业务逻辑流程图

```
┌─ 用户打开登录页面 ────────────────┐
│                                   │
└─→ 初始化                          │
    ├─ 获取 CSRF Token             │
    ├─ 获取新验证码                 │
    └─ 检查记住我信息               │
        └─→ 有效 → 预填充用户名      │
            └─→ 焦点到密码字段       │
                                   │
┌─ 用户填写表单 ────────────────────┤
│                                   │
└─→ 实时验证                        │
    ├─ 监听 input 事件              │
    ├─ 更新 FormState              │
    ├─ 检查表单完整性               │
    └─→ 启用/禁用提交按钮           │
                                   │
┌─ 用户点击登录 ────────────────────┤
│                                   │
└─→ 表单前端验证                    │
    ├─ 检查所有字段非空             │
    ├─ 检查字段长度/格式            │
    └─→ 不通过 → 显示错误提示       │
        └─→ 通过 → 继续             │
                                   │
┌─ 发送登录请求 ────────────────────┤
│                                   │
└─→ 提交数据                        │
    ├─ 禁用表单输入                 │
    ├─ 显示加载状态                 │
    └─→ 发送 POST /api/login       │
                                   │
┌─ 后端处理 ────────────────────────┤
│                                   │
└─→ 验证逻辑（服务端）              │
    ├─ 校验 CSRF Token             │
    ├─ 检查用户是否存在             │
    ├─ 校验密码                     │
    ├─ 校验验证码                   │
    ├─ 检查账户状态                 │
    └─→ 检查频率限制                │
                                   │
┌─ 响应处理 ────────────────────────┤
│                                   │
└─→ 成功 (HTTP 200)                │
    ├─ 保存 Token                   │
    ├─ 处理记住我                   │
    ├─ 清理敏感数据                 │
    └─→ 跳转到首页                  │
                                   │
    或 → 认证失败 (HTTP 401)        │
    ├─ 显示错误:"用户名/密码错误"   │
    ├─ 清空密码和验证码             │
    ├─ 刷新验证码                   │
    └─→ 启用表单输入                │
                                   │
    或 → 验证码错误                 │
    ├─ 显示错误:"验证码错误"        │
    ├─ 清空验证码输入               │
    ├─ 自动刷新验证码               │
    └─→ 焦点回验证码字段           │
                                   │
    或 → 账户锁定 (HTTP 429)        │
    ├─ 显示错误和锁定提示           │
    ├─ 禁用表单                     │
    └─→ 显示倒计时                 │
                                   │
    或 → 服务器错误 (HTTP 5xx)     │
    ├─ 显示通用错误提示             │
    ├─ 启用表单输入                 │
    └─→ 提供重试选项                │
                                   │
    或 → 网络错误                   │
    ├─ 显示"网络连接失败"          │
    ├─ 启用表单输入                 │
    └─→ 提供重试选项                │
```

---

### 4.3 前端代码结构建议（Vue 3 + TypeScript）

#### 4.3.1 组件结构
```
src/
├── pages/
│   └── Login.vue                 # 登录页面主组件
├── components/
│   ├── LoginForm.vue             # 登录表单组件
│   ├── CaptchaInput.vue          # 验证码输入组件
│   ├── PasswordInput.vue         # 密码输入组件
│   ├── RememberMe.vue            # 记住我复选框
│   └── LoadingSpinner.vue        # 加载指示器
├── composables/
│   ├── useLogin.ts               # 登录逻辑
│   ├── useCaptcha.ts             # 验证码逻辑
│   ├── useValidation.ts          # 表单验证
│   ├── useRememberMe.ts          # 记住我功能
│   └── useFormState.ts           # 表单状态管理
├── api/
│   ├── auth.ts                   # 认证 API
│   ├── captcha.ts                # 验证码 API
│   └── http.ts                   # HTTP 客户端配置
├── types/
│   ├── auth.ts                   # 认证相关类型
│   └── api.ts                    # API 相关类型
├── utils/
│   ├── storage.ts                # 本地存储工具
│   ├── validation.ts             # 验证工具
│   ├── error.ts                  # 错误处理工具
│   └── timer.ts                  # 定时器管理工具
└── stores/
    └── authStore.ts              # Pinia 认证状态（可选）
```

#### 4.3.2 关键文件实现示例

**useLogin.ts - 登录逻辑**
```typescript
export function useLogin() {
  const formState = reactive({
    username: '',
    password: '',
    captcha: '',
    rememberMe: false
  })

  const submitState = reactive({
    isLoading: false,
    error: null as string | null,
    success: false
  })

  async function login() {
    // 前端验证
    const errors = validateForm()
    if (Object.keys(errors).length > 0) {
      showValidationErrors(errors)
      return
    }

    // 提交请求
    submitState.isLoading = true
    submitState.error = null

    try {
      const response = await loginAPI({
        username: formState.username.trim(),
        password: formState.password,
        captchaId: captchaState.id,
        captchaValue: formState.captcha,
        rememberMe: formState.rememberMe
      })

      // 处理记住我
      if (formState.rememberMe) {
        await rememberUsername(formState.username)
      }

      // 保存 Token
      localStorage.setItem('app:token', response.token)
      
      submitState.success = true
      
      // 延迟跳转，给用户反馈时间
      setTimeout(() => {
        navigateTo('/home')
      }, 1000)
      
    } catch (error) {
      handleLoginError(error)
      submitState.isLoading = false
    }
  }

  return { formState, submitState, login }
}
```

**useCaptcha.ts - 验证码逻辑**
```typescript
export function useCaptcha() {
  const captchaState = reactive({
    image: '',
    id: '',
    isLoading: false,
    error: null as string | null,
    expiresAt: 0
  })

  const uiState = reactive({
    isRefreshCooldown: false,
    cooldownRemain: 0
  })

  let cooldownTimer: number | null = null

  async function fetchCaptcha() {
    if (uiState.isRefreshCooldown) {
      return
    }

    captchaState.isLoading = true
    captchaState.error = null

    try {
      const response = await getCaptchaAPI()
      
      captchaState.image = response.image
      captchaState.id = response.id
      captchaState.expiresAt = Date.now() + 5 * 60 * 1000 // 5 分钟
      
      // 启动冷却
      startCooldown()
      
    } catch (error) {
      captchaState.error = '验证码加载失败，请重试'
    } finally {
      captchaState.isLoading = false
    }
  }

  function startCooldown(duration = 3000) {
    uiState.isRefreshCooldown = true
    uiState.cooldownRemain = duration

    if (cooldownTimer) clearInterval(cooldownTimer)

    cooldownTimer = window.setInterval(() => {
      uiState.cooldownRemain -= 100
      if (uiState.cooldownRemain <= 0) {
        clearInterval(cooldownTimer!)
        uiState.isRefreshCooldown = false
      }
    }, 100)
  }

  onUnmounted(() => {
    if (cooldownTimer) clearInterval(cooldownTimer)
  })

  return { captchaState, uiState, fetchCaptcha }
}
```

**useValidation.ts - 表单验证**
```typescript
export function useValidation(formState: FormState) {
  const errors = reactive({
    username: '',
    password: '',
    captcha: ''
  })

  function validateForm(): Record<string, string> {
    const newErrors: Record<string, string> = {}

    // 验证用户名
    if (!formState.username.trim()) {
      newErrors.username = '请输入用户名'
    } else if (formState.username.length < 1 || formState.username.length > 20) {
      newErrors.username = '用户名长度需要 1-20 个字符'
    }

    // 验证密码
    if (!formState.password) {
      newErrors.password = '请输入密码'
    } else if (formState.password.length < 6 || formState.password.length > 50) {
      newErrors.password = '密码长度需要 6-50 个字符'
    }

    // 验证验证码
    if (!formState.captcha.trim()) {
      newErrors.captcha = '请输入验证码'
    } else if (!/^\d{4,6}$/.test(formState.captcha)) {
      newErrors.captcha = '验证码格式错误'
    }

    return newErrors
  }

  function validateField(field: string, value: any) {
    switch (field) {
      case 'username':
        if (!value.trim()) {
          errors.username = '请输入用户名'
        } else if (value.length > 20) {
          errors.username = '用户名最多 20 个字符'
        } else {
          errors.username = ''
        }
        break
      // 其他字段...
    }
  }

  const isFormValid = computed(() => {
    return (
      !errors.username &&
      !errors.password &&
      !errors.captcha &&
      formState.username &&
      formState.password &&
      formState.captcha
    )
  })

  return { errors, validateForm, validateField, isFormValid }
}
```

**useRememberMe.ts - 记住我功能**
```typescript
export function useRememberMe() {
  const STORAGE_KEY = 'app:rememberedUsername'
  const EXPIRY_DAYS = 30

  function saveUsername(username: string) {
    const expiresAt = Date.now() + EXPIRY_DAYS * 24 * 60 * 60 * 1000
    localStorage.setItem(
      STORAGE_KEY,
      JSON.stringify({ username, expiresAt })
    )
  }

  function getSavedUsername(): string | null {
    try {
      const stored = localStorage.getItem(STORAGE_KEY)
      if (!stored) return null

      const data = JSON.parse(stored)
      
      // 检查是否过期
      if (data.expiresAt < Date.now()) {
        localStorage.removeItem(STORAGE_KEY)
        return null
      }

      return data.username
    } catch {
      localStorage.removeItem(STORAGE_KEY)
      return null
    }
  }

  function clearSavedUsername() {
    localStorage.removeItem(STORAGE_KEY)
  }

  return { saveUsername, getSavedUsername, clearSavedUsername }
}
```

---

### 4.4 后端 API 设计规范

#### 4.4.1 登录接口
```
POST /api/login
Content-Type: application/json
X-CSRF-Token: {token}

Request:
{
  "username": "user@example.com",
  "password": "hashed_password",
  "captchaId": "xxx",
  "captchaValue": "1234",
  "rememberMe": true
}

Response (成功 - 200 OK):
{
  "code": 0,
  "message": "登录成功",
  "data": {
    "token": "eyJhbGc...",
    "refreshToken": "eyJhbGc...",
    "expiresIn": 3600,
    "user": {
      "id": "xxx",
      "username": "user@example.com",
      "nickname": "User",
      "avatar": "https://..."
    }
  }
}

Response (认证失败 - 401 Unauthorized):
{
  "code": 401,
  "message": "用户名或密码错误",
  "error": "INVALID_CREDENTIALS"
}

Response (验证码错误 - 400 Bad Request):
{
  "code": 400,
  "message": "验证码错误或已过期",
  "error": "INVALID_CAPTCHA"
}

Response (账户锁定 - 429 Too Many Requests):
{
  "code": 429,
  "message": "登录尝试过多，请稍后重试",
  "error": "ACCOUNT_LOCKED",
  "lockoutUntil": 1234567890000,
  "remainingMinutes": 10
}

Response (账户禁用 - 403 Forbidden):
{
  "code": 403,
  "message": "账户已被禁用",
  "error": "ACCOUNT_DISABLED",
  "contactEmail": "support@example.com"
}

Response (服务器错误 - 500 Internal Server Error):
{
  "code": 500,
  "message": "服务器内部错误",
  "error": "INTERNAL_SERVER_ERROR"
}
```

#### 4.4.2 验证码接口
```
GET /api/captcha?width=120&height=40

Response (成功 - 200 OK):
{
  "code": 0,
  "message": "验证码生成成功",
  "data": {
    "id": "captcha_xxx",
    "image": "data:image/png;base64,iVBORw0KGg...",
    "expiresIn": 300
  }
}

Response (服务器错误 - 500):
{
  "code": 500,
  "message": "验证码生成失败",
  "error": "CAPTCHA_GENERATION_FAILED"
}
```

#### 4.4.3 刷新 Token 接口
```
POST /api/refresh
Content-Type: application/json
Authorization: Bearer {refreshToken}

Response (成功 - 200 OK):
{
  "code": 0,
  "message": "Token 刷新成功",
  "data": {
    "token": "new_token",
    "expiresIn": 3600
  }
}

Response (Token 无效 - 401):
{
  "code": 401,
  "message": "Token 无效或已过期",
  "error": "INVALID_TOKEN"
}
```

---

### 4.5 错误处理与重试策略

#### 4.5.1 HTTP 客户端配置
```typescript
import axios from 'axios'

const client = axios.create({
  baseURL: process.env.VUE_APP_API_BASE_URL,
  timeout: 15000,
  headers: {
    'Content-Type': 'application/json'
  }
})

// 请求拦截器
client.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem('app:token')
    if (token) {
      config.headers.Authorization = `Bearer ${token}`
    }

    const csrfToken = document.querySelector('meta[name="csrf-token"]')?.content
    if (csrfToken) {
      config.headers['X-CSRF-Token'] = csrfToken
    }

    return config
  },
  (error) => Promise.reject(error)
)

// 响应拦截器
client.interceptors.response.use(
  (response) => response.data,
  async (error) => {
    const { response, code, message } = error

    // 处理不同的错误
    if (code === 'ECONNABORTED') {
      // 超时
      return Promise.reject({
        type: 'TIMEOUT',
        message: '请求超时，请稍后重试'
      })
    }

    if (!response) {
      // 网络错误
      return Promise.reject({
        type: 'NETWORK_ERROR',
        message: '网络连接失败'
      })
    }

    if (response.status === 401 && response.data.error === 'TOKEN_EXPIRED') {
      // Token 过期，尝试刷新
      try {
        const refreshToken = localStorage.getItem('app:refreshToken')
        const newResponse = await client.post('/api/refresh', {
          refreshToken
        })
        
        localStorage.setItem('app:token', newResponse.data.token)
        
        // 重试原始请求
        return client.request(error.config)
      } catch {
        // 刷新失败，跳转到登录页
        window.location.href = '/login'
      }
    }

    return Promise.reject({
      type: response.data.error || 'UNKNOWN_ERROR',
      message: response.data.message || '发生错误'
    })
  }
)

export default client
```

#### 4.4.2 重试机制
```typescript
interface RetryConfig {
  maxAttempts: number
  delay: number
  backoff: number
  timeout: number
}

async function requestWithRetry(
  fn: () => Promise<any>,
  config: RetryConfig = {
    maxAttempts: 3,
    delay: 1000,
    backoff: 1.5,
    timeout: 15000
  }
) {
  let lastError: any

  for (let attempt = 1; attempt <= config.maxAttempts; attempt++) {
    try {
      return await Promise.race([
        fn(),
        new Promise((_, reject) =>
          setTimeout(() => reject(new Error('Timeout')), config.timeout)
        )
      ])
    } catch (error) {
      lastError = error

      if (attempt < config.maxAttempts) {
        const delay = config.delay * Math.pow(config.backoff, attempt - 1)
        await new Promise(resolve => setTimeout(resolve, delay))
      }
    }
  }

  throw lastError
}

// 使用
async function login(data: LoginRequest) {
  return requestWithRetry(
    () => client.post('/api/login', data),
    { maxAttempts: 2, delay: 1000 }
  )
}
```

---

## 5. 核心技术建议

### 5.1 前端技术栈
- **UI 框架**: Vue 3 + TypeScript
- **状态管理**: Composition API + Reactive（简单场景）或 Pinia（复杂场景）
- **HTTP 客户端**: Axios 或 Fetch API（需自己实现拦截器）
- **表单验证**: VeeValidate 或自定义验证库
- **UI 组件库**: Element Plus / Ant Design / 自定义组件
- **构建工具**: Vite
- **时间管理**: Day.js 或 date-fns

### 5.2 后端技术栈（通用建议）
- **框架**: Express/Nest.js (Node) | Django/FastAPI (Python) | Spring Boot (Java) 等
- **认证**: JWT (OAuth2.0)
- **密码加密**: bcrypt 或 argon2
- **验证码**: 生成库 + Redis 临时存储
- **速率限制**: Redis + 令牌桶算法
- **数据库**: PostgreSQL / MySQL

### 5.3 安全实践
- **密码**: 使用 bcrypt/argon2，不存储明文密码
- **通信**: HTTPS 强制、TLS 1.2+
- **认证**: JWT/OAuth2.0、Token 过期机制、刷新 Token
- **防护**: CSRF Token、XSS 防护（输入过滤+输出编码）、SQL 注入防护（参数化查询）
- **限制**: 频率限制、账户锁定、登录日志

### 5.4 性能优化
- **前端**: 
  - 表单输入防抖
  - 请求防重复
  - 组件按需加载
  - 代码分割
  
- **后端**:
  - 数据库索引（用户名、邮箱）
  - 连接池
  - 缓存热数据
  - CDN 分发静态资源

---

## 6. 测试策略

### 6.1 单元测试
```typescript
// 验证逻辑测试
describe('useValidation', () => {
  it('应该验证用户名非空', () => {
    const result = validateUsername('')
    expect(result).toBe('请输入用户名')
  })

  it('应该验证用户名长度', () => {
    const result = validateUsername('a'.repeat(25))
    expect(result).toBe('用户名最多 20 个字符')
  })
})

// 记住我测试
describe('useRememberMe', () => {
  it('应该正确保存和读取用户名', () => {
    saveUsername('testuser')
    expect(getSavedUsername()).toBe('testuser')
  })

  it('应该清除过期的用户名', () => {
    saveUsername('testuser', -1)  // 过期
    expect(getSavedUsername()).toBeNull()
  })
})
```

### 6.2 集成测试
```typescript
// 登录流程测试
describe('Login Flow', () => {
  it('用户应该能成功登录', async () => {
    const { result } = renderComposable(() => useLogin())
    
    result.value.formState.username = 'testuser'
    result.value.formState.password = 'password123'
    result.value.formState.captcha = '1234'
    
    await result.value.login()
    
    expect(result.value.submitState.success).toBe(true)
    expect(localStorage.getItem('app:token')).toBeDefined()
  })
})
```

### 6.3 E2E 测试
```typescript
// 使用 Cypress/Playwright
describe('Login Page E2E', () => {
  it('用户能通过填写表单并登录', () => {
    cy.visit('/login')
    
    cy.get('input[name="username"]').type('testuser')
    cy.get('input[name="password"]').type('password123')
    cy.get('input[name="captcha"]').type('1234')
    
    cy.get('button[type="submit"]').click()
    
    cy.url().should('include', '/home')
    cy.get('.user-profile').should('be.visible')
  })
})
```

---

## 7. 部署和运维

### 7.1 环境配置
```
.env.development:
VITE_APP_API_BASE_URL=http://localhost:3000

.env.production:
VITE_APP_API_BASE_URL=https://api.example.com
```

### 7.2 监控告警
- 登录成功率监控
- 平均响应时间
- 错误率告警
- 账户锁定事件
- 异常登录地点提示

---

## 8. 总结

本设计方案完整覆盖登录页面的：

1. ✅ **功能拆分**: 表单交互、状态管理、数据流、存储层的细节
2. ✅ **异常处理**: 网络、应用、业务、安全、边界异常的全场景覆盖
3. ✅ **技术实现**: 架构设计、代码示例、API 规范、最佳实践
4. ✅ **质量保障**: 测试策略、性能优化、安全防护

建议开发团队按照此方案进行实现，确保登录页面的稳定性、安全性和用户体验。

---

**文档版本**: 1.0
**最后更新**: 2025-01-01
**维护者**: [Your Team]
