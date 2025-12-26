<template>
	<view class="container">
		<!-- 顶部标题 -->
		<view class="header-section">
			<text class="page-title">查报价</text>
			<text class="page-subtitle">获取实时物流报价</text>
		</view>

		<!-- 主要内容卡片 -->
		<view class="main-card">
			<!-- 报价类型切换 -->
			<view class="form-section">
				<text class="section-title">报价类型</text>
				<view class="quote-type-tabs">
					<view class="quote-tab" :class="{ active: formData.quoteType === '零担' }" @click="formData.quoteType = '零担'">
						<image src="/static/home/icon_ltl.svg" class="quote-icon" v-if="formData.quoteType !== '零担'"></image>
						<image src="/static/home/icon_ltl_active.svg" class="quote-icon" v-else></image>
						<text>零担报价</text>
					</view>
					<view class="quote-tab" :class="{ active: formData.quoteType === '整车' }" @click="formData.quoteType = '整车'">
						<image src="/static/home/icon_ftl.svg" class="quote-icon" v-if="formData.quoteType !== '整车'"></image>
						<image src="/static/home/icon_ftl_active.svg" class="quote-icon" v-else></image>
						<text>整车报价</text>
					</view>
				</view>
			</view>

			<!-- 起止地点 -->
			<view class="form-section">
				<text class="section-title">起止地点</text>
				<view class="route-input-container">
					<view class="route-input-row">
						<view class="route-input" @click="selectCity('start')">
							<text class="route-label">发货地</text>
							<text class="route-value" :class="{ placeholder: !formData.startCity }">
								{{ formData.startCity || '请选择发货地' }}
							</text>
						</view>

						<view class="exchange-box" @click="exchangeCities">
							<image src="/static/home/icon_exchange.svg" class="exchange-icon"></image>
						</view>

						<view class="route-input" @click="selectCity('end')">
							<text class="route-label">收货地</text>
							<text class="route-value" :class="{ placeholder: !formData.endCity }">
								{{ formData.endCity || '请选择收货地' }}
							</text>
						</view>
					</view>
				</view>
			</view>

			<!-- 货物信息（零担报价时显示） -->
			<view class="form-section" v-if="formData.quoteType === '零担'">
				<text class="section-title">货物信息</text>
				<view class="cargo-info-row">
					<view class="input-small" @click="inputWeight">
						<text class="input-label">重量</text>
						<text class="input-value" :class="{ placeholder: !formData.weight }">
							{{ formData.weight || '请输入' }}
						</text>
						<text class="unit">kg</text>
					</view>
					<view class="input-small" @click="inputVolume">
						<text class="input-label">体积</text>
						<text class="input-value" :class="{ placeholder: !formData.volume }">
							{{ formData.volume || '请输入' }}
						</text>
						<text class="unit">m³</text>
					</view>
				</view>
			</view>

			<!-- 车型要求（整车报价时显示） -->
			<view class="form-section" v-if="formData.quoteType === '整车'">
				<text class="section-title">车辆要求</text>
				<view class="vehicle-input" @click="inputVehicleType">
					<text class="input-label">车型</text>
					<text class="input-value" :class="{ placeholder: !formData.vehicleType }">
						{{ formData.vehicleType || '请选择车型' }}
					</text>
				</view>
			</view>

			<!-- 提交按钮 -->
			<view class="submit-section">
				<button class="submit-btn" @click="submitQuote">立即查询报价</button>
			</view>
		</view>

		<!-- 报价结果 -->
		<view class="result-card" v-if="showResults">
			<view class="result-header">
				<text class="result-title">报价结果</text>
				<text class="result-count">共 {{ results.length }} 个报价</text>
		 </view>

			<view class="quote-list">
				<view class="quote-item" v-for="(item, index) in results" :key="index">
					<view class="quote-header">
						<view class="carrier-info">
							<view class="carrier-logo" :style="{ backgroundColor: item.bgColor }">
								<uni-icons :type="item.icon" size="20" color="#fff"></uni-icons>
							</view>
							<text class="carrier-name">{{ item.carrier }}</text>
							<view class="carrier-tag" v-if="item.tag">{{ item.tag }}</view>
						</view>
						<view class="price-info">
							<text class="price">¥{{ item.price }}</text>
							<text class="price-unit">元</text>
						</view>
					</view>

					<view class="quote-details">
						<view class="detail-row">
							<text class="label">时效</text>
							<text class="value">{{ item.time }}</text>
						</view>
						<view class="detail-row">
							<text class="label">距离</text>
							<text class="value">{{ item.distance }}</text>
						</view>
						<view class="detail-row" v-if="item.weight">
							<text class="label">重量</text>
							<text class="value">{{ item.weight }}</text>
						</view>
						<view class="detail-row" v-if="item.volume">
							<text class="label">体积</text>
							<text class="value">{{ item.volume }}</text>
						</view>
					</view>

					<view class="quote-actions">
						<button class="action-btn primary" @click="selectQuote(item)">选择此报价</button>
						<button class="action-btn secondary" @click="contactCarrier(item)">联系承运商</button>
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
				formData: {
					quoteType: '零担',
					startCity: '',
					endCity: '',
					weight: '',
					volume: '',
					vehicleType: ''
				},
				showResults: false,
				results: []
			}
		},
		onLoad(options) {
			// 处理从地址簿返回的数据
			if (options.type && options.city) {
				if (options.type === 'start') {
					this.formData.startCity = options.city;
				} else if (options.type === 'end') {
					this.formData.endCity = options.city;
				}
				uni.showToast({ title: '地址已选择', icon: 'success' });
			}
		},
		methods: {
			selectCity(type) {
				uni.navigateTo({
					url: `/pages/mine/address?from=query_quote&type=${type}`
				});
			},

			exchangeCities() {
				if (this.formData.startCity && this.formData.endCity) {
					const temp = this.formData.startCity;
					this.formData.startCity = this.formData.endCity;
					this.formData.endCity = temp;
					uni.showToast({ title: '已交换', icon: 'success' });
				} else {
					uni.showToast({ title: '请先选择城市', icon: 'none' });
				}
			},

			inputWeight() {
				uni.showModal({
					title: '货物重量',
					editable: true,
					placeholderText: '请输入重量(kg)',
					success: (res) => {
						if (res.confirm && res.content.trim()) {
							this.formData.weight = res.content.trim();
						}
					}
				});
			},

			inputVolume() {
				uni.showModal({
					title: '货物体积',
					editable: true,
					placeholderText: '请输入体积(m³)',
					success: (res) => {
						if (res.confirm && res.content.trim()) {
							this.formData.volume = res.content.trim();
						}
					}
				});
			},

			inputVehicleType() {
				const vehicleTypes = ['4.2米厢货', '6.8米厢货', '9.6米厢货', '13米高栏', '17.5米平板', '冷藏车', '危险品车'];
				uni.showActionSheet({
					itemList: vehicleTypes,
					success: (res) => {
						this.formData.vehicleType = vehicleTypes[res.tapIndex];
					}
				});
			},

			submitQuote() {
				// 验证必填项
				if (!this.formData.startCity || !this.formData.endCity) {
					uni.showToast({ title: '请选择起止地点', icon: 'none' });
					return;
				}

				if (this.formData.quoteType === '零担') {
					if (!this.formData.weight) {
						uni.showToast({ title: '请输入货物重量', icon: 'none' });
						return;
					}
				} else {
					if (!this.formData.vehicleType) {
						uni.showToast({ title: '请选择车型', icon: 'none' });
						return;
					}
				}

				// 模拟报价查询
				this.mockQuoteResults();
				this.showResults = true;

				uni.showToast({
					title: '报价查询成功',
					icon: 'success',
					success: () => {
						setTimeout(() => {
							uni.createSelectorQuery()
								.select('.result-card')
								.boundingClientRect(data => {
									if (data) {
										uni.pageScrollTo({
											scrollTop: data.top - 100,
											duration: 300
										});
									}
								})
								.exec();
						}, 100);
					}
				});
			},

			mockQuoteResults() {
				// 模拟报价数据
				if (this.formData.quoteType === '零担') {
					this.results = [
						{
							carrier: '顺丰速运',
							tag: '品牌保障',
							price: Math.floor(Math.random() * 500) + 300,
							time: '12小时',
							distance: '180km',
							weight: this.formData.weight + 'kg',
							volume: this.formData.volume ? this.formData.volume + 'm³' : '',
							bgColor: '#27ae60',
							icon: 'checkbox-filled'
						},
						{
							carrier: '德邦物流',
							tag: '大件专家',
							price: Math.floor(Math.random() * 400) + 250,
							time: '18小时',
							distance: '180km',
							weight: this.formData.weight + 'kg',
							volume: this.formData.volume ? this.formData.volume + 'm³' : '',
							bgColor: '#2980b9',
							icon: 'cart-filled'
						},
						{
							carrier: '安能物流',
							tag: '快运专线',
							price: Math.floor(Math.random() * 350) + 200,
							time: '24小时',
							distance: '180km',
							weight: this.formData.weight + 'kg',
							volume: this.formData.volume ? this.formData.volume + 'm³' : '',
							bgColor: '#8e44ad',
							icon: 'flag-filled'
						}
					];
				} else {
					this.results = [
						{
							carrier: '聚盟共建',
							tag: '安徽专线',
							price: Math.floor(Math.random() * 2000) + 1500,
							time: '24小时',
							distance: '180km',
							bgColor: '#2C3E50',
							icon: 'paperplane-filled'
						},
						{
							carrier: '共生物流平台',
							tag: '全国网络',
							price: Math.floor(Math.random() * 1800) + 1200,
							time: '36小时',
							distance: '180km',
							bgColor: '#16a085',
							icon: 'shop-filled'
						},
						{
							carrier: '信实物流',
							tag: '优质服务',
							price: Math.floor(Math.random() * 2200) + 1800,
							time: '20小时',
							distance: '180km',
							bgColor: '#e74c3c',
							icon: 'star-filled'
						}
					];
				}
			},

			selectQuote(item) {
				uni.showModal({
					title: '确认选择',
					content: `选择 ${item.carrier} 的报价 ¥${item.price}？`,
					confirmText: '确认',
					success: (res) => {
						if (res.confirm) {
							uni.showToast({
								title: `已选择 ${item.carrier}`,
								icon: 'success',
								success: () => {
									setTimeout(() => {
										uni.navigateBack();
									}, 1500);
								}
							});
						}
					}
				});
			},

			contactCarrier(item) {
				uni.makePhoneCall({
					phoneNumber: '13800000000'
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
		padding: 20rpx 24rpx 40rpx;
	}

	/* Header Section */
	.header-section {
		margin-bottom: 30rpx;

		.page-title {
			font-size: 40rpx;
			font-weight: bold;
			color: #333;
			display: block;
			margin-bottom: 8rpx;
		}

		.page-subtitle {
			font-size: 26rpx;
			color: #666;
			display: block;
		}
	}

	/* Main Card */
	.main-card {
		background-color: #fff;
		border-radius: 20rpx;
		padding: 30rpx;
		margin-bottom: 20rpx;
	}

	/* Form Section */
	.form-section {
		margin-bottom: 40rpx;

		&:last-child {
			margin-bottom: 0;
		}

		.section-title {
			font-size: 32rpx;
			font-weight: bold;
			color: #333;
			margin-bottom: 20rpx;
			display: block;
		}
	}

	/* Quote Type Tabs */
	.quote-type-tabs {
		display: flex;
		gap: 20rpx;

		.quote-tab {
			flex: 1;
			height: 80rpx;
			display: flex;
			align-items: center;
			justify-content: center;
			background-color: #F5F5F5;
			border-radius: 12rpx;
			font-size: 28rpx;
			color: #666;
			border: 2rpx solid transparent;
			cursor: pointer;
			transition: all 0.3s;

			.quote-icon {
				width: 32rpx;
				height: 32rpx;
				margin-right: 8rpx;
			}

			&.active {
				background-color: #F7821B;
				color: #fff;
				border-color: #F7821B;
				font-weight: bold;
			}
		}
	}

	/* Route Input Container */
	.route-input-container {
		background-color: #fff;
		border-radius: 12rpx;
		padding: 20rpx;
		border: 2rpx solid #E0E0E0;

		.route-input-row {
			display: flex;
			align-items: center;
			justify-content: space-between;
			gap: 20rpx;

			.route-input {
				flex: 1;
				background-color: #F5F5F5;
				border-radius: 8rpx;
				padding: 20rpx;
				display: flex;
				flex-direction: column;
				gap: 8rpx;
				cursor: pointer;

				.route-label {
					font-size: 24rpx;
					color: #666;
				}

				.route-value {
					font-size: 30rpx;
					color: #333;
					font-weight: 500;

					&.placeholder {
						color: #999;
					}
				}
			}

			.exchange-box {
				width: 60rpx;
				height: 60rpx;
				background-color: #F5F5F5;
				border-radius: 8rpx;
				display: flex;
				align-items: center;
				justify-content: center;
				cursor: pointer;

				.exchange-icon {
					width: 40rpx;
					height: 40rpx;
				}
			}
		}
	}

	/* Cargo Info Row */
	.cargo-info-row {
		display: flex;
		gap: 20rpx;

		.input-small {
			flex: 1;
			background-color: #F5F5F5;
			border-radius: 12rpx;
			padding: 20rpx;
			display: flex;
			align-items: center;
			justify-content: space-between;
			cursor: pointer;

			.input-label {
				font-size: 26rpx;
				color: #666;
			}

			.input-value {
				font-size: 30rpx;
				color: #333;
				font-weight: 500;

				&.placeholder {
					color: #999;
				}
			}

			.unit {
				font-size: 26rpx;
				color: #666;
				margin-left: 8rpx;
			}
		}
	}

	/* Vehicle Input */
	.vehicle-input {
		background-color: #F5F5F5;
		border-radius: 12rpx;
		padding: 20rpx;
		display: flex;
		align-items: center;
		justify-content: space-between;
		cursor: pointer;

		.input-label {
			font-size: 26rpx;
			color: #666;
		}

		.input-value {
			font-size: 30rpx;
			color: #333;
			font-weight: 500;

			&.placeholder {
				color: #999;
			}
		}
	}

	/* Submit Section */
	.submit-section {
		margin-top: 40rpx;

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
	}

	/* Result Card */
	.result-card {
		background-color: #fff;
		border-radius: 20rpx;
		padding: 30rpx;
		margin-bottom: 20rpx;

		.result-header {
			display: flex;
			justify-content: space-between;
			align-items: center;
			margin-bottom: 20rpx;
			padding-bottom: 20rpx;
			border-bottom: 1rpx solid #F0F0F0;

			.result-title {
				font-size: 32rpx;
				font-weight: bold;
				color: #333;
			}

			.result-count {
				font-size: 26rpx;
				color: #F7821B;
				font-weight: 500;
			}
		}
	}

	/* Quote List */
	.quote-list {
		.quote-item {
			padding: 24rpx;
			border: 2rpx solid #E0E0E0;
			border-radius: 12rpx;
			margin-bottom: 20rpx;

			&:last-child {
				margin-bottom: 0;
			}

			.quote-header {
				display: flex;
				justify-content: space-between;
				align-items: center;
				margin-bottom: 16rpx;

				.carrier-info {
					display: flex;
					align-items: center;
					gap: 12rpx;

					.carrier-logo {
						width: 50rpx;
						height: 50rpx;
						border-radius: 8rpx;
						display: flex;
						align-items: center;
						justify-content: center;
					}

					.carrier-name {
						font-size: 30rpx;
						font-weight: bold;
						color: #333;
					}

					.carrier-tag {
						background-color: #F7821B;
						color: #fff;
						font-size: 18rpx;
						padding: 4rpx 8rpx;
						border-radius: 6rpx;
					}
				}

				.price-info {
					display: flex;
					align-items: baseline;
					gap: 4rpx;

					.price {
						font-size: 36rpx;
						font-weight: bold;
						color: #F7821B;
					}

					.price-unit {
						font-size: 24rpx;
						color: #666;
					}
				}
			}

			.quote-details {
				display: grid;
				grid-template-columns: 1fr 1fr;
				gap: 12rpx;
				margin-bottom: 16rpx;
				padding: 16rpx;
				background-color: #F9F9F9;
				border-radius: 8rpx;

				.detail-row {
					display: flex;
					justify-content: space-between;
					align-items: center;

					.label {
						font-size: 22rpx;
						color: #999;
					}

					.value {
						font-size: 24rpx;
						color: #333;
						font-weight: 500;
					}
				}
			}

			.quote-actions {
				display: flex;
				gap: 12rpx;

				.action-btn {
					flex: 1;
					height: 60rpx;
					line-height: 60rpx;
					border-radius: 30rpx;
					font-size: 26rpx;
					font-weight: 500;
					border: none;

					&.primary {
						background-color: #F7821B;
						color: #fff;
					}

					&.secondary {
						background-color: #F5F5F5;
						color: #666;
					}

					&:active {
						opacity: 0.8;
					}
				}
			}
		}
	}
</style>