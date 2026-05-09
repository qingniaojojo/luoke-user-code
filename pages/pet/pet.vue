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
			</view>
			<view class="filter-btn">属性</view>
		</view>
		
		<view class="pet-grid">
			<view class="pet-card" v-for="item in petListData" :key="item._id">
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
	</view>
</template>

<script setup>
import { ref } from 'vue'
import { onReachBottom } from '@dcloudio/uni-app'
import { showToast } from '../../utils/common';
const petListData = ref([]);
const cloudPet = uniCloud.importObject("client-bizhi-classify");
const page = ref(1);
const pageSize = 12;
const loading = ref(false);
const hasMore = ref(true);

// 获取宠物列表我
const getPetList = async (isLoadMore = false) => {//isLoadMore 是否加载更多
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
		console.log('返回数据:', data, '长度:', data.length);
	} catch (e) {
		console.error(e);
	} finally {
		loading.value = false;
	}
}
getPetList();

// 触底加载更多
onReachBottom(() => {
	if (!loading.value && hasMore.value) {
		page.value++;
		getPetList(true);
	}
});

// 返回首页
const goBack = () => {
	uni.navigateTo({
		url: '/pages/index/index'
	})
}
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
			.search-icon {
				font-size: 32rpx;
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
}
</style>
