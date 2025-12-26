<template>
	<view class="container">
		<!-- Header -->
		<view class="header">
			<text class="header-title">地址管理</text>
			<text class="header-subtitle">管理您的常用地址</text>
		</view>

		<!-- Address List -->
		<view class="address-list">
			<view
				class="address-item"
				v-for="(item, index) in addressList"
				:key="index"
				@click="selectAddress(item)"
			>
				<view class="address-info">
					<text class="contact-name">{{ item.name }}</text>
					<text class="contact-phone">{{ item.phone }}</text>
				</view>
				<text class="address-detail">{{ item.city }} - {{ item.address }}</text>
				<view class="address-tags">
					<text class="tag" v-if="item.type === 'start'">出发地</text>
					<text class="tag" v-if="item.type === 'end'">目的地</text>
					<text class="tag" v-if="item.isDefault">默认</text>
				</view>
			</view>

			<!-- Empty State -->
			<view class="empty-state" v-if="addressList.length === 0">
				<text class="icon-placeholder">📍</text>
				<text class="empty-text">暂无地址，请添加常用地址</text>
			</view>
		</view>

		<!-- Add Button -->
		<view class="add-section">
			<button class="add-btn" @click="addAddress">
				<text>+ 添加新地址</text>
			</button>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				// 页面来源：'publish' 表示从发布货源页面进入，需要选择地址
				fromPage: '',
				selectType: '', // 'start' 或 'end'
				// 模拟地址簿数据
				addressList: [
					{
						name: '张三',
						phone: '13800138000',
						city: '杭州市',
						address: '西湖区文三路188号',
						type: 'start',
						isDefault: true
					},
					{
						name: '李四',
						phone: '13900139000',
						city: '上海市',
						address: '浦东新区陆家嘴金融区',
						type: 'end',
						isDefault: false
					},
					{
						name: '王五',
						phone: '13700137000',
						city: '北京市',
						address: '朝阳区建国路88号',
						type: 'both',
						isDefault: false
					}
				]
			}
		},
		onLoad(options) {
			// 接收页面参数
			if (options.from) {
				this.fromPage = options.from;
			}
			if (options.type) {
				this.selectType = options.type;
			}
		},
		methods: {
			selectAddress(item) {
				// 如果是从发布货源页面进入，返回选中的地址
				if (this.fromPage === 'publish') {
					const pages = getCurrentPages();
					if (pages.length > 1) {
						const prevPage = pages[pages.length - 2];
						// 调用前一个页面的方法
						if (prevPage.$vm && prevPage.$vm.setAddress) {
							prevPage.$vm.setAddress(this.selectType, item);
						}
						uni.navigateBack();
					}
				} else {
					// 普通查看地址详情
					uni.showToast({ title: '查看地址详情', icon: 'none' });
				}
			},
			addAddress() {
				uni.showModal({
					title: '添加新地址',
					content: '是否添加模拟地址？',
					confirmText: '添加',
					success: (res) => {
						if (res.confirm) {
							const newAddress = {
								name: '新联系人',
								phone: '13600000000',
								city: '请选择城市',
								address: '请输入详细地址',
								type: 'both',
								isDefault: false
							};
							this.addressList.push(newAddress);
							uni.showToast({ title: '添加成功', icon: 'success' });
						}
					}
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
		padding-bottom: 120rpx;
	}

	/* Header */
	.header {
		background-color: #fff;
		padding: 44rpx 32rpx 20rpx;
		border-bottom: 1rpx solid #F0F0F0;

		.header-title {
			font-size: 36rpx;
			font-weight: bold;
			color: #333;
			margin-bottom: 8rpx;
			display: block;
		}

		.header-subtitle {
			font-size: 26rpx;
			color: #666;
		}
	}

	/* Address List */
	.address-list {
		margin: 20rpx 24rpx;
	}

	.address-item {
		background-color: #fff;
		border-radius: 16rpx;
		padding: 28rpx;
		margin-bottom: 16rpx;
		box-shadow: 0 2rpx 8rpx rgba(0, 0, 0, 0.04);

		&:active {
			background-color: #FAFAFA;
		}

		.address-info {
			display: flex;
			align-items: center;
			margin-bottom: 12rpx;

			.contact-name {
				font-size: 32rpx;
				font-weight: bold;
				color: #333;
				margin-right: 20rpx;
			}

			.contact-phone {
				font-size: 28rpx;
				color: #666;
			}
		}

		.address-detail {
			font-size: 28rpx;
			color: #666;
			margin-bottom: 12rpx;
			line-height: 1.5;
		}

		.address-tags {
			display: flex;
			gap: 8rpx;

			.tag {
				font-size: 22rpx;
				padding: 6rpx 12rpx;
				border-radius: 8rpx;
				background-color: #F0F0F0;
				color: #666;

				&.default {
					background-color: #FFF3E0;
					color: #F7821B;
				}
			}
		}
	}

	/* Empty State */
	.empty-state {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		padding: 100rpx 20rpx;
		background-color: #fff;
		border-radius: 16rpx;

		.icon-placeholder {
			font-size: 80rpx;
			margin-bottom: 20rpx;
		}

		.empty-text {
			font-size: 28rpx;
			color: #999;
		}
	}

	/* Add Section */
	.add-section {
		position: fixed;
		bottom: 0;
		left: 0;
		right: 0;
		padding: 20rpx 24rpx 40rpx;
		background-color: #F2F2F2;

		.add-btn {
			height: 88rpx;
			line-height: 88rpx;
			background: #F7821B;
			border-radius: 44rpx;
			color: #fff;
			font-size: 34rpx;
			font-weight: 500;
			box-shadow: 0 4rpx 16rpx rgba(247, 130, 27, 0.3);
		}
	}
</style>

