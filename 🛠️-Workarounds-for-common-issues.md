# TypeScript
- `Could not find a declaration file for module 'module-name'`: [Uma solução](https://stackoverflow.com/a/50516783)  
Quando uma lib não tem o arquivo de definição de tipos (`.d.ts`) e não há um módulo `@type` (gerado pelo [DefinitelyTyped](http://definitelytyped.org)) ou o código JS não tem os tipos definidos.
- `Argument of type 'X' is not assignable to parameter of type 'Y'`, basta fazer um _casting_ da variável de tipo `X` para o tipo `Y` usando o [type assertion](http://www.typescriptlang.org/docs/handbook/basic-types.html#type-assertions) ou o [`as` operator](http://www.typescriptlang.org/docs/handbook/jsx.html#the-as-operator) para arquivos JSX ou TSX.
