<template>
  <div class="app-shell">
    <section class="panel">
      <h1>桌面截屏文字识别</h1>
      <p>点击“开始截屏”，选择屏幕或窗口，然后“拍摄截图”并识别其中的文字。</p>

      <div class="button-row">
        <button @click="startCapture" :disabled="isCapturing || !isDisplayMediaSupported">开始截屏</button>
        <button @click="captureSnapshot" :disabled="!canSnapshot">拍摄截图</button>
        <button @click="recognizeText" :disabled="!canRecognize">识别全部</button>
        <button @click="recognizeSelection" :disabled="!canRecognize || !hasSelection">识别选中区域</button>
        <button v-if="hasSelection" @click="clearSelection" class="secondary">清除选区</button>
      </div>

      <div class="status">{{ statusText }}</div>
      <div v-if="!isDisplayMediaSupported" class="warning">当前浏览器不支持屏幕截取。请使用 Chrome / Edge / Firefox 最新版本或在 HTTPS 环境中打开页面。</div>

      <div v-if="previewUrl" class="preview-wrapper" @mousedown.prevent="startSelection" @mousemove.prevent="updateSelection" @mouseup.prevent="endSelection" @mouseleave.prevent="endSelection">
        <img
          :src="previewUrl"
          alt="截图预览"
          class="preview"
          @load="onPreviewLoad"
          ref="previewImage"
        />
        <div v-if="hasSelection" class="selection-box" :style="selectionStyle"></div>
      </div>
      <p v-if="previewUrl" class="hint">拖动截图预览可框选识别区域，或直接点击“识别全部”。</p>
      <textarea
        v-model="recognizedText"
        placeholder="识别结果会显示在这里，支持双向绑定编辑。"
      ></textarea>
    </section>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
import { createWorker } from 'tesseract.js';

const statusText = ref('状态：等待操作。');
const recognizedText = ref('');
const previewUrl = ref('');
const canSnapshot = ref(false);
const canRecognize = ref(false);
const isCapturing = ref(false);
const isDisplayMediaSupported = ref(false);
const selection = ref({ x: 0, y: 0, width: 0, height: 0 });
const isSelecting = ref(false);
const selectionStart = ref({ x: 0, y: 0 });
const previewDimensions = ref({ width: 0, height: 0, naturalWidth: 0, naturalHeight: 0 });
const previewImage = ref(null);

const hasSelection = computed(() => selection.value.width > 0 && selection.value.height > 0);
const selectionStyle = computed(() => ({
  left: `${selection.value.x}px`,
  top: `${selection.value.y}px`,
  width: `${selection.value.width}px`,
  height: `${selection.value.height}px`,
}));

const checkDisplayMediaSupport = () => {
  if (typeof navigator === 'undefined') {
    return false;
  }
  return !!(
    navigator.mediaDevices?.getDisplayMedia ||
    navigator.getDisplayMedia
  );
};

onMounted(() => {
  isDisplayMediaSupported.value = checkDisplayMediaSupport();
});

const getDisplayMedia = async (constraints) => {
  if (navigator.mediaDevices?.getDisplayMedia) {
    return navigator.mediaDevices.getDisplayMedia(constraints);
  }
  if (navigator.getDisplayMedia) {
    return navigator.getDisplayMedia(constraints);
  }
  throw new Error('getDisplayMedia not supported');
};

let captureStream = null;
let lastImageBlob = null;

const updatePreviewDimensions = (img) => {
  previewDimensions.value = {
    width: img.clientWidth,
    height: img.clientHeight,
    naturalWidth: img.naturalWidth,
    naturalHeight: img.naturalHeight,
  };
};

const onPreviewLoad = () => {
  const img = previewImage.value;
  if (img) {
    updatePreviewDimensions(img);
  }
};

const startSelection = (event) => {
  if (!previewUrl.value) return;
  const rect = event.currentTarget.getBoundingClientRect();
  const x = event.clientX - rect.left;
  const y = event.clientY - rect.top;
  isSelecting.value = true;
  selectionStart.value = { x, y };
  selection.value = { x, y, width: 0, height: 0 };
};

const updateSelection = (event) => {
  if (!isSelecting.value) return;
  const rect = event.currentTarget.getBoundingClientRect();
  let x = event.clientX - rect.left;
  let y = event.clientY - rect.top;
  const startX = selectionStart.value.x;
  const startY = selectionStart.value.y;
  let width = x - startX;
  let height = y - startY;

  if (width < 0) {
    selection.value.x = x;
    width = Math.abs(width);
  } else {
    selection.value.x = startX;
  }

  if (height < 0) {
    selection.value.y = y;
    height = Math.abs(height);
  } else {
    selection.value.y = startY;
  }

  selection.value.width = Math.min(width, previewDimensions.value.width - selection.value.x);
  selection.value.height = Math.min(height, previewDimensions.value.height - selection.value.y);
};

const endSelection = () => {
  isSelecting.value = false;
};

const clearSelection = () => {
  selection.value = { x: 0, y: 0, width: 0, height: 0 };
};

const cropSelectedArea = async () => {
  if (!hasSelection.value) {
    return lastImageBlob;
  }
  const img = new Image();
  img.src = URL.createObjectURL(lastImageBlob);
  await new Promise((resolve) => {
    img.onload = resolve;
    img.onerror = resolve;
  });

  const scaleX = img.naturalWidth / previewDimensions.value.width;
  const scaleY = img.naturalHeight / previewDimensions.value.height;
  const sx = Math.round(selection.value.x * scaleX);
  const sy = Math.round(selection.value.y * scaleY);
  const sw = Math.round(selection.value.width * scaleX);
  const sh = Math.round(selection.value.height * scaleY);

  const canvas = document.createElement('canvas');
  canvas.width = sw;
  canvas.height = sh;
  const ctx = canvas.getContext('2d');
  ctx.drawImage(img, sx, sy, sw, sh, 0, 0, sw, sh);

  return new Promise((resolve) => canvas.toBlob(resolve, 'image/png'));
};

const updateStatus = (message) => {
  statusText.value = `状态：${message}`;
};

const preprocessForOCR = async (blob, scale = 2) => {
  const img = new Image();
  img.src = URL.createObjectURL(blob);
  await new Promise((resolve, reject) => {
    img.onload = resolve;
    img.onerror = reject;
  });

  const canvas = document.createElement('canvas');
  canvas.width = Math.round(img.naturalWidth * scale);
  canvas.height = Math.round(img.naturalHeight * scale);
  const ctx = canvas.getContext('2d');
  ctx.filter = 'grayscale(100%) contrast(160%) brightness(105%)';
  ctx.imageSmoothingEnabled = true;
  ctx.drawImage(img, 0, 0, canvas.width, canvas.height);

  return new Promise((resolve) => canvas.toBlob(resolve, 'image/png'));
};

const startCapture = async () => {
  try {
    captureStream = await getDisplayMedia({ video: true });
    isCapturing.value = true;
    canSnapshot.value = true;
    canRecognize.value = false;
    updateStatus('已开始截屏，点击“拍摄截图”获取当前画面。');

    const track = captureStream.getVideoTracks()[0];
    track.onended = () => {
      isCapturing.value = false;
      canSnapshot.value = false;
      updateStatus('屏幕共享已结束。');
    };
  } catch (error) {
    console.error(error);
    updateStatus(`截屏失败：${error.message || error.name}`);
  }
};

const captureSnapshot = async () => {
  if (!captureStream) {
    updateStatus('请先点击“开始截屏”。');
    return;
  }

  const video = document.createElement('video');
  video.srcObject = captureStream;
  await video.play();

  const canvas = document.createElement('canvas');
  canvas.width = video.videoWidth;
  canvas.height = video.videoHeight;
  const ctx = canvas.getContext('2d');
  ctx.drawImage(video, 0, 0, canvas.width, canvas.height);

  const blob = await new Promise((resolve) => canvas.toBlob(resolve, 'image/png'));
  video.pause();
  video.srcObject = null;

  if (!blob) {
    updateStatus('生成截图失败。');
    return;
  }

  lastImageBlob = blob;
  previewUrl.value = URL.createObjectURL(blob);
  recognizedText.value = '';
  canRecognize.value = true;
  clearSelection();
  updateStatus('截图已生成，准备识别。拖动截图可框选识别区域。');
};

const recognizeText = async () => {
  if (!lastImageBlob) {
    updateStatus('请先拍摄截图。');
    return;
  }

  if (!isDisplayMediaSupported.value) {
    updateStatus('当前浏览器不支持屏幕截取。请使用 Chrome / Edge /Firefox 最新版本。');
    return;
  }

  canRecognize.value = false;
  canSnapshot.value = false;
  isCapturing.value = true;
  updateStatus('正在识别，请稍候...');

  const worker = await createWorker({
    logger: (message) => {
      if (message.status && message.status !== 'initialized') {
        const progress = message.progress ? ` ${Math.round(message.progress * 100)}%` : '';
        updateStatus(`识别中：${message.status}${progress}`);
      }
    },
  });

  try {
    const targetBlob = await preprocessForOCR(lastImageBlob);
    await worker.loadLanguage('eng+chi_sim');
    await worker.initialize('eng+chi_sim');
    const { data } = await worker.recognize(targetBlob);
    console.log('识别结果：', data.text);
    recognizedText.value = data.text.trim();
    updateStatus('识别完成。');
  } catch (error) {
    console.error(error);
    updateStatus(`识别失败：${error.message || error.name}`);
  } finally {
    await worker.terminate();
    canRecognize.value = true;
    canSnapshot.value = true;
    isCapturing.value = false;
  }
};

const recognizeSelection = async () => {
  if (!lastImageBlob) {
    updateStatus('请先拍摄截图。');
    return;
  }

  const targetBlob = await cropSelectedArea();
  if (!targetBlob) {
    updateStatus('选区裁剪失败。');
    return;
  }

  canRecognize.value = false;
  canSnapshot.value = false;
  isCapturing.value = true;
  updateStatus('正在识别选中区域，请稍候...');

  const worker = await createWorker({
    logger: (message) => {
      if (message.status && message.status !== 'initialized') {
        const progress = message.progress ? ` ${Math.round(message.progress * 100)}%` : '';
        updateStatus(`识别中：${message.status}${progress}`);
      }
    },
  });

  try {
    const preprocessedBlob = await preprocessForOCR(targetBlob);
    await worker.loadLanguage('eng+chi_sim');
    await worker.initialize('eng+chi_sim');
    const { data } = await worker.recognize(preprocessedBlob);
    recognizedText.value = data.text.trim();
    updateStatus('选中区域识别完成。');
  } catch (error) {
    console.error(error);
    updateStatus(`识别失败：${error.message || error.name}`);
  } finally {
    await worker.terminate();
    canRecognize.value = true;
    canSnapshot.value = true;
    isCapturing.value = false;
  }
};
</script>

<style>
body {
  margin: 0;
  font-family: "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
  background: #f4f6fb;
}

.app-shell {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding: 24px;
}

.panel {
  width: min(980px, 100%);
  background: #fff;
  border-radius: 16px;
  box-shadow: 0 16px 48px rgba(0, 0, 0, 0.08);
  padding: 24px;
}

h1 {
  margin: 0 0 12px;
  font-size: 28px;
}

p {
  margin: 0 0 18px;
  color: #555;
  line-height: 1.7;
}

.button-row {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-bottom: 18px;
}

button {
  background: #0066ff;
  color: #fff;
  border: none;
  border-radius: 10px;
  padding: 12px 18px;
  cursor: pointer;
  font-size: 14px;
  transition: background 0.2s ease;
}

button:disabled {
  background: #b6c8ff;
  cursor: not-allowed;
}

.secondary {
  background: #f3f4f6;
  color: #333;
}

.preview-wrapper {
  position: relative;
  display: inline-block;
  width: 100%;
  max-width: 100%;
  border: 1px solid #d9d9d9;
  border-radius: 10px;
  overflow: hidden;
  background: #f7f8fb;
}

.preview-wrapper .preview {
  display: block;
  width: 100%;
  height: auto;
}

.selection-box {
  position: absolute;
  border: 2px dashed #0066ff;
  background: rgba(0, 102, 255, 0.15);
  pointer-events: none;
}

.hint {
  margin-top: 12px;
  color: #666;
  font-size: 13px;
}

.warning {
  color: #9a3f00;
  background: #fff4e5;
  border: 1px solid #ffd2a8;
  padding: 12px 16px;
  border-radius: 10px;
  margin-bottom: 18px;
}

.status {
  margin-bottom: 18px;
  color: #444;
  font-size: 14px;
}

.preview {
  width: 100%;
  border: 1px solid #d9d9d9;
  border-radius: 10px;
  object-fit: contain;
  max-height: 520px;
  background: #f7f8fb;
}

textarea {
  width: 100%;
  min-height: 240px;
  margin-top: 16px;
  padding: 16px;
  font-size: 15px;
  border: 1px solid #d9d9d9;
  border-radius: 12px;
  resize: vertical;
  line-height: 1.6;
}
</style>
