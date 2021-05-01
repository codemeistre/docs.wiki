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

## Utilitários para modelagem

- para criar diagramas Mermaid: https://mermaid-js.github.io/mermaid
- para criar diagramas variados: https://app.diagrams.net
- para criar diagramas UML: http://www.plantuml.com
- para desenhos variados: https://excalidraw.com
- para diagrams variados: https://whimsical.com

## outros

- cliente REST para desktop: [Insomnia](https://insomnia.rest) (com o plugin [insomnia-plugin-faker](https://insomnia.rest/plugins/insomnia-plugin-faker)); pode ser usado para gerar a documentação da API
   + versão web inspirada no Postman: [Hoppscotch](https://hoppscotch.io)
- administrar SGBDs: [DBeaver](https://dbeaver.io)
- modelar diagramas de Engenharia de Software: https://mermaid-js.github.io https://plantuml.com
- visualizar o grafo de dependências de um package do NPM: http://npm.broofa.com
- para buscar bibliotecas no NPM registry: https://npms.io https://libraries.io/

### Checklist para escolher um package NPM ideal
Responder **não** para:
   + [ ] possui alguma vulnerabilidade? (conhecida): usar o https://snyk.io/advisor para verificar isto.
   + [ ] está sendo mantido?: ver o score dele no [npms.io](https://npms.io); ir no repositório consultar a data do último release, histórico de commits, número de issues e pull requests abertos; além da presença de algum disclaimer do autor/comunidade nesse sentido
   + [ ] possui bugs que afetarão os seus casos de uso? eg: conflitos com outros packages; edge-case issue; problemas específicos de desempenho.
   + [ ] tem um tamanho aceitável?
   + [ ] como se compara em relação aos demais que resolvem o mesmo problema? verificar no [NPM compare](https://npmcompare.com) ou no https://jsdiff.dev