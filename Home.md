- Referências gerais: https://github.com/codemeistre/docs/wiki (uso interno apenas)

## Diretrizes para o desenvolvimento neste repositório
> enquanto não há um _release workflow_ automatizado.

- Ao publicar uma nova versão (ex: `1.2.3`) de uma lib do diretório `./packages` (ex: `foo`), a mensagem de commit deve ser do tipo **chore**, com escopo **release** e descrição referente à nova versão, ex: `foo@v1.2.3`. Além disso, a alteração do arquivo `package.json` (um bump da versão, por exemplo) deve estar nesse mesmo commit para que o job responsável pela publicação no NPM seja disparado.
