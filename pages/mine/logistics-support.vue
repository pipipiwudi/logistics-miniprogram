<template>
  <view class="container">
    <!-- 导航栏 -->
    <view class="nav-bar" :style="{ paddingTop: statusBarHeight + 'px' }">
      <view class="nav-back" @click="goBack">
        <uni-icons type="left" size="20" color="#333"></uni-icons>
      </view>
      <text class="nav-title">物流配套</text>
      <view class="nav-right"></view>
    </view>

    <!-- 标签栏 -->
    <view class="tab-bar">
      <view 
        v-for="(tab, index) in tabs" 
        :key="index" 
        class="tab-item" 
        :class="{ active: currentTab === index }"
        @click="switchTab(index)"
      >
        <text class="tab-text">{{ tab }}</text>
      </view>
    </view>
    <view class="tab-indicator" :style="{ left: indicatorLeft + 'rpx' }"></view>

    <!-- 服务商列表 -->
    <view class="service-list">
      <view 
        v-for="(item, index) in serviceList" 
        :key="index" 
        class="service-card"
        @click="onCompanyClick(index)"
      >
        <view class="service-info">
          <view class="service-icon">
            <uni-icons type="shop" size="40" color="#4D77DA"></uni-icons>
          </view>
          <view class="service-details">
            <text class="service-name">{{ item.name }}</text>
            <text class="service-address">{{ item.address }}    {{ item.distance }}</text>
          </view>
        </view>
        <view class="service-actions">
          <view class="action-btn favorite" @click.stop="toggleFavorite(index)">
            <text class="btn-text" :class="{ favorited: item.favorited }">
              {{ item.favorited ? '收藏成功' : '收藏' }}
            </text>
          </view>
          <view class="action-btn" @click.stop="makeCall(item.phone)">
            <text class="btn-text">拨号</text>
          </view>
          <view class="action-btn" @click.stop="navigate(item.address)">
            <text class="btn-text">导航</text>
          </view>
        </view>
      </view>
    </view>
  </view>
</template>

<script>
	export default {
		data() {
			return {
				statusBarHeight: 0,
				currentTab: 0,
				tabs: ['软件服务', '金融服务', '仓储服务'],
				indicatorLeft: 58,
				serviceList: [
					{
						name: '杭州阿里巴巴集团',
						address: '浙江省杭州市余杭区西溪街道',
						distance: '25.73km',
						phone: '13800138000',
						favorited: false
					},
					{
						name: '京东物流',
						address: '北京市大兴区亦庄经济开发区',
						distance: '12.45km',
						phone: '13900139000',
						favorited: false
					},
					{
						name: '顺丰速运',
						address: '广东省深圳市南山区科技园',
						distance: '8.92km',
						phone: '13700137000',
						favorited: false
					}
				]
			}
		},
		onLoad() {
			console.log('[LogisticsSupport] Page loaded');
			this.statusBarHeight = uni.getSystemInfoSync().statusBarHeight || 0;
		},
		methods: {
			goBack() {
				uni.navigateBack();
			},

			switchTab(index) {
				this.currentTab = index;
				this.indicatorLeft = 58 + index * 235;
			},

			toggleFavorite(index) {
				this.serviceList[index].favorited = !this.serviceList[index].favorited;
				if (this.serviceList[index].favorited) {
					uni.showToast({
						title: '收藏成功',
						icon: 'none'
					});
				}
			},

			makeCall(phone) {
				uni.makePhoneCall({
					phoneNumber: phone
				});
			},

			navigate(address) {
				uni.showToast({
					title: '正在导航到：' + address,
					icon: 'none'
				});
			},

			onCompanyClick(index) {
				uni.navigateTo({ url: '/pages/mine/company-detail?id=' + (index + 1) });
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

/* 标签栏 */
.tab-bar {
	display: flex;
	background: #fff;
	height: 98rpx;
	align-items: center;
	padding: 0 22rpx;
}

.tab-item {
	flex: 1;
	display: flex;
	align-items: center;
	justify-content: center;
	height: 100%;
}

.tab-text {
	font-size: 32rpx;
	color: #333;
	font-family: 'PingFangSC-Regular', 'PingFang SC', sans-serif;
	transition: color 0.3s;
}

.tab-item.active .tab-text {
	color: #333;
	font-weight: 500;
}

.tab-indicator {
	position: absolute;
	width: 164rpx;
	height: 8rpx;
	background: #F59A23;
	border-radius: 2rpx;
	top: 274rpx;
	left: 44rpx;
	transition: left 0.3s;
}

/* 服务商列表 */
.service-list {
	padding: 6rpx;
	flex: 1;
}

.service-card {
	background: #fff;
	border-radius: 0;
	padding: 42rpx 30rpx 32rpx;
	margin-bottom: 6rpx;
}

.service-info {
	display: flex;
	align-items: flex-start;
	margin-bottom: 32rpx;
}

.service-icon {
	width: 80rpx;
	height: 80rpx;
	display: flex;
	align-items: center;
	justify-content: center;
	background: #F5F7FA;
	border-radius: 8rpx;
	margin-right: 24rpx;
}

.service-details {
	flex: 1;
	display: flex;
	flex-direction: column;
}

.service-name {
	font-size: 32rpx;
	font-weight: 650;
	color: #333;
	margin-bottom: 16rpx;
	font-family: 'PingFangSC-Semibold', 'PingFang SC Semibold', 'PingFang SC', sans-serif;
}

.service-address {
	font-size: 26rpx;
	color: #666;
	font-family: 'PingFangSC-Regular', 'PingFang SC', sans-serif;
}

.service-actions {
	display: flex;
	justify-content: space-between;
}

.action-btn {
	width: 156rpx;
	height: 52rpx;
	border: 2rpx solid #D7D7D7;
	border-radius: 10rpx;
	display: flex;
	align-items: center;
	justify-content: center;
	background: #fff;
}

.action-btn.favorite {
	background: #F59A23;
	border-color: #D7D7D7;
}

.action-btn.favorite .btn-text {
	color: #fff;
}

.btn-text {
	font-size: 26rpx;
	color: #333;
	font-family: 'PingFangSC-Regular', 'PingFang SC', sans-serif;
}

.btn-text.favorited {
	color: #fff;
}
</style>
