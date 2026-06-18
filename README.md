# 🍫 ChocolaTech - Assistente Virtual de RH Integrado com IA

Este projeto consiste em um sistema híbrido de atendimento para o departamento de Recursos Humanos da empresa fictícia **ChocolaTech**. O bot foi construído utilizando a plataforma de automação **n8n** e está integrado diretamente ao **Telegram**, permitindo que colaboradores tirem dúvidas institucionais gerais ou consultem informações específicas em tempo real.

## 🚀 Funcionalidades

* **Atendimento Automatizado via Telegram:** Interface de usuário integrada via Webhooks em tempo real.
* **Filtros Inteligentes (Guardrails):** Roteamento lógico para otimização de requisições.
* **Gerenciamento de Memória por Usuário:** Uso de `Session ID` para manter o contexto e histórico de cada chat de forma isolada.
* **Consulta a Dados Estruturados (SQL):** Integração com banco de dados relacional (MySQL hospedado no Railway).
* **Pesquisa Semântica (RAG):** Consulta a documentos não estruturados da empresa através de uma Vector Store.

---

## 🛠️ Arquitetura do Projeto e Fluxo do n8n

O grande diferencial deste projeto é a sua arquitetura híbrida otimizada, desenhada para reduzir custos com APIs de IA e acelerar o tempo de resposta (UX).

> ✨ **Melhoria implementada por conta própria:** Além do escopo tradicional da solução, adicionei um nó **Switch** logo na entrada do webhook. Isso faz com que o robô valide se a mensagem é um comando fixo antes de acionar desnecessariamente os modelos de linguagem.

### Como funciona o fluxo:

1. **Entrada:** O colaborador envia uma mensagem através do bot do Telegram.
2. **Triagem Avançada (Nó Switch):**
    * **Rota A (/ajuda):** Se o texto for exatamente o comando `/ajuda`, o sistema intercepta a mensagem e envia instantaneamente uma resposta estática formatada, **sem gastar tokens de IA**.
    * **Rota B (Fallback):** Se o usuário enviar uma dúvida comum (ex: *"Quantos dias de férias eu tenho?"*), o fluxo cai na saída padrão e aciona o **AI Agent**.
3. **Processamento do Agente de IA:** O agente (utilizando o modelo da Cohere) analisa a intenção e decide qual ferramenta acionar:
    * Busca dados dinâmicos do funcionário direto no banco de dados **MySQL**.
    * Busca respostas em políticas internas e manuais via **Simple Vector Store** (RAG).

---

## 📸 Demonstração do Fluxo

<img width="1158" height="620" alt="n8n final" src="https://github.com/user-attachments/assets/7d103b1e-6e5c-4555-b1b5-f03278943344" />



## 📸 Fluxo no Telegram
<img width="1021" height="605" alt="Hub Chat" src="https://github.com/user-attachments/assets/0c3f0c1b-a16c-406f-a7b4-d0addb2a3907" />

## 📸 Acesso ao Banco de Dados
<img width="1022" height="605" alt="HUB 2" src="https://github.com/user-attachments/assets/92ef974c-e8ff-4052-beca-52d601e5b30f" />




---

## 💻 Tecnologias Utilizadas

* **n8n:** Orquestração de workflows e automação de processos.
* **Telegram Bot API:** Interface e canal de comunicação com os usuários finais.
* **Cohere / OpenAI:** Modelos de inteligência artificial para processamento de linguagem natural.
* **MySQL:** Banco de dados relacional para persistência e consulta dos dados dos colaboradores.
* **Vector Store:** Banco vetorial para a estratégia de RAG (Geração Aumentada por Recuperação).

---

## 🧠 Aprendizados e Evolução Técnica

Desenvolver este assistente para a ChocolaTech me trouxe aprendizados profundos sobre o que significa levar um sistema de IA para o mundo real de forma madura:
* **Equilíbrio de Custos e Performance:** Descobri que uma boa engenharia de software e roteamento lógico (como o uso do Switch) importam tanto quanto a escolha do modelo de IA.
* **Dados Híbridos:** Unir o poder de respostas baseadas em dados exatos (SQL) com a flexibilidade de dados textuais (RAG) é a chave para criar assistentes verdadeiramente úteis para o mercado corporativo.

---
Feito por Rodrigo Gonçalves - Conecte-se comigo no [LinkedIn](https://www.linkedin.com/in/roogon/)
