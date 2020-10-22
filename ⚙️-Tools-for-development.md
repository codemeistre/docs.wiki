## Extensões para navegadores web

- Refined GitHub: [Firefox](https://addons.mozilla.org/pt-BR/firefox/addon/refined-github-) | [Chrome](https://chrome.google.com/webstore/detail/refined-github/hlepfoohegkhhmjieoechaddaejaokhf)
- [Octotree](https://www.octotree.io)
- React Dev Tools: [Firefox](https://addons.mozilla.org/pt-BR/firefox/addon/react-devtools) | [Chrome](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)
- Redux Dev Tools: [Firefox](https://addons.mozilla.org/pt-BR/firefox/addon/reduxdevtools) | [Chrome](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd)
- [OctoLinker](https://octolinker.now.sh)
- JSON viewer: [Firefox](https://addons.mozilla.org/pt-BR/firefox/addon/jsonview) | [Chrome](https://chrome.google.com/webstore/detail/json-viewer/gbmdgpbipfallnflgajpaliibnhdgobh)
- [npmhub](https://npmhub.org)

## Utilitários para a base de código dos projetos

- Editor de código: [Visual Studio Code](https://code.visualstudio.com)
- Gerenciador de dependências para o NodeJS: [Yarn](https://yarnpkg.com) (v1.21)

## outros

- cliente REST para desktop: [Insomnia](https://insomnia.rest) (com o plugin [insomnia-plugin-faker](https://insomnia.rest/plugins/insomnia-plugin-faker)); pode ser usado para gerar a documentação da API
   + versão web inspirada no Postman: [Hoppscotch](https://hoppscotch.io)
- administrar SGBDs: [DBeaver](https://dbeaver.io)
- modelar diagramas de Engenharia de Software: https://mermaid-js.github.io
- visualizar o grafo de dependências de um package do NPM: http://npm.broofa.com
- [**checklist** para escolher um package NPM ideal](https://codeadrian.hashnode.dev/checklist-for-choosing-an-optimal-npm-package). Responder **não** para:
   + [ ] possui alguma vulnerabilidade? (conhecida): usar o [Snyk](https://snyk.io/vuln) para verificar isto.
   + [ ] está sendo mantido?: ver o score dele no [npms.io](https://npms.io); ir no repositório consultar o histórico de commits, número de issues e pull requests abertos; além da presença de algum disclaimer do autor/comunidade nesse sentido.
   + [ ] possui bugs que afetarão os seus casos de uso? eg: conflitos com outros packages; edge-case issue; problemas específicos de desempenho.
   + [ ] tem um tamanho aceitável? verificar no [Bundlephobia](https://bundlephobia.com)
   + [ ] como se compara em relação aos demais que resolvem o mesmo problema? verificar no [NPM compare](https://npmcompare.com), [NPM trends](https://www.npmtrends.com/)