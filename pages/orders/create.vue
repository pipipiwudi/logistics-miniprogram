<template>
	<view class="order-page">
		<!-- 公司信息卡片 -->
		<view class="company-card">
			<view class="company-header">
				<text class="company-name">{{ orderData.companyName }}</text>
				<view class="route-info">
					<text class="route-from">{{ orderData.fromArea }}</text>
					<image src="/static/home/icon_exchange.svg" class="arrow-icon"></image>
					<text class="route-to">{{ orderData.toArea }}</text>
				</view>
			</view>
			<view class="company-footer">
				<view class="price-tag">议价</view>
				<view class="price-desc">协商定价，自由交易</view>
				<image src="/static/home/icon_phone.svg" class="phone-icon" @click="showPhone"></image>
			</view>
		</view>

		<!-- 费用明细 -->
		<view class="price-section">
			<view class="section-title">费用明细</view>
			<view class="price-item">
				<text class="price-label">实际运费</text>
				<view class="price-input-wrapper">
					<input class="price-input" type="digit" placeholder="请输入" v-model="orderData.freight" />
					<text class="price-unit">元</text>
				</view>
			</view>
			<view class="divider"></view>
			<view class="price-item">
				<text class="price-label">保价</text>
				<view class="price-value" @click="showInsurance">
					<text class="value-text">{{ insuranceData.goodsValue ? '¥' + insuranceFee : '¥0.0' }}</text>
					<text class="arrow">▶</text>
				</view>
			</view>
			<view class="divider"></view>
			<view class="price-item">
				<text class="price-label">优惠券</text>
				<view class="price-value">
					<text class="value-text">您暂无优惠券可用</text>
					<text class="arrow">▶</text>
				</view>
			</view>
			<view class="divider"></view>
			<view class="price-item">
				<text class="price-label">服务费</text>
				<view class="price-value">
					<text class="value-text">¥0.0</text>
				</view>
			</view>
		</view>

		<!-- 回单收条 -->
		<view class="receipt-section">
			<view class="section-title">回单收条</view>
			<view class="receipt-options">
				<view 
					class="receipt-option" 
					:class="{ active: orderData.receiptType === 'none' }"
					@click="selectReceipt('none')"
				>
					<text>无需</text>
				</view>
				<view 
					class="receipt-option" 
					:class="{ active: orderData.receiptType === 'receipt' }"
					@click="selectReceipt('receipt')"
				>
					<text>回单</text>
				</view>
				<view 
					class="receipt-option" 
					:class="{ active: orderData.receiptType === 'note' }"
					@click="selectReceipt('note')"
				>
					<text>收条</text>
				</view>
			</view>
		</view>

		<!-- 底部结算栏 -->
		<view class="bottom-bar">
			<view class="agreement">
				<view class="checkbox" :class="{ checked: orderData.agreed }" @click="toggleAgreement">
					<text class="check-icon" v-if="orderData.agreed">✓</text>
				</view>
				<text class="agreement-text">我已阅读并同意</text>
				<text class="agreement-link">《货物运输协议》</text>
			</view>
			<view class="payment-info">
				<view class="detail-toggle" @click="toggleDetail">
					<text class="detail-text">明细</text>
					<text class="detail-arrow" :class="{ expanded: showDetail }">v</text>
				</view>
				<view class="payment-amount">
					<text class="amount-label">支付金额 </text>
					<text class="amount-value">¥{{ totalAmount }}</text>
				</view>
				<button class="submit-btn" @click="submitOrder">立即下单</button>
			</view>
		</view>

		<!-- 保价弹窗 -->
		<view class="insurance-modal" v-if="showInsuranceModal" @click="hideInsurance">
			<view class="insurance-content" @click.stop>
				<view class="insurance-header">
					<text class="insurance-title">保价服务</text>
					<view class="insurance-close" @click="hideInsurance">
						<image src="/static/home/icon_close.svg" class="close-icon"></image>
					</view>
				</view>
				<view class="insurance-body">
					<view class="insurance-item">
						<text class="insurance-label">货物价值</text>
						<view class="insurance-input-wrapper">
							<input class="insurance-input" type="digit" placeholder="请输入货物价值" v-model="insuranceData.goodsValue" />
							<text class="insurance-unit">元</text>
						</view>
					</view>
					<view class="insurance-info">
						<text class="info-label">保价费率</text>
						<text class="info-value">0.3%</text>
					</view>
					<view class="insurance-info">
						<text class="info-label">保价费用</text>
						<text class="info-value highlight">¥{{ insuranceFee }}</text>
					</view>
				</view>
				<view class="insurance-footer">
					<button class="insurance-cancel-btn" @click="hideInsurance">取消</button>
					<button class="insurance-confirm-btn" @click="confirmInsurance">确认</button>
				</view>
			</view>
		</view>

		<!-- 电话弹窗 -->
		<view class="phone-modal" v-if="showPhoneModal" @click="hidePhone">
			<view class="phone-content" @click.stop>
				<image src="/static/home/icon_phone.svg" class="phone-modal-icon"></image>
				<text class="phone-number">呼叫 17612127031</text>
				<view class="phone-cancel" @click="hidePhone">取消</view>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				showPhoneModal: false,
				showInsuranceModal: false,
				showDetail: false,
				orderData: {
					companyName: '',
					fromCity: '',
					fromArea: '',
					toCity: '',
					toArea: '',
					freight: '',
					receiptType: 'none',
					agreed: false
				},
				insuranceData: {
					goodsValue: ''
				}
			}
		},
		computed: {
			totalAmount() {
				const freight = parseFloat(this.orderData.freight) || 0;
				const insurance = parseFloat(this.insuranceFee) || 0;
				return (freight + insurance).toFixed(2);
			},
			insuranceFee() {
				const value = parseFloat(this.insuranceData.goodsValue) || 0;
				return (value * 0.003).toFixed(2);
			}
		},
		onLoad(options) {
			if (options.companyName) {
				this.orderData.companyName = options.companyName;
			}
			if (options.startCity) {
				this.orderData.fromCity = options.startCity;
				this.orderData.fromArea = this.parseArea(options.startCity);
			}
			if (options.endCity) {
				this.orderData.toCity = options.endCity;
				this.orderData.toArea = this.parseArea(options.endCity);
			}
		},
		methods: {
			parseArea(city) {
				if (!city) return '';
				const areas = ['栖霞区', '镇海区', '滨江区', '浦东新区', '西湖区', '江宁区'];
				return areas[Math.floor(Math.random() * areas.length)];
			},

			showPhone() {
				this.showPhoneModal = true;
			},

			hidePhone() {
				this.showPhoneModal = false;
			},

			showInsurance() {
				this.showInsuranceModal = true;
			},

			hideInsurance() {
				this.showInsuranceModal = false;
			},

			confirmInsurance() {
				if (!this.insuranceData.goodsValue) {
					uni.showToast({
						title: '请输入货物价值',
						icon: 'none'
					});
					return;
				}
				this.showInsuranceModal = false;
				uni.showToast({
					title: '保价已设置',
					icon: 'success'
				});
			},

			selectReceipt(type) {
				this.orderData.receiptType = type;
			},

			toggleAgreement() {
				this.orderData.agreed = !this.orderData.agreed;
			},

			toggleDetail() {
				this.showDetail = !this.showDetail;
			},

			submitOrder() {
				if (!this.orderData.agreed) {
					uni.showToast({
						title: '请先阅读并同意货物运输协议',
						icon: 'none'
					});
					return;
				}

				if (!this.orderData.freight) {
					uni.showToast({
						title: '请输入运费',
						icon: 'none'
					});
					return;
				}

				uni.showLoading({
					title: '提交中...'
				});

				setTimeout(() => {
					uni.hideLoading();
					uni.showToast({
						title: '下单成功',
						icon: 'success',
						success: () => {
							setTimeout(() => {
								uni.setStorageSync('ordersTab', 0);
		uni.switchTab({
			url: '/pages/orders/orders'
		});
							}, 1500);
						}
					});
				}, 1500);
			}
		}
	}
</script>

<style lang="scss">
	page {
		background-color: #F2F2F2;
		height: 100%;
	}

	.order-page {
		min-height: 100vh;
		background-color: #F2F2F2;
		padding-bottom: 200rpx;
	}

	.company-card {
		margin: 18rpx;
		background-color: #fff;
		border-radius: 8rpx;
		padding: 24rpx;

		.company-header {
			display: flex;
			flex-direction: column;
			margin-bottom: 24rpx;

			.company-name {
				font-family: 'PingFangSC-Semibold', 'PingFang SC', sans-serif;
				font-weight: 650;
				font-size: 32rpx;
				color: #333;
				margin-bottom: 16rpx;
			}

			.route-info {
				display: flex;
				align-items: center;

				.route-from,
				.route-to {
					font-size: 28rpx;
					color: #666;
				}

				.arrow-icon {
					width: 58rpx;
					height: 26rpx;
					margin: 0 16rpx;
				}
			}
		}

		.company-footer {
			display: flex;
			align-items: center;

			.price-tag {
				width: 84rpx;
				height: 44rpx;
				background-color: #F7821B;
				border-radius: 10rpx;
				color: #fff;
				font-size: 20rpx;
				display: flex;
				align-items: center;
				justify-content: center;
			}

			.price-desc {
				flex: 1;
				margin-left: 16rpx;
				font-size: 18rpx;
				color: #666;
				background-color: #fff;
				border: 2rpx solid #F59A23;
				padding: 8rpx 16rpx;
				border-radius: 4rpx;
			}

			.phone-icon {
				width: 54rpx;
				height: 54rpx;
			}
		}
	}

	.price-section {
		margin: 18rpx;
		background-color: #fff;
		border-radius: 16rpx;
		padding: 24rpx;

		.section-title {
			font-family: 'PingFangSC-Semibold', 'PingFang SC', sans-serif;
			font-weight: 650;
			font-size: 32rpx;
			color: #333;
			margin-bottom: 24rpx;
		}

		.price-item {
			display: flex;
			align-items: center;
			justify-content: space-between;
			margin-bottom: 24rpx;

			.price-label {
				font-family: 'PingFangSC-Semibold', 'PingFang SC', sans-serif;
				font-weight: 650;
				font-size: 32rpx;
				color: #333;
			}

			.price-input-wrapper {
				display: flex;
				align-items: center;

				.price-input {
					width: 294rpx;
					height: 50rpx;
					border: 2rpx solid #D7D7D7;
					border-radius: 10rpx;
					padding: 0 16rpx;
					font-size: 26rpx;
					color: #AAA;
					text-align: right;
				}

				.price-unit {
					margin-left: 8rpx;
					font-family: 'PingFangSC-Semibold', 'PingFang SC', sans-serif;
					font-weight: 650;
					font-size: 32rpx;
					color: #333;
				}
			}

			.price-value {
				display: flex;
				align-items: center;

				.value-text {
					font-size: 26rpx;
					color: #666;
				}

				.arrow {
					margin-left: 8rpx;
					color: #999;
					font-size: 24rpx;
				}
			}
		}

		.divider {
			height: 2rpx;
			background-color: #EEEEEE;
			margin-bottom: 24rpx;
		}
	}

	.receipt-section {
		margin: 18rpx;
		background-color: #fff;
		border-radius: 16rpx;
		padding: 24rpx;

		.section-title {
			font-family: 'PingFangSC-Semibold', 'PingFang SC', sans-serif;
			font-weight: 650;
			font-size: 32rpx;
			color: #333;
			margin-bottom: 24rpx;
		}

		.receipt-options {
			display: flex;
			gap: 16rpx;

			.receipt-option {
				flex: 1;
				height: 64rpx;
				border: 2rpx solid #D7D7D7;
				border-radius: 8rpx;
				display: flex;
				align-items: center;
				justify-content: center;
				font-size: 28rpx;
				color: #666;
				transition: all 0.3s;

				&.active {
					background-color: #F7821B;
					border-color: #F7821B;
					color: #fff;
				}
			}
		}
	}

	.bottom-bar {
		position: fixed;
		bottom: 0;
		left: 0;
		right: 0;
		background-color: #fff;
		padding: 24rpx;
		border-top: 1rpx solid #EEEEEE;

		.agreement {
			display: flex;
			align-items: center;
			margin-bottom: 16rpx;

			.checkbox {
				width: 36rpx;
				height: 36rpx;
				border: 2rpx solid #D7D7D7;
				border-radius: 50%;
				display: flex;
				align-items: center;
				justify-content: center;
				margin-right: 12rpx;

				&.checked {
					background-color: #F7821B;
					border-color: #F7821B;

					.check-icon {
						color: #fff;
						font-size: 24rpx;
						font-weight: bold;
					}
				}
			}

			.agreement-text {
				font-size: 24rpx;
				color: #323333;
			}

			.agreement-link {
				font-size: 24rpx;
				color: #027DB4;
			}
		}

		.payment-info {
			display: flex;
			align-items: center;
			justify-content: space-between;

			.detail-toggle {
				display: flex;
				align-items: center;
				margin-right: 16rpx;

				.detail-text {
					font-size: 24rpx;
					color: #666;
				}

				.detail-arrow {
					margin-left: 4rpx;
					font-size: 20rpx;
					color: #999;
					transition: transform 0.3s;

					&.expanded {
						transform: rotate(180deg);
					}
				}
			}

			.payment-amount {
				flex: 1;
				display: flex;
				align-items: center;
				justify-content: flex-end;

				.amount-label {
					font-size: 24rpx;
					color: #323333;
				}

				.amount-value {
					font-size: 32rpx;
					color: #D9001B;
					font-weight: bold;
				}
			}

			.submit-btn {
				width: 200rpx;
				height: 64rpx;
				background-color: #F7821B;
				border-radius: 16rpx;
				color: #fff;
				font-size: 32rpx;
				font-weight: 400;
				border: none;
				display: flex;
				align-items: center;
				justify-content: center;
				margin-left: 24rpx;
			}
		}
	}

	.phone-modal {
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		background-color: rgba(0, 0, 0, 0.5);
		display: flex;
		align-items: flex-end;
		justify-content: center;
		z-index: 1000;

		.phone-content {
			width: 746rpx;
			background-color: #fff;
			border-radius: 20rpx 20rpx 0 0;
			padding: 40rpx;
			display: flex;
			flex-direction: column;
			align-items: center;

			.phone-modal-icon {
				width: 104rpx;
				height: 104rpx;
				margin-bottom: 24rpx;
			}

			.phone-number {
				font-family: 'PingFangSC-Semibold', 'PingFang SC', sans-serif;
				font-weight: 650;
				font-size: 32rpx;
				color: #333;
				margin-bottom: 40rpx;
			}

			.phone-cancel {
				width: 100%;
				height: 80rpx;
				background-color: #F5F5F5;
				border-radius: 40rpx;
				display: flex;
				align-items: center;
				justify-content: center;
				font-size: 30rpx;
				color: #666;
			}
		}
	}

	.insurance-modal {
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		background-color: rgba(0, 0, 0, 0.5);
		display: flex;
		align-items: center;
		justify-content: center;
		z-index: 1000;

		.insurance-content {
			width: 580rpx;
			background-color: #fff;
			border-radius: 20rpx;
			overflow: hidden;

			.insurance-header {
				display: flex;
				align-items: center;
				justify-content: space-between;
				padding: 40rpx 40rpx 32rpx;
				border-bottom: 1rpx solid #EEEEEE;

				.insurance-title {
					font-family: 'PingFangSC-Semibold', 'PingFang SC', sans-serif;
					font-weight: 650;
					font-size: 36rpx;
					color: #333;
				}

				.insurance-close {
					width: 48rpx;
					height: 48rpx;
					display: flex;
					align-items: center;
					justify-content: center;

					.close-icon {
						width: 32rpx;
						height: 32rpx;
					}
				}
			}

			.insurance-body {
				padding: 40rpx;

				.insurance-item {
					display: flex;
					align-items: center;
					justify-content: space-between;
					margin-bottom: 40rpx;

					.insurance-label {
						font-size: 32rpx;
						color: #333;
					}

					.insurance-input-wrapper {
						display: flex;
						align-items: center;

						.insurance-input {
							width: 280rpx;
							height: 72rpx;
							border: 2rpx solid #D7D7D7;
							border-radius: 12rpx;
							padding: 0 20rpx;
							font-size: 30rpx;
							color: #333;
							text-align: right;
						}

						.insurance-unit {
							margin-left: 16rpx;
							font-size: 32rpx;
							color: #666;
						}
					}
				}

				.insurance-info {
					display: flex;
					align-items: center;
					justify-content: space-between;
					margin-bottom: 32rpx;

					.info-label {
						font-size: 30rpx;
						color: #666;
					}

					.info-value {
						font-size: 30rpx;
						color: #333;

						&.highlight {
							color: #D9001B;
							font-weight: 650;
						}
					}
				}
			}

			.insurance-footer {
				display: flex;
				border-top: 1rpx solid #EEEEEE;

				.insurance-cancel-btn,
				.insurance-confirm-btn {
					flex: 1;
					height: 112rpx;
					border: none;
					font-size: 34rpx;
					font-weight: 400;
					display: flex;
					align-items: center;
					justify-content: center;
				}

				.insurance-cancel-btn {
					background-color: #fff;
					color: #666;
					border-right: 1rpx solid #EEEEEE;
				}

				.insurance-confirm-btn {
					background-color: #F7821B;
					color: #fff;
				}
			}
		}
	}
</style>
