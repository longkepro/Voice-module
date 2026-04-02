# Voice Grammar Parser (FE-only)

Du an Vue nay thuc hien luong sau:

1. Nguoi dung bam nut de noi.
2. Trinh duyet dung Web Speech API de doi giong noi thanh van ban.
3. Frontend gui truc tiep van ban toi Gemini API (khong co backend local).
4. Gemini tra ve JSON tach chu ngu, vi ngu, tan ngu.
5. Frontend hien thi ket qua va log ra browser console.

Du an hien dang dung Gemini JavaScript SDK: `@google/generative-ai`.

## Yeu cau

- Node.js 18+
- Trinh duyet Chrome/Edge (ho tro Web Speech API tot hon)
- Gemini API key

## Cai dat

```bash
npm install
```

Neu can cai lai rieng SDK:

```bash
npm install @google/generative-ai
```

Tao file `.env` trong thu muc `frontend`:

```env
VITE_GEMINI_API_KEY=YOUR_GEMINI_API_KEY
VITE_GEMINI_MODEL=gemini-3.1-flash-lite-preview
```

Hoac nhap API key truc tiep tren giao dien khi chay app.
Ban co the nhap model truc tiep tren giao dien va bam nut `Kiem tra model kha dung`
de app goi ListModels va hien thi cac model thuc te ho tro `generateContent`.

## Chay dev

```bash
npm run dev
```

## Build production

```bash
npm run build
```

## Luu y bao mat

Day la mo hinh FE-only nen API key co the bi lo trong client. Mo hinh nay phu hop de demo/hoc tap.

## Neu gap loi 429 quota

- Neu thong bao co `limit: 0`, key/project hien tai khong co quota cho model dang chon.
- App se tu thu fallback sang model kha dung khac (neu co).
- Neu van loi, doi API key/project co billing hoac cho het `retryDelay` roi thu lai.
