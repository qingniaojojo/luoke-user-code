<template>
	<view class="container">
		<swiper class="banner-area" :indicator-dots="true" :autoplay="true" :interval="3000" :duration="500" :circular="true">
			<swiper-item v-for="(item, index) in bannerList" :key="index" @click="handleBannerClick(item)">
				<image class="banner-item" :src="item.picurl" mode="aspectFill"></image>
			</swiper-item>
		</swiper>
		
		<view class="nav-section">
			<view class="nav-row">
				<view class="nav-item" @click="goToPet">
					<view class="nav-icon"></view>
					<text class="nav-text">宠物</text>
				</view>
				<view class="nav-item" @click="goToSkill">
					<view class="nav-icon"></view>
					<text class="nav-text">技能</text>
				</view>
				<view class="nav-item" @click="showComingSoon">
					<view class="nav-icon"></view>
					<text class="nav-text">道具</text>
				</view>
			</view>
			<view class="nav-row">
				<view class="nav-item" @click="showComingSoon">
					<view class="nav-icon"></view>
					<text class="nav-text">克制</text>
				</view>
				<view class="nav-item" @click="showComingSoon">
					<view class="nav-icon"></view>
					<text class="nav-text">性格</text>
				</view>
				<view class="nav-item" @click="showComingSoon">
					<view class="nav-icon"></view>
					<text class="nav-text">更多</text>
				</view>
			</view>
		</view>
		
		<view class="tab-bar">
			<view class="tab-item active">
				<image class="tab-icon" src="/static/home-icon.png" mode="aspectFit"></image>
			</view>
			<view class="tab-item" @click="goToUserCenter">
				<image class="tab-icon" src="/static/user-icon.png" mode="aspectFit"></image>
			</view>
		</view>
	</view>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { store, mutations } from '@/uni_modules/uni-id-pages/common/store.js'

const bannerList = ref([]);
const bannerCloudObj = uniCloud.importObject("client-activity-banner", {customUI: true});

const getBannerList = async () => {
	try {
		let { errCode, errMsg, data } = await bannerCloudObj.list();
		if (errCode === 0) {
			bannerList.value = data || [];
		}
	} catch (err) {
		console.error(err);
	}
}

const handleBannerClick = (item) => {
	if (item.target === 'self' && item.url) {
		uni.navigateTo({
			url: item.url
		})
	} else if (item.target === 'miniprogram' && item.appid) {
		uni.navigateToMiniProgram({
			appId: item.appid,
			path: item.url || ''
		})
	}
}

const goToPet = () => {
	uni.navigateTo({
		url: '/pages/pet/pet'
	})
}
const goToSkill = () => {
	uni.navigateTo({
		url: '/pages/skills/skill'
	})
}
const showComingSoon = () => {
	uni.showToast({
		title: '尽情期待',
		icon: 'none',
		duration: 1000
	})
}

const goToUserCenter = async () => {
	if (!store.userInfo._id) {
		uni.navigateTo({
			url: '/uni_modules/uni-id-pages/pages/login/login-withoutpwd'
		})
	} else {
		uni.navigateTo({
			url: '/uni_modules/uni-id-pages/pages/userinfo/userinfo?showLoginManage=true'
		})
	}
}

onMounted(() => {
	getBannerList();
	mutations.updateUserInfo();
})
</script>

<style lang="scss" scoped>
.container {
	min-height: 100vh;
	background: #fff;
	display: flex;
	flex-direction: column;
	padding: 40rpx 30rpx;
	.banner-area {
		width: 100%;
		height: 400rpx;
		border-radius: 20rpx;
		margin-bottom: 80rpx;
		overflow: hidden;
		.banner-item {
			width: 100%;
			height: 100%;
		}
	}

	.nav-section {
		display: flex;
		flex-direction: column;
		gap: 60rpx;
		.nav-row {
			display: flex;
			justify-content: space-around;
			.nav-item {
				display: flex;
				flex-direction: column;
				align-items: center;
				gap: 20rpx;
				.nav-icon {
					width: 160rpx;
					height: 160rpx;
					background: #d3d3d3;
					border-radius: 40rpx;
				}
				.nav-text {
					font-size: 28rpx;
					font-weight: bold;
					color: #000;
				}
			}
		}
	}

	.tab-bar {
		position: fixed;
		bottom: 0;
		left: 0;
		right: 0;
		background: #d3d3d3;
		display: flex;
		justify-content: space-around;
		padding: 20rpx 0;
		padding-bottom: calc(20rpx + env(safe-area-inset-bottom));
		.tab-item {
			padding: 10rpx 40rpx;
			.tab-icon {
				font-size: 50rpx;
				width: 50rpx;
				height: 50rpx;
			}
		}
	}
}
</style>
