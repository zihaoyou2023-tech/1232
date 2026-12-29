
<script setup>
defineProps({
  title: {
    type: String,
    required: true
  },
  content: {
    type: String,
    required: true
  },
  category: {
    type: String,
    default: ''
  },
  image: {
    type: String,
    default: ''
  },
  price: {
    type: Number,
    required: true
  }
})

const emit = defineEmits(['add-to-cart'])
const fallbackImage = `${import.meta.env.BASE_URL}images/hero-steak.webp`

function handleImageError(event) {
  const image = event.currentTarget
  if (image.dataset.fallbackApplied === 'true') return
  image.dataset.fallbackApplied = 'true'
  image.src = fallbackImage
}
</script>

<template>
  <div class="menu-card">
    <div class="menu-card-image">
      <img
        :src="image || fallbackImage"
        :alt="`${title}餐點照片`"
        loading="lazy"
        decoding="async"
        @error="handleImageError"
      >
    </div>

    <div class="menu-content">
      <span v-if="category" class="menu-card-category">{{ category }}</span>
      <h3>{{ title }}</h3>
      <p>{{ content }}</p>

      <p class="menu-card-details">
        份量、辣度、加料、過敏原：待我補充<br>
        圖片僅供參考
      </p>

      <span class="price">
        NT$ {{ price.toLocaleString('zh-TW') }}
      </span>

      <button
        type="button"
        class="btn add-to-cart"
        @click="emit('add-to-cart', {
          name: title,
          price: price
        })"
      >
        加入購物車
      </button>
    </div>
  </div>
</template>
