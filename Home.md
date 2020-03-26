- Referências gerais: https://github.com/codemeistre/docs/wiki (uso interno apenas)

## Diretrizes para o desenvolvimento neste repositório
> enquanto não há um _release workflow_ automatizado.

- Ao publicar uma nova versão (ex: `1.2.3`) de uma lib no diretório `./packages` (ex: `foo`), a mensagem de commit deve ser do tipo *chore*, com escopo *release* e descrição referente à nova versão. eg: `foo@v1.2.3`

<!-- //WIP
- O desenvolvimento das bibliotecas deve ser feito em branchs dedicadas a cada uma, no diretório `dev`. eg: `dev/feat-eslint-config-ts-react-app`. A branch **master deve conter apenas merges de Pull Requests**, será a _release branch_. Manter essa branch "livre" tornará possível adicionar um processo de CD para publicar a lib no NPM quando algum merge ou release for realizado com sucesso (ou usando a Action https://github.com/pascalgn/npm-publish-action). Entre outras vantagens.
-->