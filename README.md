# HIND VIDEO AI (v5)

مشروع Android Studio محدث ومطابق لبيئة البناء الحالية (`compileSdk = 34` / `build-tools;34.0.0`) مع معاينة فيديو حية عبر ExoPlayer ومقارنة قبل/بعد وحساب فرق حقيقي (L1 / PSNR تقريبي بين إطارات قبل وبعد).

- المطور: Mohanad Al-Aidi
- الاستوديو: HIND GAME STUDIO
- بدون API Key أو اشتراك مدفوع.

## ملاحظات مهمة جداً
1. **الأوزان الخارجية**: لا يحتوي الملف على أوزان Real-ESRGAN/RIFE مدرّبة مسبقاً لأن بيئة التوليد معزولة عن الإنترنت. ضع ملف `.tflite` حقيقي داخل `app/src/main/assets/models/` لتفعيل `TileProcessor`.
2. **120 FPS**: لا يتم استخدام Frame Dropping؛ يُمنع التصدير بـ 120 FPS ما لم يتوفر نموذج Interpolation مدمج.
