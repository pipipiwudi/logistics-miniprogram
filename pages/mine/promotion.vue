<template>
	<view class="page">
		<view class="header">
			<text class="title">累计收益 (元)</text>
			<text class="total">999.00</text>
		</view>
		<view class="list-title">收益明细</view>
		<view class="list">
			<view class="item" v-for="i in 3" :key="i">
				<view class="row">
					<text class="title">邀请好友下单返佣</text>
					<text class="amount">+10.00</text>
				</view>
				<text class="time">2023-06-13 14:30:00</text>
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
	.page { background-color: #f7f7f7; min-height: 100vh; }
	.header { background-color: #ff6b00; color: #fff; padding: 60rpx 30rpx; display: flex; flex-direction: column; align-items: center; }
	.title { font-size: 28rpx; margin-bottom: 20rpx; opacity: 0.9; }
	.total { font-size: 60rpx; font-weight: bold; }
	.list-title { padding: 30rpx; font-size: 30rpx; font-weight: bold; background-color: #fff; margin-top: 20rpx; border-bottom: 1rpx solid #eee; }
	.list { background-color: #fff; padding: 0 30rpx; }
	.item { padding: 30rpx 0; border-bottom: 1rpx solid #eee; }
	.row { display: flex; justify-content: space-between; margin-bottom: 10rpx; }
	.amount { color: #ff6b00; font-weight: bold; }
	.time { font-size: 24rpx; color: #999; }
</style>
