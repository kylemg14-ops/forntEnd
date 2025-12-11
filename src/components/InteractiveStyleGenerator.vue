<template>
  <div class="generator-container">
    <header>
      <h1>互動式風格生成器</h1>
      <p>上傳人像圖片並輸入風格描述，生成客製化藝術作品。</p>
    </header>

    <div class="content-wrapper">
      <section class="input-section">
        <h2>圖像與風格輸入</h2>

        <div class="input-group file-upload">
          <label>上傳圖片</label>
          <input type="file" @change="handleFileUpload" accept="image/*" ref="fileInput" />
        </div>

        <div class="input-group">
          <label for="prompt">正面 Prompt (風格描述)</label>
          <textarea
            id="prompt"
            v-model="generationData.prompt"
            rows="3"
            placeholder="例如: moody oil painting, strong brushstrokes, vintage style"
          ></textarea>
        </div>

        <div class="input-group">
          <label for="negativePrompt">負面 Prompt (排除不想要的元素(optional))</label>
          <textarea
            id="negativePrompt"
            v-model="generationData.negative_prompt"
            rows="2"
            placeholder="例如: low quality, blurry, bad anatomy"
          ></textarea>
        </div>
        
        <div class="controls">
          <button @click="generateImage" :disabled="!file || isLoading" class="generate-btn">
            {{ isLoading ? '生成中...' : '開始生成' }}
          </button>
          <button @click="clearInputs" class="clear-btn" :disabled="isLoading">清除</button>
        </div>
      </section>

      <section class="preview-section">
        <div class="image-area">
          <h2>圖片預覽</h2>
          <div class="image-box">
            <img v-if="previewUrl" :src="previewUrl" alt="圖片預覽" />
            <div v-else class="placeholder">請上傳圖片</div>
          </div>
        </div>

        <div class="image-area result-area">
          <h2>生成結果展示</h2>
          <div class="image-box result-box">
            <div v-if="isLoading" class="loading-overlay">
              <div class="spinner"></div>
              <p>後端模型推理中，請稍候...</p>
            </div>
            <img v-else-if="resultUrl" :src="resultUrl" alt="生成結果" />
            <div v-else class="placeholder">結果將會顯示在這裡。</div>
          </div>
        </div>
      </section>
    </div>

    <div v-if="error" class="message error-message">錯誤：{{ error }}</div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue';
import axios from 'axios';

const BACKEND_URL = 'http://127.0.0.1:8000'; 
const file = ref(null); 
const previewUrl = ref(''); 
const resultUrl = ref(''); 
const isLoading = ref(false);
const error = ref(null);
const fileInput = ref(null);

const generationData = reactive({
  prompt: '',
  negative_prompt: '',
  steps: 50, 
  cfg_scale: 7.0
});

const handleFileUpload = (event) => {
  error.value = null;
  const uploadedFile = event.target.files[0];
  if (uploadedFile) {
    file.value = uploadedFile;

    const reader = new FileReader();
    reader.onload = (e) => {
      previewUrl.value = e.target.result;
    };
    reader.readAsDataURL(uploadedFile);
  } else {
    file.value = null;
    previewUrl.value = '';
  }
};

const generateImage = async () => {
  if (!file.value || !generationData.prompt) {
    error.value = '請上傳圖片並輸入正面 Prompt (風格描述)。';
    return;
  }
  
  isLoading.value = true;
  error.value = null;
  resultUrl.value = '';

  try {
    const formData = new FormData();
    formData.append('file', file.value);
    
    const paramsJson = JSON.stringify({
      prompt: generationData.prompt,
      negative_prompt: generationData.negative_prompt,
      steps: generationData.steps,
      cfg_scale: generationData.cfg_scale
    });
    formData.append('params_json', paramsJson);

    const response = await axios.post(`${BACKEND_URL}/generate_style`, formData, {
      timeout: 6000000 
    });
    
    if (response.data.status === 'success' && response.data.generated_image_base64) {
      resultUrl.value = `data:image/jpeg;base64,${response.data.generated_image_base64}`;
    } else {
      error.value = 'API 響應格式錯誤或生成失敗。';
    }

  } catch (err) {
    console.error('API 請求失敗:', err);
    if (err.response) {
      error.value = `API 錯誤: ${err.response.data.detail}`;
    } else if (err.code === 'ECONNABORTED') {
      error.value = '請求超時，後端模型可能仍在計算中，請稍後檢查。';
    } else {
      error.value = '無法連線到後端服務，請檢查服務是否運行在 ' + BACKEND_URL;
    }
  } finally {
    isLoading.value = false;
  }
};

const clearInputs = () => {
  generationData.prompt = '';
  generationData.negative_prompt = '';
  file.value = null;
  previewUrl.value = '';
  resultUrl.value = '';
  error.value = null;
  if (fileInput.value) {
    fileInput.value.value = null; 
  }
};
</script>

<style scoped>
.generator-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

header {
  text-align: center;
  margin-bottom: 30px;
}

.content-wrapper {
  display: flex;
  gap: 30px;
}

.input-section {
  flex: 1;
  padding: 20px;
  border-right: 1px solid #eee;
}

.preview-section {
  flex: 1;
  padding: 20px;
}

.input-group {
  margin-bottom: 15px;
}

.input-group label {
  display: block;
  font-weight: bold;
  margin-bottom: 5px;
}

.input-group input[type="file"],
.input-group textarea {
  width: 100%;
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box;
}

.controls button {
  padding: 10px 20px;
  margin-right: 10px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.generate-btn {
  background-color: #42b983; 
  color: white;
}

.generate-btn:hover:not(:disabled) {
  background-color: #368a69;
}

.generate-btn:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}

.clear-btn {
  background-color: #f4f4f4;
  color: #333;
  border: 1px solid #ccc;
}

.image-area {
  margin-bottom: 20px;
}

.image-box {
  border: 2px dashed #ccc;
  min-height: 300px;
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  overflow: hidden;
  margin-top: 10px;
}

.image-box img {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
}

.placeholder {
  color: #aaa;
}

.result-box {
  border-style: solid;
  border-color: #42b983;
}

.loading-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(255, 255, 255, 0.9);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  color: #42b983;
}

.spinner {
  border: 4px solid rgba(0, 0, 0, 0.1);
  border-top: 4px solid #42b983;
  border-radius: 50%;
  width: 40px;
  height: 40px;
  animation: spin 1s linear infinite;
  margin-bottom: 10px;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.message {
  padding: 10px;
  margin-top: 20px;
  border-radius: 4px;
}

.error-message {
  background-color: #fdd;
  border: 1px solid #f00;
  color: #f00;
}
</style>