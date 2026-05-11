<template>
	<view class="container">
		<view class="header">
			<view class="back-btn" @click="goBack">
				<text class="back-icon">←</text>
			</view>
			<text class="title">宠物</text>
			<view class="menu-btn">
				<text class="menu-icon">⋮</text>
			</view>
		</view>
		
		<view class="filter-bar">
			<view class="search-box">
				<text class="search-icon">🔍</text>
				<input class="search-input" v-model="searchKeyword" placeholder="搜索宠物名字" @confirm="handleSearch" @input="handleInput" />
			</view>
			<view class="filter-btn" @click="showClassifyPicker = true">
				{{ selectedClassify ? selectedClassify.name : '属性' }}
			</view>
		</view>
		
		<view class="pet-grid">
			<view class="pet-card" v-for="item in filteredPetList" :key="item._id" @click="goToPetDetail(item)">
				<view class="pet-avatar">
					<image :src="item.picurl" mode="aspectFit"></image>
				</view>
				<view class="pet-info">
					<text class="pet-name">{{ item.cwname }}</text>
					<view class="pet-tags">
					<view class="pet-tag" v-if="!item.Fsxid[0].picurl">
						<image :src="item.classid[0].picurl" mode="aspectFill"></image>
					</view>
					<template v-else>
						<view class="pet-tag">
							<image :src="item.classid[0].picurl" mode="aspectFill"></image>
						</view>
						<view class="pet-tag">
							<image :src="item.Fsxid[0].picurl" mode="aspectFill"></image>
						</view>
					</template>
				</view>
				</view>
			</view>
		</view>
		
		<!-- 属性选择弹窗 -->
		<view class="picker-mask" v-if="showClassifyPicker" @click="showClassifyPicker = false">
			<view class="picker-container" @click.stop>
				<view class="picker-header">
					<text class="picker-cancel" @click="showClassifyPicker = false">取消</text>
					<text class="picker-title">选择属性</text>
					<text class="picker-confirm" @click="confirmClassify">确定</text>
				</view>
				<scroll-view class="picker-scroll" scroll-y>
					<view class="picker-option" 
						v-for="item in classifyList" 
						:key="item._id"
						:class="{ active: tempSelectedClassify?._id === item._id }"
						@click="selectClassify(item)">
						<image class="option-icon" :src="item.picurl" mode="aspectFit" v-if="item.picurl"></image>
						<text class="option-name">{{ item.name }}</text>
					</view>
				</scroll-view>
			</view>
		</view>
		
		<view class="loading-tip" v-if="classifyLoading">
			<text>加载属性中...</text>
		</view>
	</view>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { onReachBottom } from '@dcloudio/uni-app'
import { showToast } from '../../utils/common';

const petListData = ref([]);
const allPetList = ref([]);
const cloudPet = uniCloud.importObject("client-bizhi-classify");
const page = ref(1);
const pageSize = 12;
const loading = ref(false);
const hasMore = ref(true);
const searchKeyword = ref('');
const allDataLoaded = ref(false);

// 属性筛选相关
const classifyList = ref([]);
const classifyLoading = ref(false);
const showClassifyPicker = ref(false);
const selectedClassify = ref(null);
const tempSelectedClassify = ref(null);
let classifyWatcher = null;
let debounceTimer = null;

// 筛选后的宠物列表
const filteredPetList = computed(() => {
	let result = searchKeyword.value.trim() ? allPetList.value : petListData.value;
	
	// 按属性筛选
	if (selectedClassify.value) {
		result = result.filter(item => {
			const hasClassId = item.classid && item.classid.some(c => c._id === selectedClassify.value._id);
			const hasFsxId = item.Fsxid && item.Fsxid.some(f => f._id === selectedClassify.value._id);
			return hasClassId || hasFsxId;
		});
	}
	
	// 按名称搜索
	if (searchKeyword.value.trim()) {
		result = result.filter(item => 
			item.cwname && item.cwname.includes(searchKeyword.value.trim())
		);
	}
	
	return result;
});

// 获取属性列表
const getClassifyList = async () => {
	classifyLoading.value = true;
	try {
		let { errCode, data } = await cloudPet.getClassifyList();
		if (errCode === 0) {
			classifyList.value = data || [];
			// 本地缓存
			uni.setStorageSync('classifyList', {
				data: classifyList.value,
				timestamp: Date.now()
			});
		}
	} catch (e) {
		console.error(e);
		showToast({ title: '加载属性失败' });
		// 尝试从缓存加载
		tryLoadCachedClassify();
	} finally {
		classifyLoading.value = false;
	}
}

// 尝试从缓存加载属性
const tryLoadCachedClassify = () => {
	try {
		const cached = uni.getStorageSync('classifyList');
		if (cached && cached.data) {
			classifyList.value = cached.data;
		}
	} catch (e) {
		console.error(e);
	}
}

// 监听属性数据库变化
const watchClassifyDB = () => {
	try {
		const db = uniCloud.database();
		classifyWatcher = db.collection('xxm-bizhi-classify').watch({
			onChange: (snapshot) => {
				if (snapshot.docChanges) {
					getClassifyList();
				}
			},
			onError: (error) => {
				console.error('属性监听失败:', error);
			}
		});
	} catch (e) {
		console.error('监听数据库失败:', e);
	}
}

// 获取宠物列表
const getPetList = async (isLoadMore = false) => {
	if (loading.value || !hasMore.value) return;
	loading.value = true;
	try {
		let { errCode, errMsg, data } = await cloudPet.list({
			page: page.value,
			pageSize: pageSize,
			classid: selectedClassify.value?._id || ''
		});
		if (errCode !== 0) {
			showToast({ title: errMsg });
			return;
		}
		if (isLoadMore) {
			petListData.value = [...petListData.value, ...data];
			allPetList.value = [...allPetList.value, ...data];
		} else {
			petListData.value = data;
			allPetList.value = data;
		}
		if (data.length < pageSize) {
			hasMore.value = false;
		}
	} catch (e) {
		console.error(e);
	} finally {
		loading.value = false;
	}
}

const loadAllPets = async () => {
	if (allDataLoaded.value || loading.value) return;
	loading.value = true;
	let currentPage = 1;
	let allData = [];
	let hasMoreData = true;
	
	try {
		while (hasMoreData) {
			let { errCode, data } = await cloudPet.list({
				page: currentPage,
				pageSize: 100,
				classid: selectedClassify.value?._id || ''
			});
			if (errCode === 0 && data && data.length > 0) {
				allData = [...allData, ...data];
				if (data.length < 100) {
					hasMoreData = false;
				} else {
					currentPage++;
				}
			} else {
				hasMoreData = false;
			}
		}
		allPetList.value = allData;
		allDataLoaded.value = true;
	} catch (e) {
		console.error(e);
	} finally {
		loading.value = false;
	}
}

// 选择属性
const selectClassify = (item) => {
	tempSelectedClassify.value = item;
}

// 确认选择属性
const confirmClassify = () => {
	selectedClassify.value = tempSelectedClassify.value;
	showClassifyPicker.value = false;
	// 重置分页并重新加载
	resetAndReload();
}

// 重置并重新加载
const resetAndReload = () => {
	page.value = 1;
	hasMore.value = true;
	allDataLoaded.value = false;
	getPetList(false);
	if (searchKeyword.value.trim()) {
		loadAllPets();
	}
}

// 防抖处理输入
const debouncedLoadAll = () => {
	if (debounceTimer) {
		clearTimeout(debounceTimer);
	}
	debounceTimer = setTimeout(() => {
		if (searchKeyword.value.trim() && !allDataLoaded.value) {
			loadAllPets();
		}
	}, 300);
}

const goBack = () => {
	uni.navigateTo({
		url: '/pages/index/index'
	})
}

const goToPetDetail = (item) => {
	uni.navigateTo({
		url: `/pages/pet/petdata/petdata?id=${item._id}`
	})
}

const handleSearch = () => {
	if (searchKeyword.value.trim()) {
		showToast({ title: `正在搜索: ${searchKeyword.value}` });
	}
}

const handleInput = () => {
	debouncedLoadAll();
}

onMounted(() => {
	// 尝试从缓存加载属性
	tryLoadCachedClassify();
	getClassifyList();
	getPetList();
	watchClassifyDB();
});

onUnmounted(() => {
	if (classifyWatcher) {
		classifyWatcher.close();
	}
	if (debounceTimer) {
		clearTimeout(debounceTimer);
	}
});

onReachBottom(() => {
	if (!loading.value && hasMore.value && !searchKeyword.value.trim()) {
		page.value++;
		getPetList(true);
	}
});
</script>

<style lang="scss" scoped>
.container {
	min-height: 100vh;
	background: #fff;
	display: flex;
	flex-direction: column;
	
	.header {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 30rpx;
		
		.back-btn,
		.menu-btn {
			width: 80rpx;
			display: flex;
			justify-content: center;
		}
		
		.back-icon,
		.menu-icon {
			font-size: 48rpx;
			font-weight: bold;
		}
		
		.title {
			font-size: 36rpx;
			font-weight: bold;
		}
	}

	.filter-bar {
		display: flex;
		align-items: center;
		padding: 0 30rpx 30rpx;
		gap: 40rpx;
		
		.search-box {
			flex: 1;
			height: 80rpx;
			background: #d3d3d3;
			border-radius: 40rpx;
			display: flex;
			align-items: center;
			padding: 0 30rpx;
			gap: 15rpx;
			
			.search-icon {
				font-size: 32rpx;
			}
			
			.search-input {
				flex: 1;
				height: 100%;
				font-size: 28rpx;
			}
		}
		
		.filter-btn {
			padding: 15rpx 40rpx;
			background: #d3d3d3;
			border-radius: 40rpx;
			font-size: 28rpx;
		}
	}

	.pet-grid {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		padding: 8rpx;
		gap: 10rpx;
		
		.pet-card {
			height: 380rpx;
			width: 214rpx;
			background: #d3d3d3;
			border-radius: 15rpx;
			padding: 10rpx;
			display: flex;
			flex-direction: column;
			gap: 10rpx;
			
			.pet-avatar {
				width: 100%;
				height: 100%;
				background: #d3d3d3;
				border-radius: 15rpx;
				overflow: hidden;
				
				image {
					width: 100%;
					height: 100%;
				}
			}

			.pet-info {
				.pet-name {
					display: block;
					text-align: center;
					font-size: 28rpx;
					font-weight: bold;
					margin-bottom: 10rpx;
					background: rgba(255, 255, 255, 0.5);
					padding: 10rpx;
					border-radius: 30rpx;
				}

				.pet-tags {
					display: flex;
					justify-content: center;
					gap: 20rpx;
					
					.pet-tag {
						width: 60rpx;
						height: 60rpx;
						background: rgba(255, 255, 255, 0.7);
						border-radius: 50%;
						font-size: 20rpx;
						display: flex;
						align-items: center;
						justify-content: center;
						overflow: hidden;
						
						image {
							width: 100%;
							height: 100%;
						}
					}
				}
			}
		}
	}
	
	// 属性选择器样式
	.picker-mask {
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		background: rgba(0, 0, 0, 0.5);
		z-index: 1000;
		display: flex;
		align-items: flex-end;
		
		.picker-container {
			width: 100%;
			background: #fff;
			border-radius: 30rpx 30rpx 0 0;
			max-height: 70vh;
			
			.picker-header {
				display: flex;
				align-items: center;
				justify-content: space-between;
				padding: 30rpx;
				border-bottom: 1rpx solid #eee;
				
				.picker-cancel,
				.picker-confirm {
					font-size: 28rpx;
					color: #007aff;
				}
				
				.picker-title {
					font-size: 32rpx;
					font-weight: bold;
				}
			}
			
			.picker-scroll {
				max-height: 50vh;
				
				.picker-option {
					display: flex;
					align-items: center;
					padding: 25rpx 30rpx;
					border-bottom: 1rpx solid #f5f5f5;
					
					&.active {
						background: #e3f2fd;
					}
					
					.option-icon {
						width: 50rpx;
						height: 50rpx;
						margin-right: 20rpx;
						border-radius: 50%;
					}
					
					.option-name {
						font-size: 28rpx;
						color: #333;
					}
				}
			}
		}
	}
	
	.loading-tip {
		position: fixed;
		top: 50%;
		left: 50%;
		transform: translate(-50%, -50%);
		background: rgba(0, 0, 0, 0.7);
		color: #fff;
		padding: 20rpx 40rpx;
		border-radius: 10rpx;
		font-size: 28rpx;
		z-index: 999;
	}
}
</style>