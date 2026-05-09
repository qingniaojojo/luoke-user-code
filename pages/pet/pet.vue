<template>
	<view class="container">
		<!-- 页面头部区域：返回按钮、标题、菜单按钮 -->
		<view class="header">
			<view class="back-btn" @click="goBack">
				<text class="back-icon">←</text>
			</view>
			<text class="title">宠物</text>
			<view class="menu-btn">
				<text class="menu-icon">⋮</text>
			</view>
		</view>
		
		<!-- 搜索和筛选栏：搜索框、属性筛选按钮 -->
		<view class="filter-bar">
			<view class="search-box">
				<text class="search-icon">🔍</text>
				<input class="search-input" v-model="searchKeyword" placeholder="搜索宠物名字" @confirm="handleSearch" @input="handleInput" />
			</view>
			<view class="filter-btn">属性</view>
		</view>
		
		<!-- 宠物网格列表：展示筛选后的宠物卡片 -->
		<view class="pet-grid">
			<view class="pet-card" v-for="item in filteredPetList" :key="item._id">
				<!-- 宠物头像区域 -->
				<view class="pet-avatar">
					<image :src="item.picurl" mode="aspectFit"></image>
				</view>
				<!-- 宠物信息区域：名字、属性标签 -->
				<view class="pet-info">
					<text class="pet-name">{{ item.cwname }}</text>
					<view class="pet-tags">
					<!-- 单属性标签（仅主属性） -->
					<view class="pet-tag" v-if="!item.Fsxid[0].picurl">
						<image :src="item.classid[0].picurl" mode="aspectFill"></image>
					</view>
					<!-- 双属性标签（主属性+副属性） -->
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
	</view>
</template>

<script setup>
import { ref, computed } from 'vue'
import { onReachBottom } from '@dcloudio/uni-app'
import { showToast } from '../../utils/common';

// ==================== 数据定义区域 ====================
const petListData = ref([]); // 宠物列表原始数据
const cloudPet = uniCloud.importObject("client-bizhi-classify"); // 云函数对象
const page = ref(1); // 当前页码
const pageSize = 12; // 每页显示数量
const loading = ref(false); // 加载中状态
const hasMore = ref(true); // 是否还有更多数据
const searchKeyword = ref(''); // 搜索关键词

// ==================== 计算属性区域 ====================
// 过滤后的宠物列表：根据搜索关键词实时筛选
const filteredPetList = computed(() => {
	if (!searchKeyword.value.trim()) {
		return petListData.value;
	}
	return petListData.value.filter(item => 
		item.cwname && item.cwname.includes(searchKeyword.value.trim())
	);
});

// ==================== 数据获取区域 ====================
// 获取宠物列表
const getPetList = async (isLoadMore = false) => {
	if (loading.value || !hasMore.value) return;
	loading.value = true;
	try {
		let { errCode, errMsg, data } = await cloudPet.list({
			page: page.value,
			pageSize: pageSize
		});
		if (errCode !== 0) {
			showToast({ title: errMsg });
			return;
		}
		if (isLoadMore) {
			petListData.value = [...petListData.value, ...data];
		} else {
			petListData.value = data;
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
getPetList(); // 页面初始化时加载数据

// ==================== 生命周期事件 ====================
// 触底加载更多数据
onReachBottom(() => {
	if (!loading.value && hasMore.value) {
		page.value++;
		getPetList(true);
	}
});

// ==================== 事件处理区域 ====================
// 返回首页
const goBack = () => {
	uni.navigateTo({
		url: '/pages/index/index'
	})
}

// 回车搜索
const handleSearch = () => {
	if (searchKeyword.value.trim()) {
		showToast({ title: `正在搜索: ${searchKeyword.value}` });
	}
}

// 输入框输入事件
const handleInput = () => {
}
</script>

<style lang="scss" scoped>
// 容器样式：全屏高度、白色背景、垂直布局
.container {
	min-height: 100vh;
	background: #fff;
	display: flex;
	flex-direction: column;
	
	// 头部区域样式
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

	// 搜索筛选栏样式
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

	// 宠物网格布局样式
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
}
</style>
