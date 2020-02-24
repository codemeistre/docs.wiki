# (1) 1-3-3
> um repo com 1 módulo (usado por outros repos) e dois com 3 (workspaces Yarn para uso interno apenas)

```
shared
├── src/
├── package.json        => [@codemeistre/shared]
└── yarn.lock
```

Separando as duas API's em módulos distintos mas com um módulo em comum para compartilhar os recursos do database e utilitários:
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

Separando os dois clientes web em módulos distintos mas com um módulo em comum para compartilhar utilitários e componentes:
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