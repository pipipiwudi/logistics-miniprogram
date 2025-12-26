<template>
	<view class="container">
		<!-- 公司基本信息 -->
		<view class="company-header">
			<image class="company-logo" :src="companyInfo.logo" mode="aspectFill"></image>
			<view class="company-info">
				<text class="company-name">{{ companyInfo.name }}</text>
				<view class="company-tags">
					<text class="tag">已认证</text>
					<text class="tag">优质商家</text>
				</view>
			</view>
		</view>

		<!-- 统计数据 -->
		<view class="detail-section stats-section">
			<view class="section-title">
				<text class="title-text">运营数据</text>
			</view>
			<view class="stats-grid">
				<view class="stat-box">
					<text class="stat-value">{{ companyInfo.viewCount }}</text>
					<text class="stat-label">浏览量</text>
				</view>
				<view class="stat-box">
					<text class="stat-value">{{ companyInfo.pushCount }}</text>
					<text class="stat-label">推送量</text>
				</view>
				<view class="stat-box">
					<text class="stat-value">{{ companyInfo.orderCount }}</text>
					<text class="stat-label">接单量</text>
				</view>
				<view class="stat-box">
					<text class="stat-value">{{ companyInfo.shareCount }}</text>
					<text class="stat-label">分享量</text>
				</view>
			</view>
		</view>

		<!-- 公司信息轮播图 -->
		<view class="swiper-section">
			<swiper class="company-swiper" :indicator-dots="true" :autoplay="true" :interval="3000" :duration="500" indicator-color="rgba(255,255,255,0.5)" indicator-active-color="#4D77DA">
				<swiper-item v-for="(item, index) in companyInfo.banners" :key="index">
					<image class="swiper-image" :src="item.image" mode="aspectFill"></image>
					<view class="swiper-text">
						<text class="swiper-title">{{ item.title }}</text>
						<text class="swiper-desc">{{ item.description }}</text>
					</view>
				</swiper-item>
			</swiper>
		</view>

		<!-- 公司详情 -->
		<view class="detail-section">
			<view class="section-title">
				<text class="title-text">公司简介</text>
			</view>
			<view class="section-content">
				<text class="desc-text">{{ companyInfo.description }}</text>
			</view>
		</view>

		<!-- 路线信息 -->
		<view class="detail-section">
			<view class="section-title">
				<text class="title-text">运营路线</text>
			</view>
			<view class="route-list">
				<view class="route-item" v-for="(route, index) in companyInfo.routes" :key="index">
					<view class="route-header">
						<view class="route-start">
							<text class="route-icon-start">●</text>
							<text class="route-text">{{ route.start }}</text>
						</view>
						<view class="route-arrow">
							<text class="arrow-icon">→</text>
						</view>
						<view class="route-end">
							<text class="route-icon-end">■</text>
							<text class="route-text">{{ route.end }}</text>
						</view>
					</view>
					<view class="route-details">
						<view class="detail-row">
							<text class="detail-label">产品：</text>
							<text class="detail-value">{{ route.product }}</text>
						</view>
						<view class="detail-row">
							<text class="detail-label">重货：</text>
							<text class="detail-value">{{ route.heavyCargo }}</text>
						</view>
						<view class="detail-row">
							<text class="detail-label">抛货：</text>
							<text class="detail-value">{{ route.lightCargo }}</text>
						</view>
						<view class="detail-row">
							<text class="detail-label">重抛比：</text>
							<text class="detail-value">{{ route.ratio }}</text>
						</view>
						<view class="detail-row">
							<text class="detail-label">时效：</text>
							<text class="detail-value highlight">{{ route.deliveryTime }}</text>
						</view>
					</view>
				</view>
			</view>
		</view>

		<!-- 公司地址 -->
		<view class="detail-section">
			<view class="section-title">
				<text class="title-text">公司地址</text>
			</view>
			<view class="section-content">
				<view class="address-info">
					<text class="address-icon">📍</text>
					<text class="address-text">{{ companyInfo.address }}</text>
				</view>
			</view>
		</view>

		<!-- 联系方式 -->
		<view class="detail-section">
			<view class="section-title">
				<text class="title-text">联系方式</text>
			</view>
			<view class="section-content">
				<view class="contact-item">
					<text class="contact-label">电话：</text>
					<text class="contact-value" @click="makePhoneCall">{{ companyInfo.phone }}</text>
				</view>
			</view>
		</view>

		<!-- 网点信息 -->
		<view class="detail-section">
			<view class="section-title">
				<text class="title-text">网点信息</text>
			</view>
			<view class="branch-list">
				<view class="branch-card" v-for="(branch, index) in companyInfo.branches" :key="index">
					<view class="branch-header">
						<text class="branch-name">{{ branch.name }}</text>
						<text class="branch-tag" v-if="branch.isMain">主网点</text>
					</view>
					<view class="branch-info">
						<view class="info-row">
							<text class="info-icon">📍</text>
							<text class="info-text">{{ branch.address }}</text>
						</view>
						<view class="info-row">
							<text class="info-icon">👤</text>
							<text class="info-text">联系人：{{ branch.contact }}</text>
						</view>
						<view class="info-row">
							<text class="info-icon">📞</text>
							<text class="info-text">{{ branch.phone }}</text>
						</view>
						<view class="info-row" v-if="branch.serviceTime">
							<text class="info-icon">🕐</text>
							<text class="info-text">营业时间：{{ branch.serviceTime }}</text>
						</view>
					</view>
					<view class="branch-actions">
						<view class="branch-btn btn-call" @click="callBranch(branch.phone)">
							<text class="btn-text">打电话</text>
						</view>
						<view class="branch-btn btn-navigate" @click="navigateToBranch(branch.address)">
							<text class="btn-text">导航</text>
						</view>
					</view>
				</view>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
				return {
					companyId: '',
					companyInfo: {
						id: '',
						logo: '',
						name: '',
						description: '',
						address: '',
						phone: '',
						viewCount: 0,
						pushCount: 0,
						orderCount: 0,
						shareCount: 0,
						banners: [],
						routes: [],
						branches: []
					}
				}
			},
		onLoad(options) {
			this.companyId = options.id || '';
			this.loadCompanyDetail();
		},
		methods: {
			loadCompanyDetail() {
				const companyData = {
					'1': {
						id: '1',
						logo: '/static/home/icon_company.png',
						name: '顺通物流有限公司',
						description: '顺通物流有限公司成立于2010年，是一家专业从事县域物流配送的企业。公司拥有完善的物流网络和专业的配送团队，致力于为客户提供高效、安全、便捷的物流服务。主要服务范围覆盖华东地区，年配送量超过100万吨。',
						address: '上海市浦东新区张江高科技园区科苑路88号',
						phone: '17612127031',
						viewCount: 1280,
						pushCount: 856,
						orderCount: 423,
						shareCount: 215,
						banners: [
							{
								image: '/static/home/banner1.png',
								title: '专业物流配送',
								description: '覆盖华东地区，年配送量超100万吨'
							},
							{
								image: '/static/home/banner2.png',
								title: '全程可视化跟踪',
								description: '实时掌握货物动态，安全可靠'
							}
						],
						routes: [
							{ 
								start: '上海市浦东新区', 
								end: '江苏省苏州市',
								product: '普货、冷链、大件',
								heavyCargo: '0.8元/公斤',
								lightCargo: '240元/立方',
								ratio: '1:300',
								deliveryTime: '24小时内'
							},
							{ 
								start: '上海市浦东新区', 
								end: '浙江省杭州市',
								product: '普货、冷链',
								heavyCargo: '0.9元/公斤',
								lightCargo: '270元/立方',
								ratio: '1:300',
								deliveryTime: '24小时内'
							},
							{ 
								start: '上海市浦东新区', 
								end: '江苏省南京市',
								product: '普货、大件',
								heavyCargo: '1.0元/公斤',
								lightCargo: '300元/立方',
								ratio: '1:300',
								deliveryTime: '48小时内'
							}
						],
						branches: [
							{
								name: '浦东新区张江网点',
								address: '上海市浦东新区张江高科技园区科苑路88号',
								contact: '王经理',
								phone: '17612127031',
								serviceTime: '08:00-18:00',
								isMain: true
							},
							{
								name: '浦东新区金桥网点',
								address: '上海市浦东新区金桥镇金沪路123号',
								contact: '李经理',
								phone: '17612127032',
								serviceTime: '08:30-17:30',
								isMain: false
							},
							{
								name: '浦东新区川沙网点',
								address: '上海市浦东新区川沙镇川沙路456号',
								contact: '张经理',
								phone: '17612127033',
								serviceTime: '09:00-18:00',
								isMain: false
							}
						]
					},
					'2': {
						id: '2',
						logo: '/static/home/icon_company.png',
						name: '通达配送服务有限公司',
						description: '通达配送服务有限公司是一家专业的物流配送企业，拥有多年的行业经验。公司以"客户至上，服务第一"为宗旨，为广大客户提供优质的物流配送服务。公司配备先进的物流管理系统，实现全程可视化跟踪。',
						address: '上海市闵行区七宝镇中春路7755号',
						phone: '17612127032',
						viewCount: 956,
						pushCount: 642,
						orderCount: 318,
						shareCount: 156,
						banners: [
							{
								image: '/static/home/banner1.png',
								title: '多年行业经验',
								description: '专业物流配送，值得信赖'
							},
							{
								image: '/static/home/banner2.png',
								title: '先进管理系统',
								description: '全程可视化跟踪，实时掌握动态'
							}
						],
						routes: [
							{ 
								start: '上海市闵行区', 
								end: '浙江省杭州市',
								product: '普货、冷链',
								heavyCargo: '0.85元/公斤',
								lightCargo: '255元/立方',
								ratio: '1:300',
								deliveryTime: '24小时内'
							},
							{ 
								start: '上海市闵行区', 
								end: '浙江省宁波市',
								product: '普货',
								heavyCargo: '0.95元/公斤',
								lightCargo: '285元/立方',
								ratio: '1:300',
								deliveryTime: '48小时内'
							}
						],
						branches: [
							{
								name: '闵行区七宝网点',
								address: '上海市闵行区七宝镇中春路7755号',
								contact: '陈经理',
								phone: '17612127032',
								serviceTime: '08:00-18:00',
								isMain: true
							},
							{
								name: '闵行区莘庄网点',
								address: '上海市闵行区莘庄镇莘浜路789号',
								contact: '刘经理',
								phone: '17612127033',
								serviceTime: '08:30-17:30',
								isMain: false
							}
						]
					},
					'3': {
						id: '3',
						logo: '/static/home/icon_company.png',
						name: '县域物流配送中心',
						description: '县域物流配送中心是专注于县域物流配送的专业机构，致力于打通城乡物流配送的"最后一公里"。公司拥有覆盖广泛的配送网络，能够快速响应客户需求，提供及时、准确的配送服务。',
						address: '上海市松江区车墩镇北松公路5188号',
						phone: '17612127033',
						viewCount: 1124,
						pushCount: 735,
						orderCount: 389,
						shareCount: 198,
						banners: [
							{
								image: '/static/home/banner1.png',
								title: '最后一公里专家',
								description: '打通城乡物流配送，服务到家'
							},
							{
								image: '/static/home/banner2.png',
								title: '广泛配送网络',
								description: '快速响应，及时准确配送'
							}
						],
						routes: [
							{ 
								start: '上海市松江区', 
								end: '江苏省南京市',
								product: '普货、大件',
								heavyCargo: '0.9元/公斤',
								lightCargo: '270元/立方',
								ratio: '1:300',
								deliveryTime: '48小时内'
							},
							{ 
								start: '上海市松江区', 
								end: '江苏省苏州市',
								product: '普货',
								heavyCargo: '0.8元/公斤',
								lightCargo: '240元/立方',
								ratio: '1:300',
								deliveryTime: '24小时内'
							}
						],
						branches: [
							{
								name: '松江区车墩网点',
								address: '上海市松江区车墩镇北松公路5188号',
								contact: '赵经理',
								phone: '17612127033',
								serviceTime: '08:00-18:00',
								isMain: true
							},
							{
								name: '松江区泗泾网点',
								address: '上海市松江区泗泾镇泗通路234号',
								contact: '孙经理',
								phone: '17612127034',
								serviceTime: '08:30-17:30',
								isMain: false
							}
						]
					},
					'4': {
						id: '4',
						logo: '/static/home/icon_company.png',
						name: '农村合作物流网点',
						description: '农村合作物流网点是服务农村地区的重要物流节点，致力于解决农村物流配送难题。公司与多家电商平台合作，为农村地区提供便捷的物流服务，助力乡村振兴。',
						address: '上海市青浦区华新镇华志路1555号',
						phone: '17612127034',
						viewCount: 789,
						pushCount: 523,
						orderCount: 267,
						shareCount: 134,
						banners: [
							{
								image: '/static/home/banner1.png',
								title: '服务农村地区',
								description: '解决农村物流配送难题'
							},
							{
								image: '/static/home/banner2.png',
								title: '助力乡村振兴',
								description: '与多家电商平台合作，便捷服务'
							}
						],
						routes: [
							{ 
								start: '上海市青浦区', 
								end: '浙江省宁波市',
								product: '普货',
								heavyCargo: '0.95元/公斤',
								lightCargo: '285元/立方',
								ratio: '1:300',
								deliveryTime: '48小时内'
							},
							{ 
								start: '上海市青浦区', 
								end: '浙江省嘉兴市',
								product: '普货',
								heavyCargo: '0.85元/公斤',
								lightCargo: '255元/立方',
								ratio: '1:300',
								deliveryTime: '24小时内'
							}
						],
						branches: [
							{
								name: '青浦区华新网点',
								address: '上海市青浦区华新镇华志路1555号',
								contact: '周经理',
								phone: '17612127034',
								serviceTime: '08:00-18:00',
								isMain: true
							},
							{
								name: '青浦区徐泾网点',
								address: '上海市青浦区徐泾镇徐盈路678号',
								contact: '吴经理',
								phone: '17612127035',
								serviceTime: '08:30-17:30',
								isMain: false
							}
						]
					},
					'5': {
						id: '5',
						logo: '/static/home/icon_company.png',
						name: '快捷配送有限公司',
						description: '快捷配送有限公司是一家以快速配送为特色的物流企业，专注于为客户提供高效的物流解决方案。公司拥有专业的配送团队和先进的管理系统，能够满足客户多样化的物流需求。',
						address: '上海市嘉定区马陆镇宝安公路2999号',
						phone: '17612127035',
						viewCount: 1034,
						pushCount: 698,
						orderCount: 356,
						shareCount: 178,
						banners: [
							{
								image: '/static/home/banner1.png',
								title: '快速配送专家',
								description: '高效物流解决方案，快速送达'
							},
							{
								image: '/static/home/banner2.png',
								title: '专业配送团队',
								description: '先进管理系统，满足多样需求'
							}
						],
						routes: [
							{ 
								start: '上海市嘉定区', 
								end: '江苏省无锡市',
								product: '普货、冷链',
								heavyCargo: '0.9元/公斤',
								lightCargo: '270元/立方',
								ratio: '1:300',
								deliveryTime: '24小时内'
							},
							{ 
								start: '上海市嘉定区', 
								end: '江苏省常州市',
								product: '普货',
								heavyCargo: '1.0元/公斤',
								lightCargo: '300元/立方',
								ratio: '1:300',
								deliveryTime: '48小时内'
							}
						],
						branches: [
							{
								name: '嘉定区马陆网点',
								address: '上海市嘉定区马陆镇宝安公路2999号',
								contact: '郑经理',
								phone: '17612127035',
								serviceTime: '08:00-18:00',
								isMain: true
							},
							{
								name: '嘉定区南翔网点',
								address: '上海市嘉定区南翔镇真南路567号',
								contact: '冯经理',
								phone: '17612127036',
								serviceTime: '08:30-17:30',
								isMain: false
							}
						]
					}
				};

				this.companyInfo = companyData[this.companyId] || companyData['1'];
			},

			makePhoneCall() {
				uni.makePhoneCall({
					phoneNumber: this.companyInfo.phone,
					success: () => {
						console.log('[CompanyDetail] Phone call successful');
					},
					fail: (err) => {
						console.log('[CompanyDetail] Phone call failed:', err);
					}
				});
			},

			callBranch(phone) {
				uni.makePhoneCall({
					phoneNumber: phone,
					success: () => {
						console.log('[CompanyDetail] Branch phone call successful');
					},
					fail: (err) => {
						console.log('[CompanyDetail] Branch phone call failed:', err);
					}
				});
			},

			navigateToBranch(address) {
				uni.openLocation({
					name: address,
					address: address,
					success: () => {
						console.log('[CompanyDetail] Navigation successful');
					},
					fail: (err) => {
						console.log('[CompanyDetail] Navigation failed:', err);
					}
				});
			}
		}
	}
</script>

<style lang="scss">
	page {
		background-color: #F2F2F2;
	}

	.container {
		width: 100%;
		min-height: 100vh;
		display: flex;
		flex-direction: column;
		background: #F2F2F2;
		padding-bottom: 32rpx;
	}

	/* 公司头部信息 */
	.company-header {
		background: #fff;
		padding: 32rpx;
		display: flex;
		align-items: center;
		margin-bottom: 16rpx;
	}

	.company-logo {
		width: 120rpx;
		height: 120rpx;
		border-radius: 16rpx;
		background: #F5F5F5;
		margin-right: 24rpx;
	}

	.company-info {
		flex: 1;
		display: flex;
		flex-direction: column;
	}

	.company-name {
		font-size: 32rpx;
		font-weight: 650;
		color: #333;
		margin-bottom: 16rpx;
		font-family: 'PingFangSC-Semibold', 'PingFang SC Semibold', 'PingFang SC', sans-serif;
	}

	.company-tags {
		display: flex;
		gap: 12rpx;
	}

	.tag {
		font-size: 22rpx;
		color: #4D77DA;
		background: rgba(77, 119, 218, 0.1);
		padding: 6rpx 12rpx;
		border-radius: 6rpx;
	}

	/* 轮播图 */
	.swiper-section {
		background: #fff;
		margin-bottom: 16rpx;
	}

	.company-swiper {
		width: 100%;
		height: 360rpx;
	}

	swiper-item {
		position: relative;
	}

	.swiper-image {
		width: 100%;
		height: 100%;
	}

	.swiper-text {
		position: absolute;
		bottom: 0;
		left: 0;
		right: 0;
		background: linear-gradient(transparent, rgba(0, 0, 0, 0.7));
		padding: 40rpx 32rpx 24rpx;
	}

	.swiper-title {
		display: block;
		font-size: 32rpx;
		font-weight: 650;
		color: #fff;
		margin-bottom: 8rpx;
		font-family: 'PingFangSC-Semibold', 'PingFang SC Semibold', 'PingFang SC', sans-serif;
	}

	.swiper-desc {
		display: block;
		font-size: 24rpx;
		color: rgba(255, 255, 255, 0.9);
	}

	/* 详情区块 */
	.detail-section {
		background: #fff;
		margin-bottom: 16rpx;
		padding: 32rpx;
	}

	.section-title {
		margin-bottom: 24rpx;
	}

	.title-text {
		font-size: 30rpx;
		font-weight: 650;
		color: #333;
		font-family: 'PingFangSC-Semibold', 'PingFang SC Semibold', 'PingFang SC', sans-serif;
	}

	.section-content {
		padding: 0;
	}

	.desc-text {
		font-size: 28rpx;
		color: #666;
		line-height: 1.8;
	}

	/* 路线列表 */
	.route-list {
		display: flex;
		flex-direction: column;
		gap: 24rpx;
	}

	.route-item {
		background: #F8F9FA;
		border-radius: 12rpx;
		padding: 24rpx;
	}

	.route-header {
		display: flex;
		align-items: center;
		justify-content: space-between;
		margin-bottom: 24rpx;
	}

	.route-start,
	.route-end {
		flex: 1;
		display: flex;
		align-items: center;
		gap: 12rpx;
	}

	.route-icon-start {
		font-size: 32rpx;
		color: #4D77DA;
	}

	.route-icon-end {
		font-size: 28rpx;
		color: #FF6B6B;
	}

	.route-text {
		font-size: 28rpx;
		color: #333;
		font-weight: 500;
	}

	.route-arrow {
		padding: 0 16rpx;
	}

	.arrow-icon {
		font-size: 32rpx;
		color: #999;
	}

	.route-details {
		display: flex;
		flex-direction: column;
		gap: 12rpx;
		padding-top: 16rpx;
		border-top: 1rpx solid #E5E5E5;
	}

	.detail-row {
		display: flex;
		align-items: center;
	}

	.detail-label {
		font-size: 24rpx;
		color: #999;
		min-width: 120rpx;
	}

	.detail-value {
		font-size: 24rpx;
		color: #666;
		flex: 1;
	}

	.detail-value.highlight {
		color: #4D77DA;
		font-weight: 600;
	}

	/* 地址信息 */
	.address-info {
		display: flex;
		align-items: center;
		gap: 12rpx;
	}

	.address-icon {
		font-size: 32rpx;
	}

	.address-text {
		font-size: 28rpx;
		color: #666;
		line-height: 1.6;
	}

	/* 联系方式 */
	.contact-item {
		display: flex;
		align-items: center;
		gap: 8rpx;
	}

	.contact-label {
		font-size: 28rpx;
		color: #999;
	}

	.contact-value {
		font-size: 28rpx;
		color: #4D77DA;
		text-decoration: underline;
	}

	/* 统计数据网格 */
	.stats-section {
		margin-bottom: 0;
	}

	.stats-grid {
		display: grid;
		grid-template-columns: repeat(4, 1fr);
		gap: 24rpx;
	}

	.stat-box {
		display: flex;
		flex-direction: column;
		align-items: center;
		padding: 24rpx 16rpx;
		background: #F8F9FA;
		border-radius: 12rpx;
	}

	.stat-value {
		font-size: 32rpx;
		font-weight: 650;
		color: #4D77DA;
		margin-bottom: 8rpx;
		font-family: 'Arial-BoldMT', 'Arial Bold', 'Arial', sans-serif;
	}

	.stat-label {
		font-size: 22rpx;
		color: #999;
	}

	/* 网点列表 */
	.branch-list {
		display: flex;
		flex-direction: column;
		gap: 24rpx;
	}

	.branch-card {
		background: #F8F9FA;
		border-radius: 16rpx;
		padding: 24rpx;
	}

	.branch-header {
		display: flex;
		align-items: center;
		justify-content: space-between;
		margin-bottom: 20rpx;
	}

	.branch-name {
		font-size: 28rpx;
		font-weight: 600;
		color: #333;
	}

	.branch-tag {
		font-size: 20rpx;
		color: #4D77DA;
		background: rgba(77, 119, 218, 0.1);
		padding: 4rpx 12rpx;
		border-radius: 6rpx;
	}

	.branch-info {
		display: flex;
		flex-direction: column;
		gap: 16rpx;
		margin-bottom: 20rpx;
	}

	.info-row {
		display: flex;
		align-items: flex-start;
		gap: 12rpx;
	}

	.info-icon {
		font-size: 28rpx;
		margin-top: 2rpx;
	}

	.info-text {
		font-size: 26rpx;
		color: #666;
		line-height: 1.5;
		flex: 1;
	}

	.branch-actions {
		display: flex;
		gap: 16rpx;
		padding-top: 20rpx;
		border-top: 1rpx solid #E5E5E5;
	}

	.branch-btn {
		flex: 1;
		height: 68rpx;
		border-radius: 12rpx;
		display: flex;
		align-items: center;
		justify-content: center;
		font-size: 26rpx;
		font-weight: 600;
	}

	.branch-btn.btn-call {
		background: #fff;
		border: 2rpx solid #FF6B6B;
		.btn-text {
			color: #FF6B6B;
		}
	}

	.branch-btn.btn-navigate {
		background: linear-gradient(135deg, #4D77DA 0%, #6B8CE6 100%);
		.btn-text {
			color: #fff;
		}
	}
</style>
