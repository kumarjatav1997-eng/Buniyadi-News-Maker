BUNIYADI NEWS MAKER — शुरुआती Android-friendly Web App

इस पैकेज में शामिल:
- index.html: ऐप का इंटरफेस और शुरुआती वीडियो एडिटर
- logo.png: आपका पूरा बुनियादी TV लोगो (पारदर्शी बैकग्राउंड सहित)
- manifest.json और sw.js: PWA इंस्टॉल/ऑफलाइन सपोर्ट की फाइलें

महत्वपूर्ण:
यह अभी पूर्ण native Android APK नहीं है। यह PWA/वेब ऐप प्रोटोटाइप है।
फोन में ऐप की तरह इंस्टॉल करने के लिए इसे HTTPS वेबसाइट पर होस्ट करना होगा।
फिर Android Chrome में वेबसाइट खोलें > ⋮ मेन्यू > Add to Home screen / Install app.

लोकल HTML फाइल सीधे खोलने पर PWA install और offline cache हर फोन/ब्राउज़र में काम नहीं करेंगे।
वीडियो एक्सपोर्ट ब्राउज़र के MediaRecorder पर निर्भर है; कुछ Android ब्राउज़र लंबे वीडियो या ऑडियो ट्रैक के साथ सीमाएं लगा सकते हैं।

वर्तमान एक्सपोर्ट: WebM. MP4, cloud login/OTP, multi-track timeline और native APK अभी शामिल नहीं हैं।
