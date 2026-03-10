<template>
  <div class="login">
    <!-- 动态背景 -->
    <div class="login-bg">
      <div class="bg-gradient"></div>
      <div class="bg-grid"></div>
      <div class="bg-glow bg-glow--1"></div>
      <div class="bg-glow bg-glow--2"></div>
      <div class="bg-glow bg-glow--3"></div>
    </div>

    <!-- 登录卡片 -->
    <div class="login-card" :class="{ 'login-card--shake': loginError }">
      <!-- 品牌区域 -->
      <div class="login-brand">
        <div class="brand-icon">
          <svg viewBox="0 0 40 40" fill="none" xmlns="http://www.w3.org/2000/svg">
            <rect width="40" height="40" rx="10" fill="url(#brand-gradient)"/>
            <path d="M12 16C12 14.8954 12.8954 14 14 14H26C27.1046 14 28 14.8954 28 16V20L24 18L20 22L16 19L12 21V16Z" fill="white" fill-opacity="0.9"/>
            <path d="M12 21L16 19L20 22L24 18L28 20V24C28 25.1046 27.1046 26 26 26H14C12.8954 26 12 25.1046 12 24V21Z" fill="white" fill-opacity="0.6"/>
            <defs>
              <linearGradient id="brand-gradient" x1="0" y1="0" x2="40" y2="40">
                <stop stop-color="#10b981"/>
                <stop offset="1" stop-color="#06b6d4"/>
              </linearGradient>
            </defs>
          </svg>
        </div>
        <h1 class="brand-title">{{ title }}</h1>
        <p class="brand-subtitle">企业智能外呼管理平台</p>
      </div>

      <!-- 表单区域 -->
      <el-form ref="loginRef" :model="loginForm" :rules="loginRules" class="login-form">
        <el-form-item prop="username">
          <el-input
            v-model="loginForm.username"
            type="text"
            size="large"
            auto-complete="off"
            placeholder="请输入账号"
          >
            <template #prefix><svg-icon icon-class="user" class="input-icon" /></template>
          </el-input>
        </el-form-item>
        <el-form-item prop="password">
          <el-input
            v-model="loginForm.password"
            type="password"
            size="large"
            auto-complete="off"
            placeholder="请输入密码"
            @keyup.enter="handleLogin"
          >
            <template #prefix><svg-icon icon-class="password" class="input-icon" /></template>
          </el-input>
        </el-form-item>
        <el-form-item prop="code" v-if="captchaEnabled">
          <div class="captcha-row">
            <el-input
              v-model="loginForm.code"
              size="large"
              auto-complete="off"
              placeholder="验证码"
              @keyup.enter="handleLogin"
            >
              <template #prefix><svg-icon icon-class="validCode" class="input-icon" /></template>
            </el-input>
            <div class="captcha-img" @click="getCode">
              <img :src="codeUrl" alt="验证码"/>
            </div>
          </div>
        </el-form-item>

        <div class="login-options">
          <el-checkbox v-model="loginForm.rememberMe">记住密码</el-checkbox>
        </div>

        <el-form-item>
          <el-button
            :loading="loading"
            size="large"
            type="primary"
            class="login-submit"
            @click.prevent="handleLogin"
          >
            <span v-if="!loading">登 录</span>
            <span v-else>登 录 中...</span>
          </el-button>
        </el-form-item>

        <div class="login-footer-link" v-if="register">
          <router-link :to="'/register'">还没有账号？立即注册 →</router-link>
        </div>
      </el-form>
    </div>

    <!-- 底部版权 -->
    <div class="login-copyright">
      <span>{{ footerContent }}</span>
    </div>
  </div>
</template>

<script setup lang="ts">
import { getCodeImg } from "@/api/login"
import Cookies from "js-cookie"
import { encrypt, decrypt } from "@/utils/jsencrypt"
import useUserStore from '@/store/modules/user'
import defaultSettings from '@/settings'
import type { CaptchaInfoResult } from '@/types/api/login'
import type { LoginForm } from '@/types/api/login'

const title = import.meta.env.VITE_APP_TITLE
const footerContent = defaultSettings.footerContent
const userStore = useUserStore()
const route = useRoute()
const router = useRouter()
const { proxy } = getCurrentInstance()

const loginForm = ref<LoginForm>({
  username: "admin",
  password: "admin123",
  rememberMe: false,
  code: "",
  uuid: ""
})

const loginRules = {
  username: [{ required: true, trigger: "blur", message: "请输入您的账号" }],
  password: [{ required: true, trigger: "blur", message: "请输入您的密码" }],
  code: [{ required: true, trigger: "change", message: "请输入验证码" }]
}

const codeUrl = ref("")
const loading = ref(false)
const loginError = ref(false)
// 验证码开关
const captchaEnabled = ref(true)
// 注册开关
const register = ref(false)
const redirect = ref<string | undefined>(undefined)

watch(route, (newRoute: any) => {
    redirect.value = (newRoute.query && newRoute.query.redirect) as string | undefined
}, { immediate: true })

function handleLogin(): void {
  proxy.$refs.loginRef.validate((valid: boolean) => {
    if (valid) {
      loading.value = true
      loginError.value = false
      // 勾选了需要记住密码设置在 cookie 中设置记住用户名和密码
      if (loginForm.value.rememberMe) {
        Cookies.set("username", loginForm.value.username, { expires: 30 })
        Cookies.set("password", encrypt(loginForm.value.password), { expires: 30 })
        Cookies.set("rememberMe", loginForm.value.rememberMe, { expires: 30 })
      } else {
        // 否则移除
        Cookies.remove("username")
        Cookies.remove("password")
        Cookies.remove("rememberMe")
      }
      // 调用action的登录方法
      userStore.login(loginForm.value).then(() => {
        const query = route.query
        const otherQueryParams = Object.keys(query).reduce((acc: Record<string, any>, cur) => {
          if (cur !== "redirect") {
            acc[cur] = query[cur]
          }
          return acc
        }, {})
        router.push({ path: redirect.value || "/", query: otherQueryParams })
      }).catch(() => {
        loading.value = false
        loginError.value = true
        setTimeout(() => { loginError.value = false }, 600)
        // 重新获取验证码
        if (captchaEnabled.value) {
          getCode()
        }
      })
    }
  })
}

function getCode(): void {
  getCodeImg().then(res => {
    captchaEnabled.value = res.captchaEnabled === undefined ? true : res.captchaEnabled
    if (captchaEnabled.value) {
      codeUrl.value = "data:image/gif;base64," + res.img
      loginForm.value.uuid = res.uuid
    }
  })
}

function getCookie(): void {
  const username = Cookies.get("username")
  const password = Cookies.get("password")
  const rememberMe = Cookies.get("rememberMe")
  loginForm.value = {
    username: username === undefined ? loginForm.value.username : username,
    password: password === undefined ? loginForm.value.password : decrypt(password),
    rememberMe: rememberMe === undefined ? false : Boolean(rememberMe)
  }
}

getCode()
getCookie()
</script>

<style lang='scss' scoped>
// ── 全屏容器 ──
.login {
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  overflow: hidden;
  font-family: var(--dc-font-sans);
}

// ── 动态背景 ──
.login-bg {
  position: absolute;
  inset: 0;
  z-index: 0;
}

.bg-gradient {
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, #052e16 0%, #064e3b 35%, #0d3d3d 70%, #134e4a 100%);
}

.bg-grid {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(255, 255, 255, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.03) 1px, transparent 1px);
  background-size: 60px 60px;
}

.bg-glow {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  opacity: 0.4;
  animation: glow-drift 12s ease-in-out infinite alternate;
}

.bg-glow--1 {
  width: 500px;
  height: 500px;
  background: radial-gradient(circle, rgba(16, 185, 129, 0.35), transparent 70%);
  top: -10%;
  right: -5%;
  animation-delay: 0s;
}

.bg-glow--2 {
  width: 400px;
  height: 400px;
  background: radial-gradient(circle, rgba(6, 182, 212, 0.3), transparent 70%);
  bottom: -10%;
  left: -5%;
  animation-delay: -4s;
}

.bg-glow--3 {
  width: 300px;
  height: 300px;
  background: radial-gradient(circle, rgba(245, 158, 11, 0.15), transparent 70%);
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  animation-delay: -8s;
}

@keyframes glow-drift {
  0% { transform: translate(0, 0) scale(1); }
  33% { transform: translate(30px, -20px) scale(1.05); }
  66% { transform: translate(-20px, 15px) scale(0.95); }
  100% { transform: translate(10px, -10px) scale(1.02); }
}

// ── 登录卡片 ──
.login-card {
  position: relative;
  z-index: 1;
  width: 420px;
  padding: 40px 36px 28px;
  background: rgba(255, 255, 255, 0.06);
  backdrop-filter: blur(20px) saturate(1.2);
  -webkit-backdrop-filter: blur(20px) saturate(1.2);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: var(--dc-radius-xl, 24px);
  box-shadow:
    0 0 0 1px rgba(255, 255, 255, 0.05) inset,
    0 25px 50px -12px rgba(0, 0, 0, 0.4);
  animation: card-enter 0.7s cubic-bezier(0.16, 1, 0.3, 1) both;
}

.login-card--shake {
  animation: shake 0.5s cubic-bezier(0.36, 0.07, 0.19, 0.97) both;
}

@keyframes card-enter {
  from {
    opacity: 0;
    transform: translateY(24px) scale(0.97);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

@keyframes shake {
  10%, 90% { transform: translateX(-2px); }
  20%, 80% { transform: translateX(4px); }
  30%, 50%, 70% { transform: translateX(-6px); }
  40%, 60% { transform: translateX(6px); }
}

// ── 品牌区域 ──
.login-brand {
  text-align: center;
  margin-bottom: 36px;
  animation: brand-enter 0.8s cubic-bezier(0.16, 1, 0.3, 1) 0.15s both;
}

@keyframes brand-enter {
  from {
    opacity: 0;
    transform: translateY(12px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.brand-icon {
  width: 56px;
  height: 56px;
  margin: 0 auto 16px;

  svg {
    width: 100%;
    height: 100%;
    filter: drop-shadow(0 4px 12px rgba(16, 185, 129, 0.3));
  }
}

.brand-title {
  margin: 0;
  font-size: 22px;
  font-weight: 600;
  color: #f1f5f9;
  letter-spacing: 1px;
  line-height: 1.3;
}

.brand-subtitle {
  margin: 6px 0 0;
  font-size: 13px;
  color: rgba(148, 163, 184, 0.8);
  font-weight: 300;
  letter-spacing: 2px;
}

// ── 表单样式 ──
.login-form {
  animation: form-enter 0.8s cubic-bezier(0.16, 1, 0.3, 1) 0.3s both;

  :deep(.el-form-item) {
    margin-bottom: 20px;
  }

  :deep(.el-input) {
    --el-input-bg-color: rgba(255, 255, 255, 0.06);
    --el-input-border-color: rgba(255, 255, 255, 0.12);
    --el-input-hover-border-color: rgba(16, 185, 129, 0.4);
    --el-input-focus-border-color: #10b981;
    --el-input-text-color: #e2e8f0;
    --el-input-placeholder-color: rgba(148, 163, 184, 0.6);

    .el-input__wrapper {
      border-radius: var(--dc-radius-md, 12px);
      padding: 4px 16px;
      box-shadow: 0 0 0 1px var(--el-input-border-color) inset;
      transition: all 0.3s ease;

      &:hover {
        box-shadow: 0 0 0 1px var(--el-input-hover-border-color) inset;
      }

      &.is-focus {
        box-shadow: 0 0 0 1px var(--el-input-focus-border-color) inset,
                    0 0 0 3px rgba(16, 185, 129, 0.1);
      }
    }
  }

  .input-icon {
    width: 16px;
    height: 16px;
    color: #64748b;
  }
}

@keyframes form-enter {
  from {
    opacity: 0;
    transform: translateY(16px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

// ── 验证码行 ──
.captcha-row {
  display: flex;
  gap: 12px;
  width: 100%;

  .el-input {
    flex: 1;
  }
}

.captcha-img {
  flex-shrink: 0;
  width: 120px;
  height: 40px;
  border-radius: var(--dc-radius-sm, 8px);
  overflow: hidden;
  cursor: pointer;
  border: 1px solid rgba(255, 255, 255, 0.1);
  transition: border-color 0.3s;

  &:hover {
    border-color: rgba(16, 185, 129, 0.4);
  }

  img {
    width: 100%;
    height: 100%;
    object-fit: cover;
  }
}

// ── 选项行 ──
.login-options {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20px;

  :deep(.el-checkbox) {
    --el-checkbox-text-color: #94a3b8;
    --el-checkbox-font-size: 13px;
  }
}

// ── 登录按钮 ──
.login-submit {
  width: 100%;
  height: 44px;
  border-radius: var(--dc-radius-md, 12px) !important;
  font-size: 15px;
  font-weight: 600;
  letter-spacing: 2px;
  background: linear-gradient(135deg, #10b981 0%, #059669 100%) !important;
  border: none !important;
  box-shadow: 0 4px 14px rgba(16, 185, 129, 0.3);
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1) !important;

  &:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba(16, 185, 129, 0.4) !important;
    background: linear-gradient(135deg, #34d399 0%, #10b981 100%) !important;
  }

  &:active {
    transform: translateY(0);
    box-shadow: 0 2px 8px rgba(16, 185, 129, 0.3) !important;
  }
}

// ── 底部链接 ──
.login-footer-link {
  text-align: center;
  margin-top: -4px;

  a {
    font-size: 13px;
    color: #64748b;
    transition: color 0.3s;

    &:hover {
      color: #10b981;
    }
  }
}

// ── 底部版权 ──
.login-copyright {
  position: fixed;
  bottom: 0;
  width: 100%;
  padding: 16px;
  text-align: center;
  color: rgba(148, 163, 184, 0.4);
  font-size: 12px;
  letter-spacing: 0.5px;
  z-index: 1;
}

// ── 响应式 ──
@media screen and (max-width: 480px) {
  .login-card {
    width: calc(100% - 32px);
    padding: 32px 24px 24px;
    border-radius: var(--dc-radius-lg, 16px);
  }

  .brand-title {
    font-size: 20px;
  }
}
</style>
