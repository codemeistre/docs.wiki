# (1) 1-3-3
> - um repo com 1 módulo (usado por outros repos) e dois com 3 (workspaces Yarn para uso interno apenas)
> - o `cnode` e o `codeplay` ficarão em repos distintos
> - manter duas API's, um para cada cliente web, mas num único repo
> - manter os dois clientes web em um único repo

```
shared
├── src/
├── package.json        => [@codemeistre/shared]
└── yarn.lock
```

```
codemeistre-backend
├── common
│   ├── database/
│   ├── helpers/
│   ├── ...
│   └── package.json    => [@codemeistre-backend/common]
├── codeboard-api
│   ├── tsconfig.json
│   ├── package.json    => [@codemeistre-backend/codeboard-api]
│   └── ...
├── codebench-api
│   ├── tsconfig.json
│   ├── package.json    => [@codemeistre-backend/codebench-api]
│   └── ...
├── node_modules/
├── tsconfig.template.json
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

# (2) 1-1-3
> - um repo com 1 módulo (usado por outros repos), um outro com 1 móudlo, um om 3 (workspaces Yarn para uso interno apenas)
> - o `cnode` e o `codeplay` ficarãm em repos distintos
> - manter apenas uma única API para os diversos clientes web
> - manter os dois clientes web em um único repo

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


# (3) 1-5-3
> - um repo com 1 módulo (usado por outros repos), um outro com 1 móudlo, um om 3 (workspaces Yarn para uso interno apenas)
> - unificar todos os repositórios concentrados no ecossistema "backend" (backed by nodejs)
> - manter apenas uma única API para os diversos clientes web
> - unificar todos os repositórios concentrados no ecossistema "frontend"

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

---

#### Observações
- Para usar o repositório `codemeistre/shared` como dependência dos demais, teremos que usar a seguinte URL: `git+https://<REPO_ACCESS_TOKEN>:x-oauth-basic@github.com/codemeistre/shared#semver:^2.0.0`