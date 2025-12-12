<template>
  <div class="demo-container">
    <h1>组件演示</h1>
    
    <!-- 步骤条组件演示 -->
    <div class="demo-section">
      <h2>步骤条组件</h2>
      <StepProgress :steps="steps" :currentStep="currentStep" />
      <el-button-group style="margin-top: 20px;">
        <el-button @click="prevStep" :disabled="currentStep === 0">上一步</el-button>
        <el-button @click="nextStep" :disabled="currentStep === steps.length - 1">下一步</el-button>
      </el-button-group>
    </div>
    
    <!-- 富文本组件演示 -->
    <div class="demo-section">
      <h2>富文本编辑器</h2>
      <RichTextEditor v-model="richTextContent" placeholder="请输入内容" />
      <div style="margin-top: 20px;">
        <el-button @click="showRichTextContent">查看HTML内容</el-button>
      </div>
      <el-dialog title="HTML内容" :visible.sync="dialogVisible" width="80%">
        <pre>{{ richTextContent }}</pre>
      </el-dialog>
    </div>
  </div>
</template>

<script>
import StepProgress from './build/StepProgress.vue'
import RichTextEditor from './build/RichTextEditor.vue'

export default {
  name: 'Demo',
  components: {
    StepProgress,
    RichTextEditor
  },
  data() {
    return {
      steps: [
        { title: '第一步' },
        { title: '第二步' },
        { title: '第三步' },
        { title: '第四步' }
      ],
      currentStep: 0,
      richTextContent: '',
      dialogVisible: false
    }
  },
  methods: {
    prevStep() {
      if (this.currentStep > 0) {
        this.currentStep--
      }
    },
    nextStep() {
      if (this.currentStep < this.steps.length - 1) {
        this.currentStep++
      }
    },
    showRichTextContent() {
      this.dialogVisible = true
    }
  }
}
</script>

<style scoped>
.demo-container {
  padding: 20px;
}

.demo-section {
  margin-bottom: 40px;
  padding: 20px;
  border: 1px solid #e6e6e6;
  border-radius: 4px;
}

h1 {
  font-size: 24px;
  margin-bottom: 30px;
}

h2 {
  font-size: 18px;
  margin-bottom: 20px;
  color: #333;
}
</style>