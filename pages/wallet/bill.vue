<template>
	<view class="page">
		<view class="list">
			<view class="item" v-for="i in 5" :key="i">
				<view class="row">
					<text class="title">余额充值</text>
					<text class="amount">+100.00</text>
				</view>
				<text class="time">2023-06-13 12:00:00</text>
			</view>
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
	.page { padding: 0 30rpx; }
	.item { padding: 30rpx 0; border-bottom: 1rpx solid #eee; }
	.row { display: flex; justify-content: space-between; margin-bottom: 10rpx; }
	.title { font-size: 30rpx; color: #333; }
	.amount { font-size: 30rpx; color: #ff6b00; font-weight: bold; }
	.time { font-size: 24rpx; color: #999; }
</style>
