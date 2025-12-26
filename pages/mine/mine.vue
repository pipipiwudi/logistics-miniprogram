<template>
	<view class="mine-page">
		<!-- Status Bar Placeholder -->
		<view class="status-bar-height"></view>
		
		<!-- New Header (White Style) -->
		<view class="new-header">
			<view class="user-info-box">
				<image class="avatar" :src="userInfo.avatar || '/static/images/default-avatar.png'" mode="aspectFill"></image>
				<view class="info-content">
					<view class="row-1">
						<text class="phone">{{ userInfo.phone }}</text>
						<view class="vip-tag">VIP</view>
					</view>
					<view class="row-2">
						<text class="tag">货主</text>
						<text class="tag">未企业认证</text>
					</view>
				</view>
				<view class="check-in-btn" @click="handleCheckIn">
					<text>今日签到</text>
				</view>
			</view>
		</view>

		<scroll-view scroll-y class="page-scroll">
			<view class="content-wrapper">
				<!-- Asset Cards Row -->
				<view class="asset-cards-row">
					<!-- Wallet Card (Left) -->
					<view class="wallet-card">
						<view class="card-top">
							<text class="label">钱包余额</text>
							<view class="detail-link" @click="navToWallet('bill')">
								<text>查看明细</text>
								<uni-icons type="right" size="10" color="#8b5c2e"></uni-icons>
							</view>
						</view>
						<view class="balance">
							<text class="unit">¥</text>
							<text class="num">{{ wallet.balance }}</text>
						</view>
						<view class="btn-row">
							<view class="action-btn dark" @click="navToWallet('recharge')">充值</view>
							<view class="action-btn light" @click="navToWallet('withdraw')">提现</view>
						</view>
					</view>
					
					<!-- Promotion Card (Right) -->
					<view class="promotion-card" @click="navTo('/pages/mine/promotion')">
						<view class="card-top">
							<uni-icons type="staff-filled" size="18" color="#4a70f5"></uni-icons>
							<text class="label">推广收益</text>
						</view>
						<view class="balance">
							<text class="num">{{ wallet.promotionTotal }}</text>
							<text class="unit">元</text>
						</view>
						<view class="stats-row">
							<view class="stat-col">
								<text class="sub-label">可提取</text>
								<text class="sub-val">¥{{ wallet.promotionAvailable }}</text>
							</view>
							<view class="stat-col">
								<text class="sub-label">待结算</text>
								<text class="sub-val">¥{{ wallet.promotionPending }}</text>
							</view>
						</view>
					</view>
				</view>

				<!-- Core Services (Top Grid) -->
				<view class="grid-section">
					<view class="grid-box">
						<view 
							class="grid-item" 
							v-for="(item, index) in coreServices" 
							:key="index"
							@click="navTo(item.path)"
						>
							<view class="icon-wrap" :style="{ color: item.color }">
								<uni-icons :type="item.icon" size="32" :color="item.color"></uni-icons>
							</view>
							<text class="label">{{ item.name }}</text>
						</view>
					</view>
				</view>

				<!-- My Services (Middle Grid) -->
				<view class="section-title">我的服务</view>
				<view class="grid-section">
					<view class="grid-box">
						<view 
							class="grid-item" 
							v-for="(item, index) in myServices" 
							:key="index"
							@click="navTo(item.path)"
						>
							<uni-icons :type="item.icon" size="24" color="#333"></uni-icons>
							<text class="label sm">{{ item.name }}</text>
						</view>
					</view>
				</view>

				<!-- Tools (Bottom Grid) -->
				<view class="section-title">实用工具</view>
				<view class="grid-section">
					<view class="grid-box start-align">
						<view 
							class="grid-item" 
							v-for="(item, index) in tools" 
							:key="index"
							@click="navTo(item.path)"
						>
							<uni-icons :type="item.icon" size="24" color="#333"></uni-icons>
							<text class="label sm">{{ item.name }}</text>
						</view>
					</view>
				</view>
				
				<view class="bottom-spacer"></view>
			</view>
		</scroll-view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				userInfo: {
					phone: '176****7031',
					avatar: '/static/images/default-avatar.png'
				},
				wallet: {
					balance: '199.99',
					promotionTotal: '999.00',
					promotionAvailable: '99.00',
					promotionPending: '900.00'
				},
				coreServices: [
					{ name: '申请入驻', icon: 'shop-filled', color: '#ff9c00', path: '/pages/mine/apply' },
					{ name: '开通会员', icon: 'vip-filled', color: '#8a6de9', path: '/pages/mine/vip' },
					{ name: '我的发布', icon: 'compose', color: '#4facfe', path: '/pages/mine/posts' },
					{ name: '我的运单', icon: 'list', color: '#ff6b00', path: '/pages/orders/orders' }
				],
				myServices: [
					{ name: '联系客服', icon: 'headphones', path: '/pages/mine/contact' },
					{ name: '地址管理', icon: 'map', path: '/pages/mine/address' },
					{ name: '优惠券', icon: 'gift', path: '/pages/mine/coupons' },
					{ name: '资料维护', icon: 'gear', path: '/pages/mine/profile' }, // Mapped to profile logic if needed
					{ name: '我的收藏', icon: 'heart', path: '/pages/mine/favorites' },
					{ name: '我的积分', icon: 'smallcircle', path: '/pages/mine/points' },
					{ name: '我的推广', icon: 'paperplane', path: '/pages/mine/promotion' },
					{ name: '子账户', icon: 'person', path: '/pages/mine/subaccount' }
				],
				tools: [
					{ name: '浏览记录', icon: 'eye', path: '/pages/mine/history' },
					{ name: '我的评价', icon: 'chat', path: '/pages/mine/reviews' }
				]
			}
		},
		methods: {
			handleCheckIn() {
				uni.showToast({ title: '签到成功 +10积分', icon: 'success' });
			},
			navTo(path) {
				if (path) {
					if (path.includes('tabbar') || path === '/pages/orders/orders') {
						uni.switchTab({ url: path });
					} else {
						uni.navigateTo({ url: path });
					}
				} else {
					uni.showToast({ title: '功能开发中', icon: 'none' });
				}
			},
			navToWallet(type) {
				const map = {
					'recharge': '/pages/wallet/recharge',
					'withdraw': '/pages/wallet/withdraw',
					'bill': '/pages/wallet/bill'
				}
				if (map[type]) {
					uni.navigateTo({ url: map[type] });
				}
			}
		}
	}
</script>

<style lang="scss">
	page {
		height: 100%;
		background-color: #f7f7f7; // Light grey background
	}

	.mine-page {
		height: 100%;
		display: flex;
		flex-direction: column;
	}
	
	.status-bar-height {
		height: var(--status-bar-height);
		background-color: #fff;
	}

	.new-header {
		background-color: #fff;
		padding: 20rpx 30rpx 40rpx;

		.user-info-box {
			display: flex;
			align-items: center;

			.avatar {
				width: 100rpx;
				height: 100rpx;
				border-radius: 50%;
				background-color: #f0f0f0;
				margin-right: 20rpx;
			}

			.info-content {
				flex: 1;

				.row-1 {
					display: flex;
					align-items: center;
					margin-bottom: 8rpx;

					.phone {
						font-size: 34rpx;
						font-weight: bold;
						color: #333;
						margin-right: 10rpx;
					}

					.vip-tag {
						background-color: #ffc107;
						color: #fff;
						font-size: 20rpx;
						padding: 2rpx 8rpx;
						border-radius: 6rpx;
						font-weight: bold;
						font-style: italic;
					}
				}

				.row-2 {
					display: flex;
					
					.tag {
						font-size: 20rpx;
						color: #666;
						border: 1rpx solid #ddd;
						padding: 2rpx 10rpx;
						border-radius: 20rpx;
						margin-right: 12rpx;
					}
				}
			}

			.check-in-btn {
				background: linear-gradient(90deg, #ff8c00, #ff6b00);
				color: #fff;
				padding: 12rpx 30rpx;
				border-radius: 40rpx;
				font-size: 24rpx;
				box-shadow: 0 4rpx 10rpx rgba(255, 107, 0, 0.2);
			}
		}
	}

	.page-scroll {
		flex: 1;
		height: 0;
	}

	.content-wrapper {
		padding: 24rpx 24rpx;
	}

	.asset-cards-row {
		display: flex;
		justify-content: space-between;
		margin-bottom: 30rpx;

		.wallet-card {
			width: 48%;
			background-color: #fdf4e4; // Gold-ish beige
			border-radius: 20rpx;
			padding: 24rpx;
			box-sizing: border-box;

			.card-top {
				display: flex;
				justify-content: space-between;
				align-items: center;
				margin-bottom: 16rpx;

				.label { font-size: 26rpx; color: #8b5c2e; font-weight: bold; }
				.detail-link { 
					display: flex; align-items: center; 
					text { font-size: 20rpx; color: #8b5c2e; }
				}
			}

			.balance {
				margin-bottom: 24rpx;
				color: #5d3a1a;
				font-weight: bold;
				.unit { font-size: 24rpx; margin-right: 4rpx; }
				.num { font-size: 40rpx; }
			}

			.btn-row {
				display: flex;
				justify-content: space-between;
				
				.action-btn {
					font-size: 24rpx;
					padding: 8rpx 24rpx;
					border-radius: 30rpx;
					
					&.dark { background-color: #5d3a1a; color: #dbc3a3; }
					&.light { background-color: #eadbc6; color: #5d3a1a; }
				}
			}
		}

		.promotion-card {
			width: 48%;
			background-color: #fff;
			border-radius: 20rpx;
			padding: 24rpx;
			box-sizing: border-box;
			display: flex;
			flex-direction: column;

			.card-top {
				display: flex;
				align-items: center;
				margin-bottom: 16rpx;
				.label { font-size: 26rpx; color: #333; font-weight: bold; margin-left: 8rpx; }
			}

			.balance {
				margin-bottom: 24rpx;
				color: #333;
				font-weight: bold;
				text-align: center;
				.num { font-size: 36rpx; }
				.unit { font-size: 24rpx; margin-left: 4rpx; }
			}
			
			.stats-row {
				display: flex;
				justify-content: space-between;
				
				.stat-col {
					display: flex;
					flex-direction: column;
					align-items: center;
					
					.sub-label { font-size: 20rpx; color: #999; margin-bottom: 4rpx; }
					.sub-val { font-size: 22rpx; color: #ff6b00; font-weight: bold; }
				}
			}
		}
	}

	.section-title {
		font-size: 28rpx;
		font-weight: bold;
		color: #333;
		margin-bottom: 20rpx;
		padding-left: 10rpx;
	}

	.grid-section {
		background-color: #fff;
		border-radius: 20rpx;
		padding: 30rpx 10rpx;
		margin-bottom: 30rpx;
		
		.grid-box {
			display: flex;
			flex-wrap: wrap;
			
			&.start-align {
				justify-content: flex-start;
			}
			
			.grid-item {
				width: 25%;
				display: flex;
				flex-direction: column;
				align-items: center;
				margin-bottom: 24rpx;
				
				.icon-wrap {
					margin-bottom: 16rpx;
				}
				
				.label {
					font-size: 24rpx;
					color: #333;
					
					&.sm { color: #555; }
				}
			}
		}
	}
	
	.bottom-spacer {
		height: 40rpx;
	}
</style>
