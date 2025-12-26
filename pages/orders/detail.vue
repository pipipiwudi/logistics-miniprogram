<template>
	<view class="container">
		<view class="status-card">
			<text class="status-text">待接单</text>
			<text class="status-desc">等待司机接单中...</text>
		</view>
		<view class="info-card">
			<view class="row">
				<text class="label">运单号</text>
				<text class="value">{{ id }}</text>
			</view>
			<view class="row">
				<text class="label">货物名称</text>
				<text class="value">电子配件</text>
			</view>
			<view class="row">
				<text class="label">发货地址</text>
				<text class="value">杭州市滨江区</text>
			</view>
			<view class="row">
				<text class="label">收货地址</text>
				<text class="value">上海市浦东新区</text>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				id: ''
			}
		},
		onLoad(options) {
			this.id = options.id || 'Unknown';
		}
	}
</script>

<style>
	.container { padding: 30rpx; background-color: #f5f5f5; min-height: 100vh; }
	.status-card { background-color: #ff6b00; color: #fff; padding: 40rpx; border-radius: 16rpx; margin-bottom: 30rpx; }
	.status-text { font-size: 36rpx; font-weight: bold; display: block; margin-bottom: 10rpx; }
	.info-card { background-color: #fff; padding: 30rpx; border-radius: 16rpx; }
	.row { display: flex; justify-content: space-between; margin-bottom: 20rpx; }
	.label { color: #666; }
	.value { color: #333; font-weight: bold; }
</style>
