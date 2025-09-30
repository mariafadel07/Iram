# Iram

مشروع Iram عبارة عن تطبيق ويب ذكي يرد عليك بالنص والصوت 🎙️.  
- واجهة Frontend: React + Vite  
- Backend: Node.js + Express  
- الاتصال مع OpenAI API للحصول على ردود ذكية  
- استخدام Web Speech API لتحويل النص إلى صوت  

## كيفية التشغيل محليًا

1. فك الضغط عن ملفات المشروع.  
2. انسخي `.env.example` إلى `.env` وأدخلي مفتاح OpenAI API الخاص بك.  
3. تشغيل backend:
   ```bash
   cd backend
   npm install
   npm run dev
