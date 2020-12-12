- Referências gerais: https://github.com/codemeistre/docs/wiki (uso interno apenas)

## Diretrizes para o desenvolvimento neste repositório

- Ao publicar uma nova versão (ex: `1.2.3`) de uma lib do diretório `./packages` (ex: `foo`), a mensagem de commit deve ser do tipo **chore**, com escopo **release** e descrição no formato `<package-name>@<semver>`,  
ex: `chore(release): foo@1.2.3` (ou apenas use o script: `./commit-bump-package foo`, após alterar a versão no `package.json` da lib `foo`)
Além disso, a alteração do arquivo `package.json` (um bump da versão, por exemplo) deve estar nesse mesmo commit para que o workflow responsável pela publicação no _NPM registry_ seja disparado automaticamente.
