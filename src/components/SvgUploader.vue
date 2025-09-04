<template>
  <div class="svg-uploader">
    <div class="upload-area">
      <h2>SVG文件上传器 - Fabric.js 渲染</h2>

      <!-- 文件上传区域 -->
      <div
        class="drop-zone"
        :class="{ 'drag-over': isDragOver, 'has-content': svgContent }"
        @drop="handleDrop"
        @dragover="handleDragOver"
        @dragleave="handleDragLeave"
        @click="!svgContent ? triggerFileInput() : undefined"
      >
        <div v-if="!svgContent" class="upload-placeholder">
          <svg
            width="48"
            height="48"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
          >
            <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
            <polyline points="7,10 12,15 17,10"></polyline>
            <line x1="12" y1="15" x2="12" y2="3"></line>
          </svg>
          <p>点击此处或拖拽SVG文件到这里</p>
          <p class="file-types">支持的文件类型: .svg</p>
        </div>

        <!-- Fabric.js Canvas 预览区域 -->
        <div v-if="svgContent" class="fabric-preview">
          <div class="canvas-container">
            <canvas ref="fabricCanvas" :width="canvasWidth" :height="canvasHeight"></canvas>
          </div>
          <div class="svg-info">
            <p><strong>文件名:</strong> {{ fileName }}</p>
            <p><strong>文件大小:</strong> {{ fileSize }}</p>
            <p><strong>渲染引擎:</strong> Fabric.js</p>
          </div>
        </div>
      </div>

      <!-- 隐藏的文件输入 -->
      <input
        ref="fileInput"
        type="file"
        accept=".svg,image/svg+xml"
        @change="handleFileSelect"
        style="display: none"
      />

      <!-- 控制按钮 -->
      <div class="controls" v-if="svgContent">
        <button @click="triggerFileInput" class="btn btn-secondary">重新上传</button>
        <button @click="resetView" class="btn btn-info">重置视图</button>
        <button @click="zoomIn" class="btn btn-primary">放大</button>
        <button @click="zoomOut" class="btn btn-primary">缩小</button>
        <button @click="copySvgString" class="btn btn-primary">复制SVG字符串</button>
        <button @click="downloadSvg" class="btn btn-success">下载SVG</button>
        <button @click="downloadCanvas" class="btn btn-success">导出画布</button>
      </div>

      <!-- SVG字符串显示区域 -->
      <div v-if="svgContent" class="svg-string-section">
        <h3>SVG字符串内容:</h3>
        <div class="svg-string-container">
          <textarea
            v-model="svgContent"
            readonly
            class="svg-string-textarea"
            :rows="Math.min(10, svgContent.split('\n').length)"
          ></textarea>
        </div>
      </div>

      <!-- 消息提示 -->
      <div v-if="message" class="message" :class="messageType">
        {{ message }}
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted, nextTick } from 'vue'
import { Canvas, loadSVGFromString, util, Point, Group, FabricObject } from 'fabric'

// 响应式数据
const isDragOver = ref(false)
const svgContent = ref('')
const fileName = ref('')
const fileSize = ref('')
const message = ref('')
const messageType = ref<'success' | 'error' | 'info'>('info')
const fileInput = ref<HTMLInputElement>()
const fabricCanvas = ref<HTMLCanvasElement>()

// Fabric.js 相关
let canvas: Canvas | null = null
const canvasWidth = ref(600)
const canvasHeight = ref(400)

// 计算属性
const svgString = computed(() => svgContent.value)

// 初始化 Fabric.js Canvas
const initFabricCanvas = async () => {
  await nextTick()
  if (fabricCanvas.value && !canvas) {
    canvas = new Canvas(fabricCanvas.value, {
      width: canvasWidth.value,
      height: canvasHeight.value,
      backgroundColor: '#ffffff',
    })

    // 启用平移和缩放
    canvas.on('mouse:wheel', (opt) => {
      const delta = opt.e.deltaY
      let zoom = canvas!.getZoom()
      zoom *= 0.999 ** delta
      if (zoom > 20) zoom = 20
      if (zoom < 0.01) zoom = 0.01
      canvas!.zoomToPoint(new Point(opt.e.offsetX, opt.e.offsetY), zoom)
      opt.e.preventDefault()
      opt.e.stopPropagation()
    })

    // 启用拖拽平移
    let isDragging = false
    let lastPosX = 0
    let lastPosY = 0

    canvas.on('mouse:down', (opt) => {
      const evt = opt.e as MouseEvent
      if (evt.altKey === true) {
        isDragging = true
        canvas!.selection = false
        lastPosX = evt.clientX
        lastPosY = evt.clientY
      }
    })

    canvas.on('mouse:move', (opt) => {
      if (isDragging) {
        const e = opt.e as MouseEvent
        const vpt = canvas!.viewportTransform!
        vpt[4] += e.clientX - lastPosX
        vpt[5] += e.clientY - lastPosY
        canvas!.requestRenderAll()
        lastPosX = e.clientX
        lastPosY = e.clientY
      }
    })

    canvas.on('mouse:up', () => {
      isDragging = false
      canvas!.selection = true
    })
  }
}

// 销毁 Canvas
const destroyCanvas = () => {
  if (canvas) {
    canvas.dispose()
    canvas = null
  }
}

// 触发文件选择
const triggerFileInput = () => {
  fileInput.value?.click()
}

// 处理文件选择
const handleFileSelect = (event: Event) => {
  const target = event.target as HTMLInputElement
  const file = target.files?.[0]
  if (file) {
    processFile(file)
  }
}

// 处理拖拽
const handleDragOver = (event: DragEvent) => {
  event.preventDefault()
  isDragOver.value = true
}

const handleDragLeave = (event: DragEvent) => {
  event.preventDefault()
  isDragOver.value = false
}

const handleDrop = (event: DragEvent) => {
  event.preventDefault()
  isDragOver.value = false

  const files = event.dataTransfer?.files
  if (files && files.length > 0) {
    const file = files[0]
    processFile(file)
  }
}

// 使用 Fabric.js 加载 SVG
const loadSvgToCanvas = async (svgString: string) => {
  if (!canvas) {
    await initFabricCanvas()
  }

  if (canvas) {
    try {
      // 清空画布
      canvas.clear()
      canvas.backgroundColor = '#ffffff'

      loadSVGFromString(svgString).then(({ objects, options, elements, allElements }) => {
        console.log(objects, options, elements, allElements)
        const svgGroup = new Group(objects as FabricObject[])

        canvas!.add(svgGroup)

        canvas!.centerObject(svgGroup)

        canvas!.renderAll()
      })
    } catch (error) {
      console.error('SVG加载失败:', error)
      showMessage('SVG加载失败，请检查文件格式！', 'error')
    }
  }
}

// 处理文件
const processFile = async (file: File) => {
  // 验证文件类型
  if (!file.type.includes('svg') && !file.name.toLowerCase().endsWith('.svg')) {
    showMessage('请选择SVG文件！', 'error')
    return
  }

  // 验证文件大小 (限制为5MB)
  if (file.size > 5 * 1024 * 1024) {
    showMessage('文件大小不能超过5MB！', 'error')
    return
  }

  // 读取文件内容
  const reader = new FileReader()
  reader.onload = async (e) => {
    const result = e.target?.result as string
    if (result) {
      svgContent.value = result
      fileName.value = file.name
      fileSize.value = formatFileSize(file.size)

      // 初始化并加载到 Fabric.js Canvas
      await loadSvgToCanvas(result)
    }
  }

  reader.onerror = () => {
    showMessage('文件读取失败！', 'error')
  }

  reader.readAsText(file)
}

// 格式化文件大小
const formatFileSize = (bytes: number): string => {
  if (bytes === 0) return '0 Bytes'
  const k = 1024
  const sizes = ['Bytes', 'KB', 'MB', 'GB']
  const i = Math.floor(Math.log(bytes) / Math.log(k))
  return parseFloat((bytes / Math.pow(k, i)).toFixed(2)) + ' ' + sizes[i]
}

// 显示消息
const showMessage = (msg: string, type: 'success' | 'error' | 'info') => {
  message.value = msg
  messageType.value = type
  setTimeout(() => {
    message.value = ''
  }, 3000)
}

// 清除上传
const clearUpload = () => {
  svgContent.value = ''
  fileName.value = ''
  fileSize.value = ''
  if (fileInput.value) {
    fileInput.value.value = ''
  }
  if (canvas) {
    canvas.clear()
    canvas.backgroundColor = '#ffffff'
    canvas.renderAll()
  }
  showMessage('已清除上传的文件', 'info')
}

// Fabric.js 控制方法
const resetView = () => {
  if (canvas) {
    canvas.setViewportTransform([1, 0, 0, 1, 0, 0])
    canvas.renderAll()
    showMessage('视图已重置', 'info')
  }
}

const zoomIn = () => {
  if (canvas) {
    const zoom = canvas.getZoom()
    const newZoom = zoom * 1.2
    if (newZoom <= 20) {
      canvas.setZoom(newZoom)
      canvas.renderAll()
    }
  }
}

const zoomOut = () => {
  if (canvas) {
    const zoom = canvas.getZoom()
    const newZoom = zoom / 1.2
    if (newZoom >= 0.01) {
      canvas.setZoom(newZoom)
      canvas.renderAll()
    }
  }
}

const downloadCanvas = () => {
  if (canvas) {
    const dataURL = canvas.toDataURL({
      format: 'png',
      quality: 1,
      multiplier: 2,
    })

    const link = document.createElement('a')
    link.download = fileName.value.replace('.svg', '_canvas.png') || 'canvas.png'
    link.href = dataURL
    document.body.appendChild(link)
    link.click()
    document.body.removeChild(link)
    showMessage('画布已导出为PNG图片！', 'success')
  }
}

// 复制SVG字符串
const copySvgString = async () => {
  try {
    await navigator.clipboard.writeText(svgContent.value)
    showMessage('SVG字符串已复制到剪贴板！', 'success')
  } catch {
    // 降级方案
    const textarea = document.createElement('textarea')
    textarea.value = svgContent.value
    document.body.appendChild(textarea)
    textarea.select()
    document.execCommand('copy')
    document.body.removeChild(textarea)
    showMessage('SVG字符串已复制到剪贴板！', 'success')
  }
}

// 下载SVG文件
const downloadSvg = () => {
  const blob = new Blob([svgContent.value], { type: 'image/svg+xml' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = fileName.value || 'downloaded.svg'
  document.body.appendChild(a)
  a.click()
  document.body.removeChild(a)
  URL.revokeObjectURL(url)
  showMessage('SVG文件下载成功！', 'success')
}

// 生命周期钩子
onMounted(() => {
  // 页面加载后初始化
})

onUnmounted(() => {
  destroyCanvas()
})

// 暴露给父组件的方法和数据
defineExpose({
  svgString,
  svgContent,
  fileName,
  clearUpload,
  resetView,
  zoomIn,
  zoomOut,
  getSvgString: () => svgContent.value,
  getCanvas: () => canvas,
})
</script>

<style scoped>
.svg-uploader {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

.upload-area {
  border: 2px dashed #e1e5e9;
  border-radius: 12px;
  padding: 24px;
  background-color: #fafbfc;
}

.drop-zone {
  min-height: 200px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.3s ease;
  border-radius: 8px;
  padding: 20px;
}

.drop-zone:hover:not(.has-content) {
  background-color: #f1f3f4;
  border-color: #4285f4;
}

.drop-zone.drag-over {
  background-color: #e8f0fe;
  border-color: #4285f4;
  transform: scale(1.02);
}

.drop-zone.has-content {
  cursor: default;
  min-height: auto;
}

.upload-placeholder {
  text-align: center;
  color: #5f6368;
}

.upload-placeholder svg {
  margin-bottom: 16px;
  color: #9aa0a6;
}

.upload-placeholder p {
  margin: 8px 0;
  font-size: 16px;
}

.file-types {
  font-size: 14px;
  color: #9aa0a6;
}

.fabric-preview {
  width: 100%;
  text-align: center;
}

.canvas-container {
  display: flex;
  justify-content: center;
  border: 1px solid #e1e5e9;
  border-radius: 8px;
  padding: 16px;
  background-color: white;
  margin-bottom: 16px;
  overflow: hidden;
}

.canvas-container canvas {
  border: 1px solid #ddd;
  border-radius: 4px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.svg-info {
  text-align: left;
  background-color: #f8f9fa;
  padding: 12px;
  border-radius: 6px;
  font-size: 14px;
}

.svg-info p {
  margin: 4px 0;
}

.controls {
  display: flex;
  gap: 12px;
  justify-content: center;
  margin: 20px 0;
  flex-wrap: wrap;
}

.btn {
  padding: 10px 20px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  transition: all 0.2s ease;
}

.btn-primary {
  background-color: #4285f4;
  color: white;
}

.btn-primary:hover {
  background-color: #3367d6;
}

.btn-secondary {
  background-color: #f1f3f4;
  color: #3c4043;
}

.btn-secondary:hover {
  background-color: #e8eaed;
}

.btn-success {
  background-color: #34a853;
  color: white;
}

.btn-success:hover {
  background-color: #2d9648;
}

.btn-info {
  background-color: #17a2b8;
  color: white;
}

.btn-info:hover {
  background-color: #138496;
}

.svg-string-section {
  margin-top: 24px;
}

.svg-string-section h3 {
  margin-bottom: 12px;
  color: #3c4043;
}

.svg-string-container {
  border: 1px solid #e1e5e9;
  border-radius: 6px;
  overflow: hidden;
}

.svg-string-textarea {
  width: 100%;
  padding: 12px;
  border: none;
  background-color: #f8f9fa;
  font-family: 'Courier New', monospace;
  font-size: 12px;
  line-height: 1.4;
  resize: vertical;
  outline: none;
}

.message {
  margin-top: 16px;
  padding: 12px;
  border-radius: 6px;
  font-size: 14px;
  text-align: center;
}

.message.success {
  background-color: #e6f4ea;
  color: #137333;
  border: 1px solid #34a853;
}

.message.error {
  background-color: #fce8e6;
  color: #d93025;
  border: 1px solid #ea4335;
}

.message.info {
  background-color: #e8f0fe;
  color: #1967d2;
  border: 1px solid #4285f4;
}

h2 {
  text-align: center;
  color: #3c4043;
  margin-bottom: 24px;
}

@media (max-width: 600px) {
  .svg-uploader {
    padding: 12px;
  }

  .controls {
    flex-direction: column;
    align-items: center;
  }

  .btn {
    width: 100%;
    max-width: 200px;
  }
}
</style>
