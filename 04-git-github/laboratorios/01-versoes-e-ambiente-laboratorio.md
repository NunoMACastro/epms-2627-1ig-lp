![Cabeçalho](../../imagens/cabecalho.png)

# Laboratório: Versões e ambiente

## O que vais construir

Pões o teu jogo do galo no Git, numa pasta só dele, depois de treinares os comandos numa cópia dos ficheiros. No fim, a pasta Documentos fica assim:

```text
Documentos/
├── lp-python/          os teus programas de Python, já sem o jogo do galo
├── treino-git/         a cópia de treino, com o histórico do treino
└── jogo-do-galo/       o teu jogo, agora um repositório
    ├── .git/           escondida
    ├── .gitignore
    ├── galo.py
    └── galo_plano.md
```

1. [Fase 1: O terminal recebe comandos](#fase-1-o-terminal-recebe-comandos)
2. [Fase 2: Um repositório é uma pasta com memória](#fase-2-um-repositório-é-uma-pasta-com-memória)
3. [Fase 3: A identidade do autor](#fase-3-a-identidade-do-autor)
4. [Fase 4: O .gitignore diz o que fica de fora](#fase-4-o-gitignore-diz-o-que-fica-de-fora)
5. [Fase 5: O comando git add escolhe o que entra no commit](#fase-5-o-comando-git-add-escolhe-o-que-entra-no-commit)
6. [Fase 6: O git diff --cached mostra o que vai entrar no commit](#fase-6-o-git-diff---cached-mostra-o-que-vai-entrar-no-commit)
7. [Fase 7: Um commit guarda uma alteração com sentido](#fase-7-um-commit-guarda-uma-alteração-com-sentido)
8. [Fase 8: A pasta de trabalho, a área de preparação e o histórico](#fase-8-a-pasta-de-trabalho-a-área-de-preparação-e-o-histórico)
9. [Fase 9: O painel Source Control](#fase-9-o-painel-source-control)
10. [Fase 10: O jogo do galo no Git](#fase-10-o-jogo-do-galo-no-git)

## O que precisas

- O VS Code, o editor das aulas.
- O Git. Confirmas que está instalado na fase 1, com `git --version`.
- Os dois ficheiros do [projeto do jogo do galo](../../02-python/exercicios/06-funcoes-e-procedimentos-exercicios-galo.md), o `galo_plano.md` e o `galo.py`, na tua pasta `lp-python`. Não precisam de estar acabados. Se ainda não tens um deles, cria-o agora na pasta `lp-python`, com o VS Code, só com a primeira linha. No `galo.py`, essa linha é `# galo.py: o jogo do galo para dois jogadores.`, e no `galo_plano.md` é `# Plano do jogo do galo`. O jogo continua depois, no repositório.

## Preparar o projeto

1. Cria a pasta de treino. No Explorador de Ficheiros, abre a pasta Documentos, onde está a `lp-python`. Carrega com o botão direito num espaço vazio e escolhe Novo e depois Pasta. Dá-lhe o nome `treino-git` e carrega em Enter. No Mac, no Finder, carrega com o botão direito e escolhe Nova pasta.

2. Copia os ficheiros do jogo para a pasta de treino. Abre a `lp-python`, carrega no `galo.py` e, com a tecla Ctrl carregada, no `galo_plano.md`, para escolheres os dois. Depois carrega em Ctrl+C. Abre a `treino-git` e carrega em Ctrl+V. No Mac, usa Cmd em vez de Ctrl. O que deves ver: os dois ficheiros dentro da `treino-git`, e os originais ainda na `lp-python`.

3. Abre a pasta de treino no VS Code: no menu File, escolhe Open Folder... e depois a pasta `treino-git`. Se o VS Code perguntar se confias nos autores dos ficheiros, carrega em "Yes, I trust the authors". O que deves ver: no painel Explorer, à esquerda, o nome `TREINO-GIT`, com o `galo.py` e o `galo_plano.md`.

## Fase 1: O terminal recebe comandos

Abres o terminal dentro da pasta de treino e confirmas que o Git está instalado. Rever: [O terminal recebe comandos](../01-versoes-e-ambiente.md#o-terminal-recebe-comandos).

1. Abre o terminal: no menu Terminal, escolhe New Terminal. O que deves ver: um painel em baixo, com uma linha que acaba no caminho da pasta, como `PS C:\Users\aluno\Documents\treino-git>`. O caminho acaba em `treino-git`, e por isso os comandos vão trabalhar na cópia. Se acabar noutra pasta, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

2. Escreve este comando e carrega em Enter:

   ```bash
   git --version
   ```

   O que deves ver: uma linha como `git version 2.51.0.windows.1`. Isto quer dizer que o Git está instalado, e os números são os da versão. Se aparecer uma mensagem que começa por `git : The term 'git' is not recognized`, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

### Paragem 1

O terminal está aberto na pasta `treino-git` e responde ao `git --version`.

Pensa antes de continuares: porque é que, antes de cada comando do Git, convém olhar para o fim da linha do terminal? A resposta: os comandos do Git trabalham na pasta onde o terminal está. Se ela não for a que querias, o comando mexe noutra pasta.

## Fase 2: Um repositório é uma pasta com memória

Transformas a pasta de treino num repositório e vês o que o Git encontra lá dentro. Rever: [Um repositório é uma pasta com memória](../01-versoes-e-ambiente.md#um-repositório-é-uma-pasta-com-memória).

1. Antes de criares o repositório, prevê o que responde o `git status` numa pasta que ainda não é um repositório. Depois corre:

   ```bash
   git status
   ```

   O que deves ver: `fatal: not a git repository (or any of the parent directories): .git`. Isto quer dizer que esta pasta ainda não é um repositório, e o Git não tem nada para dizer sobre ela.

2. Cria o repositório:

   ```bash
   git init -b main
   ```

   O que deves ver: `Initialized empty Git repository in` e o caminho da pasta, acabado em `treino-git/.git/`. A pasta `.git` foi criada, escondida.

3. Corre outra vez o `git status`. O que deves ver:

   ```text
   On branch main

   No commits yet

   Untracked files:
     (use "git add <file>..." to include in what will be committed)
   	galo.py
   	galo_plano.md

   nothing added to commit but untracked files present (use "git add" to track)
   ```

   Os dois ficheiros estão em `Untracked files`: existem na pasta de trabalho, mas o Git ainda não os segue.

### Paragem 2

A pasta de treino é um repositório, ainda sem commits.

Pensa antes de continuares: se apagasses a pasta `.git`, o que perdias? A resposta: todas as versões guardadas. Os ficheiros ficavam na pasta, mas a pasta deixava de ser um repositório, sem nenhum commit.

## Fase 3: A identidade do autor

Dizes ao Git quem assina os commits desta pasta, com uma identidade inventada, porque é um repositório de treino. Rever: [A identidade do autor](../01-versoes-e-ambiente.md#a-identidade-do-autor).

1. Vê se já há um nome guardado:

   ```bash
   git config user.name
   ```

   O que deves ver: nada, só uma linha nova para escreveres. Isto quer dizer que ainda não há identidade. Se aparecer um nome, alguém o guardou para o portátil inteiro. Avisa o professor e continua: o passo seguinte guarda a identidade desta pasta, que vale mais do que a do portátil.

2. Guarda a identidade inventada, só nesta pasta:

   ```bash
   git config user.name "Aluno de Treino"
   git config user.email "aluno.treino@example.com"
   ```

   O que deves ver: nada. Os comandos de configuração não respondem quando correm bem.

3. Confirma com `git config user.name`. O que deves ver: `Aluno de Treino`.

### Paragem 3

A pasta `treino-git` tem uma identidade, que vai ficar em todos os commits desta pasta.

Pensa antes de continuares: porque é que os comandos não levam `--global`? A resposta: com `--global`, a identidade ficava para o portátil inteiro, e ia parar aos commits do colega que o usasse a seguir.

## Fase 4: O .gitignore diz o que fica de fora

Crias o `.gitignore` antes do primeiro commit e confirmas que ele funciona. Rever: [O .gitignore diz o que fica de fora](../01-versoes-e-ambiente.md#o-gitignore-diz-o-que-fica-de-fora).

1. No painel Explorer, passa o rato por cima do nome `TREINO-GIT` e carrega no ícone New File... que aparece ao lado. Escreve `.gitignore` e carrega em Enter. Escreve lá estas linhas e guarda, com Ctrl+S, ou Cmd+S no Mac:

   ```text
   # Ficheiros que o sistema operativo cria sozinho e que não são do projeto.
   .DS_Store
   Thumbs.db
   desktop.ini
   ```

2. Para pôr o `.gitignore` à prova, cria da mesma maneira um ficheiro vazio chamado `desktop.ini`. Antes de continuares, prevê: o `desktop.ini` vai aparecer no `git status`?

3. Corre o `git status`. O que deves ver: em `Untracked files`, o `.gitignore` aparece, ao lado dos dois ficheiros do jogo, e o `desktop.ini` não. Isto quer dizer que o Git está a ignorar o `desktop.ini`, como o `.gitignore` manda.

4. Apaga o `desktop.ini` de teste: no painel Explorer, carrega nele com o botão direito, escolhe Delete e confirma.

### Paragem 4

O `.gitignore` está na pasta e funciona, e ainda não há nenhum commit.

Pensa antes de continuares: porque é que o `.gitignore` se faz antes do primeiro commit? A resposta: só vale para os ficheiros que o Git ainda não segue. Um ficheiro que entrou num commit fica no histórico, mesmo que depois o escrevas no `.gitignore`.

## Fase 5: O comando git add escolhe o que entra no commit

Pões dois ficheiros na área de preparação, um de cada vez, e vês o `git status` mudar. O plano fica para um commit à parte. Rever: [O comando git add escolhe o que entra no commit](../01-versoes-e-ambiente.md#o-comando-git-add-escolhe-o-que-entra-no-commit).

1. Prepara o `.gitignore`:

   ```bash
   git add .gitignore
   git status
   ```

   O que deves ver:

   ```text
   On branch main

   No commits yet

   Changes to be committed:
     (use "git rm --cached <file>..." to unstage)
   	new file:   .gitignore

   Untracked files:
     (use "git add <file>..." to include in what will be committed)
   	galo.py
   	galo_plano.md
   ```

   O `.gitignore` passou para a área de preparação, e os ficheiros do jogo ficaram onde estavam. No Windows, pode aparecer antes um aviso que acaba em `LF will be replaced by CRLF`: vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

2. Prepara o programa:

   ```bash
   git add galo.py
   git status
   ```

   O que deves ver: o `.gitignore` e o `galo.py` em `Changes to be committed`, com `new file` à frente, e só o `galo_plano.md` em `Untracked files`. Se aparecer `fatal: pathspec`, o nome está mal escrito, e nada foi preparado: vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

### Paragem 5

Dois ficheiros estão na área de preparação, e ainda nada está no histórico.

Pensa antes de continuares: se agora fizesses o commit, que ficheiros entravam nele? A resposta: o `.gitignore` e o `galo.py`, os dois que estão em `Changes to be committed`. O `galo_plano.md` ficava de fora, em `Untracked files`.

## Fase 6: O git diff --cached mostra o que vai entrar no commit

Vês, linha a linha, o que está na área de preparação, antes de o guardares. Rever: [O git diff --cached mostra o que vai entrar no commit](../01-versoes-e-ambiente.md#o-git-diff---cached-mostra-o-que-vai-entrar-no-commit).

1. Corre:

   ```bash
   git diff --cached
   ```

   O que deves ver: primeiro o `.gitignore`, com as quatro linhas que escreveste, e depois o `galo.py`, com as linhas todas do teu programa. Cada linha tem `+` à frente, porque os dois ficheiros são novos e vão entrar inteiros. O `galo_plano.md` não aparece, porque não está na área de preparação.

2. Se o teu programa é comprido, a última linha do terminal fica `:` ou `(END)`. Anda com as setas, para leres o resto, e sai com a tecla `q`. O que deves ver: a linha do terminal outra vez, a acabar em `treino-git`.

### Paragem 6

Sabes exatamente o que vai entrar no primeiro commit: o `.gitignore` e o `galo.py`, inteiros.

Pensa antes de continuares: se o `git diff --cached` não mostrasse nada, o que queria isso dizer? A resposta: que a área de preparação estava vazia, porque faltou o `git add`. Um commit nesse momento não guardava nada.

## Fase 7: Um commit guarda uma alteração com sentido

Fazes os dois primeiros commits: o programa e, à parte, o plano. Rever: [Um commit guarda uma alteração com sentido](../01-versoes-e-ambiente.md#um-commit-guarda-uma-alteração-com-sentido).

1. Faz o commit, com uma mensagem que diz o que ele guarda:

   ```bash
   git commit -m "Guarda a primeira versão do programa do jogo do galo"
   ```

   O que deves ver, no exemplo:

   ```text
   [main (root-commit) c80ea78] Guarda a primeira versão do programa do jogo do galo
    2 files changed, 7 insertions(+)
    create mode 100644 .gitignore
    create mode 100644 galo.py
   ```

   O `root-commit` diz que é o primeiro, e o código a seguir identifica-o. O teu código e o teu número de linhas vão ser outros. Se aparecer `Author identity unknown`, ou um ecrã com linhas começadas por `~`, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

2. Corre o `git status`. O que deves ver:

   ```text
   On branch main
   Untracked files:
     (use "git add <file>..." to include in what will be committed)
   	galo_plano.md

   nothing added to commit but untracked files present (use "git add" to track)
   ```

   O programa já está no histórico, e o plano continua só na pasta de trabalho.

3. Guarda o plano num commit à parte, vendo antes o que vai entrar:

   ```bash
   git add galo_plano.md
   git diff --cached
   git commit -m "Acrescenta o plano do jogo do galo"
   ```

   O que deves ver: o `git diff --cached` mostra as linhas do plano, todas com `+`. O commit responde `1 file changed` e o número de linhas do teu plano.

4. Corre o `git status` e depois a lista dos commits:

   ```bash
   git status
   git log --oneline
   ```

   O que deves ver: `nothing to commit, working tree clean`, e depois dois commits, o mais recente em cima, como no exemplo:

   ```text
   5a2c9e9 (HEAD -> main) Acrescenta o plano do jogo do galo
   c80ea78 Guarda a primeira versão do programa do jogo do galo
   ```

### Paragem 7

O histórico tem dois commits, e a pasta de trabalho é igual ao último.

Pensa antes de continuares: se agora mudares o plano, o commit que acabaste de fazer muda também? A resposta: não. O commit guardou o plano como estava. A mudança fica na pasta de trabalho, até a preparares e fazeres outro commit.

## Fase 8: A pasta de trabalho, a área de preparação e o histórico

Acompanhas uma alteração pelas três zonas, e vês o que acontece quando mudas um ficheiro depois do `git add`. Rever: [A pasta de trabalho, a área de preparação e o histórico](../01-versoes-e-ambiente.md#a-pasta-de-trabalho-a-área-de-preparação-e-o-histórico).

1. No fim do `galo_plano.md`, numa linha nova, escreve `Esta é a cópia de treino do plano.` e guarda. Corre o `git status`. O que deves ver: o `galo_plano.md` em `Changes not staged for commit`, com `modified` à frente. A alteração está só na pasta de trabalho.

2. Prepara o ficheiro:

   ```bash
   git add galo_plano.md
   ```

3. Numa linha nova, a seguir à que escreveste, acrescenta `Os commits desta pasta são só para treinar.` e guarda. Antes de correres o `git status`, prevê: em que grupo aparece agora o `galo_plano.md`? Depois corre-o. O que deves ver:

   ```text
   On branch main
   Changes to be committed:
     (use "git restore --staged <file>..." to unstage)
   	modified:   galo_plano.md

   Changes not staged for commit:
     (use "git add <file>..." to update what will be committed)
     (use "git restore <file>..." to discard changes in working directory)
   	modified:   galo_plano.md
   ```

   O mesmo ficheiro está nos dois grupos. A primeira linha que escreveste está na área de preparação, e a segunda só na pasta de trabalho.

4. Confirma com o `git diff --cached`. O que deves ver: a linha `+Esta é a cópia de treino do plano.`, e, por cima dela, as últimas linhas do teu plano, sem sinal. A segunda linha não aparece, porque ainda não a preparaste. Se a última linha antiga do plano aparecer duas vezes, com `-` e com `+`, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

5. Prepara outra vez o ficheiro, confirma e guarda:

   ```bash
   git add galo_plano.md
   git diff --cached
   git commit -m "Acrescenta duas notas de treino ao plano"
   ```

   O que deves ver: o `git diff --cached` mostra agora as duas linhas com `+`. O commit responde `1 file changed`, o número de linhas que acrescentaste e, se o plano acabava sem mudança de linha, `1 deletion(-)`.

### Paragem 8

O histórico tem três commits, e o `git status` diz `nothing to commit, working tree clean`.

Pensa antes de continuares: se no passo 3 tivesses feito logo o commit, sem o segundo `git add`, o que ficava guardado? A resposta: só a primeira linha. A segunda ficava na pasta de trabalho, e o `git status` continuava a mostrar o ficheiro em `Changes not staged for commit`.

## Fase 9: O painel Source Control

Fazes um commit só com o rato, no painel do Git do VS Code, e confirmas no terminal. Rever: [O painel Source Control](../01-versoes-e-ambiente.md#o-painel-source-control).

1. Abre o painel: na barra da esquerda, carrega no ícone Source Control, ou em Ctrl+Shift+G. O que deves ver: os grupos Changes e Staged Changes vazios, ou nenhum grupo, porque a pasta é igual ao último commit. Pode aparecer um botão Publish Branch, que envia o repositório para o GitHub: não carregues nele, porque o GitHub fica para o tema 03.

2. No fim do `galo_plano.md`, numa linha nova, escreve `Este commit foi feito no painel Source Control.` e guarda. O que deves ver: o `galo_plano.md` no grupo Changes, com a letra `M` à direita.

3. Carrega no nome do ficheiro, no painel. O que deves ver: as duas versões lado a lado, a do último commit à esquerda e a tua à direita. A linha nova está marcada. Fecha esse separador.

4. Passa o rato pelo `galo_plano.md`, no grupo Changes, e carrega no `+`, Stage Changes. O que deves ver: o ficheiro passa para o grupo Staged Changes. É o mesmo que um `git add`.

5. Na caixa Message, por cima dos grupos, escreve `Acrescenta uma nota feita no painel` e carrega no botão Commit. O que deves ver: os grupos ficam vazios. Se o VS Code perguntar se quer preparar todas as alterações, fecha a pergunta, sem carregar em Always, e repete o passo 4.

6. No terminal, corre o `git log --oneline`. O que deves ver: quatro commits, com `Acrescenta uma nota feita no painel` em cima. O commit feito no painel está no mesmo histórico.

### Paragem 9

O histórico da pasta de treino tem quatro commits, um deles feito no painel Source Control.

Pensa antes de continuares: o commit que fizeste no painel é diferente dos que fizeste no terminal? A resposta: não. O painel usa o mesmo Git, e o commit entrou no mesmo histórico, como mostra o `git log --oneline`.

## Fase 10: O jogo do galo no Git

Passas o jogo para uma pasta só dele e fazes lá o que treinaste, com a tua identidade. Acabas com dois commits: o programa e o plano. Rever: [Exemplo guiado: o armazém no Git](../01-versoes-e-ambiente.md#exemplo-guiado-o-armazém-no-git).

1. Cria a pasta do jogo e passa para lá os dois ficheiros. No Explorador de Ficheiros, cria a pasta `jogo-do-galo` na pasta Documentos, como fizeste com a `treino-git`. Abre a `lp-python`, escolhe o `galo.py` e o `galo_plano.md` e carrega em Ctrl+X, para os cortar. Abre a `jogo-do-galo` e carrega em Ctrl+V. No Mac, copia os ficheiros com Cmd+C e, na pasta nova, cola-os com Option+Cmd+V, que os move. O que deves ver: os dois ficheiros dentro da `jogo-do-galo`, e já não na `lp-python`. A partir de agora, o jogo continua nesta pasta, e há uma só cópia dele.

2. Abre a pasta do jogo: no menu File, escolhe Open Folder... e depois a `jogo-do-galo`. Abre um terminal novo, com New Terminal, no menu Terminal. O que deves ver: a linha do terminal acaba em `jogo-do-galo`, e não em `treino-git`.

3. Confirma que o jogo ainda corre na pasta nova, com o comando com que corres os teus programas, `python`, `py` ou `python3`:

   ```bash
   python galo.py
   ```

   O que deves ver: o teu jogo a começar, como na `lp-python`. Sai do jogo como costumas, ou com Ctrl+C. Se o teu `galo.py` ainda só tem a primeira linha, não aparece nada, e está certo.

4. Corre o `git status`. O que deves ver: `fatal: not a git repository`. A pasta do jogo ainda não é um repositório, como devia.

5. Cria o repositório e guarda a tua identidade, só nesta pasta. No lugar de `Nome Apelido`, escreve o teu nome e apelido; no email, o teu nome e apelido sem acentos, como `joana.silva@example.com`:

   ```bash
   git init -b main
   git config user.name "Nome Apelido"
   git config user.email "nome.apelido@example.com"
   git config user.name
   ```

   O que deves ver: `Initialized empty Git repository in` e o caminho da pasta do jogo, e no fim o teu nome.

6. Cria o `.gitignore`, como na fase 4, com as mesmas quatro linhas, e guarda.

7. Guarda primeiro o programa, com o `.gitignore`, como na fase 7:

   ```bash
   git add .gitignore
   git add galo.py
   git diff --cached
   git commit -m "Guarda a primeira versão do jogo do galo"
   ```

   O que deves ver: o `git diff --cached` mostra o `.gitignore` e o teu programa, com todas as linhas com `+`. O commit responde com `root-commit`, `2 files changed` e um `create mode` para cada ficheiro.

8. Guarda o plano num commit à parte:

   ```bash
   git add galo_plano.md
   git diff --cached
   git commit -m "Acrescenta o plano do jogo do galo"
   git status
   ```

   O que deves ver: o `git diff --cached` mostra o teu plano, e o commit responde `1 file changed`. O `git status` diz `nothing to commit, working tree clean`.

9. Corre o `git log --oneline`. O que deves ver: dois commits, `Acrescenta o plano do jogo do galo` em cima e `Guarda a primeira versão do jogo do galo` em baixo.

### Paragem 10

O teu jogo do galo é um repositório, com a tua identidade, o `.gitignore` e dois commits. A `lp-python` já não tem os ficheiros do jogo.

Pensa antes de continuares: daqui em diante, quando mudares o jogo, o que fazes para guardar a mudança? A resposta: vês o `git status` e preparas os ficheiros dessa mudança, um a um, com `git add`. Confirmas com o `git diff --cached` e fazes um commit com uma mensagem que diz o que mudou.

## Se alguma coisa falhar

Primeiro, três verificações rápidas:

1. Estás na pasta certa? Olha para o fim da linha do terminal. Se não for a pasta onde queres trabalhar, abre-a no VS Code, com Open Folder, e abre um terminal novo.
2. O que diz o `git status`? Lê-o antes de tentares outra coisa. As sugestões entre parênteses ajudam, mas não corras a que diz `discard changes`, que deita fora alterações.
3. Guardaste o ficheiro? No VS Code, um ficheiro por guardar tem uma bolinha no separador, e o Git só vê o que está guardado.

### O terminal diz que git não é reconhecido

A mensagem começa por `git : The term 'git' is not recognized`. Fecha o VS Code e volta a abri-lo, porque um VS Code aberto antes da instalação do Git não o encontra. Se continuar, chama o professor.

### O terminal acaba noutra pasta

A linha do terminal não acaba em `treino-git` nem em `jogo-do-galo`, porque o VS Code tem outra pasta aberta. Abre a pasta certa, com Open Folder, no menu File, e abre um terminal novo. Não corras o `git init` noutra pasta.

### fatal: not a git repository

Se aparece na fase 2, passo 1, ou na fase 10, passo 4, está certo. Noutro passo, o terminal está numa pasta que não é um repositório, ou o `git init` ainda não foi feito nela. Vê a primeira verificação rápida.

### Author identity unknown

O commit falhou porque a pasta não tem identidade. A mensagem do Git sugere os comandos com `--global`: não os copies. Faz a fase 3 nesta pasta, sem `--global`, e repete o commit. Na pasta do jogo, usa a tua identidade, como no passo 5 da fase 10.

### O terminal enche-se de linhas começadas por ~

Escreveste o `git commit` sem o `-m`, e o Git abriu um editor no terminal. Carrega em Esc, escreve `:q!` e carrega em Enter. O commit é cancelado. Repete-o com o `-m` e a mensagem entre aspas. Se em vez disso se abriu um separador `COMMIT_EDITMSG` no VS Code, fecha-o sem escrever nada.

### A última linha do terminal é : ou (END)

A resposta do Git não cabia no terminal e está a ser mostrada aos bocados. Usa as setas para ler o resto, e a tecla `q` para sair.

### fatal: pathspec '...' did not match any files

O `git add` não encontrou o nome que escreveste, e não preparou nada. O nome está mal escrito: o do programa é `galo.py` e o do plano é `galo_plano.md`, com traço baixo. Copia o nome tal como o `git status` o mostra e repete o `git add`.

### warning: in the working copy of '...', LF will be replaced by CRLF

No Windows, o Git avisa que vai mudar a forma como as linhas acabam nesse ficheiro. Não é um erro, e o ficheiro não se estraga. Continua.

### O commit não guarda nada

O `git commit` responde `nothing added to commit` ou `no changes added to commit`. A área de preparação está vazia: faz o `git add` do ficheiro e repete o commit.

### A última linha aparece com - e com +

Acrescentaste uma linha no fim do plano. Na resposta do `git diff --cached`, a antiga última linha aparece com `-` e outra vez com `+`, seguida de `\ No newline at end of file`. O plano acabava sem mudança de linha depois da última linha, e o Git conta-a como alterada. Não é um erro. Para evitar, carrega em Enter no fim da última linha antes de guardares.

### O git status mostra pastas que não são do projeto

Aparecem pastas como `lp-python/`, ou `Desktop/` e `Downloads/`, porque o `git init` foi feito com outra pasta aberta no VS Code. Não faças nenhum commit e chama o professor.

### O python galo.py responde can't open file

O terminal não está na pasta do jogo, ou os ficheiros não chegaram à `jogo-do-galo`. Vê a primeira verificação rápida e confirma, no painel Explorer, que o `galo.py` está lá.

## Desafios

1. Na pasta de treino, muda uma linha do `galo.py` e outra do `galo_plano.md`. Guarda-as em dois commits, um para cada ficheiro, só com o painel Source Control. Pista: cada commit leva só o que está em Staged Changes no momento em que carregas em Commit.
2. Na pasta de treino, descobre que commits mudaram o `galo.py`. Pista: o `git log --oneline` aceita, no fim, o nome de um ficheiro.

## Antes de terminares

- [ ] A pasta `treino-git` é um repositório com pelo menos quatro commits, com a identidade `Aluno de Treino`.
- [ ] A pasta `jogo-do-galo` é um repositório com dois commits, com o teu nome e o email `example.com`.
- [ ] A pasta `jogo-do-galo` tem o `.gitignore`, o `galo.py` e o `galo_plano.md`, e o `git status` diz `nothing to commit, working tree clean`.
- [ ] O jogo corre na pasta `jogo-do-galo`, e a `lp-python` já não tem os ficheiros do jogo.
- [ ] Nenhum comando de identidade levou `--global`.

![Rodapé](../../imagens/rodape.png)
