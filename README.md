# FIAP - Faculdade de Informática e Administração Paulista

---

## Nome do projeto

CardioIA - Ir Além 1 - Fase 2

---

## Nome do grupo

CardioIA Team

---

## 🧑‍💻 Integrantes:

* Maison Wendrel Bezerra Ramos – RM: 565616
* Italo Domingues – RM: 561787

---

## 🧑‍🏫 Professores:

### Tutor(a)

* Caique Nonato da Silva Bezerra

### Coordenador(a)

* André Godoi Chiovato

---

## 📄 Descrição

O CardioIA é um sistema inteligente desenvolvido com o objetivo de auxiliar na detecção de doenças cardíacas por meio da aplicação de técnicas de Machine Learning integradas a uma aplicação web.

O projeto foi construído utilizando um modelo supervisionado treinado a partir de dados clínicos reais, contendo variáveis como idade, pressão arterial, colesterol, frequência cardíaca, entre outras. Esses dados foram utilizados para identificar padrões associados à presença de doenças cardíacas.

O modelo foi treinado em ambiente Python utilizando bibliotecas voltadas à ciência de dados e posteriormente exportado no formato `.h5`, permitindo sua reutilização em um ambiente de produção.

A arquitetura do sistema foi dividida em duas camadas principais:

* **Backend (Python)**: responsável por carregar o modelo treinado, receber os dados via requisição HTTP e retornar a predição.
* **Frontend (React + Vite)**: responsável pela interface do usuário, onde os dados são inseridos e enviados para a API para processamento.

Durante o desenvolvimento, foram aplicados conceitos importantes como:

* Pré-processamento de dados
* Treinamento e validação de modelo
* Serialização de modelo (.h5)
* Integração entre frontend e backend via API
* Organização modular do projeto

O projeto se insere no contexto do IR Além como uma solução interdisciplinar que combina Inteligência Artificial, desenvolvimento web e análise de dados para resolver um problema real da área da saúde.

---

## 🔗 Base de Dados

O modelo foi treinado utilizando o seguinte dataset público disponível no Kaggle:

👉 https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset

O dataset contém atributos clínicos de pacientes utilizados para prever a presença de doenças cardíacas.

---

## 🎥 Vídeo do Projeto

Demonstração do funcionamento do sistema:

👉 **https://youtu.be/S3k6x3lxBZc?si=JKzguSZA6tq05xE3**

---

## 📁 Estrutura de pastas

Dentre os arquivos e pastas presentes na raiz do projeto, definem-se:

* .github: Arquivos de configuração do GitHub
* assets: Recursos como imagens e arquivos auxiliares
* config: Arquivos de configuração do projeto
* document: Documentações complementares
* scripts: Scripts auxiliares (deploy, automações, etc.)
* src: Código fonte principal do projeto
* backend: API em Python com modelo de IA
* frontend: Interface web desenvolvida em React
* README.md: Documentação principal do projeto

---

## 🔧 Como executar o código

### Pré-requisitos

* Python 3.x
* Node.js
* npm
* VS Code

---

### ▶ Backend

```bash
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

---

### ▶ Frontend

```bash
cd frontend/cardioia
npm install
npm run dev
```

---

## 📦 Histórico de lançamentos

* 0.5.0 - Integração completa entre frontend e backend
* 0.4.0 - Implementação da API com carregamento do modelo
* 0.3.0 - Treinamento e exportação do modelo (.h5)
* 0.2.0 - Análise exploratória e tratamento dos dados
* 0.1.0 - Estrutura inicial do projeto

---

## 📜 Licença

Projeto acadêmico desenvolvido para a FIAP.
