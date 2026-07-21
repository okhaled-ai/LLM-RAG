# Mini RAG - نظام استرجاع وتوليد معلومات ذكي

مشروع صغير وبسيط لبناء نظام Retrieval Augmented Generation (RAG) باستخدام نماذج اللغات الكبيرة (LLM).

## المميزات

- 🔍 استرجاع المستندات بكفاءة باستخدام التضمينات (Embeddings)
- 🤖 توليد إجابات دقيقة معتمدة على المستندات المسترجعة
- 📚 دعم معالجة ملفات نصية مختلفة
- ⚡ سرعة وأداء عالية
- 🔧 سهولة التكامل والتخصيص

## المتطلبات

- Python 3.8+
- pip

## التثبيت

```bash
# استنساخ المشروع
git clone <repository-url>
cd LLM-RAG

# إنشاء بيئة افتراضية
python -m venv venv
source venv/bin/activate  # Linux/Mac
# أو
venv\Scripts\activate  # Windows

# تثبيت المكتبات
pip install -r requirements.txt
```

## الاستخدام السريع

```python
from mini_rag import MiniRAG

# إنشاء نموذج RAG
rag = MiniRAG(model_name="your-model")

# إضافة مستندات
rag.add_documents(["المستند الأول", "المستند الثاني"])

# طرح سؤال
answer = rag.query("سؤالك هنا")
print(answer)
```

## البنية

```
LLM-RAG/
├── src/
│   ├── embeddings.py      # معالج التضمينات
│   ├── retriever.py       # استرجاع المستندات
│   └── generator.py       # توليد الإجابات
├── data/                  # مجلد البيانات
├── models/                # النماذج المحفوظة
├── requirements.txt       # المكتبات المطلوبة
├── README.md
├── LICENSE
└── .gitignore
```

## المكتبات المستخدمة

- **LangChain** - لربط LLM مع البيانات
- **Ollama/HuggingFace** - نماذج اللغات
- **FAISS/Chroma** - قواعد البيانات المتجهة
- **PyPDF2** - معالجة ملفات PDF

## الترخيص

هذا المشروع مرخص تحت MIT License - انظر ملف LICENSE للمزيد. 
