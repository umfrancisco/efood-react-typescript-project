# Efood React TypeScript Project

> Desenvolvimento de uma aplicação web para o segmento de restaurantes, utilizando React e TypeScript. O projeto tem como objetivo criar uma interface interativa e responsiva, explorando conceitos de desenvolvimento frontend, componentização, gerenciamento de estado e organização de código.

[![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-blue.svg)](#licença)
[![Status](https://img.shields.io/badge/status-em%20concluído-green.svg)](#status-do-projeto)
<!-- Opcional: adicione badges de build, testes ou deploy -->

🔗 **Deploy:** [https://efood-react-typescript-project.vercel.app/](https://efood-react-typescript-project.vercel.app/)

---

## 📸 Demonstração

<!-- Substitua por um GIF curto, captura de tela ou vídeo demonstrando o fluxo principal -->
![Demonstração do projeto](./public/demo.gif)

---

## 🛠️ Tecnologias Utilizadas

- React
- TypeScript
- Vite
- Styled Components
- Redux Toolkit
- React Router Dom

---

## 🏗️ Arquitetura e Decisões Técnicas

- **Estrutura:**

```text
src/
├── components/   # UI reutilizável e foco visual
├── pages/        # Composição de tela e contexto de rota
├── services/     # Comunicação externa e contratos de dados
└── store/        # Estado global e transições previsíveis
```

---

## 🚀 Como Executar Localmente

### Pré-requisitos

Certifique-se de ter instalado na sua máquina:
- Node.js `v^24+`

### Passo a passo

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/umfrancisco/efood-react-typescript-project
   cd efood-react-typescript-project
   ```

2. **Instale as dependências:**
   ```bash
   npm install
   ```

4. **Execute a aplicação:**
   ```bash
   npm run dev
   ```

A aplicação estará disponível em `http://localhost:5173`

---

## 🔐 Variáveis de Ambiente

Crie um arquivo `.env` na raiz do projeto com base no `.env.example`:

| Variável | Descrição | Valor | Obrigatória |
| :--- | :--- | :--- | :---: |
| `VITE_API_URL` | API backend com os dados dos restaurantes | `https://api-ebac.vercel.app/api/efood` | Sim |

---

## 📄 Licença

Este projeto está sob a licença **MIT**. Veja o arquivo [LICENSE](./LICENSE) para mais detalhes.

---

## 👤 Autor

**Seu Nome**
- GitHub: [@umfrancisco](https://github.com/umfrancisco)
- LinkedIn: [linkedin.com/in/francisco-guitler](https://www.linkedin.com/in/francisco-guitler/)

---