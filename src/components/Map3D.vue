<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/addons/controls/OrbitControls.js'

const props = defineProps({
  menu: { type: Array, default: () => [] }
})

const canvasHost = ref(null)
const sceneError = ref('')
const sceneReady = ref(false)
const now = ref(new Date())
const timelineMinutes = ref(new Date().getHours() * 60 + new Date().getMinutes())
const syncRealTime = ref(true)
const timePanelOpen = ref(false)
const layerState = ref({ buildings: true, residents: true, vehicles: true, signals: true, navigation: true })
const activePoi = ref(null)
const navigationMode = ref(false)
const navigationStartPoint = ref(null)
const navigationInfo = ref(null)
const parkingOccupancy = ref(0)
const activePlace = ref('restaurant')
const selectedResidentId = ref(null)
const followCamera = ref(false)
const residentMotionTick = ref(0)
const searchQuery = ref('')
const searchOpen = ref(false)

const localClock = computed(() => now.value.toLocaleTimeString('zh-TW', { hour: '2-digit', minute: '2-digit', hour12: false }))
const timeLabel = computed(() => `${String(Math.floor(timelineMinutes.value / 60)).padStart(2, '0')}:${String(timelineMinutes.value % 60).padStart(2, '0')}`)

function getPeriodForHour(hour) {
  if (hour < 11) return 'morning'
  if (hour < 17) return 'noon'
  return 'night'
}
const TIME_PERIODS = {
  morning: { label: '早上', count: 6, level: 'LOW', anchorMinute: 9 * 60 },
  noon: { label: '中午', count: 16, level: 'HIGH', anchorMinute: 12 * 60 },
  night: { label: '晚上', count: 24, level: 'BUSY', anchorMinute: 19 * 60 }
}
const TIME_PERIOD_KEYS = ['morning', 'noon', 'night']
const LAYER_KEYS = ['buildings', 'residents', 'vehicles', 'signals', 'navigation']
const LAYER_LABELS = { buildings: '建築', residents: '居民', vehicles: '車輛', signals: '號誌', navigation: '路線' }
const selectedPeriod = computed(() => getPeriodForHour(Math.floor(timelineMinutes.value / 60)))
const crowdProfile = computed(() => TIME_PERIODS[selectedPeriod.value])
const activePoiCrowd = computed(() => {
  if (!activePoi.value) return ''
  if (activePoi.value.type === 'restaurant') return `排隊中 ${Math.max(2, Math.round(crowdProfile.value.count / 3))} 人`
  if (activePoi.value.type === 'parking') return `目前 ${parkingOccupancy.value} 輛停放・共 16 格`
  if (activePoi.value.type === 'bikeStation') return '可借 3 台・共 4 個停車柱'
  if (activePoi.value.type === 'home') return '居民住宅・有人居住'
  return '營業中・歡迎來訪'
})

const places = [
  { id: 'restaurant', number: '01', title: '幸福食光餐廳', caption: '城市街區・品牌主角', description: '餐廳坐落在方正街區的中央廣場，四周連接住宅道路與商業街角；建築為品牌概念示意，不代表店面實際格局。' },
  { id: 'homes', number: '02', title: '居民的家', caption: '街廓住宅・出發的地方', description: '居民住在餐廳周圍的不同街廓，沿著人行道、斑馬線與街道步行前來。' },
  { id: 'garden', number: '03', title: '行道樹與街角', caption: '街區綠意・城市日常', description: '人行道、路口、街角行道樹和低矮建築，構成更有生活感的小城市風景。' },
  { id: 'gathering', number: '04', title: '相聚時光', caption: '人物互動・分享幸福', description: '點選場景中的人物，就能看到他的心情和今天想吃的餐點。心情與口味是品牌情境設定，不是顧客真實資料。' }
]
const selectedPlace = computed(() => places.find(place => place.id === activePlace.value) || places[0])

const FALLBACK_MENU = [
  { title: '義式披薩', price: 250 },
  { title: '日式拉麵', price: 180 },
  { title: '健康沙拉', price: 150 },
  { title: '經典漢堡', price: 160 },
  { title: '義大利麵', price: 200 },
  { title: '甜甜圈', price: 80 }
]
const menuList = computed(() => (props.menu.length ? props.menu : FALLBACK_MENU))

const MOODS = [
  { label: '心情超好', emoji: '😄', note: '今天特別期待一頓好吃的。' },
  { label: '有點餓了', emoji: '😋', note: '肚子一直咕嚕叫，只想快點坐下來。' },
  { label: '溫暖放鬆', emoji: '🥰', note: '想找個舒服的位置，慢慢吃完這一餐。' },
  { label: '精神滿滿', emoji: '💪', note: '今天做了很多事，該好好補充體力。' },
  { label: '開心期待', emoji: '🤩', note: '聽說今天有好吃的，忍不住加快腳步。' },
  { label: '想找人聊聊', emoji: '🙂', note: '想邊吃邊和朋友分享今天發生的事。' },
  { label: '微微疲累', emoji: '😌', note: '忙了一整天，需要一餐熱騰騰的安慰。' },
  { label: '幸福滿分', emoji: '😊', note: '和喜歡的人一起吃飯，就是最簡單的幸福。' }
]
const MOOD_FACE_INDEX = [0, 1, 3, 0, 0, 3, 1, 3]

const RESIDENTS = [
  { name: '小晴', outfit: '#e7a36e', home: 0, mood: 0, craving: 0 },
  { name: '阿哲', outfit: '#6fa8c9', home: 1, mood: 1, craving: 1 },
  { name: '美玲奶奶', outfit: '#c48fb5', home: 2, mood: 2, craving: 4 },
  { name: '冠宇', outfit: '#7fbf8a', home: 3, mood: 3, craving: 3 },
  { name: '小安', outfit: '#e0c36b', home: 0, mood: 4, craving: 5 },
  { name: '雅婷', outfit: '#9b8fd1', home: 4, mood: 5, craving: 2 },
  { name: '志明', outfit: '#d98a7a', home: 5, mood: 6, craving: 1 },
  { name: '家豪', outfit: '#6fbfb3', home: 6, mood: 7, craving: 0 },
  { name: '品瑄', outfit: '#d4a1c4', home: 7, mood: 1, craving: 4 },
  { name: '小樂', outfit: '#e8b06a', home: 2, mood: 4, craving: 5 },
  { name: '佩珊', outfit: '#b58368', home: 3, mood: 2, craving: 2 },
  { name: '柏翰', outfit: '#7c9d73', home: 4, mood: 3, craving: 0 },
  { name: '怡君', outfit: '#d18b93', home: 5, mood: 5, craving: 4 },
  { name: '承恩', outfit: '#6b94b6', home: 6, mood: 6, craving: 1 },
  { name: '欣妤', outfit: '#d8b46e', home: 7, mood: 7, craving: 3 },
  { name: '文凱', outfit: '#8d80af', home: 0, mood: 1, craving: 5 },
  { name: '子軒', outfit: '#bd795c', home: 2, mood: 4, craving: 2 },
  { name: '小婕', outfit: '#79a9a1', home: 4, mood: 0, craving: 3 },
  { name: '志宏', outfit: '#c6a16d', home: 6, mood: 2, craving: 0 },
  { name: '方叔', outfit: '#8b9bb2', home: 1, mood: 6, craving: 1 },
  { name: '茉莉', outfit: '#ce8bac', home: 3, mood: 5, craving: 4 },
  { name: '宇翔', outfit: '#70a788', home: 5, mood: 3, craving: 2 },
  { name: '可欣', outfit: '#e1a26d', home: 7, mood: 7, craving: 5 },
  { name: '阿凱', outfit: '#8b9cbf', home: 0, mood: 4, craving: 0 },
  { name: '小宇', outfit: '#f2c94c', home: 4, mood: 0, craving: 2, cyclist: true },
  { name: '佳佳', outfit: '#f5d65b', home: 1, mood: 3, craving: 0, cyclist: true }
]

const HOME_LAYOUT = [
  { label: '晴光小屋', x: -22, z: -19, yaw: 0, w: 3.6, d: 3.1, h: 2.7, wall: '#f1e2c8', roof: '#a4543f', wallTexture: 'plaster', roofTexture: 'tile', chimney: true },
  { label: '河畔之家', x: -16, z: -19, yaw: 0, w: 3.2, d: 3.4, h: 2.9, wall: '#e9d9c3', roof: '#6d7f8f', wallTexture: 'brick', roofTexture: 'tile' },
  { label: '阿嬤老屋', x: 16, z: -19, yaw: 0, w: 3.9, d: 3.2, h: 2.5, wall: '#dcc3a4', roof: '#8f4d3a', wallTexture: 'brick', roofTexture: 'tile', chimney: true },
  { label: '山丘別墅', x: 22, z: -19, yaw: 0, w: 3.4, d: 3.6, h: 3.2, wall: '#f3ece0', roof: '#5d6f62', wallTexture: 'plaster', roofTexture: 'tile' },
  { label: '綠意公寓', x: -22, z: 19, yaw: Math.PI, w: 4.0, d: 3.4, h: 3.6, wall: '#e6e2d2', roof: '#707a70', wallTexture: 'plaster', roofTexture: 'tile' },
  { label: '紅瓦小屋', x: -16, z: 19, yaw: Math.PI, w: 3.3, d: 3.0, h: 2.6, wall: '#f0dcc4', roof: '#a84a34', wallTexture: 'brick', roofTexture: 'tile', chimney: true },
  { label: '樹屋人家', x: 16, z: 19, yaw: Math.PI, w: 3.1, d: 3.0, h: 2.8, wall: '#d8c8a8', roof: '#5f7f5f', wallTexture: 'plaster', roofTexture: 'tile' },
  { label: '花園洋房', x: 22, z: 19, yaw: Math.PI, w: 3.7, d: 3.2, h: 3.0, wall: '#f5e6d6', roof: '#8a5a46', wallTexture: 'plaster', roofTexture: 'tile', chimney: true }
]

const residentCards = computed(() => RESIDENTS.map((resident, index) => {
  const dish = menuList.value[resident.craving % menuList.value.length]
  const mood = MOODS[resident.mood % MOODS.length]
  return {
    id: index,
    name: resident.name,
    homeName: HOME_LAYOUT[resident.home].label,
    mood: mood.label,
    emoji: mood.emoji,
    moodNote: mood.note,
    dish: dish.title,
    price: dish.price
  }
}))
const selectedResident = computed(() => (selectedResidentId.value === null ? null : residentCards.value.find(item => item.id === selectedResidentId.value) || null))
const poiResidents = computed(() => {
  residentMotionTick.value
  if (!activePoi.value || activePoi.value.type === 'bikeStation' || activePoi.value.type === 'parking') return []
  return residentCards.value.filter(card => {
    const person = pedestrians.find(item => item.userData.residentId === card.id)
    return person?.visible && person.userData.walk.destinationPoi === activePoi.value.name && person.userData.walk.direction > 0 && person.userData.walk.distance < person.userData.walk.total * 0.94
  })
})
const searchResults = computed(() => {
  const query = searchQuery.value.trim().toLocaleLowerCase()
  if (!query) return []
  const results = []
  residentCards.value.forEach(card => {
    if (`${card.name} ${card.dish} ${card.mood}`.toLocaleLowerCase().includes(query)) {
      const isDish = card.dish.toLocaleLowerCase().includes(query)
      results.push({ key: `resident-${card.id}`, label: card.name, detail: `想吃 ${card.dish}`, category: isDish ? '餐點' : '居民', type: 'resident', id: card.id })
    }
  })
  poiRoots.forEach((root, index) => {
    const poi = root.userData.poi
    if (poi && `${poi.name} ${poi.category}`.toLocaleLowerCase().includes(query)) results.push({ key: `poi-${index}`, label: poi.name, detail: poi.category, category: poi.category, type: 'poi', root })
  })
  return results.slice(0, 8)
})

let renderer
let scene
let camera
let controls
let resizeObserver
let mapIntersectionObserver
let mapInViewport = true
let clockTimer
let travelerTimer
let animationFrame
let selectionRing
let hoverRing
let skyMaterialRef
let hemiLight
let sunLight
let nightLight
let faceGeometry
let faceMaterials = []
let cloudSprites = []
let routeGroup
let routeMarker
let routePoints = []
let routeTotalLength = 0
let cameraFlight = null
let hoveredPoiRoot = null
let hoveredResidentId = null
let followTargetId = null
const routePins = []
let selectedPoiRoot = null
const pedestrians = []
const homes = []
const cars = []
const commuterCars = []
const parkingSlots = []
const trafficSignals = []
const poiRoots = []
const streetLights = []
const windowMaterials = []
let signalMaterials = null
const disposableGeometries = new Set()
const disposableMaterials = new Set()
const disposableTextures = new Set()
const raycaster = new THREE.Raycaster()
const pointer = new THREE.Vector2()
let pointerDown = null
let lastHoverCheck = 0

function remember(mesh) {
  if (mesh.geometry) disposableGeometries.add(mesh.geometry)
  const materials = Array.isArray(mesh.material) ? mesh.material : [mesh.material]
  materials.filter(Boolean).forEach(value => disposableMaterials.add(value))
  return mesh
}
function addMesh(parent, geometry, meshMaterial, position, rotation = null) {
  const mesh = remember(new THREE.Mesh(geometry, meshMaterial))
  mesh.position.set(...position)
  if (rotation) mesh.rotation.set(...rotation)
  mesh.castShadow = true
  mesh.receiveShadow = true
  parent.add(mesh)
  return mesh
}
function material(color, extra = {}) {
  const value = new THREE.MeshStandardMaterial({ color, roughness: 0.78, ...extra })
  disposableMaterials.add(value)
  return value
}
function addBox(parent, size, color, position, options = {}) {
  const mesh = addMesh(parent, new THREE.BoxGeometry(...size), material(color, options), position)
  if (options.edge) {
    const edges = remember(new THREE.LineSegments(new THREE.EdgesGeometry(mesh.geometry), new THREE.LineBasicMaterial({ color: options.edge, transparent: true, opacity: 0.6 })))
    edges.position.copy(mesh.position)
    parent.add(edges)
  }
  return mesh
}
function addInstancedBoxes(parent, size, color, positions) {
  if (!positions.length) return null
  const geometry = new THREE.BoxGeometry(...size)
  const meshMaterial = material(color, { roughness: 0.9 })
  const instances = remember(new THREE.InstancedMesh(geometry, meshMaterial, positions.length))
  const dummy = new THREE.Object3D()
  positions.forEach((position, index) => {
    dummy.position.set(position[0], position[1], position[2])
    dummy.rotation.y = position[3] || 0
    dummy.updateMatrix()
    instances.setMatrixAt(index, dummy.matrix)
  })
  instances.instanceMatrix.needsUpdate = true
  instances.castShadow = false
  instances.receiveShadow = true
  parent.add(instances)
  return instances
}
function addStreetPlane(width, depth, x, z, texture = null) {
  const mesh = addMesh(scene, new THREE.PlaneGeometry(width, depth), material('#ffffff', texture ? { map: texture, roughness: 0.96 } : { color: '#c9c2b4', roughness: 0.96 }), [x, 0.025, z])
  mesh.rotation.x = -Math.PI / 2
  mesh.castShadow = false
  mesh.receiveShadow = true
  return mesh
}

function canvasTexture(width, height, draw, repeatX = 1, repeatY = 1) {
  const canvas = document.createElement('canvas')
  canvas.width = width
  canvas.height = height
  draw(canvas.getContext('2d'), width, height)
  const texture = new THREE.CanvasTexture(canvas)
  texture.colorSpace = THREE.SRGBColorSpace
  texture.wrapS = THREE.RepeatWrapping
  texture.wrapT = THREE.RepeatWrapping
  texture.repeat.set(repeatX, repeatY)
  disposableTextures.add(texture)
  return texture
}
function brickTexture(base, mortar) {
  return canvasTexture(256, 256, (ctx, w, h) => {
    ctx.fillStyle = mortar
    ctx.fillRect(0, 0, w, h)
    const bw = 64
    const bh = 28
    for (let row = 0; row < h / bh; row += 1) {
      const offset = row % 2 ? bw / 2 : 0
      for (let col = -1; col < w / bw + 1; col += 1) {
        ctx.fillStyle = base
        ctx.fillRect(col * bw + offset + 2, row * bh + 2, bw - 4, bh - 4)
      }
    }
  }, 2, 1.4)
}
function plasterTexture(base) {
  return canvasTexture(256, 256, (ctx, w, h) => {
    ctx.fillStyle = base
    ctx.fillRect(0, 0, w, h)
    for (let i = 0; i < 1800; i += 1) {
      ctx.fillStyle = Math.random() > 0.5 ? 'rgba(255,255,255,.18)' : 'rgba(120,105,88,.12)'
      ctx.fillRect(Math.random() * w, Math.random() * h, 2, 2)
    }
  }, 2, 2)
}
function roofTexture(base) {
  return canvasTexture(256, 256, (ctx, w, h) => {
    ctx.fillStyle = base
    ctx.fillRect(0, 0, w, h)
    for (let row = 0; row < 16; row += 1) {
      const y = row * 16
      ctx.fillStyle = 'rgba(0,0,0,.14)'
      ctx.fillRect(0, y, w, 2)
      for (let col = 0; col < 8; col += 1) {
        const x = col * 32 + (row % 2 ? 16 : 0)
        ctx.fillStyle = 'rgba(255,255,255,.1)'
        ctx.fillRect(x, y + 2, 1, 14)
        ctx.fillStyle = 'rgba(0,0,0,.07)'
        ctx.fillRect(x + 16, y + 2, 1, 14)
      }
    }
  }, 3, 2)
}
function signTexture(text) {
  return canvasTexture(512, 128, (ctx, w, h) => {
    ctx.fillStyle = '#244a39'
    ctx.fillRect(0, 0, w, h)
    ctx.strokeStyle = '#e8c884'
    ctx.lineWidth = 6
    ctx.strokeRect(8, 8, w - 16, h - 16)
    ctx.fillStyle = '#f6e2b4'
    ctx.font = 'bold 68px "Noto Sans TC", "Microsoft JhengHei", sans-serif'
    ctx.textAlign = 'center'
    ctx.textBaseline = 'middle'
    ctx.fillText(text, w / 2, h / 2 + 2)
  })
}
function expressionTexture(expression) {
  return canvasTexture(256, 256, (ctx, w, h) => {
    ctx.clearRect(0, 0, w, h)
    ctx.fillStyle = '#1a1a1a'
    ctx.strokeStyle = '#1a1a1a'
    ctx.lineCap = 'round'
    ctx.lineJoin = 'round'
    if (expression === 'happy') {
      ctx.lineWidth = 15
      for (const x of [83, 173]) {
        ctx.beginPath(); ctx.arc(x, 100, 25, Math.PI + 0.18, Math.PI * 2 - 0.18); ctx.stroke()
      }
      ctx.lineWidth = 14
      ctx.beginPath(); ctx.moveTo(78, 158); ctx.quadraticCurveTo(128, 212, 178, 158); ctx.stroke()
    } else if (expression === 'waiting') {
      ctx.lineWidth = 17
      for (const x of [82, 174]) { ctx.beginPath(); ctx.moveTo(x - 25, 100); ctx.lineTo(x + 25, 100); ctx.stroke() }
      ctx.fillStyle = '#1a1a1a'
      ctx.beginPath(); ctx.ellipse(128, 174, 19, 11, 0, 0, Math.PI * 2); ctx.fill()
    } else if (expression === 'surprised') {
      ctx.beginPath(); ctx.arc(82, 99, 21, 0, Math.PI * 2); ctx.arc(174, 99, 21, 0, Math.PI * 2); ctx.fill()
      ctx.lineWidth = 13
      ctx.beginPath(); ctx.arc(128, 171, 17, 0, Math.PI * 2); ctx.stroke()
    } else {
      ctx.beginPath(); ctx.arc(84, 101, 13, 0, Math.PI * 2); ctx.arc(172, 101, 13, 0, Math.PI * 2); ctx.fill()
      ctx.lineWidth = 12
      ctx.beginPath(); ctx.moveTo(99, 167); ctx.quadraticCurveTo(128, 185, 157, 167); ctx.stroke()
    }
  })
}
const emojiTextureCache = new Map()
function emojiTexture(emoji) {
  if (emojiTextureCache.has(emoji)) return emojiTextureCache.get(emoji)
  const texture = canvasTexture(128, 128, (ctx) => {
    ctx.beginPath(); ctx.arc(64, 64, 55, 0, Math.PI * 2)
    ctx.fillStyle = 'rgba(255,255,255,.96)'; ctx.fill()
    ctx.strokeStyle = '#d9e8dc'; ctx.lineWidth = 5; ctx.stroke()
    ctx.textAlign = 'center'; ctx.textBaseline = 'middle'; ctx.font = '68px "Apple Color Emoji", "Segoe UI Emoji", sans-serif'
    ctx.fillText(emoji, 64, 66)
  })
  emojiTextureCache.set(emoji, texture)
  return texture
}
function cloudTexture() {
  return canvasTexture(512, 320, (ctx) => {
    ctx.clearRect(0, 0, 512, 320)
    const blobs = [[164, 208, 92], [244, 164, 112], [332, 196, 92], [204, 232, 80], [292, 236, 76], [396, 224, 60], [128, 226, 62], [352, 232, 58]]
    blobs.forEach(([x, y, radius]) => {
      const gradient = ctx.createRadialGradient(x, y, 0, x, y, radius)
      gradient.addColorStop(0, 'rgba(255,255,255,0.98)')
      gradient.addColorStop(0.62, 'rgba(255,255,255,0.78)')
      gradient.addColorStop(1, 'rgba(255,255,255,0)')
      ctx.fillStyle = gradient
      ctx.beginPath()
      ctx.arc(x, y, radius, 0, Math.PI * 2)
      ctx.fill()
    })
  })
}

let textures = null
function prepareTextures() {
  textures = {
    brickCream: brickTexture('#d8b79a', '#efe3d4'),
    brickRed: brickTexture('#c58f72', '#ead9c8'),
    plasterCream: plasterTexture('#f3e7d3'),
    plasterWhite: plasterTexture('#f7f1e7'),
    roofRed: roofTexture('#a4543f'),
    roofSlate: roofTexture('#66727c'),
    roofGreen: roofTexture('#5d7a63'),
    grass: canvasTexture(256, 256, (ctx, w, h) => {
      ctx.fillStyle = '#8fb37b'
      ctx.fillRect(0, 0, w, h)
      for (let i = 0; i < 2400; i += 1) {
        ctx.fillStyle = Math.random() > 0.5 ? 'rgba(120,158,98,.4)' : 'rgba(168,196,140,.42)'
        ctx.fillRect(Math.random() * w, Math.random() * h, 2, 3)
      }
    }, 20, 20),
    paving: canvasTexture(256, 256, (ctx, w, h) => {
      ctx.fillStyle = '#c9c2b4'
      ctx.fillRect(0, 0, w, h)
      ctx.strokeStyle = '#a89f90'
      ctx.lineWidth = 3
      for (let i = 0; i <= w; i += 64) {
        ctx.beginPath(); ctx.moveTo(i, 0); ctx.lineTo(i, h); ctx.stroke()
        ctx.beginPath(); ctx.moveTo(0, i); ctx.lineTo(w, i); ctx.stroke()
      }
    }, 4, 4),
    asphalt: canvasTexture(256, 256, (ctx, w, h) => {
      ctx.fillStyle = '#59626a'
      ctx.fillRect(0, 0, w, h)
      for (let i = 0; i < 2200; i += 1) {
        ctx.fillStyle = Math.random() > 0.5 ? 'rgba(255,255,255,.09)' : 'rgba(0,0,0,.16)'
        ctx.fillRect(Math.random() * w, Math.random() * h, 2, 2)
      }
    }, 6, 6),
    sign: signTexture('幸福食光')
  }
  faceGeometry = new THREE.PlaneGeometry(0.31, 0.265)
  disposableGeometries.add(faceGeometry)
  faceMaterials = ['happy', 'waiting', 'surprised', 'normal'].map(expression => {
    const texture = expressionTexture(expression)
    const faceMaterial = new THREE.MeshBasicMaterial({ map: texture, transparent: true, alphaTest: 0.02, depthWrite: false, side: THREE.DoubleSide, toneMapped: false })
    disposableMaterials.add(faceMaterial)
    return faceMaterial
  })
}

function addSky() {
  const skyGeometry = new THREE.SphereGeometry(110, 32, 16)
  skyMaterialRef = new THREE.ShaderMaterial({
    uniforms: {
      topColor: { value: new THREE.Color('#3f8fd4') },
      bottomColor: { value: new THREE.Color('#e2f1fb') },
      offset: { value: 14 },
      exponent: { value: 0.75 }
    },
    vertexShader: 'varying vec3 vWorldPosition; void main() { vec4 worldPosition = modelMatrix * vec4(position, 1.0); vWorldPosition = worldPosition.xyz; gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0); }',
    fragmentShader: 'uniform vec3 topColor; uniform vec3 bottomColor; uniform float offset; uniform float exponent; varying vec3 vWorldPosition; void main() { float h = normalize(vWorldPosition + vec3(0.0, offset, 0.0)).y; gl_FragColor = vec4(mix(bottomColor, topColor, pow(max(h, 0.0), exponent)), 1.0); }',
    side: THREE.BackSide,
    depthWrite: false,
    fog: false
  })
  const sky = new THREE.Mesh(skyGeometry, skyMaterialRef)
  sky.castShadow = false
  sky.receiveShadow = false
  scene.add(sky)
  const texture = cloudTexture()
  for (let i = 0; i < 10; i += 1) {
    const spriteMaterial = new THREE.SpriteMaterial({ map: texture, transparent: true, opacity: 0.9, depthWrite: false, fog: false })
    disposableMaterials.add(spriteMaterial)
    const cloud = new THREE.Sprite(spriteMaterial)
    const scale = 8 + Math.random() * 6
    cloud.scale.set(scale, scale * 0.6, 1)
    cloud.position.set((Math.random() - 0.5) * 130, 27 + Math.random() * 10, (Math.random() - 0.5) * 130)
    cloud.userData.speed = 0.35 + Math.random() * 0.4
    scene.add(cloud)
    cloudSprites.push(cloud)
  }
}

function addGround() {
  const grass = addMesh(scene, new THREE.PlaneGeometry(420, 420), material('#ffffff', { map: textures.grass, roughness: 1 }), [0, -0.14, 0])
  grass.rotation.x = -Math.PI / 2
  grass.castShadow = false

  // 方正街區：中央餐廳廣場外圍與住宅街以縱橫道路組成，不再使用環狀路面。
  const streetLines = [-28, -10, 10, 28]
  const roadWidth = 5.2
  streetLines.forEach(z => {
    addStreetPlane(70, roadWidth, 0, z, textures.asphalt)
    for (const side of [-1, 1]) addStreetPlane(70, 0.7, 0, z + side * (roadWidth / 2 + 0.38), textures.paving)
  })
  streetLines.forEach(x => {
    addStreetPlane(roadWidth, 70, x, 0, textures.asphalt)
    for (const side of [-1, 1]) addStreetPlane(0.7, 70, x + side * (roadWidth / 2 + 0.38), 0, textures.paving)
  })

  // 車道虛線以 InstancedMesh 合併，降低大量小物件造成的繪製負擔。
  const laneDashes = []
  for (const line of streetLines) {
    for (let t = -33; t <= 33; t += 5.4) {
      laneDashes.push([t, 0.065, line, 0])
      laneDashes.push([line, 0.065, t, Math.PI / 2])
    }
  }
  addInstancedBoxes(scene, [2.1, 0.035, 0.11], '#eee9d9', laneDashes)

  // 中央商業廣場：方形鋪面與矮緣石，餐廳是街區核心。
  const plaza = addStreetPlane(18.4, 18.4, 0, 0, textures.paving)
  plaza.position.y = -0.015
  const curb = []
  for (let i = -9; i <= 9; i += 3) {
    curb.push([i, 0.08, -9.35, 0], [i, 0.08, 9.35, 0])
    curb.push([-9.35, 0.08, i, 0], [9.35, 0.08, i, 0])
  }
  addInstancedBoxes(scene, [2.8, 0.16, 0.22], '#b8ae9e', curb)

  // 斑馬線：在人行主要出入口與中央街區的道路交界處設置。
  const zebra = []
  const outerCrossingX = [-22, -16, 16, 22]
  for (const z of [-10, 10]) {
    for (const x of outerCrossingX) {
      for (let i = 0; i < 9; i += 1) zebra.push([x, 0.075, z - 2 + i * 0.5, 0])
    }
  }
  for (const x of [-10, 10]) {
    for (const z of [-7, 7]) {
      for (let i = 0; i < 9; i += 1) zebra.push([x - 2 + i * 0.5, 0.075, z, Math.PI / 2])
    }
  }
  addInstancedBoxes(scene, [3.9, 0.055, 0.34], '#f7f5ea', zebra)

  // 十字路口停止線。
  const stopLines = []
  for (const x of [-10, 10]) for (const z of [-10, 10]) {
    stopLines.push([x, 0.078, z - 3.0, 0], [x, 0.078, z + 3.0, 0])
    stopLines.push([x - 3.0, 0.078, z, Math.PI / 2], [x + 3.0, 0.078, z, Math.PI / 2])
  }
  addInstancedBoxes(scene, [5.0, 0.055, 0.16], '#eee9d9', stopLines)

  // 每戶門前的短步道和小型草地。
  for (const cfg of HOME_LAYOUT) {
    const lawn = addStreetPlane(5.6, 5.2, cfg.x, cfg.z, textures.grass)
    lawn.position.y = -0.07
    const front = new THREE.Vector3(0, 0, 1).applyAxisAngle(new THREE.Vector3(0, 1, 0), cfg.yaw)
    for (let step = 0; step < 4; step += 1) {
      const px = cfg.x + front.x * (2.0 + step * 0.72)
      const pz = cfg.z + front.z * (2.0 + step * 0.72)
      addBox(scene, [0.78, 0.055, 0.68], '#d7cbb8', [px, 0.03, pz])
    }
  }

  // 行道樹沿道路節點點綴，維持街區辨識度且不遮擋路口。
  for (const [x, z, scale] of [
    [-8.7, -8.7, 0.82], [8.7, -8.7, 0.82], [-8.7, 8.7, 0.82], [8.7, 8.7, 0.82],
    [-8.7, -17, 0.92], [8.7, -17, 0.92], [-8.7, 17, 0.92], [8.7, 17, 0.92],
    [-27, -8.7, 0.8], [27, 8.7, 0.8], [-27, 8.7, 0.8], [27, -8.7, 0.8]
  ]) addTree(x, z, scale)

  // 遠方低矮丘陵構成小城市天際線；減少數量降低多邊形負擔。
  const hillMaterial = material('#93b08a', { flatShading: true })
  for (let i = 0; i < 12; i += 1) {
    const angle = (i / 12) * Math.PI * 2
    const radius = 48 + (i % 3) * 4
    const hill = addMesh(scene, new THREE.SphereGeometry(10 + (i % 4) * 2, 20, 12), hillMaterial, [Math.cos(angle) * radius, -3.5, Math.sin(angle) * radius])
    hill.scale.y = 0.45
    hill.castShadow = false
    hill.receiveShadow = false
  }
}

function makeTrafficSignal(x, z, phaseOffset = 0, rotation = 0) {
  const post = new THREE.Group()
  post.position.set(x, 0, z)
  post.rotation.y = rotation
  addMesh(post, new THREE.CylinderGeometry(0.12, 0.16, 4.2, 8), material('#555b5b', { metalness: 0.62, roughness: 0.36 }), [0, 2.1, 0])
  addMesh(post, new THREE.BoxGeometry(0.62, 1.55, 0.48), material('#343a3b', { metalness: 0.3, roughness: 0.5 }), [0, 3.35, 0.2])
  const lamps = []
  const colors = ['#ef534e', '#f5bd45', '#47c66b']
  colors.forEach((color, index) => {
    const lampMaterial = material(color, { emissive: color, emissiveIntensity: index === 0 ? 1.25 : 0.06, roughness: 0.3 })
    const lamp = addMesh(post, new THREE.SphereGeometry(0.18, 12, 10), lampMaterial, [0, 3.84 - index * 0.48, 0.46])
    lamps.push(lamp)
  })
  scene.add(post)
  trafficSignals.push({ root: post, lamps, phaseOffset })
}

function registerPoi(root, data) {
  root.userData.poi = { ...data }
  root.userData.poiBaseY = root.position.y
  root.userData.poiBaseScale = root.scale.clone()
  const outline = new THREE.Box3Helper(new THREE.Box3().setFromObject(root), new THREE.Color('#e2aa4e'))
  disposableGeometries.add(outline.geometry)
  disposableMaterials.add(outline.material)
  outline.visible = false
  outline.material.transparent = true
  outline.material.opacity = 0.88
  outline.material.depthTest = false
  outline.renderOrder = 5
  root.userData.poiOutline = outline
  scene.add(outline)
  poiRoots.push(root)
  return root
}

function buildTrafficSignals() {
  // 四個餐廳街區入口各有號誌，紅、黃、綠燈會輪替。
  for (const sx of [-1, 1]) for (const sz of [-1, 1]) {
    makeTrafficSignal(sx * 13.0, sz * 13.0, (sx === sz ? 0 : 6), Math.atan2(-sx, -sz))
  }
}

function buildStreetLights() {
  for (const [x, z] of [[-8.4, -15], [8.4, -15], [-8.4, 15], [8.4, 15], [-31, -8.4], [31, 8.4]]) {
    const root = new THREE.Group()
    root.position.set(x, 0, z)
    addMesh(root, new THREE.CylinderGeometry(0.055, 0.09, 3.5, 7), material('#53665d', { metalness: 0.4, roughness: 0.5 }), [0, 1.75, 0])
    addMesh(root, new THREE.BoxGeometry(0.62, 0.07, 0.07), material('#53665d', { metalness: 0.4, roughness: 0.5 }), [0.26, 3.38, 0])
    const bulbMaterial = material('#ffe5a8', { emissive: '#ffad52', emissiveIntensity: 0.08, roughness: 0.3 })
    const globe = addMesh(root, new THREE.SphereGeometry(0.16, 10, 8), bulbMaterial, [0.5, 3.3, 0])
    const light = new THREE.PointLight('#ffc36f', 0, 11, 2)
    light.position.set(0.5, 3.28, 0)
    root.add(light)
    scene.add(root)
    streetLights.push({ root, globe, light })
  }
}

function addTree(x, z, scale = 1) {
  const trunk = addMesh(scene, new THREE.CylinderGeometry(0.13 * scale, 0.2 * scale, 1.5 * scale, 7), material('#7a5638'), [x, 0.75 * scale, z])
  trunk.castShadow = true
  const crownMaterial = material('#4f8354', { flatShading: true })
  const layers = [[1.15, 1.25], [0.9, 1.95], [0.62, 2.5]]
  layers.forEach(([radius, height]) => {
    addMesh(scene, new THREE.IcosahedronGeometry(radius * scale, 0), crownMaterial, [x, height * scale, z])
  })
}

function gableRoof(width, depth, height, roofMap, color) {
  const shape = new THREE.Shape()
  shape.moveTo(-width / 2 - 0.35, 0)
  shape.lineTo(width / 2 + 0.35, 0)
  shape.lineTo(0, height)
  shape.closePath()
  const geometry = new THREE.ExtrudeGeometry(shape, { depth: depth + 0.6, bevelEnabled: false })
  geometry.translate(0, 0, -(depth + 0.6) / 2)
  return { geometry, material: material(color, { map: roofMap, roughness: 0.85 }) }
}

function makeHouse(cfg) {
  const group = new THREE.Group()
  const wallMap = cfg.wallTexture === 'brick' ? textures.brickCream : textures.plasterCream
  const roofMap = cfg.roofTexture === 'tile' ? textures.roofRed : textures.roofSlate
  const { w, d, h } = cfg
  const body = addBox(group, [w, h, d], '#ffffff', [0, h / 2, 0], { map: wallMap, roughness: 0.95 })
  body.castShadow = true
  addBox(group, [w + 0.25, 0.2, d + 0.25], '#cfc4b0', [0, h, 0])
  const roof = gableRoof(w, d, cfg.h * 0.42, roofMap, '#ffffff')
  const roofMesh = remember(new THREE.Mesh(roof.geometry, roof.material))
  roofMesh.position.set(0, h + 0.12, 0)
  roofMesh.castShadow = true
  group.add(roofMesh)
  // 窗戶與門。
  const glass = material('#9cc4d8', { roughness: 0.15, metalness: 0.35, emissive: '#2f5361', emissiveIntensity: 0.12 })
  windowMaterials.push(glass)
  const frame = material('#f7f1e6')
  const addWindow = (x, y, width, height) => {
    addBox(group, [width + 0.16, height + 0.16, 0.08], '#f7f1e6', [x, y, d / 2 + 0.04])
    addMesh(group, new THREE.BoxGeometry(width, height, 0.1), glass, [x, y, d / 2 + 0.08])
    addBox(group, [0.06, height, 0.11], '#f7f1e6', [x, y, d / 2 + 0.1])
    addBox(group, [width, 0.06, 0.11], '#f7f1e6', [x, y, d / 2 + 0.1])
  }
  addWindow(-w * 0.28, h * 0.62, 0.72, 0.72)
  addWindow(w * 0.28, h * 0.62, 0.72, 0.72)
  // 側面窗戶，讓住宅從斜角觀看時不至於是一片空白牆面。
  for (const side of [-1, 1]) {
    const x = side * (w / 2 + 0.03)
    addBox(group, [0.08, 1.02, 0.9], '#f7f1e6', [x, h * 0.62, 0])
    addMesh(group, new THREE.BoxGeometry(0.1, 0.82, 0.72), glass, [x + side * 0.03, h * 0.62, 0])
    addBox(group, [0.12, 0.82, 0.06], '#f7f1e6', [x + side * 0.03, h * 0.62, 0])
    addBox(group, [0.12, 0.06, 0.72], '#f7f1e6', [x + side * 0.03, h * 0.62, 0])
  }
  addBox(group, [0.92, 1.65, 0.12], '#8a5f43', [0, 0.83, d / 2 + 0.05])
  addMesh(group, new THREE.SphereGeometry(0.05, 8, 6), material('#e6c076', { metalness: 0.7, roughness: 0.3 }), [0.3, 0.95, d / 2 + 0.13])
  addBox(group, [1.25, 0.14, 0.6], '#cbbda6', [0, 0.08, d / 2 + 0.3])
  addBox(group, [1.7, 0.12, 1.0], '#cfc3ad', [0, 0.06, d / 2 + 0.75])
  if (cfg.chimney) {
    addBox(group, [0.42, 1.0, 0.42], '#b07a63', [w * 0.28, h + cfg.h * 0.32, -d * 0.2])
    addBox(group, [0.52, 0.12, 0.52], '#8f5b48', [w * 0.28, h + cfg.h * 0.32 + 0.5, -d * 0.2])
  }
  // 門前花圃與小圍欄。
  for (const side of [-1, 1]) {
    addBox(group, [0.6, 0.3, 0.45], '#9b6b4a', [side * (w / 2 - 0.5), 0.15, d / 2 + 0.55])
    addMesh(group, new THREE.IcosahedronGeometry(0.22, 0), material('#6c9a5d', { flatShading: true }), [side * (w / 2 - 0.5), 0.42, d / 2 + 0.55])
  }
  for (let i = 0; i < 4; i += 1) {
    addBox(group, [0.08, 0.55, 0.08], '#e9dfcd', [-w / 2 + 0.4 + i * 0.75, 0.28, d / 2 + 1.3])
  }
  addBox(group, [w - 1.6, 0.06, 0.06], '#e9dfcd', [0, 0.52, d / 2 + 1.3])
  return group
}


function makeCityShop(signText, wallColor) {
  const group = new THREE.Group()
  const width = 4.6
  const depth = 3.8
  const height = 4.8
  const wall = material(wallColor, { map: textures.brickRed, roughness: 0.92 })
  addMesh(group, new THREE.BoxGeometry(width, height, depth), wall, [0, height / 2, 0])
  addBox(group, [width + 0.22, 0.22, depth + 0.22], '#d5cab8', [0, height, 0])
  addBox(group, [width + 0.45, 0.5, depth + 0.45], '#565b58', [0, height + 0.34, 0])

  const glass = material('#8fb8c9', { roughness: 0.17, metalness: 0.28, emissive: '#2f596b', emissiveIntensity: 0.08 })
  windowMaterials.push(glass)
  const trim = material('#f3eadb')
  // 商店入口與兩側落地櫥窗。
  addMesh(group, new THREE.BoxGeometry(1.0, 2.2, 0.12), glass, [0, 1.25, depth / 2 + 0.06])
  for (const x of [-1.7, 1.7]) {
    addBox(group, [1.45, 2.12, 0.1], '#f3eadb', [x, 1.2, depth / 2 + 0.04])
    addMesh(group, new THREE.BoxGeometry(1.25, 1.9, 0.12), glass, [x, 1.2, depth / 2 + 0.1])
  }
  // 二樓窗戶與窗框。
  for (const x of [-1.55, 1.55]) {
    addBox(group, [1.25, 1.2, 0.08], '#f3eadb', [x, 4.05, depth / 2 + 0.04])
    addMesh(group, new THREE.BoxGeometry(1.02, 0.96, 0.1), glass, [x, 4.05, depth / 2 + 0.1])
    addBox(group, [0.06, 0.96, 0.12], '#f3eadb', [x, 4.05, depth / 2 + 0.14])
  }
  // 雨棚和街角招牌。
  addBox(group, [width - 0.35, 0.12, 0.85], '#315c4a', [0, 2.52, depth / 2 + 0.36])
  const signMap = signTexture(signText)
  const signMat = material('#ffffff', { map: signMap, roughness: 0.6 })
  const sign = remember(new THREE.Mesh(new THREE.PlaneGeometry(2.8, 0.62), signMat))
  sign.position.set(0, 2.98, depth / 2 + 0.09)
  group.add(sign)
  return group
}
function buildCityShops() {
  const shops = [
    [-19, -23.4, '街角咖啡', '#c58f72'], [19, -23.4, '日常雜貨', '#d5b493'],
    [-19, 23.4, '花店小舖', '#c58f72'], [19, 23.4, '幸福烘焙', '#d5b493']
  ]
  shops.forEach(([x, z, label, wall]) => {
    const shop = makeCityShop(label, wall)
    shop.position.set(x, 0, z)
    shop.rotation.y = z < 0 ? 0 : Math.PI
    scene.add(shop)
    registerPoi(shop, { name: label, category: '商業', type: 'shop', focusDistance: 13, focusY: 2.4, routePoint: { x, z: z + (z < 0 ? 2.2 : -2.2) } })
  })
}

function makeRestaurant() {
  const group = new THREE.Group()
  // 一樓：奶油色牆面、大片落地窗與木門。
  addBox(group, [7.4, 3.0, 5.2], '#ffffff', [0, 1.5, 0], { map: textures.plasterWhite, roughness: 0.9 })
  addBox(group, [7.7, 0.28, 5.5], '#e8d9c1', [0, 3.05, 0])
  // 二樓與陽台。
  addBox(group, [6.6, 2.2, 4.6], '#ffffff', [0, 4.25, -0.1], { map: textures.plasterCream, roughness: 0.92 })
  addBox(group, [7.2, 0.18, 0.9], '#c9b294', [0, 3.2, 2.55])
  for (let i = 0; i < 9; i += 1) addBox(group, [0.06, 0.55, 0.06], '#f5eee1', [-3.2 + i * 0.8, 3.55, 2.95])
  addBox(group, [6.8, 0.07, 0.07], '#f5eee1', [0, 3.82, 2.95])
  // 二樓窗戶與通往陽台的門。
  for (const x of [-2.15, 2.15]) {
    addBox(group, [1.02, 1.12, 0.08], '#f5eee1', [x, 4.5, 2.2])
    const upstairsGlass = material('#8fb9cf', { roughness: 0.14, metalness: 0.38, emissive: '#3c6476', emissiveIntensity: 0.14 })
    windowMaterials.push(upstairsGlass)
    addMesh(group, new THREE.BoxGeometry(0.86, 0.96, 0.1), upstairsGlass, [x, 4.5, 2.24])
    addBox(group, [0.05, 0.96, 0.11], '#f5eee1', [x, 4.5, 2.26])
    addBox(group, [0.86, 0.05, 0.11], '#f5eee1', [x, 4.5, 2.26])
  }
  addBox(group, [1.0, 1.9, 0.1], '#e9dcc6', [0, 4.2, 2.22])
  addMesh(group, new THREE.BoxGeometry(0.84, 1.74, 0.12), material('#7fa7b9', { roughness: 0.15, metalness: 0.3 }), [0, 4.2, 2.26])
  // 屋頂。
  const roof = gableRoof(6.8, 4.8, 1.5, textures.roofGreen, '#ffffff')
  const roofMesh = remember(new THREE.Mesh(roof.geometry, roof.material))
  roofMesh.position.set(0, 5.35, -0.1)
  roofMesh.castShadow = true
  group.add(roofMesh)
  addBox(group, [0.6, 1.3, 0.6], '#b9846b', [2.2, 6.0, -1.2])
  // 落地窗。
  const glass = material('#8fb9cf', { roughness: 0.12, metalness: 0.4, emissive: '#3c6476', emissiveIntensity: 0.16 })
  windowMaterials.push(glass)
  for (const x of [-2.35, -1.05, 1.05, 2.35]) {
    addBox(group, [1.14, 1.9, 0.08], '#f3e7d2', [x, 1.45, 2.62])
    addMesh(group, new THREE.BoxGeometry(0.98, 1.72, 0.1), glass, [x, 1.45, 2.66])
  }
  // 入口木門與雨遮。
  addBox(group, [1.35, 2.25, 0.16], '#6f4a35', [0, 1.12, 2.66])
  addMesh(group, new THREE.SphereGeometry(0.07, 10, 8), material('#e2b96e', { metalness: 0.75, roughness: 0.25 }), [0.42, 1.1, 2.78])
  const awning = addBox(group, [3.6, 0.12, 1.5], '#2f5a45', [0, 2.55, 3.3])
  awning.rotation.x = -0.18
  for (let i = 0; i < 6; i += 1) addBox(group, [0.3, 0.1, 1.5], '#f4e6c8', [-1.5 + i * 0.6, 2.56, 3.3]).rotation.x = -0.18
  // 招牌。
  const signMaterial = material('#ffffff', { map: textures.sign, roughness: 0.6, emissive: '#3a2a12', emissiveIntensity: 0.12 })
  const sign = remember(new THREE.Mesh(new THREE.PlaneGeometry(3.2, 0.72), signMaterial))
  sign.position.set(0, 4.92, 2.52)
  group.add(sign)
  addBox(group, [3.4, 0.84, 0.12], '#244a39', [0, 4.92, 2.42])
  // 戶外座位區。
  for (const [x, z] of [[-5.0, 4.6], [5.0, 4.6]]) {
    addMesh(group, new THREE.CylinderGeometry(0.05, 0.07, 2.4, 6), material('#cdbb9e'), [x, 1.2, z])
    const umbrella = addMesh(group, new THREE.ConeGeometry(1.35, 0.55, 10), material('#2f5a45'), [x, 2.5, z])
    umbrella.castShadow = true
    addMesh(group, new THREE.CylinderGeometry(0.45, 0.45, 0.08, 16), material('#e9dcc6'), [x, 0.78, z])
    addMesh(group, new THREE.CylinderGeometry(0.06, 0.06, 0.76, 8), material('#8a7561'), [x, 0.38, z])
    for (const side of [-1, 1]) {
      addBox(group, [0.38, 0.06, 0.38], '#c8a97d', [x + side * 0.78, 0.45, z])
      addBox(group, [0.38, 0.5, 0.06], '#c8a97d', [x + side * 0.95, 0.7, z])
    }
  }
  // 門前石階。
  addBox(group, [4.2, 0.16, 1.1], '#d3c6b0', [0, 0.08, 3.4])
  return group
}

function buildHomes() {
  HOME_LAYOUT.forEach(cfg => {
    const { x, z } = cfg
    const house = makeHouse(cfg)
    house.position.set(x, 0, z)
    house.rotation.y = cfg.yaw
    scene.add(house)
    registerPoi(house, { name: cfg.label, category: '住宅', type: 'home', focusDistance: 11, focusY: cfg.h * 0.72 })
    const door = new THREE.Vector3(0, 0, cfg.d / 2 + 1.35).applyAxisAngle(new THREE.Vector3(0, 1, 0), cfg.yaw)
    house.userData.poi.routePoint = { x: x + door.x, z: z + door.z }
    homes.push({ ...cfg, group: house, position: new THREE.Vector3(x, 0, z), door: new THREE.Vector3(x + door.x, 0, z + door.z) })
  })
}

function buildParkingLots() {
  const stallMarkers = []
  for (const side of [-1, 1]) {
    const lot = addStreetPlane(14, 16, side * 19, 0, textures.asphalt)
    lot.position.y = -0.025
    addStreetPlane(1.7, 4.4, side * 26.1, 0, textures.asphalt).position.y = 0.005
    addInstancedBoxes(scene, [14, 0.14, 0.22], '#c7bda9', [
      [side * 19, 0.075, -7.9, 0], [side * 19, 0.075, 7.9, 0]
    ])
    addInstancedBoxes(scene, [0.22, 0.14, 16], '#c7bda9', [
      [side * 12.1, 0.075, 0, 0], [side * 25.9, 0.075, 0, 0]
    ])
    for (let column = 0; column <= 4; column += 1) {
      const x = side * (14.1 + column * 2.8)
      for (const z of [-4.5, 4.5]) stallMarkers.push([x, 0.055, z, 0])
    }
    for (let column = 0; column < 4; column += 1) {
      for (const z of [-4.5, 4.5]) parkingSlots.push({ x: side * (15.5 + column * 2.8), z, side })
    }
    addBox(scene, [0.14, 2.2, 0.14], '#59654c', [side * 12.8, 1.1, 0])
    const sign = remember(new THREE.Mesh(new THREE.PlaneGeometry(0.75, 0.8), material('#ffffff', { map: signTexture('P') })))
    sign.position.set(side * 12.7, 2.0, 0.5)
    sign.rotation.y = side < 0 ? Math.PI : 0
    scene.add(sign)
    const parkingPoi = new THREE.Group()
    parkingPoi.position.set(side * 19, 0, 0)
    const hitMaterial = new THREE.MeshBasicMaterial({ color: '#ffffff', transparent: true, opacity: 0, colorWrite: false, depthWrite: false, side: THREE.DoubleSide })
    disposableMaterials.add(hitMaterial)
    const hitTarget = remember(new THREE.Mesh(new THREE.BoxGeometry(14, 0.45, 16), hitMaterial))
    hitTarget.position.y = 0.28
    parkingPoi.add(hitTarget)
    scene.add(parkingPoi)
    registerPoi(parkingPoi, { name: side < 0 ? '西側居民停車場' : '東側居民停車場', category: '設施', type: 'parking', focusDistance: 21, focusY: 0.4 })
  }
  addInstancedBoxes(scene, [0.07, 0.045, 4.6], '#f7f3e7', stallMarkers)

  // 每戶門前接上小型車道，居民汽車由此駛向路口，再轉入停車場。
  homes.forEach(home => {
    const roadZ = Math.sign(home.position.z) * 10
    const length = Math.abs(home.door.z - roadZ) + 0.7
    addStreetPlane(2.3, length, home.position.x, (home.door.z + roadZ) / 2, textures.paving).position.y = 0.005
  })
}

const bikeAssets = { geometries: null, materials: null }
function prepareBikeAssets() {
  if (bikeAssets.geometries) return
  bikeAssets.geometries = {
    wheel: new THREE.TorusGeometry(0.34, 0.035, 6, 16),
    rod: new THREE.CylinderGeometry(0.022, 0.022, 1, 5),
    post: new THREE.CylinderGeometry(0.035, 0.04, 0.58, 6),
    rack: new THREE.CylinderGeometry(0.035, 0.035, 0.82, 6),
    body: new THREE.BoxGeometry(4.35, 1.9, 3.65),
    roof: new THREE.ConeGeometry(2.65, 0.95, 4),
    seat: new THREE.BoxGeometry(0.11, 0.06, 0.24),
    shopSign: new THREE.PlaneGeometry(1.78, 0.34),
    shopFascia: new THREE.BoxGeometry(1.9, 0.38, 0.12),
    shopWindow: new THREE.BoxGeometry(0.72, 0.82, 0.08),
    shopDoor: new THREE.BoxGeometry(0.58, 1.35, 0.09)
  }
  Object.values(bikeAssets.geometries).forEach(geometry => disposableGeometries.add(geometry))
  bikeAssets.materials = {
    rubber: material('#303334', { roughness: 0.84 }), frame: material('#f2ca3d', { metalness: 0.12, roughness: 0.45 }),
    white: material('#f4f0e6', { roughness: 0.65 }), metal: material('#64716c', { metalness: 0.55, roughness: 0.4 }),
    lamp: material('#fff8d5', { emissive: '#f8d65d', emissiveIntensity: 0.35 }),
    houseWall: material('#f1e1c8', { map: textures.plasterCream, roughness: 0.92 }),
    brickWall: material('#c88969', { map: textures.brickRed, roughness: 0.92 }),
    tileRoof: material('#ffffff', { map: textures.roofRed, roughness: 0.86 }),
    slateRoof: material('#66727c', { map: textures.roofSlate, roughness: 0.86 }),
    window: material('#a8c7cc', { roughness: 0.3, metalness: 0.15, emissive: '#496d73', emissiveIntensity: 0.1 }),
    trim: material('#f8f0e3', { roughness: 0.75 }),
    sign: material('#ffffff', { map: canvasTexture(384, 96, (ctx, w, h) => {
      ctx.fillStyle = '#315e4b'; ctx.fillRect(0, 0, w, h)
      ctx.fillStyle = '#fff4d8'; ctx.font = 'bold 54px sans-serif'; ctx.textAlign = 'center'; ctx.textBaseline = 'middle'; ctx.fillText('街角小舖', w / 2, h / 2)
    }), roughness: 0.7 }),
    fascia: material('#315e4b', { roughness: 0.72 })
  }
}
function sharedMesh(parent, geometry, meshMaterial, position, rotation = null) {
  const mesh = remember(new THREE.Mesh(geometry, meshMaterial))
  mesh.position.copy(position)
  if (rotation) mesh.rotation.set(...rotation)
  mesh.castShadow = true
  mesh.receiveShadow = true
  parent.add(mesh)
  return mesh
}
function bikeBar(parent, a, b, color = bikeAssets.materials.frame) {
  const start = new THREE.Vector3(...a), end = new THREE.Vector3(...b)
  const mesh = sharedMesh(parent, bikeAssets.geometries.rod, color, start.clone().add(end).multiplyScalar(0.5))
  const direction = end.clone().sub(start)
  mesh.scale.y = direction.length()
  mesh.quaternion.setFromUnitVectors(new THREE.Vector3(0, 1, 0), direction.normalize())
  return mesh
}
function addBikeModel(parent, position = [0, 0, 0], scale = 1) {
  const bike = new THREE.Group()
  bike.position.set(...position)
  bike.scale.setScalar(scale)
  const assets = bikeAssets
  for (const z of [-0.52, 0.52]) {
    const wheel = sharedMesh(bike, assets.geometries.wheel, assets.materials.rubber, new THREE.Vector3(0, 0.38, z))
    wheel.rotation.y = Math.PI / 2
  }
  // 共用圓管幾何形成黃色車架、白色前叉／把手與座墊，避免每台車重複分配幾何。
  bikeBar(bike, [0, 0.38, -0.52], [0, 0.48, 0.05])
  bikeBar(bike, [0, 0.48, 0.05], [0, 0.38, 0.52])
  bikeBar(bike, [0, 0.38, -0.52], [0, 0.78, -0.42])
  bikeBar(bike, [0, 0.78, -0.42], [0, 0.48, 0.05])
  bikeBar(bike, [0, 0.48, 0.05], [0, 0.78, 0.42], assets.materials.white)
  bikeBar(bike, [0, 0.78, 0.42], [0, 0.38, 0.52], assets.materials.white)
  bikeBar(bike, [0, 0.78, 0.42], [0, 0.93, 0.58], assets.materials.frame)
  bikeBar(bike, [0, 0.78, -0.42], [0, 0.88, -0.58], assets.materials.white)
  sharedMesh(bike, assets.geometries.seat, assets.materials.rubber, new THREE.Vector3(0, 0.82, -0.45))
  parent.add(bike)
  return bike
}
function buildLowRiseShops() {
  prepareBikeAssets()
  const shops = [
    { x: -32, z: -16, name: '巷口紅磚雜貨店', wall: 'brickWall', roof: 'tileRoof', sign: '雜貨' },
    { x: 32, z: -16, name: '木窗街角咖啡屋', wall: 'houseWall', roof: 'slateRoof', sign: '咖啡' },
    { x: 0, z: 33, name: '暖陽柑仔店', wall: 'houseWall', roof: 'tileRoof', sign: '柑仔' }
  ]
  shops.forEach((cfg, index) => {
    const root = new THREE.Group()
    root.position.set(cfg.x, 0, cfg.z)
    const body = sharedMesh(root, bikeAssets.geometries.body, bikeAssets.materials[cfg.wall], new THREE.Vector3(0, 0.95, 0))
    body.castShadow = true
    const roof = sharedMesh(root, bikeAssets.geometries.roof, bikeAssets.materials[cfg.roof], new THREE.Vector3(0, 2.28, 0))
    roof.scale.set(1, 0.75, 0.82)
    roof.rotation.y = Math.PI / 4
    sharedMesh(root, bikeAssets.geometries.shopFascia, bikeAssets.materials.fascia, new THREE.Vector3(0, 1.54, 1.84))
    const sign = sharedMesh(root, bikeAssets.geometries.shopSign, bikeAssets.materials.sign, new THREE.Vector3(0, 1.54, 1.91))
    sign.renderOrder = 2
    for (const x of [-1.25, 1.25]) sharedMesh(root, bikeAssets.geometries.shopWindow, bikeAssets.materials.window, new THREE.Vector3(x, 1.05, 1.84))
    sharedMesh(root, bikeAssets.geometries.shopDoor, bikeAssets.materials.trim, new THREE.Vector3(0, 0.67, 1.86))
    scene.add(root)
    const roadZ = cfg.z < 0 ? -28 : 28
    registerPoi(root, { name: cfg.name, category: '商業', type: 'shop', focusDistance: 12, focusY: 1.5, routePoint: { x: cfg.x, z: roadZ + (cfg.z < 0 ? 2.4 : -2.4) }, travelerIndex: [1, 7, 12][index] })
  })
}
function buildBikeShareStation() {
  prepareBikeAssets()
  const root = new THREE.Group()
  root.position.set(-6.6, 0, 16.6)
  const rail = bikeAssets.materials.metal
  for (let i = 0; i < 4; i += 1) {
    const z = -1.35 + i * 0.9
    sharedMesh(root, bikeAssets.geometries.post, rail, new THREE.Vector3(0, 0.29, z))
    sharedMesh(root, bikeAssets.geometries.rack, rail, new THREE.Vector3(-0.22, 0.42, z))
    if (i < 3) {
      const bike = addBikeModel(root, [0.48, 0.02, z], 0.72)
      bike.rotation.y = Math.PI / 2
    }
  }
  const stationSign = sharedMesh(root, new THREE.BoxGeometry(1.15, 0.92, 0.14), bikeAssets.materials.frame, new THREE.Vector3(-0.6, 1.15, -1.8))
  stationSign.rotation.y = -0.22
  const hit = sharedMesh(root, new THREE.BoxGeometry(2.4, 1.8, 4.4), new THREE.MeshBasicMaterial({ transparent: true, opacity: 0, colorWrite: false, depthWrite: false, side: THREE.DoubleSide }), new THREE.Vector3(0, 0.85, 0))
  scene.add(root)
  registerPoi(root, { name: '幸福食光公共自行車站', category: '交通設施', type: 'bikeStation', focusDistance: 9, focusY: 1.0, routePoint: { x: -6.6, z: 14.2 } })
}
function cyclistWaitsAtRed(person, time) {
  const xAxis = [-10, 10].find(axis => Math.abs(person.position.x - axis) < 2.2)
  const zAxis = [-10, 10].find(axis => Math.abs(person.position.z - axis) < 2.2)
  if (xAxis === undefined || zAxis === undefined) return false
  const signal = trafficSignals.find(item => Math.abs(item.root.position.x - xAxis * 1.3) < 0.2 && Math.abs(item.root.position.z - zAxis * 1.3) < 0.2)
  if (!signal) return false
  const active = (Math.floor(time / 7000) % 3 + signal.phaseOffset / 6) % 3
  return active === 0
}
function makePerson(color, moodIndex = 0) {
  const group = new THREE.Group()
  const outfit = material(color)
  const trousers = material('#465a52')
  const skin = material('#efc39c')
  const head = new THREE.Group()
  head.position.set(0, 1.66, 0)
  addMesh(head, new THREE.SphereGeometry(0.21, 16, 12), skin, [0, 0, 0])
  const face = new THREE.Mesh(faceGeometry, faceMaterials[MOOD_FACE_INDEX[moodIndex % MOOD_FACE_INDEX.length]])
  face.position.set(0, 0, 0.222)
  face.renderOrder = 3
  face.castShadow = false
  face.receiveShadow = false
  face.userData.moodMaterial = face.material
  head.add(face)
  group.add(head)
  const billboard = new THREE.Sprite(new THREE.SpriteMaterial({ map: emojiTexture(MOODS[moodIndex % MOODS.length].emoji), transparent: true, depthWrite: false, sizeAttenuation: true }))
  billboard.position.set(0, 2.25, 0)
  billboard.scale.set(0.5, 0.5, 1)
  billboard.visible = false
  billboard.renderOrder = 4
  disposableMaterials.add(billboard.material)
  group.add(billboard)
  addMesh(group, new THREE.CylinderGeometry(0.2, 0.28, 0.66, 8), outfit, [0, 1.16, 0])
  const limbs = []
  for (const side of [-1, 1]) {
    const leg = new THREE.Group()
    leg.position.set(side * 0.12, 0.86, 0)
    addMesh(leg, new THREE.BoxGeometry(0.15, 0.55, 0.18), trousers, [0, -0.26, 0])
    group.add(leg)
    limbs.push(leg)
    const arm = new THREE.Group()
    arm.position.set(side * 0.25, 1.4, 0)
    addMesh(arm, new THREE.BoxGeometry(0.13, 0.45, 0.15), outfit, [0, -0.19, 0])
    group.add(arm)
    limbs.push(arm)
  }
  group.userData.limbs = limbs
  group.userData.face = face
  group.userData.moodIndex = moodIndex
  group.userData.billboard = billboard
  group.userData.jumpTimer = 0
  group.userData.expressionTimer = 0
  group.userData.reactionTimer = 0
  group.userData.lookAtCameraTimer = 0
  group.userData.emotionPhase = Math.random() * Math.PI * 2
  group.traverse(child => {
    if (child.isMesh) {
      child.castShadow = false
      child.receiveShadow = false
    }
  })
  return group
}

function setupWalker(person, index) {
  const info = RESIDENTS[index % RESIDENTS.length]
  const home = homes[info.home]
  const jitter = ((index % 5) - 2) * 0.24
  const startDoor = home.door.clone()
  startDoor.x += jitter
  const sx = Math.sign(home.position.x) || 1
  const sz = Math.sign(home.position.z) || 1
  const destinationPoi = poiRoots.find(root => root.userData.poi?.travelerIndex === index)
  const destination = destinationPoi ? destinationPoi.userData.poi.routePoint : { x: jitter * 0.35, z: 4.05 }
  const path = info.cyclist ? [
    startDoor,
    new THREE.Vector3(startDoor.x, 0, sz * 12.4),
    new THREE.Vector3(sx * 10.0, 0, sz * 12.4),
    new THREE.Vector3(sx * 10.0, 0, sz * 10.0),
    new THREE.Vector3(sx * 6.5 + jitter, 0, sz * 7.0),
    new THREE.Vector3(sx * 4.2 + jitter, 0, 4.9), new THREE.Vector3(destination.x, 0, destination.z)
  ] : destinationPoi ? [
    startDoor, new THREE.Vector3(startDoor.x, 0, sz * 12.4),
    new THREE.Vector3(destination.x, 0, sz * 12.4), new THREE.Vector3(destination.x, 0, destination.z)
  ] : [
    startDoor, new THREE.Vector3(startDoor.x, 0, sz * 12.4),
    new THREE.Vector3(sx * 13.0 + jitter, 0, sz * 7.0),
    new THREE.Vector3(sx * 6.5 + jitter, 0, sz * 7.0),
    new THREE.Vector3(sx * 4.2 + jitter, 0, 4.9), new THREE.Vector3(destination.x, 0, destination.z)
  ]
  const segments = []
  let total = 0
  for (let i = 0; i < path.length - 1; i += 1) {
    const length = path[i].distanceTo(path[i + 1])
    segments.push(length)
    total += length
  }
  person.userData.residentId = index
  person.userData.walk = {
    path,
    segments,
    total,
    distance: 0,
    direction: 1,
    dwell: (index % 4) * 0.28,
    speed: info.cyclist ? 0.62 : 1.05 + (index % 3) * 0.14,
    destinationPoi: destinationPoi?.userData.poi.name || '幸福食光餐廳'
  }
  if (info.cyclist) {
    person.userData.isCyclist = true
    addBikeModel(person, [0, 0.03, -0.28], 0.95)
  }
  person.position.copy(path[0])
}

function setPedestrianCount(count) {
  while (pedestrians.length < RESIDENTS.length) {
    const index = pedestrians.length
    const info = RESIDENTS[index % RESIDENTS.length]
    const person = makePerson(info.outfit, info.mood)
    person.scale.setScalar(0.86)
    setupWalker(person, index)
    person.visible = false
    scene.add(person)
    pedestrians.push(person)
  }
  pedestrians.forEach((person, index) => {
    const shouldShow = (index < count || RESIDENTS[index]?.cyclist || index === selectedResidentId.value) && layerState.value.residents
    if (shouldShow && !person.visible) {
      const walk = person.userData.walk
      walk.distance = 0
      walk.direction = 1
      walk.dwell = (index % 4) * 0.28
      person.position.copy(walk.path[0])
    }
    person.visible = shouldShow
  })
  if (selectedResidentId.value !== null && selectedResidentId.value >= count) selectedResidentId.value = null
}

function makeCar(color) {
  const group = new THREE.Group()
  addBox(group, [1.7, 0.5, 0.9], color, [0, 0.44, 0], { metalness: 0.45, roughness: 0.35 })
  addBox(group, [0.9, 0.45, 0.72], '#b9d4d6', [0.04, 0.86, 0], { roughness: 0.2, metalness: 0.3 })
  for (const x of [-0.5, 0.5]) for (const z of [-0.48, 0.48]) {
    addMesh(group, new THREE.CylinderGeometry(0.17, 0.17, 0.13, 12), material('#1f2427'), [x, 0.21, z], [Math.PI / 2, 0, 0])
  }
  group.traverse(child => { if (child.isMesh) child.castShadow = true })
  return group
}

function buildCommuterCars() {
  const carColors = ['#c56b52', '#6f8fa6', '#d4a34f', '#62836f', '#8a78a9', '#be7d8b', '#7897a8', '#b68152']
  homes.forEach((home, index) => {
    const side = Math.sign(home.position.x) || 1
    const slotX = side * (Math.abs(home.position.x) < 19 ? 15.5 : 23.9)
    const slotZ = Math.sign(home.position.z) * 4.5
    const parkingSpot = parkingSlots.find(slot => Math.abs(slot.x - slotX) < 0.01 && Math.abs(slot.z - slotZ) < 0.01)
    const destination = parkingSpot || { x: slotX, z: slotZ }
    const roadZ = Math.sign(home.position.z) * 10
    const outbound = [
      home.door.clone(),
      new THREE.Vector3(home.door.x, 0, roadZ),
      new THREE.Vector3(side * 28, 0, roadZ),
      new THREE.Vector3(side * 28, 0, 0),
      new THREE.Vector3(destination.x, 0, 0),
      new THREE.Vector3(destination.x, 0, destination.z)
    ]
    const returnPath = [...outbound].reverse()
    const car = makeCar(carColors[index % carColors.length])
    car.position.copy(outbound[0])
    const firstDirection = new THREE.Vector3().subVectors(outbound[1], outbound[0])
    car.rotation.y = Math.atan2(firstDirection.z, firstDirection.x)
    car.userData.commute = {
      outbound,
      returnPath,
      currentPath: outbound,
      total: outbound.slice(1).reduce((sum, point, index) => sum + point.distanceTo(outbound[index]), 0),
      distance: 0,
      state: 'outbound',
      wait: index * 0.8,
      dwell: 0,
      speed: 2.8 + (index % 3) * 0.25, safeSpeed: 2.8 + (index % 3) * 0.25
    }
    scene.add(car)
    commuterCars.push(car)
  })
}

function poseCarOnPath(car, path, distance) {
  let remaining = distance
  for (let index = 0; index < path.length - 1; index += 1) {
    const start = path[index]
    const end = path[index + 1]
    const length = start.distanceTo(end)
    if (remaining <= length || index === path.length - 2) {
      const t = length ? Math.min(1, remaining / length) : 0
      car.position.copy(start).lerp(end, t)
      car.position.y = 0.04
      car.rotation.y = Math.atan2(end.z - start.z, end.x - start.x)
      return
    }
    remaining -= length
  }
}

function obstacleAhead(car, lookAhead = 3.8) {
  const forward = new THREE.Vector3(Math.cos(car.rotation.y), 0, Math.sin(car.rotation.y))
  const origin = car.position
  for (const person of pedestrians) {
    if (!person.visible) continue
    const delta = new THREE.Vector3().subVectors(person.position, origin); delta.y = 0
    const along = delta.dot(forward)
    if (along > 0.35 && along < lookAhead && delta.length() < 2.5) return true
  }
  for (const other of [...commuterCars, ...cars]) {
    if (other === car || !other.visible) continue
    const delta = new THREE.Vector3().subVectors(other.position, origin); delta.y = 0
    const along = delta.dot(forward)
    if (along > 0.5 && along < lookAhead + 1.5 && delta.length() < 3.2) return true
  }
  // 車道與斑馬線相交；只在車輛即將進入路口時檢查附近行人，並於紅燈前煞停。
  const crossings = [-10, 10]
  const nearCrossing = crossings.some(axis => Math.abs(origin.x - axis) < 4.6 && Math.abs(origin.z - axis) < 4.6)
  if (nearCrossing) {
    const pedestrianCrossing = pedestrians.some(person => person.visible && Math.abs(person.position.x - origin.x) < 4.2 && Math.abs(person.position.z - origin.z) < 4.2)
    const activeSignal = Math.floor(performance.now() / 7000) % 3
    if (pedestrianCrossing || activeSignal === 0) return true
  }
  return false
}
function updateCommuterCars(dt) {
  commuterCars.forEach(car => {
    const trip = car.userData.commute
    if (trip.wait > 0) {
      trip.wait -= dt
      return
    }
    if (trip.dwell > 0) {
      trip.dwell -= dt
      if (trip.dwell <= 0) {
        if (trip.state === 'parked') {
          trip.state = 'returning'
          trip.currentPath = trip.returnPath
          trip.distance = 0
        } else if (trip.state === 'home') {
          trip.state = 'outbound'
          trip.currentPath = trip.outbound
          trip.distance = 0
        }
      }
      return
    }
    const blocked = obstacleAhead(car, 4.1)
    trip.safeSpeed = THREE.MathUtils.damp(trip.safeSpeed ?? trip.speed, blocked ? 0 : trip.speed, blocked ? 8 : 2.4, dt)
    if (trip.safeSpeed < 0.035) return
    trip.distance += trip.safeSpeed * dt
    if (trip.distance >= trip.total) {
      trip.distance = trip.total
      poseCarOnPath(car, trip.currentPath, trip.distance)
      if (trip.state === 'outbound') {
        trip.state = 'parked'
        trip.dwell = 18 + (commuterCars.indexOf(car) % 4) * 4
      } else {
        trip.state = 'home'
        trip.dwell = 8 + (commuterCars.indexOf(car) % 3) * 3
      }
      return
    }
    poseCarOnPath(car, trip.currentPath, trip.distance)
  })
}

const CAR_ROUTES = [
  [new THREE.Vector3(-10, 0, -10), new THREE.Vector3(10, 0, -10), new THREE.Vector3(10, 0, 10), new THREE.Vector3(-10, 0, 10)],
  [new THREE.Vector3(-28, 0, 28), new THREE.Vector3(28, 0, 28), new THREE.Vector3(28, 0, -28), new THREE.Vector3(-28, 0, -28)]
]
function placeCarOnRoute(car, time, dt = 0.016) {
  const route = car.userData.route
  const lengths = route.map((point, index) => point.distanceTo(route[(index + 1) % route.length]))
  const perimeter = lengths.reduce((sum, length) => sum + length, 0)
  const blocked = obstacleAhead(car, 4.2)
  car.userData.motionSpeed = THREE.MathUtils.damp(car.userData.motionSpeed ?? car.userData.speed, blocked ? 0 : car.userData.speed, blocked ? 7 : 1.8, dt)
  car.userData.routeDistance = ((car.userData.routeDistance || car.userData.phase * perimeter) + car.userData.motionSpeed * 60 * dt) % perimeter
  let distance = car.userData.routeDistance
  for (let index = 0; index < route.length; index += 1) {
    const length = lengths[index]
    if (distance <= length || index === route.length - 1) {
      const start = route[index]
      const end = route[(index + 1) % route.length]
      const t = distance / length
      car.position.copy(start).lerp(end, t)
      car.position.y = 0.04
      car.rotation.y = Math.atan2(end.z - start.z, end.x - start.x)
      return
    }
    distance -= length
  }
}

function sampleWalk(walk, distance) {
  let remaining = distance
  for (let i = 0; i < walk.segments.length; i += 1) {
    const length = walk.segments[i] || 0.0001
    if (remaining <= length || i === walk.segments.length - 1) {
      const t = Math.min(1, Math.max(0, remaining / length))
      const start = walk.path[i]
      const end = walk.path[i + 1]
      return { position: start.clone().lerp(end, t), direction: new THREE.Vector3().subVectors(end, start).normalize() }
    }
    remaining -= length
  }
  return { position: walk.path[walk.path.length - 1].clone(), direction: new THREE.Vector3(0, 0, -1) }
}
function dampAngle(current, target, factor) {
  let delta = target - current
  while (delta > Math.PI) delta -= Math.PI * 2
  while (delta < -Math.PI) delta += Math.PI * 2
  return current + delta * Math.min(1, factor)
}

function setRayFromEvent(event) {
  if (!renderer || !camera) return
  const rect = renderer.domElement.getBoundingClientRect()
  pointer.x = ((event.clientX - rect.left) / rect.width) * 2 - 1
  pointer.y = -((event.clientY - rect.top) / rect.height) * 2 + 1
  raycaster.setFromCamera(pointer, camera)
}
function findAncestorWith(object, key) {
  let target = object
  while (target && target.userData[key] === undefined) target = target.parent
  return target || null
}
function findPoiAtPointer(event) {
  if (!layerState.value.buildings) return null
  setRayFromEvent(event)
  const hits = raycaster.intersectObjects(poiRoots.filter(root => root.visible), true)
  for (const hit of hits) {
    const root = findAncestorWith(hit.object, 'poi')
    if (root) return root
  }
  return null
}
function findResidentAtPointer(event) {
  setRayFromEvent(event)
  const hits = raycaster.intersectObjects(pedestrians.filter(person => person.visible), true)
  return hits.length ? findAncestorWith(hits[0].object, 'residentId') : null
}
function setHoveredPoi(root) {
  if (hoveredPoiRoot === root) return
  if (hoveredPoiRoot) {
    hoveredPoiRoot.position.y = hoveredPoiRoot.userData.poiBaseY
    hoveredPoiRoot.scale.copy(hoveredPoiRoot.userData.poiBaseScale)
    hoveredPoiRoot.userData.poiOutline.visible = false
  }
  hoveredPoiRoot = root
  if (root) {
    root.position.y = root.userData.poiBaseY + 0.08
    root.scale.copy(root.userData.poiBaseScale).multiplyScalar(1.025)
    root.userData.poiOutline.visible = true
    root.userData.poiOutline.box.setFromObject(root)
    root.userData.poiOutline.updateMatrixWorld(true)
  }
}
function setHoveredResident(id) {
  if (hoveredResidentId === id) return
  const previous = pedestrians.find(person => person.userData.residentId === hoveredResidentId)
  if (previous && previous.userData.reactionTimer <= 0) previous.userData.billboard.visible = false
  hoveredResidentId = id
  const current = pedestrians.find(person => person.userData.residentId === id)
  if (current) current.userData.billboard.visible = true
}
function getPoiWorldPoint(root) {
  const world = root.getWorldPosition(new THREE.Vector3())
  return { x: world.x, z: world.z, y: world.y }
}
function getPoiRoutePoint(root) {
  const data = root.userData.poi
  const world = getPoiWorldPoint(root)
  const access = data.routePoint || world
  return { x: access.x, z: access.z, label: data.name }
}
function animateCameraToPoi(root) {
  if (!camera || !controls) return
  const center = getPoiWorldPoint(root)
  const target = new THREE.Vector3(center.x, root.userData.poi.focusY ?? center.y + 1.8, center.z)
  const rightOffset = new THREE.Vector3(1, 0, 0).multiplyScalar(-2.4)
  target.add(rightOffset)
  const direction = new THREE.Vector3(1, 1.05, 1.15).normalize()
  cameraFlight = {
    fromCamera: camera.position.clone(), toCamera: target.clone().addScaledVector(direction, root.userData.poi.focusDistance || 14),
    fromTarget: controls.target.clone(), toTarget: target, elapsed: 0, duration: 1.35
  }
}
function selectPoi(root) {
  followCamera.value = false
  followTargetId = null
  if (!root) return
  setHoveredPoi(root)
  selectedPoiRoot = root
  const point = getPoiWorldPoint(root)
  const data = root.userData.poi
  activePoi.value = { name: data.name, category: data.category, type: data.type, x: point.x, z: point.z }
  selectedResidentId.value = null
  animateCameraToPoi(root)
}

const ROAD_AXIS = [-28, -10, 10, 28]
function snapRoadPoint(point) {
  const nearest = value => ROAD_AXIS.reduce((best, candidate) => Math.abs(candidate - value) < Math.abs(best - value) ? candidate : best, ROAD_AXIS[0])
  return { x: nearest(point.x), z: nearest(point.z) }
}
function getGroundPoint(event) {
  setRayFromEvent(event)
  const point = raycaster.ray.intersectPlane(new THREE.Plane(new THREE.Vector3(0, 1, 0), -0.08), new THREE.Vector3())
  return point ? snapRoadPoint(point) : null
}
function disposeNavigationRoute() {
  if (!routeGroup) return
  scene.remove(routeGroup)
  routeGroup.traverse(object => {
    object.geometry?.dispose()
    if (object.material) (Array.isArray(object.material) ? object.material : [object.material]).forEach(item => item.dispose())
  })
  routeGroup = null
  routeMarker = null
  routePins.length = 0
  routePoints = []
  routeTotalLength = 0
}
function buildRoutePoints(start, end) {
  const startRoad = snapRoadPoint(start)
  const endRoad = snapRoadPoint(end)
  const points = [
    new THREE.Vector3(start.x, 0.18, start.z),
    new THREE.Vector3(start.x, 0.18, startRoad.z),
    new THREE.Vector3(startRoad.x, 0.18, startRoad.z),
    new THREE.Vector3(endRoad.x, 0.18, startRoad.z),
    new THREE.Vector3(endRoad.x, 0.18, endRoad.z),
    new THREE.Vector3(end.x, 0.18, endRoad.z),
    new THREE.Vector3(end.x, 0.18, end.z)
  ]
  return points.filter((point, index) => index === 0 || point.distanceTo(points[index - 1]) > 0.05)
}
function createNavigationRoute(start, end) {
  if (!scene) return
  disposeNavigationRoute()
  routePoints = buildRoutePoints(start, end)
  routeTotalLength = routePoints.slice(1).reduce((sum, point, index) => sum + point.distanceTo(routePoints[index]), 0)
  if (routeTotalLength < 0.1) return
  routeGroup = new THREE.Group()
  const geometry = new THREE.BufferGeometry().setFromPoints(routePoints)
  const line = new THREE.Line(geometry, new THREE.LineDashedMaterial({ color: '#e4a73d', dashSize: 0.9, gapSize: 0.5, transparent: true, opacity: 0.98, depthWrite: false }))
  line.computeLineDistances()
  routeGroup.add(line)
  routeMarker = new THREE.Mesh(new THREE.SphereGeometry(0.2, 12, 10), new THREE.MeshBasicMaterial({ color: '#fff4ad', toneMapped: false }))
  routeGroup.add(routeMarker)
  routePins.length = 0
  const startPin = new THREE.Mesh(new THREE.SphereGeometry(0.38, 18, 14), new THREE.MeshStandardMaterial({ color: '#829b83', emissive: '#526b54', emissiveIntensity: 0.28, roughness: 0.35 }))
  startPin.position.set(start.x, 1.15, start.z); startPin.userData.baseY = 1.15
  const endPin = new THREE.Mesh(new THREE.ConeGeometry(0.34, 0.95, 18), new THREE.MeshStandardMaterial({ color: '#df8065', emissive: '#9a4939', emissiveIntensity: 0.24, roughness: 0.38 }))
  endPin.rotation.z = Math.PI; endPin.position.set(end.x, 1.35, end.z); endPin.userData.baseY = 1.35
  routeGroup.add(startPin, endPin); routePins.push(startPin, endPin)
  scene.add(routeGroup)
  routeGroup.visible = layerState.value.navigation
  navigationInfo.value = {
    start: start.label || '起點', end: end.label || '目的地',
    distance: Math.round(routeTotalLength), minutes: Math.max(1, Math.ceil(routeTotalLength / 78))
  }
  selectedResidentId.value = null
  navigationStartPoint.value = null
  navigationMode.value = false
}
function navigateToActivePoi() {
  if (!selectedPoiRoot || !activePoi.value) return
  const target = getPoiRoutePoint(selectedPoiRoot)
  const restaurant = poiRoots.find(root => root.userData.poi.type === 'restaurant')
  let origin
  if (selectedPoiRoot === restaurant) {
    const home = poiRoots.find(root => root.userData.poi.type === 'home')
    origin = home ? getPoiRoutePoint(home) : { x: -22, z: -16, label: '晴光小屋' }
  } else {
    origin = restaurant ? getPoiRoutePoint(restaurant) : { x: 0, z: 4.5, label: '幸福食光餐廳' }
  }
  createNavigationRoute(origin, target)
}
function toggleNavigationMode() {
  navigationMode.value = !navigationMode.value
  navigationStartPoint.value = null
  navigationInfo.value = null
  activePoi.value = null
  selectedPoiRoot = null
  disposeNavigationRoute()
}
function clearNavigation() {
  navigationInfo.value = null
  navigationStartPoint.value = null
  navigationMode.value = false
  disposeNavigationRoute()
}
function handleNavigationClick(event) {
  const poi = findPoiAtPointer(event)
  const point = poi ? getPoiRoutePoint(poi) : getGroundPoint(event)
  if (!point) return
  if (poi) setHoveredPoi(poi)
  if (!navigationStartPoint.value) {
    navigationStartPoint.value = { ...point, label: point.label || '自選起點' }
  } else {
    createNavigationRoute(navigationStartPoint.value, { ...point, label: point.label || '自選終點' })
  }
}

function sampleRoute(distance) {
  let remaining = distance
  for (let index = 0; index < routePoints.length - 1; index += 1) {
    const start = routePoints[index]
    const end = routePoints[index + 1]
    const length = start.distanceTo(end)
    if (remaining <= length || index === routePoints.length - 2) return start.clone().lerp(end, length ? Math.min(1, remaining / length) : 0)
    remaining -= length
  }
  return routePoints.at(-1)
}

function interpolateLighting(minutes) {
  const frames = [
    { minute: 0, top: '#182845', bottom: '#758198', sun: '#9ab1d5', fog: '#8995a2', sunI: 0.48, hemiI: 0.72, exposure: 0.9, night: 1 },
    { minute: 330, top: '#344c70', bottom: '#e8b98d', sun: '#ffae69', fog: '#d6c6ae', sunI: 0.95, hemiI: 0.95, exposure: 0.98, night: 0.25 },
    { minute: 480, top: '#65a4d3', bottom: '#e7f2f8', sun: '#fff0d1', fog: '#e3edf1', sunI: 1.65, hemiI: 1.28, exposure: 1.03, night: 0 },
    { minute: 720, top: '#3989ca', bottom: '#dceefa', sun: '#fff6df', fog: '#e2eef3', sunI: 2.25, hemiI: 1.48, exposure: 1.05, night: 0 },
    { minute: 1020, top: '#54789e', bottom: '#efb181', sun: '#ff9857', fog: '#d9c5ae', sunI: 1.2, hemiI: 1.0, exposure: 1, night: 0.18 },
    { minute: 1080, top: '#1c3154', bottom: '#707f99', sun: '#b4c7e8', fog: '#7d899b', sunI: 0.62, hemiI: 0.78, exposure: 0.92, night: 1 },
    { minute: 1439, top: '#182845', bottom: '#758198', sun: '#9ab1d5', fog: '#8995a2', sunI: 0.48, hemiI: 0.72, exposure: 0.9, night: 1 }
  ]
  const nextIndex = frames.findIndex(frame => frame.minute >= minutes)
  const right = frames[Math.max(1, nextIndex)]
  const left = frames[Math.max(0, nextIndex - 1)]
  const mix = THREE.MathUtils.clamp((minutes - left.minute) / Math.max(1, right.minute - left.minute), 0, 1)
  const color = key => new THREE.Color(left[key]).lerp(new THREE.Color(right[key]), mix)
  const value = key => THREE.MathUtils.lerp(left[key], right[key], mix)
  return { top: color('top'), bottom: color('bottom'), sun: color('sun'), fog: color('fog'), sunI: value('sunI'), hemiI: value('hemiI'), exposure: value('exposure'), night: value('night') }
}
function updateTimeOfDay() {
  const lighting = interpolateLighting(timelineMinutes.value)
  if (skyMaterialRef) {
    skyMaterialRef.uniforms.topColor.value.copy(lighting.top)
    skyMaterialRef.uniforms.bottomColor.value.copy(lighting.bottom)
  }
  if (scene?.fog) scene.fog.color.copy(lighting.fog)
  if (hemiLight) hemiLight.intensity = lighting.hemiI
  if (sunLight) {
    sunLight.color.copy(lighting.sun)
    sunLight.intensity = lighting.sunI
    const angle = ((timelineMinutes.value - 360) / 720) * Math.PI
    sunLight.position.set(Math.cos(angle) * 38, Math.max(4, Math.sin(angle) * 50), 24)
  }
  if (nightLight) nightLight.intensity = 0.15 + lighting.night * 1.7
  if (renderer) renderer.toneMappingExposure = lighting.exposure
  windowMaterials.forEach(windowMaterial => {
    windowMaterial.emissive.set(lighting.night > 0.45 ? '#ffbd6c' : '#3c6476')
    windowMaterial.emissiveIntensity = 0.12 + lighting.night * 0.78
  })
  const lampsOn = timelineMinutes.value >= 1080 || timelineMinutes.value < 360
  streetLights.forEach(({ globe, light }) => {
    globe.material.emissiveIntensity = lampsOn ? 1.9 : 0.08
    light.intensity = lampsOn ? 1.8 : 0
  })
}
function setTimelineMinutes(value) {
  if (syncRealTime.value) return
  timelineMinutes.value = THREE.MathUtils.clamp(Math.round(Number(value) || 0), 0, 1439)
  updateTimeOfDay()
  setPedestrianCount(crowdProfile.value.count)
}
function setPeriod(periodKey) {
  const period = TIME_PERIODS[periodKey]
  if (!period) return
  syncRealTime.value = false
  timelineMinutes.value = period.anchorMinute
  updateTimeOfDay()
  if (scene) setPedestrianCount(period.count)
}
function setRealTimeSync(enabled) {
  syncRealTime.value = enabled
  if (enabled) {
    now.value = new Date()
    timelineMinutes.value = now.value.getHours() * 60 + now.value.getMinutes()
    updateTimeOfDay()
    setPedestrianCount(crowdProfile.value.count)
  }
}
function syncLayers() {
  poiRoots.forEach(root => {
    root.visible = layerState.value.buildings
    if (!root.visible) root.userData.poiOutline.visible = false
  })
  if (!layerState.value.buildings) {
    setHoveredPoi(null)
    activePoi.value = null
    selectedPoiRoot = null
  }
  pedestrians.forEach((person, index) => {
    const visible = layerState.value.residents && (index < crowdProfile.value.count || RESIDENTS[index]?.cyclist || index === selectedResidentId.value)
    if (visible && !person.visible) {
      person.userData.walk.distance = 0
      person.userData.walk.direction = 1
      person.position.copy(person.userData.walk.path[0])
    }
    person.visible = visible
  })
  if (!layerState.value.residents) { selectedResidentId.value = null; setHoveredResident(null) }
  cars.forEach(car => { car.visible = layerState.value.vehicles })
  commuterCars.forEach(car => { car.visible = layerState.value.vehicles })
  trafficSignals.forEach(signal => { signal.root.visible = layerState.value.signals })
  streetLights.forEach(item => { item.root.visible = layerState.value.signals })
  if (routeGroup) routeGroup.visible = layerState.value.navigation
}
function toggleLayer(key) {
  if (!LAYER_KEYS.includes(key)) return
  layerState.value[key] = !layerState.value[key]
  syncLayers()
}

function buildScene() {
  scene = new THREE.Scene()
  scene.fog = new THREE.Fog('#e2f1fb', 72, 145)
  camera = new THREE.PerspectiveCamera(42, 1, 0.1, 260)
  renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' })
  renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 1.35))
  renderer.outputColorSpace = THREE.SRGBColorSpace
  renderer.toneMapping = THREE.ACESFilmicToneMapping
  renderer.toneMappingExposure = 1.05
  renderer.shadowMap.enabled = true
  renderer.shadowMap.type = THREE.PCFSoftShadowMap
  canvasHost.value.appendChild(renderer.domElement)
  controls = new OrbitControls(camera, renderer.domElement)
  controls.target.set(0, 2.2, 0)
  controls.enableDamping = true
  controls.dampingFactor = 0.07
  controls.minDistance = 5.5
  controls.maxDistance = 140
  controls.minPolarAngle = 0.48
  controls.maxPolarAngle = Math.PI * 0.495
  hemiLight = new THREE.HemisphereLight('#dcefff', '#8c9b7a', 1.5)
  scene.add(hemiLight)
  sunLight = new THREE.DirectionalLight('#fff4df', 2.5)
  sunLight.position.set(34, 46, 22)
  sunLight.castShadow = true
  sunLight.shadow.mapSize.set(1024, 1024)
  sunLight.shadow.camera.left = -40
  sunLight.shadow.camera.right = 40
  sunLight.shadow.camera.top = 40
  sunLight.shadow.camera.bottom = -40
  sunLight.shadow.camera.near = 1
  sunLight.shadow.camera.far = 130
  sunLight.shadow.bias = -0.0006
  scene.add(sunLight)
  const fill = new THREE.DirectionalLight('#cfe4ff', 0.5)
  fill.position.set(-24, 18, -18)
  scene.add(fill)
  nightLight = new THREE.PointLight('#ffd49a', 0.15, 62, 2)
  nightLight.position.set(0, 12, 0)
  scene.add(nightLight)
  prepareTextures()
  addSky()
  addGround()
  buildHomes()
  buildParkingLots()
  buildCommuterCars()
  buildCityShops()
  buildLowRiseShops()
  buildBikeShareStation()
  const restaurant = makeRestaurant()
  scene.add(restaurant)
  registerPoi(restaurant, { name: '幸福食光餐廳', category: '餐飲', type: 'restaurant', focusDistance: 18, focusY: 2.6, routePoint: { x: 0, z: 4.5 } })
  buildTrafficSignals()
  buildStreetLights()
  const terraceGlow = new THREE.PointLight('#ffd59a', 6, 9)
  terraceGlow.position.set(0, 2.6, 3.6)
  scene.add(terraceGlow)
  cars.push(makeCar('#79b7c4'), makeCar('#d8a06a'))
  cars.forEach((car, index) => {
    scene.add(car)
    car.userData.phase = index / cars.length
    car.userData.route = CAR_ROUTES[index]
    car.userData.speed = index === 0 ? 0.008 : 0.006
  })
  selectionRing = new THREE.Mesh(new THREE.RingGeometry(0.55, 0.8, 40), new THREE.MeshBasicMaterial({ color: '#f0b45a', transparent: true, opacity: 0.9, side: THREE.DoubleSide, depthWrite: false }))
  selectionRing.rotation.x = -Math.PI / 2
  selectionRing.visible = false
  scene.add(selectionRing)
  hoverRing = new THREE.Mesh(new THREE.RingGeometry(0.48, 0.64, 32), new THREE.MeshBasicMaterial({ color: '#91b99c', transparent: true, opacity: 0.52, side: THREE.DoubleSide, depthWrite: false }))
  hoverRing.rotation.x = -Math.PI / 2
  hoverRing.visible = false
  scene.add(hoverRing)
  setPedestrianCount(crowdProfile.value.count)
  syncLayers()
  updateTimeOfDay()
  renderer.domElement.addEventListener('pointerdown', onPointerDown)
  renderer.domElement.addEventListener('pointerup', onPointerUp)
  renderer.domElement.addEventListener('pointermove', onPointerMove)
  resize()
  sceneReady.value = true
}
function frameCity() {
  if (!camera || !controls) return
  const aspect = camera.aspect || 1
  const verticalFov = THREE.MathUtils.degToRad(camera.fov)
  const horizontalFov = 2 * Math.atan(Math.tan(verticalFov / 2) * aspect)
  // Fit the full 64m square city footprint, with roof and framing margin.
  const projectedWidth = 64 * Math.SQRT2
  const projectedHeight = projectedWidth * 0.43 + 14
  const distanceForWidth = projectedWidth / (2 * Math.tan(horizontalFov / 2))
  const distanceForHeight = projectedHeight / (2 * Math.tan(verticalFov / 2))
  const distance = Math.max(distanceForWidth, distanceForHeight) * 1.14
  const target = new THREE.Vector3(0, 1.6, 0)
  const direction = new THREE.Vector3(1, 0.72, 1).normalize()
  camera.position.copy(target).addScaledVector(direction, distance)
  controls.target.copy(target)
  controls.update()
}
function resize() {
  if (!renderer || !canvasHost.value) return
  const { width, height } = canvasHost.value.getBoundingClientRect()
  if (!width || !height) return
  renderer.setSize(width, height, false)
  camera.aspect = width / height
  camera.updateProjectionMatrix()
  frameCity()
}
let lastTime = 0
function startAnimationLoop() {
  if (!mapInViewport || animationFrame !== undefined && animationFrame !== null) return
  lastTime = 0
  animationFrame = requestAnimationFrame(animate)
}
function observeMapVisibility() {
  if (!canvasHost.value || !('IntersectionObserver' in window)) return
  mapIntersectionObserver = new IntersectionObserver(([entry]) => {
    if (!entry) return
    const isVisible = entry.isIntersecting && entry.intersectionRatio > 0
    if (isVisible === mapInViewport) return
    mapInViewport = isVisible
    if (isVisible) {
      startAnimationLoop()
    } else if (animationFrame !== null && animationFrame !== undefined) {
      cancelAnimationFrame(animationFrame)
      animationFrame = null
    }
  }, { threshold: 0 })
  mapIntersectionObserver.observe(canvasHost.value)
}
function animate(time = 0) {
  animationFrame = null
  if (!mapInViewport || !scene || !renderer || !camera) return
  const dt = Math.min(0.05, (time - lastTime) / 1000 || 0.016)
  lastTime = time
  controls?.update()
  pedestrians.forEach(person => {
    if (!person.visible) return
    const walk = person.userData.walk
    const atRestaurant = walk.direction === -1 && walk.distance >= walk.total - 0.01
    let targetAngle = person.rotation.y
    if (walk.dwell > 0) {
      walk.dwell -= dt
      if (atRestaurant) targetAngle = Math.atan2(-person.position.x, -person.position.z)
      person.userData.limbs.forEach((limb, index) => { limb.rotation.z *= 0.9 })
    } else {
      const cyclistStopped = person.userData.isCyclist && cyclistWaitsAtRed(person, time)
      if (cyclistStopped) {
        person.userData.limbs.forEach((limb, index) => { limb.rotation.z *= index < 2 ? 0.92 : 0.9 })
      } else {
      walk.distance += walk.speed * dt * walk.direction
      if (walk.direction > 0 && walk.distance >= walk.total) {
        walk.distance = walk.total
        walk.direction = -1
        walk.dwell = 4 + (person.userData.residentId % 4)
      } else if (walk.direction < 0 && walk.distance <= 0) {
        walk.distance = 0
        walk.direction = 1
        walk.dwell = 1.5 + (person.userData.residentId % 3) * 0.8
      }
      const sample = sampleWalk(walk, walk.distance)
      person.position.set(sample.position.x, 0, sample.position.z)
      targetAngle = Math.atan2(sample.direction.x, sample.direction.z)
      const gait = Math.sin(time / 160 + person.userData.residentId) * 0.5
      person.userData.limbs.forEach((limb, index) => {
        limb.rotation.z = person.userData.isCyclist && index < 2
          ? Math.sin(time / 115 + index * Math.PI) * 0.44
          : gait * (index % 2 ? -1 : 1)
      })
      }
    }
    const moodIndex = person.userData.moodIndex
    const happy = [0, 3, 4, 7].includes(moodIndex)
    const waiting = [1, 2, 5, 6].includes(moodIndex)
    const phase = person.userData.emotionPhase
    const bounce = happy ? Math.abs(Math.sin(time / 145 + phase)) * 0.075 : Math.sin(time / 520 + phase) * 0.014
    const sway = waiting && walk.dwell > 0 ? Math.sin(time / 740 + phase) * 0.035 : 0
    if (person.userData.jumpTimer > 0) {
      person.userData.jumpTimer = Math.max(0, person.userData.jumpTimer - dt)
      const progress = 1 - person.userData.jumpTimer / 0.82
      person.position.y = bounce + Math.sin(progress * Math.PI) * 0.72
    } else {
      person.position.y = bounce
    }
    person.rotation.z = sway
    if (person.userData.lookAtCameraTimer > 0) {
      person.userData.lookAtCameraTimer -= dt
      targetAngle = Math.atan2(camera.position.x - person.position.x, camera.position.z - person.position.z)
    } else if (sway) {
      targetAngle += Math.sin(time / 900 + phase) * 0.13
    }
    if (person.userData.expressionTimer > 0) {
      person.userData.expressionTimer -= dt
      if (person.userData.expressionTimer <= 0) person.userData.face.material = person.userData.face.userData.moodMaterial
    }
    if (person.userData.reactionTimer > 0) person.userData.reactionTimer = Math.max(0, person.userData.reactionTimer - dt)
    person.userData.billboard.visible = person.userData.residentId === hoveredResidentId || person.userData.reactionTimer > 0
    person.rotation.y = dampAngle(person.rotation.y, targetAngle, dt * 7)
  })
  cars.forEach(car => placeCarOnRoute(car, time, dt))
  updateCommuterCars(dt)
  const parkedCount = commuterCars.filter(car => car.userData.commute?.state === 'parked').length
  if (parkingOccupancy.value !== parkedCount) parkingOccupancy.value = parkedCount
  if (followCamera.value && followTargetId !== null) {
    const person = pedestrians.find(item => item.userData.residentId === followTargetId && item.visible)
    if (person) {
      const heading = new THREE.Vector3(Math.sin(person.rotation.y), 0, Math.cos(person.rotation.y))
      const target = person.position.clone().add(new THREE.Vector3(-1.8, 1.8, 0))
      const desired = target.clone().addScaledVector(heading, -8).add(new THREE.Vector3(-2.3, 5.2, -0.8))
      camera.position.lerp(desired, 1 - Math.exp(-dt * 2.8))
      controls.target.lerp(target, 1 - Math.exp(-dt * 3.5))
    } else { followCamera.value = false; followTargetId = null }
  }
  if (cameraFlight) {
    cameraFlight.elapsed += dt
    const progress = Math.min(1, cameraFlight.elapsed / cameraFlight.duration)
    const ease = progress * progress * (3 - 2 * progress)
    camera.position.lerpVectors(cameraFlight.fromCamera, cameraFlight.toCamera, ease)
    controls.target.lerpVectors(cameraFlight.fromTarget, cameraFlight.toTarget, ease)
    controls.update()
    if (progress >= 1) cameraFlight = null
  }
  if (routeMarker && routeTotalLength > 0) routeMarker.position.copy(sampleRoute((time * 0.005) % routeTotalLength))
  routePins.forEach((pin, index) => { pin.position.y = pin.userData.baseY + Math.sin(time / 380 + index) * 0.22; pin.rotation.y += dt * 0.55 })
  const signalStep = Math.floor(time / 7000) % 3
  trafficSignals.forEach(signal => {
    const active = (signalStep + signal.phaseOffset / 6) % 3
    signal.lamps.forEach((lamp, index) => {
      lamp.material.emissiveIntensity = index === active ? 1.35 : 0.035
      lamp.material.color.set(index === active ? ['#ef534e', '#f5bd45', '#47c66b'][index] : '#514d48')
    })
  })
  cloudSprites.forEach(cloud => {
    cloud.position.x += cloud.userData.speed * dt
    if (cloud.position.x > 60) cloud.position.x = -60
  })
  if (hoverRing) {
    const hovered = pedestrians.find(person => person.userData.residentId === hoveredResidentId && person.visible)
    hoverRing.visible = Boolean(hovered)
    if (hovered) hoverRing.position.set(hovered.position.x, 0.09, hovered.position.z)
  }
  if (selectionRing) {
    const selected = pedestrians.find(person => person.userData.residentId === selectedResidentId.value)
    selectionRing.visible = Boolean(selected)
    if (selected) {
      selectionRing.position.set(selected.position.x, 0.08, selected.position.z)
      const pulse = 1 + Math.sin(time / 220) * 0.08
      selectionRing.scale.setScalar(pulse)
      selectionRing.material.opacity = 0.7 + Math.sin(time / 220) * 0.2
    }
  }
  renderer.render(scene, camera)
  const reduceMotion = window.matchMedia?.('(prefers-reduced-motion: reduce)')?.matches
  if (mapInViewport && !reduceMotion) animationFrame = requestAnimationFrame(animate)
}
function activateResident(person) {
  if (!person) return
  followCamera.value = false
  followTargetId = null
  selectedResidentId.value = person.userData.residentId
  activePlace.value = 'gathering'
  person.userData.face.material = faceMaterials[2]
  person.userData.expressionTimer = 1.25
  person.userData.jumpTimer = 0.82
  person.userData.reactionTimer = 2.5
  person.userData.lookAtCameraTimer = 1.8
  person.userData.billboard.visible = true
}
function followSelectedResident() {
  followCamera.value = !followCamera.value
  followTargetId = followCamera.value ? selectedResidentId.value : null
  if (followTargetId === null) return
  const person = pedestrians.find(item => item.userData.residentId === followTargetId)
  if (person) focusResidentCamera(person, 1.0)
}
function focusResidentCamera(person, duration = 1.25) {
  if (!camera || !controls) return
  const target = person.position.clone().add(new THREE.Vector3(0, 1.25, 0))
  const heading = new THREE.Vector3(Math.sin(person.rotation.y), 0, Math.cos(person.rotation.y))
  const behind = target.clone().addScaledVector(heading, -8).add(new THREE.Vector3(-2.3, 5.2, -0.8))
  cameraFlight = { fromCamera: camera.position.clone(), toCamera: behind, fromTarget: controls.target.clone(), toTarget: target.clone().add(new THREE.Vector3(-1.8, 0.7, 0)), elapsed: 0, duration }
}
function pickSearchResult(result) {
  searchOpen.value = false
  searchQuery.value = ''
  if (result.type === 'resident') {
    activePoi.value = null
    selectedPoiRoot = null
    const person = pedestrians.find(item => item.userData.residentId === result.id)
    if (person) { person.visible = true; activateResident(person); focusResidentCamera(person) }
  } else selectPoi(result.root)
}
function closeResidentCard() {
  followCamera.value = false
  followTargetId = null
  selectedResidentId.value = null
}
function onPointerDown(event) {
  pointerDown = { x: event.clientX, y: event.clientY }
}
function onPointerUp(event) {
  if (!pointerDown) return
  const moved = Math.hypot(event.clientX - pointerDown.x, event.clientY - pointerDown.y)
  pointerDown = null
  if (moved > 6) { if (followCamera.value) { followCamera.value = false; followTargetId = null } return }
  if (navigationMode.value) {
    handleNavigationClick(event)
    return
  }
  const resident = findResidentAtPointer(event)
  if (resident) {
    activateResident(resident)
    focusResidentCamera(resident)
    return
  }
  const poi = findPoiAtPointer(event)
  if (poi) {
    selectPoi(poi)
    return
  }
  closeResidentCard()
  activePoi.value = null
  selectedPoiRoot = null
  setHoveredPoi(null)
}
function onPointerMove(event) {
  const stamp = performance.now()
  if (stamp - lastHoverCheck < 90 || !renderer) return
  lastHoverCheck = stamp
  const resident = findResidentAtPointer(event)
  setHoveredResident(resident ? resident.userData.residentId : null)
  const poi = resident ? null : findPoiAtPointer(event)
  setHoveredPoi(poi)
  renderer.domElement.style.cursor = resident || poi ? 'pointer' : 'grab'
}
function reloadPage() {
  window.location.reload()
}
function resetView() {
  if (!camera || !controls) return
  cameraFlight = null
  frameCity()
}
function focusRestaurant() {
  activePlace.value = 'restaurant'
  resetView()
}
onMounted(() => {
  try {
    buildScene()
    resizeObserver = new ResizeObserver(resize)
    resizeObserver.observe(canvasHost.value)
    observeMapVisibility()
    travelerTimer = window.setInterval(() => { residentMotionTick.value += 1 }, 1000)
    clockTimer = window.setInterval(() => {
      now.value = new Date()
      if (syncRealTime.value) {
        const currentMinutes = now.value.getHours() * 60 + now.value.getMinutes()
        if (currentMinutes !== timelineMinutes.value) {
          timelineMinutes.value = currentMinutes
          updateTimeOfDay()
          setPedestrianCount(crowdProfile.value.count)
        }
      }
    }, 30000)
    startAnimationLoop()
  } catch (error) {
    sceneError.value = '3D 特效暫時無法載入，你仍可直接看菜單與訂購。'
  }
})
onBeforeUnmount(() => {
  if (clockTimer) window.clearInterval(clockTimer)
  if (travelerTimer) window.clearInterval(travelerTimer)
  if (animationFrame) cancelAnimationFrame(animationFrame)
  disposeNavigationRoute()
  resizeObserver?.disconnect()
  mapIntersectionObserver?.disconnect()
  renderer?.domElement.removeEventListener('pointerdown', onPointerDown)
  renderer?.domElement.removeEventListener('pointerup', onPointerUp)
  renderer?.domElement.removeEventListener('pointermove', onPointerMove)
  controls?.dispose()
  scene?.traverse(object => {
    if (object.isMesh && object.geometry) disposableGeometries.add(object.geometry)
    if (object.isMesh && object.material) {
      const mats = Array.isArray(object.material) ? object.material : [object.material]
      mats.forEach(item => disposableMaterials.add(item))
    }
  })
  disposableGeometries.forEach(geometry => geometry.dispose())
  disposableMaterials.forEach(value => value.dispose())
  disposableTextures.forEach(value => value.dispose())
  renderer?.dispose()
  renderer?.domElement.remove()
})
</script>

<template>
  <section id="restaurant-world" class="section city-map-section">
    <div class="city-map-heading">
      <p class="map-eyebrow">HAPPY FOOD · CITY BLOCK</p>
      <h2>走進幸福食光城市街區</h2>
      <p class="section-description">以幸福食光餐廳為城市核心，切換早上、中午或晚上的人流與光線；居民從家門出發，步行或開車前往街區。</p>
      <p class="map-order-shortcut">
        想先訂餐不用等特效載入：
        <a href="#menu">直接看菜單</a>
        <a href="#cart">前往購物車</a>
      </p>
    </div>
    <div class="map-shell">
      <div ref="canvasHost" class="map-canvas"></div>
      <div class="map-hud map-hud-top">
        <span class="live-dot"></span> HAPPY FOOD / CITY BLOCK
        <span class="hud-coordinate">方正街廓・號誌・居民停車場</span>
      </div>
      <div class="map-search" @pointerdown.stop>
        <span aria-hidden="true">⌕</span>
        <input v-model="searchQuery" type="search" placeholder="搜尋居民、店家或想吃的餐點..." aria-label="搜尋居民、店家或想吃的餐點" @focus="searchOpen = true" @input="searchOpen = true">
        <button v-if="searchQuery" type="button" aria-label="清除搜尋" @click="searchQuery = ''; searchOpen = false">×</button>
        <div v-if="searchOpen && searchQuery && searchResults.length" class="search-results">
          <button v-for="result in searchResults" :key="result.key" type="button" class="search-result" @click="pickSearchResult(result)">
            <span><b>{{ result.label }}</b><small>{{ result.detail }}</small></span><em>{{ result.category }}</em>
          </button>
        </div>
        <div v-else-if="searchOpen && searchQuery" class="search-empty">沒有符合的居民、店家或餐點</div>
      </div>
      <div class="map-hud map-hud-bottom">
        <span>URBAN STREET GRID</span><span>ZEBRA CROSSING</span><span>TRAFFIC LIGHTS</span>
      </div>
      <button class="crowd-status time-panel-toggle" type="button" :class="`crowd-${crowdProfile.level.toLowerCase()}`" :aria-expanded="timePanelOpen" @click="timePanelOpen = !timePanelOpen">
        <span class="crowd-status-label">{{ crowdProfile.label }}</span>
        <strong>{{ crowdProfile.count }}</strong>
        <span>街區行人</span>
        <small>裝置 {{ localClock }}・模擬 {{ timeLabel }} ▾</small>
      </button>
      <div v-if="timePanelOpen" class="time-panel" @pointerdown.stop>
        <div class="panel-title"><strong>時間軸控制</strong><button type="button" aria-label="關閉時間控制" @click="timePanelOpen = false">✕</button></div>
        <label class="time-slider-label"><span>模擬時間</span><b>{{ timeLabel }}</b></label>
        <input class="time-slider" type="range" min="0" max="1439" step="1" :value="timelineMinutes" :disabled="syncRealTime" aria-label="模擬時間 00:00 到 23:59" @input="setTimelineMinutes($event.target.value)">
        <div class="slider-ends"><span>00:00</span><span>23:59</span></div>
        <label class="sync-switch"><input type="checkbox" :checked="syncRealTime" @change="setRealTimeSync($event.target.checked)"><span>同步真實時間</span></label>
        <small class="time-panel-note">關閉同步後可拖動滑桿預覽日夜光影與人潮。</small>
      </div>
      <div class="time-period-controls" role="group" aria-label="切換場景時段">
        <span>模擬時段</span>
        <button
          v-for="periodKey in TIME_PERIOD_KEYS"
          :key="periodKey"
          type="button"
          :class="{ active: selectedPeriod === periodKey }"
          :aria-pressed="selectedPeriod === periodKey"
          @click="setPeriod(periodKey)"
        >{{ TIME_PERIODS[periodKey].label }}</button>
      </div>
      <div class="layer-controls" aria-label="地圖圖層切換">
        <button v-for="key in LAYER_KEYS" :key="key" type="button" :class="{ active: layerState[key] }" :aria-pressed="layerState[key]" @click="toggleLayer(key)">{{ LAYER_LABELS[key] }}</button>
        <button type="button" class="route-mode-button" :class="{ active: navigationMode }" :aria-pressed="navigationMode" @click="toggleNavigationMode">{{ navigationMode ? '選擇起終點…' : '路線規劃' }}</button>
      </div>
      <aside v-if="activePoi" class="poi-card" aria-live="polite">
        <button class="poi-close" type="button" aria-label="關閉建築資訊" @click="activePoi = null; selectedPoiRoot = null">✕</button>
        <span class="poi-category">{{ activePoi.category }}</span>
        <strong class="poi-name">{{ activePoi.name }}</strong>
        <span class="poi-crowd">{{ activePoiCrowd }}</span>
        <div v-if="poiResidents.length" class="poi-residents">
          <b>目前前往中的居民</b>
          <button v-for="resident in poiResidents" :key="resident.id" type="button" class="poi-resident" @click="pickSearchResult({ type: 'resident', id: resident.id })">
            <span>{{ resident.emoji }}</span><span>{{ resident.name }}<small>想吃 {{ resident.dish }}</small></span>
          </button>
        </div>
        <button class="poi-navigate" type="button" @click="navigateToActivePoi">導航至此</button>
      </aside>
      <div v-if="navigationMode" class="navigation-prompt" aria-live="polite">{{ navigationStartPoint ? `起點：${navigationStartPoint.label}，再點選終點` : '路線規劃模式：點選地圖起點' }}</div>
      <div v-if="navigationInfo" class="navigation-bar" aria-live="polite">
        <span class="nav-route-name">{{ navigationInfo.start }} <b>→</b> {{ navigationInfo.end }}</span>
        <span><strong>{{ navigationInfo.distance }} m</strong><small>步行距離</small></span>
        <span><strong>約 {{ navigationInfo.minutes }} 分</strong><small>步行時間</small></span>
        <button type="button" @click="clearNavigation">清除路線</button>
      </div>
      <button class="map-reset" type="button" @click="focusRestaurant">⌖ 顯示完整街區</button>
      <div v-if="!selectedResident && !navigationMode && !activePoi" class="resident-hint">點選人物查看心情；點選建築查看資訊</div>
      <aside v-else-if="selectedResident" class="resident-card" aria-live="polite">
        <button class="resident-follow" type="button" :class="{ active: followCamera }" :aria-pressed="followCamera" @click="followSelectedResident">{{ followCamera ? "跟隨中" : "跟隨視角" }}</button>
        <button class="resident-close" type="button" aria-label="關閉人物資訊" @click="closeResidentCard">✕</button>
        <div class="resident-head">
          <span class="resident-avatar">{{ selectedResident.emoji }}</span>
          <div>
            <h4>{{ selectedResident.name }}</h4>
            <span class="resident-home">住在「{{ selectedResident.homeName }}」→ 幸福食光餐廳</span>
          </div>
        </div>
        <p class="resident-mood">
          心情：{{ selectedResident.mood }}<br>
          <span>{{ selectedResident.moodNote }}</span>
        </p>
        <div class="resident-craving">
          今天想吃 <b>{{ selectedResident.dish }}</b>
          <span v-if="selectedResident.price">・NT$ {{ selectedResident.price }}</span>
        </div>
      </aside>
      <div v-if="!sceneReady && !sceneError" class="map-loading">正在打造幸福食光的小鎮場景…</div>
      <div v-if="sceneError" class="map-error" role="alert">
        <p>{{ sceneError }}</p>
        <p>
          <a href="#menu">直接看菜單</a>
          <button type="button" @click="reloadPage">重新載入頁面</button>
        </p>
      </div>
    </div>
    <div class="world-explorer" aria-label="幸福食光小鎮探索">
      <button v-for="place in places" :key="place.id" type="button" class="world-place" :class="{ active: activePlace === place.id }" @click="activePlace = place.id">
        <span>{{ place.number }}</span><strong>{{ place.title }}</strong><small>{{ place.caption }}</small>
      </button>
    </div>
    <div class="world-story" aria-live="polite">
      <span class="map-eyebrow">{{ selectedPlace.number }} / DISCOVER</span>
      <h3>{{ selectedPlace.title }}</h3>
      <p>{{ selectedPlace.description }}</p>
    </div>
    <div class="map-notes">
      <div><b>操作方式</b><span>拖曳旋轉・滾輪縮放・移過建築看高亮，點擊建築查看資訊並飛近；「顯示完整街區」可重設視角。</span></div>
      <div><b>時間與人潮</b><span>點右上時間卡展開 24 小時滑桿；關閉真實時間同步後可預覽光影。早上 6 位、中午 16 位、晚上 24 位，18:00 後路燈點亮。</span></div>
      <div><b>路線與圖層</b><span>可從 POI 卡導航，或開啟路線規劃依序點起點與終點；圖層按鈕可切換建築、居民、車輛、號誌與路線。</span></div>
      <div><b>居民與交通</b><span>角色有開心、等待、驚訝、疲憊表情及懸停情緒氣泡；居民車會在住宅與兩側共 16 格的停車場間往返。</span></div>
      <div><b>示意說明</b><span>住宅、街道、人物、排隊人數與車程皆為品牌情境模擬，不代表真實顧客或即時交通資料。</span></div>
    </div>
  </section>
</template>
