<template>
	<view class="container">
		<!-- Form Card -->
		<view class="form-card">
			<!-- 货源类型 -->
			<view class="form-section">
				<text class="section-title">货源类型</text>
				<view class="category-blocks">
					<view class="cat-block" :class="{ active: formData.type === '零担' }" @click="formData.type = '零担'">
						<image src="/static/home/icon_box.png" class="cat-icon"></image>
						<text class="cat-title">发零担</text>
						<text class="cat-utils">30-500kg</text>
					</view>
					<view class="cat-block" :class="{ active: formData.type === '专线' }" @click="formData.type = '专线'">
						<image src="/static/home/icon_route.png" class="cat-icon"></image>
						<text class="cat-title">发专线</text>
						<text class="cat-utils">500-3T</text>
					</view>
					<view class="cat-block" :class="{ active: formData.type === '整车' }" @click="formData.type = '整车'">
						<image src="/static/home/icon_truck.png" class="cat-icon"></image>
						<text class="cat-title">发整车</text>
						<text class="cat-utils">3T以上</text>
					</view>
				</view>
			</view>

			<!-- 起止地点 -->
			<view class="form-section">
				<text class="section-title">起止地点</text>
				<view class="route-input-container">
					<view class="route-input-row">
						<view class="route-input" @click="selectCity('start')">
							<text class="route-label">发货地</text>
							<text class="route-value" :class="{ placeholder: !formData.startCity }">
								{{ formData.startCity || '请选择发货地' }}
							</text>
						</view>

						<view class="exchange-box" @click="exchangeCities">
							<image src="/static/home/icon_exchange.svg" class="exchange-icon"></image>
						</view>

						<view class="route-input" @click="selectCity('end')">
							<text class="route-label">收货地</text>
							<text class="route-value" :class="{ placeholder: !formData.endCity }">
								{{ formData.endCity || '请选择收货地' }}
							</text>
						</view>
					</view>
				</view>
			</view>

			<!-- 货物信息 -->
			<view class="form-section">
				<text class="section-title">货物信息</text>
				<view class="cargo-input" @click="showCargoModal">
					<view class="cargo-row">
						<text class="input-label">货物名称</text>
						<text class="input-value" :class="{ placeholder: !formData.cargoName }">
							{{ formData.cargoName || '请选择' }}
						</text>
					</view>
					<view class="cargo-row">
						<text class="input-label">重量</text>
						<text class="input-value" :class="{ placeholder: !formData.weight }">
							{{ formData.weight || '请选择' }}
						</text>
						<text class="unit">kg</text>
					</view>
					<view class="cargo-row">
						<text class="input-label">体积</text>
						<text class="input-value" :class="{ placeholder: !formData.volume }">
							{{ formData.volume || '请选择' }}
						</text>
						<text class="unit">m³</text>
					</view>
					<text class="cargo-hint">点击填写完整货物信息</text>
				</view>
			</view>

			<!-- 接货方式 -->
			<view class="form-section">
				<text class="section-title">接货方式</text>
				<view class="option-group">
					<view class="option-btn" :class="{ active: formData.pickupType === '自送' }" @click="formData.pickupType = '自送'">
						<text>自送</text>
					</view>
					<view class="option-btn" :class="{ active: formData.pickupType === '上门' }" @click="formData.pickupType = '上门'">
						<text>上门接货</text>
					</view>
				</view>
			</view>

			<!-- 配送方式 -->
			<view class="form-section">
				<text class="section-title">配送方式</text>
				<view class="option-group">
					<view class="option-btn" :class="{ active: formData.deliveryType === '自提' }" @click="formData.deliveryType = '自提'">
						<text>自提</text>
					</view>
					<view class="option-btn" :class="{ active: formData.deliveryType === '送货' }" @click="formData.deliveryType = '送货'">
						<text>送货上门</text>
					</view>
				</view>
			</view>

			<!-- 回单要求 -->
			<view class="form-section">
				<text class="section-title">回单要求</text>
				<view class="option-group">
					<view class="option-btn" :class="{ active: formData.receipt === '无需' }" @click="formData.receipt = '无需'">
						<text>无需</text>
					</view>
					<view class="option-btn" :class="{ active: formData.receipt === '回单' }" @click="formData.receipt = '回单'">
						<text>回单</text>
					</view>
					<view class="option-btn" :class="{ active: formData.receipt === '收条' }" @click="formData.receipt = '收条'">
						<text>收条</text>
					</view>
				</view>
			</view>

			<!-- 开票要求 -->
			<view class="form-section">
				<text class="section-title">开票要求</text>
				<view class="option-group">
					<view class="option-btn" :class="{ active: formData.invoice === '无需' }" @click="formData.invoice = '无需'">
						<text>无需</text>
					</view>
					<view class="option-btn" :class="{ active: formData.invoice === '专票' }" @click="formData.invoice = '专票'">
						<text>专票</text>
					</view>
					<view class="option-btn" :class="{ active: formData.invoice === '普票' }" @click="formData.invoice = '普票'">
						<text>普票</text>
					</view>
				</view>
			</view>

			<!-- 车辆要求 -->
			<view class="form-section">
				<text class="section-title">车辆要求</text>
				<view class="input-row">
					<view class="input-item flex-1" @click="inputVehicleReq">
						<text class="input-label">车型要求</text>
						<text class="input-value" :class="{ placeholder: !formData.vehicleReq }">
							{{ formData.vehicleReq || '请输入车型要求' }}
						</text>
					</view>
				</view>
			</view>

			<!-- 指派 -->
			<view class="form-section">
				<text class="section-title">指派</text>
				<view class="assign-input" @click="goToAssign">
					<view class="assign-content">
						<text class="assign-label">指定承运商</text>
						<text class="assign-value" :class="{ placeholder: !formData.assign }">
							{{ formData.assign || '请选择承运商' }}
						</text>
					</view>
					<uni-icons type="arrowright" size="16" color="#999"></uni-icons>
				</view>
			</view>

			<!-- 运费 -->
			<view class="form-section">
				<text class="section-title">运费</text>
				<view class="input-row">
					<view class="input-item flex-1" @click="inputFreight">
						<text class="input-label">运费金额</text>
						<text class="input-value" :class="{ placeholder: !formData.freight }">
							{{ formData.freight || '请输入运费' }}
						</text>
						<text class="unit">元</text>
					</view>
				</view>
			</view>

			<!-- 是否可议价开关 -->
			<view class="form-section">
				<text class="section-title">议价设置</text>
				<view class="toggle-switch" :class="{ active: formData.negotiable }" @click="formData.negotiable = !formData.negotiable">
					<text class="toggle-label">是否可议价</text>
					<view class="toggle-slider">
						<view class="toggle-thumb"></view>
					</view>
				</view>
			</view>

			<!-- 备注 -->
			<view class="form-section">
				<text class="section-title">备注（选填）</text>
				<view class="textarea-item" @click="inputRemark">
					<text class="input-value" :class="{ placeholder: !formData.remark }">
						{{ formData.remark || '请输入备注信息' }}
					</text>
				</view>
			</view>

			<!-- 提交按钮 -->
			<view class="submit-section">
				<button class="submit-btn" @click="submitPublish">立即发布</button>
			</view>
		</view>

		<!-- 货物信息弹窗 -->
		<view class="modal-overlay" v-if="showCargoModalFlag" @click="hideCargoModal">
			<view class="modal-content" @click.stop>
				<view class="modal-header">
					<text class="modal-title">货物信息</text>
					<text class="modal-close" @click="hideCargoModal">×</text>
				</view>

				<view class="modal-body">
					<!-- 常用货物选项 -->
					<view class="form-group" v-if="commonCargoList.length > 0">
						<text class="form-label">常用货物</text>
						<view class="common-cargo-tags">
							<view
								class="common-tag"
								v-for="(item, index) in commonCargoList"
								:key="index"
								@click="selectCommonCargo(item)"
							>
								{{ item.name }}
							</view>
						</view>
					</view>

					<!-- 货物名称 -->
					<view class="form-group">
						<text class="form-label">货物名称 *</text>
						<input
							type="text"
							class="form-input"
							placeholder="请输入货物名称"
							v-model="tempCargo.cargoName"
						/>
					</view>

					<!-- 重量 -->
					<view class="form-group">
						<text class="form-label">重量 (kg) *</text>
						<input
							type="number"
							class="form-input"
							placeholder="请输入重量"
							v-model="tempCargo.weight"
						/>
					</view>

					<!-- 体积 -->
					<view class="form-group">
						<text class="form-label">体积 (m³)</text>
						<input
							type="number"
							class="form-input"
							placeholder="请输入体积（选填）"
							v-model="tempCargo.volume"
						/>
					</view>

					<!-- 包装方式 -->
					<view class="form-group">
						<text class="form-label">包装方式</text>
						<view class="packing-tags">
							<view
								class="packing-tag"
								:class="{ active: tempCargo.packing === '纸箱' }"
								@click="tempCargo.packing = '纸箱'"
							>纸箱</view>
							<view
								class="packing-tag"
								:class="{ active: tempCargo.packing === '木箱' }"
								@click="tempCargo.packing = '木箱'"
							>木箱</view>
							<view
								class="packing-tag"
								:class="{ active: tempCargo.packing === '托盘' }"
								@click="tempCargo.packing = '托盘'"
							>托盘</view>
							<view
								class="packing-tag"
								:class="{ active: tempCargo.packing === '散装' }"
								@click="tempCargo.packing = '散装'"
							>散装</view>
							<view
								class="packing-tag"
								:class="{ active: tempCargo.packing === '袋装' }"
								@click="tempCargo.packing = '袋装'"
							>袋装</view>
							<view
								class="packing-tag"
								:class="{ active: tempCargo.packing === '桶装' }"
								@click="tempCargo.packing = '桶装'"
							>桶装</view>
							<view
								class="packing-tag"
								:class="{ active: tempCargo.packing === '其他' }"
								@click="tempCargo.packing = '其他'"
							>其他</view>
						</view>
					</view>

					<!-- 货物类型（可选） -->
					<view class="form-group">
						<text class="form-label">货物类型</text>
						<view class="cargo-type-tags">
							<view
								class="type-tag"
								:class="{ active: tempCargo.category === '普货' }"
								@click="tempCargo.category = '普货'"
							>普货</view>
							<view
								class="type-tag"
								:class="{ active: tempCargo.category === '重货' }"
								@click="tempCargo.category = '重货'"
							>重货</view>
							<view
								class="type-tag"
								:class="{ active: tempCargo.category === '轻货' }"
								@click="tempCargo.category = '轻货'"
							>轻货</view>
							<view
								class="type-tag"
								:class="{ active: tempCargo.category === '危险品' }"
								@click="tempCargo.category = '危险品'"
							>危险品</view>
						</view>
					</view>

					<!-- 货物备注 -->
					<view class="form-group">
						<text class="form-label">货物备注</text>
						<textarea
							class="form-textarea"
							placeholder="如：易碎品、需轻放等"
							v-model="tempCargo.remark"
							rows="3"
						></textarea>
					</view>
				</view>

				<view class="modal-footer">
					<button class="modal-btn cancel" @click="hideCargoModal">取消</button>
					<button class="modal-btn confirm" @click="confirmCargo">确认</button>
				</view>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				formData: {
					type: '零担',
					startCity: '',
					endCity: '',
					shipperName: '',
					shipperPhone: '',
					shipperAddress: '',
					receiverName: '',
					receiverPhone: '',
					receiverAddress: '',
					cargoName: '',
					weight: '',
					volume: '',
					packing: '',
					category: '',
					pickupType: '自送',
					deliveryType: '自提',
					receipt: '无需',
					invoice: '无需',
					vehicleReq: '',
					assign: '',
					freight: '',
					negotiable: false,
					remark: ''
				},
				carrierId: '', // 承运商ID
				showCargoModalFlag: false,
				tempCargo: {
					cargoName: '',
					weight: '',
					volume: '',
					packing: '',
					category: '',
					remark: ''
				},
				// 常用货物列表
				commonCargoList: [
					{ name: '服装', weight: 100, volume: 0.5, category: '普货' },
					{ name: '电子产品', weight: 50, volume: 0.3, category: '普货' },
					{ name: '食品', weight: 200, volume: 1.2, category: '普货' },
					{ name: '家具', weight: 300, volume: 2.5, category: '重货' },
					{ name: '建材', weight: 500, volume: 1.8, category: '重货' },
					{ name: '纸箱', weight: 80, volume: 0.8, category: '轻货' },
					{ name: '塑料制品', weight: 60, volume: 1.0, category: '轻货' },
					{ name: '机械设备', weight: 800, volume: 3.5, category: '重货' },
					{ name: '汽车配件', weight: 150, volume: 0.6, category: '普货' },
					{ name: '医疗器械', weight: 100, volume: 0.4, category: '普货' },
					{ name: '化工原料', weight: 300, volume: 1.0, category: '危险品' },
					{ name: '图书', weight: 120, volume: 1.5, category: '轻货' }
				]
			}
		},
		onLoad(options) {
			// 处理从承运商选择页面返回的数据
			if (options.carrier) {
				try {
					const carrier = JSON.parse(options.carrier);
					this.setCarrier(carrier);
				} catch (e) {
					console.error('解析承运商数据失败:', e);
				}
			}
		},
		methods: {
			selectCity(type) {
				// 跳转到地址簿页面，传入参数
				uni.navigateTo({
					url: `/pages/mine/address?from=publish&type=${type}`
				});
			},
			// 被地址簿页面调用的方法
			setAddress(type, addressItem) {
				if (type === 'start') {
					this.formData.startCity = addressItem.city;
					// 填充发货人信息（如果为空）
					if (!this.formData.shipperName) {
						this.formData.shipperName = addressItem.name;
					}
					if (!this.formData.shipperPhone) {
						this.formData.shipperPhone = addressItem.phone;
					}
					if (!this.formData.shipperAddress) {
						this.formData.shipperAddress = addressItem.address;
					}
				} else if (type === 'end') {
					this.formData.endCity = addressItem.city;
					// 填充收货人信息（如果为空）
					if (!this.formData.receiverName) {
						this.formData.receiverName = addressItem.name;
					}
					if (!this.formData.receiverPhone) {
						this.formData.receiverPhone = addressItem.phone;
					}
					if (!this.formData.receiverAddress) {
						this.formData.receiverAddress = addressItem.address;
					}
				}
				uni.showToast({ title: '地址已选择', icon: 'success' });
			},
			exchangeCities() {
				if (this.formData.startCity && this.formData.endCity) {
					// 交换城市
					const tempCity = this.formData.startCity;
					this.formData.startCity = this.formData.endCity;
					this.formData.endCity = tempCity;

					// 交换收发货人信息
					const tempShipperName = this.formData.shipperName;
					const tempShipperPhone = this.formData.shipperPhone;
					const tempShipperAddress = this.formData.shipperAddress;

					this.formData.shipperName = this.formData.receiverName;
					this.formData.shipperPhone = this.formData.receiverPhone;
					this.formData.shipperAddress = this.formData.receiverAddress;

					this.formData.receiverName = tempShipperName;
					this.formData.receiverPhone = tempShipperPhone;
					this.formData.receiverAddress = tempShipperAddress;

					uni.showToast({ title: '已交换', icon: 'success' });
				} else {
					uni.showToast({ title: '请先选择城市', icon: 'none' });
				}
			},
			// 货物信息弹窗相关方法
			showCargoModal() {
				// 将当前数据填充到临时变量
				this.tempCargo = {
					cargoName: this.formData.cargoName,
					weight: this.formData.weight,
					volume: this.formData.volume,
					packing: this.formData.packing || '',
					category: this.formData.category || '',
					remark: this.formData.remark || ''
				};
				this.showCargoModalFlag = true;
			},
			selectCommonCargo(item) {
				// 选择常用货物，自动填充到表单
				this.tempCargo.cargoName = item.name;
				this.tempCargo.weight = item.weight.toString();
				this.tempCargo.volume = item.volume.toString();
				this.tempCargo.category = item.category;
				uni.showToast({ title: `已选择${item.name}`, icon: 'success' });
			},
			hideCargoModal() {
				this.showCargoModalFlag = false;
			},
			confirmCargo() {
				// 验证必填项
				if (!this.tempCargo.cargoName.trim()) {
					uni.showToast({ title: '请输入货物名称', icon: 'none' });
					return;
				}
				if (!this.tempCargo.weight.trim()) {
					uni.showToast({ title: '请输入重量', icon: 'none' });
					return;
				}

				// 保存到主表单
				this.formData.cargoName = this.tempCargo.cargoName.trim();
				this.formData.weight = this.tempCargo.weight.trim();
				this.formData.volume = this.tempCargo.volume.trim();
				this.formData.packing = this.tempCargo.packing;
				this.formData.category = this.tempCargo.category;
				// 货物备注单独保存，不覆盖主备注
				if (this.tempCargo.remark.trim()) {
					// 可以选择合并到主备注或单独处理
					if (!this.formData.remark) {
						this.formData.remark = `货物备注: ${this.tempCargo.remark.trim()}`;
					}
				}

				this.showCargoModalFlag = false;
				uni.showToast({ title: '货物信息已保存', icon: 'success' });
			},
			// 指派 - 跳转到承运商选择页面
			goToAssign() {
				const url = this.formData.assign
					? `/pages/publish/selectCarrier?selectedId=${this.carrierId}`
					: '/pages/publish/selectCarrier';
				uni.navigateTo({
					url: url
				});
			},
			// 设置选择的承运商
			setCarrier(carrier) {
				this.formData.assign = carrier.name;
				this.carrierId = carrier.id;
				uni.showToast({
					title: `已选择: ${carrier.name}`,
					icon: 'success'
				});
			},
			inputShipperName() {
				uni.showModal({
					title: '发货人姓名',
					editable: true,
					placeholderText: '请输入发货人姓名',
					success: (res) => {
						if (res.confirm && res.content.trim()) {
							this.formData.shipperName = res.content.trim();
						}
					}
				});
			},
			inputShipperPhone() {
				uni.showModal({
					title: '发货电话',
					editable: true,
					placeholderText: '请输入发货电话',
					success: (res) => {
						if (res.confirm && res.content.trim()) {
							this.formData.shipperPhone = res.content.trim();
						}
					}
				});
			},
			inputShipperAddress() {
				uni.showModal({
					title: '发货地址',
					editable: true,
					placeholderText: '请输入详细发货地址',
					success: (res) => {
						if (res.confirm && res.content.trim()) {
							this.formData.shipperAddress = res.content.trim();
						}
					}
				});
			},
			inputReceiverName() {
				uni.showModal({
					title: '收货人姓名',
					editable: true,
					placeholderText: '请输入收货人姓名',
					success: (res) => {
						if (res.confirm && res.content.trim()) {
							this.formData.receiverName = res.content.trim();
						}
					}
				});
			},
			inputReceiverPhone() {
				uni.showModal({
					title: '收货电话',
					editable: true,
					placeholderText: '请输入收货电话',
					success: (res) => {
						if (res.confirm && res.content.trim()) {
							this.formData.receiverPhone = res.content.trim();
						}
					}
				});
			},
			inputReceiverAddress() {
				uni.showModal({
					title: '收货地址',
					editable: true,
					placeholderText: '请输入详细收货地址',
					success: (res) => {
						if (res.confirm && res.content.trim()) {
							this.formData.receiverAddress = res.content.trim();
						}
					}
				});
			},
			inputVehicleReq() {
				uni.showModal({
					title: '车型要求',
					editable: true,
					placeholderText: '请输入车型要求',
					success: (res) => {
						if (res.confirm && res.content.trim()) {
							this.formData.vehicleReq = res.content.trim();
						}
					}
				});
			},
			inputFreight() {
				uni.showModal({
					title: '运费金额',
					editable: true,
					placeholderText: '请输入运费',
					success: (res) => {
						if (res.confirm && res.content.trim()) {
							this.formData.freight = res.content.trim();
						}
					}
				});
			},
			inputRemark() {
				uni.showModal({
					title: '备注',
					editable: true,
					placeholderText: '请输入备注信息',
					success: (res) => {
						if (res.confirm && res.content.trim()) {
							this.formData.remark = res.content.trim();
						}
					}
				});
			},
			submitPublish() {
				// 简单验证
				if (!this.formData.startCity || !this.formData.endCity) {
					uni.showToast({ title: '请选择起止地点', icon: 'none' });
					return;
				}
				if (!this.formData.cargoName) {
					uni.showToast({ title: '请填写货物信息', icon: 'none' });
					return;
				}
				if (!this.formData.weight) {
					uni.showToast({ title: '请填写货物信息', icon: 'none' });
					return;
				}

				// 显示提交信息
				let submitInfo = `
货源类型: ${this.formData.type}

【发货信息】
出发地: ${this.formData.startCity}
发货人: ${this.formData.shipperName || '未填写'}
发货电话: ${this.formData.shipperPhone || '未填写'}
发货地址: ${this.formData.shipperAddress || '未填写'}

【收货信息】
目的地: ${this.formData.endCity}
收货人: ${this.formData.receiverName || '未填写'}
收货电话: ${this.formData.receiverPhone || '未填写'}
收货地址: ${this.formData.receiverAddress || '未填写'}

【货物信息】
货物名称: ${this.formData.cargoName}
重量: ${this.formData.weight}kg`;

				if (this.formData.volume) {
					submitInfo += `\n体积: ${this.formData.volume}m³`;
				}
				if (this.formData.packing) {
					submitInfo += `\n包装方式: ${this.formData.packing}`;
				}
				if (this.formData.category) {
					submitInfo += `\n货物类型: ${this.formData.category}`;
				}

				submitInfo += `\n\n【运输信息】`;
				submitInfo += `\n接货方式: ${this.formData.pickupType}`;
				submitInfo += `\n配送方式: ${this.formData.deliveryType}`;
				submitInfo += `\n回单要求: ${this.formData.receipt}`;
				submitInfo += `\n开票要求: ${this.formData.invoice}`;

				if (this.formData.vehicleReq) {
					submitInfo += `\n车辆要求: ${this.formData.vehicleReq}`;
				}
				if (this.formData.assign) {
					submitInfo += `\n指派承运商: ${this.formData.assign}`;
				}
				if (this.formData.freight) {
					submitInfo += `\n运费: ${this.formData.freight}元`;
				}
				submitInfo += `\n是否可议价: ${this.formData.negotiable ? '是' : '否'}`;

				if (this.formData.remark) {
					submitInfo += `\n\n【备注】`;
					submitInfo += `\n${this.formData.remark}`;
				}

				uni.showModal({
					title: '确认发布',
					content: submitInfo,
					confirmText: '确认发布',
					success: (res) => {
						if (res.confirm) {
							// 模拟提交成功
							uni.showToast({
								title: '发布成功',
								icon: 'success',
								success: () => {
									setTimeout(() => {
										uni.navigateBack();
									}, 1500);
								}
							});
						}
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
		padding: 20rpx 24rpx 40rpx;
	}

	/* Form Card */
	.form-card {
		background-color: #fff;
		border-radius: 20rpx;
		padding: 30rpx;
	}

	/* Form Section */
	.form-section {
		margin-bottom: 40rpx;

		&:last-child {
			margin-bottom: 0;
		}

		.section-title {
			font-size: 32rpx;
			font-weight: bold;
			color: #333;
			margin-bottom: 20rpx;
			display: block;
		}
	}

	/* Route Input Container (起止地点输入) */
	.route-input-container {
		background-color: #fff;
		border-radius: 12rpx;
		padding: 20rpx;
		border: 2rpx solid #E0E0E0;

		.route-input-row {
			display: flex;
			align-items: center;
			justify-content: space-between;
			gap: 20rpx;

			.route-input {
				flex: 1;
				background-color: #F5F5F5;
				border-radius: 8rpx;
				padding: 20rpx;
				display: flex;
				flex-direction: column;
				gap: 8rpx;
				cursor: pointer;

				.route-label {
					font-size: 24rpx;
					color: #666;
				}

				.route-value {
					font-size: 30rpx;
					color: #333;
					font-weight: 500;

					&.placeholder {
						color: #999;
					}
				}
			}

			.exchange-box {
				width: 60rpx;
				height: 60rpx;
				background-color: #F5F5F5;
				border-radius: 8rpx;
				display: flex;
				align-items: center;
				justify-content: center;
				cursor: pointer;

				.exchange-icon {
					width: 40rpx;
					height: 40rpx;
				}
			}
		}
	}

	/* Category Blocks */
	.category-blocks {
		display: flex;
		justify-content: space-between;
		margin-bottom: 30rpx;

		.cat-block {
			width: 30%;
			height: 160rpx;
			border: 2rpx solid #E0E0E0;
			border-radius: 12rpx;
			display: flex;
			flex-direction: column;
			align-items: center;
			justify-content: center;
			background-color: #fff;
			transition: all 0.3s;

			.cat-icon {
				width: 48rpx;
				height: 48rpx;
				margin-bottom: 8rpx;
			}

			.cat-title {
				font-size: 28rpx;
				font-weight: bold;
				color: #333;
				margin-bottom: 4rpx;
			}

			.cat-utils {
				font-size: 20rpx;
				color: #999;
			}

			&.active {
				border-color: #F7821B;
				background-color: #FFF3E0;

				.cat-title {
					color: #F7821B;
				}

				.cat-utils {
					color: #F7821B;
				}
			}

			&:active {
				transform: scale(0.98);
			}
		}
	}

	/* Option Group (接货方式/配送方式/开票要求) */
	.option-group {
		display: flex;
		gap: 20rpx;

		.option-btn {
			flex: 1;
			height: 70rpx;
			display: flex;
			align-items: center;
			justify-content: center;
			background-color: #F5F5F5;
			border-radius: 12rpx;
			font-size: 28rpx;
			color: #666;
			border: 2rpx solid transparent;

			&.active {
				background-color: #fff;
				color: #F7821B;
				border-color: #F7821B;
				font-weight: bold;
			}
		}
	}

	/* Input Row */
	.input-row {
		display: flex;
		justify-content: space-between;
		margin-bottom: 20rpx;

		&:last-child {
			margin-bottom: 0;
		}

		.input-item {
			flex: 1;
			background-color: #F5F5F5;
			border-radius: 12rpx;
			padding: 20rpx;
			display: flex;
			align-items: center;
			justify-content: space-between;

			&.flex-1 {
				flex: 1;
				justify-content: flex-start;
				gap: 15rpx;
			}

			.input-label {
				font-size: 26rpx;
				color: #666;
			}

			.input-value {
				font-size: 30rpx;
				color: #333;
				font-weight: 500;

				&.placeholder {
					color: #999;
				}
			}

			.input-hint {
				font-size: 22rpx;
				color: #F7821B;
			}

			.unit {
				font-size: 26rpx;
				color: #666;
				margin-left: 8rpx;
			}
		}
	}

	/* Cargo Input */
	.cargo-input {
		background-color: #F5F5F5;
		border-radius: 12rpx;
		padding: 20rpx;

		.cargo-row {
			display: flex;
			align-items: center;
			justify-content: space-between;
			margin-bottom: 12rpx;

			&:last-child {
				margin-bottom: 0;
			}

			.input-label {
				font-size: 26rpx;
				color: #666;
				width: 120rpx;
			}

			.input-value {
				flex: 1;
				font-size: 30rpx;
				color: #333;
				font-weight: 500;
				text-align: right;

				&.placeholder {
					color: #999;
				}
			}

			.unit {
				font-size: 26rpx;
				color: #666;
				margin-left: 8rpx;
			}
		}

		.cargo-hint {
			font-size: 22rpx;
			color: #F7821B;
			margin-top: 8rpx;
			display: block;
		}
	}

	/* Assign Input (指派输入) */
	.assign-input {
		background-color: #F5F5F5;
		border-radius: 12rpx;
		padding: 20rpx 24rpx;
		display: flex;
		align-items: center;
		justify-content: space-between;
		cursor: pointer;

		&:active {
			background-color: #f0f0f0;
		}

		.assign-content {
			flex: 1;
			display: flex;
			flex-direction: column;
			gap: 8rpx;

			.assign-label {
				font-size: 24rpx;
				color: #666;
			}

			.assign-value {
				font-size: 30rpx;
				color: #333;
				font-weight: 500;

				&.placeholder {
					color: #999;
				}
			}
		}
	}

	/* Textarea Item */
	.textarea-item {
		background-color: #F5F5F5;
		border-radius: 12rpx;
		padding: 20rpx;
		min-height: 120rpx;

		.input-value {
			font-size: 30rpx;
			color: #333;
			line-height: 1.6;

			&.placeholder {
				color: #999;
			}
		}
	}

	/* Toggle Switch (议价开关) */
	.toggle-switch {
		display: flex;
		align-items: center;
		justify-content: space-between;
		background-color: #F5F5F5;
		border-radius: 12rpx;
		padding: 20rpx 24rpx;
		border: 2rpx solid transparent;
		transition: all 0.3s;

		&.active {
			background-color: #FFF3E0;
			border-color: #F7821B;
		}

		.toggle-label {
			font-size: 30rpx;
			color: #333;
			font-weight: 500;
		}

		.toggle-slider {
			width: 80rpx;
			height: 44rpx;
			background-color: #E0E0E0;
			border-radius: 22rpx;
			position: relative;
			transition: background-color 0.3s;

			.toggle-thumb {
				width: 40rpx;
				height: 40rpx;
				background-color: #fff;
				border-radius: 50%;
				position: absolute;
				top: 2rpx;
				left: 2rpx;
				transition: left 0.3s;
				box-shadow: 0 2rpx 4rpx rgba(0, 0, 0, 0.2);
			}
		}

		&.active .toggle-slider {
			background-color: #F7821B;

			.toggle-thumb {
				left: 38rpx;
			}
		}
	}

	/* Modal Styles */
	.modal-overlay {
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		background-color: rgba(0, 0, 0, 0.5);
		display: flex;
		align-items: center;
		justify-content: center;
		z-index: 999;
	}

	.modal-content {
		background-color: #fff;
		border-radius: 20rpx;
		width: 90%;
		max-height: 80vh;
		overflow-y: auto;
	}

	.modal-header {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 30rpx;
		border-bottom: 1rpx solid #F0F0F0;

		.modal-title {
			font-size: 34rpx;
			font-weight: bold;
			color: #333;
		}

		.modal-close {
			font-size: 40rpx;
			color: #999;
			padding: 0 10rpx;
		}
	}

	.modal-body {
		padding: 30rpx;
	}

	.form-group {
		margin-bottom: 30rpx;

		&:last-child {
			margin-bottom: 0;
		}

		.form-label {
			font-size: 28rpx;
			color: #333;
			font-weight: bold;
			margin-bottom: 12rpx;
			display: block;
		}

		.form-input {
			background-color: #F5F5F5;
			border-radius: 12rpx;
			padding: 20rpx;
			font-size: 30rpx;
			color: #333;
			height: 70rpx;
			line-height: 70rpx;
		}

		.form-textarea {
			background-color: #F5F5F5;
			border-radius: 12rpx;
			padding: 20rpx;
			font-size: 30rpx;
			color: #333;
			line-height: 1.6;
			min-height: 150rpx;
			width: 100%;
		}

		/* 常用货物标签 */
		.common-cargo-tags {
			display: flex;
			flex-wrap: wrap;
			gap: 12rpx;

			.common-tag {
				padding: 10rpx 20rpx;
				background-color: #E8F2FF;
				border-radius: 8rpx;
				font-size: 24rpx;
				color: #2979FF;
				border: 1rpx solid #BBDBFF;

				&:active {
					background-color: #BBDBFF;
					transform: scale(0.98);
				}
			}
		}

		/* 货物类型标签 */
		.cargo-type-tags {
			display: flex;
			flex-wrap: wrap;
			gap: 12rpx;

			.type-tag {
				padding: 12rpx 24rpx;
				background-color: #F5F5F5;
				border-radius: 8rpx;
				font-size: 26rpx;
				color: #666;
				border: 2rpx solid transparent;

				&.active {
					background-color: #FFF3E0;
					color: #F7821B;
					border-color: #F7821B;
					font-weight: bold;
				}
			}
		}

		/* 包装方式标签 */
		.packing-tags {
			display: flex;
			flex-wrap: wrap;
			gap: 12rpx;

			.packing-tag {
				padding: 12rpx 24rpx;
				background-color: #F5F5F5;
				border-radius: 8rpx;
				font-size: 26rpx;
				color: #666;
				border: 2rpx solid transparent;

				&.active {
					background-color: #FFF3E0;
					color: #F7821B;
					border-color: #F7821B;
					font-weight: bold;
				}
			}
		}
	}

	.modal-footer {
		display: flex;
		padding: 30rpx;
		border-top: 1rpx solid #F0F0F0;
		gap: 20rpx;

		.modal-btn {
			flex: 1;
			height: 80rpx;
			line-height: 80rpx;
			border-radius: 40rpx;
			font-size: 32rpx;
			font-weight: 500;

			&.cancel {
				background-color: #F5F5F5;
				color: #666;
			}

			&.confirm {
				background-color: #F7821B;
				color: #fff;
			}
		}
	}

	/* Submit Section */
	.submit-section {
		margin-top: 40rpx;

		.submit-btn {
			height: 88rpx;
			line-height: 88rpx;
			background: #F7821B;
			border-radius: 44rpx;
			color: #fff;
			font-size: 34rpx;
			font-weight: 500;
			box-shadow: none;
		}
	}
</style>
