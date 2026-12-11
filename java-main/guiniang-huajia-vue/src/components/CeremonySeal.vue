<script setup>
// 结契法阵：登录/注册卡片背后的描金符文光环，纯 SVG，缓慢分层旋转。
// 只做背景装饰（pointer-events:none），不遮挡卡片交互。
const ticks = Array.from({ length: 36 }, (_, i) => i)
const runes = ['囍', '缘', '契', '誓', '花', '月']
</script>

<template>
  <div class="seal" aria-hidden="true">
    <svg viewBox="0 0 400 400" xmlns="http://www.w3.org/2000/svg">
      <defs>
        <radialGradient id="sealGlow" cx="50%" cy="50%" r="50%">
          <stop offset="0%" stop-color="#FFE6F0" stop-opacity=".34"/>
          <stop offset="55%" stop-color="#F4D58B" stop-opacity=".12"/>
          <stop offset="100%" stop-color="#F4D58B" stop-opacity="0"/>
        </radialGradient>
        <linearGradient id="sealGold" x1="0" y1="0" x2="1" y2="1">
          <stop offset="0%" stop-color="#FCE6B0"/>
          <stop offset="50%" stop-color="#F4D58B"/>
          <stop offset="100%" stop-color="#E7B85A"/>
        </linearGradient>
      </defs>

      <circle cx="200" cy="200" r="190" fill="url(#sealGlow)" class="aura"/>

      <!-- 外圈刻度 -->
      <g class="ring-a">
        <circle cx="200" cy="200" r="178" fill="none" stroke="url(#sealGold)"
                stroke-width="1.4" stroke-dasharray="2 8" opacity=".75"/>
        <circle cx="200" cy="200" r="168" fill="none" stroke="url(#sealGold)"
                stroke-width=".8" opacity=".45"/>
        <line v-for="i in ticks" :key="'t' + i"
              :x1="200 + 168 * Math.cos((i * 10 - 90) * Math.PI / 180)"
              :y1="200 + 168 * Math.sin((i * 10 - 90) * Math.PI / 180)"
              :x2="200 + (i % 3 === 0 ? 156 : 162) * Math.cos((i * 10 - 90) * Math.PI / 180)"
              :y2="200 + (i % 3 === 0 ? 156 : 162) * Math.sin((i * 10 - 90) * Math.PI / 180)"
              stroke="url(#sealGold)" stroke-width="1" opacity=".6"/>
      </g>

      <!-- 符文环，反向旋转 -->
      <g class="ring-b">
        <text v-for="(r, i) in runes" :key="'r' + i"
              :x="200 + 138 * Math.cos((i * 60 - 90) * Math.PI / 180)"
              :y="200 + 138 * Math.sin((i * 60 - 90) * Math.PI / 180)"
              fill="url(#sealGold)" opacity=".72" font-size="20"
              text-anchor="middle" dominant-baseline="central">{{ r }}</text>
      </g>

      <!-- 内圈虚线 + 花瓣 -->
      <g class="ring-c">
        <circle cx="200" cy="200" r="112" fill="none" stroke="url(#sealGold)"
                stroke-width="1" stroke-dasharray="1 6" opacity=".55"/>
        <g v-for="i in 8" :key="'p' + i" :transform="`rotate(${i * 45} 200 200)`">
          <path d="M200 88 C206 100 206 112 200 124 C194 112 194 100 200 88 Z"
                fill="url(#sealGold)" opacity=".4"/>
        </g>
      </g>

      <!-- 交叠双环（婚契意象） -->
      <g class="ring-d">
        <circle cx="182" cy="200" r="70" fill="none" stroke="url(#sealGold)" stroke-width="1.6" opacity=".5"/>
        <circle cx="218" cy="200" r="70" fill="none" stroke="#FF8FB4" stroke-width="1.6" opacity=".45"/>
      </g>
    </svg>
  </div>
</template>

<style scoped>
.seal{
  position:absolute; left:50%; top:50%; width:520px; height:520px;
  transform:translate(-50%,-50%); z-index:1; pointer-events:none;
  opacity:.9; mix-blend-mode:screen;
}
.seal svg{ width:100%; height:100%; display:block; }
.aura{ transform-box:fill-box; transform-origin:center; animation:sealBreathe 6s ease-in-out infinite; }
.ring-a{ transform-box:fill-box; transform-origin:center; animation:sealSpin 60s linear infinite; }
.ring-b{ transform-box:fill-box; transform-origin:center; animation:sealSpin 42s linear infinite reverse; }
.ring-c{ transform-box:fill-box; transform-origin:center; animation:sealSpin 80s linear infinite; }
.ring-d{ transform-box:fill-box; transform-origin:center; animation:sealSpin 100s linear infinite reverse; }
@keyframes sealSpin{ to{ transform:rotate(360deg); } }
@keyframes sealBreathe{ 0%,100%{ opacity:.65; transform:scale(.97);} 50%{ opacity:1; transform:scale(1.04);} }
@media (prefers-reduced-motion: reduce){
  .aura,.ring-a,.ring-b,.ring-c,.ring-d{ animation:none; }
}
</style>
