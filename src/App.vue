
<script setup>
import { ref, computed, nextTick, onMounted, onBeforeUnmount } from 'vue'

import MenuCard from './components/MenuCard.vue'
import InfoCard from './components/InfoCard.vue'
import SectionLayout from './components/SectionLayout.vue'
import Map3D from './components/Map3D.vue'
import HolidayChecker from './components/HolidayChecker.vue'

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


const menuCategories = ['全部', '主餐', '飲料', '蛋糕', '甜點']
const selectedCategory = ref('全部')
const filteredMenuItems = computed(() =>
  selectedCategory.value === '全部'
    ? menuItems
    : menuItems.filter(item => item.category === selectedCategory.value)
)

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

  document.querySelectorAll('main.page-scroll-content .menu-card, main.page-scroll-content .info-card')
    .forEach((card, index) => card.style.setProperty('--reveal-delay', `${(index % 6) * 55}ms`))

  targets.forEach(target => target.classList.add('scroll-reveal'))

  if (!('IntersectionObserver' in window)) {
    targets.forEach(target => target.classList.add('is-visible'))
    return
  }

  if (!scrollRevealObserver) {
    scrollRevealObserver = new IntersectionObserver((entries, observer) => {
      entries.forEach(entry => {
        if (!entry.isIntersecting) return
        entry.target.classList.add('is-visible')
        observer.unobserve(entry.target)
      })
    }, { threshold: 0.15 })
  }

  targets.forEach(target => {
    if (target.classList.contains('is-visible') || target.dataset.scrollRevealObserved === 'true') return
    target.dataset.scrollRevealObserved = 'true'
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

function removeFromCart(index) {
  cart.value.splice(index, 1)
  cartMessage.value = '已移除餐點。'
}

function clearCart() {
  cart.value = []
  cartMessage.value = '購物車已清空。'
}

function checkout() {
  if (cart.value.length === 0) {
    cartMessage.value = '請先選擇至少一項餐點。'
    return
  }

  const details = cart.value
    .map(item =>
      `${item.name} × ${item.quantity}：${formatPrice(item.price * item.quantity)}`
    )
    .join('\n')

  alert(
    `訂購內容：\n${details}\n\n` +
    `總金額：${formatPrice(totalPrice.value)}\n\n` +
    '這是前端示範，尚未真正建立或送出訂單。'
  )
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
// 5. LM Studio AI 點餐助理
// =====================================

const LM_STUDIO_URL = 'http://localhost:1234/v1'

// 如果 LM Studio 設定了 API Token，填在這裡
const LM_STUDIO_API_KEY = ''

const FALLBACK_ANSWER =
  '目前幸福食光網站資料不足，請聯繫業主確認。'

const aiInput = ref('')
const aiBusy = ref(false)
const aiStatus = ref('')
const aiChatBox = ref(null)

const aiMessages = ref([
  {
    type: 'assistant-message',
    text: 'AI：你好！我是幸福食光 AI 助理，可以幫你查詢網站上提供的餐點、價格及營業資訊。'
  }
])

let aiHistory = []

function buildKnowledgeContext() {
  const menuText = menuItems
    .map(item =>
      `- ${item.title}：NT$ ${item.price}；介紹：${item.content}`
    )
    .join('\n')

  const infoText = infoItems
    .map(item =>
      `- ${item.title}：${item.content.replace(/\n/g, '；')}`
    )
    .join('\n')

  return `
【幸福食光網站目前提供的資料】

餐廳介紹：
${aboutText}

菜單：
${menuText}

營業資訊：
${infoText}

【回答限制】
1. 只能把上述資料當作幸福食光餐廳的事實依據。
2. 不得自行增加菜色、價格、折扣、食材、過敏原、地址、電話、付款方式、外送方式或訂位規則。
3. 若顧客詢問的內容在資料中沒有明確答案，必須直接回答：「${FALLBACK_ANSWER}」
4. 餐廳地址尚未設定時，不可把提示文字當成實際地址。
5. 可以根據已知菜單價格計算預算組合，必須正確列出餐點及總額。
6. 不可聲稱已完成訂餐、付款、訂位或送出訂單。
7. 使用繁體中文，親切、簡潔回答。
`
}

function getHeaders(includeJson = false) {
  const headers = {}

  if (includeJson) {
    headers['Content-Type'] = 'application/json'
  }

  if (LM_STUDIO_API_KEY) {
    headers.Authorization = `Bearer ${LM_STUDIO_API_KEY}`
  }

  return headers
}

async function getLMStudioModel() {
  const response = await fetch(
    `${LM_STUDIO_URL}/models`,
    { headers: getHeaders() }
  )

  if (!response.ok) {
    throw new Error('無法取得模型，請檢查 LM Studio API 設定。')
  }

  const data = await response.json()

  if (!data.data || data.data.length === 0) {
    throw new Error('LM Studio 尚未載入模型。')
  }

  return data.data[0].id
}

async function scrollChatToBottom() {
  await nextTick()

  if (aiChatBox.value) {
    aiChatBox.value.scrollTop =
      aiChatBox.value.scrollHeight
  }
}

async function sendAIMessage() {
  const question = aiInput.value.trim()

  if (!question || aiBusy.value) return

  aiBusy.value = true
  aiStatus.value = '幸福食光 AI 正在查詢網站資料…'

  aiMessages.value.push({
    type: 'user-message',
    text: `你：${question}`
  })

  aiInput.value = ''

  const loadingMessage = {
    type: 'assistant-message',
    text: 'AI：正在整理網站資料…'
  }

  aiMessages.value.push(loadingMessage)
  await scrollChatToBottom()

  try {
    const model = await getLMStudioModel()

    const response = await fetch(
      `${LM_STUDIO_URL}/chat/completions`,
      {
        method: 'POST',
        headers: getHeaders(true),
        body: JSON.stringify({
          model,
          messages: [
            {
              role: 'system',
              content:
                '你是幸福食光餐廳的官方 AI 客服與點餐助理。\n' +
                buildKnowledgeContext()
            },
            ...aiHistory,
            {
              role: 'user',
              content: question
            }
          ],
          temperature: 0.1,
          max_tokens: 800,
          stream: false
        })
      }
    )

    const data = await response.json()

    if (!response.ok) {
      throw new Error(
        data.error?.message || 'LM Studio 回應錯誤。'
      )
    }

    const answer =
      data.choices?.[0]?.message?.content?.trim()

    if (!answer) {
      throw new Error('AI 沒有產生回答。')
    }

    loadingMessage.text = `AI：${answer}`

    aiHistory.push(
      { role: 'user', content: question },
      { role: 'assistant', content: answer }
    )

    aiHistory = aiHistory.slice(-10)

    aiStatus.value = '幸福食光 AI 已準備好繼續服務！'
  } catch (error) {
    loadingMessage.text =
      `AI 連線失敗：${error.message}`

    aiStatus.value =
      '請確認 LM Studio 已啟動、模型已載入，且 Local Server 已開啟。'
  } finally {
    aiBusy.value = false
    await scrollChatToBottom()
  }
}
</script>

<template>
  <div>
    <!-- 導覽列 -->
    <header class="header">
      <div class="logo">幸福食光餐廳</div>

      <nav>
        <a href="#home">首頁</a>
        <a href="#about">關於我們</a>
        <a href="#holiday-checker">今天放不放假</a>
        <a href="#restaurant-world">3D 餐廳世界</a>
        <a href="#menu">美味菜單</a>
        <a href="#cart">購物車</a>
        <a href="#info">營業資訊</a>
        <a href="#contact">聯絡我們</a>
      </nav>
    </header>

    <main class="page-scroll-content">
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

          <a href="#menu" class="btn">
            看看美味菜單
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

      <!-- 幸福食光餐廳中心式 3D 主題場景 -->
      <Map3D :menu="menuItems" />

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
        <p class="menu-results" aria-live="polite">
          {{ selectedCategory === '全部' ? '完整菜單' : selectedCategory }}・共 {{ filteredMenuItems.length }} 項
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
                {{ item.name }} × {{ item.quantity }}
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

          <div class="cart-actions">
            <button
              type="button"
              class="btn btn-secondary"
              @click="clearCart"
            >
              清空購物車
            </button>

            <button
              type="button"
              class="btn"
              @click="checkout"
            >
              確認訂購
            </button>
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
      </SectionLayout>
      

      <!-- 聯絡我們 -->
      <SectionLayout
        section-id="contact"
        extra-class="contact-section"
        title="聯絡我們"
        content="有任何問題或建議，歡迎填寫以下表單。"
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
          不知道吃什麼嗎？讓 AI 根據本網站的菜單與營業資訊幫你推薦！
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

        <form
          id="ai-chat-form"
          @submit.prevent="sendAIMessage"
        >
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
    </main>

    <!-- 頁尾 -->
    <footer class="footer">
      <p>
        © 2026 幸福食光餐廳｜用心料理，分享幸福
      </p>
    </footer>
  </div>
</template>
