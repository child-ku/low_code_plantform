<template>
  <div class="rich-text-editor">
    <div ref="editorRef" class="editor"></div>
  </div>
</template>

<script>
import Quill from 'quill'
import 'quill/dist/quill.snow.css'

export default {
  name: 'RichTextEditor',
  props: {
    value: {
      type: String,
      default: ''
    },
    placeholder: {
      type: String,
      default: '请输入内容'
    }
  },
  data() {
    return {
      editor: null
    }
  },
  mounted() {
    this.initEditor()
  },
  beforeDestroy() {
    if (this.editor) {
      this.editor = null
    }
  },
  methods: {
    initEditor() {
      this.editor = new Quill(this.$refs.editorRef, {
        theme: 'snow',
        placeholder: this.placeholder,
        modules: {
          toolbar: [
            [{ 'header': [1, 2, 3, 4, 5, 6, false] }],
            ['bold', 'italic', 'underline', 'strike'],
            [{ 'color': [] }, { 'background': [] }],
            [{ 'list': 'ordered'}, { 'list': 'bullet' }],
            [{ 'indent': '-1'}, { 'indent': '+1' }],
            [{ 'align': [] }],
            ['link', 'image', 'video'],
            ['clean']
          ]
        }
      })
      
      // 设置初始内容
      if (this.value) {
        this.editor.root.innerHTML = this.value
      }
      
      // 监听内容变化
      this.editor.on('text-change', () => {
        this.$emit('input', this.editor.root.innerHTML)
      })
    }
  }
}
</script>

<style scoped>
.rich-text-editor {
  width: 100%;
  height: 100%;
}

.editor {
  min-height: 300px;
}
</style>