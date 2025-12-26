<template>
	<view class="page">
		<view class="tab-bar">
			<text class="active">进行中</text>
			<text>已完成</text>
		</view>
		<view class="list">
			<view class="empty">暂无发布记录</view>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {}
		}
	}
</script>

<style>
	.page { background-color: #f7f7f7; min-height: 100vh; }
	.tab-bar { background-color: #fff; display: flex; justify-content: space-around; padding: 20rpx 0; font-size: 30rpx; border-bottom: 1rpx solid #eee; }
	.active { color: #007aff; font-weight: bold; border-bottom: 4rpx solid #007aff; padding-bottom: 10rpx; }
	.empty { text-align: center; padding-top: 100rpx; color: #999; }
</style>
