# 🎵 Classificação de Gêneros Musicais com Deep Learning

## Comparação entre CNN e Data Augmentation com VAE

---

## 📌 Visão Geral

Este projeto investiga a classificação automática de gêneros musicais a partir de espectrogramas MEL utilizando redes neurais convolucionais (CNNs), comparando o desempenho de um modelo baseline com um modelo treinado com dados sintéticos gerados por um Variational Autoencoder (VAE).

O objetivo central é avaliar se o uso de **data augmentation neural** via VAE contribui para melhorar a capacidade de generalização do classificador. Informação detalhada pode ser encontrado em Artigo_ML_2und.pdf

## 📄 Artigo

Leia o artigo completo do projeto:

👉 [Baixar/visualizar artigo (PDF)](Artigo_ML_2und.pdf)
---

## 🧠 Contexto do Problema

A classificação de gêneros musicais é um problema clássico em **Music Information Retrieval (MIR)**, envolvendo a identificação de padrões rítmicos, harmônicos e espectrais.

Com o uso de espectrogramas como entrada, CNNs conseguem capturar estruturas tempo-frequenciais relevantes de forma eficiente.

No entanto, a limitação de dados é um problema recorrente — motivando o uso de modelos generativos como VAEs para expansão do dataset.

---

## ⚙️ Metodologia

### 🔹 Pipeline geral

1. Coleta de dados via YouTube (yt-dlp)
2. Segmentação de áudios (10s)
3. Conversão para espectrogramas MEL
4. Treinamento de VAE para geração de dados sintéticos
5. Treinamento de dois classificadores:

   * CNN baseline (dados reais)
   * CNN com dados gerados pelo VAE
6. Avaliação comparativa

---

### 🔹 Representação dos dados

* FFT: 2048
* Hop length: 512
* 96 filtros MEL
* Imagens RGB (224x224)

---

### 🔹 Modelos

#### 📌 VAE

* Espaço latente: 32 dimensões
* Loss: reconstrução + divergência KL
* Treinamento: 80 épocas

#### 📌 CNN (VGG16)

* Camadas convolucionais congeladas
* Camada densa final adaptada
* Otimizador: Adam
* Learning rate: 1e-4

---

## 📊 Resultados

Os resultados indicam que:

* O modelo **baseline (dados reais)** apresentou melhor desempenho
* O modelo com **dados gerados pelo VAE teve queda em performance**

📌 Métricas observadas:

* AUC: ~0.78 (baseline) vs ~0.68 (VAE) 
* Redução em F1-score e acurácia 

📌 Interpretação:

* O VAE gerou amostras com **baixa diversidade**
* Espectrogramas sintéticos ficaram **suavizados e menos informativos** 

---

## ⚠️ Limitações

* Dataset reduzido devido a mudanças no YouTube/yt-dlp 
* Baixa variabilidade prejudicou o aprendizado do VAE
* Dados sintéticos não enriqueceram o espaço de representação

---

## 💡 Conclusões

* Data augmentation com VAE **não trouxe ganho de generalização**
* Em cenários com poucos dados, pode **prejudicar o desempenho**
* A qualidade e diversidade do dataset são fatores críticos

---

## 🛠️ Tecnologias utilizadas

* Python
* TensorFlow / Keras
* Librosa
* NumPy / Pandas
* Matplotlib
* yt-dlp

---

## ▶️ Como executar

```bash
pip install -r requirements.txt
```

Abrir notebook:

```bash
jupyter notebook notebook/main.ipynb
```

Ou via Colab:
👉 https://colab.research.google.com/drive/1M3PwUUuNQWT47u0mSu71dcG3VLCdkb4-

---

## 📁 Estrutura do projeto

```bash
src/
notebook/
data/
outputs/
```

---

## 🚀 Possíveis melhorias

* Uso de datasets maiores (GTZAN, FMA)
* Data augmentation tradicional (pitch shift, time stretch)
* GANs em vez de VAE
* Fine-tuning completo da VGG16

---

## 👤 Autor

Projeto desenvolvido como estudo aplicado em Machine Learning e Deep Learning para áudio.
