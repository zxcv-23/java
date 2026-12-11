<script setup>
import { ref, nextTick } from 'vue'
import HeroCrest from './HeroCrest.vue'
import CeremonySeal from './CeremonySeal.vue'

const emit = defineEmits(['celebrate', 'switch', 'loggedIn'])

// ---------- 表单状态 ----------
const cardEl = ref(null)
const userInput = ref(null)
const passInput = ref(null)
const confirmInput = ref(null)

const username = ref('')
const password = ref('')
const confirm = ref('')
const showPass = ref(false)
const agree = ref(false)

const loading = ref(false)
const success = ref(false)
const hintMsg = ref('')
const hintShow = ref(false)
const shaking = ref(false)

// 卡片抖动：先移除 class，等 DOM 更新后强制 reflow 再加回，让动画能重复触发
async function retriggerShake() {
  shaking.value = false
  await nextTick()
  if (cardEl.value) void cardEl.value.offsetWidth
  shaking.value = true
}

function showHint(msg) {
  hintMsg.value = msg
  hintShow.value = true
  retriggerShake()
}

function togglePass() {
  showPass.value = !showPass.value
  passInput.value && passInput.value.focus()
}

async function onSubmit() {
  if (loading.value || success.value) return
  const u = username.value.trim()
  const pw = password.value
  const cf = confirm.value

  if (!u) { showHint('夫君还无名讳吗？'); userInput.value.focus(); return }
  if (!/^[\u4e00-\u9fa5A-Za-z0-9_]{2,20}$/.test(u)) { showHint('名讳须为 2~20 位中文、字母、数字或下划线'); userInput.value.focus(); return }
  if (pw.length < 6) { showHint('暗语至少六字，方镇得住花轿'); passInput.value.focus(); return }
  if (pw !== cf) { showHint('两遍暗语不符，花娘起疑了'); confirmInput.value.focus(); return }
  if (!agree.value) { showHint('需以魂魄为聘，方得结契'); return }

  hintShow.value = false
  loading.value = true
  try {
    // 调用后端注册接口（仅用户名 + 密码，不收集邮箱、手机号）
    const res = await fetch('http://127.0.0.1:8081/api/user/register', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ username: u, password: pw })
    })
    const json = await res.json()
    if (res.ok && json.code === 200) {
      // 注册接口只返回 Result<Void>（无 token），必须紧接着登录一次拿到 JWT，
      // 否则 App.goHome() 读 storage 得到 null，会以「未登录」状态进首页。
      try {
        const loginRes = await fetch('http://127.0.0.1:8081/api/user/login', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ account: u, password: pw })
        })
        const loginJson = await loginRes.json()
        if (loginRes.ok && loginJson.code === 200) {
          window.sessionStorage.setItem('guiniang_user', JSON.stringify(loginJson.data || {}))
        } else {
          throw new Error(loginJson.message || '自动登录失败')
        }
      } catch (e) {
        loading.value = false
        showHint('新生已录入，但自动结契失败，请返回缔结婚约页登录')
        return
      }
      loading.value = false
      success.value = true
      // 通知父组件：花嫁害羞 + 全屏爱心雨（带上卡片位置供粒子定位）
      emit('celebrate', cardEl.value.getBoundingClientRect())
      // 通知父组件：注册成功，准备跳转首页
      emit('loggedIn')
    } else {
      loading.value = false
      showHint(json.message || '录入失败，请稍后再试')
    }
  } catch (e) {
    loading.value = false
    showHint('后端服务未连接 · 请确认后端已启动（双击 start-all.bat，或在此跟我说「重启」）')
  }
}
</script>

<template>
  <div v-tilt="{ strength: 5 }" class="tilt-wrap">
  <CeremonySeal />
  <main ref="cardEl" class="card" :class="{ shake: shaking }">
    <HeroCrest :size="112" class="login-crest" />

    <h1>鬼娘花嫁</h1>
    <p class="sub">月 夜 纳 新 · 录 入 生 契</p>

    <form novalidate @submit.prevent="onSubmit">
      <div class="field">
        <label for="reg-user">夫君名讳</label>
        <div class="input-wrap">
          <span class="ico">💍</span>
          <input
            id="reg-user" ref="userInput" v-model="username" type="text" maxlength="20"
            placeholder="留下你的名字，与我结契（2~20 位）" autocomplete="username"
            @input="hintShow = false"
          />
        </div>
      </div>

      <div class="field">
        <label for="reg-pass">结契暗语</label>
        <div class="input-wrap">
          <span class="ico">🕯️</span>
          <input
            id="reg-pass" ref="passInput" v-model="password"
            :type="showPass ? 'text' : 'password'"
            placeholder="嘘…别让阎王听见（至少 6 字）" autocomplete="new-password"
            @input="hintShow = false"
          />
          <button class="toggle" type="button" :aria-label="showPass ? '隐藏暗语' : '显示暗语'" @click="togglePass">
            {{ showPass ? '🙈' : '👀' }}
          </button>
        </div>
      </div>

      <div class="field">
        <label for="reg-confirm">重诵暗语</label>
        <div class="input-wrap">
          <span class="ico">🔒</span>
          <input
            id="reg-confirm" ref="confirmInput" v-model="confirm"
            :type="showPass ? 'text' : 'password'"
            placeholder="再诵一遍，以证真心" autocomplete="new-password"
            @input="hintShow = false"
          />
          <button class="toggle" type="button" :aria-label="showPass ? '隐藏暗语' : '显示暗语'" @click="togglePass">
            {{ showPass ? '🙈' : '👀' }}
          </button>
        </div>
      </div>

      <div class="row">
        <label class="remember">
          <input v-model="agree" type="checkbox" />
          <span class="box"></span>
          <span>愿以魂魄为聘，永世相随</span>
        </label>
      </div>

      <button class="btn" type="submit" :class="{ ok: success }" :disabled="loading || success">
        {{ success ? '新生录入 ♥ 静候花轿' : (loading ? '正在录入…' : '录 入 新 生') }}
      </button>
      <p class="hint" :class="{ show: hintShow }">{{ hintMsg }}</p>
    </form>

    <div class="divider">或借冥婚之媒</div>
    <div class="socials">
      <button class="social" type="button" title="彼岸">💀</button>
      <button class="social" type="button" title="红烛">🕯️</button>
      <button class="social" type="button" title="玫瑰">🌹</button>
    </div>

    <p class="foot">已有契约在身？<a class="link" href="#" @click.prevent="$emit('switch')">返回缔结婚约 →</a></p>
  </main>
  </div>
</template>

<style scoped>
.tilt-wrap{ position:relative; }
/* ---------- 卡片（与登录页一致） ---------- */
.card{
  position:relative; z-index:5;
  width:min(440px,94vw);
  padding:22px 30px 30px;
  background:linear-gradient(180deg,#FFFDFE 0%, #FDF3F8 100%);
  border:2px solid var(--gold);
  border-radius:26px;
  box-shadow:var(--shadow-3), 0 0 0 6px rgba(255,179,200,.18), inset 0 0 0 1px rgba(244,213,139,.28), inset 0 0 40px rgba(232,74,120,.22);
  text-align:center;
  animation:cardIn .8s cubic-bezier(.22,1,.36,1) both;
}
@keyframes cardIn{ from{opacity:0; transform:translateY(28px) scale(.96);} to{opacity:1; transform:none;} }
.login-crest{ margin:0 auto 4px; display:block; filter:drop-shadow(0 6px 18px rgba(232,74,120,.4)); }
.card.shake{ animation:shake .45s cubic-bezier(.36,.07,.19,.97); }
@keyframes shake{
  10%,90%{ transform:translateX(-6px);} 20%,80%{ transform:translateX(7px);}
  30%,50%,70%{ transform:translateX(-9px);} 40%,60%{ transform:translateX(9px);}
}
.card::before{
  content:"💕"; position:absolute; top:-14px; left:50%; transform:translateX(-50%);
  font-size:24px; filter:drop-shadow(0 2px 4px rgba(232,74,120,.4));
}
.card::after{
  content:""; position:absolute; inset:9px; border:1px dashed rgba(244,213,139,.45);
  border-radius:18px; pointer-events:none;
}

h1{
  margin:12px 0 4px; font-size:26px; letter-spacing:3px;
  font-family:Georgia,"Songti SC","STSong","SimSun",serif; color:var(--ink);
  text-shadow:0 0 18px rgba(255,179,200,.5);
}
.sub{ margin:0 0 22px; font-size:12px; letter-spacing:4px; color:var(--pink-deep); font-weight:600; }

form{ text-align:left; }

.field{ margin-bottom:15px; }
.field label{
  display:block; margin:0 0 7px 4px; font-size:12.5px; font-weight:600;
  color:var(--ink-soft); letter-spacing:1px;
}
.input-wrap{ position:relative; }
.input-wrap .ico{ position:absolute; left:15px; top:50%; transform:translateY(-50%); font-size:15px; opacity:.55; pointer-events:none; }
input[type="text"], input[type="tel"], input[type="password"]{
  width:100%; padding:14px 46px 14px 42px; font-size:15px; color:var(--ink);
  background:#FFFDFE; border:2px solid var(--line); border-radius:15px; outline:none;
  transition:border-color .2s, box-shadow .2s; font-family:inherit;
}
input::placeholder{ color:#C9B3C2; }
input:hover{ border-color:#F3C9DC; }
input:focus{ border-color:var(--pink); box-shadow:var(--focus-ring); }

.toggle{
  position:absolute; right:8px; top:50%; transform:translateY(-50%);
  width:34px; height:34px; display:grid; place-items:center; border:none; background:transparent;
  border-radius:10px; font-size:15px; cursor:pointer; opacity:.6; transition:.18s;
}
.toggle:hover{ opacity:1; background:#FCE6EF; }

.row{ display:flex; align-items:center; justify-content:space-between; margin:4px 2px 20px; font-size:12.5px; color:var(--ink-soft); }
.remember{ display:flex; align-items:center; gap:7px; cursor:pointer; user-select:none; }
.remember input{ position:absolute; opacity:0; pointer-events:none; }
.box{ width:17px; height:17px; border-radius:6px; border:2px solid var(--line); background:#FFFDFE;
      display:grid; place-items:center; transition:.18s; font-size:10px; color:#fff; line-height:1; }
.remember input:checked + .box{ background:var(--pink); border-color:var(--pink); }
.remember input:checked + .box::after{ content:"♥"; font-size:11px; }
a.link{ color:var(--pink-deep); text-decoration:none; border-bottom:1px dashed rgba(232,74,120,.55); }
a.link:hover{ color:#C93A66; }

.btn{
  position:relative; overflow:hidden; width:100%; padding:15px; border:none; border-radius:17px;
  font-family:Georgia,"Songti SC",serif; font-size:16px; font-weight:700; letter-spacing:4px; color:#fff;
  background:linear-gradient(180deg,#FF8FB4,#E84A78);
  box-shadow:0 6px 0 #C93363, 0 14px 24px rgba(232,74,120,.45), inset 0 1px 0 rgba(255,255,255,.3);
  cursor:pointer; transition:transform .14s, box-shadow .14s, filter .2s;
}
.btn::after{
  content:""; position:absolute; top:0; left:-60%; width:50%; height:100%;
  background:var(--sheen); transform:skewX(-20deg); opacity:0; transition:left .6s ease, opacity .3s; pointer-events:none;
}
.btn:hover{ filter:brightness(1.05); transform:translateY(-2px); box-shadow:0 8px 0 #C93363, 0 18px 28px rgba(232,74,120,.5); }
.btn:hover::after{ left:120%; opacity:.55; }
.btn:active{ transform:translateY(4px); box-shadow:0 2px 0 #C93363, 0 6px 12px rgba(232,74,120,.35); }
.btn:disabled{ cursor:default; }
.btn.ok{ background:linear-gradient(180deg,#9B6BD6,#6A3AA0); box-shadow:0 6px 0 #4F2A7E, 0 12px 20px rgba(106,58,160,.45); }

.hint{ margin:12px 0 0; min-height:18px; font-size:12.5px; color:var(--pink-deep); opacity:0; transform:translateY(-4px); transition:.22s; }
.hint.show{ opacity:1; transform:none; }

.divider{ display:flex; align-items:center; gap:12px; margin:22px 0 16px; color:#D8BBD0; font-size:11px; letter-spacing:1px; }
.divider::before, .divider::after{ content:""; flex:1; height:1px; background:var(--line); }

.socials{ display:flex; gap:12px; justify-content:center; }
.social{ width:52px; height:44px; border-radius:14px; border:2px solid var(--line); background:#FFFDFE;
         display:grid; place-items:center; font-size:18px; cursor:pointer; transition:.18s; }
.social:hover{ border-color:var(--pink); transform:translateY(-3px); box-shadow:0 8px 14px rgba(255,111,156,.3); }

.foot{ margin:20px 0 0; font-size:12.5px; color:var(--ink-soft); }

@media (max-width:420px){ .card{ padding:18px 20px 24px; border-radius:22px;} h1{ font-size:22px;} }
</style>
