### Pré-requisitos

Para estar vendo esse artigo você deve já ter visto como fazer o clone do nosso repositório VotaExpress, caso contrário visite o artigo aqui.

### Selecionando branch de desenvolvimento

Se você seguiu o tutorial de como clonar o repositório, então deve estar selecionado na branch `*release`, no VotaExpress usamos de uma branch exclusiva para o desenvolvimento chamada `dev`, que por padrão ela já vem no seu repositório quando você executou o comando `git clone`.

Para trocar da branch `*release` para `dev` use o comando:

```bash
git checkout dev
```

Agora você deve encontrar um output parecido com esse:

![terminal-image](https://github.com/WelcomeToTheDjango/VotaExpress/assets/97265556/a03b745d-ed27-42f7-bd8a-aa6952879189)

> O `*` indica em qual branch você está atualmente, nesse caso quando o comando `git branch` foi executado eles listou as branch atuais e indicou que a dev estava selecionada, do jeito que esperamos.
