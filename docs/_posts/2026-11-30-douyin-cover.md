---
title: 给抖音视频创建封面
date: 2026-11-30
tags: [工具, 视频封面]
summary: "做抖音最烦的不是剪视频，是封面：手机上现成的模板要么收费要么丑。干脆在文章里塞了个封面生成器——上传 / 随机 / 贴链接选背景，拖一拖就能调取景，蒙版、文案、头像随便改，Logo 能摆四角、颜色自己挑，一键同时导出 4:3 和 3:4 两张，八套预设总有一款能看~"
---

每次发抖音，视频剪完还要回去做封面。

手机上那些模板 App，好看的都收费，免费的又撞脸，改个字体还得开会员。

索性自己做一个：**选背景 → 配蒙版和文字 → 导出**。竖版 3:4 给抖音，横版 4:3 给西瓜和视频号，一次导出两张。

就用下面这个页面，不用装任何东西。

<div class="dc">
  <div class="dc-stage">
    <canvas
      ref="canvas"
      class="dc-canvas"
      :class="{ 'is-dragging': dragging }"
      @pointerdown="startDrag"
      @pointermove="onDrag"
      @pointerup="endDrag"
      @pointercancel="endDrag"
      @dblclick="resetPan"
    ></canvas>
    <div class="dc-ratio">
      <button :class="{ 'is-on': ratio === 'portrait' }" @click="setRatio('portrait')">3:4 竖版</button>
      <button :class="{ 'is-on': ratio === 'landscape' }" @click="setRatio('landscape')">4:3 横版</button>
    </div>
    <p class="dc-tip dc-tip-center">拖动预览调整取景 · 双击归位 · 导出高清 PNG</p>
  </div>
  <div class="dc-side">
    <section class="dc-block">
      <h4><span>1</span>选背景</h4>
      <div class="dc-row">
        <button class="dc-btn" @click="pickBg">上传图片</button>
        <button class="dc-btn" @click="randomBg">随机来一张</button>
        <button class="dc-btn" @click="openDaily">每日一图</button>
      </div>
      <input ref="bgFile" type="file" accept="image/*" hidden @change="onBgFile" />
      <div class="dc-row">
        <input v-model="url" class="dc-input" placeholder="或者粘贴图片链接 https://…" @keyup.enter="applyUrl" />
        <button class="dc-btn" @click="applyUrl">使用</button>
      </div>
      <p class="dc-tip">链接图需要目标站点允许跨域，否则可以预览但导不出来。</p>
    </section>
    <section class="dc-block">
      <h4><span>2</span>写文案</h4>
      <label class="dc-label">系列（小字）<input v-model="form.series" class="dc-input" /></label>
      <label class="dc-label">进度（中字）<input v-model="form.day" class="dc-input" /></label>
      <label class="dc-label">主标题<input v-model="form.title" class="dc-input" /></label>
      <label class="dc-label">英文副标题<input v-model="form.subtitle" class="dc-input" /></label>
    </section>
    <section class="dc-block">
      <h4><span>3</span>作者与 Logo</h4>
      <div class="dc-row dc-row-avatar">
        <img v-if="avatarSrc" :src="avatarSrc" class="dc-avatar" alt="avatar" />
        <button class="dc-btn" @click="pickAvatar">上传头像</button>
        <label class="dc-check"><input v-model="showAvatar" type="checkbox" /> 显示头像</label>
      </div>
      <label class="dc-label">账号名称<input v-model="form.name" class="dc-input" placeholder="@你的抖音号，留空则不显示" /></label>
      <div class="dc-sub">显示位置</div>
      <div class="dc-pos">
        <button
          v-for="item in positions"
          :key="item.id"
          :class="{ 'is-on': logoPos === item.id }"
          @click="logoPos = item.id"
        >{{ item.name }}</button>
      </div>
      <div class="dc-row dc-row-color">
        <label class="dc-color">
          <input type="color" :value="logoColorValue" @input="logoColor = $event.target.value" />
          <span>名字颜色</span>
        </label>
        <button class="dc-btn dc-btn-mini" @click="logoColor = ''">跟随预设</button>
      </div>
      <input ref="avatarFile" type="file" accept="image/*" hidden @change="onAvatarFile" />
    </section>
    <section class="dc-block">
      <h4><span>4</span>挑一套预设</h4>
      <div class="dc-presets">
        <button
          v-for="item in presets"
          :key="item.id"
          class="dc-preset"
          :class="{ 'is-on': item.id === presetId }"
          @click="presetId = item.id"
        >
          <i class="dc-swatch" :style="{ background: item.swatch }"></i>
          <b>{{ item.name }}</b>
          <em>{{ item.hint }}</em>
        </button>
      </div>
    </section>
    <section class="dc-block">
      <h4><span>5</span>导出</h4>
      <button class="dc-btn dc-btn-main" @click="exportOne(ratio, $event)">导出当前比例（{{ ratios[ratio].label }}）</button>
      <div class="dc-row">
        <button class="dc-btn dc-btn-ghost" @click="exportOne('landscape', $event)">只导 4:3</button>
        <button class="dc-btn dc-btn-ghost" @click="exportOne('portrait', $event)">只导 3:4</button>
        <button class="dc-btn dc-btn-ghost" @click="exportBoth($event)">两张一起</button>
      </div>
      <p class="dc-tip">浏览器可能拦连续下载，只存了一张就再点一次。</p>
    </section>
  </div>

  <div v-if="dailyOpen" class="dc-modal" @click.self="closeDaily">
    <div class="dc-modal-panel">
      <div class="dc-modal-head">
        <h3>每日一图</h3>
        <button class="dc-modal-x" title="关闭" @click="closeDaily">×</button>
      </div>
      <div v-if="dailyLoading" class="dc-modal-state">正在加载 Bing 壁纸…</div>
      <div v-else-if="dailyError" class="dc-modal-state">
        <span>{{ dailyError }}</span>
        <button class="dc-btn" @click="fetchDaily">重试</button>
      </div>
      <div v-else class="dc-daily-grid">
        <button
          v-for="(item, index) in dailyList"
          :key="item.date"
          class="dc-daily-item"
          :class="{ 'is-on': index === dailyPick }"
          @click="pickDaily(index)"
          @dblclick="pickDaily(index); confirmDaily()"
        >
          <img :src="thumbOf(item)" :alt="item.date" />
          <span class="dc-daily-date">{{ item.date }}</span>
          <span v-if="index === dailyPick" class="dc-daily-check">✓</span>
        </button>
      </div>
      <div class="dc-modal-foot">
        <p class="dc-daily-copy">{{ dailyCopyright }}</p>
        <div class="dc-modal-actions">
          <button class="dc-btn dc-btn-ghost" @click="closeDaily">取消</button>
          <button class="dc-btn dc-btn-main dc-modal-ok" :disabled="dailyPick < 0" @click="confirmDaily">使用这张</button>
        </div>
      </div>
    </div>
  </div>
</div>

## 怎么用

1. **背景**：手机相册里的图直接「上传图片」；不想找图就点「随机来一张」，从 picsum 图库里抽；点「每日一图」还能从 Bing 壁纸里挑（打开页面时默认就是最近一期的那张）；也可以把网上的图片链接贴进去。载入后在预览图上按住拖动，就能改背景的取景范围，双击画面归位。
2. **文案**：四行分别是系列名、进度、主标题、英文副标题，留空就不画，长标题会自动缩小。
3. **头像和名字**：默认用我的头像，换成自己的就行；「显示位置」可以选左上 / 右上 / 左下 / 右下，默认左下；下面的「账号名称」会显示在头像旁边，留空则不显示，名字太长会自动压缩；名字颜色默认跟着预设走，点色块能自己改，想变回去点「跟随预设」。
4. **样式**：八套预设在蒙版、字体和配色上各不相同，点一下立刻换；默认的水墨侠影就是开头那张参考图。
5. **导出**：竖版 810×1080，横版 1080×810，都是 PNG。

## 为什么两张分开导

抖音封面是 3:4 竖图，西瓜视频和视频号要 4:3，同一张背景裁两次，文字排版会全乱。

所以这里不是裁图，而是**按比例重新排一遍**：字号相对短边计算，横版整体缩到 0.88，保证两种比例下文字都不会顶到边。

导出时按各自的尺寸重新画一遍（810×1080 / 1080×810），不是把预览图放大，所以不会糊。

## 几个实现上的坑

**Canvas 没有字距**。CSS 的 \`letter-spacing\` 在 canvas 里不存在，只能一个字一个字画：先全部量一遍宽度，再算出起始 x，逐字 \`fillText\`。标题那种夸张的字距就是这么做出来的。

**背景要等比铺满**。\`drawImage\` 直接拉伸会变形，所以按 cover 的思路先算出绘制尺寸，居中之后再叠加拖动偏移。

**拖动记的是比例，不是像素**。存的是「图比画布多出来的那部分用掉了百分之几」，所以 3:4 拖好的取景，切到 4:3 也不会突然跑偏；某个方向上图没有余量时，那个方向就锁住不动。

**字体可能还没加载**。自定义中文字体是异步的，首次绘制会用 fallback，等 \`document.fonts.ready\` 之后再重画一次才准。

**跨域图会污染画布**。远程图片加载时带了 \`crossOrigin="anonymous"\`，但对方不返回 CORS 头的话，\`toDataURL\` 会直接抛错——这种情况下只能下载图再用「上传图片」。

**同时下载两张会被拦**。连续触发两次 \`a.click()\`，Chrome 只放行第一张，所以「两张一起」中间隔了 400ms，仍然可能被拦，需要点允许。

<tongji/>

<comment/>

<script>
const RATIOS = {
  portrait: { label: '3:4', w: 810, h: 1080 },
  landscape: { label: '4:3', w: 1080, h: 810 },
}

const PRESETS = [
  {
    id: 'wuxia',
    name: '水墨侠影',
    hint: '墨色横带 · 手写体',
    swatch: 'linear-gradient(135deg, #1b2a2a 0%, #6fa7a1 100%)',
    color: '#ffffff',
    subColor: '#ffffff',
    accent: 'rgba(255, 255, 255, 0.82)',
    font: "'KaiTi', 'Kaiti SC', 'STKaiti', 'LXGW WenKai Screen R', serif",
    subFont: 'italic {size}px "Times New Roman", Georgia, serif',
    titleWeight: 500,
    letter: 0.5,
    titleLetter: 0.14,
    align: 'center',
    divider: true,
    overlay: { type: 'band', top: 0.12, bottom: 0.88, alpha: 0.36 },
    shadow: 'rgba(0, 0, 0, 0.45)',
    avatarBorder: 'rgba(255, 255, 255, 0.92)',
    avatarBg: 'rgba(255, 255, 255, 0.9)',
    zone: [0.14, 0.8],
  },
  {
    id: 'cinematic',
    name: '暗场字幕',
    hint: '底部压暗 · 左对齐',
    swatch: 'linear-gradient(135deg, #0d1114 0%, #46545c 100%)',
    color: '#ffffff',
    subColor: 'rgba(255, 255, 255, 0.68)',
    accent: 'rgba(255, 255, 255, 0.42)',
    font: "'PingFang SC', 'Microsoft YaHei', 'Helvetica Neue', sans-serif",
    subFont: 'italic {size}px Georgia, "Times New Roman", serif',
    titleWeight: 800,
    letter: 0.18,
    titleLetter: 0.02,
    titleSize: 0.17,
    align: 'left',
    divider: true,
    dividerWidth: 0.2,
    overlay: { type: 'bottom', alpha: 0.94 },
    shadow: 'rgba(0, 0, 0, 0.55)',
    avatarBorder: 'rgba(255, 255, 255, 0.9)',
    avatarBg: 'rgba(255, 255, 255, 0.85)',
    zone: [0.42, 0.79],
  },
  {
    id: 'side',
    name: '侧栏大字',
    hint: '左侧压暗 · 宋体',
    swatch: 'linear-gradient(135deg, #191713 0%, #c8a06a 100%)',
    color: '#fdf5e6',
    subColor: 'rgba(253, 245, 230, 0.66)',
    accent: '#dcae66',
    font: "'Songti SC', 'STSong', 'SimSun', serif",
    subFont: 'italic {size}px "Times New Roman", Georgia, serif',
    titleWeight: 700,
    letter: 0.26,
    titleLetter: 0.06,
    titleSize: 0.165,
    align: 'left',
    divider: true,
    dividerWidth: 0.16,
    overlay: { type: 'side', alpha: 0.86 },
    shadow: 'rgba(0, 0, 0, 0.5)',
    avatarBorder: 'rgba(220, 174, 102, 0.9)',
    avatarBg: 'rgba(28, 24, 18, 0.55)',
    zone: [0.36, 0.8],
  },
  {
    id: 'soft',
    name: '柔光米白',
    hint: '通透明亮 · 居中',
    swatch: 'linear-gradient(135deg, #fdfaf4 0%, #e4d8c4 100%)',
    color: '#3a352e',
    subColor: 'rgba(58, 53, 46, 0.6)',
    accent: 'rgba(58, 53, 46, 0.22)',
    font: "'PingFang SC', 'Microsoft YaHei', sans-serif",
    subFont: 'italic {size}px Georgia, "Times New Roman", serif',
    titleWeight: 700,
    letter: 0.34,
    titleLetter: 0.05,
    titleSize: 0.145,
    align: 'center',
    divider: true,
    dividerWidth: 0.44,
    overlay: { type: 'wash', alpha: 0.24, tint: 'rgba(255, 252, 246, 0.28)' },
    shadow: '',
    avatarBorder: 'rgba(58, 53, 46, 0.14)',
    avatarBg: '#ffffff',
    zone: [0.36, 0.79],
  },
  {
    id: 'duotone',
    name: '冷调电影',
    hint: '蓝调调色 · 电影感',
    swatch: 'linear-gradient(135deg, #1b2f5e 0%, #7ba0d8 100%)',
    color: '#f2f6ff',
    subColor: 'rgba(226, 236, 255, 0.7)',
    accent: 'rgba(170, 196, 255, 0.6)',
    font: "'PingFang SC', 'Microsoft YaHei', sans-serif",
    subFont: 'italic {size}px Georgia, "Times New Roman", serif',
    titleWeight: 700,
    letter: 0.3,
    titleLetter: 0.04,
    titleSize: 0.155,
    align: 'center',
    divider: true,
    dividerWidth: 0.28,
    overlay: { type: 'colorGrade', from: 'rgba(92, 134, 206, 1)', to: 'rgba(30, 52, 108, 1)', alpha: 0.7 },
    shadow: 'rgba(8, 16, 38, 0.55)',
    avatarBorder: 'rgba(180, 205, 255, 0.9)',
    avatarBg: 'rgba(12, 20, 40, 0.6)',
    zone: [0.32, 0.79],
  },
  {
    id: 'film',
    name: '暖橘胶片',
    hint: '暖调胶片 · 居中',
    swatch: 'linear-gradient(135deg, #2b1a12 0%, #e08b46 100%)',
    color: '#fff3e2',
    subColor: 'rgba(255, 243, 226, 0.68)',
    accent: 'rgba(255, 214, 170, 0.62)',
    font: "'PingFang SC', 'Microsoft YaHei', sans-serif",
    subFont: 'italic {size}px Georgia, "Times New Roman", serif',
    titleWeight: 700,
    letter: 0.3,
    titleLetter: 0.05,
    titleSize: 0.15,
    align: 'center',
    divider: true,
    dividerWidth: 0.3,
    overlay: { type: 'warm', from: 'rgba(122, 68, 30, 1)', to: 'rgba(26, 14, 8, 1)', alpha: 0.55 },
    shadow: 'rgba(40, 18, 6, 0.5)',
    avatarBorder: 'rgba(255, 220, 180, 0.9)',
    avatarBg: 'rgba(40, 24, 14, 0.55)',
    zone: [0.34, 0.78],
  },
  {
    id: 'gold',
    name: '黑金锐字',
    hint: '黑场压暗 · 金字',
    swatch: 'linear-gradient(135deg, #0c0c0c 0%, #c9a227 100%)',
    color: '#f2d79b',
    subColor: 'rgba(242, 215, 155, 0.62)',
    accent: 'rgba(201, 162, 39, 0.85)',
    font: "'Songti SC', 'STSong', 'SimSun', serif",
    subFont: 'italic {size}px "Times New Roman", Georgia, serif',
    titleWeight: 700,
    letter: 0.24,
    titleLetter: 0.08,
    titleSize: 0.155,
    align: 'center',
    divider: true,
    dividerWidth: 0.22,
    overlay: { type: 'bottom', alpha: 0.96 },
    shadow: 'rgba(0, 0, 0, 0.75)',
    avatarBorder: 'rgba(201, 162, 39, 0.95)',
    avatarBg: 'rgba(12, 12, 12, 0.7)',
    zone: [0.4, 0.78],
  },
  {
    id: 'mint',
    name: '晨雾青绿',
    hint: '清透薄雾 · 居中',
    swatch: 'linear-gradient(135deg, #f2f7f1 0%, #b7d3c2 100%)',
    color: '#1f3a32',
    subColor: 'rgba(31, 58, 50, 0.62)',
    accent: 'rgba(31, 58, 50, 0.25)',
    font: "'PingFang SC', 'Microsoft YaHei', sans-serif",
    subFont: 'italic {size}px Georgia, "Times New Roman", serif',
    titleWeight: 700,
    letter: 0.32,
    titleLetter: 0.05,
    titleSize: 0.145,
    align: 'center',
    divider: true,
    dividerWidth: 0.4,
    overlay: { type: 'wash', alpha: 0.26, tint: 'rgba(236, 246, 240, 0.32)' },
    shadow: '',
    avatarBorder: 'rgba(31, 58, 50, 0.16)',
    avatarBg: '#ffffff',
    zone: [0.36, 0.79],
  },
]
const RANDOM_POOL = [
  'https://picsum.photos/900/383?random=1',
  'https://picsum.photos/900/383?random=2',
  'https://picsum.photos/900/383?random=3',
]

const DAILY_API = 'https://bing.liushen.fun/picture/index.json'
const DAILY_HOST = 'https://bing.liushen.fun'

function clamp(v, min, max) {
  return Math.min(max, Math.max(min, v))
}

function loadImage(src) {
  return new Promise(function (resolve, reject) {
    const img = new Image()
    if (/^https?:/i.test(src)) img.crossOrigin = 'anonymous'
    img.onload = function () { resolve(img) }
    img.onerror = function () { reject(new Error('image load failed: ' + src)) }
    img.src = src
  })
}

function drawCover(ctx, img, x, y, w, h, panX, panY) {
  const scale = Math.max(w / img.width, h / img.height)
  const dw = img.width * scale
  const dh = img.height * scale
  const extraX = dw - w
  const extraY = dh - h
  const dx = x - extraX / 2 + (panX || 0) * (extraX / 2)
  const dy = y - extraY / 2 + (panY || 0) * (extraY / 2)
  ctx.drawImage(img, dx, dy, dw, dh)
}

function drawSpacedRow(ctx, row, x, y, align, maxWidth, base) {
  let size = row.size * base
  const chars = Array.from(row.text)
  const spacingFor = function (s) { return row.spacing * s }
  const measure = function () {
    ctx.font = row.font.replace('{size}', size)
    const widths = chars.map(function (c) { return ctx.measureText(c).width })
    const spacing = spacingFor(size)
    const total = widths.reduce(function (a, b) { return a + b }, 0) + spacing * (chars.length - 1)
    return { widths: widths, spacing: spacing, total: total }
  }
  let m = measure()
  if (maxWidth && m.total > maxWidth) {
    size = size * (maxWidth / m.total)
    m = measure()
  }
  let cursor = align === 'center' ? x - m.total / 2 : x
  ctx.textAlign = 'center'
  ctx.textBaseline = 'middle'
  for (let i = 0; i < chars.length; i++) {
    ctx.fillText(chars[i], cursor + m.widths[i] / 2, y)
    cursor += m.widths[i] + m.spacing
  }
}

export default {
  data() {
    return {
      ratios: RATIOS,
      presets: PRESETS,
      presetId: 'wuxia',
      ratio: 'portrait',
      bgSrc: '',
      bgImage: null,
      avatarSrc: '/images/my-avatar2.webp',
      avatarImage: null,
      showAvatar: true,
      url: '',
      dailyOpen: false,
      dailyLoading: false,
      dailyError: '',
      dailyList: [],
      dailyPick: -1,
      loading: false,
      positions: [
        { id: 'tl', name: '左上' },
        { id: 'tr', name: '右上' },
        { id: 'bl', name: '左下' },
        { id: 'br', name: '右下' },
      ],
      logoPos: 'bl',
      logoColor: '',
      dragging: false,
      dragLast: { x: 0, y: 0 },
      pan: { x: 0, y: 0 },
      form: {
        series: '小皮咖抖音封面系列教程',
        day: '第 1 期',
        title: '给抖音视频创建封面',
        name: '@小皮咖',
        subtitle: 'Create a cover for a Douyin video',
      },
    }
  },
  watch: {
    ratio() { this.sizeCanvas() },
    presetId() { this.paintPreview() },
    showAvatar() { this.paintPreview() },
    logoPos() { this.paintPreview() },
    logoColor() { this.paintPreview() },
    form: {
      deep: true,
      handler() { this.paintPreview() },
    },
  },
  mounted() {
    if (typeof window === 'undefined') return
    this.loadDefaultBg()
    this.loadAvatar(this.avatarSrc)
    this.onKeydown = (event) => {
      if (event.key === 'Escape' && this.dailyOpen) this.closeDaily()
    }
    window.addEventListener('keydown', this.onKeydown)
    this.$nextTick(() => this.sizeCanvas())
    if (document.fonts && document.fonts.ready) {
      document.fonts.ready.then(() => this.paintPreview())
    }
  },
  beforeDestroy() {
    if (typeof window !== 'undefined' && this.onKeydown) {
      window.removeEventListener('keydown', this.onKeydown)
    }
  },
  computed: {
    dailyCopyright() {
      const item = this.dailyList[this.dailyPick]
      return item ? item.copyright : ''
    },
    presetColor() {
      return this.currentPreset().color
    },
    logoColorValue() {
      return this.logoColor || this.presetColor
    },
  },
  methods: {
    setRatio(key) {
      this.ratio = key
    },
    currentPreset() {
      return this.presets.filter((p) => p.id === this.presetId)[0] || this.presets[0]
    },
    bgMetrics() {
      const canvas = this.$refs.canvas
      const img = this.bgImage
      if (!canvas || !canvas.width || !img) return { extraX: 0, extraY: 0 }
      const scale = Math.max(canvas.width / img.width, canvas.height / img.height)
      return {
        extraX: Math.max(0, img.width * scale - canvas.width),
        extraY: Math.max(0, img.height * scale - canvas.height),
      }
    },
    startDrag(event) {
      if (!this.bgImage || (event.button !== undefined && event.button !== 0)) return
      this.dragging = true
      this.dragLast = { x: event.clientX, y: event.clientY }
      if (event.currentTarget && event.currentTarget.setPointerCapture) {
        try { event.currentTarget.setPointerCapture(event.pointerId) } catch (err) {}
      }
    },
    onDrag(event) {
      if (!this.dragging || !this.bgImage) return
      const canvas = this.$refs.canvas
      if (!canvas) return
      const rect = canvas.getBoundingClientRect()
      if (!rect.width) return
      const k = canvas.width / rect.width
      const info = this.bgMetrics()
      const dx = (event.clientX - this.dragLast.x) * k
      const dy = (event.clientY - this.dragLast.y) * k
      this.dragLast = { x: event.clientX, y: event.clientY }
      this.pan = {
        x: info.extraX > 0 ? clamp(this.pan.x + (dx * 2) / info.extraX, -1, 1) : this.pan.x,
        y: info.extraY > 0 ? clamp(this.pan.y + (dy * 2) / info.extraY, -1, 1) : this.pan.y,
      }
      this.paintPreview()
    },
    endDrag(event) {
      this.dragging = false
      if (event && event.currentTarget && event.currentTarget.releasePointerCapture) {
        try { event.currentTarget.releasePointerCapture(event.pointerId) } catch (err) {}
      }
    },
    resetPan() {
      this.pan = { x: 0, y: 0 }
      this.paintPreview()
    },
    pickBg() {
      this.$refs.bgFile.click()
    },
    pickAvatar() {
      this.$refs.avatarFile.click()
    },
    onBgFile(event) {
      const file = event.target.files && event.target.files[0]
      if (!file) return
      this.bgSrc = URL.createObjectURL(file)
      this.loadBg(this.bgSrc)
      event.target.value = ''
    },
    onAvatarFile(event) {
      const file = event.target.files && event.target.files[0]
      if (!file) return
      this.avatarSrc = URL.createObjectURL(file)
      this.loadAvatar(this.avatarSrc)
      event.target.value = ''
    },
    randomBg() {
      const pool = RANDOM_POOL.filter((src) => src !== this.bgSrc)
      this.bgSrc = pool[Math.floor(Math.random() * pool.length)]
      this.loadBg(this.bgSrc)
    },
    applyUrl() {
      const src = (this.url || '').trim()
      if (!src) return
      if (!/^(https?:)?\/\//i.test(src)) {
        this.toast('链接要以 http:// 或 https:// 开头')
        return
      }
      this.bgSrc = src
      this.loadBg(src)
    },
    openDaily() {
      this.dailyOpen = true
      if (!this.dailyList.length && !this.dailyLoading) this.fetchDaily()
    },
    closeDaily() {
      this.dailyOpen = false
    },
    loadDefaultBg() {
      fetch(DAILY_API)
        .then((res) => {
          if (!res.ok) throw new Error('http ' + res.status)
          return res.json()
        })
        .then((list) => {
          if (!Array.isArray(list) || !list.length) throw new Error('empty')
          this.dailyList = list.slice(0, 12)
          if (this.dailyPick < 0) this.dailyPick = 0
          this.bgSrc = DAILY_HOST + this.dailyList[0].path
          this.loadBg(this.bgSrc)
        })
        .catch(() => {
          this.toast('默认背景加载失败，可点「每日一图」或上传图片')
        })
    },
    fetchDaily() {
      this.dailyLoading = true
      this.dailyError = ''
      fetch(DAILY_API)
        .then((res) => {
          if (!res.ok) throw new Error('http ' + res.status)
          return res.json()
        })
        .then((list) => {
          this.dailyList = (Array.isArray(list) ? list : []).slice(0, 12)
          this.dailyLoading = false
          if (this.dailyPick < 0 && this.dailyList.length) this.dailyPick = 0
        })
        .catch(() => {
          this.dailyLoading = false
          this.dailyError = '每日一图加载失败，检查网络后重试'
        })
    },
    thumbOf(item) {
      const sep = item.url && item.url.indexOf('?') >= 0 ? '&' : '?'
      return item.url + sep + 'w=480&h=270&c=7&rs=1&p=0'
    },
    pickDaily(index) {
      this.dailyPick = index
    },
    confirmDaily() {
      const item = this.dailyList[this.dailyPick]
      if (!item) return
      this.bgSrc = DAILY_HOST + item.path
      this.loadBg(this.bgSrc)
      this.closeDaily()
    },
    loadBg(src) {
      this.loading = true
      const self = this
      loadImage(src)
        .then(function (img) {
          self.bgImage = img
          self.loading = false
          self.pan = { x: 0, y: 0 }
          self.paintPreview()
        })
        .catch(function () {
          self.loading = false
          self.toast('这张图加载失败，换一张试试')
        })
    },
    loadAvatar(src) {
      const self = this
      loadImage(src)
        .then(function (img) {
          self.avatarImage = img
          self.paintPreview()
        })
        .catch(function () {})
    },
    toast(msg) {
      if (this.$message) this.$message({ message: msg, type: 'warning' })
      else console.warn(msg)
    },
    sizeCanvas() {
      const canvas = this.$refs.canvas
      if (!canvas) return
      const spec = this.ratios[this.ratio]
      canvas.width = spec.w
      canvas.height = spec.h
      this.paintPreview()
    },
    paintPreview() {
      const canvas = this.$refs.canvas
      if (!canvas || !canvas.width) return
      const spec = this.ratios[this.ratio]
      this.paint(canvas.getContext('2d'), spec.w, spec.h)
    },
    paint(ctx, W, H) {
      const preset = this.currentPreset()
      const base = Math.min(W, H) * (W > H ? 0.88 : 1)

      ctx.clearRect(0, 0, W, H)
      ctx.fillStyle = '#101417'
      ctx.fillRect(0, 0, W, H)
      if (this.bgImage) drawCover(ctx, this.bgImage, 0, 0, W, H, this.pan.x, this.pan.y)

      this.paintOverlay(ctx, W, H, preset)
      this.paintText(ctx, W, H, preset, base)
      this.paintAuthor(ctx, W, H, preset, base)
    },
    paintOverlay(ctx, W, H, preset) {
      const overlay = preset.overlay
      let grad

      if (overlay.type === 'band') {
        const y0 = H * overlay.top
        const y1 = H * overlay.bottom
        grad = ctx.createLinearGradient(0, y0, 0, y1)
        grad.addColorStop(0, 'rgba(10, 14, 16, 0)')
        grad.addColorStop(0.1, 'rgba(10, 14, 16, ' + overlay.alpha + ')')
        grad.addColorStop(0.9, 'rgba(10, 14, 16, ' + overlay.alpha + ')')
        grad.addColorStop(1, 'rgba(10, 14, 16, 0)')
        ctx.fillStyle = grad
        ctx.fillRect(0, y0, W, y1 - y0)
        return
      }

      if (overlay.type === 'bottom') {
        grad = ctx.createLinearGradient(0, 0, 0, H)
        grad.addColorStop(0, 'rgba(8, 10, 12, 0)')
        grad.addColorStop(0.38, 'rgba(8, 10, 12, ' + overlay.alpha * 0.45 + ')')
        grad.addColorStop(0.72, 'rgba(8, 10, 12, ' + overlay.alpha * 0.88 + ')')
        grad.addColorStop(1, 'rgba(8, 10, 12, ' + overlay.alpha + ')')
        ctx.fillStyle = grad
        ctx.fillRect(0, 0, W, H)
        return
      }

      if (overlay.type === 'side') {
        grad = ctx.createLinearGradient(0, 0, W * 0.74, 0)
        grad.addColorStop(0, 'rgba(8, 10, 10, ' + overlay.alpha + ')')
        grad.addColorStop(0.5, 'rgba(8, 10, 10, ' + overlay.alpha * 0.5 + ')')
        grad.addColorStop(1, 'rgba(8, 10, 10, 0)')
        ctx.fillStyle = grad
        ctx.fillRect(0, 0, W, H)
        grad = ctx.createLinearGradient(0, H * 0.55, 0, H)
        grad.addColorStop(0, 'rgba(8, 10, 10, 0)')
        grad.addColorStop(1, 'rgba(8, 10, 10, 0.45)')
        ctx.fillStyle = grad
        ctx.fillRect(0, H * 0.55, W, H * 0.45)
        return
      }

      if (overlay.type === 'colorGrade') {
        ctx.save()
        ctx.globalCompositeOperation = 'color'
        grad = ctx.createLinearGradient(0, 0, 0, H)
        grad.addColorStop(0, overlay.from)
        grad.addColorStop(1, overlay.to)
        ctx.fillStyle = grad
        ctx.fillRect(0, 0, W, H)
        ctx.restore()
        grad = ctx.createLinearGradient(0, H * 0.4, 0, H)
        grad.addColorStop(0, 'rgba(8, 14, 32, 0)')
        grad.addColorStop(1, 'rgba(8, 14, 32, ' + overlay.alpha + ')')
        ctx.fillStyle = grad
        ctx.fillRect(0, H * 0.3, W, H * 0.7)
        return
      }

      if (overlay.type === 'warm') {
        ctx.save()
        ctx.globalCompositeOperation = 'color'
        grad = ctx.createLinearGradient(0, 0, 0, H)
        grad.addColorStop(0, overlay.from)
        grad.addColorStop(1, overlay.to)
        ctx.fillStyle = grad
        ctx.fillRect(0, 0, W, H)
        ctx.restore()
        grad = ctx.createLinearGradient(0, 0, 0, H)
        grad.addColorStop(0, 'rgba(30, 14, 4, 0.3)')
        grad.addColorStop(0.5, 'rgba(30, 14, 4, 0.04)')
        grad.addColorStop(1, 'rgba(30, 14, 4, ' + overlay.alpha + ')')
        ctx.fillStyle = grad
        ctx.fillRect(0, 0, W, H)
        return
      }

      ctx.fillStyle = overlay.tint || 'rgba(255, 252, 246, ' + overlay.alpha + ')'
      ctx.fillRect(0, 0, W, H)
      grad = ctx.createLinearGradient(0, H * 0.34, 0, H * 0.82)
      grad.addColorStop(0, 'rgba(255, 255, 255, 0)')
      grad.addColorStop(1, 'rgba(255, 255, 255, 0.72)')
      ctx.fillStyle = grad
      ctx.fillRect(0, H * 0.3, W, H * 0.7)
    },
    paintText(ctx, W, H, preset, base) {
      const left = W * 0.09
      const centerX = preset.align === 'left' ? left : W / 2
      const maxWidth = W * (preset.align === 'left' ? 0.72 : 0.86)
      const rows = []
      const cnFont = function (weight) {
        return weight + ' {size}px ' + preset.font
      }

      if (this.form.series) {
        rows.push({ text: this.form.series, size: 0.058, spacing: preset.letter, font: cnFont(400) })
      }
      if (this.form.day) {
        rows.push({ text: this.form.day, size: 0.072, spacing: preset.letter * 0.9, font: cnFont(400) })
      }
      if (this.form.title) {
        rows.push({ text: this.form.title, size: preset.titleSize || 0.15, spacing: preset.titleLetter, font: cnFont(preset.titleWeight) })
      }
      if (preset.divider) rows.push({ divider: true, height: 0.05 })
      if (this.form.subtitle) {
        rows.push({ text: this.form.subtitle, size: 0.062, spacing: 0.03, font: preset.subFont })
      }
      if (!rows.length) return

      const gap = base * 0.016
      let total = 0
      rows.forEach(function (row) {
        total += row.divider ? row.height * base : row.size * base * 1.25
      })
      total += gap * (rows.length - 1)

      const zoneCenter = H * (preset.zone[0] + preset.zone[1]) / 2
      const logoTop = this.logoPos === 'tl' || this.logoPos === 'tr'
      let y = zoneCenter - total / 2
      // 别压到角落的头像和名字
      if (logoTop) {
        if (y < H * 0.22) y = H * 0.22
      } else {
        const bottomLimit = H * 0.76 - total
        if (y > bottomLimit) y = bottomLimit
      }
      if (y < H * 0.04) y = H * 0.04
      if (y + total > H * 0.96) y = H * 0.96 - total

      ctx.save()
      if (preset.shadow) {
        ctx.shadowColor = preset.shadow
        ctx.shadowBlur = base * 0.014
        ctx.shadowOffsetY = base * 0.004
      }
      for (let i = 0; i < rows.length; i++) {
        const row = rows[i]
        if (row.divider) {
          const lineY = y + (row.height * base) / 2
          const lineW = Math.min(W * (preset.dividerWidth || 0.66), base * 0.9)
          const x0 = preset.align === 'left' ? left : W / 2 - lineW / 2
          ctx.beginPath()
          ctx.strokeStyle = preset.accent
          ctx.lineWidth = Math.max(1.5, base * 0.0022)
          ctx.moveTo(x0, lineY)
          ctx.lineTo(x0 + lineW, lineY)
          ctx.stroke()
          y += row.height * base + gap
          continue
        }
        const rowHeight = row.size * base * 1.25
        ctx.fillStyle = row.font === preset.subFont ? preset.subColor : preset.color
        drawSpacedRow(ctx, row, centerX, y + rowHeight / 2, preset.align === 'left' ? 'left' : 'center', maxWidth, base)
        y += rowHeight + gap
      }
      ctx.restore()
    },
    paintAuthor(ctx, W, H, preset, base) {
      const hasAvatar = this.showAvatar && this.avatarImage
      const name = (this.form.name || '').trim()
      if (!hasAvatar && !name) return

      const radius = base * 0.1
      const pad = base * 0.038
      const margin = W * 0.06
      const onLeft = this.logoPos === 'tl' || this.logoPos === 'bl'
      const onTop = this.logoPos === 'tl' || this.logoPos === 'tr'
      const cx = onLeft ? margin + radius : W - margin - radius
      const cy = onTop ? radius + pad : H - radius - pad

      if (hasAvatar) {
        ctx.save()
        ctx.beginPath()
        ctx.arc(cx, cy, radius, 0, Math.PI * 2)
        ctx.closePath()
        ctx.fillStyle = preset.avatarBg
        ctx.fill()
        ctx.save()
        ctx.clip()
        drawCover(ctx, this.avatarImage, cx - radius, cy - radius, radius * 2, radius * 2)
        ctx.restore()
        ctx.beginPath()
        ctx.arc(cx, cy, radius, 0, Math.PI * 2)
        ctx.strokeStyle = preset.avatarBorder
        ctx.lineWidth = Math.max(3, radius * 0.08)
        ctx.stroke()
        ctx.restore()
      }

      if (!name) return
      const gap = base * 0.028
      const nameX = onLeft ? cx + radius + gap : cx - radius - gap
      const maxWidth = onLeft ? W * 0.94 - nameX : nameX - W * 0.06
      ctx.save()
      if (preset.shadow) {
        ctx.shadowColor = preset.shadow
        ctx.shadowBlur = base * 0.018
        ctx.shadowOffsetY = base * 0.003
      }
      ctx.fillStyle = this.logoColor || preset.color
      ctx.font = '600 ' + Math.round(radius * 0.56) + 'px ' + preset.font
      ctx.textAlign = onLeft ? 'left' : 'right'
      ctx.textBaseline = 'middle'
      ctx.fillText(name, nameX, cy, maxWidth)
      ctx.restore()
    },
    buildCanvas(key) {
      const spec = this.ratios[key]
      const canvas = document.createElement('canvas')
      canvas.width = spec.w
      canvas.height = spec.h
      this.paint(canvas.getContext('2d'), spec.w, spec.h)
      return canvas
    },
    exportOne(key, event) {
      if (event && event.currentTarget) event.currentTarget.blur()
      if (!this.bgImage) {
        this.toast('先选一张背景图')
        return
      }
      let dataUrl = ''
      try {
        dataUrl = this.buildCanvas(key).toDataURL('image/png')
      } catch (err) {
        this.toast('这张图跨域受限，导不出来，请下载后上传')
        return
      }
      const link = document.createElement('a')
      link.href = dataUrl
      link.download = 'douyin-cover-' + this.ratios[key].label.replace(':', 'x') + '.png'
      document.body.appendChild(link)
      link.click()
      link.remove()
    },
    exportBoth(event) {
      if (event && event.currentTarget) event.currentTarget.blur()
      this.exportOne('landscape')
      const self = this
      setTimeout(function () { self.exportOne('portrait') }, 400)
    },
  },
}
</script>

<style scoped>
.dc {
  display: grid;
  grid-template-columns: minmax(0, 360px) minmax(0, 1fr);
  gap: 26px;
  align-items: start;
  margin: 28px 0 10px;
}
.dc-stage {
  position: sticky;
  top: 86px;
  padding: 12px 12px 10px;
  background: #f5f2ea;
  border: 1px solid #e7e1d4;
  border-radius: 14px;
}
.dc-canvas {
  display: block;
  width: 100%;
  height: auto;
  border-radius: 8px;
  background: #101417;
  box-shadow: 0 8px 26px rgba(0, 0, 0, 0.16);
  cursor: grab;
  touch-action: none;
  -webkit-user-select: none;
  user-select: none;
}
.dc-canvas.is-dragging {
  cursor: grabbing;
}
.dc-ratio {
  display: flex;
  gap: 8px;
  margin-top: 10px;
  margin-bottom: 10px;
}
.dc-ratio button {
  flex: 1;
  padding: 7px 0;
  font-size: 13px;
  color: #5c5a52;
  background: #fff;
  border: 1px solid #e2dccd;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.18s;
}
.dc-ratio button.is-on {
  color: #fff;
  background: #2f6f68;
  border-color: #2f6f68;
}
.dc-side {
  min-width: 0;
}
.dc-block {
  padding: 16px 18px;
  margin-bottom: 14px;
  background: #fff;
  border: 1px solid #ece7dc;
  border-radius: 12px;
}
.dc-block h4 {
  display: flex;
  align-items: center;
  gap: 8px;
  margin: 0 0 12px;
  font-size: 15px;
  font-weight: 600;
  color: #2b2b2b;
}
.dc-block h4 span {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 20px;
  height: 20px;
  font-size: 12px;
  color: #fff;
  background: #2f6f68;
  border-radius: 50%;
}
.dc-row {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 8px;
}
.dc-row:last-child {
  margin-bottom: 0;
}
.dc-row-avatar {
  align-items: center;
}
.dc-btn {
  padding: 8px 15px;
  font-size: 13px;
  color: #2f6f68;
  background: #f0f6f4;
  border: 1px solid #cfe3de;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.18s;
}
.dc-btn:hover {
  background: #e2efeb;
}
.dc-btn-mini {
  padding: 6px 12px;
  font-size: 12px;
}
.dc-btn-main {
  width: 100%;
  margin-bottom: 8px;
  color: #fff;
  background: #2f6f68;
  border-color: #2f6f68;
}
.dc-btn-main:hover {
  background: #27605a;
}
.dc-btn-ghost {
  flex: 1;
  background: #fff;
}
.dc-input {
  width: 100%;
  padding: 7px 10px;
  font-size: 13px;
  color: #2b2b2b;
  background: #fbfaf7;
  border: 1px solid #e2dccd;
  border-radius: 8px;
  outline: none;
  transition: border-color 0.18s;
}
.dc-input:focus {
  border-color: #2f6f68;
}
.dc-row .dc-input {
  flex: 1;
  width: auto;
  min-width: 140px;
}
.dc-label {
  display: block;
  margin-bottom: 8px;
  font-size: 12px;
  color: #8a8577;
}
.dc-label .dc-input {
  margin-top: 4px;
  font-size: 13px;
  color: #2b2b2b;
}
.dc-tip {
  margin: 6px 0 0;
  font-size: 12px;
  line-height: 1.6;
  color: #a39d8d;
}
.dc-tip-center {
  text-align: center;
}
.dc-avatar {
  width: 42px;
  height: 42px;
  border-radius: 50%;
  object-fit: cover;
  border: 1px solid #e2dccd;
}
.dc-check {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  font-size: 13px;
  color: #5c5a52;
  cursor: pointer;
}
.dc-sub {
  margin: 12px 0 6px;
  font-size: 12px;
  color: #8a8577;
}
.dc-pos {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 6px;
  max-width: 220px;
  margin-bottom: 10px;
}
.dc-pos button {
  padding: 7px 0;
  font-size: 12px;
  color: #5c5a52;
  background: #fbfaf7;
  border: 1px solid #e7e1d4;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.18s;
}
.dc-pos button.is-on {
  color: #fff;
  background: #2f6f68;
  border-color: #2f6f68;
}
.dc-row-color {
  align-items: center;
}
.dc-color {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 5px 10px 5px 6px;
  font-size: 12px;
  color: #5c5a52;
  background: #fbfaf7;
  border: 1px solid #e2dccd;
  border-radius: 8px;
  cursor: pointer;
}
.dc-color input[type='color'] {
  width: 26px;
  height: 22px;
  padding: 0;
  background: none;
  border: none;
  cursor: pointer;
}
.dc-presets {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(112px, 1fr));
  gap: 8px;
}
.dc-preset {
  display: flex;
  flex-direction: column;
  gap: 3px;
  padding: 10px 11px;
  text-align: left;
  background: #fbfaf7;
  border: 1px solid #e7e1d4;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.18s;
}
.dc-preset.is-on {
  background: #f0f6f4;
  border-color: #2f6f68;
  box-shadow: 0 0 0 1px #2f6f68 inset;
}
.dc-swatch {
  width: 22px;
  height: 22px;
  margin-bottom: 2px;
  border-radius: 6px;
}
.dc-preset b {
  font-size: 13px;
  font-weight: 600;
  color: #2b2b2b;
}
.dc-preset em {
  font-size: 11px;
  font-style: normal;
  color: #a39d8d;
}

.dc-modal {
  position: fixed;
  inset: 0;
  z-index: 60;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  background: rgba(16, 20, 23, 0.62);
  backdrop-filter: blur(3px);
}
.dc-modal-panel {
  display: flex;
  flex-direction: column;
  width: min(880px, 100%);
  max-height: 88vh;
  overflow: hidden;
  background: #fff;
  border-radius: 16px;
  box-shadow: 0 24px 60px rgba(0, 0, 0, 0.28);
}
.dc-modal-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 15px 20px 11px;
  border-bottom: 1px solid #f0ece3;
}
.dc-modal-head h3 {
  margin: 0;
  font-size: 16px;
  font-weight: 600;
  color: #2b2b2b;
}
.dc-modal-x {
  width: 30px;
  height: 30px;
  font-size: 20px;
  line-height: 1;
  color: #8a8577;
  background: transparent;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}
.dc-modal-x:hover {
  background: #f4f1ea;
}
.dc-modal-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  padding: 46px 20px;
  font-size: 13px;
  color: #8a8577;
}
.dc-daily-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 10px;
  padding: 16px 20px;
  overflow-y: auto;
}
.dc-daily-item {
  position: relative;
  padding: 0;
  -webkit-user-select: none;
  user-select: none;
  aspect-ratio: 16 / 9;
  overflow: hidden;
  background: #f2efe8;
  border: 2px solid transparent;
  border-radius: 10px;
  cursor: pointer;
  transition: border-color 0.18s, box-shadow 0.18s;
}
.dc-daily-item img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
  pointer-events: none;
  transition: transform 0.35s ease;
}
.dc-daily-item:hover img {
  transform: scale(1.05);
}
.dc-daily-item.is-on {
  border-color: #2f6f68;
  box-shadow: 0 0 0 3px rgba(47, 111, 104, 0.14);
}
.dc-daily-date {
  position: absolute;
  left: 8px;
  bottom: 8px;
  padding: 2px 7px;
  font-size: 11px;
  color: #fff;
  background: rgba(0, 0, 0, 0.42);
  border-radius: 20px;
}
.dc-daily-check {
  position: absolute;
  top: 8px;
  right: 8px;
  width: 22px;
  height: 22px;
  font-size: 12px;
  line-height: 22px;
  text-align: center;
  color: #fff;
  background: #2f6f68;
  border-radius: 50%;
}
.dc-modal-foot {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 12px 20px 16px;
  border-top: 1px solid #f0ece3;
}
.dc-daily-copy {
  display: -webkit-box;
  flex: 1;
  margin: 0;
  overflow: hidden;
  font-size: 12px;
  line-height: 1.55;
  color: #a39d8d;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 2;
}
.dc-modal-actions {
  display: flex;
  flex-shrink: 0;
  align-items: center;
  gap: 8px;
}
.dc-modal-ok {
  width: auto;
  margin-bottom: 0;
  padding: 8px 18px;
}
.dc-modal-ok:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}

@media (max-width: 900px) {
  .dc {
    grid-template-columns: minmax(0, 1fr);
    gap: 18px;
  }
  .dc-stage {
    position: static;
    max-width: 380px;
    margin: 0 auto;
  }
  .dc-presets {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
  .dc-daily-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
  .dc-modal-foot {
    flex-direction: column;
    align-items: stretch;
  }
}
</style>
