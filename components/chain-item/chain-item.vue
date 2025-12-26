<template>
	<view class="chain-item">
		<!-- User Info -->
		<view class="user-info">
			<image class="avatar" :src="item.avatar || '/static/images/default-avatar.png'" mode="aspectFill"></image>
			<view class="info-content">
				<view class="name-row">
					<text class="name">{{ item.nickname }}</text>
					<text class="tag" v-if="item.tag">{{ item.tag }}</text>
				</view>
				<text class="time">{{ item.createTime }}</text>
			</view>
		</view>

		<!-- Content -->
		<view class="content-text">
			<text>{{ item.content }}</text>
		</view>

		<!-- Images Grid -->
		<view class="image-grid" v-if="item.images && item.images.length > 0">
			<view 
				class="image-item" 
				v-for="(img, index) in item.images" 
				:key="index"
				:class="gridClass(item.images.length)"
				@click="previewImage(index)"
			>
				<image :src="img" mode="aspectFill" class="img"></image>
			</view>
		</view>

		<!-- Footer -->
		<view class="footer">
			<view class="action-item">
				<uni-icons type="eye" size="16" color="#999"></uni-icons>
				<text class="count">{{ item.views }}</text>
			</view>
			<view class="right-actions">
				<view class="action-item">
					<uni-icons type="chat" size="16" color="#999"></uni-icons>
					<text class="count">{{ item.comments }}</text>
				</view>
				<view class="action-item">
					<uni-icons type="hand-up" size="16" color="#999"></uni-icons>
					<text class="count">{{ item.likes }}</text>
				</view>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		name: 'chain-item',
		props: {
			item: {
				type: Object,
				default: () => ({})
			}
		},
		methods: {
			gridClass(length) {
				if (length === 1) return 'grid-1';
				if (length === 2 || length === 4) return 'grid-2';
				return 'grid-3';
			},
			previewImage(index) {
				uni.previewImage({
					urls: this.item.images,
					current: index
				});
			}
		}
	}
</script>

<style lang="scss" scoped>
	.chain-item {
		background-color: #ffffff;
		padding: 30rpx;
		margin-bottom: 20rpx;

		.user-info {
			display: flex;
			align-items: center;
			margin-bottom: 20rpx;

			.avatar {
				width: 80rpx;
				height: 80rpx;
				border-radius: 50%;
				margin-right: 20rpx;
				background-color: #eee;
			}

			.info-content {
				flex: 1;

				.name-row {
					display: flex;
					align-items: center;
					margin-bottom: 6rpx;

					.name {
						font-size: 30rpx;
						font-weight: bold;
						color: #333;
						margin-right: 12rpx;
					}

					.tag {
						font-size: 20rpx;
						color: #ff6b00;
						border: 1rpx solid #ff6b00;
						padding: 0 8rpx;
						border-radius: 4rpx;
					}
				}

				.time {
					font-size: 24rpx;
					color: #999;
				}
			}
		}

		.content-text {
			font-size: 28rpx;
			color: #333;
			line-height: 1.6;
			margin-bottom: 20rpx;
		}

		.image-grid {
			display: flex;
			flex-wrap: wrap;
			margin-bottom: 20rpx;

			.image-item {
				margin-right: 10rpx;
				margin-bottom: 10rpx;
				border-radius: 8rpx;
				overflow: hidden;
				position: relative;

				.img {
					width: 100%;
					height: 100%;
				}

				&.grid-1 {
					width: 400rpx;
					height: 400rpx;
				}

				&.grid-2 {
					width: 220rpx;
					height: 220rpx;
				}

				&.grid-3 {
					width: 220rpx;
					height: 220rpx;
				}
			}
		}

		.footer {
			display: flex;
			justify-content: space-between;
			align-items: center;
			padding-top: 20rpx;
			border-top: 1rpx solid #f9f9f9;

			.action-item {
				display: flex;
				align-items: center;
				margin-left: 30rpx;

				&:first-child {
					margin-left: 0;
				}

				.count {
					font-size: 24rpx;
					color: #999;
					margin-left: 8rpx;
				}
			}
			
			.right-actions {
				display: flex;
			}
		}
	}
</style>
