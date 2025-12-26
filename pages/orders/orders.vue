<template>
	<view class="orders-page">
		<!-- Search & Filter Bar -->
		<view class="search-filter-bar">
			<view class="search-box">
				<uni-icons type="search" size="18" color="#999"></uni-icons>
				<input 
					class="search-input" 
					type="text" 
					placeholder="请输入运单号" 
					v-model="searchKeyword"
					confirm-type="search"
					@confirm="onSearch"
				/>
				<view class="clear-icon" v-if="searchKeyword" @click="clearSearch">
					<uni-icons type="clear" size="18" color="#ccc"></uni-icons>
				</view>
			</view>
			<view class="filter-btn" @click="showFilter">
				<text>筛选</text>
				<uni-icons type="tune" size="16" color="#666"></uni-icons>
			</view>
		</view>

		<!-- Top Tabs -->
		<view class="tabs-container">
			<scroll-view class="tabs-scroll" scroll-x :show-scrollbar="false" :scroll-into-view="scrollInto">
				<view class="tabs-wrapper">
					<view 
						v-for="(tab, index) in tabs" 
						:key="index"
						class="tab-item"
						:class="{ active: currentTab === index }"
						@click="changeTab(index)"
						:id="'tab-' + index"
					>
						<text class="tab-text">{{ tab.name }}</text>
						<view class="tab-line" v-if="currentTab === index"></view>
					</view>
				</view>
			</scroll-view>
		</view>

		<!-- Content Area -->
		<view class="content-area">
			<swiper 
				class="swiper-box" 
				:current="currentTab" 
				@change="onSwiperChange"
				:duration="300"
			>
				<swiper-item v-for="(tab, index) in tabs" :key="index">
					<scroll-view 
						class="list-scroll" 
						scroll-y 
						@scrolltolower="loadMore"
						refresher-enabled
						@refresherrefresh="onRefresh"
						:refresher-triggered="triggered"
					>
						<view class="list-wrapper">
							<block v-if="filteredOrders(index).length > 0">
								<order-card 
									v-for="(order, idx) in filteredOrders(index)" 
									:key="idx" 
									:order="order"
									@click="goToDetail(order)"
								></order-card>
								<view class="loading-more" v-if="loading">加载中...</view>
							</block>
							<view class="empty-state" v-else>
								<image src="/static/images/empty-box.png" mode="aspectFit" class="empty-img"></image>
								<text class="empty-text">暂无相关运单</text>
							</view>
						</view>
					</scroll-view>
				</swiper-item>
			</swiper>
		</view>

		<!-- Filter Popup -->
		<uni-popup ref="filterPopup" type="top" background-color="#fff">
			<view class="filter-popup-content">
				<view class="filter-header">
					<text class="title">筛选</text>
					<uni-icons type="closeempty" size="24" color="#333" @click="closeFilter"></uni-icons>
				</view>
				
				<scroll-view scroll-y class="filter-body">
					<!-- Consignee Mobile -->
					<view class="filter-item">
						<text class="label">收货人手机号</text>
						<input class="input" type="number" v-model="filterForm.mobile" placeholder="请输入内容" placeholder-class="placeholder" />
					</view>
					
					<!-- Time Selection -->
					<view class="filter-item">
						<text class="label">时间选择</text>
						<view class="picker-wrap">
							<picker mode="selector" :range="timeOptions" @change="onTimeChange">
								<view class="picker-inner">
									<text :class="filterForm.timeRange ? 'value' : 'placeholder'">{{ filterForm.timeRange || '近三月' }}</text>
									<uni-icons type="bottom" size="14" color="#ccc"></uni-icons>
								</view>
							</picker>
						</view>
					</view>
					
					<!-- Status Selection -->
					<view class="filter-item">
						<text class="label">状态选择</text>
						<view class="picker-wrap">
							<picker mode="selector" :range="statusOptions" range-key="name" @change="onStatusChange">
								<view class="picker-inner">
									<text :class="filterForm.status ? 'value' : 'placeholder'">{{ filterForm.statusName || '请选择' }}</text>
									<uni-icons type="bottom" size="14" color="#ccc"></uni-icons>
								</view>
							</picker>
						</view>
					</view>
					
					<!-- Settlement Method -->
					<view class="filter-item">
						<text class="label">结算方式</text>
						<view class="picker-wrap">
							<picker mode="selector" :range="settlementOptions" @change="onSettlementChange">
								<view class="picker-inner">
									<text :class="filterForm.settlement ? 'value' : 'placeholder'">{{ filterForm.settlement || '请选择' }}</text>
									<uni-icons type="bottom" size="14" color="#ccc"></uni-icons>
								</view>
							</picker>
						</view>
					</view>
				</scroll-view>
				
				<view class="filter-footer">
					<view class="btn reset" @click="resetFilter">重置</view>
					<view class="btn confirm" @click="applyFilter">确定</view>
				</view>
			</view>
		</uni-popup>
	</view>
</template>

<script>
	import OrderCard from '@/components/order-card/order-card.vue';

	export default {
		components: {
			OrderCard
		},
		onShow() {
			const tab = uni.getStorageSync('ordersTab');
			if (tab !== undefined && tab !== null && tab !== '') {
				this.currentTab = parseInt(tab);
				uni.removeStorageSync('ordersTab');
			}
		},
		data() {
			return {
				currentTab: 0,
				scrollInto: '',
				triggered: false,
				loading: false,
				searchKeyword: '',
				hasSearchIcon: false, // Placeholder check
				
				// Filter Data
				filterForm: {
					mobile: '',
					timeRange: '',
					status: '',
					statusName: '',
					settlement: ''
				},
				timeOptions: ['近三月', '近半年', '近一年'],
				statusOptions: [
					{ name: '全部', value: 'all' },
					{ name: '待接单', value: 'pending_acceptance' },
					{ name: '待确认', value: 'pending_confirmation' },
					{ name: '待签收', value: 'pending_signature' },
					{ name: '已完成', value: 'completed' },
					{ name: '已取消', value: 'cancelled' }
				],
				settlementOptions: ['现付', '到付', '月结'],
				
				tabs: [
			{ name: '我的发货', value: 'send' },
			{ name: '我的到货', value: 'receive' }
		],
				// Mock Data
				allOrders: [
					{
						id: 101,
						orderNo: 'YD202312240001',
						status: 'pending_acceptance',
						statusText: '待接单',
						fromCity: '杭州',
						fromArea: '滨江区',
						toCity: '上海',
						toArea: '浦东新区',
						goodsName: '电子配件',
						weight: 2.5,
						volume: 5,
						vehicleType: '4.2米厢式',
						createTime: '2023-12-24 09:30',
						consigneeMobile: '13800138000',
						settlement: '现付',
						orderType: 'send'
					},
					{
						id: 102,
						orderNo: 'YD202312230005',
						status: 'pending_confirmation',
						statusText: '待确认',
						fromCity: '宁波',
						fromArea: '鄞州区',
						toCity: '温州',
						toArea: '鹿城区',
						goodsName: '纺织品',
						weight: 5.0,
						volume: 12,
						vehicleType: '6.8米高栏',
						createTime: '2023-12-23 15:20',
						consigneeMobile: '13900139000',
						settlement: '到付',
						orderType: 'send'
					},
					{
						id: 103,
						orderNo: 'YD202312220008',
						status: 'completed',
						statusText: '已完成',
						fromCity: '苏州',
						fromArea: '工业园区',
						toCity: '南京',
						toArea: '江宁区',
						goodsName: '机械设备',
						weight: 10,
						volume: 20,
						vehicleType: '9.6米平板',
						createTime: '2023-12-22 10:10',
						consigneeMobile: '13700137000',
						settlement: '月结',
						orderType: 'receive'
					}
				]
			}
		},
		methods: {
			changeTab(index) {
				this.currentTab = index;
			},
			onSwiperChange(e) {
				const index = e.detail.current;
				this.currentTab = index;
				this.scrollInto = 'tab-' + index;
			},
			filteredOrders(tabIndex) {
				const tabValue = this.tabs[tabIndex].value;
				let orders = this.allOrders;

				if (tabValue === 'send') {
					orders = orders.filter(order => order.orderType === 'send');
				} else if (tabValue === 'receive') {
					orders = orders.filter(order => order.orderType === 'receive');
				}

				if (this.searchKeyword) {
					const keyword = this.searchKeyword.toLowerCase();
					orders = orders.filter(order => 
						order.orderNo.toLowerCase().includes(keyword)
					);
				}
				
				if (this.filterForm.mobile) {
					orders = orders.filter(order => order.consigneeMobile && order.consigneeMobile.includes(this.filterForm.mobile));
				}
				if (this.filterForm.status && this.filterForm.status !== 'all') {
					orders = orders.filter(order => order.status === this.filterForm.status);
				}
				if (this.filterForm.settlement) {
					orders = orders.filter(order => order.settlement === this.filterForm.settlement);
				}

				return orders;
			},
			onSearch() {
				uni.hideKeyboard();
			},
			clearSearch() {
				this.searchKeyword = '';
			},
			showFilter() {
				this.$refs.filterPopup.open();
			},
			closeFilter() {
				this.$refs.filterPopup.close();
			},
			resetFilter() {
				this.filterForm = {
					mobile: '',
					timeRange: '',
					status: '',
					statusName: '',
					settlement: ''
				};
			},
			applyFilter() {
				this.closeFilter();
				uni.showToast({ title: '筛选已应用', icon: 'none' });
			},
			// Picker Events
			onTimeChange(e) {
				this.filterForm.timeRange = this.timeOptions[e.detail.value];
			},
			onStatusChange(e) {
				const index = e.detail.value;
				this.filterForm.status = this.statusOptions[index].value;
				this.filterForm.statusName = this.statusOptions[index].name;
			},
			onSettlementChange(e) {
				this.filterForm.settlement = this.settlementOptions[e.detail.value];
			},
			onRefresh() {
				this.triggered = true;
				setTimeout(() => {
					this.triggered = false;
					uni.showToast({ title: '刷新成功', icon: 'none' });
				}, 1000);
			},
			loadMore() {
				// Mock load more
				console.log('Load more...');
			},
			goToDetail(order) {
				uni.navigateTo({
					url: `/pages/orders/detail?id=${order.id}`
				});
			}
		}
	}
</script>

<style lang="scss">
	page {
		height: 100%;
		background-color: #f8f8f8;
	}

	.orders-page {
		height: 100%;
		display: flex;
		flex-direction: column;
	}

	.search-filter-bar {
		display: flex;
		align-items: center;
		padding: 20rpx;
		background-color: #fff;
		border-bottom: 1rpx solid #f5f5f5;
	
		.search-box {
			flex: 1;
			display: flex;
			align-items: center;
			background-color: #f5f5f5;
			border-radius: 36rpx;
			padding: 12rpx 24rpx;
			margin-right: 20rpx;
	
			.search-input {
				flex: 1;
				font-size: 28rpx;
				margin-left: 10rpx;
				color: #333;
			}
		}
	
		.filter-btn {
			display: flex;
			align-items: center;
			font-size: 28rpx;
			color: #666;
			
			text {
				margin-right: 4rpx;
			}
		}
	}
	
	/* Popup Styles */
	.filter-popup-content {
		width: 100%;
		background-color: #fff;
		border-radius: 0 0 24rpx 24rpx;
		padding-bottom: 30rpx;
		
		.filter-header {
			display: flex;
			justify-content: space-between;
			align-items: center;
			padding: 30rpx;
			border-bottom: 1rpx solid #eee;
			
			.title {
				font-size: 32rpx;
				font-weight: bold;
				color: #333;
			}
		}
		
		.filter-body {
			padding: 30rpx;
			max-height: 60vh;
			
			.filter-item {
				display: flex;
				align-items: center;
				justify-content: space-between;
				margin-bottom: 30rpx;
				
				.label {
					font-size: 28rpx;
					color: #333;
					width: 200rpx;
				}
				
				.input {
					flex: 1;
					text-align: right;
					font-size: 28rpx;
					color: #333;
				}
				
				.picker-wrap {
					flex: 1;
					
					.picker-inner {
						display: flex;
						justify-content: flex-end;
						align-items: center;
						
						text {
							font-size: 28rpx;
							margin-right: 10rpx;
							
							&.value {
								color: #333;
							}
							
							&.placeholder {
								color: #999;
							}
						}
					}
				}
				
				.placeholder {
					color: #999;
				}
			}
		}
		
		.filter-footer {
			display: flex;
			padding: 20rpx 30rpx;
			justify-content: space-between;
			
			.btn {
				width: 47%;
				height: 80rpx;
				line-height: 80rpx;
				text-align: center;
				border-radius: 40rpx;
				font-size: 30rpx;
				
				&.reset {
					background-color: #f5f5f5;
					color: #666;
				}
				
				&.confirm {
					background-color: #448aff; /* Matches screenshot blue */
					color: #fff;
				}
			}
		}
	}


	.tabs-container {
		height: 88rpx;
		background-color: #ffffff;
		border-bottom: 1rpx solid #eeeeee;
		z-index: 10;
		/* Fixed top if needed */
		/* position: fixed; top: 0; width: 100%; */
	}

	.tabs-scroll {
		height: 100%;
		white-space: nowrap;
		width: 100%;
	}
	
	.tabs-wrapper {
		display: flex;
		height: 100%;
		padding: 0 20rpx;
	}

	.tab-item {
		display: inline-flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		height: 100%;
		padding: 0 30rpx;
		position: relative;
		flex-shrink: 0;

		.tab-text {
			font-size: 28rpx;
			color: #666666;
		}

		&.active {
			.tab-text {
				color: #333333;
				font-weight: bold;
				font-size: 30rpx;
			}
		}
		
		.tab-line {
			position: absolute;
			bottom: 0;
			width: 40rpx;
			height: 6rpx;
			background-color: #ff6b00;
			border-radius: 3rpx;
		}
	}

	.content-area {
		flex: 1;
		height: 0; // Important for flex column + swiper
	}

	.swiper-box {
		height: 100%;
	}

	.list-scroll {
		height: 100%;
	}

	.list-wrapper {
		padding-bottom: 30rpx;
	}

	.loading-more {
		text-align: center;
		padding: 20rpx;
		color: #999;
		font-size: 24rpx;
	}

	.empty-state {
		display: flex;
		flex-direction: column;
		align-items: center;
		padding-top: 150rpx;

		.empty-img {
			width: 200rpx;
			height: 200rpx;
			margin-bottom: 30rpx;
		}

		.empty-text {
			font-size: 28rpx;
			color: #999;
		}
	}
</style>
