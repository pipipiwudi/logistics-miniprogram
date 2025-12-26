<template>
	<view class="page">
		<view class="empty-state">
			<!-- <uni-icons type="info" size="50" color="#ccc"></uni-icons> -->
			<text class="icon-placeholder">ℹ️</text>
			<text class="text">功能开发中...</text>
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
	.page { display: flex; justify-content: center; align-items: center; height: 100vh; background-color: #f7f7f7; }
	.empty-state { display: flex; flex-direction: column; align-items: center; }
	.text { margin-top: 20rpx; color: #999; font-size: 28rpx; }
</style>
