![Cabeçalho](../../imagens/cabecalho.png)

# Laboratório: GitHub e remotos

## O que vais construir

Pões o teu jogo do galo num repositório privado do GitHub, com o histórico inteiro e a tag `v0.1`. Antes, treinas numa cópia do jogo, com uma pasta que faz de GitHub, como se trabalhasses na escola e em casa. No fim, a pasta Documentos fica assim:

```text
Documentos/
├── github-de-treino.git/   a pasta que faz de GitHub no treino
├── jogo-do-galo/           o teu jogo, agora também no GitHub
├── lp-python/
├── treino-casa/            o clone, que faz de computador de casa
├── treino-escola/          a cópia do jogo, que faz de computador da escola
└── treino-git/             a cópia de treino dos temas 01 e 02
```

1. [Fase 1: Para treinar, uma pasta faz de GitHub](#fase-1-para-treinar-uma-pasta-faz-de-github)
2. [Fase 2: O remoto tem um nome e um endereço](#fase-2-o-remoto-tem-um-nome-e-um-endereço)
3. [Fase 3: O git push envia os commits](#fase-3-o-git-push-envia-os-commits)
4. [Fase 4: As tags enviam-se à parte](#fase-4-as-tags-enviam-se-à-parte)
5. [Fase 5: Clonar copia um repositório inteiro](#fase-5-clonar-copia-um-repositório-inteiro)
6. [Fase 6: O git fetch traz os commits sem mexer nos teus ficheiros](#fase-6-o-git-fetch-traz-os-commits-sem-mexer-nos-teus-ficheiros)
7. [Fase 7: O git pull junta os commits do remoto aos teus](#fase-7-o-git-pull-junta-os-commits-do-remoto-aos-teus)
8. [Fase 8: Antes de começar, pull; no fim, push](#fase-8-antes-de-começar-pull-no-fim-push)
9. [Fase 9: O painel Source Control com um remoto](#fase-9-o-painel-source-control-com-um-remoto)
10. [Fase 10: A conta e o email privado](#fase-10-a-conta-e-o-email-privado)
11. [Fase 11: O perfil mínimo](#fase-11-o-perfil-mínimo)
12. [Fase 12: Um repositório privado no GitHub](#fase-12-um-repositório-privado-no-github)
13. [Fase 13: Entras no GitHub com gh auth login](#fase-13-entras-no-github-com-gh-auth-login)
14. [Fase 14: O primeiro envio para o GitHub](#fase-14-o-primeiro-envio-para-o-github)
15. [Fase 15: Sais do GitHub com gh auth logout](#fase-15-sais-do-github-com-gh-auth-logout)

## O que precisas

- O VS Code e o Git, como nos temas 01 e 02.
- A pasta `jogo-do-galo`, do [laboratório do tema 02](02-historico-e-documentacao-laboratorio.md), com o README e a tag `v0.1`. Se te falta a tag, cria-a como na fase 6 desse laboratório. Se te falta a pasta, faz primeiro os laboratórios dos temas 01 e 02.
- A GitHub CLI, o programa do GitHub para o terminal: confirma com `gh --version`, no terminal do VS Code. Deve responder com a versão do `gh`.
- Um email que consigas abrir na aula, o da escola ou um teu, para criar a conta do GitHub.
- Internet, a partir da fase 10.

## Preparar o projeto

1. No VS Code, abre a `jogo-do-galo`, com Open Folder..., no menu File, e abre um terminal, com New Terminal, no menu Terminal. Corre o `git status`. Deve responder `nothing to commit, working tree clean`; se mostrar ficheiros mudados, faz primeiro o commit deles.

2. Corre o `git remote -v`. O que deves ver: nenhuma resposta, só a linha seguinte do terminal. O jogo ainda não tem remoto, como devia.

3. Faz a cópia de treino. No Explorador de Ficheiros, abre a pasta Documentos. Carrega na pasta `jogo-do-galo` e copia-a com Ctrl+C e Ctrl+V. Muda o nome da cópia para `treino-escola`, com a tecla F2. No Mac, no Finder, carrega com o botão direito na pasta, escolhe Duplicar e muda o nome com Enter. A cópia leva a pasta `.git` escondida, e por isso é um repositório com o histórico inteiro do jogo e a tag.

4. Abre a cópia no VS Code, com Open Folder... e a pasta `treino-escola`, e abre um terminal novo. O que deves ver: a linha do terminal acaba em `treino-escola`.

5. A cópia trouxe a tua identidade, e no treino usas uma inventada. Guarda-a só nesta pasta e confirma:

   ```bash
   git config user.name "Aluno de Treino"
   git config user.email "aluno.treino@example.com"
   git config user.name
   ```

   O que deves ver: `Aluno de Treino`. Os commits antigos ficam com o teu nome, e os que fizeres no treino levam o nome inventado.

## Fase 1: Para treinar, uma pasta faz de GitHub

Crias, ao lado das outras pastas, a pasta que faz de GitHub no treino: um repositório só com o histórico, sem pasta de trabalho. Rever: [Para treinar, uma pasta faz de GitHub](../03-github-e-remotos.md#para-treinar-uma-pasta-faz-de-github).

1. No terminal da `treino-escola`, cria a pasta, com o `../` para ela ficar ao lado e não dentro:

   ```bash
   git init --bare -b main ../github-de-treino.git
   ```

   O que deves ver: `Initialized empty Git repository in` e o caminho, acabado em `github-de-treino.git/`. Se o caminho acabar em `treino-escola/github-de-treino.git/`, esqueceste o `../`: vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

2. Confirma no Explorador de Ficheiros. O que deves ver: na pasta Documentos, a pasta `github-de-treino.git`. Lá dentro há pastas como `objects` e `refs`, e nenhum ficheiro do jogo. Não mexas em nada lá dentro.

### Paragem 1

A pasta que faz de GitHub existe, ao lado da cópia de treino, ainda sem commits.

Pensa antes de continuares: porque é que não abres a `github-de-treino.git` no VS Code para mudar o jogo? A resposta: não tem pasta de trabalho, só o histórico. Os ficheiros mudam-se num repositório com pasta de trabalho, e chegam ao remoto num envio.

## Fase 2: O remoto tem um nome e um endereço

Dizes à cópia de treino onde está o remoto, com o nome `origin`. Rever: [O remoto tem um nome e um endereço](../03-github-e-remotos.md#o-remoto-tem-um-nome-e-um-endereço).

1. Junta o remoto e vê os remotos da pasta:

   ```bash
   git remote add origin ../github-de-treino.git
   git remote -v
   ```

   O que deves ver:

   ```text
   origin	../github-de-treino.git (fetch)
   origin	../github-de-treino.git (push)
   ```

   O mesmo endereço aparece duas vezes, um para trazer e outro para enviar. Se aparecer `error: remote origin already exists.`, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

### Paragem 2

A cópia de treino tem um remoto, chamado `origin`.

Pensa antes de continuares: o `git remote add` enviou algum commit? A resposta: não. Só guardou o nome e o endereço do remoto. A pasta que faz de GitHub continua vazia.

## Fase 3: O git push envia os commits

Envias o histórico inteiro da cópia para o remoto de treino e vês o que muda no `git status` e no `git log`. Rever: [O git push envia os commits](../03-github-e-remotos.md#o-git-push-envia-os-commits).

1. Envia, ligando o teu `main` ao do remoto:

   ```bash
   git push -u origin main
   ```

   O que deves ver, no fim:

   ```text
   To ../github-de-treino.git
    * [new branch]      main -> main
   branch 'main' set up to track 'origin/main'.
   ```

   Antes destas, podem aparecer linhas com contagens. O teu `main` foi para o `main` do remoto, e os dois ficaram ligados.

2. Corre o `git status`. O que deves ver: a linha `Your branch is up to date with 'origin/main'.`, a seguir a `On branch main`. O remoto tem tudo o que tu tens.

3. Corre o `git log --oneline`. O que deves ver, no exemplo:

   ```text
   2115608 (HEAD -> main, tag: v0.1, origin/main) Liga o plano ao README
   abe456f Acrescenta ao README como se joga
   c6586f7 Acrescenta o README do jogo do galo
   693121f Acrescenta o plano do jogo do galo
   1c3e133 Guarda a primeira versão do jogo do galo
   ```

   O `main` e o `origin/main` estão no commit mais recente. Os teus códigos, e talvez as tuas mensagens, são outros.

### Paragem 3

O remoto de treino tem o histórico inteiro do teu jogo.

Pensa antes de continuares: depois deste envio, ainda podias usar o `--amend` no último commit? A resposta: não. O remoto já tem esse commit, e um `--amend` deixava o remoto com o antigo e o teu computador com o novo. Para corrigir um engano nesse commit, faz-se outro commit.

## Fase 4: As tags enviam-se à parte

Envias a tag `v0.1` para o remoto, porque o `git push` só levou os commits. Rever: [As tags enviam-se à parte](../03-github-e-remotos.md#as-tags-enviam-se-à-parte).

1. Envia a tag:

   ```bash
   git push origin v0.1
   ```

   O que deves ver:

   ```text
   To ../github-de-treino.git
    * [new tag]         v0.1 -> v0.1
   ```

   O remoto passou a ter a tag. Se aparecer `error: src refspec v0.1 does not match any`, a cópia não tem essa tag: vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

### Paragem 4

O remoto de treino tem os commits e a tag `v0.1`.

Pensa antes de continuares: se não tivesses enviado a tag, um clone do remoto teria a `v0.1`? A resposta: não. O clone traz o que está no remoto, e a tag só estava no teu computador.

## Fase 5: Clonar copia um repositório inteiro

Clonas o remoto de treino para uma pasta nova, que faz de computador de casa, e abre-la numa segunda janela do VS Code. Rever: [Clonar copia um repositório inteiro](../03-github-e-remotos.md#clonar-copia-um-repositório-inteiro).

1. No terminal da `treino-escola`, clona o remoto para uma pasta ao lado:

   ```bash
   git clone ../github-de-treino.git ../treino-casa
   ```

   O que deves ver:

   ```text
   Cloning into '../treino-casa'...
   done.
   ```

2. Abre uma segunda janela do VS Code, com New Window, no menu File. Nessa janela, abre a pasta `treino-casa`, com Open Folder..., e abre um terminal. O que deves ver: a linha do terminal acaba em `treino-casa`. A partir daqui, a janela da `treino-escola` faz de computador da escola, e a da `treino-casa` de computador de casa. Mudas de janela com Alt+Tab, ou Cmd+Tab no Mac.

3. No terminal da `treino-casa`, corre o `git log --oneline -2` e o `git tag`. O que deves ver: os dois commits mais recentes, com `(HEAD -> main, tag: v0.1, origin/main, origin/HEAD)` no de cima, e a tag `v0.1`. O histórico inteiro e a tag vieram com o clone.

   Corre também o `git remote -v`. O que deves ver: o `origin`, com o caminho completo da pasta que faz de GitHub. O caminho passa pela `treino-escola`, porque clonaste a partir de lá. Estás na janela certa: o fim da linha do terminal continua a dizer `treino-casa`.

4. O clone não trouxe a identidade. Guarda a do treino, também nesta pasta:

   ```bash
   git config user.name "Aluno de Treino"
   git config user.email "aluno.treino@example.com"
   git config user.name
   ```

   O que deves ver: `Aluno de Treino`.

### Paragem 5

Tens dois repositórios locais, a escola e a casa, ligados ao mesmo remoto, com o mesmo histórico.

Pensa antes de continuares: que diferença há entre a `treino-casa` e uma cópia descarregada em ZIP? A resposta: o clone tem a pasta `.git`, com o histórico, as tags e o remoto já configurado. O ZIP só traz os ficheiros.

## Fase 6: O git fetch traz os commits sem mexer nos teus ficheiros

Fazes um commit em casa e envia-lo. Depois, na escola, trazes esse commit com o `git fetch` e vês que os teus ficheiros não mudaram. Rever: [O git fetch traz os commits sem mexer nos teus ficheiros](../03-github-e-remotos.md#o-git-fetch-traz-os-commits-sem-mexer-nos-teus-ficheiros).

1. Na janela de casa, vai ao fim do `README.md`, deixa uma linha em branco e escreve na linha seguinte `Versão de treino, feita em dois computadores.`. A linha em branco separa a nota da tabela. Guarda.

2. Faz o commit e envia:

   ```bash
   git add README.md
   git commit -m "Acrescenta ao README uma nota de treino"
   git status
   git push
   ```

   O que deves ver: antes do envio, o `git status` diz `Your branch is ahead of 'origin/main' by 1 commit.`. O `git push` acaba numa linha como `2115608..37d890c  main -> main`, com os teus códigos. O `main` do remoto avançou um commit.

3. Muda para a janela da escola. Antes de correres o `git status`, prevê: o portátil da escola já sabe do commit de casa? Depois corre-o. O que deves ver: `Your branch is up to date with 'origin/main'.`. Esta resposta está desatualizada: o `git status` não foi ao remoto, e compara com o que o portátil sabia da última vez.

4. Traz o que há no remoto e vê o estado outra vez:

   ```bash
   git fetch
   git status
   ```

   O que deves ver: o `git fetch` acaba numa linha como `2115608..37d890c  main       -> origin/main`. O `git status` passa a dizer `Your branch is behind 'origin/main' by 1 commit, and can be fast-forwarded.`.

5. Abre o `README.md` na janela da escola. O que deves ver: a nota de treino ainda não está lá. O commit está na pasta `.git`, mas ainda não chegou aos teus ficheiros.

6. Vê o que esse commit muda:

   ```bash
   git diff main origin/main
   ```

   O que deves ver: o `README.md`, com a nota de treino com `+` à frente, por baixo das últimas linhas da tabela dos ficheiros. Se a última linha da tabela também aparecer com `-` e com `+`, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

### Paragem 6

A escola sabe que o remoto tem um commit novo, e os ficheiros da escola ainda estão como estavam.

Pensa antes de continuares: depois do `git fetch`, porque é que o `README.md` da escola ainda não mudou? A resposta: o `git fetch` só trouxe o commit para a pasta `.git` e mudou o `origin/main`. Os teus ficheiros e o teu `main` só mudam com o `git pull`.

## Fase 7: O git pull junta os commits do remoto aos teus

Juntas o commit de casa aos ficheiros da escola. Rever: [O git pull junta os commits do remoto aos teus](../03-github-e-remotos.md#o-git-pull-junta-os-commits-do-remoto-aos-teus).

1. Na janela da escola, corre o `git pull`. O que deves ver, no exemplo:

   ```text
   Updating 2115608..37d890c
   Fast-forward
    README.md | 2 ++
    1 file changed, 2 insertions(+)
   ```

   Os teus números podem ser outros, conforme as linhas que mudaram. O teu `main` avançou até ao commit de casa, sem precisar de um commit novo, porque a escola não tinha commits diferentes.

2. Olha para o `README.md` aberto no VS Code. O que deves ver: a nota de treino no fim. O VS Code mostra logo o ficheiro mudado.

3. Corre o `git log --oneline -2`. O que deves ver: o commit de casa em cima, com `(HEAD -> main, origin/main, origin/HEAD)`, e a `v0.1` no de baixo.

### Paragem 7

A escola e a casa têm o mesmo histórico e os mesmos ficheiros.

Pensa antes de continuares: se correres o `git pull` outra vez, o que responde? A resposta: `Already up to date.`, porque o remoto não tem nada que a escola não tenha.

## Fase 8: Antes de começar, pull; no fim, push

Esqueces de propósito o `git push` no fim de um trabalho, para veres um envio recusado, e resolve-lo. Rever: [Antes de começar, pull; no fim, push](../03-github-e-remotos.md#antes-de-começar-pull-no-fim-push).

1. Na janela da escola, no fim do `galo_plano.md`, numa linha nova, escreve `Nota da escola: o tabuleiro tem nove casas.` e guarda. Faz o commit, e não envies:

   ```bash
   git add galo_plano.md
   git commit -m "Acrescenta ao plano uma nota da escola"
   ```

2. Na janela de casa, começa pela rotina, com o `git pull`. O que deves ver: `Already up to date.`. O commit da escola não foi enviado, e por isso o remoto não o tem.

3. Ainda em casa, no fim do `README.md`, numa linha nova, escreve `Nota de casa: o jogo é para dois jogadores.` e guarda. Faz o commit e envia:

   ```bash
   git add README.md
   git commit -m "Acrescenta ao README uma nota de casa"
   git push
   ```

   O que deves ver: o `git push` acaba em `main -> main`.

4. Na janela da escola, corre o `git push`. O que deves ver:

   ```text
   To ../github-de-treino.git
    ! [rejected]        main -> main (fetch first)
   error: failed to push some refs to '../github-de-treino.git'
   ```

   A seguir vêm linhas `hint`, que sugerem um `git pull`. O remoto tem o commit de casa, que a escola não tem, e o Git recusou o envio para não o apagar.

5. Antes de juntares, vê o estado com o remoto atualizado:

   ```bash
   git fetch
   git status
   ```

   O que deves ver: o `git status` diz `Your branch and 'origin/main' have diverged,` e, na linha seguinte, `and have 1 and 1 different commits each, respectively.`. A escola tem um commit que o remoto não tem, e o remoto tem um que a escola não tem.

6. Junta as duas histórias:

   ```bash
   git pull --no-rebase --no-edit
   ```

   O que deves ver, no fim:

   ```text
   Merge made by the 'ort' strategy.
    README.md | 1 +
    1 file changed, 1 insertion(+)
   ```

   Os teus números podem ser outros. O Git trouxe o commit de casa e fez um commit de junção, que tem o teu commit e o de casa antes dele. Se aparecer `CONFLICT`, `fatal: Need to specify how to reconcile divergent branches.` ou um editor, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

7. Corre o `git log --oneline -4`, que mostra só os quatro últimos commits. O que deves ver, no exemplo:

   ```text
   a45fd8f (HEAD -> main) Merge branch 'main' of ../github-de-treino
   6bc34a3 (origin/main, origin/HEAD) Acrescenta ao README uma nota de casa
   e08085f Acrescenta ao plano uma nota da escola
   37d890c Acrescenta ao README uma nota de treino
   ```

8. Envia outra vez e confirma:

   ```bash
   git push
   git status
   ```

   O que deves ver: o `git push` acaba em `main -> main`, e o `git status` diz `Your branch is up to date with 'origin/main'.`.

9. Na janela de casa, corre o `git pull`. A resposta tem `Fast-forward`, com o `galo_plano.md`: a casa ficou com a nota da escola.

### Paragem 8

O remoto, a escola e a casa têm o mesmo histórico, com o commit de junção.

Pensa antes de continuares: que passo da rotina faltou na escola, e o que teria evitado a recusa? A resposta: o `git push` no fim do trabalho, depois do commit da nota. Com ele, o `git pull` de casa tinha trazido esse commit antes da nota de casa.

## Fase 9: O painel Source Control com um remoto

Fazes um commit no painel do VS Code, na janela da escola, e sincronizas com o rato. Rever: [O painel Source Control com um remoto](../03-github-e-remotos.md#o-painel-source-control-com-um-remoto).

1. Na janela da escola, no fim do `galo_plano.md`, numa linha nova, escreve `Nota feita no painel, com o Sync.` e guarda.

2. Abre o painel Source Control, com o ícone da barra da esquerda, ou Ctrl+Shift+G. No grupo Changes, carrega no `+`, Stage Changes, ao lado do `galo_plano.md`. Na caixa Message, escreve `Acrescenta ao plano uma nota do painel` e carrega em Commit.

   O que deves ver: os grupos ficam vazios, e aparece um botão azul, Sync Changes, com uma seta para cima e o número 1. Na barra do fundo, ao lado de `main`, a seta para cima também mostra 1.

3. Carrega em Sync Changes. Se o VS Code perguntar `This action will pull and push commits from and to "origin/main".`, carrega em OK, e não em OK, Don't Show Again. Se perguntar se deve correr o `git fetch` de tempos a tempos, carrega em No.

   O que deves ver: o botão desaparece, e deixa de haver números ao lado das setas, na barra do fundo. O commit foi para o remoto.

4. Na janela de casa, no terminal, corre o `git pull`. O que deves ver: `Fast-forward`, e o `galo_plano.md` na lista dos ficheiros mudados. O commit feito no painel da escola chegou a casa.

### Paragem 9

As três cópias de treino têm o mesmo histórico, com o commit do painel.

Pensa antes de continuares: o que fez o Sync Changes, em comandos do terminal? A resposta: um `git pull` e depois um `git push`, pela ordem da rotina.

## Fase 10: A conta e o email privado

Crias a tua conta do GitHub e vais buscar o email privado que vais usar nos commits do jogo. A partir daqui, precisas de Internet. Rever: [A conta e o email privado](../03-github-e-remotos.md#a-conta-e-o-email-privado).

1. Fecha a janela do VS Code da `treino-casa`. Abre uma janela privada do browser, com Ctrl+Shift+N, no Chrome e no Edge, ou Cmd+Shift+N no Mac. É nesta janela que usas o GitHub até ao fim do laboratório. Abre `github.com` e carrega em Sign up.

2. Preenche o email, uma palavra-passe e o nome de utilizador. O GitHub diz, por baixo de cada campo, se o valor serve. Escolhe um nome de utilizador sem a data de nascimento, a escola nem a morada, e uma palavra-passe que não uses em mais nenhum sítio. Escolhe o país e deixa desligada a caixa de receber novidades por email. Se o browser se oferecer para guardar a palavra-passe, carrega em Nunca, ou Never: senão, ficava no portátil para o colega seguinte. Continua até ao fim do registo. O GitHub pede que resolvas um pequeno puzzle e que escrevas o código que mandou para o teu email. Abre o email noutro separador da mesma janela privada.

   O que deves ver: a página inicial do GitHub, com a tua conta aberta. Se o GitHub disser que o nome de utilizador já existe, escolhe outro.

3. Vai às definições do email: carrega na tua imagem, no canto de cima, à direita, escolhe Settings e, no menu da esquerda, Emails. Confirma que a opção "Keep my email addresses private" está marcada e, se não estiver, marca-a. O que deves ver: por baixo dela, uma frase com o teu email privado, acabado em `@users.noreply.github.com`.

### Paragem 10

Tens uma conta do GitHub, com o email privado à vista.

Pensa antes de continuares: porque é que, na escola, o GitHub se abre numa janela privada? A resposta: quando a fechas, o browser esquece o início de sessão. O colega que usar o portátil a seguir não fica com a tua conta aberta.

## Fase 11: O perfil mínimo

Confirmas que o teu perfil público não mostra nada sobre ti além do nome de utilizador. Rever: [O perfil mínimo](../03-github-e-remotos.md#o-perfil-mínimo).

1. Em Settings, no menu da esquerda, escolhe Public profile. Confirma que os campos Name, Bio, Company e Location estão vazios, e apaga o que lá estiver. Não carregues uma fotografia tua. Se mudaste algum campo, carrega em Update profile, no fim da página.

2. Carrega na tua imagem, no canto de cima, e escolhe Your profile. O que deves ver: a tua página pública, com o teu nome de utilizador e sem nome, apresentação, empresa nem localidade.

### Paragem 11

O teu perfil público mostra só o teu nome de utilizador.

Pensa antes de continuares: quem vê o teu perfil? A resposta: qualquer pessoa, mesmo sem conta no GitHub. Por isso fica no mínimo.

## Fase 12: Um repositório privado no GitHub

Crias no GitHub o repositório privado do teu jogo, vazio, e convidas o professor para ele. Rever: [Um repositório privado no GitHub](../03-github-e-remotos.md#um-repositório-privado-no-github).

1. No GitHub, carrega no botão `+`, no canto de cima, e escolhe New repository. Em Repository name, escreve `jogo-do-galo`. Escolhe Private. Deixa desligadas as opções do README, do `.gitignore` e da licença. Carrega em Create repository.

   O que deves ver: a página Quick setup, com o endereço do repositório, e a palavra Private ao lado do nome.

2. Na caixa do endereço, confirma que está escolhido HTTPS, e não SSH. O que deves ver: um endereço como `https://github.com/UTILIZADOR/jogo-do-galo.git`, com o teu nome de utilizador.

3. Convida o professor. No repositório, carrega em Settings, no menu do topo do repositório, e depois em Collaborators, no menu da esquerda. Carrega em Add people e escreve o nome de utilizador do professor, `NunoMACastro`, o mesmo que aparece no endereço dos materiais da disciplina. Escolhe-o na lista e confirma. O GitHub pode pedir outra vez a tua palavra-passe, para confirmar.

   O que deves ver: o professor na lista, com a indicação de que o convite está pendente, até ele o aceitar.

### Paragem 12

O repositório do teu jogo existe no GitHub, privado e vazio, e o professor está convidado.

Pensa antes de continuares: porque é que se deixa desligada a opção do README? A resposta: o teu jogo já tem README. Com ela, o GitHub fazia um primeiro commit que o teu repositório não tem, e o teu primeiro envio era recusado.

## Fase 13: Entras no GitHub com gh auth login

Entras na tua conta do GitHub a partir do terminal, com a GitHub CLI, e confirmas que a sessão é a tua. Rever: [Entras no GitHub com gh auth login](../03-github-e-remotos.md#entras-no-github-com-gh-auth-login).

1. No VS Code, abre a pasta `jogo-do-galo`, com Open Folder..., e abre um terminal novo. A linha do terminal tem de acabar em `jogo-do-galo`.

2. Entra no GitHub:

   ```powershell
   gh auth login
   ```

   O `gh` faz três perguntas, em inglês, uma de cada vez. Em cada pergunta, a resposta certa já vem escolhida: carrega em Enter. As respostas são GitHub.com, HTTPS e entrar pelo browser. Se o `gh` perguntar se deve autenticar o Git, chama o professor, porque o portátil não foi preparado.

3. O `gh` mostra um código de uso único e fica à espera de um Enter. Carrega em Enter. O browser abre-se numa janela normal: fecha-a sem entrares na conta. Depois, na janela privada, onde tens o GitHub aberto, vai a `github.com/login/device`, escreve o código e confirma. Também o podes fazer no telemóvel, com a tua conta do GitHub.

   O que deves ver: depois de confirmares o código, o terminal fica pronto para outro comando.

4. Confirma com que conta entraste:

   ```powershell
   gh auth status
   ```

   O que deves ver: o teu nome de utilizador do GitHub. Se aparecer a conta de um colega, sozinha ou ao lado da tua, chama o professor.

5. Se a aula acabar antes da fase 15, sai do GitHub antes de deixares o portátil, com os passos 1 a 3 da fase 15. Na aula seguinte, abre o GitHub numa janela privada, entra na tua conta e começa outra vez por esta fase.

### Paragem 13

O `gh` tem a tua sessão aberta, e o Git vai usá-la para enviar o jogo.

Pensa antes de continuares: porque é que se corre o `gh auth status` logo a seguir ao `gh auth login`? A resposta: para confirmares que a sessão aberta é a tua. Se um colega se esqueceu de sair, a conta dele também aparece.

## Fase 14: O primeiro envio para o GitHub

Na pasta do jogo, trocas o email pelo privado, ligas o repositório ao GitHub e envias o jogo e a tag. No fim, envias um commit pelo painel. Rever: [O primeiro envio para o GitHub](../03-github-e-remotos.md#o-primeiro-envio-para-o-github).

1. No GitHub, abre as definições da tua conta, com a tua imagem, no canto de cima, à direita, e Settings. No menu da esquerda, escolhe Emails e copia o teu email privado, o que acaba em `@users.noreply.github.com`. No terminal da `jogo-do-galo`, troca o email do autor por ele, e confirma:

   ```bash
   git config user.email "12345678+UTILIZADOR@users.noreply.github.com"
   git config user.email
   ```

   No primeiro comando, escreve o teu email privado no lugar do exemplo, com o teu número e o teu nome de utilizador. O que deves ver: o teu email privado.

2. No browser, abre o endereço `github.com/UTILIZADOR/jogo-do-galo`, com o teu nome de utilizador. É a página do repositório, que ainda mostra o Quick setup: copia o endereço HTTPS. Junta o remoto, com o teu endereço no lugar do exemplo, e confirma:

   ```bash
   git remote add origin https://github.com/UTILIZADOR/jogo-do-galo.git
   git remote -v
   ```

   O que deves ver: o `origin`, com o teu endereço, duas vezes. Se o endereço começar por `git@github.com:`, ou aparecer `error: remote origin already exists.`, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

3. Envia o jogo:

   ```bash
   git push -u origin main
   ```

   O Git envia com a conta com que entraste no `gh`, na fase 13. O que deves ver: no fim, `main -> main` e `branch 'main' set up to track 'origin/main'.`. Se o Git pedir `Username for 'https://github.com'`, ou aparecer `Repository not found`, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

4. Envia a tag:

   ```bash
   git push origin v0.1
   ```

   O que deves ver: `[new tag]         v0.1 -> v0.1`.

5. No GitHub, recarrega a página do repositório, com F5. O que deves ver: os ficheiros do teu jogo, e por baixo deles o README. No topo da lista dos ficheiros está o último commit, com o código curto. Corre o `git log --oneline -1` no terminal e confirma que o código é o mesmo.

6. No `README.md` do jogo, a seguir à tabela dos ficheiros, deixa uma linha em branco e acrescenta uma secção nova:

   ```text
   ## Versões

   Guardo as versões com o Git e envio-as para um repositório privado no GitHub.
   ```

   Guarda o ficheiro.

7. Faz este commit no painel Source Control: carrega no `+` do `README.md`, escreve na caixa Message `Acrescenta ao README onde ficam as versões` e carrega em Commit. Depois carrega em Sync Changes, e em OK se aparecer a pergunta. O painel envia com a mesma conta do `gh`. O que deves ver: no fim, deixa de haver números ao lado das setas, na barra do fundo.

8. No GitHub, recarrega a página do repositório. O que deves ver: o README com a secção nova, e o último commit com o teu nome de utilizador. O GitHub ligou o commit à tua conta pelo email privado.

### Paragem 14

O teu jogo está no GitHub, privado, com o histórico inteiro e a tag `v0.1`.

Pensa antes de continuares: como soube o GitHub que o envio era teu? A resposta: o Git usou a sessão que abriste com o `gh auth login`, na fase 13. Sem ela, o GitHub não aceitava o envio.

## Fase 15: Sais do GitHub com gh auth logout

No fim do trabalho com o GitHub, sais da tua conta no terminal e confirmas que não ficou nenhuma sessão aberta no portátil. Rever: [Sais do GitHub com gh auth logout](../03-github-e-remotos.md#sais-do-github-com-gh-auth-logout).

1. No terminal da `jogo-do-galo`, sai do GitHub:

   ```powershell
   gh auth logout
   ```

   Se o `gh` perguntar de que conta sais, escolhe a tua.

2. Confirma que não ficou nenhuma sessão aberta:

   ```powershell
   gh auth status
   ```

   O que deves ver: nenhuma conta do GitHub. Se ainda aparecer a tua, repete o passo 1. Se aparecer a de um colega, chama o professor.

3. Fecha todas as janelas privadas do browser, com o GitHub e o email. Só assim o browser esquece os inícios de sessão no site do GitHub e no email.

### Paragem 15

O teu jogo está no GitHub, e o portátil não ficou com nenhuma sessão tua aberta, nem no `gh` nem no browser.

Pensa antes de continuares: daqui em diante, quando mudares o jogo na aula, que comandos fazes do princípio ao fim? A resposta: no início, o `gh auth login`, o `gh auth status` e o `git pull`. Depois, o `git status`, o `git add` de cada ficheiro, o `git diff --cached` e o commit de cada alteração. No fim, o `git push`, o `gh auth logout` e o `gh auth status`.

## Se alguma coisa falhar

Primeiro, três verificações rápidas:

1. Estás na janela e na pasta certas? Confirma o fim da linha do terminal: `treino-escola`, `treino-casa` ou `jogo-do-galo`.
2. O que diz o `git status`? Lê a linha que compara o teu `main` com o `origin/main`, antes de enviares ou trazeres commits.
3. Tens Internet? As fases do GitHub precisam dela, e as fases de treino não.

### O caminho da pasta que faz de GitHub acaba em treino-escola/github-de-treino.git/

Esqueceste o `../` no `git init --bare`, e a pasta ficou dentro da cópia de treino. No Explorador de Ficheiros, apaga a pasta `github-de-treino.git` que está dentro da `treino-escola`. Depois repete o passo 1 da fase 1, com o `../`.

### error: remote origin already exists.

O repositório já tem um remoto `origin`. Vê o endereço com `git remote -v`. Para trocar um endereço errado, usa `git remote set-url origin` e o endereço certo.

### error: src refspec v0.1 does not match any

A tag `v0.1` não existe nesta pasta. Confirma com o `git tag`. Se a lista estiver vazia, a tag ficou por fazer no laboratório do tema 02. Cria-a nesta pasta, com `git tag -a v0.1 -m "Primeira versão com o plano e o README"`, e repete o envio. Cria-a também na `jogo-do-galo`, da mesma maneira, porque é de lá que a envias para o GitHub.

### A última linha aparece com - e com +

No `git diff`, a antiga última linha do ficheiro aparece com `-` e outra vez com `+`, seguida de `\ No newline at end of file`. As contagens têm mais uma linha. O ficheiro acabava sem mudança de linha, como no tema 02. Não é um erro.

### fatal: Need to specify how to reconcile divergent branches.

Correste o `git pull` sem opções, com as duas histórias separadas. Repete com `git pull --no-rebase --no-edit`. Não corras os comandos `git config` que as linhas `hint` sugerem.

### O git pull abre um editor com Merge branch

Correste o `git pull` sem opções, e o Git abriu o editor para a mensagem do commit de junção. No terminal com as linhas `~`, carrega em Esc, escreve `:wq` e carrega em Enter; no separador `MERGE_MSG` do VS Code, guarda e fecha-o. A junção fica feita. Depois, continua no passo seguinte.

### O git pull diz CONFLICT

As duas notas mudaram a mesma linha do mesmo ficheiro. Desfaz a junção com `git merge --abort` e chama o professor. Os conflitos são do tema 04.

### O gh não é reconhecido

O terminal responde que não conhece o `gh`, e o `gh --version` também falha. A GitHub CLI não está instalada neste portátil. Chama o professor.

### Entraste no GitHub numa janela normal do browser

O `gh` abriu o browser numa janela normal, e entraste lá na tua conta. Nessa janela, carrega na tua imagem, no canto de cima, à direita, e escolhe Sign out. Depois escreve o código na janela privada.

### O gh auth status mostra a conta de um colega

Um colega esqueceu-se de sair do GitHub neste portátil, e a sessão dele ficou aberta. Chama o professor.

### O endereço do remoto começa por git@github.com:

Copiaste o endereço de SSH. Troca-o pelo de HTTPS, com `git remote set-url origin` e o endereço que começa por `https://github.com/`.

### O Git pede Username for 'https://github.com'

O Git não tem a tua sessão do `gh`: ainda não entraste, ou já saíste. Também pode abrir o browser para entrares no GitHub. Não escrevas nada nem entres, porque esse início de sessão ficava guardado no portátil. Interrompe o comando com Ctrl+C, no terminal, ou fecha a janela do browser. Confirma com o `gh auth status`: se não mostrar a tua conta, repete a fase 13 e, a seguir, o envio que falhou. Se a tua conta lá estiver e o Git continuar a pedir o nome, chama o professor.

### Repository not found

O endereço do remoto tem um erro, ou o `gh` tem aberta a conta de um colega, que não tem acesso ao teu repositório. Compara o `git remote -v` com o endereço HTTPS da página do repositório, letra a letra, e corrige-o com `git remote set-url origin`. Confirma também o `gh auth status`: se a conta não for a tua, chama o professor.

### O GitHub pede a verificação em dois passos

O GitHub pode pedir, ao criar a conta ou mais tarde, um segundo passo para entrar, como um código no telemóvel. Chama o professor antes de o configurares.

## Desafios

1. Na janela de casa, muda uma linha do `galo_plano.md` e envia o commit. Na escola, traz esse commit só com o painel Source Control, e confirma no terminal que o `git log --oneline -1` é o mesmo nas duas janelas. Pista: o botão de sincronizar, na barra do fundo, mostra os commits por receber.
2. Abre o GitHub numa janela privada, com a tua conta, e entra no `gh`, como na fase 13. No GitHub, abre o `README.md` do teu jogo, carrega no lápis, Edit this file, e muda uma frase. Faz o commit no GitHub e traz esse commit para a `jogo-do-galo`. No fim, sai como na fase 15. Pista: um commit feito no GitHub é como um commit feito noutro computador.

## Antes de terminares

- [ ] A `treino-escola` e a `treino-casa` têm o mesmo histórico que a `github-de-treino.git`, com o commit de junção e o commit do painel.
- [ ] A `jogo-do-galo` está no GitHub, num repositório privado, com o histórico inteiro e a tag `v0.1`.
- [ ] O professor está convidado como colaborador do repositório.
- [ ] O teu perfil do GitHub mostra só o nome de utilizador.
- [ ] O `git config user.email` da `jogo-do-galo` é o teu email privado do GitHub, e o remoto tem o endereço HTTPS.
- [ ] Saíste do GitHub com o `gh auth logout`, o `gh auth status` não mostra nenhuma conta, e as janelas privadas do browser estão fechadas.
- [ ] A palavra-passe do GitHub não está escrita em lado nenhum.

![Rodapé](../../imagens/rodape.png)
