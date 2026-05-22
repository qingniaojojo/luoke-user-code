<template>
	<view class="container">
		<view class="nav-bar">
			<view class="nav-back" @click="goBack">
				<text class="nav-back-icon">‹</text>
			</view>
			<view class="nav-title">技能</view>
			<view class="nav-more">
				<text class="nav-more-icon">⋮</text>
			</view>
		</view>
		
		<view class="search-area">
			<view class="search-box">
				<text class="search-icon">🔍</text>
				<input class="search-input" v-model="searchKeyword" placeholder="搜索" />
			</view>
		</view>
		
		<view class="skill-list">
			<view class="skill-item" v-for="item in filteredSkillList" :key="item._id">
				<image class="skill-icon" :src="item.picurl" mode="aspectFill" v-if="item.picurl"></image>
				<view class="skill-icon-box" v-else></view>
				<view class="skill-info">
					<view class="skill-top">
						<image class="skill-tag-img" :src="item.classify?.picurl" mode="aspectFit" v-if="item.classify?.picurl"></image>
						<view class="skill-name">{{ item.name || '技能名称' }}</view>
						<view class="skill-stars">
							<text class="star">★</text>
						</view>
						<view class="skill-pp">{{ item.cost || 0 }}</view>
						<view class="skill-power" v-if="item.power">
							<text class="power-label">威力</text>
							<text class="power-value">{{ item.power }}</text>
						</view>
					</view>
					<view class="skill-desc">{{ item.description || '技能详情描述XXXXXX' }}</view>
				</view>
			</view>
			
			<view class="loading-tip" v-if="loading">
				<text>加载中...</text>
			</view>
			<view class="no-more-tip" v-if="!hasMore && skillList.length > 0">
				<text>没有更多了</text>
			</view>
		</view>
	</view>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { onReachBottom } from '@dcloudio/uni-app'

const cloudPet = uniCloud.importObject('client-bizhi-classify')

const searchKeyword = ref('')
const skillList = ref([])
const allSkillList = ref([])
const page = ref(1)
const pageSize = 12
const loading = ref(false)
const hasMore = ref(true)

const filteredSkillList = computed(() => {
	if (!searchKeyword.value.trim()) {
		return skillList.value
	}
	return skillList.value.filter(item => 
		item.name && item.name.includes(searchKeyword.value.trim())
	)
})

const goBack = () => {
	uni.navigateBack()
}

const loadSkillList = async (isRefresh = false) => {
	if (loading.value) return
	loading.value = true
	
	try {
		if (isRefresh) {
			page.value = 1
		}
		
		let result = await cloudPet.getSkillList({
			page: page.value,
			pageSize: pageSize
		})
		
		console.log('技能数据:', result)
		
		if (result.data) {
			let newSkills = result.data
			
			if (isRefresh) {
				skillList.value = newSkills
				allSkillList.value = newSkills
			} else {
				skillList.value = [...skillList.value, ...newSkills]
				allSkillList.value = [...allSkillList.value, ...newSkills]
			}
			
			hasMore.value = result.data.length >= pageSize
		}
	} catch (e) {
		console.error(e)
		uni.showToast({
			title: '加载失败',
			icon: 'none'
		})
	} finally {
		loading.value = false
	}
}

const loadMore = () => {
	if (hasMore.value && !loading.value) {
		page.value++
		loadSkillList(false)
	}
}

onReachBottom(() => {
	loadMore()
})

onMounted(() => {
	loadSkillList(true)
})
</script>

<style lang="scss" scoped>
.container {
	min-height: 100vh;
	background: #f5f5f5;
	display: flex;
	flex-direction: column;
}

.nav-bar {
	display: flex;
	align-items: center;
	justify-content: space-between;
	padding: 20rpx 30rpx;
	padding-top: calc(20rpx + env(safe-area-inset-top));
	background: #f5f5f5;
	
	.nav-back,
	.nav-more {
		width: 80rpx;
		height: 80rpx;
		display: flex;
		align-items: center;
		justify-content: center;
		
		.nav-back-icon,
		.nav-more-icon {
			font-size: 60rpx;
			font-weight: bold;
		}
	}
	
	.nav-title {
		font-size: 36rpx;
		font-weight: bold;
	}
}

.search-area {
	padding: 20rpx 30rpx;
	
	.search-box {
		display: flex;
		align-items: center;
		background: #fff;
		border-radius: 60rpx;
		padding: 20rpx 40rpx;
		gap: 20rpx;
		
		.search-icon {
			font-size: 36rpx;
		}
		
		.search-input {
			flex: 1;
			font-size: 28rpx;
		}
	}
}

.skill-list {
	padding: 20rpx 0;
	padding-bottom: calc(20rpx + env(safe-area-inset-bottom));
	.skill-item {
		display: flex;
		gap: 12rpx;
		background: #fff;
		border-radius: 12rpx;
		padding: 16rpx;
		margin: 0 20rpx 20rpx 20rpx;
		
		.skill-icon,
		.skill-icon-box {
			width: 160rpx;
			height: 160rpx;
			background: #d3d3d3;
			border-radius: 12rpx;
			flex-shrink: 0;
		}
		
		.skill-icon {
			background: transparent;
		}
		
		.skill-info {
			flex: 1;
			display: flex;
			flex-direction: column;
			gap: 12rpx;
			
			.skill-top {
				display: flex;
				align-items: center;
				gap: 12rpx;
				flex-wrap: wrap;
				
				.skill-tag-img {
					width: 48rpx;
					height: 48rpx;
					flex-shrink: 0;
				}
				
				.skill-name {
					font-size: 24rpx;
					font-weight: bold;
					flex: 1;
				}
				
				.skill-stars {
					display: flex;
					gap: 4rpx;
					
					.star {
						font-size: 24rpx;
						color: #ffd700;
					}
				}
				
				.skill-pp {
					background: #d3d3d3;
					padding: 4rpx 12rpx;
					border-radius: 8rpx;
					font-size: 20rpx;
					min-width: 64rpx;
					text-align: center;
				}
				
				.skill-power {
					background: #d3d3d3;
					padding: 4rpx 12rpx;
					border-radius: 8rpx;
					font-size: 20rpx;
					display: flex;
					align-items: center;
					gap: 4rpx;
					
					.power-label {
						font-size: 18rpx;
					}
					
					.power-value {
						font-size: 20rpx;
						font-weight: bold;
					}
				}
			}
			
			.skill-desc {
				font-size: 22rpx;
				color: #666;
			}
		}
	}
	
	.loading-tip,
	.no-more-tip {
		text-align: center;
		padding: 30rpx;
		color: #999;
		font-size: 26rpx;
	}
}
</style>
