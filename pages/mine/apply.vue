<template>
	<view class="page">
		<view class="card">
			<uni-icons type="person-filled" size="40" color="#4facfe"></uni-icons>
			<text class="title">司机入驻</text>
			<button class="btn">立即申请</button>
		</view>
		<view class="card">
			<uni-icons type="shop-filled" size="40" color="#ff9c00"></uni-icons>
			<text class="title">货主企业入驻</text>
			<button class="btn">立即申请</button>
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
	.page { padding: 30rpx; background-color: #f7f7f7; min-height: 100vh; }
	.card { background-color: #fff; padding: 40rpx; border-radius: 20rpx; margin-bottom: 30rpx; display: flex; flex-direction: column; align-items: center; }
	.title { font-size: 32rpx; font-weight: bold; margin: 20rpx 0; }
	.btn { background-color: #007aff; color: #fff; font-size: 28rpx; border-radius: 30rpx; padding: 0 40rpx; }
</style>
