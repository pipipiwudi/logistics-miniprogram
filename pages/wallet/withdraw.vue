<template>
	<view class="page">
		<view class="input-box">
			<text class="label">提现金额</text>
			<input type="number" placeholder="请输入提现金额" />
		</view>
		<button class="btn-primary">确认提现</button>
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
	.page { padding: 30rpx; }
	.input-box { margin-bottom: 40rpx; border-bottom: 1rpx solid #eee; padding: 20rpx 0; }
	.label { font-size: 28rpx; color: #333; margin-bottom: 10rpx; display: block; }
	.btn-primary { background-color: #ff6b00; color: #fff; border-radius: 40rpx; }
</style>
