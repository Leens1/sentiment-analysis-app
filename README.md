# محلل المشاعر (Sentiment Analysis App)

تطبيق ويب بسيط مبني باستخدام Flask لتحليل مشاعر النصوص (إيجابي، سلبي، أو محايد) باستخدام مكتبة TextBlob.

## المميزات

- واجهة ويب بسيطة لإدخال النص وتحليله
- تصنيف النص إلى إيجابي 😊، سلبي 😞، أو محايد 😐
- عرض درجة القطبية (polarity) للنص المُدخل

## المتطلبات

- Python 3
- Flask
- TextBlob

## التثبيت والتشغيل

```bash
# استنساخ المشروع
git clone https://github.com/Leens1/sentiment-analysis-app.git
cd sentiment-analysis-app

# تثبيت المكتبات المطلوبة
pip install flask textblob

# تشغيل التطبيق
python app.py
```

بعد التشغيل، افتح المتصفح على العنوان:
`http://127.0.0.1:5000`

## طريقة الاستخدام

1. اكتب أو الصق النص المراد تحليله في مربع النص.
2. اضغط على زر "Analyze".
3. سيظهر تصنيف الشعور بالنص ودرجة القطبية الخاصة به.

## هيكل المشروع

```
sentiment_app/
├── app.py                 # خادم Flask ومنطق تحليل المشاعر
├── templates/
│   └── index.html         # واجهة المستخدم
└── README.md
```

## API

### POST /analyze

يستقبل نص ويعيد تحليل المشاعر الخاص به.

**الطلب:**
```json
{ "text": "I love this!" }
```

**الاستجابة:**
```json
{ "sentiment": "Positive 😊", "polarity": 0.5 }
```
