# 💈 AppBarbearia - Frontend

Um sistema moderno de agendamento para barbearias desenvolvido com **Next.js 14**, **TypeScript** e **Tailwind CSS**.

## 🚀 Sobre o Projeto

O **AppBarbearia Frontend** é a interface web do sistema de gerenciamento de agendamentos para barbearias. Permite que clientes façam agendamentos online e oferece funcionalidades administrativas para gerenciar serviços, barbeiros e agendamentos.

### ✨ Funcionalidades

- 🔐 **Autenticação** com NextAuth.js (Google OAuth)
- 📅 **Agendamento de serviços** com seleção de data, horário e barbeiro
- 👥 **Gerenciamento de barbeiros** (Admin)
- ⚙️ **Gerenciamento de serviços** (Admin)
- 📱 **Interface responsiva** e moderna
- ⏰ **Sistema de horários** flexível (30 em 30 minutos)
- 🕐 **Serviços com duração personalizada** (30, 60, 90 minutos, etc.)
- 📞 **Máscara para telefone** brasileiro
- 💰 **Formatação de preços** em Real (R$)

## 🛠️ Tecnologias Utilizadas

- **Next.js 14** (App Router)
- **TypeScript**
- **Tailwind CSS**
- **NextAuth.js** (Autenticação)
- **Radix UI** (Componentes)
- **React Hook Form**
- **Date-fns** (Manipulação de datas)
- **Lucide React** (Ícones)

## 🏗️ Arquitetura

O frontend se conecta com o **backend-barber** (API REST) para:

- Gerenciar usuários e autenticação
- CRUD de barbearias, serviços e barbeiros
- Sistema completo de agendamentos
- Controle de disponibilidade de horários

### 📂 Estrutura do Projeto

```
src/
├── app/
│   ├── _actions/          # Server Actions
│   ├── _components/       # Componentes reutilizáveis
│   ├── _lib/             # Configurações e utilitários
│   ├── _utils/           # Funções auxiliares
│   ├── agendamentos/     # Página de agendamentos
│   ├── barbearias/       # Páginas das barbearias
│   └── globals.css       # Estilos globais
├── services/             # Chamadas para API
└── ...
```

## 🚀 Como Executar

### Pré-requisitos

- Node.js 18+ 
- npm/yarn/pnpm
- Backend rodando (backend-barber)

### Instalação

1. **Clone o repositório**
```bash
git clone https://github.com/FilipeSantos22/frontend-barber.git
cd app_barber/frontend-barber
```

2. **Instale as dependências**
```bash
npm install
# ou
yarn install
# ou
pnpm install
# ou
bun install
```

3. **Configure as variáveis de ambiente**
```bash
cp .env.example .env.local
```

Edite o `.env.local` com suas configurações:
```env
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=seu-secret-aqui
GOOGLE_CLIENT_ID=seu-google-client-id
GOOGLE_CLIENT_SECRET=seu-google-client-secret
NEXT_PUBLIC_API_URL=http://localhost:3001
```

4. **Execute o projeto**
```bash
npm run dev
# ou
yarn dev
# ou
pnpm dev
# ou
bun dev
```

5. **Acesse no navegador**
```
http://localhost:3000
```

## 🔗 Backend

Este frontend funciona em conjunto com o **backend-barber**:
- **Repositório**: [backend-barber](https://github.com/FilipeSantos22/backend-barber)
- **Tecnologias**: Node.js, Express, PostgreSQL, Knex.js
- **Porta padrão**: 3001

## 📱 Funcionalidades Principais

### Para Clientes
- ✅ Login com Google
- ✅ Buscar barbearias próximas
- ✅ Agendar serviços
- ✅ Escolher barbeiro e horário
- ✅ Visualizar histórico de agendamentos
- ✅ Cancelar agendamentos

### Para Administradores
- ✅ Cadastrar novos barbeiros
- ✅ Gerenciar serviços e preços
- ✅ Definir duração dos serviços
- ✅ Controlar agendamentos

## 🎨 Interface

O sistema possui um design moderno e responsivo:

- **Dark Mode** por padrão
- **Componentes reutilizáveis** com Radix UI
- **Animações suaves** e feedback visual
- **Máscaras de input** para telefone e preço
- **Calendário interativo** para seleção de datas
- **Seleção visual** de horários disponíveis

## 📚 Learn More

Para saber mais sobre Next.js, consulte os seguintes recursos:

- [Next.js Documentation](https://nextjs.org/docs) - aprenda sobre recursos e API do Next.js
- [Learn Next.js](https://nextjs.org/learn) - tutorial interativo do Next.js
- [Next.js GitHub repository](https://github.com/vercel/next.js) - feedback e contribuições são bem-vindos!

## 🚀 Deploy

A maneira mais fácil de fazer deploy da sua aplicação Next.js é usar a [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme).

Consulte a [documentação de deployment do Next.js](https://nextjs.org/docs/app/building-your-application/deploying) para mais detalhes.

## 🤝 Contribuindo

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 👨‍💻 Autor

Desenvolvido com ❤️ por **[Seu Nome]**

- GitHub: [@seu-usuario](https://github.com/FilipeSantos22)
- LinkedIn: [Seu LinkedIn](https://www.linkedin.com/in/filipe-gomes22/)

---

⭐ Se este projeto te ajudou, deixe uma estrela!
