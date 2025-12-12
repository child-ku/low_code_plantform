<template>
  <div class="step-process">
    <div class="step-items">
      <div
        v-for="(step, index) in steps"
        :key="index"
        :class="`step-item ${step.status}`"
      >
        <div class="step-number">
          <span v-if="step.status === 'completed'">
            <i class="el-icon-check"></i>
          </span>
          <span v-else>{{ index + 1 }}</span>
        </div>
        <div class="step-content">
          <div class="step-title">{{ step.title }}</div>
          <div class="step-description">{{ step.description }}</div>
        </div>
      </div>
    </div>
    <div class="step-lines">
      <div
        v-for="(step, index) in steps"
        :key="`line-${index}`"
        :class="`step-line ${index < steps.length - 1 ? steps[index].status : ''}`"
        v-if="index < steps.length - 1"
      ></div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'StepProcess',
  props: {
    steps: {
      type: Array,
      required: true,
      validator: (value) => {
        return value.every((step) => {
          return (
            step.title &&
            typeof step.title === 'string' &&
            step.status &&
            ['pending', 'active', 'completed'].includes(step.status)
          );
        });
      }
    }
  }
};
</script>

<style scoped>
.step-process {
  position: relative;
  padding: 20px 0;
}

.step-items {
  display: flex;
  justify-content: space-between;
  position: relative;
  z-index: 1;
}

.step-item {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.step-number {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 16px;
  font-weight: bold;
  margin-bottom: 12px;
  transition: all 0.3s ease;
}

.step-item.pending .step-number {
  background-color: #e6e6e6;
  color: #999;
}

.step-item.active .step-number {
  background-color: #409eff;
  color: #fff;
}

.step-item.completed .step-number {
  background-color: #67c23a;
  color: #fff;
}

.step-title {
  font-size: 14px;
  font-weight: 600;
  color: #606266;
  margin-bottom: 4px;
}

.step-description {
  font-size: 12px;
  color: #909399;
}

.step-lines {
  position: absolute;
  top: 18px;
  left: 0;
  right: 0;
  display: flex;
  justify-content: space-between;
  z-index: 0;
}

.step-line {
  flex: 1;
  height: 2px;
  background-color: #e6e6e6;
  margin: 0 4px;
  transition: all 0.3s ease;
}

.step-line.completed {
  background-color: #67c23a;
}

.step-line.active {
  background-color: #409eff;
}
</style>
