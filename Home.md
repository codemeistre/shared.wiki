Referências gerais: https://github.com/codemeistre/docs/wiki (uso interno)

## Diretrizes para o desenvolvimento neste repositório

- O desenvolvimento das bibliotecas deve ser feito em branchs dedicadas a cada uma, no diretório `dev`. eg: `dev/feat-eslint-config-ts-react-app`. A branch **master deve conter apenas merges de Pull Requests**, será a _release branch_. Manter essa branch "livre" tornará possível adicionar um processo de CD para publicar a lib no NPM quando algum merge ou release for realizado com sucesso (ou usando a Action https://github.com/pascalgn/npm-publish-action). Entre outras vantagens.