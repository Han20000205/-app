<script lang="ts" setup>
/**
 * @description: 云帆学习考试系统 - 首页（智能自适应全端版）
 * @author: 码道可道
 * @date: 2025/12/27
 */
import { ref } from 'vue'

defineOptions({ name: 'Home' })

// 页面级配置
definePage({
  type: 'home',
  style: {
    navigationStyle: 'default',
    navigationBarTitleText: '云帆学习考试系统',
    navigationBarBackgroundColor: '#1890ff',
    navigationBarTextStyle: 'white',
    // 禁用原生页面回弹，由组件内部处理滚动逻辑，提升手感
    disableScroll: true,
    "app-plus": { "bounce": "none" }
  },
})

// --- 响应式状态 ---
const currentSwiperIndex = ref(0)

const swiperList = ref([
  { id: 1, image: 'https://mms1.baidu.com/it/u=143960351,2848848914&fm=253&app=120&f=JPEG?w=889&h=500' },
  { id: 2, image: 'https://img1.baidu.com/it/u=257681495,312745373&fm=253&fmt=auto&app=138&f=JPEG?w=750&h=500' },
  { id: 3, image: 'https://mms1.baidu.com/it/u=143960351,2848848914&fm=253&app=120&f=JPEG?w=889&h=500' },
])

const functionModules = ref([
  { id: 1, name: '培训计划', icon: 'i-carbon-workspace', color: '#44bb7b', path: '/pages/study/study' },
  { id: 2, name: '课程学习', icon: 'i-carbon-education', color: '#ff6b6b', path: '/pages/study/study' },
  { id: 3, name: '在线考试', icon: 'i-carbon-location', color: '#2ccbd1', path: '/pages/exam/exam' },
  { id: 4, name: '刷题训练', icon: 'i-carbon-flag', color: '#3a91f4', path: '/pages/practice/practice' },
  { id: 5, name: '知识竞赛', icon: 'i-carbon-flash', color: '#ffb92c', path: '/pages/exam/exam' },
  { id: 6, name: '积分商城', icon: 'i-carbon-shopping-bag', color: '#fe4f4f', path: '/pages/me/me' },
  { id: 7, name: '活动报名', icon: 'i-carbon-bullhorn', color: '#ff5c75', path: '/pages/me/me' },
  { id: 8, name: '问卷调查', icon: 'i-carbon-search', color: '#9d50bb', path: '/pages/me/me' },
])

// --- 逻辑函数 ---
function onSwiperChange(e: any) {
  currentSwiperIndex.value = e.detail.current
}

function handleModuleClick(item: any) {
  const tabbarPages = ['/pages/index/index', '/pages/study/study', '/pages/exam/exam', '/pages/practice/practice', '/pages/me/me']
  if (tabbarPages.includes(item.path)) {
    uni.switchTab({ url: item.path })
  } else {
    uni.navigateTo({ url: item.path })
  }
}
</script>

<template>
  <view class="home-container bg-[#f7f9fc]">
    
    <view class="swiper-box shrink-0">
      <swiper 
        class="h-48 w-full" 
        :indicator-dots="false" 
        :autoplay="true" 
        :circular="true" 
        @change="onSwiperChange"
      >
        <swiper-item v-for="item in swiperList" :key="item.id">
          <image :src="item.image" mode="aspectFill" class="h-full w-full shadow-inner" />
        </swiper-item>
      </swiper>
      <view class="indicator-dots flex justify-center gap-1.5 pointer-events-none">
        <view 
          v-for="(_, index) in swiperList" :key="index" 
          class="dot transition-all duration-300"
          :class="[index === currentSwiperIndex ? 'active' : '']"
        />
      </view>
    </view>

    <view class="px-3 mt-4 shrink-0">
      <view class="notice-bar flex items-center px-4 py-3 bg-white rounded-xl shadow-[0_2px_10px_rgba(0,0,0,0.02)]">
        <view class="i-carbon-notification text-xl text-[#ff5a5f] shrink-0" />
        <view class="ml-2 flex-1 text-[26rpx] text-[#4a86ad] font-medium truncate">云帆学习考试系统更新说明: v8.7.0</view>
        <view class="text-[24rpx] text-[#ff5a5f] font-bold ml-2 shrink-0">更多>></view>
      </view>
    </view>

    <view class="flex-1 overflow-y-auto overflow-x-hidden mt-4 px-3">
      <view class="scroll-content flex flex-col min-h-full">
        
        <view class="grid grid-cols-2 gap-3 pb-4">
          <view 
            v-for="item in functionModules" :key="item.id"
            class="module-card flex items-center bg-white p-4 rounded-2xl active:scale-95 transition-all"
            @click="handleModuleClick(item)"
          >
            <view class="icon-wrap flex shrink-0 items-center justify-center rounded-full" :style="{ backgroundColor: item.color }">
              <view :class="[item.icon, 'text-white text-xl']" />
            </view>
            <view class="ml-3 text-[28rpx] font-bold text-[#333]">{{ item.name }}</view>
          </view>
        </view>

      </view>
    </view>
  </view>
</template>

<style scoped lang="scss">
/* 容器全屏适配：核心 logic */
.home-container {
  height: 100vh;
  /* 适配 H5 和 微信小程序不同的底部安全距离 */
  /* #ifdef H5 */
  height: calc(100vh - 50px); /* 50px 通常是 H5 导航栏高度 */
  /* #endif */
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

/* 隐藏滚动条：三端统一隐藏 */
::-webkit-scrollbar {
  display: none;
  width: 0 !important;
  height: 0 !important;
  background: transparent;
}

.swiper-box {
  position: relative;
  .indicator-dots {
    position: absolute;
    bottom: 24rpx;
    left: 0;
    right: 0;
    .dot {
      width: 12rpx;
      height: 12rpx;
      border-radius: 50%;
      background: rgba(255, 255, 255, 0.5);
      &.active {
        width: 32rpx;
        border-radius: 6rpx;
        background: #ffffff;
      }
    }
  }
}

.module-card {
  /* 细微阴影和边框让卡片更精致 */
  box-shadow: 0 4rpx 16rpx rgba(0, 0, 0, 0.03);
  border: 2rpx solid #ffffff;
  
  .icon-wrap {
    width: 88rpx;
    height: 88rpx;
    /* 内部发光感 */
    box-shadow: inset 0 0 10rpx rgba(255, 255, 255, 0.2);
  }
}

/* 兼容性图标类：UnoCSS 样式兜底 */
[class^="i-carbon-"] {
  display: inline-block;
  width: 1.2em;
  height: 1.2em;
  background-color: currentColor;
  mask-repeat: no-repeat;
  mask-size: 100% 100%;
}

/* 针对小屏幕手机的样式优化：如果高度特别小 */
@media screen and (max-height: 600px) {
  .swiper-box .h-48 {
    height: 300rpx !important; /* 动态缩小轮播图给网格留出空间 */
  }
}
</style>