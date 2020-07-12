# 🗄️ [[ARQUIVADO]]: o conteúdo abaixo está aqui apenas para fins de registro.

***

# (1) N-2-2 ✔️
> - um repo com N módulos (workspaces Yarn, usado por outros repos; públicos) e dois com 2 (workspaces Yarn para uso interno apenas)
> - o `cnode` e o `codeplay` ficarão em repos distintos
> - manter duas APIs, um para cada tipo de cliente (admin e aluno), mas num único repo
> - manter os dois clientes web em um único repo ~ _controverso_

<details>

```
shared                   (*) público
├── packages/            => cada diretório é uma lib publicada no NPM
├── .prettierrc
├── .huskyrc
├── node_modules/
├── package.json
└── yarn.lock
```

```
backend
├── common              => podendo ser um 'virtual directory' caso o build seja customizado (https://www.typescriptlang.org/docs/handbook/module-resolution.html#virtual-directories-with-rootdirs)
│   ├── database/
│   ├── helpers/
│   └── ...
├── codeboard-api
│   ├── tsconfig.json
│   ├── package.json    => [@codemeistre/codeboard-api]
│   └── ...
├── codebench-api
│   ├── tsconfig.json
│   ├── package.json    => [@codemeistre/codebench-api]
│   └── ...
├── node_modules/
├── tsconfig.json
├── .prettierrc
├── .huskyrc
└── package.json
```

```
frontend
├── codeboard-web
│   ├── public/
│   ├── src/
│   ├── tsconfig.json
│   ├── package.json    => [@codemeistre/codeboard-web]
│   └── ...
├── codebench-web
│   ├── public/
│   ├── src/
│   ├── tsconfig.json
│   ├── package.json    => [@codemeistre/codebench-web]
│   └── ...
├── node_modules/
├── tsconfig.template.json
├── .prettierrc
├── .huskyrc
└── package.json
```

</details>

# (2) 1-1-3
> - um repo com 1 módulo (usado por outros repos), um outro com 1 módulo, um com 3 (workspaces Yarn para uso interno apenas)
> - o `cnode` e o `codeplay` ficarão em repos distintos
> - manter apenas uma única API para os diversos clientes web
> - manter os dois clientes web em um único repo

<details>

```
shared
├── src/
├── package.json        => [@codemeistre/shared]
└── yarn.lock
```

```
codemeistre-backend
├── src
│   ├── helpers/
│   ├── decorators/
│   ├── config/
│   ├── services/
│   ├── api
│   │   ├── controller/
│   │   └── middleware/
│   ├── database/
│   │   ├── entities/
│   │   ├── interfaces/
│   │   ├── migrations/
│   │   ├── subscribers/
│   │   └── transformers/
│   ├── tsconfig.json
│   └── ...
├── node_modules/
├── tsconfig.template.json
├── .gitattributes
├── .gitignore
├── .prettierrc
├── .prettierignore
├── package.json      => [@codemeistre/backend]
├── README.md
└── yarn.lock
```

```
codemeistre-frontend
├── common
│   ├── helpers/
│   ├── ...
│   └── package.json    => [@codemeistre/frontend-common]
├── codeboard-web
│   ├── public/
│   ├── src/
│   ├── tsconfig.json
│   ├── package.json    => [@codemeistre/frontend-codeboard-web]
│   └── ...
├── codebench-web
│   ├── public/
│   ├── src/
│   ├── tsconfig.json
│   ├── package.json    => [@codemeistre/frontend-codebench-web]
│   └── ...
├── node_modules/
├── tsconfig.template.json
├── .gitignore
├── .prettierrc
├── .huskyrc
└── package.json
```

</details>

# (3) 1-5-3
> - um repo com 1 módulo (usado por outros repos), um outro com 1 módulo, um com 3 (workspaces Yarn para uso interno apenas)
> - unificar todos os repositórios concentrados no ecossistema "backend" (backed by nodejs)
> - manter apenas uma única API para os diversos clientes web
> - unificar todos os repositórios concentrados no ecossistema "frontend"

<details>

```
shared
├── src/
├── package.json        => [@codemeistre-shared]
└── yarn.lock
```

```
codemeistre-backend
├── common
│   ├── database/
│   ├── helpers/
│   ├── ...
│   └── package.json    => [@codemeistre-backend/common]
├── codeplay
│   ├── ...
│   ├── tsconfig.json
│   └── package.json    => [@codemeistre-backend/codeplay]
├── cnode
│   ├── ...
│   └── package.json    => [@codemeistre-backend/cnode]
├── codeboard-api
│   ├── ...
│   ├── tsconfig.json
│   └── package.json    => [@codemeistre-backend/codeboard-api]
├── codebench-api
│   ├── ...
│   ├── tsconfig.json
│   └── package.json    => [@codemeistre-backend/codebench-api]
├── node_modules/
├── tsconfig.base.json
├── .gitignore
├── .prettierrc
├── .huskyrc
└── package.json
```

```
codemeistre-frontend
├── common
│   ├── helpers/
│   ├── ...
│   └── package.json    => [@codemeistre-frontend/common]
├── codeboard-web
│   ├── public/
│   ├── src/
│   ├── tsconfig.json
│   ├── package.json    => [@codemeistre-frontend/codeboard-web]
│   └── ...
├── codebench-web
│   ├── public/
│   ├── src/
│   ├── tsconfig.json
│   ├── package.json    => [@codemeistre-frontend/codebench-web]
│   └── ...
├── node_modules/
├── tsconfig.template.json
├── .gitignore
├── .prettierrc
├── .huskyrc
└── package.json
```

</details>

#### Alguns comandos caso queira trabalhar com os workspaces do Yarn (top-level package)
- `yarn workspace <workspace_name> <command>`: Executar o comando `<command>` no workspace `<workspace_name>`
- `yarn workspaces run <command>`: Executar um comando do Yarn em cada workspace
- `yarn workspaces info`: Mostrar a árvore de dependências do workspace

---

#### Observações

- Usar [workspaces do Yarn](https://classic.yarnpkg.com/en/docs/cli/workspace/) permitirá estruturar o repositório como na estrutura da direita na imagem abaixo:
[![Yarn workspaces](https://classic.yarnpkg.com/assets/posts/2018-02-15-nohoist/monorepo-2.svg)](https://classic.yarnpkg.com/blog/2018/02/15/nohoist/)
Algumas _3rd party libraries_ (eg: react-native) podem não funcionar bem com essa ideia de manter ela no `node_modules` do diretório pai. Será necessário usar a feature [nohoist](https://classic.yarnpkg.com/blog/2018/02/15/nohoist) do Yarn para forçar que ela seja instalada no `node_modules` do módulo de depende dela;
- Para usar o repositório `codemeistre/shared` como dependência nos demais, teremos que usar o seguinte formato de URL: `git+https://{REPO_ACCESS_TOKEN}:x-oauth-basic@github.com/codemeistre/shared#semver:^x.y.z`. O valor de `REPO_ACCESS_TOKEN` pode ser obtido [aqui](https://github.com/settings/tokens/new?scopes=repo&description=codemeistre-shared-access);
- Caso algum workspace _(pasta com `package.json` que está em um repo que utiliza o esquema de Workspaces do Yarn)_, precise usar uma versão de um outro workspace que não esteja no repo, então será necessário criar uma tag no Git para marcar o commit que tem essa versão, para que ela possa ser usada no lugar. Basta seguir os comandos abaixo:
```bash
git ls-tree HEAD # e identifique a hash da pasta desejada
git tag {pasta}-v{semver} {HASH_ANTERIOR} # para criar uma tag no Git sobre a hash da tree
git push origin --tags # para publicar todas as tags para o remoto
## Caso seja necessário:
git tag -d {tag} # apagar a tag localmente
git push origin :{tag} # apagar a tag do remoto
```
Isso é necessário pois a resolução do NPM/Yarn tentará procurar essa versão em algum registry público/privado. O link da versão seguirá o seguinte formato: `git+https://{REPO_ACCESS_TOKEN}:x-oauth-basic@github.com/codemeistre/{REPO_NAME}.git#{tag}`

- Existirá um único lockfile, localizado na raiz do projeto. Vide [Yarn issue #5428](https://github.com/yarnpkg/yarn/issues/5428)