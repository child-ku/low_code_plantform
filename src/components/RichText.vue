<template>
  <div class="rich-text">
    <el-card>
      <div slot="header" class="clearfix">
        <span>富文本编辑器</span>
        <el-button
          style="float: right; padding: 3px 0"
          type="text"
          @click="handleSave"
        >
          保存
        </el-button>
      </div>
      <div class="editor-container">
        <div class="toolbar" id="toolbar" v-html="toolbarConfig"></div>
        <div
          class="editor"
          id="editor"
          v-html="content"
          @blur="handleBlur"
        ></div>
      </div>
    </el-card>
  </div>
</template>

<script>
import E from 'wangeditor'

export default {
  name: 'RichText',
  props: {
    value: {
      type: String,
      default: ''
    }
  },
  data() {
    return {
      content: this.value,
      toolbarConfig: `
        <div class="w-e-menu" data-title="标题">
          <div class="w-e-dropdown-content">
            <a href="#" data-w-e-type="head" data-value="1">标题 1</a>
            <a href="#" data-w-e-type="head" data-value="2">标题 2</a>
            <a href="#" data-w-e-type="head" data-value="3">标题 3</a>
          </div>
        </div>
        <div class="w-e-menu" data-title="粗体" data-w-e-type="bold">B</div>
        <div class="w-e-menu" data-title="斜体" data-w-e-type="italic">I</div>
        <div class="w-e-menu" data-title="下划线" data-w-e-type="underline">U</div>
        <div class="w-e-menu" data-title="删除线" data-w-e-type="through"><s>S</s></div>
        <div class="w-e-menu" data-title="有序列表" data-w-e-type="ordered-list"></div>
        <div class="w-e-menu" data-title="无序列表" data-w-e-type="unordered-list"></div>
        <div class="w-e-menu" data-title="引用" data-w-e-type="quote"></div>
        <div class="w-e-menu" data-title="插入链接" data-w-e-type="link"></div>
        <div class="w-e-menu" data-title="插入图片" data-w-e-type="image"></div>
        <div class="w-e-menu" data-title="表格" data-w-e-type="table"></div>
        <div class="w-e-menu" data-title="代码块" data-w-e-type="code-block"></div>
        <div class="w-e-menu" data-title="撤销" data-w-e-type="undo"><i class="el-icon-refresh-left"></i></div>
        <div class="w-e-menu" data-title="重做" data-w-e-type="redo"><i class="el-icon-refresh-right"></i></div>
      `
    }
  },
  mounted() {
    this.initEditor()
  },
  methods: {
    initEditor() {
      const editor = new E('#toolbar', '#editor')
      editor.config.onchange = (html) => {
        this.content = html
        this.$emit('input', html)
      }
      editor.config.uploadImgServer = '/api/upload'
      editor.config.uploadFileName = 'file'
      editor.config.menus = [
        'head',
        'bold',
        'italic',
        'underline',
        'through',
        'list',
        'quote',
        'link',
        'image',
        'table',
        'code',
        'undo',
        'redo'
      ]
      editor.create()
    },
    handleSave() {
      this.$emit('save', this.content)
    },
    handleBlur() {
      this.$emit('blur', this.content)
    }
  }
}
</script>

<style scoped>
.rich-text {
  width: 100%;
}

.editor-container {
  margin-top: 20px;
}

.toolbar {
  border: 1px solid #e6e6e6;
  padding: 8px;
  background-color: #fafafa;
  border-radius: 4px 4px 0 0;
}

.editor {
  border: 1px solid #e6e6e6;
  border-top: none;
  height: 400px;
  padding: 10px;
  border-radius: 0 0 4px 4px;
  overflow-y: auto;
}

::v-deep .w-e-menu {
  margin-right: 8px;
}
</style>
