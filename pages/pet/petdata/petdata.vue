<template>
	<view class="container">
		<view class="header">
			<view class="back-btn" @click="goBack">
				<text class="back-icon">←</text>
			</view>
			<text class="title">{{ petInfo.cwname || '宠物详情' }}</text>
			<view class="menu-btn">
				<text class="menu-icon">⋮</text>
			</view>
		</view>
		
		<view class="content">
			<view class="top-section">
				<view class="pet-image">
					<image :src="petInfo.picurl || ''" mode="aspectFit"></image>
					<view class="pet-info-bottom" v-if="petInfo.sort !== undefined">
						<text class="sort-label">序列号:</text>
						<text class="sort-value">{{ petInfo.sort }}</text>
					</view>
				</view>
				<view class="radar-section">
					<canvas canvas-id="radarCanvas" class="radar-canvas"></canvas>
					<view class="total-value">
						<text class="total-label">总值：</text>
						<text class="total-num">{{ totalValue }}</text>
					</view>
				</view>
			</view>
			
			<view class="pet-attrs">
				<view class="section-title">特性</view>
				<view class="trait-card">
					<view class="trait-image">
						<image :src="petInfo.txzimg || ''" mode="aspectFit" v-if="petInfo.txzimg"></image>
					</view>
					<view class="trait-content">
						<text class="trait-name">特性</text>
						<text class="trait-desc">{{ petInfo.description || '暂无特性描述' }}</text>
					</view>
				</view>
			</view>
			
			<view class="skills-section">
				<view class="section-title">推荐技能</view>
				<view class="skill-card" v-for="(skill, index) in skillList" :key="index">
					<view class="skill-icon">
						<image :src="skill.picurl || ''" mode="aspectFill" v-if="skill.picurl"></image>
					</view>
					<view class="skill-info">
						<view class="skill-header">
							<view class="skill-type" v-if="skill.classid && skill.classid.length > 0">
								<image :src="skill.classid[0].picurl" mode="aspectFit" v-if="skill.classid[0].picurl"></image>
							</view>
							<text class="skill-name">{{ skill.jnmc || '技能名称' }}</text>
							<view class="skill-stars">
								<text v-for="i in getStarCount(skill.pp)" :key="i">★</text>
							</view>
							<text class="skill-pp">PP {{ skill.pp || 0 }}</text>
						</view>
						<view class="skill-desc">{{ skill.jnms || '技能描述' }}</view>
					</view>
				</view>
			</view>
		</view>
	</view>
</template>

<script setup>
import { ref, onMounted, nextTick } from 'vue'
import { showToast } from '../../../utils/common';

const petId = ref('');
const petInfo = ref({});
const skillList = ref([]);
const radarData = ref([
	{ label: '物攻', value: 100 },
	{ label: '物防', value: 100 },
	{ label: '魔攻', value: 100 },
	{ label: '魔防', value: 100 },
	{ label: '速度', value: 100 },
	{ label: '精力', value: 100 }
]);
const totalValue = ref(600);

const getStarCount = (pp) => {
	return Math.min(pp || 0, 10);
};

const cloudPet = uniCloud.importObject("client-bizhi-classify");

const getPetDetail = async (id) => {
	try {
		let { errCode, errMsg, data } = await cloudPet.get({ id: id });
		if (errCode !== 0) {
			showToast({ title: errMsg });
			return;
		}
		petInfo.value = data || {};
		if (data.wuli && data.wuli.length > 0) {
			radarData.value = [
				{ label: '物攻', value: data.wuli[0].wugong || 0 },
				{ label: '物防', value: data.wuli[0].wufang || 0 },
				{ label: '魔攻', value: data.wuli[0].mogong || 0 },
				{ label: '魔防', value: data.wuli[0].mofang || 0 },
				{ label: '速度', value: data.wuli[0].sudu || 0 },
				{ label: '精力', value: data.wuli[0].jingli || 0 }
			];
			totalValue.value = radarData.value.reduce((sum, item) => sum + item.value, 0);
		}
		skillList.value = data.jineng || [];
		await nextTick();
		setTimeout(() => {
			drawRadar();
		}, 300);
	} catch (e) {
		console.error(e);
	}
};

const drawRadar = () => {
	const ctx = uni.createCanvasContext('radarCanvas');
	const systemInfo = uni.getSystemInfoSync();
	const canvasWidthPx = uni.upx2px(280);
	const canvasHeightPx = uni.upx2px(280);
	const width = canvasWidthPx;
	const height = canvasHeightPx;
	const centerX = width / 2;
	const centerY = height / 2;
	const radius = Math.min(width, height) / 3.3;
	const count = 6;
	
	ctx.clearRect(0, 0, width, height);
	
	for (let i = 5; i > 0; i--) {
		ctx.beginPath();
		for (let j = 0; j < count; j++) {
			const angle = (Math.PI * 2 * j) / count - Math.PI / 2;
			const x = centerX + (radius * i / 5) * Math.cos(angle);
			const y = centerY + (radius * i / 5) * Math.sin(angle);
			if (j === 0) {
				ctx.moveTo(x, y);
			} else {
				ctx.lineTo(x, y);
			}
		}
		ctx.closePath();
		ctx.setStrokeStyle('#ddd');
		ctx.setLineWidth(1);
		ctx.stroke();
	}
	
	for (let i = 0; i < count; i++) {
		const angle = (Math.PI * 2 * i) / count - Math.PI / 2;
		const x = centerX + radius * Math.cos(angle);
		const y = centerY + radius * Math.sin(angle);
		ctx.beginPath();
		ctx.moveTo(centerX, centerY);
		ctx.lineTo(x, y);
		ctx.setStrokeStyle('#ddd');
		ctx.setLineWidth(1);
		ctx.stroke();
		
		const labelX = centerX + (radius + 22) * Math.cos(angle);
		const labelY = centerY + (radius + 22) * Math.sin(angle);
		ctx.setFillStyle('#333');
		ctx.setFontSize(12);
		ctx.setTextAlign('center');
		ctx.setTextBaseline('middle');
		ctx.fillText(radarData.value[i].label, labelX, labelY);
		ctx.setFontSize(12);
		ctx.fillText(radarData.value[i].value, labelX, labelY + 13);
	}
	
	ctx.beginPath();
	for (let i = 0; i < count; i++) {
		const angle = (Math.PI * 2 * i) / count - Math.PI / 2;
		const value = radarData.value[i].value;
		const maxValue = 210;
		const x = centerX + (radius * Math.min(value, maxValue) / maxValue) * Math.cos(angle);
		const y = centerY + (radius * Math.min(value, maxValue) / maxValue) * Math.sin(angle);
		if (i === 0) {
			ctx.moveTo(x, y);
		} else {
			ctx.lineTo(x, y);
		}
	}
	ctx.closePath();
	ctx.setFillStyle('rgba(100, 150, 255, 0.4)');
	ctx.fill();
	ctx.setStrokeStyle('rgba(100, 150, 255, 0.8)');
	ctx.setLineWidth(2);
	ctx.stroke();
	
	ctx.draw();
};

const goBack = () => {
	uni.navigateBack();
};

onMounted(() => {
	const pages = getCurrentPages();
	const currentPage = pages[pages.length - 1];
	const options = currentPage.options;
	if (options.id) {
		petId.value = options.id;
		getPetDetail(options.id);
	} else {
		setTimeout(() => {
			drawRadar();
		}, 300);
	}
});
</script>

<style lang="scss" scoped>
.container {
	min-height: 100vh;
	background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
	display: flex;
	flex-direction: column;
	
	.header {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 30rpx;
		background: rgba(255, 255, 255, 0.8);
		backdrop-filter: blur(10px);
		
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

	.content {
		flex: 1;
		padding: 30rpx;
		display: flex;
		flex-direction: column;
		gap: 30rpx;
		
		.top-section {
			display: flex;
			gap: 10rpx;
			
			.pet-image {
				flex: 1;
				height: 400rpx;
				background: linear-gradient(145deg, #ffffff, #e6e6e6);
				border-radius: 20rpx;
				display: flex;
				flex-direction: column;
				align-items: center;
				justify-content: center;
				overflow: hidden;
				box-shadow: 0 8rpx 20rpx rgba(0, 0, 0, 0.1);
				
				image {
					width: 90%;
					height: 80%;
				}
				
				.pet-info-bottom {
					padding: 10rpx 20rpx;
					display: flex;
					align-items: center;
					gap: 8rpx;
					
					.sort-label {
						font-size: 24rpx;
						color: #666;
					}
					
					.sort-value {
						font-size: 28rpx;
						font-weight: bold;
						color: #6496ff;
					}
				}
			}
			
			.radar-section {
				flex: 1;
				height: 400rpx;
				background: linear-gradient(145deg, #ffffff, #e6e6e6);
				border-radius: 10rpx;
				display: flex;
				flex-direction: column;
				align-items: center;
				justify-content: center;
				padding: 10rpx;
				box-shadow: 0 8rpx 20rpx rgba(0, 0, 0, 0.1);
				
				.radar-canvas {
					width: 300rpx;
					height: 300rpx;
					display: block;
				}
				
				.total-value {
					margin-top: 5rpx;
					font-size: 26rpx;
					color: #666;
					font-weight: 500;
					
					.total-label {
						color: #666;
					}
					
					.total-num {
						color: #6496ff;
						font-weight: bold;
						font-size: 32rpx;
					}
				}
			}
		}
		
		.pet-attrs {
			background: linear-gradient(145deg, #ffffff, #e6e6e6);
			border-radius: 20rpx;
			padding: 30rpx;
			box-shadow: 0 8rpx 20rpx rgba(0, 0, 0, 0.1);
			
			.section-title {
				font-size: 28rpx;
				font-weight: bold;
				color: #333;
				margin-bottom: 20rpx;
			}
			
			.trait-card {
				display: flex;
				gap: 20rpx;
				align-items: center;
				background: linear-gradient(135deg, rgba(100, 150, 255, 0.1) 0%, rgba(100, 150, 255, 0.05) 100%);
				border-radius: 15rpx;
				padding: 25rpx;
				
				.trait-image {
					width: 120rpx;
					height: 120rpx;
					flex-shrink: 0;
					display: flex;
					align-items: center;
					justify-content: center;
					
					image {
						width: 100%;
						height: 100%;
					}
				}
				
				.trait-content {
					flex: 1;
					display: flex;
					flex-direction: column;
					gap: 10rpx;
					
					.trait-name {
						font-size: 28rpx;
						font-weight: bold;
						color: #333;
					}
					
					.trait-desc {
						font-size: 24rpx;
						color: #666;
						line-height: 1.5;
					}
				}
			}
		}
		
		.skills-section {
			flex: 1;
			display: flex;
			flex-direction: column;
			gap: 20rpx;
			
			.section-title {
				font-size: 28rpx;
				font-weight: bold;
				color: #333;
			}
			
			.skill-card {
				background: linear-gradient(145deg, #ffffff, #e6e6e6);
				border-radius: 20rpx;
				padding: 25rpx;
				display: flex;
				gap: 20rpx;
				align-items: center;
				box-shadow: 0 8rpx 20rpx rgba(0, 0, 0, 0.1);
				
				.skill-icon {
					width: 100rpx;
					height: 100rpx;
					background: linear-gradient(145deg, #bbb, #999);
					border-radius: 20rpx;
					flex-shrink: 0;
					overflow: hidden;
					
					image {
						width: 100%;
						height: 100%;
					}
				}
				
				.skill-info {
					flex: 1;
					
					.skill-header {
						display: flex;
						align-items: center;
						gap: 15rpx;
						margin-bottom: 10rpx;
						flex-wrap: wrap;
						
						.skill-type {
							width: 44rpx;
							height: 44rpx;
							border-radius: 50%;
							overflow: hidden;
							background: #fff;
							padding: 4rpx;
							flex-shrink: 0;
							
							image {
								width: 100%;
								height: 100%;
							}
						}
						
						.skill-name {
							flex: 1;
							font-size: 30rpx;
							font-weight: bold;
							color: #333;
						}
						
						.skill-stars {
							color: #ff9800;
							font-size: 24rpx;
						}
						
						.skill-pp {
							background: rgba(100, 150, 255, 0.15);
							color: #6496ff;
							padding: 8rpx 18rpx;
							border-radius: 20rpx;
							font-size: 22rpx;
							font-weight: 500;
						}
					}
					
					.skill-desc {
						font-size: 24rpx;
						color: #666;
						line-height: 1.6;
					}
				}
			}
		}
	}
}
</style>
