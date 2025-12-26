<template>
	<view class="container">
		<text class="title">详情页</text>
		<text class="desc">ID: {{ id }}</text>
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
	.container { display: flex; flex-direction: column; align-items: center; padding-top: 100rpx; }
	.title { font-size: 36rpx; font-weight: bold; margin-bottom: 20rpx; }
	.desc { color: #666; }
</style>
