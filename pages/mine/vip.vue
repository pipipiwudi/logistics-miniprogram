<template>
	<view class="page">
		<view class="vip-card">
			<text class="title">尊贵会员</text>
			<text class="desc">享受更多专属权益</text>
		</view>
		<view class="privilege-list">
			<view class="item" v-for="i in 4" :key="i">
				<uni-icons type="star-filled" size="24" color="#d4a047"></uni-icons>
				<text>专属权益 {{i}}</text>
			</view>
		</view>
		<button class="buy-btn">立即开通 ¥99/年</button>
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
	.vip-card { background: linear-gradient(135deg, #333, #000); color: #dba858; padding: 60rpx; border-radius: 20rpx; margin-bottom: 40rpx; }
	.title { font-size: 40rpx; font-weight: bold; display: block; margin-bottom: 10rpx; }
	.privilege-list { display: flex; flex-wrap: wrap; margin-bottom: 60rpx; }
	.item { width: 50%; display: flex; align-items: center; margin-bottom: 30rpx; color: #666; font-size: 28rpx; }
	.buy-btn { background: linear-gradient(90deg, #dba858, #b58334); color: #fff; border-radius: 50rpx; }
</style>
