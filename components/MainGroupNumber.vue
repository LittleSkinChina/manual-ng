<script setup lang="ts">
import { onBeforeUnmount, ref } from 'vue'
import NCard from './NCard.vue'

const dialog = ref<HTMLDialogElement>()
const readingTime = 3000
const seconds = ref(readingTime / 1000)
let remaining = readingTime
let startedAt = 0
let timer: number | undefined

// 只累计弹窗位于前台的阅读时间，切换标签页时保留不足一秒的进度。
function updateCountdown() {
  const now = performance.now()
  if (timer !== undefined) {
    window.clearTimeout(timer)
    timer = undefined
    remaining = Math.max(0, remaining - (now - startedAt))
    seconds.value = Math.ceil(remaining / 1000)
  }
  if (!remaining || document.hidden || !document.hasFocus()) return

  startedAt = now
  timer = window.setTimeout(updateCountdown, remaining - (seconds.value - 1) * 1000)
}

function stopCountdown() {
  window.clearTimeout(timer)
  timer = undefined
  document.removeEventListener('visibilitychange', updateCountdown)
  window.removeEventListener('focus', updateCountdown)
  window.removeEventListener('blur', updateCountdown)
}

onBeforeUnmount(stopCountdown)

function showNotice() {
  if (!dialog.value || dialog.value.open) return
  remaining = readingTime
  seconds.value = readingTime / 1000
  dialog.value.showModal()
  document.addEventListener('visibilitychange', updateCountdown)
  window.addEventListener('focus', updateCountdown)
  window.addEventListener('blur', updateCountdown)
  updateCountdown()
}

function joinGroup() {
  if (!dialog.value?.open || seconds.value > 0) return
  stopCountdown()
  dialog.value.close()
  window.open('https://qm.qq.com/q/4fwCRW487', '_blank', 'noopener')
}

function decline() {
  if (!dialog.value?.open) return
  stopCountdown()
  dialog.value.close()
  window.close()
}
</script>

<template>
  <NCard class="main-group" title="🐧 加入 QQ 群聊">
    群名称：<code>[user@LittleSkin ~/group/QQ]$</code>
    <button type="button" aria-label="加入 QQ 群聊：查看主用户群加群须知" aria-haspopup="dialog" @click="showNotice" />
  </NCard>
  <dialog ref="dialog" aria-labelledby="group-notice" closedby="none" @cancel.prevent>
    <strong id="group-notice" tabindex="-1" autofocus>👀 在加群之前……</strong>
    <p>你需要确认以下注意事项：</p>
    <ul>
      <li>你已经认真阅读了<a href="#加群须知" target="_blank" rel="noopener">加群须知</a>。</li>
      <li>
        <a href="https://littleskin.cn/user/profile" target="_blank" rel="noopener">UID</a>
        <strong>不是</strong> UUID 或 角色名，请在入群验证时正确填写。
      </li>
    </ul>
    <em class="hint">验证答案若<strong>被拒绝超过三次</strong>，我们将<strong>不再接受</strong>你的入群申请。</em>
    <p>还有一件很重要的事情：</p>
    <div class="warning">
      <strong>请不要随意私聊管理员！</strong>
      <strong>有问题请在群内公开提问！</strong>
    </div>
    <p>
      如果确实需要私聊，请先购买<a href="https://afdian.com/a/tnqzh123" target="_blank" rel="noopener">一对一服务</a>。
    </p>
    <div class="result">
      <button type="button" :disabled="seconds > 0" @click="joinGroup">
        我已阅读并同意<span v-if="seconds">（{{ seconds }} 秒）</span>
      </button>
      <button type="button" class="decline" @click="decline">拒绝</button>
    </div>
  </dialog>
</template>

<style scoped>
.main-group {
  position: relative;
}

.main-group button {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  background: transparent;
  border-radius: 8px;
  cursor: pointer;
}

.main-group button:focus-visible {
  outline: 2px solid var(--vp-c-brand-1);
  outline-offset: 3px;
}

.result button {
  padding: 0.5rem clamp(0.5rem, 3vw, 1rem);
  border-radius: 8px;
  background: var(--vp-button-brand-bg);
  color: var(--vp-button-brand-text);
  font-size: 0.9rem;
  font-weight: 600;
}

.result button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.result button:enabled:hover {
  background: var(--vp-button-brand-hover-bg);
}

.result .decline {
  --vp-button-brand-bg: #c52d40;
  --vp-button-brand-hover-bg: #a62032;
  color: white;
  white-space: nowrap;
}

.result button span {
  white-space: nowrap;
}

dialog {
  margin: auto;
  width: min(28rem, 100% - 2rem);
  max-height: calc(100% - 2rem);
  overflow: auto;
  overscroll-behavior: contain;
  padding: clamp(1rem, 5vw, 1.5rem);
  border: none;
  border-radius: 12px;
  background: var(--vp-c-bg);
  color: var(--vp-c-text-1);
  box-shadow: var(--vp-shadow-4);
}

dialog::backdrop {
  background: rgb(0 0 0 / 55%);
}

#group-notice {
  font-size: 1.25rem;
}

dialog p,
dialog ul {
  margin: 0.75rem 0;
}

.hint {
  display: block;
  margin: -0.35rem 0 0.75rem;
  color: var(--vp-c-text-2);
  font-size: 0.9em;
  font-style: italic;
  font-weight: 400;
}

.hint strong {
  font-weight: 700;
}

.warning {
  display: grid;
  gap: 0.35rem;
  padding: 0.85rem clamp(0.5rem, 3vw, 1rem);
  border-radius: 8px;
  background: var(--vp-c-danger-soft);
  color: var(--vp-c-danger-1);
  line-height: 32px;
  text-align: center;
}

.warning strong {
  font-size: 24px;
  font-weight: 700;
  letter-spacing: -0.02em;
  line-height: 32px;
}

.result {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  gap: 0.75rem;
  border-top: 1px solid var(--vp-c-divider);
  padding-top: 1rem;
}
</style>
