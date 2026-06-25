# 🧪 Engenharia de Prompts — Lab 1: "Quem Está Respondendo?"

Este repositório contém a implementação e os resultados do **Lab 1**, um experimento prático projetado para analisar o impacto do `system prompt` no comportamento e nas respostas de modelos de linguagem de grande porte (LLMs).

---

## 🎯 O Experimento

O teste consiste em manter a mensagem do usuário (*user message*) 100% idêntica e observar como a IA adapta sua linguagem com base nas instruções de contexto do sistema.

- **Mensagem do Usuário Fixa:** `"Explica o que é uma API."`
- **Script de Execução:** `aiService.js`
- **Modelo Utilizado:** `openai/gpt-oss-20b`

---

## 🔄 As Quatro Rodadas

| Rodada | Tipo de Prompt | Instrução do `system prompt` |
| --- | --- | --- |
| **1** | Vazio | *(Nenhum comando enviado ao sistema)* |
| **2** | Didático | `"Você é um professor explicando para uma criança de 10 anos."` |
| **3** | Técnico | `"Você é um desenvolvedor sênior respondendo para um colega de trabalho. Seja direto e técnico."` |
| **4** | Customizado | *(Prompt autoral criado pelo nosso grupo)* |

---

## 🚀 Como Executar o Projeto

1. **Clone este repositório:**
  
  ```bash
  git clone https://github.com
  cd seu-repositorio
  ```
  
2. **Instale as dependências:**
  
  ```bash
  npm install
  ```
  
3. **Configure as credenciais:**
  Crie um arquivo `.env` na raiz do projeto e insira sua chave de API:
  
  ```env
  API_KEY=sua_chave_aqui
  ```
  
4. **Rode o script do laboratório:**
  
  ```bash
  node aiService.js
  ```
  

---

🏁 *Laboratório prático de Inteligência Artificial e LLMs.*
