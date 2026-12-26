AURA LIVE - النسخة الآلية الكاملة (API-Football + Cloudflare Pages Functions)
================================================================================
تم تحويل وظائف الخادم إلى Cloudflare Pages Functions عبر المسار:
/matches (من الملف functions/matches.js)

البطولات الست المفعّلة:
1. الدوري السعودي (307)
2. الدوري الإنجليزي الممتاز (39)
3. الدوري الإيطالي (135)
4. الدوري الإسباني (140)
5. دوري أبطال آسيا للنخبة (17, 988)
6. دوري أبطال أوروبا (2)

إعداد متغير البيئة في Cloudflare Pages:
---------------------------------------
1. ادخل إلى Cloudflare Dashboard > Workers & Pages > aura-live1.
2. افتح Settings > Environment variables.
3. أضف المتغير التالي (في Production و Preview):
   - Variable name: API_FOOTBALL_KEY
   - Value: مفتاحك الخاص من API-Football
4. أعد النشر (Retry deployment).
