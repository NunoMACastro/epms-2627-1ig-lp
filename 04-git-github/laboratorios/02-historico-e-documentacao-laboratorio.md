![Cabeçalho](../../imagens/cabecalho.png)

# Laboratório: Histórico e documentação

## O que vais construir

Dás ao teu jogo do galo um README, lês o histórico dele e marcas a primeira versão com uma tag. Na cópia de treino, corriges o último commit duas vezes. No fim, o `git log --oneline` do jogo fica parecido com isto:

```text
2115608 (HEAD -> main, tag: v0.1) Liga o plano ao README
abe456f Acrescenta ao README como se joga
c6586f7 Acrescenta o README do jogo do galo
693121f Acrescenta o plano do jogo do galo
1c3e133 Guarda a primeira versão do jogo do galo
```

1. [Fase 1: O git log mostra quem, quando e porquê](#fase-1-o-git-log-mostra-quem-quando-e-porquê)
2. [Fase 2: O git show mostra o que um commit mudou](#fase-2-o-git-show-mostra-o-que-um-commit-mudou)
3. [Fase 3: O README diz o que é o projeto e como se usa](#fase-3-o-readme-diz-o-que-é-o-projeto-e-como-se-usa)
4. [Fase 4: O git diff e o git diff --cached comparam zonas diferentes](#fase-4-o-git-diff-e-o-git-diff---cached-comparam-zonas-diferentes)
5. [Fase 5: O git commit --amend substitui o último commit](#fase-5-o-git-commit---amend-substitui-o-último-commit)
6. [Fase 6: Uma tag dá nome a uma versão](#fase-6-uma-tag-dá-nome-a-uma-versão)

## O que precisas

- O VS Code e o Git, como no tema 01.
- As duas pastas do [laboratório do tema 01](01-versoes-e-ambiente-laboratorio.md), na pasta Documentos. A `jogo-do-galo` é o repositório do teu jogo, e a `treino-git` é a cópia de treino. Se te falta alguma, faz primeiro esse laboratório.

## Preparar o projeto

1. No menu File, escolhe Open Folder... e abre a `jogo-do-galo`. Abre um terminal, com New Terminal, no menu Terminal. O que deves ver: a linha do terminal acaba em `jogo-do-galo`.

2. Corre o `git status`. O que deves ver: `nothing to commit, working tree clean`. Se o `git status` mostrar o `galo.py` ou o `galo_plano.md` em `Changes not staged for commit`, continuaste o jogo depois do último commit. Faz o commit dessa mudança antes de começares. Prepara cada ficheiro com `git add`, confirma com o `git diff --cached` e faz o commit, com uma mensagem tua.

## Fase 1: O git log mostra quem, quando e porquê

Lês o histórico completo do teu jogo, com o autor e a data de cada commit. Rever: [O git log mostra quem, quando e porquê](../02-historico-e-documentacao.md#o-git-log-mostra-quem-quando-e-porquê).

1. Corre:

   ```bash
   git log
   ```

   O que deves ver, no exemplo:

   ```text
   commit 693121fe8b04897b6a2e65ec8b79de0aff64b87b (HEAD -> main)
   Author: Joana Silva <joana.silva@example.com>
   Date:   Wed Dec 9 10:02:00 2026 +0000

       Acrescenta o plano do jogo do galo

   commit 1c3e1331983bb1eb573379426d7fc01ffa1c4075
   Author: Joana Silva <joana.silva@example.com>
   Date:   Wed Dec 9 10:01:00 2026 +0000

       Guarda a primeira versão do jogo do galo
   ```

   No teu, o autor tem o teu nome e o teu email `example.com`, e as datas e os códigos são outros. Se fizeste mais commits do jogo, aparecem em cima.

2. Corre a versão curta, `git log --oneline`. O que deves ver: os mesmos commits, um por linha, cada um com os 7 primeiros caracteres do código.

### Paragem 1

Sabes ler, no `git log`, quem fez cada commit do teu jogo, quando e porquê.

Pensa antes de continuares: o primeiro commit da lista é o mais antigo ou o mais recente? A resposta: o mais recente. É o que tem o `(HEAD -> main)`, e o `git log` mostra os commits do mais recente para o mais antigo.

## Fase 2: O git show mostra o que um commit mudou

Vês as linhas que um commit acrescentou, a partir do código dele. Rever: [O git show mostra o que um commit mudou](../02-historico-e-documentacao.md#o-git-show-mostra-o-que-um-commit-mudou).

1. No `git log --oneline`, encontra o commit "Acrescenta o plano do jogo do galo". Seleciona o código dele com o rato, no terminal, e copia-o, com Ctrl+C, ou Cmd+C no Mac. No Windows, se o Ctrl+C não copiar, carrega com o botão direito no texto selecionado.

2. Escreve `git show`, um espaço, e cola o código, com Ctrl+V, ou Cmd+V no Mac. No exemplo:

   ```bash
   git show 693121f
   ```

   O que deves ver: primeiro o código completo, o autor, a data e a mensagem do commit. Depois, o `galo_plano.md`, com todas as linhas do teu plano com `+` à frente, porque esse commit criou o ficheiro.

### Paragem 2

Sabes ver o que qualquer commit do teu jogo mudou, a partir do código dele.

Pensa antes de continuares: no `git show` do primeiro commit do jogo, que ficheiros aparecem? A resposta: o `.gitignore` e o `galo.py`, os dois ficheiros que esse commit guardou. Se tiveres tempo, confirma com o código do primeiro commit.

## Fase 3: O README diz o que é o projeto e como se usa

Escreves o README do teu jogo, em Markdown, e guarda-lo num commit. Rever: [O README diz o que é o projeto e como se usa](../02-historico-e-documentacao.md#o-readme-diz-o-que-é-o-projeto-e-como-se-usa).

1. No painel Explorer, passa o rato por cima do nome `JOGO-DO-GALO` e carrega no ícone New File... que aparece ao lado. Escreve `README.md` e carrega em Enter.

2. Escreve no `README.md` este texto. Se o teu jogo se corre com `py` ou `python3`, troca o `python` no bloco "Como correr":

   ````markdown
   # Jogo do galo

   Programa em Python para dois jogadores jogarem ao jogo do galo no mesmo computador.

   ## Como correr

   ```text
   python galo.py
   ```

   ## Ficheiros

   | Ficheiro | O que tem |
   | --- | --- |
   | `galo.py` | o programa |
   | `galo_plano.md` | o plano do programa |
   | `.gitignore` | os ficheiros que o Git não guarda |
   | `README.md` | esta descrição |
   ````

   Guarda o ficheiro.

3. Carrega em Ctrl+Shift+V, ou Cmd+Shift+V no Mac. O que deves ver: o README formatado, com o título grande, as duas secções, o comando num bloco cinzento e a tabela. Se a tabela aparecer como texto, confirma a linha `| --- | --- |` por baixo do cabeçalho, com o mesmo número de colunas. Fecha a pré-visualização.

4. Corre o `git status`. O que deves ver: o `README.md` em `Untracked files`. É um ficheiro novo, que o Git ainda não segue.

5. Prepara, confirma e faz o commit:

   ```bash
   git add README.md
   git diff --cached
   git commit -m "Acrescenta o README do jogo do galo"
   ```

   O que deves ver: o `git diff --cached` mostra as linhas do README, todas com `+`. O commit responde `1 file changed`, `18 insertions(+)` e `create mode 100644 README.md`.

### Paragem 3

O teu jogo tem um README, guardado num commit.

Pensa antes de continuares: se mais tarde mudares o nome do `galo.py`, o que mais tens de mudar? A resposta: o README, no bloco "Como correr" e na tabela dos ficheiros, para ele não dizer o que já não é verdade.

## Fase 4: O git diff e o git diff --cached comparam zonas diferentes

Mudas dois ficheiros, preparas só um, e vês o que cada forma do `git diff` mostra. Rever: [O git diff e o git diff --cached comparam zonas diferentes](../02-historico-e-documentacao.md#o-git-diff-e-o-git-diff---cached-comparam-zonas-diferentes).

1. No `README.md`, antes de "Como correr", acrescenta uma secção nova, com uma frase tua que diga como se escolhe uma casa no teu jogo. No exemplo:

   ```text
   ## Como se joga

   Os jogadores escolhem à vez uma casa do tabuleiro, escrevendo a linha e a coluna.
   ```

   Guarda e prepara o ficheiro, com `git add README.md`.

2. No fim do `galo_plano.md`, numa linha nova, escreve `A descrição do jogo para quem o usa está no README.md.` e guarda. Não o prepares.

3. Antes de correres, prevê: o que mostra o `git diff`, e o que mostra o `git diff --cached`? Depois corre os dois:

   ```bash
   git diff
   git diff --cached
   ```

   O que deves ver: o `git diff` mostra só o `galo_plano.md`, com a linha nova com `+`. O `git diff --cached` mostra só o `README.md`, com a secção "Como se joga" com `+`. Cada um olha para uma zona diferente. Se a última linha antiga do plano aparecer com `-` e com `+`, não é um erro: vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

4. Guarda as duas alterações em dois commits, primeiro o README, que já está preparado:

   ```bash
   git commit -m "Acrescenta ao README como se joga"
   git diff --cached
   git add galo_plano.md
   git commit -m "Liga o plano ao README"
   ```

   O que deves ver: depois do primeiro commit, o `git diff --cached` não mostra nada, porque a área de preparação ficou vazia. O segundo commit responde `1 file changed`, e também `1 deletion(-)` se o plano acabava sem mudança de linha.

### Paragem 4

O histórico do jogo tem mais dois commits, um para o README e outro para o plano, e o `git status` diz `nothing to commit, working tree clean`.

Pensa antes de continuares: se no passo 3 tivesses corrido só o `git diff`, o que pensavas da secção do README? A resposta: que tinha desaparecido, porque o `git diff` não mostra o que já está preparado. Estava na área de preparação, e era o `git diff --cached` que a mostrava.

## Fase 5: O git commit --amend substitui o último commit

Na cópia de treino, fazes um commit com um erro na mensagem e corriges o último commit duas vezes. Rever: [O git commit --amend substitui o último commit](../02-historico-e-documentacao.md#o-git-commit---amend-substitui-o-último-commit).

1. Abre a cópia de treino: no menu File, escolhe Open Folder... e depois a `treino-git`. Abre um terminal novo. O que deves ver: a linha do terminal acaba em `treino-git`, e o `git status` diz `nothing to commit, working tree clean`. Se mostrar alterações dos desafios do tema 01, faz o commit delas primeiro. O `--amend` faz-se aqui, e nunca na pasta do jogo.

2. Crias as notas de treino e ligas o plano a elas, e o commit sai com dois enganos, de propósito. No fim do `galo_plano.md`, numa linha nova, escreve `As notas de treino estão no notas.md.` e guarda. Cria na pasta o ficheiro `notas.md`, só com a linha `# Notas de treino`, e guarda. Depois prepara só o plano e faz o commit com um erro na mensagem:

   ```bash
   git add galo_plano.md
   git commit -m "Acrescenta as notas de treino e a ligação no plnao"
   git log --oneline -2
   ```

   O que deves ver, no exemplo:

   ```text
   1ae6c4c Acrescenta as notas de treino e a ligação no plnao
   c05dc17 Acrescenta uma nota feita no painel
   ```

   O commit de baixo é o último do laboratório do tema 01, e os teus códigos vão ser outros.

3. Corrige a mensagem:

   ```bash
   git commit --amend -m "Acrescenta as notas de treino e a ligação no plano"
   git log --oneline -2
   ```

   O que deves ver: o commit corrigido tem a mensagem certa e um código novo, como `5ad37fd`, e o commit com "plnao" já não aparece. O commit de baixo não mudou. A resposta do `--amend` tem uma linha `Date`, com a data do commit original.

4. Corre o `git status`. O que deves ver: o `notas.md` em `Untracked files`. A mensagem do commit fala das notas de treino, e o plano já aponta para elas, mas o ficheiro ficou de fora.

5. Junta o ficheiro esquecido ao último commit:

   ```bash
   git add notas.md
   git commit --amend -m "Acrescenta as notas de treino e a ligação no plano"
   git show
   ```

   O que deves ver: o `--amend` responde `2 files changed` e `create mode 100644 notas.md`. O `git show`, sem código, mostra o último commit, com o `galo_plano.md` e a linha nova, e o `notas.md`.

### Paragem 5

O último commit da cópia de treino tem a mensagem certa e os dois ficheiros da mesma alteração. A cópia de treino tem cinco commits: os dois `--amend` não acrescentaram nenhum.

Pensa antes de continuares: se o jogo do galo já estivesse no GitHub, o que acontecia a um `--amend` no último commit dele? A resposta: o GitHub ficava com o commit antigo, e o teu computador com o novo, com outro código. Os dois deixavam de bater certo. É por isso que o `--amend` se treina na cópia de treino, e não no projeto que vai para o GitHub.

## Fase 6: Uma tag dá nome a uma versão

De volta à pasta do jogo, marcas a versão de hoje com uma tag anotada. Rever: [Uma tag dá nome a uma versão](../02-historico-e-documentacao.md#uma-tag-dá-nome-a-uma-versão).

1. Abre outra vez a `jogo-do-galo`, com Open Folder..., e um terminal novo. O que deves ver: a linha do terminal acaba em `jogo-do-galo`, e o `git status` diz `nothing to commit, working tree clean`.

2. O jogo ainda não está acabado, e por isso a versão é `v0.1`. Cria a tag:

   ```bash
   git tag -a v0.1 -m "Primeira versão com o plano e o README"
   git tag
   ```

   O que deves ver: o `git tag -a` não responde nada, e o `git tag` responde `v0.1`.

3. Vê onde ficou a tag:

   ```bash
   git log --oneline
   ```

   O que deves ver: a tag ao lado do commit mais recente, como `2115608 (HEAD -> main, tag: v0.1) Liga o plano ao README`.

4. Vê a tag por dentro, com `git show v0.1`. O que deves ver: primeiro `tag v0.1`, o teu nome em `Tagger`, a data e a mensagem da tag. Depois, o commit dela, com as linhas que esse commit mudou.

### Paragem 6

O teu jogo tem um README, cinco commits ou mais, e a tag `v0.1` no último.

Pensa antes de continuares: se amanhã fizeres mais um commit no jogo, onde fica a `v0.1`? A resposta: no mesmo commit de hoje. A tag não anda: o commit novo fica por cima, com o `(HEAD -> main)`, e a `v0.1` continua a marcar a versão de hoje.

## Se alguma coisa falhar

Primeiro, três verificações rápidas:

1. Estás na pasta certa? Confirma o fim da linha do terminal. O `--amend` faz-se na `treino-git`, e tudo o resto na `jogo-do-galo`.
2. O que diz o `git status`? Lê-o antes de tentares outra coisa, e lê também as sugestões entre parênteses, menos a do `discard changes`, que deita fora o teu trabalho.
3. Guardaste o ficheiro? O Git só vê o que está guardado no disco, e um ficheiro por guardar tem uma bolinha no separador do VS Code.

### A última linha do terminal é : ou (END)

O Git está a mostrar a resposta aos bocados, porque não cabia no terminal. Lê o resto com as setas, e sai com a tecla `q`.

### fatal: ambiguous argument

O `git show` não encontrou o código que escreveste. Copiaste-o mal, ou estás noutra pasta. Corre o `git log --oneline` nesta pasta e copia o código outra vez, com o rato.

### O Ctrl+C não copia o código no terminal

No terminal do VS Code no Windows, o Ctrl+C sem texto selecionado interrompe o que está a correr, e não copia. Seleciona primeiro o código com o rato, e copia com Ctrl+C ou com o botão direito.

### A pré-visualização do README mostra os sinais

Vês os `#` e os `|` em vez do texto formatado, porque estás no ficheiro, e não na pré-visualização. Carrega em Ctrl+Shift+V com o `README.md` aberto e escolhido. Se só a tabela aparecer como texto, falta a linha `| --- | --- |` por baixo do cabeçalho, ou ela tem outro número de colunas.

### O git diff não mostra nada

O ficheiro já está na área de preparação, ou é novo e o Git ainda não o segue. Vê o `git status`: em `Changes to be committed`, usa o `git diff --cached`.

### O git commit --amend abre um editor

Escreveste o `--amend` sem o `-m`. No terminal com as linhas `~`, carrega em Esc, escreve `:q!` e carrega em Enter. No separador `COMMIT_EDITMSG`, fecha-o sem mudar nada. O último commit não muda de mensagem. Repete o `--amend` com o `-m`.

### Fizeste o --amend na pasta do jogo

O último commit do jogo foi substituído. Enquanto o jogo não foi para o GitHub, não estraga nada: confirma com o `git log --oneline` que a mensagem está como querias. Daqui em diante, faz o `--amend` só na `treino-git`.

### fatal: tag 'v0.1' already exists

Já criaste esta tag. Vê-a com o `git log --oneline`. Se a versão é outra, dá-lhe outro nome, como `v0.2`.

### A última linha aparece com - e com +

No `git diff` do plano, a antiga última linha aparece com `-` e outra vez com `+`, seguida de `\ No newline at end of file`. O plano acabava sem mudança de linha, e o Git conta a última linha como alterada. Não é um erro. Da próxima vez, carrega em Enter no fim da última linha, antes de guardar.

## Desafios

1. No README do jogo, acrescenta uma secção "O que faz", com uma lista numerada dos passos de um jogo, do início ao fim. Guarda-a num commit e cria a tag `v0.2`. Pista: uma lista numerada escreve-se com `1.`, `2.` e `3.` no início das linhas, como na consulta rápida de Markdown.
2. No jogo, descobre o que mudou entre a tag `v0.1` e o commit mais recente, num só comando. Pista: o `git diff` aceita dois nomes de versões, separados por um espaço, e uma tag é um nome de versão.

## Antes de terminares

- [ ] A pasta `jogo-do-galo` tem o `README.md`, com o título, a frase do que é, "Como se joga", "Como correr" e a tabela dos ficheiros.
- [ ] O histórico do jogo tem os commits do README e do plano, em separado, e a tag `v0.1` no último.
- [ ] O último commit da `treino-git` tem a mensagem certa, o plano e o `notas.md`, corrigido com o `--amend`.
- [ ] Nenhum `--amend` foi feito na pasta do jogo.
- [ ] O `git status` das duas pastas diz `nothing to commit, working tree clean`.

![Rodapé](../../imagens/rodape.png)
