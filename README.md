<div align="center">

# Raşit Tekin
### AI & Machine Learning Engineer
**Autonomous AI Agents · Multimodal RAG & MCP · Computer Vision · Embedded Systems Background**

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=3000&pause=1000&color=0EA5E9&center=true&vcenter=true&width=800&lines=AI+%26+Machine+Learning+Engineer;Multi-Agent+Orchestration%2C+MCP+Servers+%26+Async+Pipelines;Hybrid+RAG+(VLM+%2B+SQL+%2B+Vector)+%26+Local+LLM+Systems;Real-Time+Computer+Vision%2C+3D+Metrology+%26+Edge+AI;Embedded+Systems%2C+Vehicle+Telemetry+%26+Cloud+Analytics;Reinforcement+Learning%2C+DQN+%26+Custom+Environment+Design)](https://git.io/typing-svg)

<br/>

[![Website](https://img.shields.io/badge/Website-rasittekin.com-0F172A?style=for-the-badge&logo=google-chrome&logoColor=38BDF8)](https://www.rasittekin.com/)
[![LinkedIn](https://custom-icon-badges.demolab.com/badge/LinkedIn-in%2Frasittekin-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/rasittekin)
[![GitHub](https://img.shields.io/badge/GitHub-rasittekin18-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Rasittekin18)
[![Email](https://img.shields.io/badge/Email-info%40rasittekin.com-D9381E?style=for-the-badge&logo=gmail&logoColor=white)](mailto:info@rasittekin.com)
[![Location](https://img.shields.io/badge/Location-Istanbul%2C_Turkey-1E293B?style=for-the-badge&logo=google-maps&logoColor=white)](#)

<br/>

**7 Curated Monorepos &nbsp;&bull;&nbsp; 4 Standalone Systems &nbsp;&bull;&nbsp; 65+ Applied Projects**

<br/>

[Profil](#profil) &nbsp;&bull;&nbsp; [Amiral Gemisi Sistemler](#amiral-gemisi) &nbsp;&bull;&nbsp; [Üretim Uygulamaları](#uygulamalar) &nbsp;&bull;&nbsp; [Teknik Yetkinlikler](#yetkinlikler) &nbsp;&bull;&nbsp; [Monorepolar](#monorepolar) &nbsp;&bull;&nbsp; [Eğitim &amp; Deneyim](#deneyim)

</div>

---

<a id="profil"></a>
## Profesyonel Profil

Elektrik-Elektronik Mühendisliği lisans temeli üzerine Yapay Zeka yüksek lisansıyla uzmanlaşan, gömülü donanım seviyesinden dağıtık otonom yapay zeka sistemlerine kadar uçtan uca üretim yazılımları inşa eden Yapay Zeka Mühendisiyim. Çalışmalarım; deterministik mühendislik güvenilirliğini modern LLM ajanları, çok modlu bilgi geri çağırma ve gerçek zamanlı bilgisayarlı görü mimarileriyle birleştirmeye odaklanır:

- **Çoklu Ajan Orkestrasyonu, MCP & Otomasyon:** LangGraph/StateGraph (`interrupt()` / `Command(resume=...)` döngüsel HITL) ve `asyncio` paralel iş hatları, TypeScript/Python **Model Context Protocol (MCP)** sunucuları, deterministik kod tabanı mimari analizi ve ajan akış simülatörleri, n8n otonom iş akışları ve 2 adımlı güvenlik duvarlı ajan sistemleri tasarlıyorum.
- **Hibrit & Çok Modlu RAG (VLM + SQL + Vector):** Yerel (Ollama, Faster-Whisper, Vosk, Türkçe SBERT) ve bulut (Gemini, OpenAI, Groq) modellerini salt-okunur SQLite, FAISS/Qdrant/ChromaDB (Corrective RAG), Dense + BM25 + RRF hibrit arama, ücretsiz web arama fallback'i ve Pydantic v2 yapılandırılmış çıktılarla birleştiren halüsinasyon kontrollü sistemler geliştiriyorum.
- **Gerçek Zamanlı Bilgisayarlı Görü & 3D Geometri:** YOLOv8, MediaPipe, PyTorch (MLP/Autoencoder), OpenCV 2D/3D kamera metrolojisi (`solvePnP`, çift yönlü homografi, ArUco/EXIF kalibrasyonu), belge aydınlatma normalizasyonu/OCR ve uç donanım (Edge AI) çıkarım boru hatları kuruyorum.
- **Donanımdan Buluta & Full-Stack Ürünleştirme:** STM32 (C), ESP32 ve CAN Bus telemetrisinden AWS (S3, Athena) analitiğine; FastAPI (REST/SSE), Next.js 15 / React 19 / TypeScript, PySide6/Win32 masaüstü uygulamaları, mobil PWA, yerel Android (Kotlin), Docker Compose paketlemesi, GitHub Actions CI/CD, Dependabot ve otomatik test paketleriyle (Pytest/Vitest/Node Test) uçtan uca ürünler teslim ediyorum.

---

<a id="amiral-gemisi"></a>
## Öne Çıkan Amiral Gemisi Sistemler

<table>
  <tr>
    <td width="50%" valign="top">
      <h3 align="center"><a href="https://github.com/Rasittekin18/FastANPR--Real-Time-License-Plate-Recognition">FastANPR — Real-Time License Plate OCR</a></h3>
      <p align="center">
        <img src="https://img.shields.io/badge/YOLOv8-Object_Detection-0F172A?style=flat-square" />
        <img src="https://img.shields.io/badge/PaddleOCR-Text_Extraction-0284C7?style=flat-square" />
        <img src="https://img.shields.io/badge/OpenCV-Edge_Inference-4F46E5?style=flat-square" />
      </p>
      <p>Canlı IP kamera akışı, video dosyaları ve toplu görüntülerde araç plakalarını YOLOv8 ile tespit edip PaddleOCR ile <code>&gt;90%</code> doğrulukta okuyan gerçek zamanlı plaka tanıma boru hattı. Düşük kaynaklı ve gömülü/uç (Edge AI) ortamlarda düşük gecikmeli çıkarım için optimize edilmiştir.</p>
    </td>
    <td width="50%" valign="top">
      <h3 align="center"><a href="https://github.com/Rasittekin18/Bus-Connect">Bus-Connect — Vehicle Telemetry &amp; Cloud IoT</a></h3>
      <p align="center">
        <img src="https://img.shields.io/badge/STM32-CAN_Bus_(C)-0F172A?style=flat-square" />
        <img src="https://img.shields.io/badge/ESP8266_%2F_ESP32-MQTT_%26_HTTP-0284C7?style=flat-square" />
        <img src="https://img.shields.io/badge/AWS-IoT_Core_%7C_Lambda_%7C_Athena-4F46E5?style=flat-square" />
      </p>
      <p>Çift STM32 mimarisiyle (<code>F303RE</code> gerçek zamanlı 9 CAN sinyali + SD kart, <code>F446RE</code> Vector CANalyzer uyumlu ASC log kaydı) toplanan araç telemetrisini ESP8266 (MQTT &rarr; AWS IoT Core) ve ESP32 (HTTP &rarr; S3) üzerinden buluta aktaran; AWS Lambda (DBC çözümleme, JSON&rarr;CSV), AWS Athena ve Grafana ile izleyen endüstriyel IoT platformu.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3 align="center"><a href="https://github.com/Rasittekin18/generative-ai-llm-lab/tree/main/SecondBrain-Assistant">SecondBrain Assistant — Multi-Agent Learning Studio</a></h3>
      <p align="center">
        <img src="https://img.shields.io/badge/Gemini_3_Flash-Google_GenAI-0F172A?style=flat-square" />
        <img src="https://img.shields.io/badge/FastAPI-SSE_%26_SQLite-0284C7?style=flat-square" />
        <img src="https://img.shields.io/badge/Obsidian-Markdown_%26_Telegram-4F46E5?style=flat-square" />
      </p>
      <p>YouTube videolarını, web makalelerini ve ham notları 3 aşamalı paralel çoklu ajan hattıyla (<code>Ingestor</code> &rarr; <code>Synthesizer</code> &rarr; <code>Archivist</code>, <code>asyncio.gather</code>) işleyen öğrenme stüdyosu. Pydantic v2 yapılandırılmış Türkçe özet, düzenlenmiş tam transkript, aktif hatırlama tekrar kartları, Obsidian uyumlu <code>.md</code>/SQLite arşivi ve kotasız YouTube RSS kanal takibi sunar.</p>
    </td>
    <td width="50%" valign="top">
      <h3 align="center"><a href="https://github.com/Rasittekin18/generative-ai-llm-lab/tree/main/ReceiptGuard-AI">ReceiptGuard AI — Hybrid VLM + SQL + RAG Agent</a></h3>
      <p align="center">
        <img src="https://img.shields.io/badge/Ollama-Qwen3_%2F_Qwen2.5--VL-0F172A?style=flat-square" />
        <img src="https://img.shields.io/badge/SQLite-Read--Only_Guardrails-0284C7?style=flat-square" />
        <img src="https://img.shields.io/badge/Turkish_SBERT-FAISS_RAG-4F46E5?style=flat-square" />
      </p>
      <p>Fiş, fatura ve garanti belgelerini insan onaylı (Human-in-the-Loop) önizleme, belge düzenleme modalı ve SHA-256 tekrar kontrolü ile yapılandırılmış JSON'a çeviren hibrit ajan. Sayısal/tarihsel soruları kendi kendini düzelten salt-okunur <code>SELECT</code> SQLite yönlendirmesiyle, garanti/iade şartlarını Türkçe SBERT + FAISS RAG ile yanıtlar; kalıcı sohbet geçmişi ve UTF-8 BOM CSV dışa aktarım sunar (11 Pytest testi).</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3 align="center"><a href="https://github.com/Rasittekin18/generative-ai-llm-lab/tree/main/WP-PC-Pilot">WP-PC Pilot — WhatsApp PC Controller &amp; MCP Server (WIP)</a></h3>
      <p align="center">
        <img src="https://img.shields.io/badge/TypeScript-MCP_(stdio)-0F172A?style=flat-square" />
        <img src="https://img.shields.io/badge/Baileys-WhatsApp_Bridge-0284C7?style=flat-square" />
        <img src="https://img.shields.io/badge/Antigravity_SDK-Gemini_Worker-4F46E5?style=flat-square" />
      </p>
      <p>WhatsApp (Kendime Mesaj) üzerinden Windows bilgisayarı ve Antigravity/Gemini yapay zeka ajanlarını yöneten çift yönlü otomasyon köprüsü. JID/LID beyaz listesi, 2 adımlı 4 haneli onay kodları, <code>127.0.0.1</code> Bearer-token yerel API ve IDE ajanları için 6 araçlı <code>stdio</code> TypeScript MCP sunucusu içerir.</p>
    </td>
    <td width="50%" valign="top">
      <h3 align="center"><a href="https://github.com/Rasittekin18/computer-vision-projects/tree/main/SnapMeasure_3D">SnapMeasure 3D — Single-Reference 2D/3D Metrology PWA</a></h3>
      <p align="center">
        <img src="https://img.shields.io/badge/OpenCV-solvePnP_%2F_ArUco-0F172A?style=flat-square" />
        <img src="https://img.shields.io/badge/FastAPI-EXIF_%26_Homography-0284C7?style=flat-square" />
        <img src="https://img.shields.io/badge/PWA-WebRTC_%2B_Canvas-4F46E5?style=flat-square" />
      </p>
      <p>Ek derinlik donanımı olmadan standart kart, A4 kağıt veya ArUco işaretçi üzerinden santimetre hassasiyetinde 2D/3D ölçüm yapan mobil PWA. EXIF odak kalibrasyonu, çift yönlü homografi, Lab+Canny+DP otomatik boş zemin bulucu, çoklu 3D mobilya yerleşimi, SAT çarpışma ve &lt; 55 cm dar geçit analizi sunar.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3 align="center"><a href="https://github.com/Rasittekin18/generative-ai-llm-lab/tree/main/ArchLens-Studio">ArchLens Studio — Codebase Visualizer &amp; Agentic Flow Simulator</a></h3>
      <p align="center">
        <img src="https://img.shields.io/badge/Next.js_15-React_Flow-0F172A?style=flat-square" />
        <img src="https://img.shields.io/badge/FastAPI-Python_AST-0284C7?style=flat-square" />
        <img src="https://img.shields.io/badge/Zero_API_Key-Docker_%26_Desktop-4F46E5?style=flat-square" />
      </p>
      <p>Harici API anahtarı gerektirmeden yerel proje klasörlerini (Python AST, JS/TS import, FastAPI endpoint, Docker/Compose, <code>AGENTS.md</code>/<code>.claude/</code> yapıları) deterministik olarak tarayıp tıklanabilir sistem mimarisi çıkaran etkileşimli masaüstü/web aracı. Tek tıkla konsolsuz masaüstü başlatıcısı, kaynak kod önizlemesi, Pytest/Vitest test altyapısı ve Agentic Engineering akış simülasyonları (Context Stack, Ralph Loop, MCP vs Skills, Multi-Agent Swarm) sunar.</p>
    </td>
    <td width="50%" valign="top">
      <h3 align="center"><a href="https://github.com/Rasittekin18/generative-ai-llm-lab/tree/main/RepairCoach-AI">RepairCoach AI — Differential Repair Coach (WIP)</a></h3>
      <p align="center">
        <img src="https://img.shields.io/badge/LangGraph-HITL_Interrupt-0F172A?style=flat-square" />
        <img src="https://img.shields.io/badge/ChromaDB-Corrective_RAG-0284C7?style=flat-square" />
        <img src="https://img.shields.io/badge/Gemini_Vision-Safety_Guardrail-4F46E5?style=flat-square" />
      </p>
      <p><code>LangGraph</code> <code>interrupt()</code>/<code>Command(resume=...)</code> döngüsüyle adım adım fiziksel eleme testleri yaptıran multimodal ev/cihaz tamir koçu. Gaz/voltaj/duman risklerinde DIY adımlarını kilitleyen <code>SafetyAssessment</code> kalkanı, yerel PDF kılavuzları için <code>ChromaDB</code> Corrective RAG, DuckDuckGo web yedeği ve <code>SqliteSaver</code> oturum kalıcılığı içerir.</p>
    </td>
  </tr>
</table>

---

<a id="uygulamalar"></a>
## Üretim Uygulamaları & Bağımsız Repolar

| Uygulama | Alan | Mimari & Öne Çıkan Özellikler | Temel Teknolojiler |
| :--- | :--- | :--- | :--- |
| **[`DeepResearch AI (WIP)`](https://github.com/Rasittekin18/generative-ai-llm-lab/tree/main/DeepResearch-AI)** | Çok Ajanlı Araştırma | `Planner → Async Search/Scraping → TF-IDF RAG → Critic → Reporter` çok ajanlı boru hattıyla satın alma araştırması yapan, çelişki denetleyip kaynak linkli karşılaştırma matrisi üreten FastAPI + SSE web uygulaması. | FastAPI, SSE, Groq / Gemini, Pydantic v2, `ddgs`, `lxml`, SQLite |
| **[`LectureMind`](https://github.com/Rasittekin18/generative-ai-llm-lab/tree/main/LectureMind)** | Video & Ders RAG | `Faster-Whisper` + Silero VAD transkripsiyon, TextTiling/TF-IDF konu bölümleme, tıklanabilir `[MM:SS]` oynatıcı senkronizasyonlu Hibrit RAG (Dense + BM25 + RRF) ve sınav/ödev çıkarımı. | FastAPI, Faster-Whisper, Sentence-Transformers, BM25, yt-dlp |
| **[`ContextLingo`](https://github.com/Rasittekin18/generative-ai-llm-lab/tree/main/ContextLingo)** | Masaüstü NLP Asistanı | Windows genelinde `Alt+Q/W` ile panoyu bozmadan çalışan çift yönlü (EN-TR) bağlamsal çeviri ve yazma koçu; paralel yerel Hugging Face NER + çoklu LLM, LRU önbellek, SQLite defter ve QLoRA şablonu. | FastAPI, PySide6, Win32 API, Transformers (NER), QLoRA/PEFT |
| **[`n8n AI & Tech Agent`](https://github.com/Rasittekin18/generative-ai-llm-lab/tree/main/n8n-AI-News-Telegram-Agent)** | Otonom İş Akışı | Sıfır API maliyeti ve sıfır üçüncü parti eklenti ile yerel Ollama (`qwen2.5:3b`) tool-calling kullanarak günlük TR (Google News RSS) + Global (HN Algolia) AI bülteni üreten Telegram ajanı. | n8n, Ollama (`qwen2.5:3b`), HTTP Tool, RSS, Telegram API |
| **[`DocSnap Desktop v2.0`](https://github.com/Rasittekin18/computer-vision-projects/tree/main/DocSnap_Desktop)** | Belge Tarama & OCR | 6 stratejili köşe tespiti, perspektif düzeltme + Hough deskew, gölge giderme/beyazlatma, 8 noktalı stüdyo tuvali ve aranabilir OCR PDF / POS fiş CSV raporu (20 Pytest testi). | OpenCV, FastAPI, PyMuPDF, Tesseract-OCR, Pytest |
| **[`DeskPosture Guardian`](https://github.com/Rasittekin18/computer-vision-projects/tree/main/DeskPosture-Guardian)** | Gerçek Zamanlı Ergonomi | Mesafeden bağımsız iskelet takibi, `PostureMLP` ve PyTorch Autoencoder anomali tespiti, masaüstü yüzen durum rozeti, 20-20-20 mola takibi ve Streamlit analitik paneli (4 Pytest testi). | PyTorch, MediaPipe Pose, OpenCV, Streamlit, Tkinter |
| **[`JobFit AI`](https://github.com/Rasittekin18/applied-machine-learning/tree/main/JobFit_AI)** | Kariyer & ATS Analizi | PDF/DOCX CV ve iş ilanlarını hibrit skorla (%40 TF-IDF + %60 beceri) eşleştiren, 4 boyutlu Plotly radar ve 5-Fold CV çoklu model benchmark sunan web uygulaması (25 Pytest testi). | Scikit-Learn, TF-IDF, Streamlit, Plotly, PyMuPDF, Pytest |
| **[`AirTouch v2.1 Pro`](https://github.com/Rasittekin18/deep-learning-foundations/tree/main/AirTouch)** | Temassız Kontrol & Sesli AI | 21 noktalı 3D el iskeleti (`MediaPipe` + PyTorch Residual MLP), çevrimdışı Türkçe sesli komut (`Vosk`), dinamik YouTube açma, 4 katmanlı anti-spam koruması ve çift ekran PiP HUD (52 Pytest testi). | PyTorch, MediaPipe, Vosk TR ASR, OpenCV, Streamlit, Pytest |
| **[`Smart Wake-Up RL`](https://github.com/Rasittekin18/reinforcement-learning-lab/tree/main/05-smart-wake-up-assistant)** | Pekiştirmeli Öğrenme & Mobil | Biyolojik sirkadiyen uyku simülasyonu, anti-hacking ödül şekillendirmeli PyTorch DQN, interaktif Q-Inspector Streamlit paneli ve sıfır bağımlılıklı yerel Android 14 (Kotlin) uygulaması (17 test). | PyTorch DQN, Gymnasium, Streamlit, Android (Kotlin), Pytest |
| **[`PhotoPDF Studio`](https://github.com/Rasittekin18/web-applications-showcase/tree/main/photo-to-pdf)** | İstemci PDF Stüdyosu | Sunucuya dosya yüklemeden tarayıcıda çalışan 7 araçlı kapsamlı PDF stüdyosu: Fotoğraf-PDF (doğal sıralama & belge tarama modu), Birleştir, Böl, Düzenle, PDF-Fotoğraf, Sıkıştır ve Türkçe Filigran/Sayfa Numarası. | Vanilla JS, `jsPDF`, `pdf-lib`, `PDF.js`, `JSZip`, Canvas API |
| **[`Vehicle Recognition System`](https://github.com/Rasittekin18/Vehicle-Recognition-System)** | Araç Tanıma & JSON AI | Görüntülerden araçların plaka, marka, model, renk ve gövde tipini tespit edip LLM/veritabanı entegrasyonuna hazır yapılandırılmış JSON çıktısı üreten bağımsız repo. | YOLOv8, FastANPR, PaddleOCR, MobileNetV3, Python |
| **[`Smart SubAudit`](https://github.com/Rasittekin18/SmartSubAudit)** | Finansal ML Denetimi | Dijital abonelikleri birim kullanım başına maliyet (Cost-per-Unit) metriğiyle analiz eden, ML kullanım tahmini, paket çakışma tespiti ve PDF raporlama sunan platform. | Python, Streamlit, SQLite, Scikit-Learn, Plotly, ReportLab |

---

<a id="yetkinlikler"></a>
## Uzmanlık Alanları & Teknik Yetkinlikler

<table>
  <thead>
    <tr style="background-color: #0F172A; color: #FFFFFF;">
      <th width="30%">Alan</th>
      <th width="70%">Teknolojiler, Mimariler &amp; Metodolojiler</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Otonom Ajanlar, Orkestrasyon &amp; MCP</b></td>
      <td>
        <img src="https://img.shields.io/badge/LangGraph-StateGraph-0F172A?style=flat-square&logo=langgraph&logoColor=white" />
        <img src="https://img.shields.io/badge/LangChain-v0.2%2B-1C3C3C?style=flat-square&logo=langchain&logoColor=white" />
        <img src="https://img.shields.io/badge/MCP-Model_Context_Protocol-4F46E5?style=flat-square" />
        <img src="https://img.shields.io/badge/Google_GenAI-Antigravity_SDK-0284C7?style=flat-square&logo=googlegemini&logoColor=white" />
        <img src="https://img.shields.io/badge/n8n-AI_Agents-EA4B71?style=flat-square&logo=n8n&logoColor=white" />
        <img src="https://img.shields.io/badge/Ollama-Local_LLM%2FVLM-1E293B?style=flat-square&logo=ollama&logoColor=white" />
        <br/>
        Çoklu Ajan Sistemleri (Multi-Agent Systems), ReAct Deseni, LangGraph HITL (<code>interrupt</code>/<code>resume</code>) Döngüleri, Paralel <code>asyncio</code> Yürütme, Pydantic v2 Yapılandırılmış Çıktılar, Ajan Akış Simülasyonu, Salt-Okunur SQL &amp; 2 Adımlı Güvenlik Duvarları.
      </td>
    </tr>
    <tr>
      <td><b>LLM, Hibrit RAG &amp; Ses/NLP</b></td>
      <td>
        <img src="https://img.shields.io/badge/Hugging_Face-Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black" />
        <img src="https://img.shields.io/badge/Qdrant-Vector_DB-DC2626?style=flat-square" />
        <img src="https://img.shields.io/badge/FAISS-Similarity_Search-008080?style=flat-square" />
        <img src="https://img.shields.io/badge/ChromaDB-Corrective_RAG-16A34A?style=flat-square" />
        <img src="https://img.shields.io/badge/Elasticsearch-Hybrid_Search-005571?style=flat-square&logo=elasticsearch&logoColor=white" />
        <img src="https://img.shields.io/badge/Faster--Whisper-ASR-0F172A?style=flat-square" />
        <img src="https://img.shields.io/badge/Vosk-Offline_TR_ASR-1E293B?style=flat-square" />
        <img src="https://img.shields.io/badge/SBERT-Multilingual%2FTR-4F46E5?style=flat-square" />
        <br/>
        Hibrit Arama (Dense + BM25 + RRF), Corrective RAG &amp; Batch Grader, Text-to-SQL + Vektör Yönlendirme, PEFT/QLoRA Fine-Tuning, Yerel NER, Çevrimdışı Türkçe Sesli Komut (ASR), TextTiling Semantik Konu Bölümleme ve Halüsinasyon Kontrolü.
      </td>
    </tr>
    <tr>
      <td><b>Bilgisayarlı Görü, 3D Geometri &amp; Edge AI</b></td>
      <td>
        <img src="https://img.shields.io/badge/OpenCV-4.x%2F5.x-5C3EE8?style=flat-square&logo=opencv&logoColor=white" />
        <img src="https://img.shields.io/badge/YOLOv8%2Fv9%2Fv10-00FFFF?style=flat-square&logo=yolo&logoColor=black" />
        <img src="https://img.shields.io/badge/PaddleOCR-1155CC?style=flat-square" />
        <img src="https://img.shields.io/badge/Tesseract--OCR-0F172A?style=flat-square" />
        <img src="https://img.shields.io/badge/MediaPipe-00897B?style=flat-square&logo=google&logoColor=white" />
        <img src="https://img.shields.io/badge/PyMuPDF-PDF_Vision-0284C7?style=flat-square" />
        <br/>
        Gerçek Zamanlı Nesne Tespiti &amp; ANPR, MobileNetV3 Sınıflandırma, 2D Çift Yönlü Homografi &amp; 3D <code>solvePnP</code> Metroloji, ArUco &amp; EXIF Kalibrasyonu, İskelet/Ergonomi Anomali Tespiti, Aydınlatma Normalizasyonu ve Edge Çıkarım.
      </td>
    </tr>
    <tr>
      <td><b>Makine Öğrenmesi &amp; Derin Öğrenme</b></td>
      <td>
        <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
        <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" />
        <img src="https://img.shields.io/badge/Gymnasium-Reinforcement_Learning-0081A7?style=flat-square" />
        <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" />
        <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" />
        <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" />
        <img src="https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white" />
        <br/>
        Pekiştirmeli Öğrenme (Tabular Q-Learning, Deep Q-Networks DQN, DCQL, Anti-Hacking Reward Shaping, Custom Gymnasium/Pygame Ortam Tasarımı), MLP, AutoEncoders, CNN, RNN/LSTM, ResNet, GANs, Topluluk Öğrenmesi (Ensemble), 5-Fold Çapraz Doğrulama, Özellik Mühendisliği, TF-IDF ve İstatistiksel Modelleme.
      </td>
    </tr>
    <tr>
      <td><b>Full-Stack, Masaüstü, Bulut &amp; Test</b></td>
      <td>
        <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white" />
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
        <img src="https://img.shields.io/badge/TypeScript-Node.js-3178C6?style=flat-square&logo=typescript&logoColor=white" />
        <img src="https://img.shields.io/badge/Next.js_15-React_Flow-0F172A?style=flat-square&logo=nextdotjs&logoColor=white" />
        <img src="https://img.shields.io/badge/React_19-Vite-61DAFB?style=flat-square&logo=react&logoColor=black" />
        <img src="https://img.shields.io/badge/PySide6-Win32_Desktop-41CD52?style=flat-square&logo=qt&logoColor=white" />
        <img src="https://img.shields.io/badge/Kotlin-Android_14-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
        <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" />
        <img src="https://custom-icon-badges.demolab.com/badge/AWS-IoT_Core_%7C_S3_%7C_Lambda_%7C_Athena-232F3E?style=flat-square&logo=aws&logoColor=white" />
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
        <img src="https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
        <img src="https://img.shields.io/badge/Dependabot-Automated_Updates-025E8C?style=flat-square&logo=dependabot&logoColor=white" />
        <img src="https://img.shields.io/badge/SQLite_%7C_Firebase-0F172A?style=flat-square&logo=sqlite&logoColor=white" />
        <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" />
        <img src="https://img.shields.io/badge/Pytest_%7C_Vitest-0F172A?style=flat-square&logo=pytest&logoColor=white" />
        <br/>
        Asenkron REST &amp; SSE Akışları, Next.js 15 + React Flow Mimari Görselleştirme, Mobil PWA (WebRTC/Canvas), İstemci PDF İşleme (<code>pdf-lib</code>/<code>PDF.js</code>), Yerel Android (Kotlin), Docker Compose Paketleme, GitHub Actions CI/CD, Dependabot ve Otomatik Test Paketleri.
      </td>
    </tr>
    <tr>
      <td><b>Gömülü Sistemler, IoT &amp; Donanım</b></td>
      <td>
        <img src="https://img.shields.io/badge/STM32_(C)-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white" />
        <img src="https://img.shields.io/badge/ESP32_%2F_ESP8266-E7352C?style=flat-square&logo=espressif&logoColor=white" />
        <img src="https://img.shields.io/badge/CAN_Bus-Automotive-D97706?style=flat-square" />
        <img src="https://img.shields.io/badge/Altium_Designer-A5915F?style=flat-square" />
        <img src="https://img.shields.io/badge/Proteus-0284C7?style=flat-square" />
        <br/>
        Araç Telemetrisi, MQTT / CAN Bus (DBC &amp; ASC), IoT Veri Toplama Katmanları, Güç Dönüşüm Devreleri (Flyback, PWM), Özel PCB Tasarımı, Osiloskop/Multimetre ile Donanım Doğrulama ve EMC/EMI Uyumluluğu.
      </td>
    </tr>
  </tbody>
</table>

---

<a id="monorepolar"></a>
## Tematik Monorepolar & Portföy Koleksiyonları

Tüm araştırma kodları, uçtan uca uygulamalar ve temel modüller mantıksal monorepolarda toplanmış ve kapsamlı dokümantasyonla sunulmuştur:

| Koleksiyon | Açıklama & Kapsam | Proje Hacmi | Temel Teknolojiler | CI Durumu |
| :--- | :--- | :-: | :--- | :-: |
| **[`generative-ai-llm-lab`](https://github.com/Rasittekin18/generative-ai-llm-lab)** | ArchLens Studio (AST + Next.js 15), DeepResearch AI (WIP), RepairCoach AI (LangGraph HITL + ChromaDB, WIP), SecondBrain Assistant, WP-PC Pilot (MCP), ReceiptGuard AI (VLM+SQL+RAG), LectureMind, ContextLingo, n8n Ollama ajanı ve Mistral-7B PEFT/QLoRA fine-tuning. | **15 Proje** | LangGraph, MCP, Next.js 15, ChromaDB, Google GenAI, Ollama, Docker | [![CI](https://github.com/Rasittekin18/generative-ai-llm-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/Rasittekin18/generative-ai-llm-lab/actions/workflows/ci.yml) |
| **[`reinforcement-learning-lab`](https://github.com/Rasittekin18/reinforcement-learning-lab)** | Smart Wake-Up RL Assistant Capstone (PyTorch DQN + Streamlit Q-Inspector + Android 14 Kotlin), Tabular Q-Learning, DQN (Experience Replay), özel Pygame ortam tasarımı ve Atari Pong DCQL görsel ajan mimarileri. | **5 Proje** | Gymnasium, PyTorch DQN, TensorFlow, Pygame, Kotlin Android | — |
| **[`computer-vision-projects`](https://github.com/Rasittekin18/computer-vision-projects)** | SnapMeasure 3D metroloji PWA, DocSnap Desktop v2.0 belge tarama/OCR stüdyosu, DeskPosture Guardian ergonomi asistanı, sürücü yorgunluk/şerit/otopark sistemleri, MediaPipe 3D takip ve YOLOv8 algılama. | **15 Proje** | OpenCV, MediaPipe, YOLOv8, PyTorch, FastAPI, Docker | [![CI](https://github.com/Rasittekin18/computer-vision-projects/actions/workflows/ci.yml/badge.svg)](https://github.com/Rasittekin18/computer-vision-projects/actions/workflows/ci.yml) |
| **[`applied-machine-learning`](https://github.com/Rasittekin18/applied-machine-learning)** | JobFit AI (Streamlit/NLP CV analizörü), yakıt tüketimi regresyonu, kalp krizi ve kanser sınıflandırması, Titanic, su kalitesi/mutluluk/uzay EDA çalışmaları ve 60+ algoritmik notebook. | **11 Proje** | Scikit-Learn, TF-IDF, Streamlit, Plotly, Docker, Pytest | [![CI](https://github.com/Rasittekin18/applied-machine-learning/actions/workflows/ci.yml/badge.svg)](https://github.com/Rasittekin18/applied-machine-learning/actions/workflows/ci.yml) |
| **[`deep-learning-foundations`](https://github.com/Rasittekin18/deep-learning-foundations)** | AirTouch v2.1 Pro (21-nokta el iskeleti + PyTorch + Vosk TR sesli kontrol), ANN, CNN, RNN/LSTM, ResNet, Transfer Learning, GANs, Denoising AutoEncoder ve çok görevli MNIST modeli. | **6 Proje** | PyTorch, TensorFlow, MediaPipe, Vosk, Streamlit, AutoEncoders | [![CI](https://github.com/Rasittekin18/deep-learning-foundations/actions/workflows/ci.yml/badge.svg)](https://github.com/Rasittekin18/deep-learning-foundations/actions/workflows/ci.yml) |
| **[`data-science-roadmap`](https://github.com/Rasittekin18/data-science-roadmap)** | Süpermarket fiyat trendleri ve sepet optimizasyonu (Tidy Data, Tukey IQR), Python & OOP mimarisi, Rent-a-Car simülasyonu, NumPy/Pandas veri işleme, Plotly görselleştirmeleri ve istatistik temelleri. | **6 Modül** | Python OOP, NumPy, Pandas, Plotly, Statistics, Pytest | [![CI](https://github.com/Rasittekin18/data-science-roadmap/actions/workflows/ci.yml/badge.svg)](https://github.com/Rasittekin18/data-science-roadmap/actions/workflows/ci.yml) |
| **[`web-applications-showcase`](https://github.com/Rasittekin18/web-applications-showcase)** | LearnLanguage (React 19/TypeScript/Vitest/Firebase), 7 araçlı tarayıcı tabanlı PhotoPDF Studio (birleştirme, bölme, sıkıştırma, filigran, belge tarama modu) ve Misafir Modu, çoklu tema, JSON yedekleme ve bulut senkronizasyonlu Planner App. | **3 Proje** | React 19, TypeScript, Vite, Vitest, Firebase, `pdf-lib` / `PDF.js` | [![CI](https://github.com/Rasittekin18/web-applications-showcase/actions/workflows/ci.yml/badge.svg)](https://github.com/Rasittekin18/web-applications-showcase/actions/workflows/ci.yml) |

---

<a id="deneyim"></a>
## Eğitim & Profesyonel Deneyim

### Eğitim
- **Yüksek Lisans: Yapay Zeka** — Bursa Teknik Üniversitesi *(Ekim 2026 – Günümüz)*
- **Lisans: Elektrik-Elektronik Mühendisliği** — Bursa Teknik Üniversitesi *(2021 – 2025)* | **GNO: 3.41 / 4.00**

### Profesyonel Deneyim
- **AKIA HESS — Uzun Dönem Stajyer** *(Eylül 2024 – Şubat 2025)*  
  STM32 mikrodenetleyicileri (C) ile gerçek zamanlı CAN Bus telemetri altyapısı tasarımı; Python/SQL ile veri işleme; AWS Athena ve S3 üzerinde ETL analitik boru hatları; Grafana filo izleme panelleri.
- **NEW MIND AI — Yapay Zeka Stajyeri** *(Temmuz 2024 – Eylül 2024)*  
  YOLO, PaddleOCR ve MobileNetV3 ile gerçek zamanlı araç ve plaka tanıma modelleri eğitimi; Qdrant vektör veritabanı ve Elasticsearch entegrasyonu; FastAPI RESTful model servisleri ve çıkarım otomasyonu.
- **UZMAN ELEKTRİK — Elektrik-Elektronik Mühendisliği Stajyeri** *(Haziran 2024 – Temmuz 2024)*  
  Proteus ile inverter PCB tasarımı, devre hata ayıklama, osiloskop ve multimetre ile donanım doğrulama testleri.

---

<div align="center">

**İletişim & İş Birliği**  
Otonom ajanlar, MCP/RAG sistemleri, bilgisayarlı görü ve gömülü telemetri mimarileri için:  
[rasittekin.com](https://www.rasittekin.com/) &bull; [linkedin.com/in/rasittekin](https://linkedin.com/in/rasittekin) &bull; [info@rasittekin.com](mailto:info@rasittekin.com)

</div>
