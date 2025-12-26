<template>
	<view class="container">
		<!-- 搜索栏 -->
		<view class="search-bar">
			<view class="search-input">
				<uni-icons type="search" size="18" color="#999"></uni-icons>
				<input
					type="text"
					placeholder="搜索承运商名称"
					placeholder-class="placeholder"
					v-model="searchKeyword"
					@input="onSearch"
				/>
			</view>
		</view>

		<!-- 承运商列表 -->
		<view class="carrier-list">
			<view
				class="carrier-item"
				v-for="(item, index) in filteredCarriers"
				:key="item.id"
				@click="selectCarrier(item)"
			>
				<!-- Logo区域 -->
				<view class="logo-area">
					<image
						v-if="item.logo"
						:src="item.logo"
						class="carrier-logo"
						mode="aspectFit"
					></image>
					<view v-else class="logo-placeholder" :style="{ backgroundColor: item.bgColor }">
						<uni-icons :type="item.icon" size="24" color="#fff"></uni-icons>
					</view>
				</view>

				<!-- 信息区域 -->
				<view class="carrier-info">
					<view class="carrier-header">
						<text class="carrier-name">{{ item.name }}</text>
						<view class="carrier-tag" v-if="item.tag">{{ item.tag }}</view>
					</view>
					<view class="carrier-stats">
						<view class="stat-item">
							<text class="stat-label">评分</text>
							<text class="stat-value">{{ item.rating }}</text>
						</view>
						<view class="stat-item">
							<text class="stat-label">运力</text>
							<text class="stat-value">{{ item.capacity }}</text>
						</view>
						<view class="stat-item">
							<text class="stat-label">响应</text>
							<text class="stat-value">{{ item.responseTime }}</text>
						</view>
					</view>
					<view class="carrier-route">
						<uni-icons type="location-filled" size="14" color="#F7821B"></uni-icons>
						<text>{{ item.route }}</text>
					</view>
				</view>

				<!-- 选择指示器 -->
				<view class="select-indicator" :class="{ selected: selectedCarrier?.id === item.id }">
					<view class="radio"></view>
				</view>
			</view>

			<!-- 空状态 -->
			<view v-if="filteredCarriers.length === 0" class="empty-state">
				<image src="/static/home/icon_box.png" class="empty-icon" mode="aspectFit"></image>
				<text class="empty-text">未找到匹配的承运商</text>
			</view>
		</view>

		<!-- 底部操作栏 -->
		<view class="bottom-bar" v-if="selectedCarrier">
			<view class="selected-info">
				<text>已选择: </text>
				<text class="selected-name">{{ selectedCarrier.name }}</text>
			</view>
			<button class="confirm-btn" @click="confirmSelection">确认选择</button>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				searchKeyword: '',
				selectedCarrier: null,
				// 模拟承运商数据
				carrierList: [
					{
						id: 1,
						name: '聚盟共建',
						logo: '/static/home/logo_jumeng.png',
						tag: '安徽专线',
						rating: '4.8',
						capacity: '500T/天',
						responseTime: '30分钟',
						route: '安徽合肥 - 江苏南京',
						bgColor: '#2C3E50',
						icon: 'paperplane-filled'
					},
					{
						id: 2,
						name: '共生物流平台',
						tag: '全国网络',
						rating: '4.6',
						capacity: '800T/天',
						responseTime: '20分钟',
						route: '长三角区域直达',
						bgColor: '#16a085',
						icon: 'shop-filled'
					},
					{
						id: 3,
						name: '信实物流',
						tag: '优质服务',
						rating: '4.9',
						capacity: '600T/天',
						responseTime: '15分钟',
						route: '浙江 - 上海 - 江苏',
						bgColor: '#e74c3c',
						icon: 'star-filled'
					},
					{
						id: 4,
						name: '顺丰速运',
						tag: '品牌保障',
						rating: '4.7',
						capacity: '1000T/天',
						responseTime: '10分钟',
						route: '全国覆盖',
						bgColor: '#27ae60',
						icon: 'checkbox-filled'
					},
					{
						id: 5,
						name: '德邦物流',
						tag: '大件专家',
						rating: '4.5',
						capacity: '700T/天',
						responseTime: '25分钟',
						route: '全国主要城市',
						bgColor: '#2980b9',
						icon: 'cart-filled'
					},
					{
						id: 6,
						name: '安能物流',
						tag: '快运专线',
						rating: '4.4',
						capacity: '550T/天',
						responseTime: '35分钟',
						route: '华东 - 华南',
						bgColor: '#8e44ad',
						icon: 'flag-filled'
					}
				]
			}
		},
		computed: {
			filteredCarriers() {
				if (!this.searchKeyword) {
					return this.carrierList;
				}
				const keyword = this.searchKeyword.toLowerCase();
				return this.carrierList.filter(item =>
					item.name.toLowerCase().includes(keyword) ||
					item.route.toLowerCase().includes(keyword) ||
					(item.tag && item.tag.toLowerCase().includes(keyword))
				);
			}
		},
		onLoad(options) {
			// 如果已有选中的承运商，回显
			if (options.selectedId) {
				const selected = this.carrierList.find(item => item.id == options.selectedId);
				if (selected) {
					this.selectedCarrier = selected;
				}
			}
		},
		methods: {
			onSearch() {
				// 搜索逻辑在computed中已处理
			},
			selectCarrier(item) {
				if (this.selectedCarrier?.id === item.id) {
					// 取消选择
					this.selectedCarrier = null;
				} else {
					// 选择新承运商
					this.selectedCarrier = item;
				}
			},
			confirmSelection() {
				if (!this.selectedCarrier) {
					uni.showToast({
						title: '请选择承运商',
						icon: 'none'
					});
					return;
				}

				// 返回选择结果到上一页
				const pages = getCurrentPages();
				if (pages.length > 1) {
					const prevPage = pages[pages.length - 2];
					if (prevPage.$vm && typeof prevPage.$vm.setCarrier === 'function') {
						prevPage.$vm.setCarrier(this.selectedCarrier);
					}
					uni.navigateBack();
				} else {
					// 如果没有上一页，直接返回数据
					uni.redirectTo({
						url: '/pages/publish/publish?carrier=' + JSON.stringify(this.selectedCarrier)
					});
				}
			}
		}
	}
</script>

<style lang="scss">
	page {
		background-color: #F2F2F2;
	}

	.container {
		padding-bottom: 120rpx; /* 为底部栏留空间 */
	}

	/* 搜索栏 */
	.search-bar {
		background-color: #fff;
		padding: 20rpx 24rpx;
		margin-bottom: 20rpx;
		position: sticky;
		top: 0;
		z-index: 10;

		.search-input {
			display: flex;
			align-items: center;
			background-color: #F5F5F5;
			border-radius: 24rpx;
			padding: 16rpx 24rpx;
			gap: 12rpx;

			input {
				flex: 1;
				font-size: 28rpx;
				color: #333;
			}

			.placeholder {
				color: #999;
			}
		}
	}

	/* 承运商列表 */
	.carrier-list {
		padding: 0 24rpx;
	}

	.carrier-item {
		background-color: #fff;
		border-radius: 16rpx;
		padding: 24rpx;
		margin-bottom: 16rpx;
		display: flex;
		align-items: center;
		gap: 20rpx;
		border: 2rpx solid transparent;
		transition: all 0.3s;

		&:active {
			transform: scale(0.98);
		}

		&.selected {
			border-color: #F7821B;
			background-color: #FFF3E0;
		}
	}

	/* Logo区域 */
	.logo-area {
		flex-shrink: 0;

		.carrier-logo {
			width: 80rpx;
			height: 80rpx;
			border-radius: 8rpx;
			background-color: #f5f5f5;
		}

		.logo-placeholder {
			width: 80rpx;
			height: 80rpx;
			border-radius: 8rpx;
			display: flex;
			align-items: center;
			justify-content: center;
		}
	}

	/* 信息区域 */
	.carrier-info {
		flex: 1;
		min-width: 0; /* 防止文字溢出 */
	}

	.carrier-header {
		display: flex;
		align-items: center;
		justify-content: space-between;
		margin-bottom: 8rpx;

		.carrier-name {
			font-size: 32rpx;
			font-weight: bold;
			color: #333;
			flex: 1;
			white-space: nowrap;
			overflow: hidden;
			text-overflow: ellipsis;
		}

		.carrier-tag {
			background-color: #F7821B;
			color: #fff;
			font-size: 20rpx;
			padding: 4rpx 12rpx;
			border-radius: 8rpx;
			margin-left: 12rpx;
			white-space: nowrap;
		}
	}

	.carrier-stats {
		display: flex;
		gap: 20rpx;
		margin-bottom: 8rpx;

		.stat-item {
			display: flex;
			align-items: center;
			gap: 4rpx;

			.stat-label {
				font-size: 22rpx;
				color: #999;
			}

			.stat-value {
				font-size: 22rpx;
				color: #333;
				font-weight: 500;
			}
		}
	}

	.carrier-route {
		display: flex;
		align-items: center;
		gap: 6rpx;
		font-size: 24rpx;
		color: #666;
		white-space: nowrap;
		overflow: hidden;
		text-overflow: ellipsis;

		text {
			flex: 1;
			white-space: nowrap;
			overflow: hidden;
			text-overflow: ellipsis;
		}
	}

	/* 选择指示器 */
	.select-indicator {
		width: 40rpx;
		height: 40rpx;
		display: flex;
		align-items: center;
		justify-content: center;

		.radio {
			width: 36rpx;
			height: 36rpx;
			border: 2rpx solid #E0E0E0;
			border-radius: 50%;
			background-color: #fff;
			transition: all 0.3s;
		}

		&.selected {
			.radio {
				border-color: #F7821B;
				background-color: #F7821B;
				position: relative;

				&::after {
					content: '';
					position: absolute;
					width: 12rpx;
					height: 12rpx;
					background-color: #fff;
					border-radius: 50%;
				}
			}
		}
	}

	/* 空状态 */
	.empty-state {
		text-align: center;
		padding: 80rpx 20rpx;

		.empty-icon {
			width: 120rpx;
			height: 120rpx;
			margin-bottom: 20rpx;
			opacity: 0.3;
		}

		.empty-text {
			font-size: 28rpx;
			color: #999;
		}
	}

	/* 底部操作栏 */
	.bottom-bar {
		position: fixed;
		bottom: 0;
		left: 0;
		right: 0;
		background-color: #fff;
		padding: 20rpx 24rpx;
		box-shadow: 0 -4rpx 20rpx rgba(0, 0, 0, 0.05);
		display: flex;
		align-items: center;
		justify-content: space-between;
		z-index: 100;

		.selected-info {
			font-size: 28rpx;
			color: #666;

			.selected-name {
				color: #F7821B;
				font-weight: bold;
				margin-left: 8rpx;
			}
		}

		.confirm-btn {
			background-color: #F7821B;
			color: #fff;
			font-size: 30rpx;
			font-weight: 500;
			border-radius: 44rpx;
			padding: 16rpx 40rpx;
			line-height: 1;
			height: auto;
			border: none;

			&:active {
				opacity: 0.8;
			}
		}
	}
</style>
