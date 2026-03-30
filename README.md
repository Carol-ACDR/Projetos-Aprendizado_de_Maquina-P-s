# ⚙️ Análise de Vibração (Detecção de Falhas)

## 📌 Sobre o Projeto

Este projeto realiza análise de sinais de vibração para estudo de condições operacionais (ex: rotação de 2700 RPM), utilizando dados armazenados em arquivos `.npy`.

Os sinais são carregados e analisados diretamente no **Google Colab**.

---

## 🚀 Como executar

Este projeto foi desenvolvido para rodar no **Google Colab**.

### ▶️ Passos:

1. Abra o notebook no Colab
2. Monte o Google Drive
3. Execute as células na ordem

---

## 📂 Estrutura esperada dos dados

Os arquivos devem estar organizados no seu Google Drive da seguinte forma:

```bash id="9pxmf4"
MyDrive/
└── Vib/
    └── Rotacao_2700/
        ├── x_2700_25.npy
        ├── y_2700_25.npy
        ├── z_2700_25.npy
        └── gt_2700_25.npy
```

---

## 🔗 Caminho utilizado no código

```python id="rwrd9o"
base_path = "/content/drive/MyDrive/Vib"
```

---

## ⚠️ Importante

Os dados **não estão incluídos neste repositório** devido ao tamanho dos arquivos.

---

## ⬇️ Como obter os dados

Baixe os dados no link abaixo e coloque na pasta indicada:

```
https://drive.google.com/drive/folders/1eYyBZNSHYSM8dlglqGTyvH57Amd3q5vh?usp=sharing
```

---

---

## 📎 Observações

* É necessário montar o Google Drive no Colab:

```python id="87d7xq"
from google.colab import drive
drive.mount('/content/drive')
```

* Certifique-se de que os arquivos `.npy` estão no caminho correto
* Os dados são carregados diretamente como arrays NumPy

---


E coloque em:
Vib/Rotacao_2700/
