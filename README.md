# Login Page 🔐

Aplicação web em Angular com fluxo completo de autenticação: telas de login e
cadastro, área do usuário protegida por guarda de rota e edição de perfil.

## Funcionalidades

- Login e cadastro de usuários (`pages/login` e `pages/signup`)
- Área do usuário com edição de perfil (`pages/user` e `pages/edit-user`)
- Proteção de rotas com `auth-guard`, para páginas que exigem login
- Serviços dedicados de autenticação, usuário, tema e clima
  (`services/login.ts`, `user.service.ts`, `theme.service.ts`,
  `weather.service.ts`)
- Componentes reutilizáveis de layout de login e campo de entrada
  (`componets/default-login-layout` e `componets/primaryinput`)
- Notificações visuais com ngx-toastr

## Tecnologias

- Angular 21 e TypeScript
- SCSS
- RxJS
- ngx-toastr

## Como rodar

Pré-requisitos: Node.js e npm instalados.

1. Clone o repositório:
   ```bash
   git clone https://github.com/lypeaugusto/Login-page.git
   cd Login-page
   ```
2. Instale as dependências:
   ```bash
   npm install
   ```
3. Suba o servidor de desenvolvimento:
   ```bash
   npm start
   ```
4. Abra `http://localhost:4200/` no navegador.

Para gerar a versão de produção: `npm run build:prod`.
Para rodar os testes: `npm test`.

## O que aprendi

- Estruturar uma aplicação Angular por páginas, componentes e serviços
- Controlar acesso a rotas com guardas de autenticação
- Consumir serviços externos (clima) e dar feedback ao usuário com
  notificações

## Autor

Felype Augusto — [GitHub](https://github.com/lypeaugusto)
