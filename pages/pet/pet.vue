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
			<view class="filter-btn">形态</view>
		</view>
		
		<view class="pet-grid">
			<view class="pet-card" v-for="i in 18" :key="i">
				<view class="pet-avatar">ddd</view>
				<view class="pet-info">
					<text class="pet-name">宠物名字</text>
					<view class="pet-tags">
						<view class="pet-tag">属性</view>
						<view class="pet-tag">属性</view>
					</view>
				</view>
			</view>
		</view>
	</view>
</template>

<script setup>
import { ref } from 'vue'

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
		gap: 20rpx;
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
		padding: 10rpx;
		gap: 10rpx;
		.pet-card {
			height: 380rpx;
			width: 195rpx;
			background: #d3d3d3;
			border-radius: 15rpx;
			padding: 20rpx;
			display: flex;
			flex-direction: column;
			gap: 15rpx;
			.pet-avatar {
				width: 100%;
				height: 300rpx;
				background: #d3d3d3;
				border-radius: 15rpx;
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
					}
				}
			}
		}
	}
}
</style>
