### Clonando repositório

Para iniciar você deve ter uma cópia do nosso repositório remoto (Código aqui do GitHub), para esta finalidade usamos o comando `git clone` no qual permite que você puxe toda nossa base de códigos para sua máquina, incluindo todas as branch criada por outros membros.

```bash
git clone https://github.com/WelcomeToTheDjango/VotaExpress.git
```

> Perceba estou usando uma requisição https para rodar o comando clone, no GitHub você pode usar outros métodos desde que sua máquina esteja configurada. Confira mais [aqui](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository).

### Verificando se tudo ocorreu como esperado

Agora, automaticamente deve ter criado uma pasta chamada "VotaExpress" na raiz da pasta onde você rodou o comando `git clone`, entre nela pelo terminal e verifique o status do repositório local com os seguintes comandos.

```bash
cd VotaExpress
```

```bash
git status
```

Após rodar esses comandos você deve ver uma tela como essa abaixo:

![image](https://github.com/WelcomeToTheDjango/VotaExpress/assets/97265556/2d98ccb8-df04-4d00-b43b-00d3646ad83b)

A mensagem de retorno indica que você está na branch *release, que é a nossa principal, no entanto por motivos de organização de código, commit e revisões, esta branch é impossível de subir commit diretamente, você deve criar uma branch própria para isso.

Siga para o próximo passo [aqui](https://github.com/WelcomeToTheDjango/VotaExpress/wiki/Criando-sua-pr%C3%B3pria-branch)