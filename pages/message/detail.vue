<template>
	<view class="container">
		<text class="title">消息详情</text>
		<view class="content">
			<text>这是消息 ID: {{ id }} 的详细内容。</text>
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
	.container { padding: 40rpx; }
	.title { font-size: 36rpx; font-weight: bold; margin-bottom: 30rpx; display: block; }
	.content { font-size: 30rpx; color: #666; line-height: 1.6; }
</style>
