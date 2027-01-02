<script setup>
import { computed, ref, watch } from 'vue'

// 餐廳實際位置：待我補充。依網站主人同意，先用明確標示的示意座標展示功能；
// 這不是餐廳實際位置，正式使用前必須換成實際地址與經緯度。
const restaurantLocation = {
  name: '幸福食光餐廳（示意位置）',
  address: '示意位置：台北車站附近（假設座標，非餐廳實際位置；實際地址待我補充）',
  lat: 25.0478,
  lng: 121.517,
  isDemo: true
}

const locating = ref(false)
const travelMode = ref('driving')
const userLocation = ref(null)
const locationMessage = ref('按下按鈕後，瀏覽器才會詢問是否允許定位。')
const routeInfo = ref(null)
const routeLoading = ref(false)
const routeError = ref('')

const travelModeLabel = computed(() => ({
  driving: '開車',
  walking: '步行',
  transit: '大眾運輸',
  bicycling: '騎自行車'
}[travelMode.value]))

const routeDurationText = computed(() => {
  if (!routeInfo.value) return ''
  const minutes = Math.max(1, Math.round(routeInfo.value.durationSeconds / 60))
  if (minutes < 60) return `約 ${minutes} 分鐘`
  const hours = Math.floor(minutes / 60)
  const rest = minutes % 60
  return rest ? `約 ${hours} 小時 ${rest} 分鐘` : `約 ${hours} 小時`
})

async function loadRouteEstimate() {
  routeInfo.value = null
  routeError.value = ''
  if (!userLocation.value) return
  if (travelMode.value === 'transit') return

  const services = {
    driving: 'https://routing.openstreetmap.de/routed-car/route/v1/driving',
    walking: 'https://routing.openstreetmap.de/routed-foot/route/v1/driving',
    bicycling: 'https://routing.openstreetmap.de/routed-bike/route/v1/driving'
  }
  const service = services[travelMode.value]
  if (!service) return

  routeLoading.value = true
  try {
    const from = `${userLocation.value.lng},${userLocation.value.lat}`
    const to = `${restaurantLocation.lng},${restaurantLocation.lat}`
    const response = await fetch(`${service}/${from};${to}?overview=false&steps=false`)
    if (!response.ok) throw new Error('route failed')
    const data = await response.json()
    const route = data.routes?.[0]
    if (!route) throw new Error('no route')
    routeInfo.value = {
      durationSeconds: route.duration,
      distanceKm: route.distance / 1000
    }
  } catch {
    routeError.value = '暫時算不出預估時間，請按導航按鈕到地圖查看。'
  } finally {
    routeLoading.value = false
  }
}

watch([userLocation, travelMode], loadRouteEstimate)

const distanceKm = computed(() => {
  if (!userLocation.value || !restaurantLocation) return null
  const toRad = value => value * Math.PI / 180
  const earthRadiusKm = 6371
  const dLat = toRad(restaurantLocation.lat - userLocation.value.lat)
  const dLng = toRad(restaurantLocation.lng - userLocation.value.lng)
  const a =
    Math.sin(dLat / 2) ** 2 +
    Math.cos(toRad(userLocation.value.lat)) *
      Math.cos(toRad(restaurantLocation.lat)) *
      Math.sin(dLng / 2) ** 2
  return earthRadiusKm * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a))
})

const userMapUrl = computed(() => {
  if (!userLocation.value) return ''
  const { lat, lng } = userLocation.value
  return `https://www.openstreetmap.org/?mlat=${lat}&mlon=${lng}#map=17/${lat}/${lng}`
})

const directionsUrl = computed(() => {
  if (!userLocation.value || !restaurantLocation) return ''
  const origin = `${userLocation.value.lat},${userLocation.value.lng}`
  const destination = `${restaurantLocation.lat},${restaurantLocation.lng}`
  return `https://www.google.com/maps/dir/?api=1&origin=${encodeURIComponent(origin)}&destination=${encodeURIComponent(destination)}&travelmode=${travelMode.value}`
})

function locateUser() {
  if (!('geolocation' in navigator)) {
    locationMessage.value = '這個瀏覽器不支援定位，請改用手機或更新瀏覽器。'
    return
  }

  locating.value = true
  locationMessage.value = '正在取得你的位置…'

  navigator.geolocation.getCurrentPosition(
    position => {
      userLocation.value = {
        lat: position.coords.latitude,
        lng: position.coords.longitude,
        accuracy: Math.round(position.coords.accuracy)
      }
      locating.value = false
      locationMessage.value = restaurantLocation?.isDemo
        ? '已取得你的位置。目前以示意餐廳位置計算距離，導航目的地也是示意位置。'
        : '已取得你的位置，可以查看距離並開啟導航。'
    },
    error => {
      locating.value = false
      userLocation.value = null
      locationMessage.value =
        error.code === error.PERMISSION_DENIED
          ? '你尚未允許定位。想使用時，請在瀏覽器允許這個網站取得位置。'
          : '暫時無法取得位置，請確認裝置定位已開啟後再試一次。'
    },
    { enableHighAccuracy: true, timeout: 10000, maximumAge: 60000 }
  )
}
</script>

<template>
  <div id="location" class="location-panel">
    <div class="location-copy">
      <h3>定位與導航</h3>
      <p v-if="restaurantLocation">
        {{ restaurantLocation.isDemo ? '示意餐廳位置' : '餐廳位置' }}：{{ restaurantLocation.address }}
      </p>
      <p v-if="restaurantLocation?.isDemo" class="location-demo-warning">
        這是為了展示定位與導航功能而假設的位置，請勿依此前往餐廳；實際地址仍待我補充。
      </p>
      <p v-else>
        餐廳實際地址與座標：<strong>待我補充</strong>。補上後，這裡會顯示你與餐廳的距離，並提供導航按鈕。
      </p>
      <p class="location-privacy">
        定位只會在你按下按鈕並同意後啟用；本站不會儲存你的位置。
        計算預估時間時，你的座標會傳給 OpenStreetMap 路線服務；點開外部地圖連結時，座標也會傳給該地圖服務。
      </p>
    </div>

    <div class="location-actions">
      <button type="button" class="btn" :disabled="locating" @click="locateUser">
        {{ locating ? '定位中…' : '取得我的位置' }}
      </button>
      <a
        v-if="userLocation"
        class="btn btn-secondary"
        :href="userMapUrl"
        target="_blank"
        rel="noopener noreferrer"
      >
        在地圖查看我的位置
      </a>
      <label class="travel-mode">
        導航方式
        <select v-model="travelMode">
          <option value="driving">開車</option>
          <option value="walking">步行</option>
          <option value="transit">大眾運輸</option>
          <option value="bicycling">騎自行車</option>
        </select>
      </label>
      <a
        v-if="directionsUrl"
        class="btn"
        :href="directionsUrl"
        target="_blank"
        rel="noopener noreferrer"
      >
        {{ restaurantLocation?.isDemo ? '導航到示意位置' : '導航到餐廳' }}
      </a>
      <button v-else type="button" class="btn" disabled>
        {{ restaurantLocation?.isDemo ? '導航到示意位置（先取得我的位置）' : '導航到餐廳（先取得我的位置）' }}
      </button>
    </div>

    <p class="location-message" aria-live="polite">{{ locationMessage }}</p>

    <dl v-if="userLocation" class="location-result">
      <div>
        <dt>你的座標</dt>
        <dd>{{ userLocation.lat.toFixed(6) }}, {{ userLocation.lng.toFixed(6) }}</dd>
      </div>
      <div>
        <dt>定位精度</dt>
        <dd>約 {{ userLocation.accuracy }} 公尺</dd>
      </div>
      <div>
        <dt>{{ restaurantLocation?.isDemo ? '與示意位置距離' : '與餐廳距離' }}</dt>
        <dd v-if="routeInfo">路線約 {{ routeInfo.distanceKm.toFixed(1) }} 公里</dd>
        <dd v-else-if="distanceKm !== null">直線約 {{ distanceKm.toFixed(1) }} 公里</dd>
        <dd v-else>待我補充餐廳位置</dd>
      </div>
      <div>
        <dt>{{ travelModeLabel }}預估時間</dt>
        <dd v-if="routeLoading">計算中…</dd>
        <dd v-else-if="routeInfo">{{ routeDurationText }}</dd>
        <dd v-else-if="travelMode === 'transit'">按導航按鈕到地圖查看班次與時間</dd>
        <dd v-else>{{ routeError || '計算中…' }}</dd>
      </div>
    </dl>
    <p v-if="userLocation" class="location-note">
      預估時間依路線距離計算，不含即時路況、等車與停車時間；實際時間以導航地圖為準。
      <span v-if="restaurantLocation?.isDemo">目前終點是示意位置，不是餐廳實際位置。</span>
    </p>
  </div>
</template>

<style scoped>
.location-panel {
  max-width: 1150px;
  margin: 28px auto 0;
  padding: 28px;
  border: 2px solid #c7d4c5;
  border-radius: 16px;
  background: #fff;
  box-shadow: 0 5px 18px rgba(40, 45, 35, .1);
  text-align: left;
  scroll-margin-top: 110px;
}
.location-copy h3 {
  margin-bottom: 10px;
  color: var(--green);
  font-size: 24px;
}
.location-copy p { color: var(--muted); }
.location-privacy { margin-top: 10px; font-size: 14px; }
.location-demo-warning {
  margin-top: 10px; padding: 10px 12px; border-radius: 10px;
  color: #7a4a12 !important; background: #fff4dd; font-weight: 700;
}
.location-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 20px;
}
.location-actions .btn { margin-top: 0; min-height: 48px; }
.travel-mode {
  display: flex; flex-direction: column; gap: 5px;
  color: var(--green); font-size: 13px; font-weight: 700;
}
.travel-mode select {
  min-height: 48px; padding: 10px 12px; border: 2px solid #b9a995;
  border-radius: 10px; background: #fff; color: var(--text);
}
.location-message { margin-top: 16px; color: #397345; }
.location-note { margin-top: 12px; color: var(--muted); font-size: 14px; }
.location-result {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 14px;
  margin-top: 18px;
}
.location-result div {
  padding: 14px;
  border-radius: 12px;
  background: #f2f7ef;
}
.location-result dt { color: var(--muted); font-size: 13px; font-weight: 700; }
.location-result dd { color: var(--green-dark); font-weight: 800; overflow-wrap: anywhere; }
@media (max-width: 700px) {
  .location-panel { padding: 20px 16px; }
  .location-actions .btn, .travel-mode, .travel-mode select { width: 100%; text-align: center; }
  .location-result { grid-template-columns: 1fr; }
}
</style>
