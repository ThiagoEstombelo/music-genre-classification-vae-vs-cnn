# music-genre-classification-vae-vs-cnn
Classificação de Gêneros Musicais com Deep Learning Comparação entre CNN e Data Augmentation com VAE

## Visão Geral

Este projeto investiga a classificação automática de gêneros musicais a partir de espectrogramas MEL utilizando redes neurais convolucionais (CNNs), comparando o desempenho de um modelo baseline com um modelo treinado com dados sintéticos gerados por um Variational Autoencoder (VAE).

O objetivo central é avaliar se o uso de data augmentation neural via VAE contribui para melhorar a capacidade de generalização do classificador.

## Contexto do Problema

A classificação de gêneros musicais é um problema clássico em Music Information Retrieval (MIR), envolvendo a identificação de padrões rítmicos, harmônicos e espectrais.

Com o uso de espectrogramas como entrada, CNNs conseguem capturar estruturas tempo-frequenciais relevantes de forma eficiente.

No entanto, a limitação de dados é um problema recorrente — motivando o uso de modelos generativos como VAEs para expansão do dataset.

## Metodologia

### Pipeline geral
- Coleta de dados via YouTube (yt-dlp)
- Segmentação de áudios (10s)
- Conversão para espectrogramas MEL
- Treinamento de VAE para geração de dados sintéticos
- Treinamento de dois classificadores:
-- CNN baseline (dados reais)
-- CNN com dados gerados pelo VAE
- Avaliação comparativa
