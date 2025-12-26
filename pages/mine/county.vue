<template>
	<view class="container">
		<!-- 顶部起止地点选择框 -->
		<view class="location-selector">
			<view class="selector-item">
				<view class="location-icon start-icon">
					<text class="icon-circle"></text>
				</view>
				<view class="location-input">
					<text class="location-label">出发地</text>
					<input type="text" v-model="startLocation" placeholder="请选择出发地" class="input-field" />
				</view>
			</view>
			
			<view class="divider-line">
				<view class="line"></view>
			</view>
			
			<view class="selector-item">
				<view class="location-icon end-icon">
					<text class="icon-square"></text>
				</view>
				<view class="location-input">
					<text class="location-label">目的地</text>
					<input type="text" v-model="endLocation" placeholder="请选择目的地" class="input-field" />
				</view>
			</view>
		</view>

		<!-- 供应商列表 -->
		<view class="supplier-list">
			<view class="supplier-card" v-for="(supplier, index) in supplierList" :key="index">
				<!-- 公司基本信息 -->
				<view class="company-info">
					<image class="company-logo" :src="supplier.logo" mode="aspectFill"></image>
					<view class="company-details">
						<text class="company-name">{{ supplier.name }}</text>
						<view class="company-route">
							<text class="route-text">{{ supplier.route }}</text>
						</view>
						<view class="company-address">
							<text class="address-icon">📍</text>
							<text class="address-text">{{ supplier.address }}</text>
						</view>
					</view>
				</view>

				<!-- 统计数据 -->
				<view class="stats-container">
					<view class="stat-item">
						<text class="stat-value">{{ supplier.viewCount }}</text>
						<text class="stat-label">浏览量</text>
					</view>
					<view class="stat-item">
						<text class="stat-value">{{ supplier.pushCount }}</text>
						<text class="stat-label">推送量</text>
					</view>
					<view class="stat-item">
						<text class="stat-value">{{ supplier.orderCount }}</text>
						<text class="stat-label">接单量</text>
					</view>
					<view class="stat-item">
						<text class="stat-value">{{ supplier.shareCount }}</text>
						<text class="stat-label">分享量</text>
					</view>
				</view>

				<!-- 操作按钮 -->
				<view class="action-buttons">
					<view class="btn btn-detail" @click="viewDetail(supplier)">
						<text class="btn-text">查看详情</text>
					</view>
					<view class="btn btn-order" @click="placeOrder(supplier)">
						<text class="btn-text">下单发货</text>
					</view>
					<view class="btn btn-phone" @click="callPhone(supplier)">
						<text class="btn-text">打电话</text>
					</view>
				</view>
			</view>
		</view>

		<!-- 电话弹窗 -->
		<view class="phone-modal" v-if="showPhoneModal" @click="closePhoneModal">
			<view class="phone-content" @click.stop>
				<view class="phone-header">
					<view class="phone-icon">
						<text class="icon-phone">📞</text>
					</view>
					<text class="phone-title">呼叫 {{ currentPhone }}</text>
				</view>
				<view class="phone-footer">
					<view class="call-btn" @click="makePhoneCall">
						<text>呼叫</text>
					</view>
					<view class="cancel-btn" @click="closePhoneModal">
						<text>取消</text>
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
				startLocation: '',
				endLocation: '',
				showPhoneModal: false,
				currentPhone: '',
				supplierList: [
					{
						id: 1,
						logo: '/static/home/icon_company.png',
						name: '顺通物流有限公司',
						route: '上海市浦东新区 → 江苏省苏州市',
						address: '上海市浦东新区张江高科技园区科苑路88号',
						phone: '17612127031',
						viewCount: 1280,
						pushCount: 856,
						orderCount: 423,
						shareCount: 215
					},
					{
						id: 2,
						logo: '/static/home/icon_company.png',
						name: '通达配送服务有限公司',
						route: '上海市闵行区 → 浙江省杭州市',
						address: '上海市闵行区七宝镇中春路7755号',
						phone: '17612127032',
						viewCount: 956,
						pushCount: 642,
						orderCount: 318,
						shareCount: 156
					},
					{
						id: 3,
						logo: '/static/home/icon_company.png',
						name: '县域物流配送中心',
						route: '上海市松江区 → 江苏省南京市',
						address: '上海市松江区车墩镇北松公路5188号',
						phone: '17612127033',
						viewCount: 1124,
						pushCount: 735,
						orderCount: 389,
						shareCount: 198
					},
					{
						id: 4,
						logo: '/static/home/icon_company.png',
						name: '农村合作物流网点',
						route: '上海市青浦区 → 浙江省宁波市',
						address: '上海市青浦区华新镇华志路1555号',
						phone: '17612127034',
						viewCount: 789,
						pushCount: 523,
						orderCount: 267,
						shareCount: 134
					},
					{
						id: 5,
						logo: '/static/home/icon_company.png',
						name: '快捷配送有限公司',
						route: '上海市嘉定区 → 江苏省无锡市',
						address: '上海市嘉定区马陆镇宝安公路2999号',
						phone: '17612127035',
						viewCount: 1034,
						pushCount: 698,
						orderCount: 356,
						shareCount: 178
					}
				]
			}
		},
		onLoad() {
			console.log('[County] Page loaded');
		},
		methods: {
			viewDetail(supplier) {
				console.log('[County] View detail:', supplier.name);
				uni.navigateTo({
					url: `/pages/mine/company-detail?id=${supplier.id}`
				});
			},

			placeOrder(supplier) {
				console.log('[County] Place order:', supplier.name);
				const routeParts = supplier.route.split(' → ');
				const startCity = routeParts[0] || '';
				const endCity = routeParts[1] || '';
				
				uni.navigateTo({
					url: `/pages/orders/create?companyName=${encodeURIComponent(supplier.name)}&startCity=${encodeURIComponent(startCity)}&endCity=${encodeURIComponent(endCity)}`
				});
			},

			callPhone(supplier) {
				console.log('[County] Call phone:', supplier.phone);
				this.currentPhone = supplier.phone;
				this.showPhoneModal = true;
			},

			closePhoneModal() {
				this.showPhoneModal = false;
			},

			makePhoneCall() {
				uni.makePhoneCall({
					phoneNumber: this.currentPhone,
					success: () => {
						console.log('[County] Phone call successful');
					},
					fail: (err) => {
						console.log('[County] Phone call failed:', err);
					}
				});
				this.closePhoneModal();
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

	/* 起止地点选择框 */
	.location-selector {
		background: #fff;
		padding: 32rpx 24rpx;
		margin: 24rpx;
		border-radius: 16rpx;
		box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.08);
	}

	.selector-item {
		display: flex;
		align-items: center;
		padding: 16rpx 0;
	}

	.location-icon {
		width: 48rpx;
		height: 48rpx;
		display: flex;
		align-items: center;
		justify-content: center;
		margin-right: 24rpx;
	}

	.start-icon {
		.icon-circle {
			width: 24rpx;
			height: 24rpx;
			background: #4D77DA;
			border-radius: 50%;
			display: block;
		}
	}

	.end-icon {
		.icon-square {
			width: 24rpx;
			height: 24rpx;
			background: #FF6B6B;
			border-radius: 4rpx;
			display: block;
		}
	}

	.location-input {
		flex: 1;
		display: flex;
		flex-direction: column;
	}

	.location-label {
		font-size: 24rpx;
		color: #999;
		margin-bottom: 8rpx;
	}

	.input-field {
		font-size: 32rpx;
		color: #333;
		height: 48rpx;
		line-height: 48rpx;
	}

	.divider-line {
		display: flex;
		align-items: center;
		justify-content: center;
		padding: 8rpx 0;
	}

	.line {
		width: calc(100% - 96rpx);
		height: 1rpx;
		background: #E5E5E5;
	}

	/* 供应商列表 */
	.supplier-list {
		padding: 0 24rpx 24rpx;
	}

	.supplier-card {
		background: #fff;
		border-radius: 16rpx;
		padding: 32rpx;
		margin-bottom: 24rpx;
		box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.08);
	}

	/* 公司基本信息 */
	.company-info {
		display: flex;
		align-items: flex-start;
		margin-bottom: 32rpx;
	}

	.company-logo {
		width: 120rpx;
		height: 120rpx;
		border-radius: 16rpx;
		background: #F5F5F5;
		margin-right: 24rpx;
	}

	.company-details {
		flex: 1;
		display: flex;
		flex-direction: column;
	}

	.company-name {
		font-size: 32rpx;
		font-weight: 650;
		color: #333;
		margin-bottom: 12rpx;
		font-family: 'PingFangSC-Semibold', 'PingFang SC Semibold', 'PingFang SC', sans-serif;
	}

	.company-route {
		margin-bottom: 12rpx;
	}

	.route-text {
		font-size: 28rpx;
		color: #4D77DA;
		background: rgba(77, 119, 218, 0.1);
		padding: 8rpx 16rpx;
		border-radius: 8rpx;
	}

	.company-address {
		display: flex;
		align-items: center;
	}

	.address-icon {
		font-size: 24rpx;
		margin-right: 8rpx;
	}

	.address-text {
		font-size: 24rpx;
		color: #999;
		flex: 1;
	}

	/* 统计数据 */
	.stats-container {
		display: flex;
		justify-content: space-between;
		padding: 24rpx 0;
		border-top: 1rpx solid #E5E5E5;
		border-bottom: 1rpx solid #E5E5E5;
		margin-bottom: 24rpx;
	}

	.stat-item {
		display: flex;
		flex-direction: column;
		align-items: center;
		flex: 1;
	}

	.stat-value {
		font-size: 32rpx;
		font-weight: 650;
		color: #4D77DA;
		margin-bottom: 8rpx;
		font-family: 'Arial-BoldMT', 'Arial Bold', 'Arial', sans-serif;
	}

	.stat-label {
		font-size: 24rpx;
		color: #999;
	}

	/* 操作按钮 */
	.action-buttons {
		display: flex;
		gap: 16rpx;
	}

	.btn {
		flex: 1;
		height: 72rpx;
		border-radius: 12rpx;
		display: flex;
		align-items: center;
		justify-content: center;
		font-size: 28rpx;
		font-weight: 650;
	}

	.btn-detail {
		background: #fff;
		border: 2rpx solid #4D77DA;
		.btn-text {
			color: #4D77DA;
		}
	}

	.btn-order {
		background: linear-gradient(135deg, #4D77DA 0%, #6B8CE6 100%);
		.btn-text {
			color: #fff;
		}
	}

	.btn-phone {
		background: #fff;
		border: 2rpx solid #FF6B6B;
		.btn-text {
			color: #FF6B6B;
		}
	}

	/* 电话弹窗 */
	.phone-modal {
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		background: rgba(0, 0, 0, 0.5);
		display: flex;
		align-items: flex-end;
		justify-content: center;
		z-index: 1000;
	}

	.phone-content {
		width: 746rpx;
		background: #fff;
		border-radius: 8rpx;
		overflow: hidden;
		animation: slideUp 0.3s ease-out;
		margin-bottom: 0;
		box-shadow: 0 -4rpx 20rpx rgba(0, 0, 0, 0.1);
	}

	@keyframes slideUp {
		from {
			transform: translateY(100%);
		}
		to {
			transform: translateY(0);
		}
	}

	.phone-header {
		display: flex;
		align-items: center;
		padding: 40rpx 32rpx;
		border-bottom: 1rpx solid #E5E5E5;
		background: #fff;
		height: 106rpx;
	}

	.phone-icon {
		width: 60rpx;
		height: 56rpx;
		margin-right: 16rpx;
		display: flex;
		align-items: center;
		justify-content: center;
		background: linear-gradient(135deg, #4D77DA 0%, #6B8CE6 100%);
		border-radius: 12rpx;
	}

	.icon-phone {
		font-size: 36rpx;
		color: #fff;
	}

	.phone-title {
		flex: 1;
		font-size: 32rpx;
		font-weight: 650;
		color: #4D77DA;
		font-family: 'PingFangSC-Semibold', 'PingFang SC Semibold', 'PingFang SC', sans-serif;
	}

	.phone-footer {
		padding: 16rpx 32rpx 40rpx;
		background: #fff;
	}

	.call-btn {
		width: 100%;
		height: 88rpx;
		background: #4D77DA;
		border-radius: 16rpx;
		display: flex;
		align-items: center;
		justify-content: center;
		font-size: 28rpx;
		color: #fff;
		margin-bottom: 16rpx;
		font-weight: 650;
	}

	.cancel-btn {
		width: 100%;
		height: 88rpx;
		background: #fff;
		border: 2rpx solid #E5E5E5;
		border-radius: 16rpx;
		display: flex;
		align-items: center;
		justify-content: center;
		font-size: 28rpx;
		color: #333;
	}
</style>
