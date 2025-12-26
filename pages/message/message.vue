<template>
	<view class="message-page">
		<!-- Custom Header -->
		<view class="custom-header">
			<view class="tab-control">
				<view 
					class="tab-item" 
					:class="{ active: currentTab === 0 }"
					@click="currentTab = 0"
				>
					<text>消息通知</text>
					<view class="indicator" v-if="currentTab === 0"></view>
				</view>
				<view 
					class="tab-item" 
					:class="{ active: currentTab === 1 }"
					@click="currentTab = 1"
				>
					<text>新闻资讯</text>
					<view class="indicator" v-if="currentTab === 1"></view>
				</view>
			</view>
		</view>

		<!-- Actions Bar -->
		<view class="action-bar" v-if="currentTab === 0">
			<view class="clear-btn" @click="clearUnread">
				<uni-icons type="trash" size="16" color="#666"></uni-icons>
				<text>清除未读</text>
			</view>
		</view>

		<!-- Message List -->
		<scroll-view scroll-y class="message-list">
			<block v-if="currentTab === 0">
				<view 
					class="message-card" 
					v-for="(item, index) in messages" 
					:key="index"
					@click="viewDetail(item)"
				>
					<view class="card-header">
						<view class="title-row">
							<image src="/static/images/icon_bell.svg" mode="aspectFit" class="icon" v-if="!item.icon"></image>
							<text class="title">{{ item.title }}</text>
							<view class="badge" v-if="item.unread"></view>
						</view>
						<text class="time">{{ item.time }}</text>
					</view>
					<view class="card-body">
						<text class="content">{{ item.content }}</text>
					</view>
					<view class="card-footer">
						<text>查看详情</text>
						<uni-icons type="right" size="14" color="#999"></uni-icons>
					</view>
				</view>
			</block>
			
			<block v-else>
				<view class="empty-state">
					<text>暂无新闻资讯</text>
				</view>
			</block>
		</scroll-view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				currentTab: 0,
				messages: [
					{
						id: 1,
						title: '订单被认领',
						time: '06-13 10:49:58',
						content: '尊敬的货主：您的订单256420012被承运了，请知悉！请及时联系接单承运商。',
						unread: true
					},
					{
						id: 2,
						title: '留言通知',
						time: '06-12 14:20:00',
						content: '尊敬的用户：您发布的内容被留言/评论，请知悉！',
						unread: false
					},
					{
						id: 3,
						title: '有客官光临',
						time: '06-10 09:30:15',
						content: '有客官光临您的镖局！',
						unread: false
					}
				]
			}
		},
		methods: {
			clearUnread() {
				this.messages.forEach(msg => msg.unread = false);
				uni.showToast({ title: '已清除未读', icon: 'none' });
			},
			viewDetail(item) {
				uni.navigateTo({
					url: `/pages/message/detail?id=${item.id}`
				});
			}
		}
	}
</script>

<style lang="scss">
	page {
		height: 100%;
		background-color: #f5f5f5;
	}

	.message-page {
		height: 100%;
		display: flex;
		flex-direction: column;
	}

	.custom-header {
		background-color: #fff;
		padding: 20rpx 0;
		display: flex;
		justify-content: center;
		border-bottom: 1rpx solid #eee;

		.tab-control {
			display: flex;
			
			.tab-item {
				margin: 0 40rpx;
				font-size: 32rpx;
				color: #666;
				position: relative;
				padding-bottom: 10rpx;
				
				&.active {
					color: #333;
					font-weight: bold;
					font-size: 34rpx;
				}
				
				.indicator {
					position: absolute;
					bottom: 0;
					left: 50%;
					transform: translateX(-50%);
					width: 40rpx;
					height: 6rpx;
					background-color: #ff6b00;
					border-radius: 4rpx;
				}
			}
		}
	}

	.action-bar {
		padding: 20rpx 30rpx;
		display: flex;
		justify-content: flex-start;
		
		.clear-btn {
			display: flex;
			align-items: center;
			background-color: #fff;
			padding: 10rpx 20rpx;
			border-radius: 30rpx;
			box-shadow: 0 2rpx 8rpx rgba(0,0,0,0.05);
			
			text {
				font-size: 24rpx;
				color: #666;
				margin-left: 8rpx;
			}
		}
	}

	.message-list {
		flex: 1;
		height: 0;
		padding: 0 30rpx;
		
		.message-card {
			background-color: #fff;
			border-radius: 16rpx;
			padding: 30rpx;
			margin-bottom: 20rpx;
			box-shadow: 0 2rpx 10rpx rgba(0,0,0,0.03);
			
			.card-header {
				display: flex;
				justify-content: space-between;
				align-items: center;
				margin-bottom: 20rpx;
				
				.title-row {
					display: flex;
					align-items: center;
					
					.icon {
						width: 40rpx;
						height: 40rpx;
						margin-right: 16rpx;
						background-color: #ffeadb; // Placeholder color
						border-radius: 50%;
					}
					
					.title {
						font-size: 30rpx;
						font-weight: bold;
						color: #333;
					}
					
					.badge {
						width: 16rpx;
						height: 16rpx;
						background-color: #ff4d4f;
						border-radius: 50%;
						margin-left: 10rpx;
					}
				}
				
				.time {
					font-size: 24rpx;
					color: #999;
				}
			}
			
			.card-body {
				margin-bottom: 24rpx;
				
				.content {
					font-size: 28rpx;
					color: #666;
					line-height: 1.5;
				}
			}
			
			.card-footer {
				display: flex;
				justify-content: space-between;
				align-items: center;
				border-top: 1rpx solid #f9f9f9;
				padding-top: 20rpx;
				
				text {
					font-size: 26rpx;
					color: #666;
				}
			}
		}
		
		.empty-state {
			display: flex;
			justify-content: center;
			padding-top: 100rpx;
			
			text {
				color: #999;
				font-size: 28rpx;
			}
		}
	}
</style>
