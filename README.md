# 📊 JustNow Analytics - Sistema Inteligente de Cotações

> **Plataforma moderna para gestão, análise e negociação de preços com Inteligência Artificial.**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Neon](https://img.shields.io/badge/Neon-00E599?style=for-the-badge&logo=neon&logoColor=white)
![AI Powered](https://img.shields.io/badge/AI-Powered-FF4B4B?style=for-the-badge)

## 🚀 Sobre o Projeto

O **JustNow Analytics** é uma solução completa para otimizar o processo de compras corporativas. O sistema centraliza cotações de fornecedores, identifica automaticamente as melhores oportunidades e utiliza **Inteligência Artificial (LLMs)** para auxiliar na negociação e tomada de decisão.

---

## ✨ Funcionalidades Principais

### 1. 📈 Dashboard Interativo
- **Análise Automática**: Identifica instantaneamente o **Melhor Preço**, **Fornecedor Vencedor** e compara com a segunda melhor oferta.
- **Visualização Clara**: Tabelas dinâmicas com ordenação e paginação otimizada.

### 2. 🤖 Negociação com IA (Agentic Negotiation)
- **Comparativo Inteligente**: Selecione dois fornecedores e um SKU.
- **Geração de E-mails**: A IA analisa a diferença de preços e escreve automaticamente um e-mail persuasivo para o fornecedor mais caro, utilizando argumentos baseados em dados reais para solicitar descontos.

### 3. 💬 Chatbot Especialista (RAG)
- **Assistente Virtual**: Converse com seus dados! Pergunte *"Qual o menor preço do SKU 1001?"* ou *"Quem é o fornecedor mais barato?"*.
- **Contexto em Tempo Real**: O Chat tem acesso aos dados atualizados do banco de dados para respostas precisas.

### 4. 🗄️ Gestão de Dados Robusta
- **Banco de Dados na Nuvem**: Integração nativa com **Neon (PostgreSQL)**.
- **Performance**: Consultas otimizadas com Views SQL e paginação via backend.

## 🛠️ Tecnologias Utilizadas

- **Backend**: Python (Flask), Psycopg2
- **Banco de Dados**: PostgreSQL (Neon Tech)
- **Frontend**: HTML5, CSS3 Moderno (Animações, Design Responsivo), JavaScript Puro
- **Integração AI**: OpenRouter API (Conexão com LLMs avançados)
- **Deploy**: Preparado para Vercel

## 📸 Video




https://github.com/user-attachments/assets/e3776b9b-065f-4670-a30b-5aaa329f923f


---

## 🚀 Como Rodar Localmente

1. **Clone o repositório**
   ```bash
   git clone https://github.com/VictorVinhaesDeveloper/Analise-Dados-Justnow.git
   cd Analise-Dados-Justnow
   ```

2. **Crie um ambiente virtual**
   ```bash
   python -m venv venv
   # Windows
   .\venv\Scripts\activate
   # Linux/Mac
   source venv/bin/activate
   ```

3. **Instale as dependências**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure as Variáveis de Ambiente**
   Crie um arquivo `.env` na raiz e adicione:
   ```env
   DATABASE_URL=sua_string_de_conexao_neon_postgres
   OPENROUTER_API_KEY=sua_chave_api_openrouter
   ```

5. **Execute o projeto**
   ```bash
   python app.py
   ```
   Acesse `http://localhost:5000` no seu navegador.

---

## ☁️ Deploy

O projeto conta com configuração `vercel.json` pronta para deploy na **Vercel**. Basta importar o repositório e configurar as variáveis de ambiente no painel da Vercel.

---

<p align="center">
  Desenvolvido com 💙 por Victor Vinhaes
</p>
