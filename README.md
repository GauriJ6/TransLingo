# **TransLingo – Hindi-to-English Transformer-Based Neural Machine Translation (NMT)**

A robust, cloud-optimized Transformer model designed for high-quality Hindi → English machine translation, featuring an automated checkpointing pipeline engineered to operate seamlessly on free-tier compute (Google Colab).

---

## ⭐ **Overview**

**TransLingo** is a sequence-to-sequence neural machine translation system built using the **Transformer architecture**.
The project focuses not only on translation quality, but also on creating a **resilient, cost-efficient cloud training pipeline** capable of training large NLP models on limited compute environments.

This project introduces a fault-tolerant training strategy using Google Colab, enabling long-duration model training without paid GPUs.

---

# 🚀 **Key Features**

✔ **Transformer-based encoder–decoder architecture**
✔ **Automatic checkpointing + recovery** for Colab session interruptions
✔ **Auto-pruning of old checkpoints** to conserve cloud storage
✔ **Efficient dataset preprocessing** using HuggingFace tokenizers
✔ **Zero-cost training workflow** using Colab + Google Drive
✔ **BLEU score evaluation** achieving **24.53** on IITB test dataset
✔ **Handles large parallel corpora** with batching and memory-efficient training
✔ **Reproducible pipeline** with full resume capability

---

# 📚 **Dataset**

### **Source:**

**IIT Bombay English–Hindi Parallel Corpus**
[http://www.cfilt.iitb.ac.in/iitb_parallel/](http://www.cfilt.iitb.ac.in/iitb_parallel/)

This is a high-quality, large-scale parallel dataset widely used in academic research for Indic NLP.

### **Processed Dataset (cleaned + tokenized):**

Processed version without back-translation (your version):
[https://drive.google.com/drive/folders/1N-tgPSn2SuvweU7e_WHJh5nhQeB1oh8t?usp=drive_link](https://drive.google.com/drive/folders/1N-tgPSn2SuvweU7e_WHJh5nhQeB1oh8t?usp=drive_link)

### **Dataset Stats**

| Split | Sentences    |
| ----- | ------------ |
| Train | ~1.5M lines  |
| Dev   | ~9,000 lines |
| Test  | 2,478 lines  |

---

# 🧠 **Model Architecture**

TransLingo implements a standard **Transformer Encoder–Decoder** with:

* Multi-Head Self Attention
* Positional Encoding
* Layer Normalization
* Feed-Forward Networks
* Teacher-Forcing for training
* Token-level Cross-Entropy Loss

Built using **PyTorch** (or TensorFlow, depending on your notebook).

---

# ☁️ **Cloud Training Pipeline (Fault-Tolerant + Free-Tier Optimized)**

Training large translation models on free-tier Colab typically breaks due to:

* Session timeouts
* Interruptions
* Limited GPU availability
* Low storage quotas

TransLingo solves these using a fully automated cloud pipeline.

---

# 🔧 **Pipeline Features**

### **1️⃣ Automatic Checkpointing**

Model checkpoints saved at regular steps to persistent Google Drive.

### **2️⃣ Seamless Resumption**

On relaunch, Colab:

* Checks for the newest checkpoint
* Resumes training from the last saved state
* Avoids losing progress

### **3️⃣ Auto-Pruning**

Older checkpoints automatically removed, retaining only the latest 1–2, preventing storage overflow.

### **4️⃣ Storage Optimization**

Reduces Google Drive load while allowing long training runs.

### **5️⃣ Zero-Cost Training**

Model fully trained within 24 hours on free-tier GPUs using repeated resumptions.

---

# 🔄 **Training Workflow**

1. Connect Google Drive
2. Load tokenizer + preprocessed dataset
3. Check for existing checkpoint
4. If present → resume; else → create new model
5. Train for available session time
6. Save checkpoint
7. Auto-delete old checkpoint versions
8. Stop or continue training next session

---

# 🧪 **Evaluation**

The model was evaluated using BLEU — the standard accuracy metric for machine translation.

### **✨ Final Result**

**BLEU Score: 24.53**
(on a 2,478-sentence test set)

This is competitive with many research benchmark models trained on the IITB corpus.


# 🛠️ **How to Run**

### **1. Clone the repo**

```bash
git clone https://github.com/GauriJ6/TransLingo.git
cd TransLingo
```

### **2. Install dependencies**

```bash
pip install -r requirements.txt
```

### **3. Run notebook in Google Colab**

Upload the training notebook from `notebooks/`.

### **4. Ensure Google Drive is connected**

### **5. Start training**

The notebook will automatically detect and resume from checkpoints.

---

# 🔮 **Future Improvements**

* Add **back-translation** for improved BLEU
* Implement **beam search** decoding
* Convert model to **ONNX** for faster inference
* Add a **web demo UI (Streamlit/FastAPI)**
* Add **Hindi→English→Hindi cyclic consistency loss**

