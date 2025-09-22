# Reconhecimento Facial com Transfer Learning

Desafio proposto no **Bootcamp Machine Learning da BairesDev** na plataforma **DIO.me**. O objetivo é aplicar técnicas de **Transfer Learning** para realizar o **reconhecimento facial de múltiplos rostos em uma única imagem**, utilizando modelos de deep learning pré-treinados.

---

## 🎯 Objetivo

Reconhecer os rostos de **Neymar*, **Messi** e **Cristiano Ronaldo** em uma imagem de teste, utilizando um banco de dados personalizado com imagens de referência para cada pessoa.

---

## 🗂️ Estrutura do Projeto

```bash
desafio-reconhecimento-facial/
├── faces_db/
│   ├── neymar/
│   ├── cristiano/
│   └── messi/
├── teste/
│   └── teste.jpeg
├── results/
│   └── resultado_teste.jpeg
└── reconhecimento_facial.ipynb
```

---

##  Tecnologias Utilizadas

- **DeepFace**: biblioteca de reconhecimento facial que encapsula modelos pré-treinados como VGG-Face, Facenet, ArcFace, entre outros
- **VGG-Face**: modelo de deep learning utilizado para extração de embeddings faciais
- **OpenCV**: para leitura de imagens, desenho de bounding boxes e exibição dos resultados
- **Matplotlib**: para visualização das imagens processadas
- **Google Drive**: utilizado como repositório de dados no ambiente Colab

---

##  Funcionalidades Implementadas

- Detecção de múltiplos rostos em uma imagem
- Extração de embeddings faciais com o modelo VGG-Face
- Comparação com banco de dados personalizado usando métrica de distância cosseno
- Identificação dos rostos com nomes completos em caixa alta
- Exibição da imagem final com bounding boxes e nomes reconhecidos

---

##  Transfer Learning na Prática

Este projeto utiliza **Transfer Learning** ao reaproveitar o modelo pré-treinado `VGG-Face`, que já foi treinado com milhões de imagens de rostos. Em vez de treinar um modelo do zero, aplicamos esse conhecimento para reconhecer rostos específicos com um banco de dados pequeno e personalizado.

---

## 📷 Exemplo de Resultado

A imagem de teste é processada e os rostos são identificados com caixas verdes e os seguintes nomes:

- **NEYMAR**  
- **MESSI**  
- **CRISTIANO RONALDO**
  
![Resultado do reconhecimento facial](results/resultado_teste.jpeg)


---

## Melhorias

- O projeto ainda está em desenvolvimento.

---

### 📋 Fontes

  * DIO — Desafio de Recomendação por Imagens
  * [GitHub @Cantalixto](https://github.com/Cantalixto/desafios-bairesdev/tree/main/desafio-reconhecimento-facial)
---
