<template>
  <div class="demo-page">
    <el-container>
      <el-header style="height: 60px; background-color: #409eff; color: #fff; line-height: 60px; font-size: 20px; padding-left: 20px;">
        组件展示 Demo
      </el-header>
      <el-main>
        <div class="demo-section">
          <h2>步骤条组件</h2>
          <el-card>
            <step-process :steps="stepProcessData"></step-process>
            <div style="margin-top: 20px;">
              <el-button type="primary" @click="nextStep">下一步</el-button>
              <el-button @click="resetSteps">重置</el-button>
            </div>
          </el-card>
        </div>

        <div class="demo-section">
          <h2>富文本组件</h2>
          <el-card>
            <rich-text v-model="richTextContent" @save="handleSaveRichText"></rich-text>
            <div style="margin-top: 20px;">
              <h3>内容预览：</h3>
              <div v-html="richTextContent" style="border: 1px solid #e6e6e6; padding: 10px; border-radius: 4px;"></div>
            </div>
          </el-card>
        </div>
      </el-main>
    </el-container>
  </div>
</template>

<script>
import StepProcess from './StepProcess.vue'
import RichText from './RichText.vue'

export default {
  name: 'DemoPage',
  components: {
    StepProcess,
    RichText
  },
  data() {
    return {
      stepProcessData: [
        {
          title: '第一步',
          description: '填写基本信息',
          status: 'completed'
        },
        {
          title: '第二步',
          description: '上传文件',
          status: 'active'
        },
        {
          title: '第三步',
          description: '确认提交',
          status: 'pending'
        }
      ],
      richTextContent: ''
    }
  },
  methods: {
    nextStep() {
      const currentIndex = this.stepProcessData.findIndex((step) => step.status === 'active')
      if (currentIndex !== -1 && currentIndex < this.stepProcessData.length - 1) {
        this.stepProcessData[currentIndex].status = 'completed'
        this.stepProcessData[currentIndex + 1].status = 'active'
      }
    },
    resetSteps() {
      this.stepProcessData.forEach((step, index) => {
        step.status = index === 0 ? 'completed' : index === 1 ? 'active' : 'pending'
      })
    },
    handleSaveRichText(content) {
      this.$message.success('内容已保存')
      console.log('富文本内容:', content)
    }
  }
}
</script>

<style scoped>
.demo-page {
  width: 100%;
  height: 100vh;
}

.demo-section {
  margin-bottom: 40px;
}

.demo-section h2 {
  margin-bottom: 20px;
  font-size: 20px;
  color: #606266;
}
</style>
