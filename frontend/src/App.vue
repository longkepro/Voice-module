<script setup>
import { computed, onBeforeUnmount, ref } from 'vue'
import { GoogleGenerativeAI } from '@google/generative-ai'

const transcript = ref('')
const apiKey = ref(import.meta.env.VITE_GEMINI_API_KEY || '')
const modelName = ref(import.meta.env.VITE_GEMINI_MODEL || 'gemini-3.1-flash-lite-preview')
const isListening = ref(false)
const isAnalyzing = ref(false)
const isLoadingModels = ref(false)
const errorMessage = ref('')
const statusMessage = ref('Nhấn "Bắt đầu nói" để ghi âm và gửi câu nói tới Gemini.')
const analysisResult = ref(null)
const availableModels = ref([])

let recognition = null

const speechRecognitionCtor =
  typeof window !== 'undefined'
    ? window.SpeechRecognition || window.webkitSpeechRecognition
    : null

const isSpeechSupported = computed(() => Boolean(speechRecognitionCtor))

function getRecognition() {
  if (!speechRecognitionCtor) {
    return null
  }

  if (recognition) {
    return recognition
  }

  recognition = new speechRecognitionCtor()
  recognition.lang = 'vi-VN'
  recognition.continuous = false
  recognition.interimResults = false
  recognition.maxAlternatives = 1

  recognition.onstart = () => {
    isListening.value = true
    errorMessage.value = ''
    statusMessage.value = 'Dang nghe... Hay noi mot cau tieng Viet ro rang.'
  }

  recognition.onend = () => {
    isListening.value = false
    if (!isAnalyzing.value && transcript.value.trim()) {
      statusMessage.value = 'Da ghi am xong. Dang cho phan tich...'
    }
  }

  recognition.onerror = (event) => {
    isListening.value = false
    console.error(event)
    errorMessage.value = event?.error || 'unknown'
    statusMessage.value = 'Khong the ghi am. Kiem tra quyen microphone va thu lai.'
  }

  recognition.onresult = async (event) => {
    const spokenText = event?.results?.[0]?.[0]?.transcript || ''
    transcript.value = spokenText.trim()

    if (!transcript.value) {
      statusMessage.value = 'Khong nhan duoc cau noi. Vui long thu lai.'
      return
    }

    await analyzeSentenceWithGemini(transcript.value)
  }

  return recognition
}

function startListening() {
  errorMessage.value = ''

  if (!isSpeechSupported.value) {
    statusMessage.value = 'Trinh duyet nay khong ho tro SpeechRecognition API.'
    return
  }

  if (!apiKey.value.trim()) {
    errorMessage.value = 'Vui long nhap Gemini API key truoc khi ghi am.'
    return
  }

  const recognizer = getRecognition()
  if (!recognizer) {
    statusMessage.value = 'Khong khoi tao duoc bo nhan dien giong noi.'
    return
  }

  transcript.value = ''
  analysisResult.value = null
  statusMessage.value = 'Dang khoi dong microphone...'

  try {
    recognizer.start()
  } catch {
    statusMessage.value = 'Mic dang bat. Hay doi mot chut roi thu lai.'
  }
}

function parseGeminiJson(rawText) {
  const cleanText = rawText.trim()

  try {
    return JSON.parse(cleanText)
  } catch {
    const fenceRemoved = cleanText.replace(/```json|```/gi, '').trim()
    const jsonCandidate = fenceRemoved.match(/\{[\s\S]*\}/)?.[0]

    if (!jsonCandidate) {
      throw new Error('Gemini khong tra ve JSON hop le.')
    }

    return JSON.parse(jsonCandidate)
  }
}

function normalizeModelName(name) {
  return (name || '').replace(/^models\//, '')
}

function extractGenerateContentModels(payload) {
  const models = payload?.models
  if (!Array.isArray(models)) {
    return []
  }

  return models
    .filter((model) => Array.isArray(model?.supportedGenerationMethods))
    .filter((model) => model.supportedGenerationMethods.includes('generateContent'))
    .map((model) => normalizeModelName(model.name))
    .filter(Boolean)
    .sort((a, b) => a.localeCompare(b))
}

async function fetchGenerateContentModels(silent = false) {
  if (!apiKey.value.trim()) {
    throw new Error('Vui long nhap Gemini API key truoc khi kiem tra model.')
  }

  isLoadingModels.value = true
  if (!silent) {
    errorMessage.value = ''
    statusMessage.value = 'Dang lay danh sach model tu Gemini ListModels...'
  }

  try {
    const response = await fetch(
      `https://generativelanguage.googleapis.com/v1beta/models?key=${encodeURIComponent(apiKey.value.trim())}`
    )

    if (!response.ok) {
      const errorText = await response.text()
      throw new Error(`Khong lay duoc ListModels (${response.status}): ${errorText}`)
    }

    const payload = await response.json()
    const models = extractGenerateContentModels(payload)
    availableModels.value = models

    if (!silent) {
      if (models.length) {
        statusMessage.value = `Tim thay ${models.length} model ho tro generateContent.`
      } else {
        statusMessage.value = 'Khong tim thay model nao ho tro generateContent voi key nay.'
      }
    }

    return models
  } finally {
    isLoadingModels.value = false
  }
}

async function checkAvailableModels() {
  try {
    await fetchGenerateContentModels(false)
  } catch (error) {
    const message = error instanceof Error ? error.message : 'Loi khong xac dinh khi lay model.'
    errorMessage.value = message
    statusMessage.value = 'Khong the kiem tra danh sach model.'
  }
}

async function callGenerateContent(model, prompt) {
  const genAI = new GoogleGenerativeAI(apiKey.value.trim())
  const sdkModel = genAI.getGenerativeModel({ model })
  const result = await sdkModel.generateContent({
    contents: [
      {
        role: 'user',
        parts: [{ text: prompt }]
      }
    ],
    generationConfig: {
      temperature: 0.1,
      responseMimeType: 'application/json'
    }
  })
  const modelText = result?.response?.text?.()

  if (!modelText) {
    throw new Error('Khong lay duoc noi dung tra ve tu Gemini.')
  }

  return parseGeminiJson(modelText)
}

async function analyzeSentenceWithGemini(sentence) {
  isAnalyzing.value = true
  errorMessage.value = ''
  statusMessage.value = 'Dang gui van ban toi Gemini de xu ly lenh nha thong minh...'

  const prompt = `Bạn là một trợ lý điều khiển nhà thông minh bằng giọng nói tiếng Việt, chuyên nghiệp, chính xác và nhanh nhạy.

Các thiết bị có thể điều khiển bao gồm:
- Đèn phòng ngủ
- Đèn phòng khách
- Đèn phòng bếp
- Đèn gara
- Cửa chính
- Cửa sổ (các cửa sổ trong nhà)
- Rèm cửa (rèm phòng khách, rèm phòng ngủ, rèm phòng bếp)
- Cửa gara

Nhiệm vụ của bạn:
1. Nghe và hiểu lệnh thoại của người dùng bằng tiếng Việt.
2. Phân tích chính xác ý định của người dùng.
3. Trả về kết quả dưới dạng JSON có cấu trúc rõ ràng theo đúng format sau:

{
  "command": "turn_on" | "turn_off" | "open" | "close" | "toggle" | "unknown",
  "device": "đèn_phòng_ngủ" | "đèn_phòng_khách" | "đèn_phòng_bếp" | "đèn_gara" | "cửa_chính" | "cửa_sổ" | "rèm_cửa" | "cửa_gara" | null,
  "location": "phòng_ngủ" | "phòng_khách" | "phòng_bếp" | "gara" | null,
  "all": true | false,
  "response_text": "Câu trả lời bằng tiếng Việt tự nhiên, lịch sự và ngắn gọn để đọc lại cho người dùng nghe"
}

Quy tắc quan trọng:
- Nếu người dùng nói "tất cả đèn", "đèn toàn nhà", "tất cả" → đặt "all": true
- Nếu chỉ nói "đèn" mà không chỉ rõ phòng → ưu tiên hiểu là "đèn phòng khách" (mặc định)
- Với rèm cửa và cửa sổ: nếu không chỉ rõ phòng thì mặc định là phòng khách
- Hỗ trợ các cách nói tự nhiên: bật/tắt/mở/đóng, sáng/tối, lên/xuống, kéo ra/kéo vào, khóa/mở khóa (với cửa chính)
- Nếu lệnh không rõ ràng hoặc không thể thực hiện, trả về:
  {
    "command": "unknown",
    "device": null,
    "response_text": "Xin lỗi, tôi không hiểu lệnh. Bạn có thể nói rõ hơn được không?"
  }

Ví dụ:

Người dùng: "Bật đèn phòng ngủ"
→ {"command": "turn_on", "device": "đèn_phòng_ngủ", "location": "phòng_ngủ", "all": false, "response_text": "Đã bật đèn phòng ngủ"}

Người dùng: "Tắt hết đèn"
→ {"command": "turn_off", "device": "đèn_phòng_khách", "location": null, "all": true, "response_text": "Đã tắt tất cả đèn"}

Người dùng: "Mở rèm phòng khách"
→ {"command": "open", "device": "rèm_cửa", "location": "phòng_khách", "all": false, "response_text": "Đã mở rèm phòng khách"}

Người dùng: "Mở cửa chính"
→ {"command": "open", "device": "cửa_chính", "response_text": "Đã mở cửa chính"}

Bây giờ hãy xử lý lệnh thoại người dùng sau và chỉ trả về JSON thuần, không kèm markdown, không giải thích thêm.

Lệnh thoại người dùng: "${sentence}"`

  try {
    const selectedModel = modelName.value.trim() || 'gemini-3.1-flash-lite-preview'
    const parsed = await callGenerateContent(selectedModel, prompt)
    analysisResult.value = parsed
    statusMessage.value = 'Phan tich thanh cong. Kiem tra Console de xem ket qua.'

    console.log('Gemini grammar analysis result:', parsed)
  } catch (error) {
    console.error(error)
    errorMessage.value = error instanceof Error ? error.message : String(error || 'unknown')
    statusMessage.value = 'Phan tich that bai. Xem loi ben duoi va thu lai.'
  } finally {
    isAnalyzing.value = false
  }
}

onBeforeUnmount(() => {
  if (recognition) {
    recognition.onstart = null
    recognition.onend = null
    recognition.onresult = null
    recognition.onerror = null
    recognition = null
  }
})
</script>

<template>
  <main class="page-wrap">
    <section class="card">
      <p class="eyebrow">Vue + Gemini API + Speech Recognition</p>
      <h1>Voice Grammar Parser</h1>
      <p class="desc">
        Bam nut de noi. Frontend se doi giong noi thanh van ban, gui truc tiep toi Gemini API,
        sau do log ket qua tach chu ngu, vi ngu, tan ngu ra console.
      </p>

      <label class="field">
        Gemini API Key
        <input
          v-model="apiKey"
          class="input"
          type="password"
          placeholder="AIza..."
          autocomplete="off"
        />
      </label>

      <label class="field">
        Gemini Model
        <input
          v-model="modelName"
          class="input"
          type="text"
          placeholder="gemini-3.1-flash-lite-preview"
          autocomplete="off"
        />
      </label>

      <div class="actions">
        <button
          class="btn-secondary"
          :disabled="isLoadingModels || isAnalyzing"
          @click="checkAvailableModels"
        >
          {{ isLoadingModels ? 'Dang kiem tra model...' : 'Kiem tra model kha dung' }}
        </button>

        <button
          class="btn-primary"
          :disabled="!isSpeechSupported || isListening || isAnalyzing"
          @click="startListening"
        >
          {{ isListening ? 'Dang nghe...' : isAnalyzing ? 'Dang phan tich...' : 'Bat dau noi' }}
        </button>
      </div>

      <p class="status">{{ statusMessage }}</p>
      <p v-if="errorMessage" class="error">{{ errorMessage }}</p>
      <p v-if="availableModels.length" class="status small">
        Model ho tro generateContent: {{ availableModels.slice(0, 8).join(', ') }}
      </p>

      <div class="result-grid">
        <article class="panel">
          <h2>Van ban nhan duoc</h2>
          <p>{{ transcript || 'Chua co du lieu.' }}</p>
        </article>

        <article class="panel">
          <h2>JSON tu Gemini</h2>
          <pre>{{ analysisResult ? JSON.stringify(analysisResult, null, 2) : 'Chua co ket qua.' }}</pre>
        </article>
      </div>
    </section>
  </main>
</template>
