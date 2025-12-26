<template>
	<view class="recharge-page">
		<view style="padding: 50rpx; text-align: center;">
			<text style="font-size: 40rpx; font-weight: bold; color: #333;">充值页面</text>
		</view>
		<view class="input-container" style="margin: 30rpx; padding: 20rpx; background: #fff;">
			<text>充值金额：</text>
			<input type="number" placeholder="请输入金额" style="border-bottom: 1px solid #ddd; height: 80rpx;" />
		</view>
		<button type="primary" style="margin: 30rpx;">确认充值</button>
	</view>
</template>

<script>
	export default {
		data() {
			return {}
		},
		onLoad() {
			console.log('Recharge Page Loaded');
		}
	}
</script>

<style>
	page { background-color: #f5f5f5; }
	.recharge-page { width: 100%; min-height: 100vh; overflow: hidden; }
</style>
