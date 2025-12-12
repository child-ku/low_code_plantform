<template>
  <div class="step-progress">
    <div class="step-item" v-for="(item, index) in steps" :key="index">
      <div class="step-number" :class="{ active: index < currentStep, completed: index < currentStep }">
        <span v-if="index < currentStep">
          <i class="el-icon-check"></i>
        </span>
        <span v-else>{{ index + 1 }}</span>
      </div>
      <div class="step-title">{{ item.title }}</div>
      <div class="step-line" v-if="index < steps.length - 1" :class="{ active: index < currentStep }"></div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'StepProgress',
  props: {
    steps: {
      type: Array,
      required: true,
      default: () => []
    },
    currentStep: {
      type: Number,
      required: true,
      default: 0
    }
  }
}
</script>

<style scoped>
.step-progress {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20px 0;
}

.step-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  flex: 1;
  position: relative;
}

.step-number {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: 2px solid #dcdfe6;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 16px;
  font-weight: bold;
  color: #dcdfe6;
  background-color: #fff;
  margin-bottom: 8px;
  transition: all 0.3s ease;
}

.step-number.active {
  border-color: #409eff;
  background-color: #409eff;
  color: #fff;
}

.step-number.completed {
  border-color: #67c23a;
  background-color: #67c23a;
  color: #fff;
}

.step-title {
  font-size: 14px;
  color: #606266;
  margin-bottom: 8px;
}

.step-line {
  position: absolute;
  top: 20px;
  left: 50%;
  width: calc(100% - 20px);
  height: 2px;
  background-color: #dcdfe6;
  z-index: -1;
  transition: all 0.3s ease;
}

.step-line.active {
  background-color: #409eff;
}
</style>