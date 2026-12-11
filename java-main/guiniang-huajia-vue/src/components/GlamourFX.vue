<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

/**
 * 华丽特效层（全站通用，纯 Canvas）
 * - ambient 画布：流动光丝 + 发光光斑 + 星尘 + 随机流星 + 鼠标星屑
 * - burst 画布：登录/注册结契成功时的烟花礼花
 * 两层分离：ambient 在内容之下(z2)，burst 在内容之上(z8)，互不遮挡正文。
 * 全部仅用 rAF + transform/opacity/canvas，标签页隐藏自动暂停，尊重 reduced-motion。
 */
const ambientRef = ref(null)
const burstRef = ref(null)

const reduceMotion =
  typeof window !== 'undefined' && window.matchMedia &&
  window.matchMedia('(prefers-reduced-motion: reduce)').matches

let aCtx = null, bCtx = null
let W = 0, H = 0, DPR = 1
let raf = 0, running = true, last = 0
let sparkCd = 0
let nextMeteor = 1500

const rand = (a, b) => a + Math.random() * (b - a)
const pick = arr => arr[Math.floor(Math.random() * arr.length)]
const COLORS = ['255,214,232', '244,213,139', '196,158,240', '255,247,251']

const orbs = []       // 发光光斑
const motes = []      // 星尘 / 鼠标星屑
const meteors = []    // 流星
const shells = []     // 上升中的礼花弹
const fragments = []  // 爆炸碎片
const flashes = []    // 扩散光圈

function seed() {
  orbs.length = 0
  for (let i = 0; i < 16; i++) {
    orbs.push({
      x: Math.random(), y: Math.random(),
      r: rand(18, 64), z: rand(.3, 1),
      sp: rand(.02, .07), ph: rand(0, 6.28),
      c: pick(COLORS), a: rand(.10, .26)
    })
  }
  motes.length = 0
  for (let i = 0; i < 34; i++) {
    motes.push({
      x: Math.random(), y: Math.random(), z: rand(.4, 1),
      s: rand(.8, 2.2), vy: rand(-.03, -.012),
      ph: rand(0, 6.28), c: pick(COLORS), tw: rand(1, 2.4)
    })
  }
}

function resize() {
  if (!ambientRef.value || !burstRef.value) return
  DPR = Math.min(window.devicePixelRatio || 1, 2)
  W = window.innerWidth
  H = window.innerHeight
  for (const c of [ambientRef.value, burstRef.value]) {
    c.width = Math.round(W * DPR)
    c.height = Math.round(H * DPR)
    c.style.width = W + 'px'
    c.style.height = H + 'px'
  }
  aCtx = ambientRef.value.getContext('2d')
  bCtx = burstRef.value.getContext('2d')
  aCtx.setTransform(DPR, 0, 0, DPR, 0, 0)
  bCtx.setTransform(DPR, 0, 0, DPR, 0, 0)
}

function drawAmbient(dt, now) {
  const c = aCtx
  if (!c) return
  c.clearRect(0, 0, W, H)

  // ---- 流动光丝（柔和绸带）----
  c.save()
  c.globalCompositeOperation = 'screen'
  for (let k = 0; k < 3; k++) {
    const ph = now * 0.00013 + k * 2.1
    const yBase = H * (0.28 + k * 0.22) + Math.sin(ph) * H * 0.05
    const g = c.createLinearGradient(0, 0, W, 0)
    g.addColorStop(0, `rgba(${COLORS[k]},0)`)
    g.addColorStop(.35, `rgba(${COLORS[k]},0.10)`)
    g.addColorStop(.7, `rgba(${COLORS[(k + 1) % COLORS.length]},0.08)`)
    g.addColorStop(1, `rgba(${COLORS[k]},0)`)
    c.strokeStyle = g
    c.lineWidth = 40 + k * 18
    c.beginPath()
    c.moveTo(-40, yBase)
    c.bezierCurveTo(W * .25, yBase - 90 + Math.sin(ph) * 40,
      W * .7, yBase + 90 + Math.cos(ph) * 40, W + 40, yBase - 20)
    c.stroke()
  }
  c.restore()

  // ---- 发光光斑 ----
  c.save()
  c.globalCompositeOperation = 'lighter'
  for (const o of orbs) {
    o.ph += 0.006 * o.z
    o.y -= o.sp * 0.00012 * dt
    if (o.y < -0.12) { o.y = 1.12; o.x = Math.random() }
    const px = o.x * W + Math.sin(o.ph) * 30 * o.z
    const py = o.y * H
    const r = o.r * (0.82 + 0.18 * Math.sin(o.ph * 1.3))
    const g = c.createRadialGradient(px, py, 0, px, py, r)
    g.addColorStop(0, `rgba(${o.c},${o.a})`)
    g.addColorStop(.5, `rgba(${o.c},${(o.a * 0.35).toFixed(3)})`)
    g.addColorStop(1, `rgba(${o.c},0)`)
    c.fillStyle = g
    c.beginPath(); c.arc(px, py, r, 0, Math.PI * 2); c.fill()
  }

  // ---- 星尘 / 鼠标星屑 ----
  for (let i = motes.length - 1; i >= 0; i--) {
    const m = motes[i]
    m.y += m.vy * 0.00025 * dt
    m.ph += 0.01 * m.tw
    if (m.max) { m.life += dt; if (m.life >= m.max) { motes.splice(i, 1); continue } }
    if (m.y < -0.06) {
      if (m.max) { motes.splice(i, 1); continue }
      m.y = 1.06; m.x = Math.random()
    }
    const px = m.x * W + Math.sin(m.ph) * 12 * m.z
    const py = m.y * H
    const tw = 0.45 + 0.55 * Math.abs(Math.sin(m.ph))
    const fade = m.max ? Math.min(1, (m.max - m.life) / 260) : 1
    const r = m.s * (0.5 + m.z)
    const g = c.createRadialGradient(px, py, 0, px, py, r * 4)
    g.addColorStop(0, `rgba(${m.c},${(0.85 * tw * fade).toFixed(3)})`)
    g.addColorStop(.4, `rgba(${m.c},${(0.28 * tw * fade).toFixed(3)})`)
    g.addColorStop(1, `rgba(${m.c},0)`)
    c.fillStyle = g
    c.beginPath(); c.arc(px, py, r * 4, 0, Math.PI * 2); c.fill()
  }

  // ---- 流星 ----
  if (!reduceMotion) {
    nextMeteor -= dt
    if (nextMeteor <= 0) {
      meteors.push({
        x: rand(W * .12, W + 60), y: rand(-40, H * .42),
        vx: rand(-.62, -.30), vy: rand(.18, .40),
        len: rand(130, 280), life: 0, max: rand(900, 1400),
        c: pick(['255,247,251', '255,214,232', '244,213,139'])
      })
      nextMeteor = rand(2800, 5600)
    }
  }
  for (let i = meteors.length - 1; i >= 0; i--) {
    const m = meteors[i]
    m.x += m.vx * dt; m.y += m.vy * dt; m.life += dt
    if (m.life >= m.max || m.x < -m.len) { meteors.splice(i, 1); continue }
    const a = Math.min(1, (m.max - m.life) / 320) * Math.min(1, m.life / 180)
    const tx = m.x - m.vx * m.len
    const ty = m.y - m.vy * m.len
    const g = c.createLinearGradient(m.x, m.y, tx, ty)
    g.addColorStop(0, `rgba(${m.c},${a.toFixed(3)})`)
    g.addColorStop(.4, `rgba(${m.c},${(a * .35).toFixed(3)})`)
    g.addColorStop(1, `rgba(${m.c},0)`)
    c.strokeStyle = g; c.lineWidth = 2.2; c.lineCap = 'round'
    c.beginPath(); c.moveTo(m.x, m.y); c.lineTo(tx, ty); c.stroke()
    c.fillStyle = `rgba(255,255,255,${a.toFixed(3)})`
    c.beginPath(); c.arc(m.x, m.y, 2, 0, Math.PI * 2); c.fill()
  }
  c.restore()
}

function explode(s) {
  const count = 46 + Math.floor(Math.random() * 22)
  for (let i = 0; i < count; i++) {
    const ang = (i / count) * Math.PI * 2 + rand(-.06, .06)
    const spd = rand(.06, .24) * (0.7 + s.r / 4)
    fragments.push({
      x: s.x, y: s.y,
      vx: Math.cos(ang) * spd, vy: Math.sin(ang) * spd,
      s: rand(1.2, 3), t: 0, life: rand(850, 1500),
      c: Math.random() < .78 ? s.c : pick(COLORS)
    })
  }
  flashes.push({ x: s.x, y: s.y, r: 6, max: rand(110, 170), t: 0, c: s.c })
}

function drawBurst(dt) {
  const c = bCtx
  if (!c) return
  c.clearRect(0, 0, W, H)
  if (!shells.length && !fragments.length && !flashes.length) return

  c.save()
  c.globalCompositeOperation = 'lighter'

  for (let i = shells.length - 1; i >= 0; i--) {
    const s = shells[i]
    s.t += dt
    const p = Math.min(1, s.t / s.dur)
    s.x = s.x0 + (s.tx - s.x0) * p
    s.y = s.y0 + (s.ty - s.y0) * p - Math.sin(p * Math.PI) * 46
    const g = c.createRadialGradient(s.x, s.y, 0, s.x, s.y, s.r * 6)
    g.addColorStop(0, `rgba(${s.c},.95)`)
    g.addColorStop(1, `rgba(${s.c},0)`)
    c.fillStyle = g
    c.beginPath(); c.arc(s.x, s.y, s.r * 6, 0, Math.PI * 2); c.fill()
    if (p >= 1) { explode(s); shells.splice(i, 1) }
  }

  for (let i = flashes.length - 1; i >= 0; i--) {
    const f = flashes[i]
    f.t += dt
    const p = f.t / f.max
    if (p >= 1) { flashes.splice(i, 1); continue }
    c.strokeStyle = `rgba(${f.c},${(.5 * (1 - p)).toFixed(3)})`
    c.lineWidth = 2.5 * (1 - p) + .5
    c.beginPath(); c.arc(f.x, f.y, f.r + p * 130, 0, Math.PI * 2); c.stroke()
  }

  for (let i = fragments.length - 1; i >= 0; i--) {
    const f = fragments[i]
    f.x += f.vx * dt; f.y += f.vy * dt
    f.vy += 0.00022 * dt
    f.vx *= 0.994; f.vy *= 0.994
    f.t += dt
    if (f.t >= f.life) { fragments.splice(i, 1); continue }
    const a = Math.max(0, 1 - f.t / f.life)
    const r = f.s * (0.4 + a)
    const g = c.createRadialGradient(f.x, f.y, 0, f.x, f.y, r * 4)
    g.addColorStop(0, `rgba(${f.c},${a.toFixed(3)})`)
    g.addColorStop(.4, `rgba(${f.c},${(a * .4).toFixed(3)})`)
    g.addColorStop(1, `rgba(${f.c},0)`)
    c.fillStyle = g
    c.beginPath(); c.arc(f.x, f.y, r * 4, 0, Math.PI * 2); c.fill()
  }
  c.restore()
}

/** 结契成功：从卡片位置升起数发礼花 */
function burst(rect) {
  if (reduceMotion) return
  const cx = rect ? rect.left + rect.width / 2 : W / 2
  const cy = rect ? rect.top + rect.height / 2 : H / 2
  flashes.push({ x: cx, y: cy, r: 8, max: 180, t: 0, c: '255,214,232' })
  for (let i = 0; i < 5; i++) {
    const tx = cx + rand(-W * .28, W * .28)
    const ty = cy + rand(-H * .24, H * .14)
    shells.push({
      x0: tx + rand(-60, 60), y0: H + 24,
      x: tx, y: H + 24, tx, ty,
      r: rand(2.2, 3.6), c: pick(COLORS),
      t: 0, dur: rand(760, 1180)
    })
  }
}

function onMove(e) {
  if (reduceMotion) return
  const now = performance.now()
  if (now - sparkCd < 55) return
  sparkCd = now
  for (let i = 0; i < 2; i++) {
    motes.push({
      x: e.clientX / W + rand(-.006, .006),
      y: e.clientY / H + rand(-.006, .006),
      z: rand(.6, 1), s: rand(1, 2.4),
      vy: rand(-.055, -.022), ph: rand(0, 6.28),
      c: pick(COLORS), tw: rand(2, 3.5),
      life: 0, max: rand(700, 1200)
    })
  }
}

function onVisibility() {
  if (document.hidden) {
    running = false
    cancelAnimationFrame(raf)
  } else if (!reduceMotion) {
    running = true
    last = performance.now()
    raf = requestAnimationFrame(loop)
  }
}

function loop(now) {
  if (!running) return
  const dt = Math.min(now - last, 40) || 16
  last = now
  drawAmbient(dt, now)
  drawBurst(dt)
  raf = requestAnimationFrame(loop)
}

onMounted(() => {
  seed()
  resize()
  window.addEventListener('resize', resize)
  if (reduceMotion) { drawAmbient(0, 0); return }
  window.addEventListener('pointermove', onMove, { passive: true })
  document.addEventListener('visibilitychange', onVisibility)
  last = performance.now()
  raf = requestAnimationFrame(loop)
})

onBeforeUnmount(() => {
  running = false
  cancelAnimationFrame(raf)
  window.removeEventListener('resize', resize)
  window.removeEventListener('pointermove', onMove)
  document.removeEventListener('visibilitychange', onVisibility)
})

defineExpose({ burst })
</script>

<template>
  <div class="glamour" aria-hidden="true">
    <canvas ref="ambientRef" class="ambient"></canvas>
    <canvas ref="burstRef" class="burst"></canvas>
  </div>
</template>

<style scoped>
/* display:contents 让两个 canvas 直接进入根层叠上下文：
   ambient(z2) 在正文之下，burst(z8) 能盖到卡片(z5)之上。
   若给 .glamour 设 position:fixed 会自建层叠上下文，把 burst 一起困在底层。 */
.glamour{ display:contents; }
.ambient{ position:fixed; inset:0; z-index:2; pointer-events:none; mix-blend-mode:screen; }
/* burst 不用 screen：登录成功时卡片是亮白色，screen 会把烟花"洗没"；
   粒子内部已用 lighter 合成自带辉光，常规混合在亮/暗背景上都清晰可见。 */
.burst{ position:fixed; inset:0; z-index:8; pointer-events:none; }
@media (prefers-reduced-motion: reduce){ .ambient,.burst{ display:none; } }
</style>
