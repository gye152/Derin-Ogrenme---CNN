# 🧠 Derin Öğrenme – CNN ile CIFAR-10 Görüntü Sınıflandırma

Bu proje, **CIFAR-10 veri seti** üzerinde **Convolutional Neural Network (CNN)** kullanarak görüntü sınıflandırma çalışmasını kapsamaktadır. Çalışma Google Colab ortamında geliştirilmiştir.

---

## 📂 Veri Seti
- **Kaynak:** CIFAR-10 (Keras datasets)
- **Boyut:** 60.000 renkli görüntü (32x32 piksel, RGB)
  - 50.000 eğitim, 10.000 test
- **Sınıflar (10 kategori):**
  - Uçak ✈️, Otomobil 🚗, Kuş 🐦, Kedi 🐱, Geyik 🦌, Köpek 🐶, Kurbağa 🐸, At 🐴, Gemi 🚢, Kamyon 🚚

---

## ⚙️ Veri Ön İşleme
- Piksel değerleri `0–255` aralığından **0–1** aralığına normalize edildi.
- Eğitim ve test setleri ayrıldı.
- Etiketler one-hot encoding ile dönüştürüldü.

---

## 🏗️ Model Mimarisi (CNN)
Model Keras/TensorFlow ile tanımlanmıştır. Tipik yapı aşağıdaki adımlardan oluşur:

- **Conv2D** + **ReLU** aktivasyon
- **MaxPooling2D**
- **Dropout** (overfitting’i azaltmak için)
- **Flatten**
- **Dense (Fully Connected Layer)**
- **Softmax çıkış katmanı (10 sınıf)**

---

## 📈 Eğitim
- **Optimizer:** Adam  
- **Loss Function:** Categorical Crossentropy  
- **Epochs:** 15 (erken durdurma uygulanabilir)  
- **Batch Size:** 64  

Eğitim sürecinde **accuracy** ve **loss** değerleri izlenmiş ve grafiklerle görselleştirilmiştir.

---

## 🔬 Kullanılan Teknolojiler
- Python  
- TensorFlow & Keras  
- NumPy, Matplotlib  

---
