<template>
	<view class="container">
		<!-- Header Section (Orange, Location Only) -->
		<view class="header-section">
			<view class="location">
				<text class="city-text">萧山区</text>
				<view class="arrow-down"></view>
			</view>
			<!-- Search bar removed to match screenshot -->
		</view>

		<!-- Banner Area -->
		<view class="banner-box">
			<swiper class="banner-swiper" circular indicator-dots autoplay interval="5000" duration="500" indicator-active-color="#fff" indicator-color="rgba(255,255,255,0.5)">
				<swiper-item>
					<image src="/static/home/banner_mall.png" mode="aspectFill" class="banner-image" @click="onBannerClick(0)"></image>
				</swiper-item>
				<swiper-item>
					<image src="/static/home/banner_sale.png" mode="aspectFill" class="banner-image" @click="onBannerClick(1)"></image>
				</swiper-item>
			</swiper>
		</view>

		<!-- Main Operational Card -->
		<view class="main-card">
			<!-- Title Section: Have Cargo -->
			<view class="card-header-section">
				<text class="card-title">有货要发</text>
				<text class="card-subtitle">全网快速响应抢单 极速接单 发货无忧</text>
			</view>
			
			<!-- 3 Category Blocks -->
			<view class="category-blocks">
				<view class="cat-block" @click="onCategoryClick('发零担')">
					<image src="/static/home/icon_box.png" class="cat-icon"></image>
					<text class="cat-title">发零担</text>
					<text class="cat-utils">30-500kg</text>
				</view>
				<view class="cat-block" @click="onCategoryClick('发专线')">
					<image src="/static/home/icon_route.png" class="cat-icon"></image>
					<text class="cat-title">发专线</text>
					<text class="cat-utils">500-3T</text>
				</view>
				<view class="cat-block" @click="onCategoryClick('发整车')">
					<image src="/static/home/icon_truck.png" class="cat-icon"></image>
					<text class="cat-title">发整车</text>
					<text class="cat-utils">3T以上</text>
				</view>
			</view>
			
			<view class="divider-line"></view>

			<!-- Tabs: Check Line / Check Price -->
			<view class="query-tabs">
				<view class="q-tab-item" :class="{ active: mainTab === 0 }" @click="mainTab = 0">
					<text class="qt-text">查线路</text>
					<view class="qt-line" v-if="mainTab === 0"></view>
				</view>
				<view class="q-tab-item" :class="{ active: mainTab === 1 }" @click="mainTab = 1">
					<text class="qt-text">查报价</text>
					<view class="qt-line" v-if="mainTab === 1"></view>
				</view>
			</view>

			<!-- Content Area -->
			<view class="card-content">
				<!-- 查线路 内容 -->
				<view v-if="mainTab === 0">
					<!-- Route Inputs -->
					<view class="input-container">
						<view class="input-row" @click="onCitySelect('start')">
							<text class="input-city">杭州市</text>
						</view>

						<view class="exchange-icon-box" @click="onExchangeClick">
							<image src="/static/home/icon_exchange.svg" class="exchange-img"></image>
						</view>

						<view class="input-row right-align" @click="onCitySelect('end')">
							<text class="input-city placeholder">目的地</text>
						</view>
					</view>

					<!-- Submit Button -->
					<button class="submit-btn" @click="onSubmit">立即查询</button>
				</view>

				<!-- 查报价 内容 -->
				<view v-if="mainTab === 1">
					<!-- 报价类型切换 -->
					<view class="quote-type-tabs">
						<view class="quote-tab" :class="{ active: subTab === 0 }" @click="subTab = 0">
							<image src="/static/home/icon_ltl.svg" class="quote-icon" v-if="subTab !== 0"></image>
							<image src="/static/home/icon_ltl_active.svg" class="quote-icon" v-else></image>
							<text>零担报价</text>
						</view>
						<view class="quote-tab" :class="{ active: subTab === 1 }" @click="subTab = 1">
							<image src="/static/home/icon_ftl.svg" class="quote-icon" v-if="subTab !== 1"></image>
							<image src="/static/home/icon_ftl_active.svg" class="quote-icon" v-else></image>
							<text>整车报价</text>
						</view>
					</view>

					<!-- 报价输入表单 -->
					<view class="quote-form">
						<view class="quote-input-row">
							<view class="quote-input" @click="onCitySelect('start')">
								<text class="quote-text">杭州市</text>
							</view>
							<view class="quote-exchange" @click="onExchangeClick">
								<image src="/static/home/icon_exchange.svg" class="exchange-img"></image>
							</view>
							<view class="quote-input" @click="onCitySelect('end')">
								<text class="quote-text placeholder">目的地</text>
							</view>
						</view>

						<!-- 额外字段（仅零担报价显示） -->
						<view v-if="subTab === 0" class="quote-extra-row">
							<view class="quote-input-small" @click="onWeightInput">
								<text class="quote-text placeholder">重量</text>
								<text class="quote-unit">kg</text>
							</view>
							<view class="quote-input-small" @click="onVolumeInput">
								<text class="quote-text placeholder">体积</text>
								<text class="quote-unit">m³</text>
							</view>
						</view>

						<button class="submit-btn" @click="onSubmit">立即查询</button>
					</view>
				</view>
			</view>
		</view>

		<!-- Special Services (Inline Row) -->
		<view class="special-services-row">
			<text class="ss-label">特色服务</text>
			<view class="ss-buttons">
				<view class="ss-btn" @click="onServiceClick('县域物流')">
					<image src="/static/home/service_county.png" class="ss-icon"></image>
					<text>县域物流</text>
				</view>
				<view class="ss-btn" @click="onServiceClick('优惠寄件')">
					<image src="/static/home/service_discount.png" class="ss-icon"></image>
					<text>优惠寄件</text>
				</view>
			</view>
		</view>
		
		<!-- Notification Bar -->
		<view class="notification-bar" @click="onNoticeClick">
			<uni-icons type="sound" size="18" color="#666"></uni-icons>
			<text class="notice-text">欢迎【信实物流】入驻物流链商城 👋👋</text>
		</view>

		<!-- Banners Section -->
		<view class="common-section mt-20">
			<!-- Company Resources Banner -->
			<view class="banner-section">
				<text class="banner-title">公司自有资源专栏</text>
				<image src="/static/home/banner_company_resources.png" mode="widthFix" class="content-banner" @click="onPromoClick('company')"></image>
			</view>
			<!-- Third-Party Services Banner -->
			<view class="banner-section">
				<text class="banner-title">第三方服务专栏</text>
				<image src="/static/home/banner_third_party.png" mode="widthFix" class="content-banner" @click="onPromoClick('third_party')"></image>
			</view>
		</view>

		<!-- Business Type Tabs -->
		<view class="common-section mt-20 bg-white radius-18">
			<view class="biz-tabs">
				<view class="biz-tab-item" 
					v-for="(item, index) in bizTypes" 
					:key="index"
					:class="{ active: bizTab === index }"
					@click="bizTab = index">
					<text class="bt-text">{{ item }}</text>
					<view class="bt-line" v-if="bizTab === index"></view>
				</view>
			</view>

			<!-- Partner List -->
			<view class="partner-list">
				<!-- Item 1 -->
				<view class="partner-item" @click="onPartnerClick(1)">
					<image src="/static/home/logo_jumeng.png" class="partner-logo" mode="aspectFit"></image>
					<view class="partner-info">
						<text class="partner-name">聚盟共建（安徽地区）</text>
						<view class="partner-stats">
							<text>评分 0</text>
							<text class="ml-10">浏览量 0</text>
						</view>
						<text class="partner-addr">安徽省合肥市瑶海区京商国...</text>
					</view>
				</view>
				<view class="action-buttons">
					<view class="action-btn" @click="onAction('collect', 1)">收藏</view>
					<view class="action-btn" @click="onAction('call', 1)">拨号</view>
					<view class="action-btn" @click="onAction('nav', 1)">导航</view>
				</view>

				<view class="divider-line full"></view>

				<!-- Item 2 -->
				<view class="partner-item" @click="onPartnerClick(2)">
					<view class="logo-placeholder bg-dark-blue">
						<uni-icons type="paperplane-filled" size="30" color="#fff"></uni-icons>
					</view>
					<view class="partner-info">
						<text class="partner-name">共生物流平台</text>
						<view class="partner-stats">
							<text>评分 0</text>
							<text class="ml-10">浏览量 0</text>
						</view>
						<text class="partner-addr">安徽省芜湖市镜湖区绿地新...</text>
					</view>
				</view>
				<view class="action-buttons">
					<view class="action-btn" @click="onAction('collect', 2)">收藏</view>
					<view class="action-btn" @click="onAction('call', 2)">拨号</view>
					<view class="action-btn" @click="onAction('nav', 2)">导航</view>
				</view>
			</view>
		</view>
		


		<!-- Floating Join Button -->
		<view class="floating-join-btn" @click="onJoinClick">
			<text>入驻</text>
		</view>

		<!-- Floating QR Button -->
		<view class="floating-qr" @click="onShowCode">
			<image src="/static/home/icon_qr_float.svg" class="qr-icon-img" mode="aspectFit"></image>
		</view>
        
        <!-- QR Code Modal Overlay -->
		<view class="qr-modal" v-if="showQrModal" @click="showQrModal = false">
			<view class="qr-content" @click.stop>
				<image src="/static/home/qr_code_popup.svg" mode="widthFix" class="qr-popup-img"></image>
				<uni-icons type="close" size="30" color="#fff" class="close-icon" @click="showQrModal = false"></uni-icons>
			</view>
		</view>
        
        <!-- Bottom spacing -->
		<view class="safe-area-bottom"></view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				mainTab: 0,
				subTab: 0,
				bizTab: 0,
				bizTypes: ['商贸公司', '商超', '仓储', '货主'],
				showQrModal: false
			}
		},
		methods: {
			onBannerClick(index) {
				// Mock banner link
				uni.showToast({ title: `点击了轮播图 ${index + 1}`, icon: 'none' });
			},
			onShowCode() {
				// Show the QR popup
				this.showQrModal = true;
			},
			onWeightInput() {
				uni.showToast({ title: '输入重量(kg)', icon: 'none' });
			},
			onVolumeInput() {
				uni.showToast({ title: '输入体积(m³)', icon: 'none' });
			},
			onCategoryClick(type) {
				// Navigate to Publish page
				uni.navigateTo({ url: '/pages/publish/publish' });
			},
			onCitySelect(type) {
				uni.showToast({ title: type === 'start' ? '选择出发地' : '选择目的地', icon: 'none' });
			},
			onExchangeClick() {
				uni.showToast({ title: '交换起止点', icon: 'none' });
			},
			onSubmit() {
				// 根据当前tab跳转到对应页面
				if (this.mainTab === 0) {
					// 查线路
					uni.navigateTo({ url: '/pages/query/route' });
				} else {
					// 查报价
					uni.navigateTo({ url: '/pages/query/quote' });
				}
			},
			onServiceClick(service) {
				// Navigate to specific service page
				if (service === '县域物流') {
					uni.navigateTo({ url: '/pages/mine/county' });
				} else if (service === '优惠寄件') {
					uni.navigateTo({ url: '/pages/mine/discount' });
				} else {
					uni.showToast({ title: '功能开发中', icon: 'none' });
				}
			},
			onNoticeClick() {
				// Switch to Message tab
				uni.switchTab({ url: '/pages/message/message' });
			},
			onPromoClick(type) {
				if (type === 'company') {
					uni.navigateTo({ url: '/pages/mine/resource-sharing' });
				} else {
					uni.navigateTo({ url: '/pages/mine/logistics-support' });
				}
			},
			onPartnerClick(id) {
				uni.navigateTo({ url: '/pages/mine/company-detail?id=' + id });
			},
			onAction(type, id) {
				const map = { collect: '收藏', call: '拨号', nav: '导航' };
				
				if (type === 'call') {
					uni.makePhoneCall({
						phoneNumber: '13800000000' 
					});
				} else {
					uni.showToast({ title: `${map[type]}成功`, icon: 'success' });
				}
			},
			onJoinClick() {
				// Navigate to Apply page
				uni.navigateTo({ url: '/pages/mine/apply' });
			}
		}
	}
</script>

<style lang="scss">
	/* Global Reset & Previous Styles... */
	page {
		background-color: #F2F2F2;
	}

    /* ... Keep other styles ... */
    
	/* Floating Join Button */
	.floating-join-btn {
		position: fixed;
		right: 32rpx;
		bottom: 120rpx; /* Base position */
		width: 100rpx;
		height: 100rpx;
		background: #F7821B;
		border-radius: 50%;
		display: flex;
		align-items: center;
		justify-content: center;
		box-shadow: 0 4rpx 16rpx rgba(247, 130, 27, 0.4);
		z-index: 99;
		
		text {
			color: #fff;
			font-size: 28rpx;
			font-weight: bold;
		}
	}
	
	/* Floating QR Button */
	.floating-qr {
		position: fixed;
		right: 32rpx;
		bottom: 720rpx; /* 120 (Join Bottom) + 100 (Join Height) + 500 (Gap) */
		width: 100rpx;
		height: 100rpx;
		background-color: #4A90E2; 
		border-radius: 50%;
		display: flex;
		align-items: center;
		justify-content: center;
		box-shadow: 0 4rpx 16rpx rgba(74, 144, 226, 0.4);
		z-index: 99;
		
		.qr-icon-img {
			width: 60%;
			height: 60%;
		}
	}
    
    /* QR Modal Styles */
	.qr-modal {
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		background-color: rgba(0,0,0,0.6);
		z-index: 999;
		display: flex;
		align-items: center;
		justify-content: center;
		
		.qr-content {
			position: relative;
			width: 600rpx;
			display: flex;
			flex-direction: column;
			align-items: center;
			
			.qr-popup-img {
				width: 100%;
				border-radius: 16rpx;
			}
			
			.close-icon {
				margin-top: 40rpx;
				/* border: 2rpx solid #fff; */
				border-radius: 50%;
				padding: 10rpx;
			}
		}
	}

	/* ... Rest of styles ... */

	.container {
		display: flex;
		flex-direction: column;
		min-height: 100vh;
		padding-bottom: 40rpx;
	}

	/* Header */
	.header-section {
		display: flex;
		align-items: center;
		padding: 44rpx 32rpx 20rpx; /* Increased top padding for status bar simulation */
		background-color: #F7821B; /* Brand Orange */
		position: sticky;
		top: 0;
		z-index: 100;
	}

	.location {
		display: flex;
		align-items: center;
		
		.city-text {
			font-size: 32rpx;
			color: #fff;
			font-weight: 500;
			margin-right: 8rpx;
		}
		
		.arrow-down {
			width: 0;
			height: 0;
			border-left: 8rpx solid transparent;
			border-right: 8rpx solid transparent;
			border-top: 10rpx solid #fff;
		}
	}

	/* Banner */
	.banner-box {
		width: 100%;
		height: 360rpx;
		position: relative;
		background-color: #F7821B; /* Continue orange bg behind banner top */
	}
	
	.banner-swiper {
		width: 100%;
		height: 100%;
		
		.banner-image {
			width: 100%;
			height: 100%;
		}
	}
	


	/* Main Operational Card */
	.main-card {
		margin: 20rpx 24rpx 0; /* REMOVED NEGATIVE MARGIN: Now sits below banner */
		background-color: #fff;
		border-radius: 20rpx; /* Stndard rounded corners */
		padding: 30rpx 30rpx 10rpx;
		position: relative;
		z-index: 10;
		
		.card-header-section {
			display: flex;
			align-items: center;
			margin-bottom: 30rpx;
			
			.card-title {
				font-size: 36rpx;
				font-weight: 800;
				color: #333;
				margin-right: 20rpx;
			}
			
			.card-subtitle {
				font-size: 22rpx;
				color: #666;
			}
		}
		
		.category-blocks {
			display: flex;
			justify-content: space-between;
			margin-bottom: 30rpx;
			
			.cat-block {
				width: 30%;
				height: 160rpx;
				border: 2rpx solid #E0E0E0;
				border-radius: 12rpx;
				display: flex;
				flex-direction: column;
				align-items: center;
				justify-content: center;
				
				.cat-icon {
					width: 48rpx;
					height: 48rpx;
					margin-bottom: 8rpx;
				}
				
				.cat-title {
					font-size: 28rpx;
					font-weight: bold;
					color: #333;
					margin-bottom: 4rpx;
				}
				
				.cat-utils {
					font-size: 20rpx;
					color: #999;
				}
			}
		}
		
		.divider-line {
			height: 1rpx;
			background-color: #F0F0F0;
			margin: 20rpx 0;
		}
		
		.query-tabs {
			display: flex;
			justify-content: space-around;
			margin-bottom: 30rpx;
			
			.q-tab-item {
				position: relative;
				padding-bottom: 10rpx;
				
				.qt-text {
					font-size: 30rpx;
					color: #666;
				}
				
				&.active {
					.qt-text {
						font-weight: bold;
						color: #333;
					}
					.qt-line {
						position: absolute;
						bottom: 0;
						left: 50%;
						transform: translateX(-50%);
						width: 40rpx;
						height: 6rpx;
						background-color: #F7821B;
						border-radius: 3rpx;
					}
				}
			}
		}
		
		.input-container {
			display: flex;
			align-items: center;
			justify-content: space-between;
			margin-bottom: 40rpx;
			padding: 0 40rpx;
			
			.input-row {
				flex: 1;
				
				.input-city {
					font-size: 40rpx;
					font-weight: 500;
					color: #333;
					
					&.placeholder {
						color: #999;
					}
				}
				
				&.right-align {
					text-align: right;
				}
			}
			
			.exchange-icon-box {
				width: 60rpx;
				display: flex;
				justify-content: center;
				
				.exchange-img {
					width: 40rpx;
					height: 40rpx;
				}
			}
		}

		.submit-btn {
			height: 88rpx;
			line-height: 88rpx;
			background: #F7821B;
			border-radius: 44rpx;
			color: #fff;
			font-size: 34rpx;
			font-weight: 500;
			box-shadow: none;
		}

		/* Quote Type Tabs */
		.quote-type-tabs {
			display: flex;
			justify-content: space-around;
			margin-bottom: 30rpx;
			padding: 0 40rpx;

			.quote-tab {
				flex: 1;
				display: flex;
				align-items: center;
				justify-content: center;
				height: 60rpx;
				background-color: #F5F5F5;
				border-radius: 30rpx;
				font-size: 26rpx;
				color: #666;
				margin: 0 10rpx;

				.quote-icon {
					width: 32rpx;
					height: 32rpx;
					margin-right: 8rpx;
				}

				&.active {
					background-color: #F7821B;
					color: #fff;
					font-weight: bold;
				}
			}
		}

		/* Quote Form */
		.quote-form {
			padding: 0 40rpx;

			.quote-input-row {
				display: flex;
				align-items: center;
				justify-content: space-between;
				margin-bottom: 20rpx;

				.quote-input {
					flex: 1;
					height: 70rpx;
					background-color: #F5F5F5;
					border-radius: 12rpx;
					display: flex;
					align-items: center;
					justify-content: center;

					.quote-text {
						font-size: 32rpx;
						font-weight: 500;
						color: #333;

						&.placeholder {
							color: #999;
						}
					}
				}

				.quote-exchange {
					width: 60rpx;
					height: 70rpx;
					display: flex;
					align-items: center;
					justify-content: center;

					.exchange-img {
						width: 40rpx;
						height: 40rpx;
					}
				}
			}

			.quote-extra-row {
				display: flex;
				justify-content: space-between;
				margin-bottom: 30rpx;

				.quote-input-small {
					flex: 1;
					height: 70rpx;
					background-color: #F5F5F5;
					border-radius: 12rpx;
					display: flex;
					align-items: center;
					justify-content: space-between;
					padding: 0 20rpx;
					margin-right: 20rpx;

					&:last-child {
						margin-right: 0;
					}

					.quote-text {
						font-size: 32rpx;
						font-weight: 500;
						color: #333;

						&.placeholder {
							color: #999;
						}
					}

					.quote-unit {
						font-size: 26rpx;
						color: #666;
						font-weight: bold;
					}
				}
			}
		}
	}
	
	/* Special Services */
	.special-services-row {
		margin: 0 24rpx;
		background-color: #fff;
		border-bottom-left-radius: 20rpx;
		border-bottom-right-radius: 20rpx;
		padding: 20rpx 30rpx 30rpx; /* Padding to look like part of same card set */
		display: flex;
		align-items: center;
		
		.ss-label {
			font-size: 32rpx;
			font-weight: bold;
			color: #333;
			margin-right: 30rpx;
		}
		
		.ss-buttons {
			display: flex;

			.ss-btn {
				display: flex;
				align-items: center;
				justify-content: center;
				padding: 12rpx 24rpx;
				border: 2rpx solid #E0E0E0;
				border-radius: 8rpx;
				font-size: 26rpx;
				color: #333;
				margin-right: 20rpx;
				background-color: #fff;

				.ss-icon {
					width: 32rpx;
					height: 32rpx;
					margin-right: 8rpx;
				}
			}
		}
	}
	
	/* Notification Bar */
	.notification-bar {
		margin: 20rpx 24rpx;
		background-color: #F9F9F9;
		height: 70rpx;
		border-radius: 8rpx;
		display: flex;
		align-items: center;
		padding: 0 20rpx;
		
		.notice-text {
			font-size: 24rpx;
			color: #666;
			margin-left: 10rpx;
		}
	}

	/* Common utilities */
	.common-section { margin: 0 24rpx; }
	.mt-20 { margin-top: 20rpx; }
	.bg-white { background-color: #fff; }
	.radius-18 { border-radius: 18rpx; }
	.ml-10 { margin-left: 10rpx; }

	/* Banner Section with Title */
	.banner-section {
		margin-bottom: 20rpx;

		.banner-title {
			font-size: 28rpx;
			font-weight: bold;
			color: #333;
			margin-bottom: 12rpx;
			display: block;
		}

		.content-banner {
			width: 100%;
			border-radius: 12rpx;
			display: block;
		}
	}
	
	/* Biz Tabs */
	.biz-tabs {
		display: flex;
		height: 88rpx;
		border-bottom: 1rpx solid #F0F0F0;
		
		.biz-tab-item {
			flex: 1;
			display: flex;
			align-items: center;
			justify-content: center;
			position: relative;
			
			.bt-text {
				font-size: 28rpx;
				color: #666;
			}
			
			&.active {
				.bt-text {
					font-size: 30rpx;
					font-weight: bold;
					color: #333;
				}
				.bt-line {
					position: absolute;
					bottom: 0;
					width: 40rpx;
					height: 6rpx;
					background-color: #F7821B;
					border-radius: 3rpx;
				}
			}
		}
	}
	
	/* Partner List */
	.partner-list {
		padding: 30rpx 24rpx;
		
		.partner-item {
			display: flex;
			margin-bottom: 24rpx;
			
			.partner-logo {
				width: 100rpx;
				height: 100rpx;
				border-radius: 8rpx;
				margin-right: 20rpx;
				background-color: #f5f5f5;
			}
			
			.logo-placeholder {
				width: 100rpx;
				height: 100rpx;
				border-radius: 8rpx;
				margin-right: 20rpx;
				display: flex;
				align-items: center;
				justify-content: center;
				
				&.bg-dark-blue {
					background-color: #2C3E50;
				}
			}
			
			.partner-info {
				flex: 1;
				display: flex;
				flex-direction: column;
				justify-content: space-between;
				
				.partner-name {
					font-size: 30rpx;
					font-weight: bold;
					color: #333;
				}
				
				.partner-stats {
					font-size: 22rpx;
					color: #999;
				}
				
				.partner-addr {
					font-size: 24rpx;
					color: #666;
					white-space: nowrap;
					overflow: hidden;
					text-overflow: ellipsis;
				}
			}
		}
		
		.action-buttons {
			display: flex;
			justify-content: space-between;
			margin-bottom: 30rpx;
			
			.action-btn {
				width: 31%;
				height: 60rpx;
				border: 1rpx solid #E0E0E0;
				border-radius: 8rpx;
				display: flex;
				align-items: center;
				justify-content: center;
				font-size: 26rpx;
				color: #666;
			}
		}
		
		.divider-line.full {
			height: 1rpx;
			background-color: #F0F0F0;
			margin: 30rpx -24rpx; /* Extend to edges */
		}
	}
	

</style>
