![Cabeçalho](../imagens/cabecalho.png)

# GitHub e remotos

Neste guia aprendes a guardar uma cópia do histórico do teu projeto noutro sítio, primeiro numa pasta e depois no GitHub. Envias para lá os commits novos e trazes os que fizeste noutro computador. Na escola, entras no GitHub no início da aula e sais no fim.

Usa os commits, o histórico e as tags dos temas 01 e 02. Rever: [Um commit guarda uma alteração com sentido](01-versoes-e-ambiente.md#um-commit-guarda-uma-alteração-com-sentido), [O git log mostra quem, quando e porquê](02-historico-e-documentacao.md#o-git-log-mostra-quem-quando-e-porquê) e [Uma tag dá nome a uma versão](02-historico-e-documentacao.md#uma-tag-dá-nome-a-uma-versão). Para praticar: [laboratório](laboratorios/03-github-e-remotos-laboratorio.md) e [ficha de exercícios](exercicios/03-github-e-remotos-exercicios.md).

## Neste guia

1. [Parte 1: O repositório remoto](#parte-1-o-repositório-remoto)
2. [Parte 2: Enviar e receber commits](#parte-2-enviar-e-receber-commits)
3. [Parte 3: O GitHub](#parte-3-o-github)
4. [Parte 4: O GitHub no VS Code](#parte-4-o-github-no-vs-code)
5. [Exemplo guiado: a Pokédex em dois computadores](#exemplo-guiado-a-pokédex-em-dois-computadores)

## Parte 1: O repositório remoto

### O histórico fica num só computador

O jogo do galo do Tiago está no portátil da escola, com todos os commits na pasta `.git`. Em casa, ele quer continuar o jogo. Leva uma cópia da pasta numa pen, muda o programa e faz commits em casa. Na aula seguinte, o portátil da escola não tem nenhum desses commits. Agora há duas pastas com histórias diferentes, e o problema dos ficheiros `jogo-final-a-serio.py` voltou. Se o portátil avariar, perde-se tudo o que só lá estava.

Falta um sítio comum, onde fique a cópia do histórico que todos os computadores partilham. É um **repositório remoto**: uma cópia do repositório noutro sítio, quase sempre num servidor na Internet, como o GitHub. O repositório que está no teu computador chama-se **repositório local**.

Cada computador tem o histórico inteiro, e o remoto guarda o histórico comum. Quando acabas um trabalho, envias os commits novos do local para o remoto. Quando começas noutro computador, trazes de lá os commits que ainda não tens.

```mermaid
flowchart LR
    E["Portátil da escola<br>repositório local"] -- "envia" --> R["GitHub<br>repositório remoto"]
    R -- "traz" --> E
    C["Computador de casa<br>repositório local"] -- "envia" --> R
    R -- "traz" --> C
```

O diagrama mostra dois repositórios locais e um remoto. Os dois computadores não falam um com o outro: cada um envia para o remoto e traz de lá.

### Para treinar, uma pasta faz de GitHub

Antes de usares o GitHub, treinas com um remoto que não precisa de Internet nem de conta: uma pasta do teu computador. Assim podes enganar-te à vontade, sem mexer no GitHub.

O comando que cria essa pasta é parecido com o do tema 01, com a opção `--bare` (em inglês, nu):

```bash
git init --bare -b main ../github-de-treino.git
```

Um repositório criado com `--bare` tem só o histórico. Não tem pasta de trabalho, e por isso não tem os ficheiros do projeto para editar: é como a pasta `.git` sozinha. É assim que o GitHub guarda os repositórios.

O `../` quer dizer a pasta de cima, e por isso a pasta nova fica ao lado da pasta onde estás, e não dentro dela. O nome acaba em `.git` para lembrar que a pasta só tem o histórico. A resposta é a do `git init`, com o caminho da pasta nova:

```text
Initialized empty Git repository in C:/Users/aluno/Documents/github-de-treino.git/
```

### O remoto tem um nome e um endereço

O repositório local precisa de saber onde está o remoto. Dás-lhe um nome e um endereço com `git remote add`:

```bash
git remote add origin ../github-de-treino.git
```

O nome é `origin`, que quer dizer origem, e é o nome que toda a gente usa para o remoto principal. O endereço, no treino, é o caminho para a pasta. No GitHub vai ser um endereço como `https://github.com/ana-exemplo/pokedex.git`. Os comandos que vêm a seguir são os mesmos nos dois casos.

Para veres os remotos de um repositório, usa `git remote -v`, com `-v` de *verbose*, que quer dizer com pormenor:

```text
origin	../github-de-treino.git (fetch)
origin	../github-de-treino.git (push)
```

Aparece o mesmo endereço duas vezes: um para trazer commits, `fetch`, e outro para os enviar, `push`. Se o `git remote -v` não responder nada, o repositório ainda não tem remoto.

### Clonar copia um repositório inteiro

A Ana Exemplo, que assina os commits da Pokédex, quer trabalhar nela também em casa. Os commits dela já estão no remoto, enviados como diz a parte 2. No computador de casa, que no treino é outra pasta do mesmo computador, não tem nenhuma cópia. Precisa de uma pasta com os ficheiros, com o histórico e com o remoto já configurado. Fazer `git init` e copiar os ficheiros não serve, porque o histórico ficava vazio.

**Clonar** é copiar um repositório remoto inteiro para uma pasta nova, com todos os commits e as tags. Faz-se com `git clone`, seguido do endereço do remoto e do nome da pasta nova:

```bash
git clone ../github-de-treino.git ../pokedex-casa
```

```text
Cloning into '../pokedex-casa'...
done.
```

A pasta `pokedex-casa` tem os ficheiros na pasta de trabalho e a pasta `.git`, com o histórico inteiro. Tem também o remoto `origin` já configurado, com o endereço de onde veio, escrito por inteiro. Não precisas de `git init` nem de `git remote add`.

O clone não leva a identidade, porque a identidade é uma configuração da pasta, e o remoto não a tem. Num clone novo, configuras outra vez o `user.name` e o `user.email`.

Descarregar em ZIP é diferente. O ZIP traz só os ficheiros, sem a pasta `.git`: não tem histórico nem remoto.

## Parte 2: Enviar e receber commits

### O git push envia os commits

O comando `git push` envia para o remoto os commits que ele ainda não tem. Da primeira vez, diz-se para onde:

```bash
git push -u origin main
```

O `origin` é o remoto, e o `main` é o histórico que se envia. O `-u` liga o teu `main` ao `main` do remoto, e por isso, das outras vezes, basta `git push`. A resposta acaba assim:

```text
To ../github-de-treino.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

Antes destas linhas podem aparecer outras, com contagens, que mostram o Git a enviar. A linha `main -> main` diz que o teu `main` foi para o `main` do remoto. A última diz que os dois ficaram ligados: o teu `main` passa a seguir o `main` do remoto.

O teu computador guarda o que sabe do remoto com o nome **origin/main**. É o estado do `main` do remoto da última vez que o teu computador falou com ele. No `git log --oneline`, aparece ao lado do commit onde está:

```text
e5ba263 (HEAD -> main, tag: v1.0, origin/main) Muda as capturas do Magikarp para 50
09ae78c Acrescenta ao README o que o programa faz
```

O nome `main` está ao lado do commit mais recente do teu histórico, e avança a cada commit novo. O `origin/main` faz o mesmo para o remoto, mas só se mexe quando o teu computador fala com ele. Aqui estão no mesmo commit, e por isso o remoto tem tudo o que tu tens. Num clone, ou depois do primeiro `git fetch`, aparece também `origin/HEAD`, que diz qual é o histórico principal do remoto. Não precisas de fazer nada com ele.

Depois de enviado, um commit já não é só teu: o remoto tem-no. Por isso, o `--amend` do tema 02 nunca se usa num commit enviado. Um engano num commit enviado corrige-se com um commit novo.

<details>
<summary>Para ires mais longe: o que é o [new branch]</summary>

Os históricos com nome, como o `main`, chamam-se ramos, *branches* em inglês. Um repositório pode ter vários, para experimentar uma ideia sem estragar o principal. O `[new branch]` diz que o ramo `main` ainda não existia no remoto e foi criado. Os ramos são o assunto do tema 04.

</details>

### As tags enviam-se à parte

O `git push` envia os commits, mas não envia as tags. Uma tag, como a `v1.0` do tema 02, envia-se com o nome dela:

```bash
git push origin v1.0
```

```text
To ../github-de-treino.git
 * [new tag]         v1.0 -> v1.0
```

O `[new tag]` diz que a tag ainda não existia no remoto. Daqui em diante, quem clonar o repositório recebe também a tag, e encontra a versão `v1.0` pelo nome. Quem já tinha o repositório recebe a tag nova com um `git fetch`, o comando da secção seguinte. Uma tag que fique só no teu computador não chega a mais nenhum.

### O git fetch traz os commits sem mexer nos teus ficheiros

A Ana fez um commit em casa e enviou-o. Na escola, antes de começar, corre o `git status`, que responde `Your branch is up to date with 'origin/main'.`. A resposta está desatualizada: o `git status` não vai ao remoto. Compara com o `origin/main` que o portátil guardou da última vez.

Para atualizar o que o computador sabe do remoto, usa `git fetch` (ir buscar). A resposta acaba assim:

```text
From ../github-de-treino
   e5ba263..9c5a9fe  main       -> origin/main
```

Se não houver nada novo no remoto, o `git fetch` não responde. Aqui, diz que o `origin/main` avançou do commit `e5ba263` para o `9c5a9fe`.

O `git fetch` traz para dentro da pasta `.git` os commits e as tags que ainda não tens, e avança o `origin/main`. Os teus ficheiros e o teu `main` ficam como estavam. Por isso o `git status` agora diz `Your branch is behind 'origin/main' by 1 commit`, e o `git log --oneline origin/main` mostra o commit que veio. Sem o `origin/main` no fim, a lista começava no teu `main`:

```text
9c5a9fe (origin/main, origin/HEAD) Acrescenta o Vulpix à Pokédex
e5ba263 (HEAD -> main, tag: v1.0) Muda as capturas do Magikarp para 50
09ae78c Acrescenta ao README o que o programa faz
```

O `origin/main` está um commit à frente do teu `main`:

```mermaid
flowchart LR
    A["e5ba263"] --> B["9c5a9fe"]
    M(["main"]) -.- A
    O(["origin/main"]) -.- B
```

O diagrama mostra os dois commits, do mais antigo para o mais recente, e onde está cada nome depois do `git fetch`. O `main` ficou no `e5ba263`, e o `origin/main` avançou para o `9c5a9fe`. Para veres o que esse commit muda, antes de o juntares aos teus ficheiros, usa `git diff main origin/main`. As linhas com `+` são as que vais receber.

### O git pull junta os commits do remoto aos teus

Depois de veres o que vem, juntas os commits ao teu `main` e aos teus ficheiros com `git pull` (puxar):

```text
Updating e5ba263..9c5a9fe
Fast-forward
 pokedex.py | 4 ++--
 1 file changed, 2 insertions(+), 2 deletions(-)
```

O `git pull` faz duas coisas seguidas: um `git fetch`, e depois junta o `origin/main` ao teu `main`. A pasta de trabalho muda, e o VS Code mostra logo o `pokedex.py` com as linhas novas.

`Fast-forward` quer dizer avançar: como não tinhas commits diferentes, o teu `main` só avançou até ao commit novo, onde está o `origin/main`. As outras linhas dizem que ficheiros mudaram, como a resposta de um commit. Se não houver nada novo no remoto, o `git pull` responde `Already up to date.`.

O `git fetch` é olhar antes de mexer: traz os commits e deixa-te ver o que vem. O `git pull` traz e mexe nos teus ficheiros. Quando não tens a certeza do que vem, começa pelo `git fetch`.

### Antes de começar, pull; no fim, push

Para o histórico ser um só, há uma rotina para cada vez que trabalhas no projeto, em qualquer computador:

1. Antes de começar, `git pull`, para trazeres o que fizeste noutro sítio.
2. Trabalhas e fazes os commits, como nos temas 01 e 02.
3. No fim, `git push`, para o remoto ficar com tudo.

O que acontece se te esqueceres? A Ana fez um commit na escola e não o enviou. Em casa, sem o commit da escola, fez outro commit, noutro ficheiro, e enviou-o. De volta à escola, o `git push` responde isto:

```text
To ../github-de-treino.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to '../github-de-treino.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. This is usually caused by another repository pushing to
hint: the same ref. If you want to integrate the remote changes, use
hint: 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

O envio foi recusado, `rejected`. O remoto tem um commit que tu não tens, o de casa. Se o Git aceitasse o envio, o commit de casa desaparecia do remoto. O `(fetch first)` e as linhas `hint` dizem o que fazer: trazer primeiro o que lá está.

Para resolver, juntas as duas histórias e envias outra vez:

```bash
git pull --no-rebase --no-edit
git push
```

O `--no-rebase` diz ao `git pull` que junte as duas histórias com um commit novo, o **commit de junção**. Esse commit tem dois commits antes dele: o teu e o que veio do remoto. O `--no-edit` aceita a mensagem que o Git escreve, `Merge branch 'main' of`, seguida do endereço do remoto, sem abrir o editor. Depois disso, o teu `main` tem tudo o que o remoto tinha, e o `git push` já é aceite.

```mermaid
flowchart LR
    A["Último commit em comum"] --> E["Commit da escola"]
    A --> C["Commit de casa"]
    E --> J["Commit de junção"]
    C --> J
```

O diagrama mostra as duas histórias. Separam-se depois do último commit que tinham em comum, uma com o commit da escola e outra com o de casa. O commit de junção volta a juntá-las.

Na Internet vais encontrar o `git push --force`, que envia na mesma e apaga do remoto os commits que não tens. Nunca o uses para resolver um envio recusado.

Com um remoto, o `git status` ganha uma linha que compara o teu `main` com o `origin/main`. Depois de um envio recusado, corre primeiro o `git fetch`: sem ele, o `git status` ainda não sabe do commit que lá está.

| O que o `git status` diz | O que quer dizer | O que fazes |
| --- | --- | --- |
| `Your branch is up to date with 'origin/main'.` | Tens o mesmo que o remoto, da última vez que falaste com ele | Nada |
| `Your branch is ahead of 'origin/main' by 1 commit.` | Tens 1 commit que o remoto não tem | `git push` |
| `Your branch is behind 'origin/main' by 1 commit, and can be fast-forwarded.` | O remoto tem 1 commit que tu não tens | `git pull` |
| `Your branch and 'origin/main' have diverged,` | Os dois têm commits que o outro não tem | `git pull --no-rebase --no-edit`, e depois `git push` |

## Parte 3: O GitHub

### A conta e o email privado

O GitHub é o remoto que vais usar a sério. Cada aluno tem a sua conta, que cria na aula em `github.com`, com o email da escola, se o tiver, ou com um email seu.

O GitHub pede um email, uma palavra-passe e um nome de utilizador, o nome que aparece em todos os endereços da tua conta, como `github.com/ana-exemplo`. É público, e por isso escolhe um que não te importes de ver num endereço, sem a data de nascimento, a escola nem a morada. A palavra-passe é só tua: não a dês a ninguém, nem a escrevas num ficheiro.

Na escola, abre o GitHub numa janela privada do browser, com Ctrl+Shift+N no Chrome e no Edge. Quando fechas todas as janelas privadas, o browser esquece o início de sessão. Assim, o colega que usar o portátil a seguir não fica com a tua conta aberta.

Cada commit leva o nome e o email do autor, e quem tem acesso ao repositório vê-os. Para o teu email verdadeiro não ficar no histórico, o GitHub dá-te um **email privado**, que não recebe mensagens e só serve para os commits. Tem esta forma, com um número teu e o teu nome de utilizador:

```text
12345678+ana-exemplo@users.noreply.github.com
```

No repositório do teu projeto, trocas o email `example.com` do tema 01 por este, com o mesmo comando, sem `--global`:

```bash
git config user.email "12345678+ana-exemplo@users.noreply.github.com"
```

Os commits antigos ficam com o email `example.com`, porque um commit não muda depois de feito. Os novos levam o email privado, e o GitHub liga-os à tua conta.

### O perfil mínimo

A tua conta tem uma página pública, no endereço `github.com/` seguido do teu nome de utilizador. É o teu perfil, com o nome, a fotografia e uma apresentação, se os puseres. Qualquer pessoa a vê, mesmo sem conta.

O perfil fica no mínimo. Nas definições, em Public profile, deixa vazios o nome, a apresentação, a empresa e a localidade, e não ponhas uma fotografia tua. Quem precisar de te encontrar no GitHub, como o professor, usa o teu nome de utilizador.

### Um repositório privado no GitHub

No GitHub, cada projeto tem o seu repositório, criado no botão `+`, no canto de cima, com New repository. O GitHub pede o nome do repositório, que deve ser o da pasta do projeto, como `pokedex`.

O repositório é privado, Private: só tu e as pessoas que convidares o veem. Os commits do teu projeto levam o teu nome e apelido, e no GitHub ficam só à vista de quem convidaste. No portátil, quem abrir a pasta do projeto vê-os com o `git log`.

O GitHub oferece-se para criar um README, um `.gitignore` e uma licença. Deixa estas três opções desligadas, porque o teu projeto já tem o README e o `.gitignore`. Com elas, o GitHub fazia um primeiro commit que o teu repositório local não tem, e o teu primeiro `git push` era recusado.

Depois de criado, o repositório vazio mostra a página Quick setup, com o endereço dele. Confirma que está escolhido HTTPS, e não SSH. O endereço tem esta forma:

```text
https://github.com/ana-exemplo/pokedex.git
```

Para o professor ver o teu projeto, convida-o como **colaborador**, uma pessoa que pode ver o repositório e enviar commits para ele. Faz-se nas definições do repositório, em Settings, Collaborators e Add people, com o nome de utilizador dele. O convidado recebe o convite e aceita-o.

### Na escola, entras no GitHub e sais no fim

Quando envias commits, o GitHub tem de saber que és mesmo tu. Num computador só teu, o Git podia guardar o início de sessão no GitHub. Nos portáteis da escola, todos os alunos usam a mesma conta do Windows. Um início de sessão guardado ficava para o colega seguinte, que podia enviar commits para o teu repositório.

Por isso, na escola, fazes como no email: entras no GitHub no início da aula e sais no fim. Entras e sais no terminal, com a **GitHub CLI**, o programa do GitHub para o terminal, que se usa com o comando `gh`. Sair no fim da aula é responsabilidade tua.

```mermaid
flowchart LR
    I["Início da aula<br>gh auth login"] --> T["Durante a aula<br>git pull, commits, git push"]
    T --> F["Fim da aula<br>gh auth logout"]
```

O diagrama mostra uma aula com o GitHub. Entras, trabalhas com a rotina do `git pull` e do `git push`, e sais antes de deixares o portátil.

### Entras no GitHub com gh auth login

No início da aula, no terminal do VS Code, entras na tua conta:

```powershell
gh auth login
```

O `gh auth login` faz três perguntas, em inglês, uma de cada vez. A ordem pode mudar com a versão do `gh`. Por isso, lê cada uma antes de carregares em Enter. A resposta certa já vem escolhida:

| O que o `gh` pergunta | A resposta já escolhida |
| --- | --- |
| Em que site tens a conta | `GitHub.com` |
| Como é que o Git fala com o GitHub | `HTTPS` |
| Como queres entrar | `Login with a web browser` |

Pode aparecer outra pergunta, como `Authenticate Git with your GitHub credentials?` ou `How would you like to proceed?`. Na escola, quer dizer que o portátil não está preparado: não respondas e chama o professor. Num computador teu, em casa, é normal aparecer uma destas duas. Carrega em Enter, porque a resposta certa também já vem escolhida.

No fim, o `gh` mostra um **código de uso único**, que só serve uma vez. Depois espera que carregues em Enter, para abrir o browser. O browser abre-se numa janela normal. Fecha-a sem entrar na conta, porque uma janela normal ficava com a tua conta aberta para o colega seguinte. Escreve o código em `github.com/login/device`, numa janela privada do browser, ou no telemóvel. Depois de o confirmares, o `gh` acaba sozinho.

Daí em diante, o `git push`, o `git pull` e o painel do VS Code usam a tua conta. Para confirmares que a sessão é a tua, corre:

```powershell
gh auth status
```

O `gh auth status` mostra o nome de utilizador da conta com que entraste. Se mostrar a conta de um colega, ele esqueceu-se de sair: chama o professor. No Mac, os comandos do `gh` são os mesmos.

### O primeiro envio para o GitHub

Com a sessão aberta, ligas o repositório ao GitHub, com o endereço HTTPS que copiaste da página Quick setup, e envias, como no treino:

```bash
git remote add origin https://github.com/UTILIZADOR/REPOSITORIO.git
git push -u origin main
```

No lugar de `UTILIZADOR` e de `REPOSITORIO`, escreves o teu nome de utilizador e o nome do repositório. O Git envia com a conta com que entraste no `gh`, e o envio acaba com `main -> main`, como no treino. No GitHub, ao recarregar a página do repositório, aparecem os teus ficheiros, o README e os teus commits.

Das outras vezes, basta `git push`, enquanto a sessão estiver aberta. O `git pull` e o `git fetch` também precisam dela, porque o repositório é privado e o GitHub só o mostra a quem tem acesso.

### Sais do GitHub com gh auth logout

No fim da aula, antes de deixares o portátil, sais da tua conta e confirmas que não ficou nenhuma sessão aberta:

```powershell
gh auth logout
gh auth status
```

O `gh auth logout` apaga do portátil o teu início de sessão. Se houver mais de uma conta no portátil, pergunta de qual sais: escolhe a tua. Depois, o `gh auth status` já não mostra a tua conta. Fecha também todas as janelas privadas do browser, para o browser esquecer o GitHub e o email.

Se a rede falhar, o `gh auth logout` dá um erro, com a frase `Local credentials were kept.`. Quer dizer que a tua sessão continua no portátil. Corre `gh auth logout --no-revoke`, que sai sem precisar de rede, e confirma com o `gh auth status`.

Fechar o terminal ou o VS Code não chega. Quem se esquece de sair deixa a sessão aberta a quem usar o portátil a seguir. Essa pessoa pode enviar commits para os teus repositórios, também os privados, e mudá-los. Se desconfiares que ficou aberta uma sessão tua, abre `github.com/settings/applications` numa janela privada e retira o acesso à GitHub CLI.

Sair do GitHub não muda a identidade do tema 01. O nome e o email que ficam em cada commit configuraram-se na pasta do projeto. Não têm palavra-passe nem dão acesso à tua conta: só dizem quem escreveu o commit.

## Parte 4: O GitHub no VS Code

### O painel Source Control com um remoto

Num repositório com remoto, o painel Source Control do VS Code também envia e traz commits, com o rato.

Na barra do fundo da janela, à esquerda, aparece o nome do histórico, `main`, e ao lado um ícone com duas setas em círculo. É o botão de sincronizar, Synchronize Changes. Quando há commits por enviar ou por receber, mostra quantos são. A seta para cima conta os que vais enviar, e a seta para baixo os que vais receber. Depois de um commit no painel, aparece também um botão azul, Sync Changes, com o número de commits por enviar.

Sincronizar faz um `git pull` e depois um `git push`. Na primeira vez, o VS Code pergunta `This action will pull and push commits from and to "origin/main".`, com os botões OK e OK, Don't Show Again. Carrega em OK. O outro botão grava a escolha no VS Code da conta dos alunos, para todos os colegas que usam o portátil.

Com o GitHub, o painel usa a conta com que entraste no `gh auth login`, como o terminal.

O VS Code pode perguntar também `Would you like Visual Studio Code to periodically run "git fetch"?`. Carrega em No. O Yes também ficava gravado para todos.

Num repositório sem remoto, o painel mostra um botão Publish Branch, que começa o início de sessão no GitHub dentro do VS Code. Não carregues nele. Na escola, entras no GitHub só com o `gh`. Um início de sessão no VS Code ficava guardado para o colega seguinte, e o `gh auth logout` não o apagava.

## Exemplo guiado: a Pokédex em dois computadores

Neste exemplo, a Ana continua a Pokédex do guia do tema 02, com sete commits e a tag `v1.0`. Treina com uma pasta que faz de GitHub e um clone, como se trabalhasse na escola e em casa. As duas pastas estão no mesmo computador, cada uma aberta numa janela do VS Code.

### Passo 1: A pasta que faz de GitHub

A pasta `pokedex` está na pasta Documentos, aberta no VS Code, com o terminal na pasta dela. O primeiro comando cria o remoto de treino, ao lado:

```bash
git init --bare -b main ../github-de-treino.git
```

A resposta é `Initialized empty Git repository in`, com o caminho de `github-de-treino.git`. A pasta Documentos passa a ter, lado a lado, a Pokédex, com a pasta de trabalho, e o remoto, só com o histórico.

### Passo 2: Ligar e enviar

```bash
git remote add origin ../github-de-treino.git
git remote -v
git push -u origin main
git push origin v1.0
git status
git log --oneline -1
```

O `git remote -v` mostra o `origin`, com `../github-de-treino.git` duas vezes. O primeiro `git push` acaba em `main -> main` e `branch 'main' set up to track 'origin/main'.`, e o segundo em `[new tag]         v1.0 -> v1.0`. O `git status` responde `Your branch is up to date with 'origin/main'.`, e o `git log --oneline -1` mostra `(HEAD -> main, tag: v1.0, origin/main)` no commit `e5ba263`, o mais recente.

### Passo 3: O computador de casa

```bash
git clone ../github-de-treino.git ../pokedex-casa
```

A Ana abre uma janela nova do VS Code, com New Window, no menu File, e abre lá a pasta `pokedex-casa`. Esta janela faz de computador de casa. No terminal dela, configura a identidade, porque o clone não a leva:

```bash
git config user.name "Ana Exemplo"
git config user.email "ana.exemplo@example.com"
git log --oneline -2
git tag
```

O `git log --oneline -2` mostra os dois commits mais recentes, com `(HEAD -> main, tag: v1.0, origin/main, origin/HEAD)` no de cima. O `git tag` responde `v1.0`. O clone trouxe o histórico inteiro e a tag.

### Passo 4: Uma alteração em casa

Em casa, a Ana apanhou 16 Vulpix e junta-os às duas listas do `pokedex.py`:

```python
nomes = ["Pidgey", "Rattata", "Magikarp", "Zubat", "Eevee", "Vulpix"]
capturas = [12, 30, 50, 20, 8, 16]
```

Depois faz o commit, vê o estado e envia:

```bash
git add pokedex.py
git commit -m "Acrescenta o Vulpix à Pokédex"
git status
git push
```

O commit responde `[main 9c5a9fe]`. Antes do envio, o `git status` diz `Your branch is ahead of 'origin/main' by 1 commit.`. O `git push` acaba em `e5ba263..9c5a9fe  main -> main`: o `main` do remoto avançou de um commit para o outro.

### Passo 5: De volta à escola

Na janela da escola, a da pasta `pokedex`, a Ana vê o estado, traz o que há no remoto e vê outra vez:

```bash
git status
git fetch
git status
```

O primeiro `git status` diz `up to date`, porque ainda não falou com o remoto. O `git fetch` responde `e5ba263..9c5a9fe  main       -> origin/main`. O segundo `git status` diz `Your branch is behind 'origin/main' by 1 commit, and can be fast-forwarded.`.

Antes de juntar, a Ana vê o que vem:

```bash
git diff main origin/main
```

Entre as linhas da resposta estão estas:

```text
-nomes = ["Pidgey", "Rattata", "Magikarp", "Zubat", "Eevee"]
-capturas = [12, 30, 50, 20, 8]
+nomes = ["Pidgey", "Rattata", "Magikarp", "Zubat", "Eevee", "Vulpix"]
+capturas = [12, 30, 50, 20, 8, 16]
```

São as duas listas com o Vulpix, o que ela fez em casa, e por isso junta-o com `git pull`. A resposta é a da secção do `git pull`: `Fast-forward` e `pokedex.py | 4 ++--`. O programa da escola passa a escrever `Vulpix: 16`, e o `git log --oneline` mostra `(HEAD -> main, origin/main, origin/HEAD)` no `9c5a9fe`.

### Passo 6: Um envio recusado

Na escola, a Ana escreve no fim do `pokedex_plano.md` a frase "Cada Pokémon novo entra no fim das duas listas." Faz o commit, sem enviar:

```bash
git add pokedex_plano.md
git commit -m "Diz no plano onde entram os Pokémon novos"
```

Em casa, o `git pull` responde `Already up to date.`, porque o commit da escola não foi enviado. No README, a Ana acrescenta "A Pokédex tem seis espécies." no fim da frase que está por baixo do título. Faz o commit e envia:

```bash
git add README.md
git commit -m "Diz no README quantas espécies há"
git push
```

De volta à escola, o `git push` é recusado, com `! [rejected]        main -> main (fetch first)`, como em "Antes de começar, pull; no fim, push". A Ana junta as duas histórias e envia:

```bash
git pull --no-rebase --no-edit
git log --oneline -4
git push
git status
```

O `git pull` traz o commit de casa e responde `Merge made by the 'ort' strategy.` e `README.md | 2 +-`. O `git log --oneline -4` mostra o commit de junção em cima:

```text
f682fa1 (HEAD -> main) Merge branch 'main' of ../github-de-treino
9d93c53 (origin/main, origin/HEAD) Diz no README quantas espécies há
0815250 Diz no plano onde entram os Pokémon novos
9c5a9fe Acrescenta o Vulpix à Pokédex
```

O `git push` acaba em `9d93c53..f682fa1  main -> main`, e o `git status` volta a `up to date`. A escola tem agora a frase do plano e a do README, e o remoto também. Num repositório teu, os códigos são outros.

## Erros frequentes

### error: remote origin already exists.

O que se vê: o `git remote add origin` responde `error: remote origin already exists.`.

Porque acontece: o repositório já tem um remoto com o nome `origin`. Correste o comando duas vezes, ou o repositório veio de um clone.

Como se corrige: vê o endereço com `git remote -v`. Se estiver errado, troca-o com `git remote set-url origin`, seguido do endereço certo.

### O Git pede o nome de utilizador do GitHub

O que se vê: o `git push` pede `Username for 'https://github.com':`, ou abre o browser para entrares no GitHub.

Porque acontece: o Git não tem a tua sessão do `gh`. Ainda não entraste, ou já saíste.

Como se corrige: não escrevas nada nem entres no browser, porque esse início de sessão ficava guardado no portátil. Carrega em Ctrl+C, ou fecha a janela do browser. Depois corre o `gh auth status`. Se não mostrar a tua conta, entra com o `gh auth login`, como no início da aula. Se mostrar a tua conta e o Git pedir na mesma o nome de utilizador, chama o professor.

### Repository not found

O que se vê: o `git push` responde com uma linha que diz `Repository not found`.

Porque acontece: o endereço do remoto tem um erro no nome de utilizador ou no do repositório. Ou o repositório ainda não foi criado no GitHub. Ou o `gh` tem aberta a conta de um colega, que não tem acesso ao teu repositório.

Como se corrige: compara o endereço do `git remote -v` com o da página Quick setup do repositório, letra a letra, e corrige-o com `git remote set-url origin`. Corre também o `gh auth status`: se mostrar uma conta que não é a tua, chama o professor.

### fatal: Need to specify how to reconcile divergent branches.

O que se vê: o `git pull` responde com várias linhas `hint` e acaba em `fatal: Need to specify how to reconcile divergent branches.`.

Porque acontece: o teu `main` e o do remoto têm commits diferentes, e o `git pull` sem opções não sabe como os juntar.

Como se corrige: repete com `git pull --no-rebase --no-edit`. As linhas `hint` sugerem comandos `git config`, e dizem que podem levar `--global`. Não corras nenhum: basta o `--no-rebase` no próprio comando.

### O envio é recusado com (non-fast-forward)

O que se vê: o `git push` responde `! [rejected]` e `(non-fast-forward)`.

Porque acontece: o remoto tem commits que o teu `main` não tem, e o teu computador já os conhece, porque fizeste `git fetch`.

Como se corrige: junta as duas histórias, como num envio recusado, com `git pull --no-rebase --no-edit` e `git push`.

### O git pull abre um editor com Merge branch

O que se vê: correste o `git pull` sem opções, com as duas histórias separadas. O terminal enche-se de linhas começadas por `~`, com `Merge branch 'main'` em cima. Ou abre-se no VS Code um separador `MERGE_MSG`.

Porque acontece: o Git deste computador está configurado para juntar as histórias sozinho. Pede-te a mensagem do commit de junção, como num commit sem o `-m`.

Como se corrige: aceita a mensagem que o Git escreveu. No terminal, carrega em Esc, escreve `:wq` e carrega em Enter. No separador do VS Code, guarda e fecha-o. O commit de junção fica feito; depois, `git push`. Da próxima vez, usa o `git pull --no-rebase --no-edit`.

### O git pull diz CONFLICT

O que se vê: o `git pull` responde com uma linha que começa por `CONFLICT`, e a última começa por `Automatic merge failed`.

Porque acontece: a tua alteração e a que veio do remoto mudaram as mesmas linhas do mesmo ficheiro. O Git não sabe qual escolher. Os conflitos são o assunto do tema 04.

Como se corrige: desfaz a junção com `git merge --abort`, que põe tudo como estava antes do `git pull`, e chama o professor.

### Esqueceste-te de sair do GitHub

O que se vê: no início da aula seguinte, o `gh auth status` já mostra a tua conta, antes de correres o `gh auth login`.

Porque acontece: na aula anterior, não correste o `gh auth logout`. A sessão ficou aberta para quem usou o portátil entretanto.

Como se corrige: no GitHub, vê se os teus repositórios têm commits que não fizeste. Se tiverem, ou se desconfiares de alguma coisa, chama o professor e retira o acesso à GitHub CLI em `github.com/settings/applications`, numa janela privada. Daí em diante, acaba cada aula com o `gh auth logout` e o `gh auth status`.

## Palavras novas deste guia

- Repositório remoto: uma cópia do repositório noutro sítio, como o GitHub, com o histórico que os vários computadores partilham.
- Repositório local: o repositório que está no teu computador.
- Clonar: copiar um repositório remoto inteiro para uma pasta nova, com todos os commits, as tags e o remoto já configurado.
- origin/main: o estado do `main` do remoto da última vez que o teu computador falou com ele.
- Commit de junção: um commit que junta duas histórias, com dois commits antes dele.
- Email privado: o email que o GitHub te dá para os commits, que não recebe mensagens.
- Colaborador: uma pessoa convidada para um repositório, que o pode ver e enviar commits para ele.
- GitHub CLI: o programa do GitHub para o terminal, com o comando `gh`, com que entras e sais da tua conta.
- Código de uso único: o código que o `gh auth login` mostra, e que escreves no browser para confirmar que és tu. Só serve uma vez.

O que faz cada comando novo:

- `git init --bare -b main`: cria um repositório só com o histórico, sem pasta de trabalho.
- `git remote add origin`: dá ao repositório um remoto chamado `origin`, com o endereço que vem a seguir. `git remote -v`: mostra os remotos. `git remote set-url origin`: troca o endereço.
- `git clone`: copia um repositório remoto inteiro para uma pasta nova.
- `git push -u origin main`: envia os commits e liga o `main` ao do remoto. Depois, basta `git push`.
- `git push origin v1.0`: envia a tag `v1.0`.
- `git fetch`: traz os commits e as tags novas do remoto, sem mexer nos teus ficheiros.
- `git diff main origin/main`: mostra o que os commits trazidos mudam.
- `git pull`: traz os commits do remoto e junta-os ao teu `main` e aos teus ficheiros. `git pull --no-rebase --no-edit`: junta duas histórias com um commit de junção.
- `gh auth login`: entra no GitHub, no início da aula. `gh auth status`: mostra com que conta entraste. `gh auth logout`: sai do GitHub, no fim da aula.

## O que vem a seguir

No tema 04, Branches e conflitos, experimentas uma alteração num ramo à parte e resolves um conflito entre duas alterações às mesmas linhas.

## Para saber mais

- Scott Chacon e Ben Straub, [Pro Git](https://git-scm.com/book/pt-br/v2), em português do Brasil: a secção 2.5 do livro oficial do Git, "Trabalhando com Repositórios Remotos".
- GitHub Docs, [Início rápido da CLI do GitHub](https://docs.github.com/pt/github-cli/github-cli/quickstart), em português do Brasil: o que é a GitHub CLI e como se entra com ela.
- GitHub CLI, [gh auth login](https://cli.github.com/manual/gh_auth_login) e [gh auth logout](https://cli.github.com/manual/gh_auth_logout), em inglês: o manual dos dois comandos.

![Rodapé](../imagens/rodape.png)
