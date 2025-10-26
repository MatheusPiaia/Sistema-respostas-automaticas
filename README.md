# 🎓 API e Aplicação Web – Plataforma de Aulas Interativas

# 📑 Índice

* [🎲 Instalação](#-instalação)

* [🧩 Descrição](#-descrição)

* [⚙️ Funcionalidades](#️-funcionalidades)

* [🛠 Tecnologias Utilizadas](#-tecnologias-utilizadas)

* [👨‍💻 Autor](#-autor)

# 🎲 Instalação

Recomenda-se iniciar o ambiente de desenvolvimento com o Node.js instalado (versão 18 ou superior).

📦 1. Clonar o repositório

💻 2. Iniciar o docker

```
docker compose up -d
```

💻 3. Instalar dependências

No diretório raiz (tanto para backend quanto para frontend), execute:
```
npm install
```
🚀 4. Executar o Backend

No diretório server, execute:
```
npm run dev
```

🌐 5. Executar o Frontend

No diretório web, execute:
```
npm run dev
```

Abra o navegador e acesse:

http://localhost:5173


A aplicação web estará disponível para uso local.

# 🧩 Descrição

Esta aplicação foi desenvolvida como parte de um projeto prático com foco em inteligência artificial aplicada à educação.
O sistema permite a criação de salas de aula virtuais, onde professores podem ministrar aulas online e alunos podem interagir com perguntas durante a transmissão.

A principal inovação é a integração com o modelo de IA Gemini, que analisa o conteúdo já explicado pelo professor e responde automaticamente às perguntas dos alunos relacionadas a temas previamente abordados.

O objetivo é tornar a experiência de ensino mais dinâmica e interativa, economizando tempo e reforçando o aprendizado dos alunos.

# ⚙️ Funcionalidades

🏫 Criação de salas de aula (pelo professor)

👨‍🎓 Acesso dos alunos às salas existentes

🎤 Transmissão de aulas online

💬 Envio de perguntas pelos alunos em tempo real

🤖 Respostas automáticas geradas pela IA Gemini, com base no conteúdo da aula

🧠 Análise de contexto para determinar se o assunto já foi explicado

🌍 Interface web responsiva desenvolvida em React + TypeScript

🔐 Autenticação e controle de acesso para professores e alunos

# 🛠 Tecnologias Utilizadas

Frontend:

- React

- TypeScript

- Vite

- TailwindCSS

Backend:

- Node.js

- Express

- Gemini API (Google)

- WebSocket / Socket.io (para comunicação em tempo real)

Outros:

- Git e GitHub para versionamento

- Dotenv para variáveis de ambiente

- Axios para consumo de APIs

- ESLint e Prettier para padronização de código

# 👨‍💻 Autor

<a href="https://github.com/MatheusPiaia">
 <img style="border-radius: 50%;" src="https://avatars.githubusercontent.com/u/185968337?s=400&u=b4f54f3c5ea4b83b959d508547adf7077fd2caf8&v=4" width="100px;" alt=""/>
 <br/></a> 

[![GitHub](https://badgen.net/badge/icon/github?icon=github&label)](https://github.com/MatheusPiaia)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Matheus-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/matheus-piaia-231647144)