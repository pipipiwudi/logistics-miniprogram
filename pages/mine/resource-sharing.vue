<template>
  <view class="container">
    <!-- 导航栏 -->
    <view class="nav-bar" :style="{ paddingTop: statusBarHeight + 'px' }">
      <view class="nav-back" @click="goBack">
        <uni-icons type="left" size="20" color="#333"></uni-icons>
      </view>
      <text class="nav-title">资源共享</text>
      <view class="nav-right"></view>
    </view>

    <!-- 顶部横幅 -->
    <view class="banner-section">
      <image class="banner-image" src="/static/home/banner_resource.png" mode="aspectFill"></image>
    </view>

    <!-- 资源卡片列表 -->
    <view class="resource-list">
      <!-- TMS系统卡片 -->
      <view class="resource-card" @click="viewTMSDetail">
        <text class="resource-title">智能化TMS系统，助力中小企业提高管理效率</text>
        <image class="resource-image" src="/static/home/resource_tms.png" mode="aspectFill"></image>
      </view>

      <!-- 智慧物流产业园卡片 -->
      <view class="resource-card" @click="viewParkDetail">
        <text class="resource-title">智慧物流产业园</text>
        <image class="resource-image" src="/static/home/resource_park.png" mode="aspectFill"></image>
      </view>
    </view>
  </view>
</template>

<script>
	export default {
		data() {
			return {
				statusBarHeight: 0
			}
		},
		onLoad() {
			console.log('[ResourceSharing] Page loaded');
			this.statusBarHeight = uni.getSystemInfoSync().statusBarHeight || 0;
		},
		methods: {
			goBack() {
				uni.navigateBack();
			},

			viewTMSDetail() {
				uni.showToast({
					title: '查看TMS系统详情',
					icon: 'none'
				});
			},

			viewParkDetail() {
				uni.showToast({
					title: '查看智慧物流产业园详情',
					icon: 'none'
				});
			}
		}
	}
</script>

<style lang="scss">
page {
	background-color: #F2F2F2;
}

.container {
	width: 100%;
	min-height: 100vh;
	display: flex;
	flex-direction: column;
	background: #F2F2F2;
}

/* 导航栏 */
.nav-bar {
	display: flex;
	align-items: center;
	justify-content: space-between;
	padding: 20rpx 32rpx;
	background: #F2F2F2;
}

.nav-back {
	width: 56rpx;
	height: 56rpx;
	display: flex;
	align-items: center;
	justify-content: center;
}

.nav-title {
	font-size: 32rpx;
	font-weight: 650;
	color: #333;
	font-family: 'PingFangSC-Semibold', 'PingFang SC Semibold', 'PingFang SC', sans-serif;
}

.nav-right {
	width: 56rpx;
}

/* 顶部横幅 */
.banner-section {
	width: 100%;
	height: 134rpx;
	background: #D7D7D7;
	display: flex;
	align-items: center;
	justify-content: center;
	padding: 0 24rpx;
}

.banner-image {
	width: 338rpx;
	height: 84rpx;
}

/* 资源卡片列表 */
.resource-list {
	padding: 0 6rpx 24rpx;
}

.resource-card {
	background: #fff;
	border-radius: 0;
	padding: 24rpx 18rpx 0;
	margin-bottom: 6rpx;
	display: flex;
	flex-direction: column;
}

.resource-title {
	font-size: 24rpx;
	font-weight: 650;
	color: #333;
	margin-bottom: 24rpx;
	font-family: 'PingFangSC-Semibold', 'PingFang SC Semibold', 'PingFang SC', sans-serif;
}

.resource-image {
	width: 684rpx;
	height: 212rpx;
	background: #F5F5F5;
	border-radius: 8rpx;
}
</style>
