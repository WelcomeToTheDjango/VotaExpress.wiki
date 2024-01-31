### Pré-requisitos

Para estar vendo esse artigo você deve já ter visto como fazer o clone do nosso repositório VotaExpress, caso contrário visite o artigo [aqui](https://github.com/WelcomeToTheDjango/VotaExpress/wiki/Como-contribuir-no-projeto%3F).

### Selecionando branch de desenvolvimento

Se você seguiu o tutorial de como clonar o repositório, então deve estar selecionado na branch `*release`, no VotaExpress usamos de uma branch exclusiva para o desenvolvimento chamada `dev`, que por padrão ela já vem no seu repositório quando você executou o comando `git clone`.

Para trocar da branch `*release` para `dev` use o comando:

```bash
git checkout dev
```

Agora você deve encontrar um output parecido com esse:

![terminal-image](https://github.com/WelcomeToTheDjango/VotaExpress/assets/97265556/a03b745d-ed27-42f7-bd8a-aa6952879189)

> O `*` indica em qual branch você está atualmente, nesse caso quando o comando `git branch` foi executado eles listou as branch atuais e indicou que a dev estava selecionada, do jeito que esperamos.

### Criando uma branch pra você

Tudo já está configurado para você começar a contribuir com as últimas alterações feita pelos outros membros, para isso você precisa criar uma branch para você identificando, seu nome, que tipo de contribuição será e onde do código sua alterações estão afetando.

Não se assuste o comando é bem simples, veja um exemplo de onde eu vou fazer um commit com meu nome ele é uma `feature` e afetará os models

```bash
git checkout -b lopes_feat/models
```

O comando acima automaticamente cria uma branch e muda diretamente pra ela por causa do parâmetro `-b`, você já pode iniciar suas contribuições normalmente a partir desta etapa.