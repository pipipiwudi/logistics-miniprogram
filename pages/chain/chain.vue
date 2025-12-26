<template>
	<view class="chain-page">
		<!-- Custom Navigation / Header -->
		<view class="custom-header">
			<view class="location-bar">
				<image src="/static/images/icon_location.png" mode="aspectFit" class="loc-icon"></image>
				<text class="city-name">萧山区</text>
				<uni-icons type="bottom" size="12" color="#333"></uni-icons>
			</view>
			<view class="page-title">物流链</view>
			<view class="placeholder"><!-- Balance layout --></view>
		</view>

		<scroll-view scroll-y class="page-scroll" @scrolltolower="loadMore" refresher-enabled @refresherrefresh="onRefresh" :refresher-triggered="triggered">
			<!-- Banner Carousel -->
			<view class="banner-box">
				<swiper class="swiper" circular :indicator-dots="true" :autoplay="true" :interval="3000" :duration="500" indicator-active-color="#ff6b00">
					<swiper-item v-for="(item, index) in banners" :key="index">
						<image :src="item" mode="aspectFill" class="banner-img" @click="goDetail('banner', index)"></image>
					</swiper-item>
				</swiper>
			</view>

			<!-- Feature Services -->
			<view class="feature-section">
				<view class="feature-card" @click="goDetail('service', 'convenience')">
					<view class="text-info">
						<text class="title">便民服务</text>
						<text class="desc">全链条共享平台</text>
					</view>
					<image src="/static/images/service_convenience.png" mode="aspectFit" class="icon"></image>
				</view>
				<view class="feature-card" @click="goDetail('service', 'support')">
					<view class="text-info">
						<text class="title">物流配套</text>
						<text class="desc">一站式物流服务</text>
					</view>
					<image src="/static/images/service_support.png" mode="aspectFit" class="icon"></image>
				</view>
			</view>

			<!-- Category Tabs (Sticky) -->
			<view class="sticky-tabs">
				<scroll-view scroll-x class="tabs-scroll" :show-scrollbar="false">
					<view class="tabs-wrapper">
						<view 
							v-for="(cat, index) in categories" 
							:key="index"
							class="tab-item"
							:class="{ active: curCategory === cat.value }"
							@click="changeCategory(cat.value)"
						>
							<text>{{ cat.name }}</text>
						</view>
					</view>
				</scroll-view>
			</view>

			<!-- Feed List -->
			<view class="feed-list">
				<chain-item 
					v-for="(item, index) in feedList" 
					:key="index" 
					:item="item"
					@click.native="goDetail('feed', item.id)"
				></chain-item>
				<view class="loading-more" v-if="loading">加载中...</view>
			</view>
		</scroll-view>
	</view>
</template>

<script>
	import ChainItem from '@/components/chain-item/chain-item.vue';

	export default {
		components: {
			ChainItem
		},
		data() {
			return {
				curCategory: 'all',
				banners: [
					'/static/home/banner1.png',
					'/static/home/banner2.png',
					'/static/home/banner3.png'
				],
				categories: [
					{ name: '全部', value: 'all' },
					{ name: '车等货', value: 'truck_waiting' },
					{ name: '求货', value: 'cargo_seeking' },
					{ name: '招聘', value: 'recruit' },
					{ name: '转租/转让', value: 'transfer' },
					{ name: '其他', value: 'other' }
				],
				triggered: false,
				loading: false,
				feedList: [
					{
						id: 1,
						avatar: '',
						nickname: '张师傅',
						createTime: '1小时前',
						tag: '薄荷',
						content: '9.6米高栏车，随时可走，主要跑江浙沪专线，有货的老板联系！',
						images: [
							'/static/home/banner1.png' // Using banner as placeholder
						],
						views: 999,
						comments: 12,
						likes: 56
					},
					{
						id: 2,
						avatar: '',
						nickname: '李老板',
						createTime: '2小时前',
						tag: '诚信',
						content: '急寻4.2米厢式货车，从杭州发往宁波，货物约2吨，电子产品，需小心轻放。',
						images: [],
						views: 520,
						comments: 5,
						likes: 20
					},
					{
						id: 3,
						avatar: '',
						nickname: '顺通物流',
						createTime: '昨天',
						tag: '公司',
						content: '本公司长期招聘C1司机，待遇优厚，月入过万不是梦！有意者私聊。',
						images: [
							'/static/images/chain/u2512.png',
							'/static/images/chain/u2518.png'
						],
						views: 1200,
						comments: 30,
						likes: 108
					}
				]
			}
		},
		methods: {
			goDetail(type, id) {
				const urlMap = {
					'banner': '/pages/chain/detail?type=banner&id=' + id,
					'service': '/pages/chain/detail?type=service&id=' + id,
					'feed': '/pages/chain/detail?type=feed&id=' + id
				};
				if (urlMap[type]) {
					uni.navigateTo({ url: urlMap[type] });
				}
			},
			changeCategory(val) {
				this.curCategory = val;
				uni.showToast({ title: '切换分类: ' + val, icon: 'none' });
				// Reset list and reload
			},
			onRefresh() {
				this.triggered = true;
				setTimeout(() => {
					this.triggered = false;
					uni.showToast({ title: '刷新成功', icon: 'none' });
				}, 1000);
			},
			loadMore() {
				this.loading = true;
				setTimeout(() => {
					this.loading = false;
				}, 1000);
			}
		}
	}
</script>

<style lang="scss">
	page {
		height: 100%;
		background-color: #f8f8f8;
	}

	.chain-page {
		height: 100%;
		display: flex;
		flex-direction: column;
	}

	.custom-header {
		display: flex;
		align-items: center;
		padding: 20rpx 30rpx;
		background-color: #fff;
		/* box-shadow: 0 2rpx 10rpx rgba(0,0,0,0.05); */

		.location-bar {
			display: flex;
			align-items: center;
			width: 200rpx;

			.loc-icon {
				width: 32rpx;
				height: 32rpx;
				margin-right: 8rpx;
			}
			.city-name {
				font-size: 28rpx;
				font-weight: bold;
				color: #333;
				margin-right: 6rpx;
			}
		}

		.page-title {
			flex: 1;
			text-align: center;
			font-size: 32rpx;
			font-weight: bold;
			color: #333;
		}

		.placeholder {
			width: 200rpx;
		}
	}
	
	.page-scroll {
		flex: 1;
		height: 0;
	}

	.banner-box {
		padding: 20rpx 30rpx 0;
		background-color: #fff;
		
		.swiper {
			height: 280rpx;
			border-radius: 16rpx;
			overflow: hidden;
			transform: translateY(0); // Fix rendering issues on some devices
			
			.banner-img {
				width: 100%;
				height: 100%;
			}
		}
	}

	.feature-section {
		display: flex;
		justify-content: space-between;
		padding: 20rpx 30rpx;
		background-color: #fff;
		margin-bottom: 20rpx;

		.feature-card {
			width: 48%;
			background: linear-gradient(135deg, #fefefe 0%, #f9f9f9 100%);
			border-radius: 16rpx;
			padding: 24rpx;
			display: flex;
			justify-content: space-between;
			align-items: center;
			box-shadow: 0 4rpx 16rpx rgba(0,0,0,0.03);

			.text-info {
				display: flex;
				flex-direction: column;
				
				.title {
					font-size: 30rpx;
					font-weight: bold;
					color: #333;
					margin-bottom: 8rpx;
				}
				.desc {
					font-size: 22rpx;
					color: #999;
				}
			}

			.icon {
				width: 80rpx;
				height: 80rpx;
			}
		}
	}

	.sticky-tabs {
		position: sticky;
		top: 0;
		z-index: 10;
		background-color: #f8f8f8;
		padding: 10rpx 0;
	}

	.tabs-scroll {
		white-space: nowrap;
		width: 100%;
	}

	.tabs-wrapper {
		display: flex;
		padding: 0 30rpx;

		.tab-item {
			padding: 12rpx 30rpx;
			background-color: #fff;
			border-radius: 30rpx;
			margin-right: 20rpx;
			font-size: 26rpx;
			color: #666;
			transition: all 0.3s;
			border: 1rpx solid transparent;

			&.active {
				background-color: #fff5eb;
				color: #ff6b00;
				border-color: #ff6b00;
				font-weight: bold;
			}
		}
	}

	.feed-list {
		padding: 20rpx 0;
		
		.loading-more {
			text-align: center;
			padding: 20rpx;
			color: #999;
			font-size: 24rpx;
		}
	}
</style>
