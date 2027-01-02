<script setup>
import { computed, h, onBeforeUnmount, onMounted, ref } from 'vue'
import * as THREE from 'three'
const props = defineProps({ menu: { type: Array, default: () => [] } })
const emit = defineEmits(['back'])

const host = ref(null)
const sceneError = ref('')
const nearNpc = ref(null)
const dialog = ref(null) // { npc, text }
const speech = ref('')
const joyVec = ref({ x: 0, y: 0 })
const joyKnob = ref({ x: 0, y: 0 })
const effectsOpen = ref(false)
const routeOpen = ref(false)
const layerState = ref({ vehicles: true, signals: true, residents: true, route: true })
const period = ref('dusk')
const routeDest = ref(null)
const routeInfo = ref(null)
const driving = ref(false)
const nearCar = ref(false)
const followMode = ref(true)
const CONFIG = { startMoney: 500, mealCost: 100, cafeCost: 50, ammoPrice: 60, ammoPack: 12, magSize: 12, maxReserve: 60, missionReward: 300, commissionReward: 200, robMin: 50, robMax: 200, wantedDecaySec: 30, arrestSec: 3 }
const coins = ref(CONFIG.startMoney)
const hp = ref(100), stamina = ref(100), weapon = ref('fist'), ammo = ref(CONFIG.magSize), reserve = ref(24)
const wanted = ref(0), reputation = ref(0), missionText = ref('主線第一關：趕走餐廳門外收保護費的 3 個混混（0/3）')
const nearPlace = ref(''), inSafeZone = ref(false), robProgress = ref(0), arrestProgress = ref(0)
const cafeOpen = ref(false), cafeGame = ref(null), choicePanel = ref(null), reloading = ref(false)
const eventBanner = ref('')
const eventObjective = ref('')
const PERIODS = [
  { key: 'morning', label: '早上', residents: 3 },
  { key: 'noon', label: '中午', residents: 6 },
  { key: 'dusk', label: '黃昏', residents: 6 },
  { key: 'night', label: '晚上', residents: 8 }
]
// 統一 SVG 線條圖示（手寫 inline，無外部圖示庫）
const ICON_PATHS = {
  heart: 'M12 20.5S4 15.5 2.8 10.6A5.2 5.2 0 0 1 12 6.4a5.2 5.2 0 0 1 9.2 4.2C20 15.5 12 20.5 12 20.5z',
  bolt: 'M13 2.5 4.5 13.5H11L9.8 21.5 18.5 10H12z',
  star: 'M12 3.5l2.6 5.4 5.9.8-4.3 4.1 1.1 5.8L12 16.9l-5.3 2.7 1.1-5.8L3.5 9.7l5.9-.8z',
  coin: 'M12 3a9 9 0 1 0 0 18 9 9 0 0 0 0-18z|M12 6.8v10.4|M15.2 9.2c-.7-1.1-5.7-1.2-6.4.8.6 2.1 5.8 1.2 6.4 3.2-.7 2-5.7 1.9-6.4.6',
  shield: 'M12 3l7 2.6v6.2c0 4.2-3 7.4-7 9.2-4-1.8-7-5-7-9.2V5.6z|M9 11.8l2.2 2.2L15.4 9.6',
  map: 'M4 5.2 9 3.4l6 1.8 5-1.8v13.4l-5 1.8-6-1.8-5 1.8z|M9 3.4v13.4|M15 5.2v13.4',
  users: 'M9 11a3.4 3.4 0 1 0 0-6.8A3.4 3.4 0 0 0 9 11z|M3.5 20c.6-3.2 2.8-4.8 5.5-4.8S14 16.8 14.6 20|M15.5 5.2a3.4 3.4 0 0 1 0 6.3|M17.6 15.6c1.6.7 2.6 2.1 3 4.4',
  spark: 'M12 3v3.6|M12 17.4V21|M3 12h3.6|M17.4 12H21|M5.6 5.6l2.5 2.5|M15.9 15.9l2.5 2.5|M18.4 5.6l-2.5 2.5|M8.1 15.9l-2.5 2.5',
  chat: 'M4 4.8h16v10.7H9.4L4 19.6z|M8 9h8|M8 12.2h5',
  fist: 'M12 12m-3.2 0a3.2 3.2 0 1 0 6.4 0a3.2 3.2 0 1 0-6.4 0|M12 2.8v3|M12 18.2v3|M2.8 12h3|M18.2 12h3|M5.4 5.4l2.1 2.1|M16.5 16.5l2.1 2.1|M18.6 5.4l-2.1 2.1|M7.5 16.5l-2.1 2.1',
  gun: 'M2.8 8h12.6l5.8 3.2h-6.4l-1.2 6.3h-4l1-5.2H6.4l-1 4H2.8z|M15.4 8V5.8h3',
  reload: 'M20 12a8 8 0 1 1-2.3-5.6|M20.4 3.4v4.4h-4.4',
  cash: 'M3 7h18v10H3z|M12 12m-2.6 0a2.6 2.6 0 1 0 5.2 0a2.6 2.6 0 1 0-5.2 0|M6 10h.01|M18 14h.01',
  dodge: 'M3 8h9.5a2.8 2.8 0 1 0-2.8-2.8|M2.8 12.5h13.7a2.8 2.8 0 1 1-2.8 2.8|M3 17h6',
  car: 'M4.2 15.8 6 9.6h12l1.8 6.2|M3.6 15.8h16.8v3.4h-2.6|M6.2 19.2H3.6v-3.4|M7.4 17.6m-1.7 0a1.7 1.7 0 1 0 3.4 0a1.7 1.7 0 1 0-3.4 0|M16.6 17.6m-1.7 0a1.7 1.7 0 1 0 3.4 0a1.7 1.7 0 1 0-3.4 0|M6 12.8h12',
  horn: 'M4 10v4h3.2L12 18V6l-4.8 4z|M15.4 9.4a4 4 0 0 1 0 5.2|M17.8 7a7.4 7.4 0 0 1 0 10',
  help: 'M12 3a9 9 0 1 0 0 18 9 9 0 0 0 0-18z|M9.6 9.2A2.6 2.6 0 1 1 12 12.4v1.4|M12 17.2h.01',
  expand: 'M4 9V4h5|M20 9V4h-5|M4 15v5h5|M20 15v5h-5',
  compress: 'M9 4v5H4|M15 4v5h5|M9 20v-5H4|M15 20v-5h5',
  food: 'M3.5 18.5h17|M5 18.5a7 7 0 0 1 14 0|M12 11.5V9|M10 7.6h4',
  pc: 'M4 5h16v10.5H4z|M9.5 19.5h5|M12 15.5v4|M8 9l2.4 2L8 13|M13 13.4h3.4',
  eye: 'M2.8 12S6 5.8 12 5.8 21.2 12 21.2 12 18 18.2 12 18.2 2.8 12 2.8 12z|M12 12m-3 0a3 3 0 1 0 6 0a3 3 0 1 0-6 0',
  handshake: 'M8.5 12.5 5 9l3-3 3.5 2.6|M15.5 12.5 19 9l-3-3-3.5 2.6|M8.5 12.5l2.4 4a1.8 1.8 0 0 0 2.6.4l1.2-1|M8.5 12.5 12 16l3.5-3.5',
  bell: 'M6 16.5v-5a6 6 0 0 1 12 0v5l1.4 3H4.6z|M10 21a2.2 2.2 0 0 0 4 0',
  target: 'M12 3a9 9 0 1 0 0 18 9 9 0 0 0 0-18z|M12 7.5a4.5 4.5 0 1 0 0 9 4.5 4.5 0 0 0 0-9z|M12 11.4a.6.6 0 1 0 0 1.2.6.6 0 0 0 0-1.2',
  back: 'M15 5l-7 7 7 7',
  flag: 'M5.5 21V4|M5.5 4.6c3.4-1.8 6.8 1.6 10.5 0v7c-3.7 1.6-7.1-1.8-10.5 0',
  alert: 'M12 3.8 21.5 20h-19z|M12 10v4.4|M12 17.2h.01',
  gamepad: 'M7 8h10a5 5 0 0 1 5 5v1a3.4 3.4 0 0 1-6 2.2L14.6 15H9.4L8 16.2A3.4 3.4 0 0 1 2 14v-1a5 5 0 0 1 5-5z|M7.6 11v3.4|M5.9 12.7h3.4|M16.4 11.2h.01|M18.2 13.4h.01'
}
const GIcon = {
  props: { name: { type: String, required: true }, size: { type: [Number, String], default: 18 } },
  render() {
    return h('svg', { viewBox: '0 0 24 24', width: this.size, height: this.size, fill: 'none', stroke: 'currentColor', 'stroke-width': 1.8, 'stroke-linecap': 'round', 'stroke-linejoin': 'round', 'aria-hidden': 'true', class: 'gicon' },
      (ICON_PATHS[this.name] || '').split('|').map(d => h('path', { d })))
  }
}
const helpOpen = ref(false)
const isTouch = ref(false)
const stageEl = ref(null)
const isFullscreen = ref(false)
function toggleFullscreen() {
  try {
    if (document.fullscreenElement) document.exitFullscreen()
    else stageEl.value?.requestFullscreen?.()
  } catch { /* 全螢幕不支援時忽略 */ }
}
const ROUTE_DESTS = [
  { id: 'restaurant', label: '幸福食光餐廳', x: 0, z: 2.6 },
  { id: 'parking', label: '停車場', x: 21.5, z: 12 },
  { id: 'bike', label: '公共自行車站', x: -21.5, z: -12 },
  { id: 'home', label: '居民的家', x: -13, z: -8.2 }
]
// 原 Map3D 居民心情設定
const MOODS = [
  { label: '心情超好', note: '今天特別期待一頓好吃的。'},
  { label: '有點餓了', note: '肚子一直咕嚕叫，只想快點坐下來。'},
  { label: '溫暖放鬆', note: '想找個舒服的位置，慢慢吃完這一餐。'},
  { label: '精神滿滿', note: '今天做了很多事，該好好補充體力。'},
  { label: '開心期待', note: '聽說今天有好吃的，忍不住加快腳步。'},
  { label: '想找人聊聊', note: '想邊吃邊和朋友分享今天發生的事。'},
  { label: '微微疲累', note: '忙了一整天，需要一餐熱騰騰的安慰。'},
  { label: '幸福滿分', note: '和喜歡的人一起吃飯，就是最簡單的幸福。'}
]
const RESIDENT_DEFS = [
  { name: '小安', color: '#e0c36b', mood: 4 }, { name: '志明', color: '#d98a7a', mood: 6 },
  { name: '家豪', color: '#6fbfb3', mood: 7 }, { name: '品瑄', color: '#d4a1c4', mood: 1 },
  { name: '小樂', color: '#e8b06a', mood: 4 }, { name: '佩珊', color: '#b58368', mood: 2 },
  { name: '柏翰', color: '#7c9d73', mood: 3 }, { name: '怡君', color: '#d18b93', mood: 5 }
]

const dish = (i) => props.menu[i % Math.max(props.menu.length, 1)] || { title: '義式披薩', price: 250 }
const NPC_DEFS = [
  { name: '店員小晴', mood: 0, color: '#e7a36e', x: 0, z: 6.5, wander: false, lines: () => [`歡迎來到幸福食光餐廳！今天推薦${dish(0).title}，NT$${dish(0).price}。`, '我們週二至週日 11:00–21:00 營業，最後點餐 20:30，週一公休喔。', '想點餐的話，回到首頁的美味菜單就可以加入購物車！'] },
  { name: '廚師阿哲', mood: 3, color: '#6fa8c9', x: -6, z: 3, wander: true, lines: () => [`我剛煎好${dish(5).title}，外皮金黃酥香！`, `${dish(1).title}的湯頭熬了很久，NT$${dish(1).price}，很受歡迎。`, '肚子餓了就快去菜單看看，別只顧著在小鎮裡跑來跑去。'] },
  { name: '客人美玲', mood: 7, color: '#c48fb5', x: 6, z: 8, wander: true, lines: () => [`我每次來都點${dish(4).title}，NT$${dish(4).price}，吃完超滿足。`, '這裡的甜點也很好吃，草莓蛋糕是我的最愛。', '你也可以在小鎮裡散步，跟大家聊聊天喔。'] },
  { name: '外送員冠宇', mood: 1, color: '#7fbf8a', x: -9, z: 12, wander: true, lines: () => ['我正要去送餐，跑得快才不會讓餐點冷掉！', `今天最多人點的是${dish(3).title}，NT$${dish(3).price}。`, '小心不要撞到我，不然餐點要翻了啦！'] },
  { name: '甜點師雅婷', mood: 2, color: '#9b8fd1', x: 9, z: 2, wander: true, lines: () => ['甜點櫃今天有蛋糕和甜點，都是手工做的。', `配一杯${dish(6).title}剛剛好，NT$${dish(6).price}。`, '吃完正餐記得留一點胃給甜點喔！'] }
]
const HIT_LINES = ['哎喲！幹嘛打我啦！', '痛痛痛！我要去跟店長告狀！', '喂！小鎮裡不可以打人啦！', '嗚…我的餐點差點掉了！']

let renderer, scene, camera, raf, resizeObserver
let sunLight, hemiLight
const cars = [], trafficSignals = [], residents = [], streetLights = [], cloudSprites = []
let carsGroup, signalsGroup, residentsGroup, routeGroup, routeMarker, routeLine, routePins = []
let routePoints = [], routeTotal = 0, routeRebuildAt = 0
let signalState = { ew: 'green', ns: 'red'}
let playerCar, carHeading = Math.PI / 2, carSpeed = 0, playerHeading = Math.PI
const followers = []
let fightTarget = null, fightUntil = 0
let activeEvent = null, nextEventAt = 0, rainPoints = null, coinMesh = null, deliveryMarker = null
const FOLLOWER_DEFS = [
  { name: '小弟阿強', color: '#24506b'},
  { name: '小弟阿偉', color: '#3d348b'},
  { name: '小弟小傑', color: '#5c374c'}
]
let player, playerArmR, punchTimer = 0, walkPhase = 0
let comboStep = 0, lastComboAt = 0, dodgeUntil = 0, dodgeDir = null, hitstopUntil = 0, camShake = 0, blocking = false
let thugs = [], policeUnits = [], drops = [], tracers = [], tireMarks = [], taiwanEvents = []
let lastSeenAt = 0, arrestTimer = 0, robState = null, commission = null, gunMesh = null, safeMeshes = []
let missionDone = false, missionDown = 0, lastShotAt = 0, reloadUntil = 0
const npcs = []
const colliders = []
const keys = new Set()
let lastTime = 0
const disposables = []

function mat(color, extra = {}) {
  const m = new THREE.MeshStandardMaterial({ color, roughness: 0.8, ...extra })
  disposables.push(m)
  return m
}
function box(parent, size, color, pos, extra = {}) {
  const g = new THREE.BoxGeometry(...size); disposables.push(g)
  const mesh = new THREE.Mesh(g, mat(color, extra))
  mesh.position.set(...pos); mesh.castShadow = true; mesh.receiveShadow = true
  parent.add(mesh); return mesh
}
const nameplates = [] // { sprite, group } 人物名牌，靠近才淡入顯示
function nameSprite(text, kind = 'neutral') {
  const c = document.createElement('canvas'); c.width = 320; c.height = 64
  const ctx = c.getContext('2d')
  const fill = kind === 'enemy' ? 'rgba(122,22,22,.92)' : kind === 'follower' ? 'rgba(22,58,140,.92)' : 'rgba(18,24,22,.86)'
  const edge = kind === 'enemy' ? 'rgba(255,120,110,.9)' : kind === 'follower' ? 'rgba(130,180,255,.9)' : 'rgba(255,255,255,.35)'
  ctx.fillStyle = fill; ctx.strokeStyle = edge; ctx.lineWidth = 2
  ctx.beginPath(); ctx.roundRect(10, 8, 300, 48, 24); ctx.fill(); ctx.stroke()
  ctx.fillStyle = '#fff'; ctx.font = 'bold 27px "Noto Sans TC",sans-serif'
  ctx.textAlign = 'center'; ctx.textBaseline = 'middle'; ctx.fillText(text, 160, 34)
  const tex = new THREE.CanvasTexture(c); tex.colorSpace = THREE.SRGBColorSpace; disposables.push(tex)
  const sm = new THREE.SpriteMaterial({ map: tex, transparent: true, depthWrite: false }); disposables.push(sm)
  const s = new THREE.Sprite(sm); s.scale.set(2.4, 0.48, 1); s.position.y = 2.45
  return s
}
function updateNameplates() {
  if (!player) return
  const focus = driving.value && playerCar ? playerCar.position : player.position
  for (const np of nameplates) {
    const d = focus.distanceTo(np.group.position)
    const o = THREE.MathUtils.clamp((10 - d) / 3, 0, 1)
    np.sprite.material.opacity = o
    np.sprite.visible = o > 0.02 && np.group.visible
  }
  for (const npc of npcs) {
    const near = focus.distanceTo(npc.group.position) < 11
    if (npc.barBg) npc.barBg.visible = near
    if (npc.barFg) npc.barFg.visible = near
  }
}
function makePerson(color, label, kind = 'neutral') {
  const g = new THREE.Group()
  const bodyG = new THREE.CylinderGeometry(0.24, 0.34, 0.75, 10); disposables.push(bodyG)
  const body = new THREE.Mesh(bodyG, mat(color)); body.position.y = 1.15; body.castShadow = true; g.add(body)
  const headG = new THREE.SphereGeometry(0.26, 16, 12); disposables.push(headG)
  const head = new THREE.Mesh(headG, mat('#efc39c')); head.position.y = 1.85; head.castShadow = true; g.add(head)
  // 眼睛
  for (const sx of [-1, 1]) {
    const eg = new THREE.SphereGeometry(0.035, 8, 6); disposables.push(eg)
    const eye = new THREE.Mesh(eg, mat('#1a1a1a')); eye.position.set(sx * 0.1, 1.9, 0.24); g.add(eye)
  }
  const limbs = {}
  for (const [key, sx] of [['armL', -1], ['armR', 1]]) {
    const arm = new THREE.Group(); arm.position.set(sx * 0.34, 1.45, 0)
    box(arm, [0.15, 0.55, 0.17], color, [0, -0.24, 0]); g.add(arm); limbs[key] = arm
  }
  for (const [key, sx] of [['legL', -1], ['legR', 1]]) {
    const leg = new THREE.Group(); leg.position.set(sx * 0.15, 0.82, 0)
    box(leg, [0.18, 0.7, 0.2], '#465a52', [0, -0.36, 0]); g.add(leg); limbs[key] = leg
  }
  if (label) {
    const plate = nameSprite(label, kind)
    plate.material.opacity = 0; plate.visible = false
    g.add(plate); nameplates.push({ sprite: plate, group: g })
    g.userData.nameplate = plate
  }
  g.userData.limbs = limbs
  return g
}
function addBuilding(x, z, w, d, h, wall, roof, label) {
  const g = new THREE.Group(); g.position.set(x, 0, z)
  box(g, [w, h, d], wall, [0, h / 2, 0])
  const roofG = new THREE.ConeGeometry(Math.max(w, d) * 0.78, h * 0.45, 4); disposables.push(roofG)
  const roofMesh = new THREE.Mesh(roofG, mat(roof, { flatShading: true }))
  roofMesh.position.y = h + h * 0.22; roofMesh.rotation.y = Math.PI / 4; roofMesh.castShadow = true; g.add(roofMesh)
  for (const wx of [-w / 4, w / 4]) box(g, [0.8, 0.9, 0.1], '#9cc4d8', [wx, h * 0.6, d / 2 + 0.03], { roughness: 0.2 })
  box(g, [0.95, 1.7, 0.12], '#8a5f43', [0, 0.85, d / 2 + 0.04])
  if (label) { const s = nameSprite(label); s.position.set(0, h + h * 0.5 + 0.6, d / 2 + 0.6); s.scale.set(3.4, 0.85, 1); g.add(s) }
  scene.add(g)
  colliders.push({ minX: x - w / 2 - 0.4, maxX: x + w / 2 + 0.4, minZ: z - d / 2 - 0.4, maxZ: z + d / 2 + 0.4 })
  return g
}
function addTree(x, z) {
  const g = new THREE.Group(); g.position.set(x, 0, z)
  const tg = new THREE.CylinderGeometry(0.14, 0.2, 1.5, 7); disposables.push(tg)
  const trunk = new THREE.Mesh(tg, mat('#7a5638')); trunk.position.y = 0.75; g.add(trunk)
  for (const [r, y] of [[1.15, 1.9], [0.85, 2.6], [0.55, 3.15]]) {
    const cg = new THREE.IcosahedronGeometry(r, 0); disposables.push(cg)
    const crown = new THREE.Mesh(cg, mat('#4f8354', { flatShading: true }))
    crown.position.y = y; crown.castShadow = true; g.add(crown)
  }
  scene.add(g)
  colliders.push({ minX: x - 0.45, maxX: x + 0.45, minZ: z - 0.45, maxZ: z + 0.45 })
}


// ===== 原 Map3D 特效整合：車輛、紅綠燈、居民心情、路燈、雲、停車場、自行車站、路線規劃 =====
function makeCar(color) {
  const g = new THREE.Group()
  box(g, [1.9, 0.52, 0.95], color, [0, 0.46, 0], { metalness: 0.45, roughness: 0.35 })
  box(g, [1.0, 0.46, 0.78], '#b9d4d6', [0.02, 0.9, 0], { roughness: 0.2, metalness: 0.3 })
  const wheels = []
  for (const x of [-0.58, 0.58]) for (const z of [-0.5, 0.5]) {
    const wg = new THREE.CylinderGeometry(0.19, 0.19, 0.14, 12); disposables.push(wg)
    const wheel = new THREE.Mesh(wg, mat('#1f2427'))
    wheel.rotation.x = Math.PI / 2; wheel.position.set(x, 0.2, z); wheel.castShadow = true
    g.add(wheel); wheels.push(wheel)
  }
  // 車頭燈（前方 +x）與煞車燈
  for (const z of [-0.3, 0.3]) {
    const hg = new THREE.SphereGeometry(0.09, 10, 8); disposables.push(hg)
    const head = new THREE.Mesh(hg, mat('#fff3c4', { emissive: '#ffdf8a', emissiveIntensity: 0.9 }))
    head.position.set(0.97, 0.5, z); g.add(head)
  }
  const brakeMat = mat('#ef534e', { emissive: '#ef534e', emissiveIntensity: 0.25 })
  for (const z of [-0.3, 0.3]) {
    const bg = new THREE.SphereGeometry(0.08, 10, 8); disposables.push(bg)
    const brake = new THREE.Mesh(bg, brakeMat); brake.position.set(-0.97, 0.52, z); g.add(brake)
  }
  g.userData.wheels = wheels; g.userData.brakeMat = brakeMat
  return g
}
// 車道：沿 ±17 道路靠右行駛的環路
const CAR_LOOP = [
  new THREE.Vector3(-18.3, 0, 18.3), new THREE.Vector3(18.3, 0, 18.3),
  new THREE.Vector3(18.3, 0, -18.3), new THREE.Vector3(-18.3, 0, -18.3)
]
const CAR_SEGMENTS = CAR_LOOP.map((pt, i) => pt.distanceTo(CAR_LOOP[(i + 1) % 4]))
const CAR_PERIMETER = CAR_SEGMENTS.reduce((a, b) => a + b, 0)
function poseCar(car, distance) {
  let d = ((distance % CAR_PERIMETER) + CAR_PERIMETER) % CAR_PERIMETER
  for (let i = 0; i < 4; i++) {
    if (d <= CAR_SEGMENTS[i] || i === 3) {
      const a = CAR_LOOP[i], b = CAR_LOOP[(i + 1) % 4]
      car.position.copy(a).lerp(b, CAR_SEGMENTS[i] ? d / CAR_SEGMENTS[i] : 0)
      car.position.y = 0.04
      car.rotation.y = Math.atan2(-(b.z - a.z), b.x - a.x)
      car.userData.seg = i
      car.userData.segRemaining = CAR_SEGMENTS[i] - d
      return
    }
    d -= CAR_SEGMENTS[i]
  }
}
function buildCars() {
  carsGroup = new THREE.Group(); scene.add(carsGroup)
  const colors = ['#c56b52', '#6f8fa6', '#d4a34f', '#62836f', '#8a78a9']
  colors.forEach((color, i) => {
    const car = makeCar(color)
    car.userData.distance = (CAR_PERIMETER / colors.length) * i + 4
    car.userData.speed = 5.2 + (i % 3) * 0.7
    car.userData.currentSpeed = car.userData.speed
    poseCar(car, car.userData.distance)
    carsGroup.add(car); cars.push(car)
  })
  // 停車場（東側）與停放車輛
  const lotG = new THREE.PlaneGeometry(7, 9); disposables.push(lotG)
  const lot = new THREE.Mesh(lotG, mat('#6a737c', { roughness: 0.96 }))
  lot.rotation.x = -Math.PI / 2; lot.position.set(23.5, 0.015, 12); lot.receiveShadow = true; scene.add(lot)
  for (let i = 0; i < 4; i++) box(scene, [0.12, 0.03, 3.4], '#f7f5ea', [21 + i * 1.7, 0.04, 9.2])
  const parked = makeCar('#79b7c4'); parked.position.set(21.8, 0.04, 9.2); parked.rotation.y = Math.PI / 2; carsGroup.add(parked)
  const parked2 = makeCar('#d8a06a'); parked2.position.set(25.2, 0.04, 14.6); parked2.rotation.y = -Math.PI / 2; carsGroup.add(parked2)
  const sign = nameSprite('停車場'); sign.position.set(23.5, 3.2, 12); scene.add(sign)
}
function makeTrafficSignal(x, z, axis, rotationY) {
  const post = new THREE.Group(); post.position.set(x, 0, z); post.rotation.y = rotationY
  const pg = new THREE.CylinderGeometry(0.11, 0.15, 4.0, 8); disposables.push(pg)
  const pole = new THREE.Mesh(pg, mat('#555b5b', { metalness: 0.62, roughness: 0.36 }))
  pole.position.y = 2.0; pole.castShadow = true; post.add(pole)
  box(post, [0.6, 1.5, 0.46], '#343a3b', [0, 3.3, 0.18], { metalness: 0.3, roughness: 0.5 })
  const lamps = []
  ;['#ef534e', '#f5bd45', '#47c66b'].forEach((color, i) => {
    const lg = new THREE.SphereGeometry(0.175, 12, 10); disposables.push(lg)
    const lamp = new THREE.Mesh(lg, mat(color, { emissive: color, emissiveIntensity: 0.06, roughness: 0.3 }))
    lamp.position.set(0, 3.78 - i * 0.47, 0.43); post.add(lamp); lamps.push(lamp)
  })
  signalsGroup.add(post)
  trafficSignals.push({ root: post, lamps, axis })
  colliders.push({ minX: x - 0.35, maxX: x + 0.35, minZ: z - 0.35, maxZ: z + 0.35 })
}
function buildTrafficSignals() {
  signalsGroup = new THREE.Group(); scene.add(signalsGroup)
  // 四個路口（±17,±17）內側角落，各一組東西向、一組南北向號誌
  for (const sx of [-1, 1]) for (const sz of [-1, 1]) {
    makeTrafficSignal(sx * 13.9, sz * 13.9, 'ew', Math.atan2(sx, 0) + (sx > 0 ? Math.PI : 0))
    makeTrafficSignal(sx * 20.1, sz * 20.1, 'ns', sz > 0 ? Math.PI : 0)
  }
}
function updateSignals(timeMs) {
  const t = (timeMs / 1000) % 12
  signalState = t < 5 ? { ew: 'green', ns: 'red'} : t < 6 ? { ew: 'yellow', ns: 'red'}
    : t < 11 ? { ew: 'red', ns: 'green'} : { ew: 'red', ns: 'yellow'}
  const idx = { red: 0, yellow: 1, green: 2 }
  const colors = ['#ef534e', '#f5bd45', '#47c66b']
  for (const sig of trafficSignals) {
    const active = idx[signalState[sig.axis]]
    sig.lamps.forEach((lamp, i) => {
      lamp.material.emissiveIntensity = i === active ? 1.6 : 0.05
      lamp.material.color.set(i === active ? colors[i] : '#514d48')
    })
  }
}
function carBlocked(car) {
  const seg = car.userData.seg
  const axis = (seg === 0 || seg === 2) ? 'ew': 'ns'// 紅/黃燈在路口前煞停（尚未進入路口時）
  if (signalState[axis] !== 'green'&& car.userData.segRemaining < 5.2 && car.userData.segRemaining > 1.4) return true
  const fwd = new THREE.Vector3(Math.cos(car.rotation.y), 0, -Math.sin(car.rotation.y))
  const people = [player, ...npcs.map(n => n.group), ...residents.filter(r => r.group.visible).map(r => r.group)]
  for (const person of people) {
    const delta = person.position.clone().sub(car.position).setY(0)
    const along = delta.dot(fwd)
    const lateral = Math.abs(delta.x * fwd.z - delta.z * fwd.x)
    if (along > 0.6 && along < 4.4 && lateral < 1.25) return true
  }
  for (const other of cars) {
    if (other === car) continue
    let gap = other.userData.distance - car.userData.distance
    gap = ((gap % CAR_PERIMETER) + CAR_PERIMETER) % CAR_PERIMETER
    if (gap > 0 && gap < 4.6) return true
  }
  return false
}
function updateCars(dt) {
  if (!carsGroup?.visible) return
  for (const car of cars) {
    const blocked = carBlocked(car)
    car.userData.currentSpeed = THREE.MathUtils.damp(car.userData.currentSpeed, blocked ? 0 : car.userData.speed, blocked ? 6 : 1.6, dt)
    car.userData.distance = (car.userData.distance + car.userData.currentSpeed * dt) % CAR_PERIMETER
    poseCar(car, car.userData.distance)
    car.userData.wheels.forEach(w => { w.rotation.y += car.userData.currentSpeed * dt / 0.19 })
    car.userData.brakeMat.emissiveIntensity = blocked || car.userData.currentSpeed < 1 ? 1.8 : 0.25
  }
}
function buildResidents() {
  residentsGroup = new THREE.Group(); scene.add(residentsGroup)
  // 沿人行道方框散步的居民，頭上有心情表情
  const loop = [[-14.6, -14.6], [14.6, -14.6], [14.6, 14.6], [-14.6, 14.6]]
  RESIDENT_DEFS.forEach((def, i) => {
    const g = makePerson(def.color, def.name)
    residentsGroup.add(g)
    residents.push({ def, group: g, loop, seg: i % 4, t: (i * 0.37) % 1, speed: 0.028 + (i % 3) * 0.006, phase: i * 1.3 })
  })
}
function updateResidents(time, dt) {
  if (!residentsGroup?.visible) return
  const showCount = PERIODS.find(p => p.key === period.value)?.residents ?? 6
  residents.forEach((r, i) => {
    r.group.visible = i < showCount
    if (!r.group.visible) return
    r.t += r.speed * dt * (i % 2 ? -1 : 1)
    if (r.t > 1) { r.t = 0; r.seg = (r.seg + 1) % 4 }
    if (r.t < 0) { r.t = 1; r.seg = (r.seg + 3) % 4 }
    const a = r.loop[r.seg], b = r.loop[(r.seg + 1) % 4]
    const x = a[0] + (b[0] - a[0]) * r.t, z = a[1] + (b[1] - a[1]) * r.t
    const dirx = (b[0] - a[0]) * (i % 2 ? -1 : 1), dirz = (b[1] - a[1]) * (i % 2 ? -1 : 1)
    r.group.position.set(x, [0, 3, 4, 7].includes(r.def.mood) ? Math.abs(Math.sin(time / 150 + r.phase)) * 0.07 : 0, z)
    r.group.rotation.y = Math.atan2(dirx, dirz)
    const swing = Math.sin(time / 150 + r.phase) * 0.5
    const L = r.group.userData.limbs
    L.legL.rotation.x = swing; L.legR.rotation.x = -swing; L.armL.rotation.x = -swing; L.armR.rotation.x = swing
  })
}
function buildStreetFurniture() {
  // 路燈
  for (const [x, z] of [[-14.2, -8], [14.2, -8], [-14.2, 8], [14.2, 8], [-8, -14.2], [8, -14.2], [-8, 14.2], [8, 14.2]]) {
    const root = new THREE.Group(); root.position.set(x, 0, z)
    const pg = new THREE.CylinderGeometry(0.055, 0.09, 3.5, 7); disposables.push(pg)
    const pole = new THREE.Mesh(pg, mat('#53665d', { metalness: 0.4, roughness: 0.5 }))
    pole.position.y = 1.75; root.add(pole)
    const bg = new THREE.SphereGeometry(0.17, 10, 8); disposables.push(bg)
    const globe = new THREE.Mesh(bg, mat('#ffe5a8', { emissive: '#ffad52', emissiveIntensity: 0.08, roughness: 0.3 }))
    globe.position.y = 3.55; root.add(globe)
    scene.add(root); streetLights.push({ root, globe })
    colliders.push({ minX: x - 0.3, maxX: x + 0.3, minZ: z - 0.3, maxZ: z + 0.3 })
  }
  // 車道虛線、斑馬線、停止線
  const dash = (x, z, rot) => { const m = box(scene, [2.0, 0.03, 0.12], '#eee9d9', [x, 0.04, z]); m.rotation.y = rot; m.castShadow = false }
  for (let t = -30; t <= 30; t += 5.4) { if (Math.abs(Math.abs(t) - 17) > 4) { dash(t, 17, 0); dash(t, -17, 0); dash(17, t, Math.PI / 2); dash(-17, t, Math.PI / 2) } }
  for (const sx of [-1, 1]) for (const sz of [-1, 1]) {
    for (let i = 0; i < 7; i++) {
      const m1 = box(scene, [0.46, 0.035, 3.9], '#fbf8ee', [sx * 17 - 2.1 + i * 0.7, 0.05, sz * 13.1]); m1.castShadow = false
      const m2 = box(scene, [3.9, 0.035, 0.46], '#fbf8ee', [sx * 13.1, 0.05, sz * 17 - 2.1 + i * 0.7]); m2.castShadow = false
    }
    for (const off of [-2.15, 2.15]) {
      const b1 = box(scene, [0.14, 0.035, 4.4], '#fbf8ee', [sx * 17 + off, 0.05, sz * 13.1]); b1.castShadow = false
      const b2 = box(scene, [4.4, 0.035, 0.14], '#fbf8ee', [sx * 13.1, 0.05, sz * 17 + off]); b2.castShadow = false
    }
  }
  // 公共自行車站（西側）
  const sign = nameSprite('公共自行車站'); sign.position.set(-23.5, 3.0, -12); scene.add(sign)
  for (let i = 0; i < 3; i++) {
    const bike = new THREE.Group(); bike.position.set(-24.5 + i * 1.3, 0, -12)
    for (const wx of [-0.42, 0.42]) {
      const wg = new THREE.TorusGeometry(0.3, 0.045, 8, 18); disposables.push(wg)
      const wheel = new THREE.Mesh(wg, mat('#37474f')); wheel.position.set(wx, 0.3, 0); bike.add(wheel)
    }
    const bar = box(bike, [0.85, 0.07, 0.07], i % 2 ? '#f5d65b': '#f2c94c', [0, 0.72, 0]); bar.rotation.z = 0.12
    box(bike, [0.07, 0.55, 0.07], '#8a9a94', [0.38, 0.72, 0])
    scene.add(bike)
  }
  // 雲（原 Map3D 天空雲朵，緩慢飄移）
  const cc = document.createElement('canvas'); cc.width = 256; cc.height = 128
  const cctx = cc.getContext('2d'); cctx.fillStyle = 'rgba(255,255,255,.92)'
  for (const [cx, cy, r] of [[80, 80, 42], [128, 62, 52], [178, 80, 40]]) { cctx.beginPath(); cctx.arc(cx, cy, r, 0, Math.PI * 2); cctx.fill() }
  const cloudTex = new THREE.CanvasTexture(cc); cloudTex.colorSpace = THREE.SRGBColorSpace; disposables.push(cloudTex)
  for (let i = 0; i < 8; i++) {
    const sm = new THREE.SpriteMaterial({ map: cloudTex, transparent: true, opacity: 0.9, depthWrite: false, fog: false }); disposables.push(sm)
    const cloud = new THREE.Sprite(sm)
    const sc = 9 + Math.random() * 6
    cloud.scale.set(sc, sc * 0.5, 1)
    cloud.position.set((Math.random() - 0.5) * 110, 26 + Math.random() * 9, (Math.random() - 0.5) * 110)
    cloud.userData.speed = 0.35 + Math.random() * 0.4
    scene.add(cloud); cloudSprites.push(cloud)
  }
}
function applyPeriod() {
  if (!scene) return
  const cfg = {
    morning: { bg: '#cfe8f7', fog: '#dceef5', sun: 1.5, sunColor: '#fff0d6', sunPos: [26, 24, 10], hemi: 0.95, hemiSky: '#ffffff', hemiGround: '#8fb37b', lamps: 0.08 },
    noon: { bg: '#bfe3f5', fog: '#bfe3f5', sun: 1.9, sunColor: '#fff2d8', sunPos: [22, 32, 14], hemi: 0.95, hemiSky: '#ffffff', hemiGround: '#8fb37b', lamps: 0.08 },
    dusk: { bg: '#f0a56e', fog: '#e89a68', sun: 1.75, sunColor: '#ffab5e', sunPos: [-30, 15, 12], hemi: 0.72, hemiSky: '#ffd9ae', hemiGround: '#6e5a48', lamps: 1.35 },
    night: { bg: '#22355c', fog: '#33456b', sun: 0.55, sunColor: '#b9c8e8', sunPos: [-18, 26, -12], hemi: 0.55, hemiSky: '#aebfe0', hemiGround: '#3c4a42', lamps: 2.0 }
  }[period.value]
  scene.background.set(cfg.bg); scene.fog.color.set(cfg.fog)
  if (sunLight) { sunLight.intensity = cfg.sun; sunLight.color.set(cfg.sunColor); sunLight.position.set(...cfg.sunPos) }
  if (hemiLight) { hemiLight.intensity = cfg.hemi; hemiLight.color.set(cfg.hemiSky); hemiLight.groundColor.set(cfg.hemiGround) }
  streetLights.forEach(({ globe }) => { globe.material.emissiveIntensity = cfg.lamps })
}
function setPeriod(key) { period.value = key; applyPeriod() }
function applyLayers() {
  if (carsGroup) carsGroup.visible = layerState.value.vehicles
  if (signalsGroup) signalsGroup.visible = layerState.value.signals
  if (residentsGroup) residentsGroup.visible = layerState.value.residents
  if (routeGroup) routeGroup.visible = layerState.value.route && Boolean(routeDest.value)
}
function toggleLayer(key) { layerState.value[key] = !layerState.value[key]; applyLayers() }
// 路線規劃：從玩家位置沿街道到目的地，虛線＋移動標記＋起終點圖釘
function buildRoute() {
  if (!routeDest.value || !player) return
  const dest = ROUTE_DESTS.find(d => d.id === routeDest.value)
  if (!dest) return
  const start = { x: player.position.x, z: player.position.z }
  routePoints = [
    new THREE.Vector3(start.x, 0.2, start.z),
    new THREE.Vector3(start.x, 0.2, dest.z),
    new THREE.Vector3(dest.x, 0.2, dest.z)
  ].filter((pt, i, arr) => i === 0 || pt.distanceTo(arr[i - 1]) > 0.1)
  routeTotal = routePoints.slice(1).reduce((sum, pt, i) => sum + pt.distanceTo(routePoints[i]), 0)
  if (!routeGroup) {
    routeGroup = new THREE.Group(); scene.add(routeGroup)
    const geo = new THREE.BufferGeometry(); disposables.push(geo)
    routeLine = new THREE.Line(geo, new THREE.LineDashedMaterial({ color: '#e4a73d', dashSize: 0.9, gapSize: 0.5, transparent: true, opacity: 0.98, depthWrite: false }))
    disposables.push(routeLine.material); routeGroup.add(routeLine)
    const mg = new THREE.SphereGeometry(0.22, 12, 10); disposables.push(mg)
    routeMarker = new THREE.Mesh(mg, new THREE.MeshBasicMaterial({ color: '#fff4ad', toneMapped: false }))
    disposables.push(routeMarker.material); routeGroup.add(routeMarker)
    const sg = new THREE.SphereGeometry(0.36, 16, 12); disposables.push(sg)
    const startPin = new THREE.Mesh(sg, mat('#829b83', { emissive: '#526b54', emissiveIntensity: 0.3 }))
    const cg = new THREE.ConeGeometry(0.34, 0.95, 16); disposables.push(cg)
    const endPin = new THREE.Mesh(cg, mat('#df8065', { emissive: '#9a4939', emissiveIntensity: 0.3 }))
    endPin.rotation.z = Math.PI
    routeGroup.add(startPin, endPin); routePins = [startPin, endPin]
  }
  routeLine.geometry.setFromPoints(routePoints)
  routeLine.computeLineDistances()
  routePins[0].position.set(start.x, 1.15, start.z)
  routePins[1].position.set(dest.x, 1.35, dest.z)
  routeInfo.value = { label: dest.label, distance: Math.round(routeTotal), minutes: Math.max(1, Math.ceil(routeTotal / 78)) }
  applyLayers()
}
function planRoute(id) { routeDest.value = id; layerState.value.route = true; buildRoute() }
function clearRoute() { routeDest.value = null; routeInfo.value = null; if (routeGroup) routeGroup.visible = false }
function sampleRoute(distance) {
  let remaining = distance
  for (let i = 0; i < routePoints.length - 1; i++) {
    const len = routePoints[i].distanceTo(routePoints[i + 1])
    if (remaining <= len || i === routePoints.length - 2) return routePoints[i].clone().lerp(routePoints[i + 1], len ? Math.min(1, remaining / len) : 0)
    remaining -= len
  }
  return routePoints.at(-1)
}


// ===== 玩家車輛、小弟幫派、隨機事件 =====
function showSpeech(text, ms = 2800) {
  speech.value = text
  setTimeout(() => { if (speech.value === text) speech.value = ''}, ms)
}
function buildPlayerCar() {
  playerCar = makeCar('#e9c46a')
  const sign = nameSprite('你的車 '); sign.position.set(0, 2.5, 0); sign.scale.set(2.6, 0.65, 1)
  playerCar.add(sign)
  playerCar.position.set(4.2, 0.04, 15.4)
  playerCar.rotation.y = carHeading - Math.PI / 2
  scene.add(playerCar)
}
function buildFollowers() {
  FOLLOWER_DEFS.forEach((def, i) => {
    const g = makePerson(def.color, def.name, 'follower')
    g.position.set(-1.6 + i * 1.6, 0, 15.2)
    scene.add(g)
    followers.push({ def, group: g, phase: i * 2.1, punchAt: 0, slot: i })
  })
}
function enterCar() {
  if (driving.value || !playerCar) return
  if (player.position.distanceTo(playerCar.position) > 3.6) return
  driving.value = true
  closeDialog()
  player.visible = false
  followers.forEach(f => { f.group.visible = false })
  showSpeech('上車！小弟們也跟著上車了。用 WASD 開車，按 E 下車。')
}
function exitCar() {
  if (!driving.value) return
  driving.value = false
  carSpeed = 0
  const side = new THREE.Vector3(Math.cos(carHeading), 0, -Math.sin(carHeading))
  player.position.copy(playerCar.position).addScaledVector(side, 1.8); player.position.y = 0
  collide(player.position)
  player.visible = true
  followers.forEach((f, i) => {
    f.group.visible = true
    f.group.position.copy(player.position).add(new THREE.Vector3(-1.4 + i * 1.4, 0, 1.6))
    collide(f.group.position)
  })
  showSpeech('下車了，繼續在小鎮逛逛。')
}
function damageNpc(npc, amount, dir, label) {
  if (!npc || npc.state === 'down'|| npc.state === 'falling') return
  npc.hp = Math.max(0, npc.hp - amount)
  npc.barFg.scale.x = npc.hp / 100
  npc.barFg.position.x = -(1 - npc.hp / 100) * 0.52
  npc.barFg.material.color.set(npc.hp > 50 ? '#47c66b': npc.hp > 20 ? '#f5bd45': '#ef534e')
  if (dir) npc.knock.copy(dir.clone().setY(0).normalize().multiplyScalar(4.5))
  npc.stars.visible = true
  npc.state = npc.hp <= 0 ? 'falling': 'stunned'
  npc.timer = npc.hp <= 0 ? 3 : 0.9
  if (label) showSpeech(label)
  if (dialog.value?.npc === npc) closeDialog()
  if (npc.hp <= 0 && npc.rival) onRivalDown(npc)
  if (npc.hp <= 0 && npc.thug) onThugDown(npc)
}
function updateDriving(dt) {
  let throttle = 0, steer = 0
  if (keys.has('w') || keys.has('arrowup')) throttle += 1
  if (keys.has('s') || keys.has('arrowdown')) throttle -= 1
  if (keys.has('a') || keys.has('arrowleft')) steer -= 1
  if (keys.has('d') || keys.has('arrowright')) steer += 1
  throttle += -joyVec.value.y
  steer += joyVec.value.x
  throttle = THREE.MathUtils.clamp(throttle, -1, 1)
  steer = THREE.MathUtils.clamp(steer, -1, 1)
  const handbrake = keys.has(' ') || touchHandbrake
  carSpeed += throttle * (throttle > 0 ? 14 : 9) * dt
  carSpeed -= carSpeed * (handbrake ? 1.7 : 0.9) * dt
  carSpeed = THREE.MathUtils.clamp(carSpeed, -6.5, 15)
  if (Math.abs(carSpeed) < 0.05 && throttle === 0) carSpeed = 0
  carHeading += steer * dt * (handbrake && Math.abs(carSpeed) > 3 ? 2.9 : 1.55) * Math.sign(carSpeed || throttle) * Math.min(1, Math.abs(carSpeed) / 4 + 0.25)
  const fwd = new THREE.Vector3(Math.sin(carHeading), 0, Math.cos(carHeading))
  const before = playerCar.position.clone()
  playerCar.position.addScaledVector(fwd, carSpeed * dt)
  collide(playerCar.position)
  if (playerCar.position.distanceTo(before) < Math.abs(carSpeed * dt) * 0.35 && Math.abs(carSpeed) > 2) carSpeed *= 0.35
  playerCar.rotation.y = carHeading - Math.PI / 2
  playerCar.userData.wheels.forEach(w => { w.rotation.y += carSpeed * dt / 0.19 })
  playerCar.userData.brakeMat.emissiveIntensity = throttle < 0 ? 1.8 : 0.25
  player.position.copy(playerCar.position)
  // 手剎甩尾胎痕
  if (handbrake && Math.abs(carSpeed) > 2.4 && Math.abs(steer) > 0.2) {
    for (const sideOff of [-0.5, 0.5]) {
      const tg = new THREE.PlaneGeometry(0.22, 1.1); disposables.push(tg)
      const mark = new THREE.Mesh(tg, new THREE.MeshBasicMaterial({ color: '#222222', transparent: true, opacity: 0.55, depthWrite: false }))
      disposables.push(mark.material)
      const side = new THREE.Vector3(Math.cos(carHeading), 0, -Math.sin(carHeading))
      mark.position.copy(playerCar.position).addScaledVector(side, sideOff); mark.position.y = 0.06
      mark.rotation.x = -Math.PI / 2; mark.rotation.z = -carHeading
      scene.add(mark); tireMarks.push({ mark, until: performance.now() + 9000 })
      if (tireMarks.length > 140) { const old = tireMarks.shift(); scene.remove(old.mark) }
    }
    if (Math.random() < 0.3) showSpeech('手剎甩尾！留下胎痕', 900)
  }
  // 撞到 NPC：撞退扣血（卡通風格）
  if (Math.abs(carSpeed) > 2.2) {
    for (const npc of npcs) {
      if (npc.state === 'down'|| npc.state === 'falling') continue
      if (playerCar.position.distanceTo(npc.group.position) < 1.7 && performance.now() > (npc.carHitAt || 0)) {
        npc.carHitAt = performance.now() + 1200
        damageNpc(npc, 34, fwd, `${npc.def.name}：哇！開車小心一點啦！`)
        if (!npc.thug && !npc.rival) addWanted(1, '撞人')
        carSpeed *= 0.55
      }
    }
  }
}
function updateFollowers(time, dt) {
  if (driving.value) return
  const fighting = fightTarget && time < fightUntil && fightTarget.state !== 'down'&& fightTarget.state !== 'falling'
  followers.forEach((f, i) => {
    const g = f.group
    let target
    if (fighting) {
      const ang = (i / followers.length) * Math.PI * 2 + 0.6
      target = fightTarget.group.position.clone().add(new THREE.Vector3(Math.cos(ang) * 1.35, 0, Math.sin(ang) * 1.35))
    } else if (followMode.value) {
      const back = new THREE.Vector3(-Math.sin(playerHeading), 0, -Math.cos(playerHeading))
      const side = new THREE.Vector3(Math.cos(playerHeading), 0, -Math.sin(playerHeading))
      target = player.position.clone().addScaledVector(back, 1.9).addScaledVector(side, (i - 1) * 1.5)
    } else {
      target = g.position.clone()
    }
    const to = target.clone().sub(g.position).setY(0)
    const dist = to.length()
    let moving = false
    if (dist > 0.25) {
      const speed = Math.min(fighting ? 8.5 : 8, dist * 3.2)
      g.position.addScaledVector(to.normalize(), Math.min(dist, speed * dt))
      collide(g.position)
      g.rotation.y = Math.atan2(to.x, to.z)
      moving = true
    }
    // 小弟之間保持間距不重疊
    for (const other of followers) {
      if (other === f) continue
      const d = g.position.clone().sub(other.group.position).setY(0)
      if (d.length() > 0.01 && d.length() < 0.85) { g.position.addScaledVector(d.normalize(), (0.85 - d.length()) * 0.5); collide(g.position) }
    }
    const swing = moving ? Math.sin(time / 120 + f.phase) * 0.6 : 0
    const L = g.userData.limbs
    L.legL.rotation.x = swing; L.legR.rotation.x = -swing; L.armL.rotation.x = -swing
    if (fighting && dist < 1.9 && time > f.punchAt) {
      f.punchAt = time + 750 + i * 220
      g.lookAt(fightTarget.group.position.x, 0, fightTarget.group.position.z)
      const dir = fightTarget.group.position.clone().sub(g.position)
      damageNpc(fightTarget, 5, dir, null)
      if (fightTarget.hp <= 0) fightUntil = 0
    }
    L.armR.rotation.x = fighting && time < f.punchAt - 450 ? -1.8 : swing
  })
}
// --- 隨機事件 ---
function setEvent(type, banner, objective, data = {}) {
  activeEvent = { type, startedAt: performance.now(), ...data }
  eventBanner.value = banner
  eventObjective.value = objective
  showSpeech(banner, 4200)
}
function endEvent(message, reward = 0) {
  if (reward) coins.value += reward
  eventBanner.value = message
  eventObjective.value = reward ? `獲得 $${reward}，目前共 ${coins.value} 枚` : ''
  showSpeech(message, 4200)
  activeEvent = null
  nextEventAt = performance.now() + 45000 + Math.random() * 30000
  if (coinMesh) coinMesh.visible = false
  if (deliveryMarker) deliveryMarker.visible = false
  setTimeout(() => { if (!activeEvent) { eventBanner.value = ''; eventObjective.value = ''} }, 6000)
}
function triggerEvent(forceType) {
  if (activeEvent && !forceType) return null
  if (activeEvent && forceType) {
    // 測試/強制觸發時先清掉進行中的事件
    if (coinMesh) coinMesh.visible = false
    if (deliveryMarker) deliveryMarker.visible = false
    if (rainPoints) rainPoints.visible = false
    activeEvent = null
  }
  const types = ['delivery', 'coin', 'rain', 'crowd', 'rival']
  const type = forceType || types[Math.floor(Math.random() * types.length)]
  if (type === 'delivery') {
    const dest = ROUTE_DESTS[1 + Math.floor(Math.random() * (ROUTE_DESTS.length - 1))]
    if (!deliveryMarker) {
      deliveryMarker = new THREE.Group()
      const cg = new THREE.ConeGeometry(0.45, 1.1, 16); disposables.push(cg)
      const cone = new THREE.Mesh(cg, mat('#e4a73d', { emissive: '#b97d1e', emissiveIntensity: 0.6 }))
      cone.rotation.z = Math.PI; cone.position.y = 1.6; deliveryMarker.add(cone)
      const rg = new THREE.RingGeometry(1.1, 1.45, 28); disposables.push(rg)
      const ring = new THREE.Mesh(rg, new THREE.MeshBasicMaterial({ color: '#ffb703', side: THREE.DoubleSide, transparent: true, opacity: 0.9 }))
      disposables.push(ring.material); ring.rotation.x = -Math.PI / 2; ring.position.y = 0.06; deliveryMarker.add(ring)
      scene.add(deliveryMarker)
    }
    deliveryMarker.position.set(dest.x, 0, dest.z)
    deliveryMarker.visible = true
    setEvent('delivery', '外送訂單來了！', `把餐點送到「${dest.label}」的黃色標記處（開車比較快）`, { dest })
  } else if (type === 'coin') {
    const x = THREE.MathUtils.randFloat(-13, 13), z = THREE.MathUtils.randFloat(-1, 14)
    if (!coinMesh) {
      const cg = new THREE.CylinderGeometry(0.55, 0.55, 0.14, 20); disposables.push(cg)
      coinMesh = new THREE.Mesh(cg, mat('#ffd60a', { emissive: '#ffb703', emissiveIntensity: 0.75, metalness: 0.6, roughness: 0.25 }))
      coinMesh.rotation.x = Math.PI / 2
      scene.add(coinMesh)
    }
    coinMesh.position.set(x, 1.0, z)
    coinMesh.visible = true
    setEvent('coin', '路邊有金幣！', '走到金幣的位置撿起來', { x, z })
  } else if (type === 'rain') {
    if (!rainPoints) {
      const count = 900
      const positions = new Float32Array(count * 3)
      for (let i = 0; i < count; i++) {
        positions[i * 3] = (Math.random() - 0.5) * 46
        positions[i * 3 + 1] = Math.random() * 22
        positions[i * 3 + 2] = (Math.random() - 0.5) * 46
      }
      const geo = new THREE.BufferGeometry(); disposables.push(geo)
      geo.setAttribute('position', new THREE.BufferAttribute(positions, 3))
      const pm = new THREE.PointsMaterial({ color: '#9fd0f5', size: 0.16, transparent: true, opacity: 0.85 }); disposables.push(pm)
      rainPoints = new THREE.Points(geo, pm)
      scene.add(rainPoints)
    }
    rainPoints.visible = true
    setEvent('rain', '突然下雨了！', '雨會下 20 秒，小心路滑（車輛照常行駛）', { until: performance.now() + 20000 })
  } else if (type === 'crowd') {
    setEvent('crowd', '客人大量湧入餐廳！', '小鎮居民都出來了，20 秒後結算小費', { until: performance.now() + 20000 })
  } else if (type === 'rival') {
    const names = ['敵對幫派阿龍', '敵對幫派小虎']
    const rivals = names.map((name, i) => {
      const def = { name, mood: 6, color: '#6d213c', x: 0, z: 0, wander: false, lines: () => ['這條街是我們罩的！', '哼，敢不敢跟我們比一場？'] }
      const g = makePerson(def.color, name, 'enemy')
      const ang = i * 2.4 + 0.8
      g.position.set(player.position.x + Math.cos(ang) * 8, 0, player.position.z + Math.sin(ang) * 8)
      collide(g.position)
      const barBg = box(g, [1.1, 0.14, 0.05], '#333333', [0, 2.18, 0])
      const barFg = box(g, [1.04, 0.09, 0.06], '#47c66b', [0, 2.18, 0.01])
      const stars = new THREE.Group(); stars.position.y = 2.3; stars.visible = false
      for (let k = 0; k < 3; k++) {
        const sg = new THREE.OctahedronGeometry(0.13); disposables.push(sg)
        const star = new THREE.Mesh(sg, mat('#ffd60a', { emissive: '#ffb703', emissiveIntensity: 0.7 }))
        star.position.set(Math.cos(k * 2.1) * 0.45, 0, Math.sin(k * 2.1) * 0.45); stars.add(star)
      }
      g.add(stars)
      scene.add(g)
      const npc = { def, group: g, hp: 100, barBg, barFg, stars, state: 'idle', timer: 0, target: null, knock: new THREE.Vector3(), spawn: g.position.clone(), lineIdx: 0, rival: true, attackAt: 0 }
      npcs.push(npc)
      return npc
    })
    setEvent('rival', '敵對幫派來挑釁！', '打倒阿龍和小虎（小弟會幫忙），或開車撞退他們', { rivals })
  }
  return type
}
function onRivalDown() {
  if (activeEvent?.type !== 'rival') return
  if (activeEvent.rivals.every(r => r.hp <= 0)) endEvent('敵對幫派被打退了！小鎮恢復和平', 80)
}
function updateEvents(time, dt) {
  if (!activeEvent) {
    if (nextEventAt && time > nextEventAt) { if (Math.random() < 0.55) { triggerTaiwan(); nextEventAt = time + 45000 + Math.random() * 30000 } else triggerEvent() }
    return
  }
  const ev = activeEvent
  const actorPos = driving.value ? playerCar.position : player.position
  if (ev.type === 'delivery') {
    if (deliveryMarker) deliveryMarker.rotation.y += dt * 2
    if (Math.hypot(actorPos.x - ev.dest.x, actorPos.z - ev.dest.z) < 2.6) endEvent(`送達「${ev.dest.label}」！客人給了小費`, 50)
    else if (time - ev.startedAt > 90000) endEvent('外送訂單取消了，下次動作快一點')
  } else if (ev.type === 'coin') {
    if (coinMesh) { coinMesh.rotation.z += dt * 3; coinMesh.position.y = 1.0 + Math.sin(time / 260) * 0.18 }
    if (Math.hypot(actorPos.x - ev.x, actorPos.z - ev.z) < 1.6) endEvent('撿到金幣！', 20)
    else if (time - ev.startedAt > 60000) endEvent('金幣被別人撿走了…')
  } else if (ev.type === 'rain') {
    if (rainPoints) {
      rainPoints.position.set(player.position.x, 0, player.position.z)
      const pos = rainPoints.geometry.attributes.position
      for (let i = 0; i < pos.count; i++) {
        let y = pos.getY(i) - dt * 17
        if (y < 0) y = 22
        pos.setY(i, y)
      }
      pos.needsUpdate = true
    }
    if (time > ev.until) { if (rainPoints) rainPoints.visible = false; endEvent('雨停了，空氣好清新', 10) }
  } else if (ev.type === 'crowd') {
    residents.forEach(r => { r.group.visible = residentsGroup.visible })
    if (time > ev.until) endEvent('客人吃得很滿意，留下小費！', 30)
  }
}

// ===== 黑幫沙盒追加系統（3D 版）=====
const SAFE_ZONES = [
  { name: '餐廳門口安全區', minX: -4.5, maxX: 4.5, minZ: -0.6, maxZ: 2.2 },
  { name: '專屬車庫安全區', minX: 19.5, maxX: 27, minZ: 6.5, maxZ: 17.5 }
]
const PLACES = [
  { id: 'restaurant', label: '幸福食光餐廳', x: 0, z: 2.8, r: 3.4 },
  { id: 'gun', label: '街角槍店', x: 13, z: -8.2, r: 3.6 },
  { id: 'cafe', label: '幸福網咖', x: -13, z: 8.2, r: 3.6 },
  { id: 'police', label: '警局', x: -19.2, z: 0, r: 3.6 }
]
function actorPos() { return driving.value ? playerCar.position : player.position }
function checkSafeZone() {
  const a = actorPos()
  const zone = SAFE_ZONES.find(z => a.x >= z.minX && a.x <= z.maxX && a.z >= z.minZ && a.z <= z.maxZ)
  const was = inSafeZone.value
  inSafeZone.value = Boolean(zone)
  if (zone && !was && wanted.value > 0) {
    wanted.value = 0; arrestTimer = 0; arrestProgress.value = 0
    policeUnits.forEach(u => { scene.remove(u.car); scene.remove(u.officer) }); policeUnits = []
    showSpeech(`進入${zone.name}，通緝追捕解除！`, 3600)
  }
  return zone
}
function addWanted(n, reason) {
  if (inSafeZone.value) return
  const before = wanted.value
  wanted.value = Math.min(5, wanted.value + n)
  lastSeenAt = performance.now()
  if (wanted.value > before) showSpeech(`通緝 ${wanted.value} 星（${reason}）警察來了！躲進安全區或甩掉視線`, 3400)
  syncPolice()
}
function syncPolice() {
  const want = wanted.value
  while (policeUnits.length < want) {
    const car = makeCar('#f4f6f8')
    const stripe = box(car, [1.92, 0.2, 0.97], '#2456a6', [0, 0.62, 0])
    const sign = nameSprite('警車'); sign.position.set(0, 2.1, 0); sign.scale.set(2.2, 0.55, 1); car.add(sign)
    const lightR = box(car, [0.3, 0.16, 0.3], '#ef534e', [-0.2, 1.28, 0], { emissive: '#ef534e', emissiveIntensity: 1.6 })
    const lightB = box(car, [0.3, 0.16, 0.3], '#3a86ff', [0.2, 1.28, 0], { emissive: '#3a86ff', emissiveIntensity: 1.6 })
    const edge = [[-24, 17], [24, 17], [17, -24], [-17, -24], [0, 24]][policeUnits.length % 5]
    car.position.set(edge[0], 0.04, edge[1]); scene.add(car)
    const officer = makePerson('#2456a6', '警察', 'enemy'); officer.position.copy(car.position); scene.add(officer)
    policeUnits.push({ car, officer, lightR, lightB, speed: 0 })
  }
  while (policeUnits.length > want) { const u = policeUnits.pop(); scene.remove(u.car); scene.remove(u.officer) }
}
function updatePolice(time, dt) {
  if (!wanted.value) { arrestProgress.value = 0; return }
  syncPolice()
  const target = actorPos()
  let seen = false
  policeUnits.forEach((u, i) => {
    const to = target.clone().sub(u.car.position).setY(0)
    const dist = to.length()
    if (dist < 20) seen = true
    const maxSpeed = (driving.value ? 13.5 : 8.6) + wanted.value * 0.7
    u.speed = THREE.MathUtils.damp(u.speed, dist > 2.4 ? maxSpeed : 0, 1.8, dt)
    if (dist > 0.1) {
      to.normalize()
      u.car.position.addScaledVector(to, u.speed * dt)
      collide(u.car.position)
      u.car.rotation.y = Math.atan2(-to.z, to.x)
    }
    u.car.userData.wheels.forEach(w => { w.rotation.y += u.speed * dt / 0.19 })
    const blink = Math.floor(time / 220 + i) % 2 === 0
    u.lightR.material.emissiveIntensity = blink ? 2.2 : 0.15
    u.lightB.material.emissiveIntensity = blink ? 0.15 : 2.2
    // 警員在車旁追人（步行貼身逮捕判定）
    const offTarget = target.clone().add(new THREE.Vector3(Math.cos(i * 2.2) * 1.1, 0, Math.sin(i * 2.2) * 1.1))
    const oto = offTarget.sub(u.officer.position).setY(0)
    if (u.officer.position.distanceTo(u.car.position) > 16) u.officer.position.copy(u.car.position)
    if (oto.length() > 0.3) { oto.normalize(); u.officer.position.addScaledVector(oto, Math.min(oto.length(), dt * 7.4)); u.officer.rotation.y = Math.atan2(oto.x, oto.z) }
    u.officer.visible = u.officer.position.distanceTo(target) < 16
  })
  if (seen) lastSeenAt = time
  else if (time - lastSeenAt > CONFIG.wantedDecaySec * 1000) {
    wanted.value = Math.max(0, wanted.value - 1); lastSeenAt = time; syncPolice()
    showSpeech(wanted.value ? `警察跟丟了，通緝降為 ${wanted.value} 星`: '通緝解除，警察收隊了', 3000)
  }
  // 逮捕：步行被警員貼身 3 秒
  const nearOfficer = !driving.value && policeUnits.some(u => u.officer.visible && u.officer.position.distanceTo(player.position) < 2.2)
  if (nearOfficer && !inSafeZone.value) {
    arrestTimer += dt; arrestProgress.value = Math.min(1, arrestTimer / CONFIG.arrestSec)
    if (arrestTimer >= CONFIG.arrestSec) arrestPlayer()
  } else { arrestTimer = Math.max(0, arrestTimer - dt * 2); arrestProgress.value = arrestTimer / CONFIG.arrestSec }
}
function arrestPlayer() {
  const lost = Math.floor(coins.value / 2); coins.value -= lost
  wanted.value = 0; arrestTimer = 0; arrestProgress.value = 0
  policeUnits.forEach(u => { scene.remove(u.car); scene.remove(u.officer) }); policeUnits = []
  if (driving.value) exitCar()
  player.position.set(-18.6, 0, 2.6); hp.value = Math.max(hp.value, 50)
  showSpeech(`你被逮捕了！罰款 $${lost}，在警局門口重生`, 4600)
  eventBanner.value = '被逮捕'; eventObjective.value = `損失 $${lost}，通緝解除`
  setTimeout(() => { if (!activeEvent) { eventBanner.value = ''; eventObjective.value = ''} }, 5000)
}
function damagePlayer(amount, label) {
  if (performance.now() < dodgeUntil) { showSpeech('閃避成功！', 1200); return }
  let dmg = amount
  if (blocking && stamina.value > 0) { dmg = Math.round(amount * 0.25); stamina.value = Math.max(0, stamina.value - 12) }
  hp.value = Math.max(0, hp.value - dmg)
  camShake = Math.max(camShake, blocking ? 0.12 : 0.3)
  if (robState) cancelRob('被打中斷了搶劫！')
  if (label) showSpeech(label, 2000)
  if (hp.value <= 0) playerDown()
}
function playerDown() {
  showSpeech('你倒下了…在餐廳門口醒來，先吃點東西回復吧', 4200)
  hp.value = 60; stamina.value = 60; wanted.value = 0
  policeUnits.forEach(u => { scene.remove(u.car); scene.remove(u.officer) }); policeUnits = []
  if (driving.value) exitCar()
  player.position.set(0, 0, 4.6)
  if (!missionDone) resetMission()
}
function spawnDrop(x, z, amount) {
  const g = new THREE.Group()
  const cg = new THREE.CylinderGeometry(0.4, 0.4, 0.12, 16); disposables.push(cg)
  const coin = new THREE.Mesh(cg, mat('#ffd60a', { emissive: '#ffb703', emissiveIntensity: 0.8, metalness: 0.6, roughness: 0.25 }))
  coin.rotation.x = Math.PI / 2; coin.position.y = 0.8; g.add(coin)
  const sign = nameSprite(`$${amount}`); sign.position.y = 1.7; sign.scale.set(1.5, 0.4, 1); g.add(sign)
  g.position.set(x, 0, z); scene.add(g)
  drops.push({ group: g, amount })
}
function updateDrops(time) {
  for (let i = drops.length - 1; i >= 0; i--) {
    const d = drops[i]; d.group.rotation.y += 0.05
    if (actorPos().distanceTo(d.group.position) < 1.7) {
      coins.value += d.amount; showSpeech(`撿到 $${d.amount}，目前 $${coins.value}`, 2200)
      scene.remove(d.group); drops.splice(i, 1)
    }
  }
}
function makeFighterNpc(name, color, x, z, opts = {}) {
  const def = { name, mood: 6, color, x, z, wander: false, lines: () => opts.lines || ['哼！'] }
  const g = makePerson(color, name, 'enemy'); g.position.set(x, 0, z)
  const barBg = box(g, [1.1, 0.14, 0.05], '#333333', [0, 2.18, 0])
  const barFg = box(g, [1.04, 0.09, 0.06], '#47c66b', [0, 2.18, 0.01])
  const stars = new THREE.Group(); stars.position.y = 2.3; stars.visible = false
  for (let k = 0; k < 3; k++) {
    const sg = new THREE.OctahedronGeometry(0.13); disposables.push(sg)
    const star = new THREE.Mesh(sg, mat('#ffd60a', { emissive: '#ffb703', emissiveIntensity: 0.7 }))
    star.position.set(Math.cos(k * 2.1) * 0.45, 0, Math.sin(k * 2.1) * 0.45); stars.add(star)
  }
  g.add(stars); scene.add(g)
  const npc = { def, group: g, hp: opts.hp || 100, barBg, barFg, stars, state: 'idle', timer: 0, target: null, knock: new THREE.Vector3(), spawn: new THREE.Vector3(x, 0, z), lineIdx: 0, attackAt: 0, ...opts.flags }
  npcs.push(npc); return npc
}
function buildMission() {
  thugs = [
    makeFighterNpc('收保護費混混阿炮', '#4a4a4a', -2.6, 5.6, { flags: { thug: true }, lines: ['這家餐廳要交保護費啦！', '識相點，錢拿出來！'] }),
    makeFighterNpc('收保護費混混小黑', '#5c374c', 0.2, 6.6, { flags: { thug: true }, lines: ['不交錢就別想做生意！'] }),
    makeFighterNpc('收保護費混混大頭', '#37474f', 2.8, 5.6, { flags: { thug: true }, lines: ['老大說今天一定要收到！'] })
  ]
  missionDown = 0
  missionText.value = '主線第一關「趕走混混」：打倒餐廳門外 3 個收保護費混混（0/3），獎勵 $300'}
function resetMission() {
  thugs.forEach(t => {
    t.hp = 100; t.state = 'idle'; t.group.visible = true; t.group.rotation.x = 0; t.group.position.copy(t.spawn)
    t.barFg.scale.x = 1; t.barFg.position.x = 0; t.barFg.material.color.set('#47c66b'); t.stars.visible = false
  })
  missionDown = 0
  missionText.value = '主線第一關「趕走混混」：再挑戰一次！打倒 3 個混混（0/3），獎勵 $300'}
function onThugDown(npc) {
  missionDown += 1
  spawnDrop(npc.group.position.x, npc.group.position.z, 20 + Math.floor(Math.random() * 31))
  if (missionDown >= 3 && !missionDone) {
    missionDone = true; coins.value += CONFIG.missionReward
    missionText.value = `主線第一關完成！餐廳恢復和平，獲得 $${CONFIG.missionReward}`
    eventBanner.value = '主線第一關「趕走混混」完成！'; eventObjective.value = `獲得 $${CONFIG.missionReward}，目前 $${coins.value}`
    showSpeech('店員小晴：謝謝你趕走混混！這是謝禮 $300', 4600)
  } else {
    missionText.value = `主線第一關「趕走混混」：已打倒 ${missionDown}/3，繼續加油！`
    showSpeech(`打倒一個混混！（${missionDown}/3）`, 2600)
  }
}
function buildPlaces() {
  // 建築標示：槍店、網咖、警局（沿用既有建築位置加招牌）
  const labels = [['街角槍店', 13, -8.6], ['幸福網咖', -13, 8.6], ['警局', -22, 3.4], ['專屬車庫（安全區）', 23.5, 17.8]]
  for (const [text, x, z] of labels) { const s = nameSprite(text); s.position.set(x, 4.6, z); s.scale.set(3.8, 0.95, 1); scene.add(s) }
  for (const zone of SAFE_ZONES) {
    const w = zone.maxX - zone.minX, d = zone.maxZ - zone.minZ
    const g = new THREE.PlaneGeometry(w, d); disposables.push(g)
    const m = new THREE.Mesh(g, new THREE.MeshBasicMaterial({ color: '#47c66b', transparent: true, opacity: 0.22, side: THREE.DoubleSide, depthWrite: false }))
    disposables.push(m.material)
    m.rotation.x = -Math.PI / 2; m.position.set((zone.minX + zone.maxX) / 2, 0.07, (zone.minZ + zone.maxZ) / 2)
    scene.add(m); safeMeshes.push(m)
    const s = nameSprite('安全區'); s.position.set((zone.minX + zone.maxX) / 2, 2.6, zone.maxZ - 0.4); scene.add(s)
  }
  // 玩家手槍模型（切換武器時顯示在右手）
  gunMesh = new THREE.Group()
  box(gunMesh, [0.1, 0.14, 0.42], '#2b2b2b', [0, 0, 0.18], { metalness: 0.6, roughness: 0.35 })
  box(gunMesh, [0.09, 0.26, 0.12], '#4a3728', [0, -0.16, 0.02])
  gunMesh.position.set(0, -0.52, 0.08); gunMesh.visible = false
  playerArmR.add(gunMesh)
}
function updateNearPlace() {
  const a = player.position
  const place = PLACES.find(pl => Math.hypot(a.x - pl.x, a.z - pl.z) < pl.r)
  nearPlace.value = driving.value ? '': (place?.id || '')
}
function interact() {
  if (driving.value) { exitCar(); return }
  if (nearCar.value && !dialog.value) { enterCar(); return }
  const place = nearPlace.value
  if (place === 'restaurant') return eatMeal()
  if (place === 'gun') return buyAmmo()
  if (place === 'cafe') return openCafe()
  if (taiwanInteract()) return
  talk()
}
function eatMeal() {
  if (coins.value < CONFIG.mealCost) { showSpeech(`錢不夠，吃飯要 $${CONFIG.mealCost}（目前 $${coins.value}）`, 3000); return }
  coins.value -= CONFIG.mealCost; hp.value = 100; stamina.value = 100
  showSpeech(`吃了${dish(0).title}，HP 回滿！（-$${CONFIG.mealCost}，剩 $${coins.value}）`, 3600)
}
function buyAmmo() {
  if (coins.value < CONFIG.ammoPrice) { showSpeech(`錢不夠，子彈一盒 $${CONFIG.ammoPrice}`, 3000); return }
  if (reserve.value >= CONFIG.maxReserve) { showSpeech('備用子彈已滿', 2400); return }
  coins.value -= CONFIG.ammoPrice
  reserve.value = Math.min(CONFIG.maxReserve, reserve.value + CONFIG.ammoPack)
  showSpeech(`買了 ${CONFIG.ammoPack} 發子彈（-$${CONFIG.ammoPrice}，備用 ${reserve.value} 發）按 Q 切換手槍`, 3600)
}
function openCafe() { cafeOpen.value = true; closeDialog() }
function cafePlay() {
  if (cafeGame.value) return
  if (coins.value < CONFIG.cafeCost) { showSpeech(`錢不夠，上機要 $${CONFIG.cafeCost}`, 3000); return }
  coins.value -= CONFIG.cafeCost; stamina.value = 100
  cafeGame.value = { score: 0, endsAt: performance.now() + 15000, x: 20 + Math.random() * 60, y: 20 + Math.random() * 55 }
  showSpeech(`上機成功，體力回滿！15 秒內狂點金幣目標賺錢`, 3400)
}
function cafeHit() {
  const g = cafeGame.value; if (!g) return
  g.score += 1; g.x = 8 + Math.random() * 80; g.y = 10 + Math.random() * 70
}
function updateCafe(time) {
  const g = cafeGame.value; if (!g) return
  if (time > g.endsAt) {
    const reward = g.score * 3; coins.value += reward
    showSpeech(`網咖小遊戲結束：點中 ${g.score} 次，賺 $${reward}`, 4000)
    cafeGame.value = null
  }
}
function acceptCommission() {
  if (commission) { showSpeech('已有進行中的委託，先送完它', 2600); return }
  const dest = ROUTE_DESTS[1 + Math.floor(Math.random() * (ROUTE_DESTS.length - 1))]
  commission = { dest, deadline: performance.now() + 60000 }
  if (!deliveryMarker) triggerEvent('delivery') // 建立標記（同時觸發外送事件不衝突）
  if (deliveryMarker) { deliveryMarker.position.set(dest.x, 0, dest.z); deliveryMarker.visible = true }
  cafeOpen.value = false
  eventBanner.value = '限時送件委託'; eventObjective.value = `60 秒內送到「${dest.label}」，完成得 $${CONFIG.commissionReward}`
  showSpeech(`接下委託：送到${dest.label}，限時 60 秒！`, 4000)
}
function updateCommission(time) {
  if (!commission) return
  if (deliveryMarker) deliveryMarker.rotation.y += 0.04
  const a = actorPos()
  if (Math.hypot(a.x - commission.dest.x, a.z - commission.dest.z) < 2.8) {
    coins.value += CONFIG.commissionReward
    eventBanner.value = '委託完成！'; eventObjective.value = `獲得 $${CONFIG.commissionReward}，目前 $${coins.value}`
  showSpeech(`送件完成，賺 $${CONFIG.commissionReward}！`, 4000)
    commission = null; if (deliveryMarker && activeEvent?.type !== 'delivery') deliveryMarker.visible = false
  } else if (time > commission.deadline) {
    eventBanner.value = '委託逾時'; eventObjective.value = '下次開車送比較快'
  commission = null; if (deliveryMarker && activeEvent?.type !== 'delivery') deliveryMarker.visible = false
  }
}
// --- 武器 ---
function toggleWeapon() {
  if (driving.value) return
  weapon.value = weapon.value === 'fist'? 'gun' : 'fist'
  if (gunMesh) gunMesh.visible = weapon.value === 'gun'
  showSpeech(weapon.value === 'gun'? `切換手槍（彈藥 ${ammo.value}/${reserve.value}，點擊或射擊鈕開槍，R 換彈）`: '切換拳頭', 2800)
}
function reload() {
  if (weapon.value !== 'gun'|| reloading.value || ammo.value >= CONFIG.magSize || reserve.value <= 0) return
  reloading.value = true; reloadUntil = performance.now() + 1000
  showSpeech('換彈匣中…', 1200)
}
function segmentBlocked(x1, z1, x2, z2) {
  for (const c of colliders) {
    // 線段與 AABB 相交（取樣近似，足夠擋建築）
    for (let t = 0.08; t < 0.96; t += 0.08) {
      const x = x1 + (x2 - x1) * t, z = z1 + (z2 - z1) * t
      if (x > c.minX && x < c.maxX && z > c.minZ && z < c.maxZ) return { x, z }
    }
  }
  return null
}
function shoot() {
  if (driving.value || weapon.value !== 'gun') return
  const now = performance.now()
  if (now - lastShotAt < 260 || reloading.value) return
  if (inSafeZone.value) { showSpeech('安全區內不能開槍！', 2400); return }
  if (ammo.value <= 0) { showSpeech('沒子彈了！按 R 換彈匣，或去街角槍店買', 2800); return }
  lastShotAt = now; ammo.value -= 1
  camShake = Math.max(camShake, 0.22)
  // 自動瞄準最近目標（16 公尺內），否則朝玩家面向
  let target = null, bestD = 16
  for (const npc of npcs) {
    if (npc.state === 'down'|| npc.state === 'falling') continue
    const d = player.position.distanceTo(npc.group.position)
    if (d < bestD && !segmentBlocked(player.position.x, player.position.z, npc.group.position.x, npc.group.position.z)) { bestD = d; target = npc }
  }
  const from = player.position.clone(); from.y = 1.45
  let to
  if (target) { to = target.group.position.clone(); to.y = 1.3; player.lookAt(target.group.position.x, 0, target.group.position.z); playerHeading = Math.atan2(target.group.position.x - player.position.x, target.group.position.z - player.position.z) }
  else to = from.clone().add(new THREE.Vector3(Math.sin(playerHeading) * 14, -0.1, Math.cos(playerHeading) * 14))
  const blockedAt = segmentBlocked(from.x, from.z, to.x, to.z)
  const end = blockedAt ? new THREE.Vector3(blockedAt.x, 1.3, blockedAt.z) : to
  const geo = new THREE.BufferGeometry().setFromPoints([from, end]); disposables.push(geo)
  const line = new THREE.Line(geo, new THREE.LineBasicMaterial({ color: '#ffd60a', transparent: true, opacity: 0.95 }))
  disposables.push(line.material); scene.add(line)
  tracers.push({ line, until: now + 130 })
  playerArmR.rotation.x = -1.5
  addWanted(2, '開槍')
  if (target && !blockedAt) {
    const dir = target.group.position.clone().sub(player.position)
    damageNpc(target, 50, dir, `${target.def.name}：啊！中彈了！（卡通無血）`)
    fightTarget = target; fightUntil = now + 4500
  } else if (blockedAt) showSpeech('子彈被建築擋住了', 1600)
  if (ammo.value === 0) showSpeech('彈匣空了，按 R 換彈匣', 2200)
}
// --- 搶劫 ---
function nearestRobTarget() {
  let best = null, bestD = 2.6
  for (const r of residents) {
    if (!r.group.visible || r.robbed) continue
    const d = player.position.distanceTo(r.group.position)
    if (d < bestD) { bestD = d; best = { kind: 'resident', ref: r, group: r.group, name: r.def.name } }
  }
  for (const npc of npcs) {
    if (npc.thug || npc.rival || npc.state === 'down'|| npc.robbed) continue
    const d = player.position.distanceTo(npc.group.position)
    if (d < bestD) { bestD = d; best = { kind: 'npc', ref: npc, group: npc.group, name: npc.def.name } }
  }
  return best
}
function startRob() {
  if (driving.value || robState) return
  if (inSafeZone.value) { showSpeech('安全區內不能搶劫！', 2400); return }
  const target = nearestRobTarget()
  if (!target) { showSpeech('附近沒有可搶的路人（靠近路人按 G）', 2400); return }
  robState = { target, startedAt: performance.now(), x: player.position.x, z: player.position.z }
  robProgress.value = 0
  showSpeech(`搶劫${target.name}中…站著別動 2 秒`, 2600)
}
function cancelRob(reason) {
  if (!robState) return
  robState = null; robProgress.value = 0
  if (reason) showSpeech(reason, 2600)
}
function updateRob(time) {
  if (!robState) return
  const moved = Math.hypot(player.position.x - robState.x, player.position.z - robState.z)
  if (moved > 0.7) return cancelRob('移動中斷了搶劫！')
  robProgress.value = Math.min(1, (time - robState.startedAt) / 2000)
  if (robProgress.value >= 1) {
    const { target } = robState
    target.ref.robbed = true
    const amount = CONFIG.robMin + Math.floor(Math.random() * (CONFIG.robMax - CONFIG.robMin + 1))
    coins.value += amount
    robState = null; robProgress.value = 0
    addWanted(2, '搶劫')
    const roll = Math.random()
    if (roll < 0.4) showSpeech(`搶到 $${amount}！${target.name}嚇得逃跑了`, 3600)
    else if (roll < 0.7) { showSpeech(`搶到 $${amount}！${target.name}大喊：搶劫啊！有人報警了`, 3600); addWanted(1, '被報警') }
    else { showSpeech(`搶到 $${amount}！${target.name}反抗推了你一下`, 3600); damagePlayer(8) }
    if (target.kind === 'resident') target.ref.speed *= 3.2
  }
}
// --- 台灣街頭隨機事件（與既有事件同時最多 2 件）---
function taiwanBanner(title, objective) {
  eventBanner.value = title; eventObjective.value = objective; showSpeech(title, 4200)
}
function triggerTaiwan(forceType) {
  if (taiwanEvents.length >= 2 && !forceType) return null
  const types = ['scooter', 'grandma', 'argue', 'garbage', 'dog', 'rain']
  const type = forceType || types[Math.floor(Math.random() * types.length)]
  if (type === 'rain') return triggerEvent('rain')
  const ev = { type, startedAt: performance.now(), until: performance.now() + 45000 }
  if (type === 'scooter') {
    const car = cars[Math.floor(Math.random() * cars.length)]
    ev.car = car; ev.offset = 0; ev.until = performance.now() + 12000
    taiwanBanner('三寶駕駛出現！', '一台車突然切車道又逆向，小心閃開（12 秒）')
  } else if (type === 'grandma') {
    const g = makePerson('#9b8fd1', '過馬路阿嬤')
    g.position.set(player.position.x + 7, 0, 14.2); collide(g.position); scene.add(g)
    ev.group = g; ev.helped = false
    taiwanBanner('阿嬤在過馬路', '靠近阿嬤按 E 幫忙提菜（+聲望 +$30），開車別撞到她')
  } else if (type === 'argue') {
    const a = makeFighterNpc('吵架的阿明', '#c56b52', player.position.x + 5, player.position.z + 3, { flags: { arguer: true }, lines: ['你先撞我的！'] })
    const b = makeFighterNpc('吵架的小芬', '#6f8fa6', player.position.x + 6.6, player.position.z + 3, { flags: { arguer: true }, lines: ['明明是你不看路！'] })
    ev.pair = [a, b]
    taiwanBanner('路邊有人吵架！', '靠近按 E 選擇圍觀或勸架')
  } else if (type === 'garbage') {
    const truck = makeCar('#f2a541'); const sign = nameSprite('垃圾車 '); sign.position.y = 2.4; truck.add(sign)
    truck.position.set(-24, 0.04, 18.3); scene.add(truck)
    ev.truck = truck; ev.until = performance.now() + 25000
    residents.forEach(r => { r.group.visible = residentsGroup.visible })
    taiwanBanner('垃圾車來了！給愛麗絲', '居民衝出來倒垃圾，垃圾車沿街行駛')
  } else if (type === 'dog') {
    const g = new THREE.Group()
    box(g, [0.85, 0.45, 0.4], '#b58368', [0, 0.5, 0])
    const hg = new THREE.SphereGeometry(0.26, 12, 10); disposables.push(hg)
    const head = new THREE.Mesh(hg, mat('#c49a7c')); head.position.set(0.55, 0.72, 0); g.add(head)
    box(g, [0.1, 0.3, 0.1], '#8a5f43', [0.45, 1.0, 0.14]); box(g, [0.1, 0.3, 0.1], '#8a5f43', [0.45, 1.0, -0.14])
    const tail = box(g, [0.45, 0.09, 0.09], '#b58368', [-0.6, 0.75, 0]); tail.rotation.z = 0.7
    for (const [lx, lz] of [[-0.3, 0.14], [0.3, 0.14], [-0.3, -0.14], [0.3, -0.14]]) box(g, [0.11, 0.45, 0.11], '#9a6b4f', [lx, 0.22, lz])
    const sign = nameSprite('流浪狗'); sign.position.y = 1.7; g.add(sign)
    g.position.set(player.position.x + 4, 0, player.position.z - 3); collide(g.position); scene.add(g)
    ev.group = g; ev.petted = false
    taiwanBanner('流浪狗擋路', '靠近按 E 摸摸牠（+聲望），牠會跟你一小段')
  }
  taiwanEvents.push(ev)
  return type
}
function endTaiwan(ev, message, reward = 0, rep = 0) {
  if (reward) coins.value += reward
  if (rep) reputation.value += rep
  if (ev.group) scene.remove(ev.group)
  if (ev.truck) scene.remove(ev.truck)
  if (ev.pair) ev.pair.forEach(n => { n.group.visible = false; n.state = 'down'; n.timer = 9999 })
  taiwanEvents = taiwanEvents.filter(e => !(e.type === ev.type && e.startedAt === ev.startedAt))
  if (message) { eventBanner.value = message; eventObjective.value = `${reward ? `+$${reward} `: ''}${rep ? `聲望 ${reputation.value}`: ''}`; showSpeech(message, 4000) }
}
function taiwanInteract() {
  for (const ev of [...taiwanEvents]) {
    if (ev.type === 'grandma'&& ev.group && player.position.distanceTo(ev.group.position) < 3) {
      ev.helped = true
      endTaiwan(ev, '阿嬤：謝謝你幫忙提菜，年輕人真好！', 30, 2)
      return true
    }
    if (ev.type === 'dog'&& ev.group && player.position.distanceTo(ev.group.position) < 3) {
      ev.petted = true; ev.until = performance.now() + 20000
      reputation.value += 1
      showSpeech('摸摸流浪狗，牠開心地搖尾巴跟著你（聲望 +1）', 3600)
      return true
    }
    if (ev.type === 'argue'&& ev.pair && player.position.distanceTo(ev.pair[0].group.position) < 3.6) {
      choicePanel.value = { ev }
      return true
    }
  }
  return false
}
function resolveArgue(mediate) {
  const ev = choicePanel.value?.ev; choicePanel.value = null
  if (!ev) return
  if (mediate) endTaiwan(ev, '你成功勸架，兩人握手言和（聲望 +3）', 0, 3)
  else endTaiwan(ev, '你圍觀看熱鬧，他們吵完自己散了', 0, 0)
}
function updateTaiwan(time, dt) {
  for (const ev of [...taiwanEvents]) {
    if (ev.type === 'scooter'&& ev.car) {
      // 突然切車道/逆向：橫向偏移來回
      ev.offset = Math.sin((time - ev.startedAt) / 700) * 2.6
      ev.car.position.x += Math.cos(ev.car.rotation.y) * 0 // 保持原環路，偏移在 pose 後疊加
      ev.car.position.z += ev.offset * dt * 2.2
      if (time > ev.until) endTaiwan(ev, '三寶駕駛開走了，虛驚一場')
    } else if (ev.type === 'grandma'&& ev.group) {
      ev.group.position.z -= dt * 0.55
      ev.group.rotation.y = Math.PI
      if (driving.value && Math.abs(carSpeed) > 2 && playerCar.position.distanceTo(ev.group.position) < 1.8) {
        reputation.value -= 3
        endTaiwan(ev, '差點撞到阿嬤！路人圍觀指責（聲望 -3）')
      } else if (ev.group.position.z < 8 || time > ev.until) endTaiwan(ev, '阿嬤平安過馬路了')
    } else if (ev.type === 'argue'&& ev.pair) {
      ev.pair.forEach((n, i) => { n.group.rotation.y = Math.atan2(ev.pair[1 - i].group.position.x - n.group.position.x, ev.pair[1 - i].group.position.z - n.group.position.z); n.group.position.y = Math.abs(Math.sin(time / 180 + i * 2)) * 0.09 })
      if (time > ev.until) endTaiwan(ev, '吵架的人散了')
    } else if (ev.type === 'garbage'&& ev.truck) {
      ev.truck.position.x += dt * 3.2
      ev.truck.userData.wheels.forEach(w => { w.rotation.y += dt * 16 })
      if (Math.floor(time / 900) % 3 === 0) showSpeech('垃圾車音樂播放中，居民提著垃圾衝出來！', 900)
      if (ev.truck.position.x > 26 || time > ev.until) endTaiwan(ev, '垃圾車開走了，街道乾淨了', 0, 1)
    } else if (ev.type === 'dog'&& ev.group) {
      if (ev.petted) {
        const to = player.position.clone().sub(ev.group.position).setY(0)
        if (to.length() > 1.6) { to.normalize(); ev.group.position.addScaledVector(to, dt * 4.6); collide(ev.group.position); ev.group.rotation.y = Math.atan2(-to.z, to.x) }
      }
      if (time > ev.until) endTaiwan(ev, '流浪狗跑去玩了，下次見')
    }
  }
}

function buildScene() {
  scene = new THREE.Scene()
  scene.background = new THREE.Color('#f0a56e')
  scene.fog = new THREE.Fog('#e89a68', 55, 115)
  camera = new THREE.PerspectiveCamera(50, 1, 0.1, 200)
  hemiLight = new THREE.HemisphereLight('#ffffff', '#8fb37b', 0.95); scene.add(hemiLight)
  const sun = new THREE.DirectionalLight('#fff2d8', 1.9); sunLight = sun
  sun.position.set(22, 32, 14); sun.castShadow = true
  sun.shadow.mapSize.set(2048, 2048)
  sun.shadow.camera.left = -40; sun.shadow.camera.right = 40; sun.shadow.camera.top = 40; sun.shadow.camera.bottom = -40; sun.shadow.bias = -0.0004
  scene.add(sun)

  // 地面：草地、磁磚廣場、人行道、路緣、柏油道路（程式繪製紋理，無外部圖片）
  const makeTex = (size, draw, rx, ry) => {
    const c = document.createElement('canvas'); c.width = c.height = size
    draw(c.getContext('2d'), size)
    const t = new THREE.CanvasTexture(c)
    t.wrapS = t.wrapT = THREE.RepeatWrapping; t.repeat.set(rx, ry)
    t.colorSpace = THREE.SRGBColorSpace; t.anisotropy = 4; disposables.push(t)
    return t
  }
  const grassTex = makeTex(256, (ctx, S) => {
    ctx.fillStyle = '#87a96f'; ctx.fillRect(0, 0, S, S)
    for (let i = 0; i < 2600; i++) {
      ctx.fillStyle = ['#7a9c62', '#93b57c', '#82a46a'][i % 3]
      ctx.fillRect(Math.random() * S, Math.random() * S, 2, 3 + Math.random() * 4)
    }
  }, 26, 26)
  const tileTex = makeTex(256, (ctx, S) => {
    const n = 4, cell = S / n
    for (let i = 0; i < n; i++) for (let j = 0; j < n; j++) {
      ctx.fillStyle = (i + j) % 2 ? '#d9cdb2' : '#cfc0a4'
      ctx.fillRect(i * cell, j * cell, cell, cell)
      for (let k = 0; k < 90; k++) { ctx.fillStyle = 'rgba(120,100,70,.14)'; ctx.fillRect(i * cell + Math.random() * cell, j * cell + Math.random() * cell, 2, 2) }
    }
    ctx.strokeStyle = 'rgba(105,90,64,.85)'; ctx.lineWidth = 3
    for (let i = 0; i <= n; i++) {
      ctx.beginPath(); ctx.moveTo(i * cell, 0); ctx.lineTo(i * cell, S); ctx.stroke()
      ctx.beginPath(); ctx.moveTo(0, i * cell); ctx.lineTo(S, i * cell); ctx.stroke()
    }
  }, 19, 19)
  const walkTex = makeTex(256, (ctx, S) => {
    const n = 2, cell = S / n
    for (let i = 0; i < n; i++) for (let j = 0; j < n; j++) {
      ctx.fillStyle = (i + j) % 2 ? '#c9bda6' : '#bfb096'
      ctx.fillRect(i * cell, j * cell, cell, cell)
    }
    ctx.strokeStyle = 'rgba(96,82,60,.9)'; ctx.lineWidth = 4
    for (let i = 0; i <= n; i++) {
      ctx.beginPath(); ctx.moveTo(i * cell, 0); ctx.lineTo(i * cell, S); ctx.stroke()
      ctx.beginPath(); ctx.moveTo(0, i * cell); ctx.lineTo(S, i * cell); ctx.stroke()
    }
    ctx.fillStyle = 'rgba(214,164,65,.85)'
    for (let i = 0; i < 6; i++) { ctx.beginPath(); ctx.arc(24 + i * 42, S / 2, 7, 0, Math.PI * 2); ctx.fill() }
  }, 16, 1.4)
  const asphaltTex = makeTex(256, (ctx, S) => {
    ctx.fillStyle = '#565e66'; ctx.fillRect(0, 0, S, S)
    for (let i = 0; i < 3200; i++) {
      ctx.fillStyle = ['#4c545c', '#626b73', '#59626a'][i % 3]
      ctx.fillRect(Math.random() * S, Math.random() * S, 2, 2)
    }
  }, 20, 2)
  const groundG = new THREE.PlaneGeometry(90, 90); disposables.push(groundG)
  const ground = new THREE.Mesh(groundG, mat('#ffffff', { map: grassTex, roughness: 1 }))
  ground.rotation.x = -Math.PI / 2; ground.position.y = -0.05; ground.receiveShadow = true; scene.add(ground)
  const plazaG = new THREE.PlaneGeometry(38, 38); disposables.push(plazaG)
  const plaza = new THREE.Mesh(plazaG, mat('#ffffff', { map: tileTex, roughness: 0.95 }))
  plaza.rotation.x = -Math.PI / 2; plaza.position.y = 0.005; plaza.receiveShadow = true; scene.add(plaza)
  for (const [w, d, x, z, rot] of [[33, 2.6, 0, 15.6, 0], [33, 2.6, 0, -15.6, 0], [2.6, 33, 15.6, 0, 1], [2.6, 33, -15.6, 0, 1]]) {
    const wg = new THREE.PlaneGeometry(w, d); disposables.push(wg)
    const tex = walkTex.clone(); tex.needsUpdate = true; disposables.push(tex)
    if (rot) { tex.rotation = Math.PI / 2; tex.center.set(0.5, 0.5) }
    const walk = new THREE.Mesh(wg, mat('#ffffff', { map: tex, roughness: 0.95 }))
    walk.rotation.x = -Math.PI / 2; walk.position.set(x, 0.025, z); walk.receiveShadow = true; scene.add(walk)
  }
  for (const [w, d, x, z] of [[64, 5.2, 0, 17], [64, 5.2, 0, -17], [5.2, 64, 17, 0], [5.2, 64, -17, 0]]) {
    const rg = new THREE.PlaneGeometry(w, d); disposables.push(rg)
    const tex = asphaltTex.clone(); tex.needsUpdate = true; disposables.push(tex)
    if (w < d) { tex.rotation = Math.PI / 2; tex.center.set(0.5, 0.5) }
    const road = new THREE.Mesh(rg, mat('#ffffff', { map: tex, roughness: 0.96 }))
    road.rotation.x = -Math.PI / 2; road.position.set(x, 0.015, z); road.receiveShadow = true; scene.add(road)
  }
  // 路緣石：沿道路兩側紅白相間（避開路口與斑馬線缺口）
  const curbSegs = [[-32, -20.5], [-13.5, 13.5], [20.5, 32]]
  for (const edge of [14.35, -14.35, 19.65, -19.65]) {
    for (const [a, b] of curbSegs) {
      const len = b - a, n = Math.floor(len / 1.6)
      for (let i = 0; i < n; i++) {
        const t = a + (i + 0.5) * (len / n)
        const col = i % 2 ? '#e8e2d4' : '#c0534a'
        const c1 = box(scene, [len / n - 0.04, 0.16, 0.3], col, [t, 0.08, edge]); c1.castShadow = false
        const c2 = box(scene, [0.3, 0.16, len / n - 0.04], col, [edge, 0.08, t]); c2.castShadow = false
      }
    }
  }

  // 餐廳（中央偏北）與周邊建築
  addBuilding(0, -4, 9, 6, 4.2, '#f7f1e7', '#2f5a45', '幸福食光餐廳')
  addBuilding(-13, -11, 4.4, 4, 3.2, '#f1e2c8', '#a4543f')
  addBuilding(13, -11, 4.4, 4, 3.6, '#e9d9c3', '#6d7f8f')
  addBuilding(-13, 11, 4.6, 4, 3.0, '#f0dcc4', '#a84a34')
  addBuilding(13, 11, 4.6, 4, 3.4, '#f5e6d6', '#8a5a46')
  addBuilding(-22, 0, 4.2, 4, 3.8, '#e6e2d2', '#707a70')
  addBuilding(22, 0, 4.2, 4, 3.1, '#dcc3a4', '#8f4d3a')
  for (const [x, z] of [[-8, -11], [8, -11], [-8, 13], [8, 13], [-20, -13], [20, -13], [-20, 14], [20, 14], [-11, 4], [11, 4]]) addTree(x, z)
  // 戶外桌椅
  for (const x of [-5.5, 5.5]) {
    const tg = new THREE.CylinderGeometry(0.55, 0.55, 0.09, 14); disposables.push(tg)
    const table = new THREE.Mesh(tg, mat('#e9dcc6')); table.position.set(x, 0.8, 2.5); table.castShadow = true; scene.add(table)
    const ug = new THREE.ConeGeometry(1.4, 0.55, 10); disposables.push(ug)
    const umb = new THREE.Mesh(ug, mat('#2f5a45')); umb.position.set(x, 2.5, 2.5); umb.castShadow = true; scene.add(umb)
    colliders.push({ minX: x - 0.7, maxX: x + 0.7, minZ: 1.8, maxZ: 3.2 })
  }

  player = makePerson('#d9534f', '你')
  player.position.set(0, 0, 13)
  const ringG = new THREE.RingGeometry(0.5, 0.68, 24); disposables.push(ringG)
  const ring = new THREE.Mesh(ringG, new THREE.MeshBasicMaterial({ color: '#ffb703', side: THREE.DoubleSide, transparent: true, opacity: 0.9 }))
  disposables.push(ring.material)
  ring.rotation.x = -Math.PI / 2; ring.position.y = 0.04; player.add(ring)
  scene.add(player)
  playerArmR = player.userData.limbs.armR

  NPC_DEFS.forEach((def) => {
    const g = makePerson(def.color, def.name)
    g.position.set(def.x, 0, def.z)
    // 血量條
    const barBg = box(g, [1.1, 0.14, 0.05], '#333333', [0, 2.18, 0])
    const barFg = box(g, [1.04, 0.09, 0.06], '#47c66b', [0, 2.18, 0.01])
    // 星星（被打時出現）
    const stars = new THREE.Group(); stars.position.y = 2.3; stars.visible = false
    for (let i = 0; i < 3; i++) {
      const sg = new THREE.OctahedronGeometry(0.13); disposables.push(sg)
      const star = new THREE.Mesh(sg, mat('#ffd60a', { emissive: '#ffb703', emissiveIntensity: 0.7 }))
      star.position.set(Math.cos(i * 2.1) * 0.45, 0, Math.sin(i * 2.1) * 0.45)
      stars.add(star)
    }
    g.add(stars)
    scene.add(g)
    npcs.push({ def, group: g, hp: 100, barBg, barFg, stars, state: 'idle', timer: Math.random() * 2, target: null, knock: new THREE.Vector3(), spawn: new THREE.Vector3(def.x, 0, def.z), lineIdx: 0 })
  })
  buildPlayerCar()
  buildFollowers()
  buildPlaces()
  buildMission()
  buildStreetFurniture()
  buildTrafficSignals()
  buildCars()
  buildResidents()
  applyPeriod()
  applyLayers()
}

function collide(pos) {
  pos.x = THREE.MathUtils.clamp(pos.x, -27, 27)
  pos.z = THREE.MathUtils.clamp(pos.z, -27, 27)
  for (const c of colliders) {
    if (pos.x > c.minX && pos.x < c.maxX && pos.z > c.minZ && pos.z < c.maxZ) {
      const pushLeft = pos.x - c.minX, pushRight = c.maxX - pos.x
      const pushUp = pos.z - c.minZ, pushDown = c.maxZ - pos.z
      const min = Math.min(pushLeft, pushRight, pushUp, pushDown)
      if (min === pushLeft) pos.x = c.minX
      else if (min === pushRight) pos.x = c.maxX
      else if (min === pushUp) pos.z = c.minZ
      else pos.z = c.maxZ
    }
  }
}

function nearestNpc(maxDist = 3.2) {
  let best = null, bestD = maxDist
  for (const npc of npcs) {
    if (npc.state === 'down') continue
    const d = player.position.distanceTo(npc.group.position)
    if (d < bestD) { bestD = d; best = npc }
  }
  return best
}

function talk() {
  if (driving.value) return
  const npc = dialog.value?.npc || nearestNpc()
  if (!npc) return
  npc.group.lookAt(player.position.x, 0, player.position.z)
  const lines = npc.def.lines()
  dialog.value = { npc, text: lines[npc.lineIdx % lines.length] }
  npc.lineIdx += 1
}
function closeDialog() { dialog.value = null }

let lastPunchAt = 0
function punch() {
  if (driving.value) { showSpeech('叭叭！（開車中按 E 下車，空白鍵手剎）', 1400); return }
  if (weapon.value === 'gun') return shoot()
  const nowMs = performance.now()
  if (nowMs - lastPunchAt < 280) return
  if (stamina.value < 8) { showSpeech('體力不足！去餐廳吃飯或網咖上機回復', 2200); return }
  lastPunchAt = nowMs
  stamina.value = Math.max(0, stamina.value - 8)
  comboStep = nowMs - lastComboAt < 950 ? (comboStep % 3) + 1 : 1
  lastComboAt = nowMs
  punchTimer = 0.32
  const npc = nearestNpc(3.1)
  if (!npc) { showSpeech(`連段第 ${comboStep} 拳（揮空）`, 700); return }
  player.lookAt(npc.group.position.x, 0, npc.group.position.z)
  playerHeading = Math.atan2(npc.group.position.x - player.position.x, npc.group.position.z - player.position.z)
  const dir = npc.group.position.clone().sub(player.position)
  const dmg = [15, 20, 30][comboStep - 1]
  const label = npc.hp - dmg <= 0 ? `${npc.def.name}：我…我先躺一下…`: `${npc.def.name}：${HIT_LINES[Math.floor(Math.random() * HIT_LINES.length)]}`
  damageNpc(npc, dmg, dir, label)
  hitstopUntil = nowMs + (comboStep === 3 ? 110 : 55)
  camShake = Math.max(camShake, comboStep === 3 ? 0.34 : 0.16)
  if (comboStep === 3) showSpeech('連段第三拳！重擊', 1400)
  if (!npc.thug && !npc.rival && !npc.arguer) addWanted(1, '打人')
  fightTarget = npc
  fightUntil = performance.now() + 4500
  if (npc.hp > 0 && !npc.thug) showSpeech('小弟們：大哥，我們來幫忙！', 1600)
}
function dodge() {
  if (driving.value) return
  const now = performance.now()
  if (now < dodgeUntil || stamina.value < 15) { if (stamina.value < 15) showSpeech('體力不足，無法閃避', 1600); return }
  stamina.value -= 15
  dodgeUntil = now + 380
  let mx = 0, mz = 0
  if (keys.has('w') || keys.has('arrowup')) mz -= 1
  if (keys.has('s') || keys.has('arrowdown')) mz += 1
  if (keys.has('a') || keys.has('arrowleft')) mx -= 1
  if (keys.has('d') || keys.has('arrowright')) mx += 1
  mx += joyVec.value.x; mz += joyVec.value.y
  if (Math.hypot(mx, mz) < 0.12) { mx = Math.sin(playerHeading); mz = Math.cos(playerHeading) }
  const l = Math.hypot(mx, mz); dodgeDir = { x: mx / l, z: mz / l }
  player.rotation.y = Math.atan2(dodgeDir.x, dodgeDir.z); playerHeading = player.rotation.y
  showSpeech('閃避！', 800)
}

function animate(time) {
  raf = requestAnimationFrame(animate)
  let dt = Math.min((time - lastTime) / 1000 || 0.016, 0.25)
  if (time < hitstopUntil) dt *= 0.12 // 命中頓幀
  lastTime = time

  // 玩家移動
  let mx = 0, mz = 0
  if (keys.has('w') || keys.has('arrowup')) mz -= 1
  if (keys.has('s') || keys.has('arrowdown')) mz += 1
  if (keys.has('a') || keys.has('arrowleft')) mx -= 1
  if (keys.has('d') || keys.has('arrowright')) mx += 1
  mx += joyVec.value.x; mz += joyVec.value.y
  const len = Math.hypot(mx, mz)
  blocking = !driving.value && (keys.has('k') || touchBlock)
  if (blocking) stamina.value = Math.max(0, stamina.value - dt * 9)
  else stamina.value = Math.min(100, stamina.value + dt * 7)
  if (reloading.value && time > reloadUntil) {
    const take = Math.min(CONFIG.magSize - ammo.value, reserve.value)
    ammo.value += take; reserve.value -= take; reloading.value = false
    showSpeech(`換彈完成（${ammo.value}/${reserve.value}）`, 1800)
  }
  if (time < dodgeUntil && dodgeDir && !driving.value) {
    player.position.x += dodgeDir.x * dt * 13; player.position.z += dodgeDir.z * dt * 13; collide(player.position)
  }
  const moving = !driving.value && len > 0.12 && !dialog.value && !cafeOpen.value && time >= dodgeUntil
  if (driving.value) updateDriving(dt)
  if (moving) {
    const speed = 7
    player.position.x += (mx / Math.max(len, 1)) * speed * dt
    player.position.z += (mz / Math.max(len, 1)) * speed * dt
    collide(player.position)
    player.rotation.y = Math.atan2(mx, mz)
    playerHeading = player.rotation.y
    walkPhase += dt * 11
  }
  const swing = moving ? Math.sin(walkPhase) * 0.65 : 0
  const L = player.userData.limbs
  L.legL.rotation.x = swing; L.legR.rotation.x = -swing
  L.armL.rotation.x = -swing
  if (punchTimer > 0) {
    punchTimer -= dt
    playerArmR.rotation.x = -1.9 * Math.sin(Math.max(punchTimer, 0) / 0.32 * Math.PI)
  } else {
    playerArmR.rotation.x = swing
  }
  player.position.y = moving ? Math.abs(Math.sin(walkPhase)) * 0.07 : 0

  // NPC 行為
  for (const npc of npcs) {
    const g = npc.group
    npc.stars.rotation.y += dt * 6
    if (npc.knock.lengthSq() > 0.05) {
      g.position.addScaledVector(npc.knock, dt)
      npc.knock.multiplyScalar(Math.max(0, 1 - dt * 6))
      collide(g.position)
    }
    if (npc.state === 'falling'|| npc.state === 'down') {
      g.rotation.x = Math.max(g.rotation.x - dt * 5, -Math.PI / 2)
      npc.timer -= dt
      if (npc.timer <= 0 && (npc.rival || npc.thug || npc.arguer)) {
        g.visible = false; npc.state = 'down'; npc.timer = 9999
      } else if (npc.timer <= 0) {
        // 重生
        g.position.copy(npc.spawn); g.rotation.x = 0
        npc.hp = 100; npc.barFg.scale.x = 1; npc.barFg.position.x = 0
        npc.barFg.material.color.set('#47c66b')
        npc.stars.visible = false; npc.state = 'idle'; npc.timer = 1
        speech.value = `${npc.def.name}：我沒事了！下次不要再打我啦！`
        setTimeout(() => { if (speech.value.startsWith(npc.def.name)) speech.value = ''}, 2600)
      }
      continue
    }
    if (npc.state === 'stunned') {
      g.rotation.z = Math.sin(time / 45) * 0.16
      npc.timer -= dt
      if (npc.timer <= 0) { npc.state = 'idle'; npc.stars.visible = false; g.rotation.z = 0 }
      continue
    }
    if ((npc.rival || npc.thug) && !driving.value && (npc.rival || player.position.distanceTo(g.position) < 7.5 || npc.hp < 100)) {
      const to = player.position.clone().sub(g.position).setY(0)
      if (to.length() > 1.25) {
        to.normalize(); g.position.addScaledVector(to, dt * 3.1); collide(g.position)
        g.rotation.y = Math.atan2(to.x, to.z)
        const ph = time / 120 + npc.spawn.x
        const nl = g.userData.limbs
        nl.legL.rotation.x = Math.sin(ph) * 0.6; nl.legR.rotation.x = -Math.sin(ph) * 0.6
        nl.armL.rotation.x = -Math.sin(ph) * 0.6; nl.armR.rotation.x = Math.sin(ph) * 0.6
      } else if (time > (npc.attackAt || 0)) {
        npc.attackAt = time + 1600
        const push = player.position.clone().sub(g.position).setY(0).normalize()
        player.position.addScaledVector(push, 0.9); collide(player.position)
        damagePlayer(blocking ? 4 : 8, `${npc.def.name}：吃我一拳！${blocking ? '（格擋減傷）': ''}`)
      }
    } else if (npc.def.wander && dialog.value?.npc !== npc) {
      npc.timer -= dt
      if (!npc.target || npc.timer <= 0) {
        npc.target = new THREE.Vector3(THREE.MathUtils.randFloat(-14, 14), 0, THREE.MathUtils.randFloat(-1, 15))
        npc.timer = THREE.MathUtils.randFloat(3, 6)
      }
      const to = npc.target.clone().sub(g.position).setY(0)
      if (to.length() > 0.4) {
        to.normalize()
        g.position.addScaledVector(to, dt * 1.7)
        collide(g.position)
        g.rotation.y = Math.atan2(to.x, to.z)
        const ph = time / 130 + npc.spawn.x
        const nl = g.userData.limbs
        nl.legL.rotation.x = Math.sin(ph) * 0.5; nl.legR.rotation.x = -Math.sin(ph) * 0.5
        nl.armL.rotation.x = -Math.sin(ph) * 0.5; nl.armR.rotation.x = Math.sin(ph) * 0.5
      }
    }
  }

  updateSignals(time)
  updateCars(dt)
  updateResidents(time, dt)
  cloudSprites.forEach(cloud => { cloud.position.x += cloud.userData.speed * dt; if (cloud.position.x > 62) cloud.position.x = -62 })
  if (routeDest.value && routeGroup?.visible) {
    if (time > routeRebuildAt) { routeRebuildAt = time + 600; buildRoute() }
    if (routeMarker && routeTotal > 0) routeMarker.position.copy(sampleRoute((time * 0.006) % routeTotal))
    routePins.forEach((pin, i) => { pin.position.y = (i === 0 ? 1.15 : 1.35) + Math.sin(time / 380 + i) * 0.18 })
  }

  updateFollowers(time, dt)
  updateEvents(time, dt)
  checkSafeZone(); updateNearPlace(); updatePolice(time, dt); updateTaiwan(time, dt)
  updateRob(time); updateDrops(time); updateCommission(time); updateCafe(time)
  for (let i = tracers.length - 1; i >= 0; i--) if (time > tracers[i].until) { scene.remove(tracers[i].line); tracers.splice(i, 1) }
  for (let i = tireMarks.length - 1; i >= 0; i--) if (time > tireMarks[i].until) { scene.remove(tireMarks[i].mark); tireMarks.splice(i, 1) }
  safeMeshes.forEach(m => { m.material.opacity = inSafeZone.value ? 0.38 : 0.2 })
  nearCar.value = !driving.value && playerCar && player.position.distanceTo(playerCar.position) < 3.6
  nearNpc.value = dialog.value || driving.value ? null : nearestNpc()

  // 相機跟隨
  const focus = driving.value ? playerCar.position : player.position
  const camTarget = focus.clone().add(driving.value ? new THREE.Vector3(0, 15, 17) : new THREE.Vector3(0, 13, 14.5))
  camera.position.lerp(camTarget, 1 - Math.pow(0.001, dt))
  if (camShake > 0.01) { camera.position.x += (Math.random() - 0.5) * camShake; camera.position.y += (Math.random() - 0.5) * camShake * 0.6; camShake *= Math.pow(0.001, dt) }
  camera.lookAt(focus.x, 1, focus.z - 1.5)

  updateNameplates()
  renderer.render(scene, camera)
}

let touchBlock = false, touchHandbrake = false, cleanupUi = null
function onKeyDown(e) {
  const k = e.key.toLowerCase()
  if (['arrowup', 'arrowdown', 'arrowleft', 'arrowright', ' '].includes(k)) e.preventDefault()
  if (e.repeat) { keys.add(k); return }
  if (k === 'e') interact()
  else if (k === 'g') startRob()
  else if (k === 'h') { followMode.value = !followMode.value; showSpeech(followMode.value ? '小弟們：跟上大哥！': '小弟們：原地待命！', 1800) }
  else if (k === 'q') toggleWeapon()
  else if (k === 'r') reload()
  else if (k === 'f') punch()
  else if (k === ' ') { if (driving.value) keys.add(' '); else dodge() }
  else if (k === 'escape') { helpOpen.value = false; closeDialog(); cafeOpen.value = false; choicePanel.value = null; routeOpen.value = false; effectsOpen.value = false }
  else keys.add(k)
}
function onKeyUp(e) { keys.delete(e.key.toLowerCase()) }

// 虛擬搖桿
let joyPointer = null
function joyStart(e) { joyPointer = e.pointerId; joyMove(e) }
function joyMove(e) {
  if (joyPointer !== e.pointerId) return
  const rect = e.currentTarget.getBoundingClientRect()
  let dx = (e.clientX - (rect.left + rect.width / 2)) / (rect.width / 2)
  let dy = (e.clientY - (rect.top + rect.height / 2)) / (rect.height / 2)
  const l = Math.hypot(dx, dy)
  if (l > 1) { dx /= l; dy /= l }
  joyVec.value = { x: dx, y: dy }
  joyKnob.value = { x: dx * 32, y: dy * 32 }
}
function joyEnd() { joyPointer = null; joyVec.value = { x: 0, y: 0 }; joyKnob.value = { x: 0, y: 0 } }

onMounted(() => {
  try {
    buildScene()
    renderer = new THREE.WebGLRenderer({ antialias: true })
    renderer.shadowMap.enabled = true
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
    host.value.appendChild(renderer.domElement)
    const resize = () => {
      const w = host.value.clientWidth, h = host.value.clientHeight
      renderer.setSize(w, h)
      camera.aspect = w / h
      camera.updateProjectionMatrix()
    }
    resize()
    resizeObserver = new ResizeObserver(resize)
    resizeObserver.observe(host.value)
    camera.position.set(0, 13, 27.5)
    window.addEventListener('keydown', onKeyDown)
    window.addEventListener('keyup', onKeyUp)
    const updateTouch = () => { isTouch.value = window.matchMedia('(pointer: coarse)').matches || window.innerWidth <= 640 }
    updateTouch(); window.addEventListener('resize', updateTouch)
    const onFs = () => { isFullscreen.value = Boolean(document.fullscreenElement) }
    document.addEventListener('fullscreenchange', onFs)
    cleanupUi = () => { window.removeEventListener('resize', updateTouch); document.removeEventListener('fullscreenchange', onFs) }
    nextEventAt = performance.now() + 40000 + Math.random() * 20000
    raf = requestAnimationFrame(animate)
    // 供驗證/除錯讀取狀態
    window.__game3d = {
      playerPos: () => ({ x: player.position.x, z: player.position.z }),
      npcs: () => npcs.map(n => ({ name: n.def.name, hp: n.hp, state: n.state, x: n.group.position.x, z: n.group.position.z })),
      teleport: (x, z) => { player.position.set(x, 0, z) },
      talk, punch,
      cars: () => cars.map(c => ({ x: c.position.x, z: c.position.z, speed: c.userData.currentSpeed, distance: c.userData.distance })),
      signals: () => ({ ...signalState, count: trafficSignals.length }),
      residents: () => residents.map(r => ({ name: r.def.name, visible: r.group.visible, mood: MOODS[r.def.mood].label })),
      route: () => routeInfo.value,
      planRoute, clearRoute, setPeriod,
      layers: () => ({ ...layerState.value }),
      driving: () => driving.value,
      carPos: () => ({ x: playerCar.position.x, z: playerCar.position.z, speed: carSpeed, heading: carHeading }),
      placeCar: (x, z, heading = Math.PI / 2) => { playerCar.position.set(x, 0.04, z); carHeading = heading; playerCar.rotation.y = heading - Math.PI / 2 },
      enterCar, exitCar,
      followers: () => followers.map(f => ({ name: f.def.name, x: f.group.position.x, z: f.group.position.z, visible: f.group.visible })),
      followMode: () => followMode.value,
      coins: () => coins.value,
      event: () => activeEvent ? { type: activeEvent.type, x: activeEvent.x, z: activeEvent.z, dest: activeEvent.dest?.label } : null,
      triggerEvent,
      state: () => ({ hp: hp.value, stamina: stamina.value, weapon: weapon.value, ammo: ammo.value, reserve: reserve.value, wanted: wanted.value, reputation: reputation.value, coins: coins.value, mission: missionText.value, missionDone, nearPlace: nearPlace.value, safe: inSafeZone.value, police: policeUnits.length, rob: robProgress.value, arrest: arrestProgress.value, taiwan: taiwanEvents.map(e => e.type), drops: drops.length, tireMarks: tireMarks.length, combo: comboStep, cafe: cafeGame.value ? cafeGame.value.score : null, commission: commission ? commission.dest.label : null }),
      triggerTaiwan, shoot, reload, toggleWeapon, startRob, dodge, eatMeal, buyAmmo, openCafe, cafePlay, cafeHit, acceptCommission, resolveArgue, interact,
      setWanted: (n) => { wanted.value = n; lastSeenAt = performance.now(); syncPolice() },
      setHp: (n) => { hp.value = n },
      setCoins: (n) => { coins.value = n },
      damagePlayer,
      thugs: () => thugs.map(t => ({ name: t.def.name, hp: t.hp, state: t.state, x: t.group.position.x, z: t.group.position.z })),
      policePos: () => policeUnits.map(u => ({ carX: u.car.position.x, carZ: u.car.position.z, offX: u.officer.position.x, offZ: u.officer.position.z, visible: u.officer.visible })),
      nameplates: () => nameplates.map(np => ({ opacity: np.sprite.material.opacity, visible: np.sprite.visible, x: np.group.position.x, z: np.group.position.z })),
      ui: () => ({ isTouch: isTouch.value, helpOpen: helpOpen.value, period: period.value, fullscreen: isFullscreen.value }),
      toggleFullscreen,
      residentsPos: () => residents.map(r => ({ name: r.def.name, x: r.group.position.x, z: r.group.position.z, visible: r.group.visible, robbed: Boolean(r.robbed) }))
    }
  } catch (err) {
    sceneError.value = '3D 互動小鎮載入失敗，請重新整理頁面，或先回首頁看菜單訂購。'
    console.error(err)
  }
})
onBeforeUnmount(() => {
  cancelAnimationFrame(raf)
  resizeObserver?.disconnect()
  window.removeEventListener('keydown', onKeyDown)
  window.removeEventListener('keyup', onKeyUp)
  cleanupUi?.()
  delete window.__game3d
  disposables.forEach(d => d.dispose?.())
  renderer?.dispose()
  renderer?.domElement?.remove()
})
const nearName = computed(() => nearNpc.value?.def.name || '')
</script>

<template>
  <section class="game3d" aria-label="3D 互動小鎮">
    <div class="game3d-bar">
      <h2><GIcon name="gamepad" :size="26" /> 3D 互動小鎮</h2>
      <button type="button" class="game3d-back" @click="emit('back')"><GIcon name="back" :size="16" /> 回首頁</button>
    </div>

    <div v-if="sceneError" class="game3d-error" role="alert">
      <p>{{ sceneError }}</p>
      <button type="button" class="game3d-back" @click="emit('back')">回首頁看菜單</button>
    </div>

    <div v-else ref="stageEl" class="game3d-stage">
      <div ref="host" class="game3d-canvas" data-testid="game-canvas" @pointerdown="weapon === 'gun' && !driving ? shoot() : null"></div>

      <!-- 左上：HP / 體力 / 通緝星 / 金錢 -->
      <div class="game3d-hud" aria-label="玩家狀態">
        <div class="hud-row"><span class="hud-label"><GIcon name="heart" :size="15" /> HP</span><div class="hud-bar"><i :style="{ width: hp + '%', background: hp > 35 ? '#5fce7e' : '#ef6a5e' }"></i></div><b>{{ Math.round(hp) }}</b></div>
        <div class="hud-row"><span class="hud-label"><GIcon name="bolt" :size="15" /> 體力</span><div class="hud-bar"><i :style="{ width: stamina + '%', background: '#f5bd45' }"></i></div><b>{{ Math.round(stamina) }}</b></div>
        <div class="hud-row hud-row-meta">
          <span class="hud-wanted" data-testid="wanted" :class="{ hot: wanted > 0 }" :aria-label="`通緝 ${wanted} 星`">
            <GIcon v-for="i in 5" :key="i" name="star" :size="16" :class="{ 'star-on': i <= wanted }" />
          </span>
          <span class="hud-money" data-testid="coins"><GIcon name="coin" :size="16" /> ${{ coins }}</span>
        </div>
        <div class="hud-sub">
          <span data-testid="weapon"><GIcon :name="weapon === 'gun' ? 'gun' : 'fist'" :size="14" /> {{ weapon === 'gun' ? `${ammo}/${reserve}${reloading ? ' 換彈中' : ''}` : '拳頭' }}</span>
          <span><GIcon name="star" :size="13" /> 聲望 {{ reputation }}</span>
          <span v-if="inSafeZone" class="hud-safe"><GIcon name="shield" :size="13" /> 安全區</span>
        </div>
        <div v-if="robProgress > 0" class="hud-progress"><span>搶劫中…</span><div class="hud-bar"><i :style="{ width: robProgress * 100 + '%', background: '#ef6a5e' }"></i></div></div>
        <div v-if="arrestProgress > 0" class="hud-progress"><span>快被逮捕了，快跑！</span><div class="hud-bar"><i :style="{ width: arrestProgress * 100 + '%', background: '#6aa8ff' }"></i></div></div>
      </div>

      <!-- 右上：任務小卡 + 工具鈕 -->
      <div class="game3d-side">
        <div class="game3d-mission" data-testid="mission">
          <span class="mission-title"><GIcon name="flag" :size="14" /> 任務</span>
          <p>{{ missionText }}</p>
        </div>
        <div class="game3d-tools">
          <button v-if="nearPlace === 'restaurant'" type="button" class="game3d-tool-btn" data-testid="menu-wall-btn" @click="emit('back')"><GIcon name="food" /> <span class="tool-label">菜單牆</span></button>
          <button type="button" class="game3d-tool-btn" data-testid="route-btn" :aria-expanded="routeOpen" @click="routeOpen = !routeOpen; effectsOpen = false"><GIcon name="map" /> <span class="tool-label">路線規劃</span></button>
          <button type="button" class="game3d-tool-btn" data-testid="follow-btn" :aria-pressed="followMode" @click="followMode = !followMode"><GIcon name="users" /> <span class="tool-label">小弟{{ followMode ? '跟隨' : '待命' }}</span></button>
          <button type="button" class="game3d-tool-btn" data-testid="effects-btn" :aria-expanded="effectsOpen" @click="effectsOpen = !effectsOpen; routeOpen = false"><GIcon name="spark" /> <span class="tool-label">特效</span></button>
          <button type="button" class="game3d-tool-btn game3d-tool-icon" data-testid="help-btn" aria-label="操作說明" :aria-expanded="helpOpen" @click="helpOpen = !helpOpen"><GIcon name="help" :size="20" /></button>
          <button type="button" class="game3d-tool-btn game3d-tool-icon" data-testid="fullscreen-btn" :aria-label="isFullscreen ? '離開全螢幕' : '全螢幕'" @click="toggleFullscreen"><GIcon :name="isFullscreen ? 'compress' : 'expand'" :size="19" /></button>
        </div>
      </div>

      <div v-if="helpOpen" class="game3d-help" aria-label="操作說明">
        <strong><GIcon name="help" :size="16" /> 操作說明</strong>
        <span>移動 WASD／搖桿・閃避 空白鍵（開車=手剎甩尾）</span>
        <span>E 互動（對話/吃飯/買彈/網咖/上車）・F 出拳連段</span>
        <span>K 格擋・Q 切換手槍・點擊射擊・R 換彈匣</span>
        <span>G 搶劫路人・H 小弟跟隨/待命・Esc 關閉選單</span>
        <span>通緝時躲安全區（餐廳門口/車庫）或甩掉警察視線 30 秒</span>
      </div>

      <div v-if="routeOpen" class="game3d-panel" aria-label="路線規劃">
        <strong><GIcon name="map" :size="16" /> 路線規劃</strong>
        <p>選目的地，從你現在的位置畫路線過去。</p>
        <div class="game3d-panel-btns">
          <button v-for="d in ROUTE_DESTS" :key="d.id" type="button" :class="{ active: routeDest === d.id }" @click="planRoute(d.id)">{{ d.label }}</button>
        </div>
        <p v-if="routeInfo" data-testid="route-info">到{{ routeInfo.label }}：約 {{ routeInfo.distance }} 公尺，步行約 {{ routeInfo.minutes }} 分鐘</p>
        <button v-if="routeDest" type="button" class="game3d-clear" @click="clearRoute">清除路線</button>
      </div>
      <div v-if="effectsOpen" class="game3d-panel" aria-label="特效與圖層">
        <strong><GIcon name="spark" :size="16" /> 特效圖層</strong>
        <div class="game3d-panel-btns">
          <button type="button" :class="{ active: layerState.vehicles }" :aria-pressed="layerState.vehicles" @click="toggleLayer('vehicles')">車輛</button>
          <button type="button" :class="{ active: layerState.signals }" :aria-pressed="layerState.signals" @click="toggleLayer('signals')">號誌</button>
          <button type="button" :class="{ active: layerState.residents }" :aria-pressed="layerState.residents" @click="toggleLayer('residents')">居民</button>
          <button type="button" :class="{ active: layerState.route }" :aria-pressed="layerState.route" @click="toggleLayer('route')">路線</button>
        </div>
        <strong>模擬時段</strong>
        <div class="game3d-panel-btns">
          <button v-for="p in PERIODS" :key="p.key" type="button" :class="{ active: period === p.key }" :aria-pressed="period === p.key" @click="setPeriod(p.key)">{{ p.label }}</button>
        </div>
      </div>

      <div v-if="eventBanner" class="game3d-event" role="status">
        <strong><GIcon name="bell" :size="17" /> {{ eventBanner }}</strong>
        <span v-if="eventObjective">{{ eventObjective }}</span>
      </div>
      <p v-if="speech" class="game3d-speech" role="status">{{ speech }}</p>
      <p v-else-if="driving" class="game3d-prompt" role="status">開車中：W 前進、S 倒車、A/D 轉向，按 E 下車</p>
      <p v-else-if="nearCar" class="game3d-prompt" role="status">這是你的車，按 E 上車（小弟會一起上車）</p>
      <p v-else-if="nearPlace === 'restaurant'" class="game3d-prompt" role="status">幸福食光餐廳：按 E 花 ${{ CONFIG.mealCost }} 吃飯回滿 HP</p>
      <p v-else-if="nearPlace === 'gun'" class="game3d-prompt" role="status">街角槍店：按 E 花 ${{ CONFIG.ammoPrice }} 買 {{ CONFIG.ammoPack }} 發子彈</p>
      <p v-else-if="nearPlace === 'cafe'" class="game3d-prompt" role="status">幸福網咖：按 E 上機玩小遊戲／接送件委託</p>
      <p v-else-if="nearName && !dialog" class="game3d-prompt" role="status">靠近了{{ nearName }}，按 E 對話、F 出拳、G 搶劫（小弟幫打）</p>

      <div v-if="dialog" class="game3d-dialog" role="dialog" :aria-label="`與${dialog.npc.def.name}對話`">
        <strong>{{ dialog.npc.def.name }}</strong>
        <span class="game3d-mood">心情：{{ MOODS[dialog.npc.def.mood].label }}・{{ MOODS[dialog.npc.def.mood].note }}</span>
        <p data-testid="dialog-text">{{ dialog.text }}</p>
        <div class="game3d-dialog-btns">
          <button type="button" @click="talk">繼續聊</button>
          <button type="button" @click="closeDialog">掰掰</button>
        </div>
      </div>

      <div v-if="cafeOpen" class="game3d-dialog" role="dialog" aria-label="幸福網咖">
        <strong><GIcon name="pc" :size="17" /> 幸福網咖</strong>
        <p v-if="!cafeGame">上機 ${{ CONFIG.cafeCost }}：體力回滿＋15 秒點金幣小遊戲（每點中 +$3）。或接限時送件委託，60 秒送達得 ${{ CONFIG.commissionReward }}。</p>
        <div v-else class="cafe-game" @click.self="void 0">
          <p>狂點金幣！已點中 {{ cafeGame.score }} 次</p>
          <button type="button" class="cafe-target" data-testid="cafe-target" :style="{ left: cafeGame.x + '%', top: cafeGame.y + '%' }" @click="cafeHit"><GIcon name="coin" :size="30" /></button>
        </div>
        <div class="game3d-dialog-btns">
          <button v-if="!cafeGame" type="button" data-testid="cafe-play" @click="cafePlay">上機玩小遊戲 ${{ CONFIG.cafeCost }}</button>
          <button v-if="!cafeGame" type="button" data-testid="cafe-commission" @click="acceptCommission">接送件委託</button>
          <button type="button" @click="cafeOpen = false">離開</button>
        </div>
      </div>
      <div v-if="choicePanel" class="game3d-dialog" role="dialog" aria-label="路邊吵架">
        <strong><GIcon name="alert" :size="17" /> 路邊吵架</strong>
        <p>阿明和小芬吵得不可開交，你要怎麼做？</p>
        <div class="game3d-dialog-btns">
          <button type="button" data-testid="argue-mediate" @click="resolveArgue(true)"><GIcon name="handshake" :size="16" /> 勸架</button>
          <button type="button" data-testid="argue-watch" @click="resolveArgue(false)"><GIcon name="eye" :size="16" /> 圍觀</button>
        </div>
      </div>

      <!-- 觸控控制：只在觸控裝置顯示 -->
      <div
        v-if="isTouch"
        class="game3d-joystick"
        aria-label="虛擬搖桿"
        @pointerdown.prevent="joyStart"
        @pointermove="joyMove"
        @pointerup="joyEnd"
        @pointercancel="joyEnd"
        @pointerleave="joyEnd"
      >
        <div class="game3d-knob" :style="{ transform: `translate(${joyKnob.x}px, ${joyKnob.y}px)` }"></div>
      </div>

      <div v-if="isTouch" class="game3d-actions">
        <button v-if="driving" type="button" class="game3d-btn slot-1" data-testid="car-btn" @click="exitCar"><GIcon name="car" :size="22" /><span>下車</span></button>
        <button v-if="driving" type="button" class="game3d-btn slot-2" data-testid="handbrake-btn" @pointerdown="touchHandbrake = true" @pointerup="touchHandbrake = false" @pointerleave="touchHandbrake = false"><GIcon name="dodge" :size="22" /><span>手剎</span></button>
        <button v-else-if="nearCar" type="button" class="game3d-btn slot-1" data-testid="car-btn" @click="enterCar"><GIcon name="car" :size="22" /><span>上車</span></button>
        <button v-if="!driving" type="button" class="game3d-btn slot-1" data-testid="talk-btn" @click="interact"><GIcon name="chat" :size="22" /><span>互動</span></button>
        <button v-if="!driving" type="button" class="game3d-btn slot-2" data-testid="weapon-btn" @click="toggleWeapon"><GIcon :name="weapon === 'gun' ? 'fist' : 'gun'" :size="22" /><span>{{ weapon === 'gun' ? '拳頭' : '手槍' }}</span></button>
        <button v-if="!driving && weapon === 'gun'" type="button" class="game3d-btn slot-3" data-testid="reload-btn" @click="reload"><GIcon name="reload" :size="22" /><span>換彈</span></button>
        <button v-if="!driving" type="button" class="game3d-btn slot-4" data-testid="rob-btn" @click="startRob"><GIcon name="cash" :size="22" /><span>搶劫</span></button>
        <button v-if="!driving" type="button" class="game3d-btn slot-5" data-testid="block-btn" @pointerdown="touchBlock = true" @pointerup="touchBlock = false" @pointerleave="touchBlock = false"><GIcon name="shield" :size="22" /><span>格擋</span></button>
        <button v-if="!driving" type="button" class="game3d-btn slot-6" data-testid="dodge-btn" @click="dodge"><GIcon name="dodge" :size="22" /><span>閃避</span></button>
        <button type="button" class="game3d-btn game3d-btn-punch" data-testid="punch-btn" @click="punch">
          <GIcon :name="driving ? 'horn' : weapon === 'gun' ? 'target' : 'fist'" :size="34" />
          <span>{{ driving ? '喇叭' : weapon === 'gun' ? '射擊' : '出拳' }}</span>
        </button>
      </div>
    </div>
  </section>
</template>

<style scoped>
.game3d { max-width: 1200px; margin: 0 auto; padding: 96px 16px 32px; }
.game3d-bar { display: flex; align-items: center; justify-content: space-between; gap: 12px; margin-bottom: 12px; }
.game3d-bar h2 { margin: 0; font-size: 1.6rem; display: flex; align-items: center; gap: 8px; }
.game3d-back { min-height: 44px; padding: 10px 18px; border: 1px solid rgba(20,30,26,.35); border-radius: 999px; background: rgba(18,24,22,.85); color: #f2ede4; font-weight: 700; cursor: pointer; display: inline-flex; align-items: center; gap: 6px; }
.game3d-back:focus-visible, .game3d-btn:focus-visible, .game3d-dialog-btns button:focus-visible, .game3d-tool-btn:focus-visible, .game3d-panel button:focus-visible { outline: 3px solid #ffb703; outline-offset: 2px; }
.game3d-stage {
  --hud-bg: rgba(16,20,22,.72);
  --hud-border: rgba(255,255,255,.22);
  --hud-text: #f2ede4;
  --hud-dim: rgba(242,237,228,.72);
  position: relative; border-radius: 20px; overflow: hidden;
  box-shadow: 0 12px 36px rgba(0,0,0,.22); background: #f0a56e; color: var(--hud-text);
}
.game3d-stage:fullscreen { border-radius: 0; }
.game3d-stage:fullscreen .game3d-canvas { height: 100%; }
.game3d-canvas { height: min(74vh, 680px); min-height: 480px; }
.game3d-canvas :deep(canvas) { display: block; }
.gicon { flex: none; vertical-align: -3px; }

/* 左上 HUD */
.game3d-hud {
  position: absolute; top: 12px; left: 12px; z-index: 4; width: 232px;
  background: var(--hud-bg); border: 1px solid var(--hud-border); border-radius: 14px;
  padding: 10px 12px; font-size: .84rem; backdrop-filter: blur(6px);
  box-shadow: 0 6px 20px rgba(0,0,0,.3);
}
.hud-row { display: flex; align-items: center; gap: 7px; margin-bottom: 6px; }
.hud-label { width: 56px; font-weight: 800; display: inline-flex; align-items: center; gap: 4px; }
.hud-bar { flex: 1; height: 11px; background: rgba(255,255,255,.18); border-radius: 999px; overflow: hidden; }
.hud-bar i { display: block; height: 100%; border-radius: 999px; transition: width .15s; }
.hud-row-meta { justify-content: space-between; margin-bottom: 2px; }
.hud-wanted { display: inline-flex; gap: 2px; color: rgba(255,255,255,.35); }
.hud-wanted .star-on { color: #ffd60a; fill: #ffd60a; }
.hud-wanted.hot .star-on { color: #ff8a5e; fill: #ff8a5e; }
.hud-money { font-weight: 900; font-size: 1rem; display: inline-flex; align-items: center; gap: 5px; color: #ffd98a; }
.hud-sub { display: flex; flex-wrap: wrap; gap: 10px; font-size: .76rem; color: var(--hud-dim); font-weight: 700; }
.hud-sub span { display: inline-flex; align-items: center; gap: 4px; }
.hud-safe { color: #8fe3a8; }
.hud-progress { display: flex; align-items: center; gap: 7px; margin-top: 6px; font-weight: 800; font-size: .78rem; }

/* 右上任務卡 + 工具 */
.game3d-side { position: absolute; top: 12px; right: 12px; z-index: 4; display: flex; flex-direction: column; align-items: flex-end; gap: 8px; max-width: min(300px, 52vw); }
.game3d-mission {
  background: var(--hud-bg); border: 1px solid var(--hud-border); border-radius: 14px;
  padding: 9px 12px; backdrop-filter: blur(6px); box-shadow: 0 6px 20px rgba(0,0,0,.3);
}
.mission-title { font-size: .74rem; font-weight: 900; letter-spacing: .12em; color: #ffd98a; display: inline-flex; align-items: center; gap: 5px; }
.game3d-mission p { margin: 3px 0 0; font-size: .82rem; line-height: 1.45; font-weight: 700; }
.game3d-tools { display: flex; flex-wrap: wrap; justify-content: flex-end; gap: 7px; }
.game3d-tool-btn {
  min-height: 40px; padding: 8px 13px; border-radius: 999px; cursor: pointer;
  border: 1px solid var(--hud-border); background: var(--hud-bg); color: var(--hud-text);
  font-weight: 800; display: inline-flex; align-items: center; gap: 6px; backdrop-filter: blur(6px);
  box-shadow: 0 4px 14px rgba(0,0,0,.25);
}
.game3d-tool-icon { width: 42px; padding: 8px 0; justify-content: center; }
.game3d-panel {
  position: absolute; top: 196px; right: 12px; z-index: 5; width: min(280px, calc(100% - 24px));
  background: var(--hud-bg); border: 1px solid var(--hud-border); border-radius: 16px;
  padding: 12px 14px; box-shadow: 0 10px 28px rgba(0,0,0,.35); backdrop-filter: blur(8px);
}
.game3d-panel p { margin: 6px 0; font-size: .9rem; color: var(--hud-dim); }
.game3d-panel-btns { display: flex; flex-wrap: wrap; gap: 8px; margin: 8px 0; }
.game3d-panel-btns button, .game3d-clear {
  min-height: 40px; padding: 7px 14px; border-radius: 999px; cursor: pointer;
  border: 1px solid var(--hud-border); background: rgba(255,255,255,.08); color: var(--hud-text); font-weight: 700;
}
.game3d-panel-btns button.active { background: #f0a56e; color: #2a1a0c; border-color: transparent; }

/* 操作說明（？按鈕開關） */
.game3d-help {
  position: absolute; top: 12px; left: 50%; transform: translateX(-50%); z-index: 6;
  display: flex; flex-direction: column; gap: 3px; width: min(360px, calc(100% - 24px));
  background: var(--hud-bg); border: 1px solid var(--hud-border); border-radius: 16px;
  padding: 14px 16px; font-size: .88rem; backdrop-filter: blur(8px);
  box-shadow: 0 10px 28px rgba(0,0,0,.35);
}
.game3d-help strong { display: inline-flex; align-items: center; gap: 6px; margin-bottom: 4px; }
.game3d-help span { color: var(--hud-dim); }

/* 中央提示 / 事件橫幅 */
.game3d-speech, .game3d-prompt {
  position: absolute; top: 12px; left: 50%; transform: translateX(-50%); z-index: 3; margin: 0;
  background: var(--hud-bg); border: 1px solid var(--hud-border); color: var(--hud-text);
  padding: 9px 18px; border-radius: 999px; font-weight: 700; text-align: center;
  max-width: min(460px, calc(100% - 560px)); backdrop-filter: blur(6px);
}
.game3d-event {
  position: absolute; top: 64px; left: 50%; transform: translateX(-50%); z-index: 3;
  display: flex; flex-direction: column; align-items: center; gap: 2px; text-align: center;
  background: var(--hud-bg); border: 1px solid rgba(255,201,102,.55); color: var(--hud-text);
  border-radius: 16px; padding: 9px 20px; box-shadow: 0 8px 24px rgba(0,0,0,.3);
  max-width: min(520px, calc(100% - 24px)); backdrop-filter: blur(6px);
}
.game3d-event strong { font-size: 1.02rem; display: inline-flex; align-items: center; gap: 7px; color: #ffd98a; }
.game3d-event span { font-size: .88rem; color: var(--hud-dim); }

/* 對話 / 網咖 / 選擇面板 */
.game3d-dialog {
  position: absolute; left: 50%; bottom: 28px; transform: translateX(-50%); z-index: 5;
  width: min(520px, calc(100% - 24px));
  background: var(--hud-bg); border: 1px solid var(--hud-border); border-radius: 18px;
  padding: 14px 18px; box-shadow: 0 10px 30px rgba(0,0,0,.35); backdrop-filter: blur(8px);
}
.game3d-dialog strong { display: inline-flex; align-items: center; gap: 7px; }
.game3d-dialog p { margin: 6px 0 12px; font-size: 1.02rem; line-height: 1.6; }
.game3d-mood { display: block; margin-top: 4px; font-size: .86rem; color: var(--hud-dim); }
.game3d-dialog-btns { display: flex; flex-wrap: wrap; gap: 10px; }
.game3d-dialog-btns button {
  min-height: 44px; padding: 8px 20px; border-radius: 999px; cursor: pointer; font-weight: 800;
  border: 1px solid var(--hud-border); background: rgba(255,255,255,.1); color: var(--hud-text);
  display: inline-flex; align-items: center; gap: 6px;
}
.game3d-dialog-btns button:first-child { background: #f0a56e; color: #2a1a0c; border-color: transparent; }
.cafe-game { position: relative; height: 170px; background: linear-gradient(135deg, rgba(34,53,92,.85), rgba(47,90,69,.85)); border: 1px solid var(--hud-border); border-radius: 12px; margin: 8px 0; overflow: hidden; }
.cafe-game p { color: #fff; margin: 8px; font-weight: 800; }
.cafe-target { position: absolute; transform: translate(-50%,-50%); width: 56px; height: 56px; border-radius: 50%; border: 1px solid rgba(255,255,255,.5); background: rgba(255,214,10,.92); color: #6b4a08; cursor: pointer; box-shadow: 0 4px 14px rgba(0,0,0,.35); display: flex; align-items: center; justify-content: center; }
.game3d-error { background: rgba(18,24,22,.9); border: 1px solid rgba(255,120,110,.6); color: #f2ede4; border-radius: 16px; padding: 24px; text-align: center; }

/* 觸控：搖桿左下、圓形弧形按鈕右下（出拳最大） */
.game3d-joystick {
  position: absolute; left: 16px; bottom: 16px; z-index: 4; width: 112px; height: 112px; border-radius: 50%;
  background: rgba(16,20,22,.45); border: 1px solid var(--hud-border);
  touch-action: none; display: flex; align-items: center; justify-content: center; backdrop-filter: blur(4px);
}
.game3d-knob { width: 48px; height: 48px; border-radius: 50%; background: rgba(242,237,228,.9); pointer-events: none; }
.game3d-actions { position: absolute; right: 10px; bottom: 10px; z-index: 4; width: 218px; height: 204px; }
.game3d-btn {
  position: absolute; width: 58px; height: 58px; border-radius: 50%; cursor: pointer;
  border: 1px solid var(--hud-border); background: var(--hud-bg); color: var(--hud-text);
  display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 1px;
  font-size: .68rem; font-weight: 800; box-shadow: 0 6px 18px rgba(0,0,0,.32); backdrop-filter: blur(6px);
  touch-action: manipulation; -webkit-tap-highlight-color: transparent;
}
.game3d-btn:active { transform: scale(.94); }
.game3d-btn-punch {
  right: 0; bottom: 0; width: 92px; height: 92px; font-size: .85rem;
  background: rgba(176,52,44,.88); border-color: rgba(255,170,150,.55);
}
.slot-1 { right: 102px; bottom: 2px; }
.slot-2 { right: 96px; bottom: 68px; }
.slot-3 { right: 128px; bottom: 118px; }
.slot-4 { right: 62px; bottom: 122px; }
.slot-5 { right: 2px; bottom: 102px; }
.slot-6 { right: 158px; bottom: 66px; }

@media (max-width: 900px) {
  .game3d-speech, .game3d-prompt { max-width: calc(100% - 24px); top: auto; bottom: 216px; font-size: .86rem; }
  .game3d-event { top: 150px; }
}
@media (max-width: 640px) {
  .game3d { padding: 84px 8px 20px; }
  .game3d-canvas { height: 68vh; min-height: 460px; }
  .game3d-hud { top: 8px; left: 8px; width: 178px; font-size: .76rem; padding: 8px 10px; }
  .hud-label { width: 48px; }
  .game3d-side { top: 8px; right: 8px; max-width: 46vw; }
  .game3d-mission { padding: 7px 10px; }
  .game3d-mission p { font-size: .72rem; }
  .tool-label { display: none; }
  .game3d-tool-btn { min-height: 40px; width: 42px; padding: 8px 0; justify-content: center; }
  .game3d-panel { top: 178px; right: 8px; width: min(248px, calc(100% - 16px)); }
  .game3d-help { top: 8px; font-size: .8rem; }
  .game3d-event { top: 138px; padding: 7px 14px; }
  .game3d-event strong { font-size: .92rem; }
  .game3d-dialog { bottom: 216px; }
  .game3d-joystick { width: 104px; height: 104px; left: 12px; bottom: 14px; }
  .game3d-actions { right: 8px; bottom: 10px; }
}
</style>
