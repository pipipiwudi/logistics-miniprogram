<template>
	<view class="order-card">
		<!-- Header: Order No, Status -->
		<view class="header">
			<text class="order-no">运单号：{{ order.orderNo }}</text>
			<text class="status">{{ order.statusText }}</text>
		</view>

		<!-- Route Info -->
		<view class="route">
			<view class="city-info">
				<text class="city">{{ order.fromCity }}</text>
				<text class="area">{{ order.fromArea }}</text>
			</view>
			<view class="arrow-wrap">
				<image class="arrow-icon" src="/static/images/arrow-right.png" mode="widthFix" v-if="hasArrowIcon"></image>
				<text class="arrow-text" v-else>→</text>
			</view>
			<view class="city-info">
				<text class="city">{{ order.toCity }}</text>
				<text class="area">{{ order.toArea }}</text>
			</view>
		</view>

		<!-- Details -->
		<view class="details">
			<text class="detail-item">{{ order.goodsName }}</text>
			<text class="separator">|</text>
			<text class="detail-item">{{ order.weight }}吨</text>
			<text class="separator">|</text>
			<text class="detail-item">{{ order.volume }}m³</text>
			<text class="separator">|</text>
			<text class="detail-item">{{ order.vehicleType }}</text>
		</view>

		<!-- Time -->
		<view class="time-row">
			<text class="time">{{ order.createTime }}</text>
		</view>

		<!-- Footer Actions -->
		<view class="footer">
			<view class="btn" v-if="order.status === 'pending_acceptance'">取消订单</view>
			<view class="btn primary" @click="viewDetail">查看详情</view>
		</view>
	</view>
</template>

<script>
	export default {
		name: 'order-card',
		props: {
			order: {
				type: Object,
				default: () => ({})
			}
		},
		data() {
			return {
				hasArrowIcon: false // Placeholder, can be updated if icon exists
			}
		},
		methods: {
			viewDetail() {
				this.$emit('click');
			}
		}
	}
</script>

<style lang="scss" scoped>
	.order-card {
		background-color: #ffffff;
		border-radius: 16rpx;
		padding: 24rpx;
		margin: 20rpx;
		box-shadow: 0 2rpx 10rpx rgba(0, 0, 0, 0.05);

		.header {
			display: flex;
			justify-content: space-between;
			align-items: center;
			margin-bottom: 24rpx;
			padding-bottom: 16rpx;
			border-bottom: 1rpx solid #f5f5f5;

			.order-no {
				font-size: 26rpx;
				color: #666;
			}

			.status {
				font-size: 28rpx;
				color: #ff6b00; // Brand orange
				font-weight: 500;
			}
		}

		.route {
			display: flex;
			justify-content: space-between;
			align-items: center;
			margin-bottom: 20rpx;

			.city-info {
				display: flex;
				flex-direction: column;
				align-items: center;

				.city {
					font-size: 36rpx;
					font-weight: bold;
					color: #333;
					margin-bottom: 8rpx;
				}

				.area {
					font-size: 24rpx;
					color: #999;
				}
			}

			.arrow-wrap {
				display: flex;
				flex-direction: column;
				align-items: center;
				
				.distance {
					font-size: 24rpx;
					color: #ccc;
				}
			}
		}

		.details {
			display: flex;
			align-items: center;
			flex-wrap: wrap;
			margin-bottom: 16rpx;
			background-color: #f9f9f9;
			padding: 12rpx;
			border-radius: 8rpx;

			.detail-item {
				font-size: 26rpx;
				color: #333;
			}

			.separator {
				margin: 0 10rpx;
				color: #ddd;
				font-size: 24rpx;
			}
		}

		.time-row {
			margin-bottom: 20rpx;
			
			.time {
				font-size: 24rpx;
				color: #999;
			}
		}

		.footer {
			display: flex;
			justify-content: flex-end;
			border-top: 1rpx solid #f5f5f5;
			padding-top: 20rpx;

			.btn {
				padding: 10rpx 30rpx;
				font-size: 26rpx;
				border-radius: 30rpx;
				border: 1rpx solid #ddd;
				color: #666;
				margin-left: 20rpx;

				&.primary {
					border-color: #ff6b00;
					color: #ff6b00;
					background-color: #fff5eb;
				}
			}
		}
	}
</style>
