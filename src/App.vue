
<script setup>
import { ref, computed, nextTick, onMounted, onBeforeUnmount } from 'vue'

import MenuCard from './components/MenuCard.vue'
import InfoCard from './components/InfoCard.vue'
import SectionLayout from './components/SectionLayout.vue'
import Game3D from './components/Game3D.vue'
import HolidayChecker from './components/HolidayChecker.vue'
import LocationPanel from './components/LocationPanel.vue'

// =====================================
// 1. 原本的六道餐點
// =====================================
const menuItems = [
  {
    title: '義式披薩', category: '主餐', content: '香濃起司搭配新鮮配料。', price: 250,
    image: 'https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?auto=format&fit=crop&w=800&q=80'
  },
  {
    title: '日式拉麵', category: '主餐', content: '濃郁湯頭搭配彈牙麵條。', price: 180,
    image: 'https://images.unsplash.com/photo-1569718212165-3a8278d5f624?auto=format&fit=crop&w=800&q=80'
  },
  {
    title: '健康沙拉', category: '主餐', content: '新鮮蔬菜搭配特製醬汁。', price: 150,
    image: 'https://images.unsplash.com/photo-1546069901-ba9599a7e63c?auto=format&fit=crop&w=800&q=80'
  },
  {
    title: '經典漢堡', category: '主餐', content: '多汁肉排搭配新鮮生菜。', price: 160,
    image: 'https://images.unsplash.com/photo-1568901346375-23c9450c58cd?auto=format&fit=crop&w=800&q=80'
  },
  {
    title: '義大利麵', category: '主餐', content: '濃郁醬汁與香氣十足的麵條。', price: 200,
    image: 'https://images.unsplash.com/photo-1473093295043-cdd812d0e601?auto=format&fit=crop&w=800&q=80'
  },
  {
    title: '香煎雞腿排', category: '主餐', content: '外皮金黃酥香，肉質鮮嫩多汁。', price: 220,
    image: 'https://images.unsplash.com/photo-1532550907401-a500c9a57435?auto=format&fit=crop&w=800&q=80'
  },
  {
    title: '手作檸檬氣泡飲', category: '飲料', content: '清新檸檬搭配沁涼氣泡，酸甜爽口。', price: 90,
    image: 'https://images.unsplash.com/photo-1556679343-c7306c1976bc?auto=format&fit=crop&w=800&q=80'
  },
  {
    title: '蜜桃冰茶', category: '飲料', content: '果香蜜桃與茶韻交融，清爽解膩。', price: 85,
    image: 'https://images.unsplash.com/photo-1556679343-c7306c1976bc?auto=format&fit=crop&w=800&q=80'
  },
  {
    title: '冰拿鐵', category: '飲料', content: '濃醇咖啡與鮮乳的經典比例。', price: 110,
    image: 'https://images.unsplash.com/photo-1461023058943-07fcbe16d735?auto=format&fit=crop&w=800&q=80'
  },
  {
    title: '抹茶歐蕾', category: '飲料', content: '香氣濃郁的抹茶，與奶香溫柔交會。', price: 120,
    image: 'https://images.unsplash.com/photo-1515823064-d6e0c04616a7?auto=format&fit=crop&w=800&q=80'
  },
  {
    title: '草莓鮮奶昔', category: '飲料', content: '草莓與鮮奶打成綿密冰沙。', price: 130,
    image: 'https://images.unsplash.com/photo-1579954115545-a95591f28bfc?auto=format&fit=crop&w=800&q=80'
  },
  {
    title: '經典草莓蛋糕', category: '蛋糕', content: '鬆軟海綿蛋糕夾入鮮奶油與草莓。', price: 150,
    image: 'https://images.unsplash.com/photo-1565958011703-44f9829ba187?auto=format&fit=crop&w=800&q=80'
  },
  {
    title: '濃郁巧克力蛋糕', category: '蛋糕', content: '可可香氣濃厚，口感柔滑細緻。', price: 140,
    image: 'https://images.unsplash.com/photo-1578985545062-69928b1d9587?auto=format&fit=crop&w=800&q=80'
  },
  {
    title: '焦糖起司蛋糕', category: '蛋糕', content: '綿密起司搭配微苦焦糖香。', price: 145,
    image: 'https://images.unsplash.com/photo-1524351199678-941a58a3df50?auto=format&fit=crop&w=800&q=80'
  },
  {
    title: '藍莓乳酪蛋糕', category: '蛋糕', content: '酸甜藍莓果香，襯托濃醇乳酪。', price: 155,
    image: 'https://images.unsplash.com/photo-1533134242443-d4fd215305ad?auto=format&fit=crop&w=800&q=80'
  },
  {
    title: '甜甜圈', category: '甜點', content: '香甜鬆軟，為用餐畫下完美句點。', price: 80,
    image: 'https://images.unsplash.com/photo-1551024506-0bccd828d307?auto=format&fit=crop&w=800&q=80'
  },
  {
    title: '焦糖布丁', category: '甜點', content: '滑嫩雞蛋布丁，淋上手熬焦糖。', price: 75,
    image: 'https://images.unsplash.com/photo-1488477181946-6428a0291777?auto=format&fit=crop&w=800&q=80'
  },
  {
    title: '香草冰淇淋', category: '甜點', content: '香草籽風味的綿密冰淇淋。', price: 70,
    image: 'https://images.unsplash.com/photo-1501446529957-6226bd447c46?auto=format&fit=crop&w=800&q=80'
  },
  {
    title: '法式可麗露', category: '甜點', content: '外層微脆焦香，內裡柔軟帶有香草氣息。', price: 85,
    image: 'https://images.unsplash.com/photo-1623334044303-241021148842?auto=format&fit=crop&w=800&q=80'
  }
]


// 畫面切換：home 首頁 / game 3D 互動小鎮（只從導覽列進入，首頁往下滑不再出現 3D 區塊）
const view = ref('home')
async function goHomeSection(event, id) {
  if (view.value !== 'home') {
    event.preventDefault()
    view.value = 'home'
    await nextTick()
    document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' })
  }
}
function openGame(event) {
  event.preventDefault()
  view.value = 'game'
  window.scrollTo({ top: 0 })
}
async function backHome() {
  view.value = 'home'
  await nextTick()
  window.scrollTo({ top: 0 })
}

const menuCategories = ['全部', '主餐', '飲料', '蛋糕', '甜點']
const selectedCategory = ref('全部')
const menuSearch = ref('')
const menuMaxPrice = ref('')
const filteredMenuItems = computed(() => {
  const keyword = menuSearch.value.trim().toLowerCase()
  const maxPrice = Number(menuMaxPrice.value)
  return menuItems.filter(item => {
    const matchesCategory =
      selectedCategory.value === '全部' || item.category === selectedCategory.value
    const matchesKeyword = !keyword ||
      `${item.title} ${item.category} ${item.content}`.toLowerCase().includes(keyword)
    const matchesPrice = !menuMaxPrice.value || item.price <= maxPrice
    return matchesCategory && matchesKeyword && matchesPrice
  })
})

function clearMenuFilters() {
  menuSearch.value = ''
  menuMaxPrice.value = ''
  selectedCategory.value = '全部'
}

// 依網站已公布的營業時間判斷；特殊節日異動仍以店家公告為準。
const businessStatus = computed(() => {
  const now = new Date()
  const day = now.getDay()
  const minutes = now.getHours() * 60 + now.getMinutes()
  if (day === 1) return '今天星期一公休'
  if (minutes < 11 * 60) return '今天 11:00 開始營業'
  if (minutes <= 20 * 60 + 30) return '目前營業中・最後點餐 20:30'
  if (minutes <= 21 * 60) return '目前營業中・已過最後點餐時間'
  return '今天已結束營業'
})

const heroSlides = [
  { src: `${import.meta.env.BASE_URL}images/hero-steak.webp`, alt: '香煎牛排與配菜' },
  { src: `${import.meta.env.BASE_URL}images/hero-pasta.webp`, alt: '新鮮義大利麵料理' },
  { src: `${import.meta.env.BASE_URL}images/hero-interior.webp`, alt: '溫暖明亮的餐廳座位區' }
]
const activeHeroSlide = ref(0)
let heroAutoplayTimer = null
let heroAutoplayPaused = false
let scrollRevealObserver = null

function stopHeroAutoplay() {
  if (heroAutoplayTimer !== null) {
    window.clearInterval(heroAutoplayTimer)
    heroAutoplayTimer = null
  }
}

function startHeroAutoplay() {
  const reduceMotion = window.matchMedia?.('(prefers-reduced-motion: reduce)')?.matches
  if (heroAutoplayTimer !== null || heroAutoplayPaused || reduceMotion) return

  heroAutoplayTimer = window.setInterval(() => {
    activeHeroSlide.value = (activeHeroSlide.value + 1) % heroSlides.length
  }, 4000)
}

function showHeroSlide(index) {
  activeHeroSlide.value = (index + heroSlides.length) % heroSlides.length
  if (!heroAutoplayPaused) {
    stopHeroAutoplay()
    startHeroAutoplay()
  }
}

function pauseHeroAutoplay() {
  heroAutoplayPaused = true
  stopHeroAutoplay()
}

function resumeHeroAutoplay() {
  heroAutoplayPaused = false
  startHeroAutoplay()
}

function observeScrollTargets() {
  const targets = document.querySelectorAll([
    'main.page-scroll-content > section:not(#home):not(.city-map-section)',
    'main.page-scroll-content #ai-assistant',
    'main.page-scroll-content .menu-card',
    'main.page-scroll-content .info-card'
  ].join(', '))

  const reduceMotion = window.matchMedia?.('(prefers-reduced-motion: reduce)')?.matches
  if (reduceMotion || !('IntersectionObserver' in window)) {
    targets.forEach(target => target.classList.add('is-visible'))
    return
  }

  targets.forEach(target => target.classList.add('scroll-reveal'))

  if (!scrollRevealObserver) {
    scrollRevealObserver = new IntersectionObserver((entries, observer) => {
      entries.forEach(entry => {
        if (!entry.isIntersecting) return
        entry.target.classList.add('is-visible')
        observer.unobserve(entry.target)
      })
    }, {
      threshold: 0.05,
      rootMargin: '0px 0px -20px 0px'
    })
  }

  targets.forEach(target => {
    if (target.classList.contains('is-visible')) return
    scrollRevealObserver.observe(target)
  })
}

async function selectMenuCategory(category) {
  if (selectedCategory.value === category) return
  selectedCategory.value = category
  await nextTick()
  observeScrollTargets()
}

onMounted(async () => {
  await nextTick()
  observeScrollTargets()
  startHeroAutoplay()
})

onBeforeUnmount(() => {
  stopHeroAutoplay()
  scrollRevealObserver?.disconnect()
  scrollRevealObserver = null
})

// =====================================
// 2. 原本的三筆營業資訊
// =====================================
const infoItems = [
  {
    title: '營業時間',
    content: '星期二至星期日\n上午 11:00－晚上 21:00\n最後點餐時間：20:30'
  },
  {
    title: '公休日',
    content: '每星期一公休\n特殊節日營業時間將另行公告。'
  },
  {
    title: '餐廳地址',
    content: '請在此填入餐廳實際地址。\n歡迎蒞臨幸福食光餐廳！'
  }
]

const aboutText =
  '幸福食光餐廳希望透過新鮮食材與用心料理，為每一位顧客帶來溫暖又美好的用餐體驗。不論是與家人聚餐、和朋友相聚，都能在這裡享受屬於自己的幸福時光。'

// =====================================
// 3. 購物車
// =====================================
const cart = ref([])
const cartMessage = ref('')

const totalPrice = computed(() =>
  cart.value.reduce(
    (sum, item) => sum + item.price * item.quantity,
    0
  )
)
const cartCount = computed(() =>
  cart.value.reduce((sum, item) => sum + item.quantity, 0)
)

const orderName = ref('')
const orderPhone = ref('')
const orderMethod = ref('')
const orderTime = ref('')
const orderNote = ref('')
const orderSummary = ref(null)

function formatPrice(value) {
  return `NT$ ${value.toLocaleString('zh-TW')}`
}

function addToCart(item) {
  if (
    !item.name ||
    !Number.isFinite(item.price) ||
    item.price < 0
  ) {
    cartMessage.value = '餐點資料有誤，請聯繫店家。'
    return
  }

  const existingItem = cart.value.find(
    current =>
      current.name === item.name &&
      current.price === item.price
  )

  if (existingItem) {
    existingItem.quantity += 1
  } else {
    cart.value.push({
      name: item.name,
      price: item.price,
      quantity: 1
    })
  }

  cartMessage.value = `已將「${item.name}」加入購物車！`
}

function changeQuantity(index, delta) {
  const item = cart.value[index]
  if (!item) return
  item.quantity = Math.max(1, item.quantity + delta)
  orderSummary.value = null
  cartMessage.value = `「${item.name}」目前 ${item.quantity} 份。`
}

function removeFromCart(index) {
  cart.value.splice(index, 1)
  orderSummary.value = null
  cartMessage.value = '已移除餐點。'
}

function clearCart() {
  cart.value = []
  orderSummary.value = null
  cartMessage.value = '購物車已清空。'
}

function checkout() {
  if (cart.value.length === 0) {
    cartMessage.value = '請先選擇至少一項餐點。'
    return
  }
  if (!orderName.value.trim() || !orderPhone.value.trim() || !orderMethod.value || !orderTime.value) {
    cartMessage.value = '請填寫姓名、聯絡電話、取餐方式與希望時間，再確認訂購內容。'
    return
  }

  orderSummary.value = {
    items: cart.value.map(item => ({ ...item })),
    total: totalPrice.value,
    name: orderName.value.trim(),
    phone: orderPhone.value.trim(),
    method: orderMethod.value,
    time: orderTime.value,
    note: orderNote.value.trim()
  }
  cartMessage.value = '已整理訂購內容。請注意：目前尚未真正送出訂單。'
}

// =====================================
// 4. Gmail 聯絡表單
// =====================================

// 請修改成餐廳真正使用的 Gmail
const restaurantEmail = 'zihaoyou2023@gmail.com'

const customerName = ref('')
const customerEmail = ref('')
const customerMessage = ref('')
const emailMessage = ref('')
const contactMessage = ref('')

const gmailPattern =
  /^[a-zA-Z0-9._%+-]+@gmail\.com$/i

function checkGmail() {
  const email = customerEmail.value.trim()

  if (!email) {
    emailMessage.value = ''
    return false
  }

  if (!gmailPattern.test(email)) {
    emailMessage.value =
      '請輸入正確的 Gmail 信箱，例如 example@gmail.com。'
    return false
  }

  emailMessage.value = 'Gmail 格式正確。'
  return true
}

function submitContact() {
  const name = customerName.value.trim()
  const email = customerEmail.value.trim()
  const message = customerMessage.value.trim()

  if (!name || !email || !message) {
    contactMessage.value = '請填寫所有欄位。'
    return
  }

  if (!checkGmail()) {
    contactMessage.value = '請先修正 Gmail 信箱格式。'
    return
  }

  if (restaurantEmail === 'yourrestaurant@gmail.com') {
    contactMessage.value =
      '請先在 App.vue 設定餐廳真正使用的 Gmail。'
    return
  }

  const subject = '幸福食光餐廳－顧客留言'

  const body =
    `顧客姓名：${name}\n` +
    `顧客 Gmail：${email}\n\n` +
    `留言內容：\n${message}`

  const gmailUrl =
    'https://mail.google.com/mail/?view=cm&fs=1' +
    `&to=${encodeURIComponent(restaurantEmail)}` +
    `&su=${encodeURIComponent(subject)}` +
    `&body=${encodeURIComponent(body)}`

  window.open(gmailUrl, '_blank', 'noopener,noreferrer')

  contactMessage.value =
    '已開啟 Gmail 寄信頁面，請確認內容後按下寄送。'
}

// =====================================
// 5. AI 點餐助理（依網站菜單在本機推薦）
// =====================================
// 公開網站不連到訪客自己的 localhost；推薦只使用上方菜單與營業資訊，
// 不編造地址、電話、付款、外送、過敏原等未提供資料。
const FALLBACK_ANSWER = '目前幸福食光網站資料不足，請聯繫業主確認。待我補充的資料包含地址、電話、付款與外送方式、過敏原。'

const aiInput = ref('')
const aiBusy = ref(false)
const aiStatus = ref('可輸入預算、分類或想吃的口味，例如「200 元以內的主餐」。')
const aiChatBox = ref(null)
const aiRecommendations = ref([])

const aiMessages = ref([
  {
    type: 'assistant-message',
    text: 'AI：你好！我是幸福食光 AI 助理，可以依本網站菜單幫你找餐點與價格，也可以查詢營業時間。'
  }
])

async function scrollChatToBottom() {
  await nextTick()
  if (aiChatBox.value) aiChatBox.value.scrollTop = aiChatBox.value.scrollHeight
}

function recommendFromMenu(question) {
  const budgetMatch = question.match(/(\d+)\s*元/)
  const budget = budgetMatch ? Number(budgetMatch[1]) : null
  const category = menuCategories.slice(1).find(name => question.includes(name))
  const keywords = ['披薩', '拉麵', '沙拉', '漢堡', '義大利麵', '雞腿', '檸檬', '蜜桃', '咖啡', '拿鐵', '抹茶', '草莓', '巧克力', '起司', '藍莓', '布丁', '冰淇淋', '可麗露', '甜', '清爽', '濃郁']
    .filter(word => question.includes(word))

  let results = menuItems.filter(item => {
    if (budget !== null && item.price > budget) return false
    if (category && item.category !== category) return false
    if (keywords.length && !keywords.some(word =>
      `${item.title} ${item.content}`.includes(word))) return false
    return true
  })

  if (!results.length && budget !== null) {
    results = menuItems.filter(item => item.price <= budget)
  }
  return results
    .slice()
    .sort((a, b) => a.price - b.price)
    .slice(0, 4)
}

async function sendAIMessage() {
  const question = aiInput.value.trim()
  if (!question || aiBusy.value) return

  aiBusy.value = true
  aiMessages.value.push({ type: 'user-message', text: `你：${question}` })
  aiInput.value = ''
  aiRecommendations.value = []

  const unknownTopics = ['地址', '電話', '付款', '外送', '運費', '過敏', '訂位', '停車']
  let answer

  if (unknownTopics.some(topic => question.includes(topic))) {
    answer = FALLBACK_ANSWER
  } else if (question.includes('營業') || question.includes('幾點') || question.includes('公休')) {
    answer = '營業時間是星期二至星期日上午 11:00－晚上 21:00，最後點餐 20:30；每星期一公休，特殊節日營業時間將另行公告。'
  } else {
    const results = recommendFromMenu(question)
    aiRecommendations.value = results
    answer = results.length
      ? `依網站菜單找到 ${results.length} 項：${results.map(item => `${item.title} ${formatPrice(item.price)}`).join('、')}。可以直接按下方按鈕加入購物車。`
      : '依目前菜單找不到符合的餐點，可以換個預算、分類或口味再試一次。'
  }

  aiMessages.value.push({ type: 'assistant-message', text: `AI：${answer}` })
  aiStatus.value = '推薦只依本網站菜單；按下加入購物車後，仍需到購物車確認訂購內容。'
  aiBusy.value = false
  await scrollChatToBottom()
}
</script>

<template>
  <div>
    <!-- 導覽列 -->
    <header class="header">
      <div class="logo">幸福食光餐廳</div>

      <nav>
        <a href="#home" @click="goHomeSection($event, 'home')">首頁</a>
        <a href="#about" @click="goHomeSection($event, 'about')">關於我們</a>
        <a href="#holiday-checker" @click="goHomeSection($event, 'holiday-checker')">今天放不放假</a>
        <a href="#game" :aria-current="view === 'game' ? 'page' : undefined" @click="openGame"><svg viewBox="0 0 24 24" width="17" height="17" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" style="vertical-align:-3px"><path d="M7 8h10a5 5 0 0 1 5 5v1a3.4 3.4 0 0 1-6 2.2L14.6 15H9.4L8 16.2A3.4 3.4 0 0 1 2 14v-1a5 5 0 0 1 5-5z"/><path d="M7.6 11v3.4M5.9 12.7h3.4M16.4 11.2h.01M18.2 13.4h.01"/></svg> 3D 互動小鎮</a>
        <a href="#menu" @click="goHomeSection($event, 'menu')">美味菜單</a>
        <a href="#cart" @click="goHomeSection($event, 'cart')">購物車 <span v-if="cartCount" class="cart-badge" :aria-label="`購物車共 ${cartCount} 份`">{{ cartCount }}</span></a>
        <a href="#info" @click="goHomeSection($event, 'info')">營業資訊</a>
        <a href="#location" @click="goHomeSection($event, 'location')">定位導航</a>
        <a href="#contact" @click="goHomeSection($event, 'contact')">聯絡我們</a>
      </nav>
    </header>

    <main class="page-scroll-content">
      <!-- 3D 互動小鎮：只從上方導覽列進入 -->
      <Game3D v-if="view === 'game'" :menu="menuItems" @back="backHome" />
      <template v-else>
      <!-- 首頁 -->
      <section
        id="home"
        class="hero"
        @mouseenter="pauseHeroAutoplay"
        @mouseleave="resumeHeroAutoplay"
      >
        <div class="hero-slides" aria-hidden="true">
          <img
            v-for="(slide, index) in heroSlides"
            :key="slide.src"
            class="hero-slide"
            :class="{ 'is-active': activeHeroSlide === index }"
            :src="slide.src"
            alt=""
            :fetchpriority="index === 0 ? 'high' : 'auto'"
            :loading="index === 0 ? 'eager' : 'lazy'"
            decoding="async"
          >
        </div>

        <button
          type="button"
          class="hero-arrow hero-arrow-prev"
          aria-label="上一張首頁圖片"
          @click="showHeroSlide(activeHeroSlide - 1)"
        >
          <span aria-hidden="true">‹</span>
        </button>
        <button
          type="button"
          class="hero-arrow hero-arrow-next"
          aria-label="下一張首頁圖片"
          @click="showHeroSlide(activeHeroSlide + 1)"
        >
          <span aria-hidden="true">›</span>
        </button>
        <div class="hero-pagination" role="group" aria-label="首頁圖片切換">
          <button
            v-for="(slide, index) in heroSlides"
            :key="slide.src"
            type="button"
            class="hero-dot"
            :class="{ active: activeHeroSlide === index }"
            :aria-label="`切換到第 ${index + 1} 張首頁圖片`"
            :aria-pressed="activeHeroSlide === index"
            @click="showHeroSlide(index)"
          ></button>
        </div>

        <div class="hero-content">
          <p>用美食，收藏生活中的幸福</p>

          <h1>幸福食光餐廳</h1>

          <p>每一口美味，都是幸福的開始。</p>
          <p class="hero-menu-summary">主餐・飲料・蛋糕・甜點</p>
          <p class="hero-business-status">
            {{ businessStatus }}｜週二至週日 11:00–21:00
          </p>

          <a href="#menu" class="btn hero-cta">
            看看美味菜單並訂購
          </a>
        </div>
      </section>

      <!-- 今天放不放假 -->
      <HolidayChecker />
      <!-- 關於我們 -->
      <SectionLayout
        section-id="about"
        extra-class="about"
        title="關於我們"
      >
        <p>{{ aboutText }}</p>
      </SectionLayout>

      <!-- 美味菜單 -->
      <SectionLayout
        section-id="menu"
        title="美味菜單"
        content="挑選喜歡的餐點，加入購物車吧！"
      >
        <div class="menu-category-bar" role="tablist" aria-label="菜單分類">
          <button
            v-for="category in menuCategories"
            :key="category"
            type="button"
            class="menu-category-button"
            :class="{ active: selectedCategory === category }"
            role="tab"
            :aria-selected="selectedCategory === category"
            @click="selectMenuCategory(category)"
          >
            {{ category }}
            <span class="menu-category-count">
              {{ category === '全部' ? menuItems.length : menuItems.filter(item => item.category === category).length }}
            </span>
          </button>
        </div>
        <div class="menu-tools">
          <label>
            搜尋餐點
            <input v-model="menuSearch" type="search" placeholder="例如：草莓、咖啡、拉麵">
          </label>
          <label>
            價格上限（NT$）
            <input v-model="menuMaxPrice" type="number" min="0" inputmode="numeric" placeholder="例如：200">
          </label>
          <button type="button" class="btn btn-secondary menu-clear" @click="clearMenuFilters">
            清除篩選
          </button>
          <a href="#ai-assistant" class="btn menu-ai-link">不知道吃什麼？問 AI 助理</a>
        </div>
        <p class="menu-note">
          餐點圖片僅供參考。份量、辣度、加料與過敏原資料：待我補充；如有飲食限制，請先向店家確認。
          素食／辣度／過敏原篩選會在資料補齊後啟用。
        </p>
        <p class="menu-results" aria-live="polite">
          {{ selectedCategory === '全部' ? '完整菜單' : selectedCategory }}・共 {{ filteredMenuItems.length }} 項
        </p>
        <p v-if="filteredMenuItems.length === 0" class="menu-empty">
          找不到符合的餐點，請調整搜尋、分類或價格上限。
        </p>
        <div class="menu-container">
          <MenuCard
            v-for="item in filteredMenuItems"
            :key="item.title"
            :title="item.title"
            :category="item.category"
            :content="item.content"
            :image="item.image"
            :price="item.price"
            @add-to-cart="addToCart"
          />
        </div>
      </SectionLayout>

      <!-- 購物車 -->
      <SectionLayout
        section-id="cart"
        extra-class="cart-section"
        title="我的購物車"
      >
        <div class="cart-box">
          <ul id="cart-items">
            <li
              v-if="cart.length === 0"
              class="empty-cart"
            >
              目前還沒有選擇餐點。
            </li>

            <li
              v-for="(item, index) in cart"
              :key="`${item.name}-${item.price}`"
            >
              <span class="cart-item-name">
                {{ item.name }}
              </span>

              <span class="quantity-controls" :aria-label="`${item.name}數量`">
                <button type="button" :aria-label="`減少一份${item.name}`" :disabled="item.quantity <= 1" @click="changeQuantity(index, -1)">－</button>
                <strong>{{ item.quantity }}</strong>
                <button type="button" :aria-label="`增加一份${item.name}`" @click="changeQuantity(index, 1)">＋</button>
              </span>

              <span class="cart-item-price">
                {{ formatPrice(item.price * item.quantity) }}
              </span>

              <button
                type="button"
                class="remove-item"
                @click="removeFromCart(index)"
              >
                移除
              </button>
            </li>
          </ul>

          <div class="cart-total">
            總金額：
            <span id="total-price">
              {{ formatPrice(totalPrice) }}
            </span>
          </div>

          <form class="order-form" @submit.prevent="checkout">
            <h3>訂購資料</h3>
            <p class="order-note">
              請先填寫以下資料並確認內容。付款方式、是否提供外送、運費與最低消費：待我補充。
              目前按下確認只會整理訂購內容，尚未真正送出訂單，也不會完成付款。
            </p>
            <label>
              姓名
              <input v-model="orderName" type="text" autocomplete="name" placeholder="請輸入姓名">
            </label>
            <label>
              聯絡電話
              <input v-model="orderPhone" type="tel" autocomplete="tel" placeholder="請輸入聯絡電話">
            </label>
            <label>
              取餐方式
              <select v-model="orderMethod">
                <option value="">請選擇（提供方式待我補充）</option>
                <option value="到店取餐">到店取餐</option>
                <option value="外送（待我補充是否提供）">外送（待我補充是否提供）</option>
              </select>
            </label>
            <label>
              希望取餐／送達時間
              <input v-model="orderTime" type="datetime-local">
            </label>
            <label class="order-note-field">
              備註
              <textarea v-model="orderNote" rows="3" placeholder="例如：不要辣、餐具需求（店家是否能配合待我補充）"></textarea>
            </label>
            <div class="cart-actions">
              <button
                type="button"
                class="btn btn-secondary"
                :disabled="cart.length === 0"
                @click="clearCart"
              >
                清空購物車
              </button>
              <button
                type="submit"
                class="btn"
                :disabled="cart.length === 0"
              >
                確認訂購內容
              </button>
            </div>
          </form>

          <div v-if="orderSummary" class="order-summary" aria-live="polite">
            <h3>已整理的訂購內容</h3>
            <ul>
              <li v-for="item in orderSummary.items" :key="`${item.name}-${item.price}`">
                {{ item.name }} × {{ item.quantity }}：{{ formatPrice(item.price * item.quantity) }}
              </li>
            </ul>
            <p>總金額：<strong>{{ formatPrice(orderSummary.total) }}</strong></p>
            <p>{{ orderSummary.name }}・{{ orderSummary.phone }}</p>
            <p>{{ orderSummary.method }}・{{ orderSummary.time.replace('T', ' ') }}</p>
            <p v-if="orderSummary.note">備註：{{ orderSummary.note }}</p>
            <p class="order-warning">
              這份內容尚未送到店家。正式送單與付款方式：待我補充。
            </p>
          </div>

          <p class="message" aria-live="polite">
            {{ cartMessage }}
          </p>
        </div>
      </SectionLayout>

      <!-- 營業資訊 -->
      <SectionLayout
        section-id="info"
        extra-class="info-section"
        title="營業資訊"
      >
        <div class="info-container">
          <InfoCard
            v-for="info in infoItems"
            :key="info.title"
            :title="info.title"
            :content="info.content"
          />
        </div>
        <LocationPanel />
      </SectionLayout>
      

      <!-- 聯絡我們 -->
      <SectionLayout
        section-id="contact"
        extra-class="contact-section"
        title="聯絡我們"
        content="有任何問題或建議，歡迎填寫以下表單。按下寄送後會開啟 Gmail 寄信頁面，需要再確認並按下寄送；你填的資料只用於回覆這次留言，回覆時間待我補充。"
      >
        <form
          id="contact-form"
          @submit.prevent="submitContact"
        >
          <label for="customer-name">姓名</label>

          <input
            id="customer-name"
            v-model="customerName"
            type="text"
            placeholder="請輸入姓名"
            required
          >

          <label for="customer-email">
            Gmail 信箱
          </label>

          <input
            id="customer-email"
            v-model="customerEmail"
            type="email"
            placeholder="example@gmail.com"
            required
            @input="checkGmail"
          >

          <small
            :class="{
              'email-valid':
                emailMessage === 'Gmail 格式正確。'
            }"
            aria-live="polite"
          >
            {{ emailMessage }}
          </small>

          <label for="customer-message">
            留言內容
          </label>

          <textarea
            id="customer-message"
            v-model="customerMessage"
            rows="5"
            placeholder="請輸入您的問題或建議"
            required
          ></textarea>

          <button type="submit" class="btn">
            使用 Gmail 寄送
          </button>

          <p class="message" aria-live="polite">
            {{ contactMessage }}
          </p>
        </form>
      </SectionLayout>

      <!-- AI 點餐助理 -->
      <section id="ai-assistant">
        <h2>🤖 幸福食光 AI 點餐助理</h2>

        <p>
          不知道吃什麼嗎？AI 助理只根據本網站菜單與營業資訊推薦，不會編造未提供的地址、電話、付款或外送方式。
          推薦餐點可直接加入購物車，但不會自動送出訂單。
        </p>

        <div
          id="ai-chat-box"
          ref="aiChatBox"
          aria-live="polite"
        >
          <p
            v-for="(message, index) in aiMessages"
            :key="index"
            :class="message.type"
          >
            {{ message.text }}
          </p>
        </div>

        <div v-if="aiRecommendations.length" class="ai-recommendations">
          <article v-for="item in aiRecommendations" :key="item.title">
            <strong>{{ item.title }}</strong>
            <span>{{ item.category }}・{{ formatPrice(item.price) }}</span>
            <button
              type="button"
              class="btn"
              @click="addToCart({ name: item.title, price: item.price })"
            >
              加入購物車
            </button>
          </article>
        </div>

        <form
          id="ai-chat-form"
          @submit.prevent="sendAIMessage"
        >
          <label class="sr-only" for="ai-user-input">詢問 AI 點餐助理</label>
          <input
            id="ai-user-input"
            v-model="aiInput"
            type="text"
            placeholder="例如：推薦我 200 元以內的餐點"
            :disabled="aiBusy"
            required
          >

          <button
            id="ai-send-button"
            type="submit"
            :disabled="aiBusy"
          >
            {{ aiBusy ? '查詢中…' : '詢問 AI' }}
          </button>
        </form>

        <p id="ai-status" aria-live="polite">
          {{ aiStatus }}
        </p>
      </section>
      </template>
    </main>

    <!-- 頁尾 -->
    <footer class="footer">
      <p>
        © 2026 幸福食光餐廳｜用心料理，分享幸福
      </p>
    </footer>
  </div>
</template>
