<template>
	<view class="container">
		<!-- 查询表单 -->
		<view class="query-form">
			<view class="form-inputs">
				<view class="input-item">
					<input class="route-input" type="text" placeholder="出发地" v-model="formData.startCity" />
				</view>
				<view class="exchange-btn" @click="exchangeCities">
					<image src="/static/home/icon_exchange.svg" class="exchange-icon"></image>
				</view>
				<view class="input-item">
					<input class="route-input" type="text" placeholder="目的地" v-model="formData.endCity" />
				</view>
			</view>
			<button class="query-btn" @click="submitQuery">查询</button>
		</view>

		<!-- 排序选项 -->
		<view class="sort-options">
			<view 
				class="sort-item" 
				:class="{ active: currentSort === 'comprehensive' }" 
				@click="changeSort('comprehensive')"
			>
				<text>综合排序</text>
			</view>
			<view 
				class="sort-item" 
				:class="{ active: currentSort === 'sales' }" 
				@click="changeSort('sales')"
			>
				<text>销量排序</text>
			</view>
			<view 
				class="sort-item" 
				:class="{ active: currentSort === 'rating' }" 
				@click="changeSort('rating')"
			>
				<text>评价排序</text>
			</view>
			<view 
				class="sort-item" 
				:class="{ active: currentSort === 'distance' }" 
				@click="changeSort('distance')"
			>
				<text>距离排序</text>
			</view>
		</view>

		<!-- 查询结果列表 -->
		<view class="result-list" v-if="showResults">
			<view class="result-card" v-for="(item, index) in results" :key="index">
				<!-- 公司信息 -->
				<view class="company-info">
					<image src="/static/home/icon_company.svg" class="company-logo"></image>
					<view class="company-details">
						<text class="company-name">{{ item.companyName }}</text>
						<view class="route-info">
							<text class="location">{{ item.from }}</text>
							<image src="/static/home/icon_exchange.svg" class="arrow-icon"></image>
							<text class="location">{{ item.to }}</text>
						</view>
						<text class="company-stats">评分 {{ item.rating }} &nbsp;&nbsp; 浏览量{{ item.views }}&nbsp;&nbsp; 收藏 {{ item.favorites }}</text>
					</view>
					<view class="card-actions">
						<image src="/static/home/icon_favorite.svg" class="favorite-icon"></image>
					</view>
				</view>
				<!-- 底部操作 -->
				<view class="card-footer">
					<view class="route-text">
						<view class="route-location">
							<text class="route-label">出发地：</text>
							<text class="route-value">{{ item.fromDetail || item.from }}</text>
						</view>
						<view class="route-location">
							<text class="route-label">目的地：</text>
							<text class="route-value">{{ item.toDetail || item.to }}</text>
						</view>
					</view>
					<button class="order-btn" @click="placeOrder(item)">下单</button>
				</view>
			</view>
		</view>

		<!-- 空状态 -->
		<view class="empty-state" v-if="!showResults">
			<image src="/static/images/empty-box.png" class="empty-img"></image>
			<text class="empty-text">请输入起止地点进行查询</text>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				formData: {
					startCity: '',
					endCity: ''
				},
				currentSort: 'comprehensive',
				showResults: false,
				results: []
			}
		},
		onLoad(options) {
			if (options.startCity) {
				this.formData.startCity = options.startCity;
			}
			if (options.endCity) {
				this.formData.endCity = options.endCity;
			}
			if (options.startCity || options.endCity) {
				uni.showToast({ title: '地址已带入', icon: 'success' });
			}
		},
		methods: {
			goBack() {
				uni.navigateBack();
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

			changeSort(sortType) {
				this.currentSort = sortType;
				this.sortResults(sortType);
			},

			sortResults(sortType) {
				if (!this.results || this.results.length === 0) return;

				switch (sortType) {
					case 'sales':
						this.results.sort((a, b) => b.views - a.views);
						break;
					case 'rating':
						this.results.sort((a, b) => b.rating - a.rating);
						break;
					case 'distance':
						this.results.sort((a, b) => a.distanceNum - b.distanceNum);
						break;
					default:
						this.results.sort((a, b) => b.rating - a.rating);
				}
			},

			submitQuery() {
				if (!this.formData.startCity || !this.formData.endCity) {
					uni.showToast({ title: '请选择起止地点', icon: 'none' });
					return;
				}

				this.mockQueryResults();
				this.showResults = true;

				uni.showToast({
					title: '查询成功',
					icon: 'success',
					success: () => {
						setTimeout(() => {
							uni.createSelectorQuery()
								.select('.result-list')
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

			mockQueryResults() {
				const mockData = [
					{
						companyName: '顺丰速运',
						from: this.formData.startCity || '杭州',
						fromDetail: '浙江省杭州市西湖区文三路',
						to: this.formData.endCity || '上海',
						toDetail: '上海市浦东新区张江高科',
						rating: 4.8,
						views: 12580,
						favorites: 892,
						distance: '180km',
						distanceNum: 180
					},
					{
						companyName: '德邦物流',
						from: this.formData.startCity || '杭州',
						fromDetail: '浙江省杭州市余杭区未来科技城',
						to: this.formData.endCity || '上海',
						toDetail: '上海市闵行区虹桥商务区',
						rating: 4.6,
						views: 9876,
						favorites: 654,
						distance: '180km',
						distanceNum: 180
					},
					{
						companyName: '共生物流',
						from: this.formData.startCity || '杭州',
						fromDetail: '浙江省杭州市滨江区物联网小镇',
						to: this.formData.endCity || '上海',
						toDetail: '上海市嘉定区安亭汽车城',
						rating: 4.5,
						views: 7654,
						favorites: 543,
						distance: '185km',
						distanceNum: 185
					},
					{
						companyName: '安能物流',
						from: this.formData.startCity || '杭州',
						fromDetail: '浙江省杭州市萧山区钱江世纪城',
						to: this.formData.endCity || '上海',
						toDetail: '上海市青浦区徐泾镇',
						rating: 4.4,
						views: 6543,
						favorites: 432,
						distance: '190km',
						distanceNum: 190
					}
				];

				this.results = mockData;
			},

			placeOrder(item) {
				uni.navigateTo({
					url: `/pages/orders/create?companyName=${encodeURIComponent(item.companyName)}&startCity=${encodeURIComponent(item.from)}&endCity=${encodeURIComponent(item.to)}`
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
		min-height: 100vh;
		background-color: #F2F2F2;
		padding-bottom: 40rpx;
	}

	.query-form {
		margin-top: 20rpx;
		background-color: #fff;
		padding: 24rpx;
		margin-left: 18rpx;
		margin-right: 18rpx;
		border-radius: 8rpx;

		.form-inputs {
			display: flex;
			align-items: center;
			justify-content: space-between;
			margin-bottom: 24rpx;

			.input-item {
				flex: 1;

				.route-input {
					width: 100%;
					height: 70rpx;
					background-color: #F5F5F5;
					border-radius: 8rpx;
					padding: 0 20rpx;
					font-size: 28rpx;
					color: #333;
				}
			}

			.exchange-btn {
				width: 60rpx;
				height: 60rpx;
				margin: 0 20rpx;
				display: flex;
				align-items: center;
				justify-content: center;

				.exchange-icon {
					width: 40rpx;
					height: 40rpx;
				}
			}
		}

		.query-btn {
			width: 100%;
			height: 70rpx;
			background-color: #F7821B;
			border-radius: 18rpx;
			color: #fff;
			font-size: 36rpx;
			font-weight: 400;
			border: none;
			display: flex;
			align-items: center;
			justify-content: center;
		}
	}

	.sort-options {
		display: flex;
		align-items: center;
		justify-content: space-around;
		padding: 24rpx 18rpx;
		background-color: #F2F2F2;

		.sort-item {
			padding: 12rpx 24rpx;
			background-color: rgba(255, 255, 255, 0.78);
			border-radius: 244rpx;
			font-size: 24rpx;
			color: #666;
			transition: all 0.3s;

			&.active {
				background-color: #F7821B;
				color: #fff;
			}
		}
	}

	.result-list {
		padding: 0 18rpx;

		.result-card {
			background-color: #fff;
			padding: 28rpx 24rpx;
			margin-bottom: 18rpx;
			border-radius: 8rpx;

			.company-info {
				display: flex;
				align-items: flex-start;
				margin-bottom: 24rpx;

				.company-logo {
					width: 142rpx;
					height: 146rpx;
					margin-right: 24rpx;
					border-radius: 8rpx;
				}

				.company-details {
					flex: 1;

					.company-name {
						display: block;
						font-family: 'PingFangSC-Semibold', 'PingFang SC', sans-serif;
						font-weight: 650;
						font-size: 32rpx;
						color: #333;
						margin-bottom: 16rpx;
					}

					.route-info {
						display: flex;
						align-items: center;
						margin-bottom: 16rpx;

						.location {
							font-size: 28rpx;
							color: #666;
						}

						.arrow-icon {
							width: 58rpx;
							height: 26rpx;
							margin: 0 16rpx;
						}
					}

					.company-stats {
						display: block;
						font-size: 24rpx;
						color: #666;
					}
				}

				.card-actions {
					.favorite-icon {
						width: 58rpx;
						height: 58rpx;
					}
				}
			}

			.card-footer {
				display: flex;
				align-items: center;
				justify-content: space-between;

				.route-text {
					flex: 1;
					display: flex;
					flex-direction: column;
					gap: 12rpx;

					.route-location {
						display: flex;
						align-items: flex-start;

						.route-label {
							font-size: 24rpx;
							color: #999;
							white-space: nowrap;
						}

						.route-value {
							flex: 1;
							font-size: 26rpx;
							color: #333;
							line-height: 1.4;
						}
					}
				}

				.order-btn {
					width: 160rpx;
					height: 64rpx;
					background-color: #F7821B;
					border-radius: 18rpx;
					color: #fff;
					font-size: 32rpx;
					font-weight: 400;
					border: none;
					display: flex;
					align-items: center;
					justify-content: center;
					margin-left: 24rpx;
					flex-shrink: 0;
				}
			}
		}
	}

	.empty-state {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		padding: 120rpx 0;

		.empty-img {
			width: 200rpx;
			height: 200rpx;
			margin-bottom: 32rpx;
		}

		.empty-text {
			font-size: 28rpx;
			color: #999;
		}
	}
</style>