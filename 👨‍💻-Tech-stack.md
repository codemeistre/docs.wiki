Informações sobre as principais partes (que podem ser publicamente expostas) do conjunto de tecnologias adotado no ambiente de desenvolvimento e administrativo do CodeMeistre, incluindo as bibliotecas de terceiros _(3rd-party libraries)_ que devem ser conhecidas pelo time por poderem fazer alguma diferença relevante nos projetos.
> **informar**: versão usada em ambiente de desenvolvimento, nome e a sua finalidade no contexto nos projetos. Além de um indicador de que se trata de um projeto de código-aberto.

## misc

<details>
<summary>Lista de ferramentas de propósito geral</summary>

### [Git](https://git-scm.com/)
- sistema para controle de versão dos códigos-fonte

### [Trello](https://trello.com)
- _versão web_
- organizador de tarefa em estilo Kanban
- usado para manter e controlar as tarefas de cada projeto

### ♻️ [KeePassXC](https://keepassxc.org/)
- _última versão_
- alternativa open-source ao 1Password
- poderá ser usado na parte administrativa dos projetos para gerar e gerenciar senhas/secrets

</details>

---

## Back-end

<details>
<summary>Lista de ferramentas usadas no lado backend</summary>

### ♻️ [TypeScript](https://www.typescriptlang.org)
- v4
- linguagem de programação que extende as capacidades do JavaScript, possibilitando a criação de aplicações complexas em JS mas evitando a produção de problemas comuns que o JS deixa passar silenciosamente.
Introduz tipagem no JS, funcionalidades do ECMAScript que ainda não são nativas no JS, etc

### ♻️ [Node.JS](https://nodejs.org)
- v14 _(em produção deve ser uma LTS)_
- ambiente de execução de códigos JavaScript
- ferramenta principal para a produção dos códigos que serão executados no navegador do usuário final

### ♻️ [NestJS](https://nestjs.com)
- v7
- framework progressivo para Node.JS
- ferramenta em que a API Rest principal está desenvolvida

### ♻️ [MySQL](https://www.mysql.com)
- v8
- Sistema de Gerenciamento de Banco de Dados que usa o _Structured Query Language_ (SQL)
- será usado para manter os dados/registros do sistema

### ♻️ [TypeORM](https://typeorm.io)
- v0.2
- um _Object-Relational Mapping_ que pode ser executado no Nodejs usando TypeScript ou JavaScript
- escolhido por ter maior compatibilidade com o TypeScript e ser mais robusto que o ORM [Sequelize](https://sequelize.org)

### ♻️ [Docker](https://www.docker.com) Plataform
- v1
- plataforma de contêineres para execuções de programas em ambientes isolados e seguros

</details>

---

## Front-end

<details>
<summary>Lista de ferramentas usadas no lado frontend</summary>

### ♻️ [TypeScript](https://www.typescriptlang.org)
- v4
- linguagem de programação que extende as capacidades do JavaScript, possibilitando a criação de aplicações complexas em JS mas evitando a produção de problemas comuns que o JS deixa passar silenciosamente.
Introduz tipagem no JS, funcionalidades do ECMAScript que ainda não são nativas no JS, etc

### ♻️ [React](https://pt-br.reactjs.org)
- v16
- biblioteca JavaScript baseada em componentes para criar interfaces de usuário interativas de maneira declarativa
- ferramenta essencial para o desenvolvimento das interfaces que serão usadas por usuários finais 

### ♻️ [Bootstrap](https://getbootstrap.com)
- v4
- framework web para o desenvolvimento do front-end

### ♻️ [Sass](https://sass-lang.com)
- v1.24
- pre-processador de CSS mais popular atualmente
- usado pelo template comprado
- para adicionar poder e elegância ao CSS básico; usando a sintaxe SCSS _(Sassy CSS)_

### ♻️ [PostCSS](https://postcss.org)
- v1
- ferramenta processador de CSS para automatizar operações CSS de rotina usando plugins escritos em JavaScript. 
- usado pelo `create-react-app` (vem com o plugin/lib [*Autoprefixer*](https://github.com/postcss/autoprefixer))

### ♻️ [React Redux](https://react-redux.js.org)
- v7
- _binding_ do [Redux](https://redux.js.org) para o React. O Redux que é uma biblioteca JavaScript para facilitar o gerenciamento do estado da aplicação React
- usado pelo template comprado

### ♻️ [ReactStrap](https://reactstrap.github.io)
- v8
- biblioteca de componentes de UI que usa o Bootstrap 4
- usado pelo template comprado

### ♻️ [React Router](https://github.com/ReactTraining/react-router)
- v5
- para usar roteamentos declarativos
- usado pelo template comprado

### ♻️ [Webpack](https://webpack.js.org)
- v4
- um _module bundler_ de JavaScript que permite dividir seu código em múltiplos módulos para serem lidos sob demanda.
- usado pelo create-react-app

### ♻️ [Babel](https://babeljs.io)
- v7
- transpilador JavaScript mais popular, usado para construir o código-fonte _prodcution-ready_
- usado pelo create-react-app

</details>