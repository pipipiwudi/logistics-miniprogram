<template>
	<view class="container">
		<!-- 起止地点选择 -->
		<view class="location-section">
			<view class="location-item">
				<view class="location-icon start">
					<text class="icon-text">起</text>
				</view>
				<input class="location-input" v-model="startLocation" placeholder="出发地" />
			</view>
			<view class="location-divider">
				<text class="divider-icon">→</text>
			</view>
			<view class="location-item">
				<view class="location-icon end">
					<text class="icon-text">终</text>
				</view>
				<input class="location-input" v-model="endLocation" placeholder="目的地" />
			</view>
		</view>

		<!-- 快递公司 -->
		<view class="form-item" @click="selectCompany">
			<text class="item-label">快递公司</text>
			<text class="item-value">{{ selectedCompany || '选择快递' }}</text>
			<uni-icons type="right" size="14" color="#999"></uni-icons>
		</view>

		<!-- 物品信息 -->
		<view class="form-item" @click="selectItem">
			<text class="item-label">物品信息</text>
			<text class="item-value">{{ selectedItem || '物品' }}</text>
			<uni-icons type="right" size="14" color="#999"></uni-icons>
		</view>

		<!-- 运费 -->
		<view class="form-item freight-row">
			<text class="item-label required"><text class="required-mark">*</text>运费</text>
			<input class="freight-input" type="digit" v-model="freight" placeholder="请输入运费" />
			<text class="unit">元</text>
			<view class="checkbox-wrapper" @click="toggleNegotiable">
				<view class="checkbox" :class="{ checked: isNegotiable }">
					<text class="check-mark" v-if="isNegotiable">✓</text>
				</view>
				<text class="checkbox-label">可议价</text>
			</view>
		</view>

		<!-- 开票要求 -->
		<view class="form-item invoice-row">
			<text class="item-label">开票要求</text>
			<view class="invoice-options">
				<view class="invoice-btn" :class="{ active: invoiceType === 'none' }" @click="selectInvoice('none')">无需</view>
				<view class="invoice-btn" :class="{ active: invoiceType === 'special' }" @click="selectInvoice('special')">专票</view>
				<view class="invoice-btn" :class="{ active: invoiceType === 'normal' }" @click="selectInvoice('normal')">普票</view>
			</view>
		</view>

		<!-- 支付方式 -->
		<view class="form-item">
			<text class="item-label">支付方式</text>
			<text class="item-value">线上寄付</text>
			<uni-icons type="right" size="14" color="#999"></uni-icons>
		</view>

		<!-- 备注信息 -->
		<view class="form-item" @click="addRemark">
			<text class="item-label">备注信息</text>
			<text class="item-value placeholder">{{ remark || '选填' }}</text>
			<uni-icons type="right" size="14" color="#999"></uni-icons>
		</view>

		<!-- 优惠券 -->
		<view class="form-item" @click="selectCoupon">
			<text class="item-label">优惠券</text>
			<text class="item-value placeholder">{{ selectedCoupon || '暂无可用' }}</text>
			<uni-icons type="right" size="14" color="#999"></uni-icons>
		</view>

		<!-- 底部操作栏 -->
		<view class="bottom-bar">
			<view class="agreement-row" @click="toggleAgreement">
				<view class="checkbox" :class="{ checked: isAgreed }">
					<text class="check-mark" v-if="isAgreed">✓</text>
				</view>
				<text class="agreement-text">我已阅读并同意《物流服务协议》</text>
			</view>
			<view class="submit-row">
				<view class="price-section">
					<text class="price-label">支付金额</text>
					<text class="price-amount">¥{{ totalAmount }}</text>
				</view>
				<view class="submit-btn" :class="{ disabled: !canSubmit }" @click="submitOrder">
					<text class="btn-text">立即下单</text>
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
			selectedCompany: '',
			selectedItem: '',
			freight: '',
			isNegotiable: false,
			invoiceType: 'none',
			remark: '',
			selectedCoupon: '',
			isAgreed: false
		}
	},
	computed: {
		totalAmount() {
			let amount = parseFloat(this.freight) || 0;
			return amount.toFixed(2);
		},
		canSubmit() {
			return this.startLocation && this.endLocation && this.selectedCompany && this.selectedItem && this.freight && this.isAgreed;
		}
	},
	methods: {
		selectCompany() {
			uni.showActionSheet({
				itemList: ['顺丰快递', '中通快递', '圆通快递', '申通快递', '韵达快递', '德邦物流'],
				success: (res) => {
					const companies = ['顺丰快递', '中通快递', '圆通快递', '申通快递', '韵达快递', '德邦物流'];
					this.selectedCompany = companies[res.tapIndex];
				}
			});
		},
		selectItem() {
			uni.showActionSheet({
				itemList: ['文件', '日用品', '电子产品', '服装', '食品', '其他'],
				success: (res) => {
					const items = ['文件', '日用品', '电子产品', '服装', '食品', '其他'];
					this.selectedItem = items[res.tapIndex];
				}
			});
		},
		toggleNegotiable() {
			this.isNegotiable = !this.isNegotiable;
		},
		selectInvoice(type) {
			this.invoiceType = type;
		},
		addRemark() {
			uni.showModal({
				title: '备注信息',
				editable: true,
				placeholderText: '请输入备注信息',
				success: (res) => {
					if (res.confirm && res.content) {
						this.remark = res.content;
					}
				}
			});
		},
		selectCoupon() {
			uni.showToast({
				title: '暂无可用优惠券',
				icon: 'none'
			});
		},
		toggleAgreement() {
			this.isAgreed = !this.isAgreed;
		},
		submitOrder() {
			if (!this.canSubmit) {
				uni.showToast({
					title: '请完善订单信息',
					icon: 'none'
				});
				return;
			}

			const orderData = {
				startLocation: this.startLocation,
				endLocation: this.endLocation,
				company: this.selectedCompany,
				item: this.selectedItem,
				freight: this.freight,
				isNegotiable: this.isNegotiable,
				invoiceType: this.invoiceType,
				remark: this.remark,
				totalAmount: this.totalAmount
			};

			console.log('[Discount] Submit order:', orderData);

			uni.showModal({
				title: '确认下单',
				content: `${this.startLocation} → ${this.endLocation}\n${this.selectedCompany}\n运费: ¥${this.freight}\n支付金额: ¥${this.totalAmount}`,
				confirmText: '确认支付',
				success: (res) => {
					if (res.confirm) {
						uni.showToast({
							title: '下单成功',
							icon: 'success'
						});
						setTimeout(() => {
							uni.navigateBack();
						}, 1500);
					}
				}
			});
		}
	}
}
</script>

<style lang="scss" scoped>
page {
	background-color: #F2F2F2;
}

.container {
	min-height: 100vh;
	padding-bottom: 160rpx;
}

/* 起止地点选择 */
.location-section {
	background: #fff;
	margin: 20rpx 24rpx;
	border-radius: 12rpx;
	padding: 24rpx;
	display: flex;
	align-items: center;
	gap: 20rpx;

	.location-item {
		flex: 1;
		display: flex;
		align-items: center;
		gap: 16rpx;

		.location-icon {
			width: 48rpx;
			height: 48rpx;
			border-radius: 50%;
			display: flex;
			align-items: center;
			justify-content: center;
			flex-shrink: 0;

			&.start {
				background: #4D77DA;

				.icon-text {
					color: #fff;
					font-size: 24rpx;
					font-weight: bold;
				}
			}

			&.end {
				background: #FF6B6B;

				.icon-text {
					color: #fff;
					font-size: 24rpx;
					font-weight: bold;
				}
			}
		}

		.location-input {
			flex: 1;
			font-size: 28rpx;
			color: #333;
		}
	}

	.location-divider {
		width: 40rpx;
		display: flex;
		align-items: center;
		justify-content: center;

		.divider-icon {
			font-size: 28rpx;
			color: #999;
		}
	}
}

/* 表单项 */
.form-item {
	background: #fff;
	margin: 20rpx 24rpx;
	border-radius: 12rpx;
	padding: 24rpx;
	display: flex;
	align-items: center;
	gap: 16rpx;

	.item-label {
		font-size: 28rpx;
		color: #333;
		min-width: 140rpx;

		&.required {
			.required-mark {
				color: #D9001B;
				margin-right: 4rpx;
			}
		}
	}

	.item-value {
		flex: 1;
		font-size: 28rpx;
		color: #333;

		&.placeholder {
			color: #999;
		}
	}
}

/* 运费行 */
.freight-row {
	align-items: center;

	.freight-input {
		flex: 1;
		height: 60rpx;
		padding: 0 16rpx;
		border: 1rpx solid #E0E0E0;
		border-radius: 8rpx;
		font-size: 28rpx;
		color: #333;
	}

	.unit {
		font-size: 28rpx;
		color: #333;
		margin-right: 20rpx;
	}

	.checkbox-wrapper {
		display: flex;
		align-items: center;
		gap: 8rpx;

		.checkbox {
			width: 32rpx;
			height: 32rpx;
			border: 2rpx solid #E0E0E0;
			border-radius: 50%;
			display: flex;
			align-items: center;
			justify-content: center;

			&.checked {
				background: #4D77DA;
				border-color: #4D77DA;

				.check-mark {
					color: #fff;
					font-size: 20rpx;
					font-weight: bold;
				}
			}
		}

		.checkbox-label {
			font-size: 24rpx;
			color: #333;
		}
	}
}

/* 开票行 */
.invoice-row {
	flex-direction: column;
	align-items: flex-start;

	.item-label {
		margin-bottom: 16rpx;
	}

	.invoice-options {
		display: flex;
		gap: 12rpx;
		width: 100%;

		.invoice-btn {
			flex: 1;
			height: 60rpx;
			border: 1rpx solid #E0E0E0;
			border-radius: 8rpx;
			display: flex;
			align-items: center;
			justify-content: center;
			font-size: 26rpx;
			color: #333;
			background: #fff;

			&.active {
				background: #4D77DA;
				border-color: #4D77DA;
				color: #fff;
			}
		}
	}
}

/* 底部操作栏 */
.bottom-bar {
	position: fixed;
	bottom: 0;
	left: 0;
	right: 0;
	background: #fff;
	padding: 20rpx 24rpx;
	padding-bottom: calc(20rpx + env(safe-area-inset-bottom));
	border-top: 1rpx solid #E0E0E0;
	display: flex;
	flex-direction: column;
	gap: 16rpx;

	.agreement-row {
		display: flex;
		align-items: center;
		gap: 12rpx;

		.checkbox {
			width: 32rpx;
			height: 32rpx;
			border: 2rpx solid #E0E0E0;
			border-radius: 50%;
			display: flex;
			align-items: center;
			justify-content: center;

			&.checked {
				background: #4D77DA;
				border-color: #4D77DA;

				.check-mark {
					color: #fff;
					font-size: 20rpx;
					font-weight: bold;
				}
			}
		}

		.agreement-text {
			font-size: 24rpx;
			color: #666;
		}
	}

	.submit-row {
		display: flex;
		align-items: center;
		gap: 20rpx;

		.price-section {
			display: flex;
			flex-direction: column;
			gap: 4rpx;

			.price-label {
				font-size: 24rpx;
				color: #666;
			}

			.price-amount {
				font-size: 36rpx;
				font-weight: bold;
				color: #D9001B;
			}
		}

		.submit-btn {
			flex: 1;
			height: 80rpx;
			background: linear-gradient(135deg, #4D77DA 0%, #6B8CE6 100%);
			border-radius: 40rpx;
			display: flex;
			align-items: center;
			justify-content: center;

			&.disabled {
				opacity: 0.5;
				background: #ccc;
			}

			.btn-text {
				font-size: 30rpx;
				font-weight: 600;
				color: #fff;
			}
		}
	}
}
</style>
