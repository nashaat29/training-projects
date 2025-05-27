# 📰 AI-Powered News Articles Summarizer 
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1tVl5cDXqLdaj8_7pP7Np3IhF5cf63YnK?usp=sharing)
*Automated web scraping and multilingual summarization using Mistral-7B*

![NLP](https://img.shields.io/badge/NLP-8A2BE2?logo=natural-language-processing&logoColor=white)
![Mistral-7B](https://img.shields.io/badge/Mistral_7B-FF6600?logo=huggingface&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-00ADD8?logo=chainlink&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)

![Image](https://github.com/user-attachments/assets/dfbc8d30-90ab-4d84-824c-1ddd9a7514dc)

---

## 🌟 Overview  
An end-to-end pipeline that:  
1. **Extracts** article content from URLs using advanced web scraping  
2. **Cleans** and preprocesses text for optimal AI processing  
3. **Summarizes** using Mistral-7B via DeepInfra API  
4. **Outputs** in multiple formats (paragraphs/bullet points) and languages  

---

## 🚀 Key Features  

### 🔍 Intelligent Content Extraction  
- Uses `trafilatura` for robust HTML cleaning and main text extraction  
- Falls back to `BeautifulSoup` for metadata when needed  
- Handles paywalls and dynamic content gracefully  

### 🤖 Mistral-7B AI Model  
- **Model**: `mistralai/Mistral-7B-Instruct-v0.1`  
- **Capabilities**:  
  - 7-billion parameter open-weight model  
  - Superior performance in instruction-following tasks  
  - Optimized for summarization and multilingual output  
- **Configuration**:  
  ```python
  temperature=0,       # Factual, deterministic outputs
  max_tokens=200,      # Concise summaries
  top_p=0.95           # Balanced creativity/accuracy
  ```

### 🌍 Multilingual Support  
- Generate summaries in:  
  - English (example provided)  
  - Arabic (example provided)  
  - Easily extendable to other languages  

### 🛠️ Technical Stack  
| Component          | Technology | Purpose |
|--------------------|------------|---------|
| Web Scraping       | Trafilatura + BeautifulSoup | Clean content extraction |
| LLM Integration    | LangChain  | Standardized model interface |
| AI Model           | Mistral-7B | State-of-the-art summarization |
| Environment        | Python 3.11 | Core runtime |

---

## 🏗️ System Architecture  
```mermaid
graph TD
    A[User Input URL] --> B(Trafilatura Extraction)
    B --> C{Success?}
    C -->|Yes| D[Clean Text + Metadata]
    C -->|No| E[BeautifulSoup Fallback]
    D --> F[Mistral-7B Processing]
    E --> F
    F --> G[Formatted Summary Output]
```

---

## ⚙️ Setup Instructions  

### 📦 Prerequisites  
1. Python 3.10+  
2. DeepInfra API key ([free tier available](https://deepinfra.com/))  

### 🛠️ Installation  
```bash
# Clone repository
git clone https://github.com/yourusername/news-articles-summarizer.git
cd news-articles-summarizer

# Install dependencies
pip install -r requirements.txt
```

### 🔑 Environment Configuration  
Create `.env` file:  
```ini
DEEPINFRA_API_TOKEN="your_api_token_here"
```

---

## 🧑‍💻 Usage  

### ▶️ Running the Notebook  
1. Open `News_Articles_Summarizer.ipynb` in Jupyter or Google Colab  
2. Execute cells sequentially  

### 🎚️ Customization Options  
| Parameter  | Options | Default | Description |
|------------|---------|---------|-------------|
| `format`   | paragraph/bullets | paragraph | Output structure |
| `language` | english/arabic/... | english | Summary language |
| `temperature` | 0-1.0 | 0 | Creative vs factual balance |

---

## 📊 Example Outputs  

### 📝 Paragraph Summary  
*"Meta's new AI Research SuperCluster (RSC) supercomputer, set for completion in mid-2022, claims to be the world's fastest. Designed to train models with trillions of parameters, it enables 3x faster NLP training and real-time multilingual collaboration for metaverse development..."*

### 🔫 Bullet Points  
- Meta's RSC supercomputer targets mid-2022 completion  
- 20x faster than current V100 clusters for production  
- Enables 3-week training for billion-parameter models (vs 9 weeks previously)  

### 🌍 Arabic Summary  
```
- ميتا تعلن عن كمبيوتر خارق جديد (RSC)  
- أسرع 20 مرة من الأنظمة الحالية  
- يدعم تدريب نماذج الذكاء الاصطناعي متعددة اللغات  
```

---

## 📜 License  
MIT License - Free for academic and commercial use. See [LICENSE](LICENSE).

---

## 🤝 Contributing  
1. Fork the repository  
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)  
3. Commit changes (`git commit -m 'Add some feature'`)  
4. Push to branch (`git push origin feature/AmazingFeature`)  
5. Open a Pull Request  

---

## ✉️ Contact  
For questions or enhancements:  
📧 mohammednashaat29@gmail.com
