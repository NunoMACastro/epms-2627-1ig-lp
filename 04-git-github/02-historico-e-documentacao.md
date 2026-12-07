![Cabeçalho](../imagens/cabecalho.png)

# Histórico e documentação

Neste guia aprendes a ler o histórico de um projeto e a ver o que mudou em cada commit. Escreves também o README, o ficheiro que apresenta o projeto, corriges o último commit e dás um nome a uma versão.

Usa as três zonas, o `git diff --cached` e o Markdown. Rever: [As três zonas](01-versoes-e-ambiente.md#a-pasta-de-trabalho-a-área-de-preparação-e-o-histórico), [o git diff --cached](01-versoes-e-ambiente.md#o-git-diff---cached-mostra-o-que-vai-entrar-no-commit) e a [consulta rápida de Markdown](../consulta/markdown-formatacao-basica.md). Para praticar: [laboratório](laboratorios/02-historico-e-documentacao-laboratorio.md) e [ficha de exercícios](exercicios/02-historico-e-documentacao-exercicios.md).

## Neste guia

1. [Parte 1: Ler o histórico](#parte-1-ler-o-histórico)
2. [Parte 2: Documentar o projeto](#parte-2-documentar-o-projeto)
3. [Parte 3: As duas formas do git diff](#parte-3-as-duas-formas-do-git-diff)
4. [Parte 4: Corrigir o último commit](#parte-4-corrigir-o-último-commit)
5. [Parte 5: Marcar uma versão](#parte-5-marcar-uma-versão)
6. [Exemplo guiado: o armazém documentado e marcado](#exemplo-guiado-o-armazém-documentado-e-marcado)

## Parte 1: Ler o histórico

### O git log mostra quem, quando e porquê

Na semana passada, o programa do armazém escrevia três materiais, e hoje escreve quatro. Quem acrescentou o ferro, quando, e porquê? O `git log --oneline` dá a lista dos commits, mas só com a mensagem. O `git log`, sem a opção, mostra cada commit inteiro:

```bash
git log
```

```text
commit 0760247d7af284c0922d258b6feca9d466def6da (HEAD -> main)
Author: Ana Exemplo <ana.exemplo@example.com>
Date:   Mon Dec 7 10:03:00 2026 +0000

    Acrescenta o ferro ao inventário

commit 5a6fa8f42a61f36d86da60062ea01905f663443f
Author: Ana Exemplo <ana.exemplo@example.com>
Date:   Mon Dec 7 10:02:00 2026 +0000

    Acrescenta o plano do armazém

commit 75d35a4866dab449e66adb204ccf2f811c37c7a4
Author: Ana Exemplo <ana.exemplo@example.com>
Date:   Mon Dec 7 10:01:00 2026 +0000

    Guarda a primeira versão do armazém
```

Os commits vêm do mais recente para o mais antigo. Cada um começa pelo código completo do commit, com 40 letras e números, a seguir a `commit`. Não há dois commits com o mesmo código. Os primeiros 7 caracteres chegam para o distinguir, e são os que o `git log --oneline` mostra, como `0760247`.

A seguir vêm o autor, com o nome e o email da identidade da pasta, e a data, escrita em inglês. A mensagem vem numa linha à parte, mais abaixo. O `(HEAD -> main)` marca o commit mais recente, aquele onde estás.

O `git log` mostra o email de cada commit a quem tiver o repositório. É por isso que a identidade do tema 01 usa um email `example.com`.

Um histórico comprido não cabe no terminal, e a última linha fica `:`. Anda com as setas, ou com a barra de espaços, e sai com a tecla `q`.

### O git show mostra o que um commit mudou

O `git log` diz que o commit `0760247` acrescentou o ferro, mas não diz que linhas mudaram. Para isso existe o `git show` (mostrar), com o código do commit a seguir. Basta o código curto, copiado do `git log --oneline`:

```bash
git show 0760247
```

Antes de veres a resposta, prevê: que linhas do `armazem.py` vão aparecer com `+`?

```text
commit 0760247d7af284c0922d258b6feca9d466def6da
Author: Ana Exemplo <ana.exemplo@example.com>
Date:   Mon Dec 7 10:03:00 2026 +0000

    Acrescenta o ferro ao inventário

diff --git a/armazem.py b/armazem.py
index ed28c54..ecccd91 100644
--- a/armazem.py
+++ b/armazem.py
@@ -1,7 +1,7 @@
 # armazem.py: o inventário do armazém de um jogo de construção.
 
-materiais = ["troncos", "tábuas", "pedra"]
-quantidades = [12, 30, 45]
+materiais = ["troncos", "tábuas", "pedra", "ferro"]
+quantidades = [12, 30, 45, 20]
 
 # Escreve cada material com a quantidade que há no armazém.
 for i in range(len(materiais)):
```

As duas listas com o ferro aparecem com `+`, e as antigas com `-`. A primeira parte é a do `git log`: o código, o autor, a data e a mensagem. A segunda lê-se como a resposta do `git diff --cached`, com as linhas apagadas e acrescentadas por esse commit.

## Parte 2: Documentar o projeto

### O README diz o que é o projeto e como se usa

Um colega abre a pasta do teu projeto. Que ficheiro corre? Para que serve o programa? O que tem cada ficheiro? Os nomes dos ficheiros não respondem a isto.

O **README** é o ficheiro que apresenta o projeto a quem chega. Chama-se `README.md` (de *read me*, lê-me), fica na pasta do repositório e escreve-se em Markdown. É o primeiro ficheiro que se lê, e o GitHub mostra-o na página do projeto.

Um README curto responde a três perguntas: o que é o programa, como se corre e o que tem cada ficheiro. Este é o README do armazém:

````markdown
# Armazém

Programa em Python que mostra os materiais do armazém de um jogo de construção e a quantidade de cada um.

## Como correr

```text
python armazem.py
```

## Ficheiros

| Ficheiro | O que tem |
| --- | --- |
| `armazem.py` | o programa |
| `armazem_plano.md` | o plano do programa |
| `.gitignore` | os ficheiros que o Git não guarda |
| `README.md` | esta descrição |
````

O título, com `#`, é o nome do projeto. A frase a seguir diz o que o programa faz. Cada secção, com `##`, responde a uma pergunta. O comando vai num bloco de código, e os ficheiros vão numa tabela. Os sinais estão todos na [consulta rápida de Markdown](../consulta/markdown-formatacao-basica.md). No VS Code, o Ctrl+Shift+V, ou Cmd+Shift+V no Mac, mostra o README já formatado.

O README é um ficheiro do projeto como os outros: prepara-se, confirma-se com o `git diff --cached` e guarda-se num commit. Quando o programa muda, o README muda também, para não dizer o que já não é verdade.

## Parte 3: As duas formas do git diff

### O git diff mostra o que ainda não preparaste

Mudaste dois ficheiros e já preparaste um deles. O `git diff --cached` mostra o que preparaste, mas o que mudaste no outro? O `git diff`, sem opção, compara a pasta de trabalho com a área de preparação. Mostra as alterações que fizeste e que ainda não preparaste:

```bash
git diff
```

No armazém, acrescentaste o carvão às listas do `armazem.py` e preparaste-o. Depois escreveste no `README.md` uma secção nova, sem a preparar. A resposta começa assim:

```text
diff --git a/README.md b/README.md
index 520eb3e..1f6babb 100644
--- a/README.md
+++ b/README.md
@@ -2,6 +2,10 @@
 
 Programa em Python que mostra os materiais do armazém de um jogo de construção e a quantidade de cada um.
 
+## O que faz
+
+Escreve, numa linha cada um, o nome de cada material e a quantidade que há.
+
 ## Como correr
```

Aparece só o `README.md`. O `armazem.py` não aparece, porque já está na área de preparação: a pasta de trabalho e a área de preparação têm a mesma versão dele.

Um ficheiro novo também não aparece no `git diff`, porque o Git só compara os ficheiros que já segue. Os ficheiros novos só aparecem no `git status`.

### O git diff e o git diff --cached comparam zonas diferentes

Os dois comandos mostram diferenças, mas entre zonas diferentes:

```mermaid
flowchart LR
    T["Pasta de trabalho"] <-- "git diff" --> P["Área de preparação"]
    P <-- "git diff --cached" --> H["Último commit"]
```

O diagrama mostra o que cada um compara. O `git diff` compara a pasta de trabalho com a área de preparação. O `git diff --cached` compara a área de preparação com o último commit.

A tabela mostra o que cada um responde, ao longo de uma alteração a um ficheiro:

| Depois de | `git diff` | `git diff --cached` |
| --- | --- | --- |
| Editar e guardar o ficheiro | Mostra a alteração | Não mostra nada |
| `git add` do ficheiro | Não mostra nada | Mostra a alteração |
| `git commit` | Não mostra nada | Não mostra nada |

Depois do `git add`, o `git diff` fica vazio, e parece que a alteração desapareceu. Não desapareceu: passou para a área de preparação, e é o `git diff --cached` que a mostra. Depois do commit, os dois ficam vazios, porque as três zonas têm a mesma versão.

## Parte 4: Corrigir o último commit

### O git commit --amend substitui o último commit

Acabaste de fazer um commit e reparas que a mensagem tem um erro, como "Muda a quantidade de pedar". Ou esqueceste-te de preparar um ficheiro que fazia parte da mesma alteração. Um commit novo só para isso deixava o histórico com dois commits para uma só alteração.

O comando `git commit --amend` (de *amend*, emendar) substitui o último commit por um novo, corrigido. Para mudar a mensagem:

```bash
git commit --amend -m "Muda a quantidade de pedra para 50"
```

```text
[main 9e286e9] Muda a quantidade de pedra para 50
 Date: Mon Dec 7 10:07:00 2026 +0000
 1 file changed, 1 insertion(+), 1 deletion(-)
```

O commit corrigido tem a mensagem nova e um código novo, `9e286e9`. O commit com a mensagem errada deixa de aparecer no `git log`. A linha `Date` mostra a data do commit original, que se mantém.

Para juntar um ficheiro esquecido, faz o `git add` dele antes do `git commit --amend`, e ele entra no commit corrigido.

O `--amend` só serve para o último commit. Como troca o commit por outro, com outro código, só se usa enquanto o commit está apenas no teu computador. Quando o projeto estiver no GitHub, no tema 03, o GitHub fica com o commit antigo e o teu computador com o novo. Os dois deixam de bater certo. Por isso, nas aulas, treinas o `--amend` numa cópia de treino, e não no projeto que vai para o GitHub. Um erro num commit mais antigo corrige-se com um commit novo, e um erro só na mensagem de um commit antigo fica como está.

## Parte 5: Marcar uma versão

### Uma tag dá nome a uma versão

O armazém tem uma versão que já faz tudo o que o plano pedia. Daqui a um mês, queres voltar a ver essa versão. O código, `9e286e9`, não diz nada, e no meio de vinte commits ninguém se lembra dele.

Uma **tag** (etiqueta) é um nome que fica preso a um commit, como `v1.0`. Uma **tag anotada** guarda também quem a criou, a data e uma mensagem, como um commit. Cria-se com a opção `-a` (de *annotated*, anotada) e a mensagem com `-m`:

```bash
git tag -a v1.0 -m "Primeira versão do armazém, com cinco materiais"
```

O comando não responde quando corre bem. A tag fica no commit onde estás, o mais recente. O `git tag`, sozinho, mostra a lista das tags. O `git log --oneline` mostra a tag ao lado do commit, e começa assim:

```text
9e286e9 (HEAD -> main, tag: v1.0) Muda a quantidade de pedra para 50
f6af7a6 Acrescenta ao README o que o programa faz
```

O `git show v1.0` mostra a tag e o commit dela. Começa assim:

```text
tag v1.0
Tagger: Ana Exemplo <ana.exemplo@example.com>
Date:   Mon Dec 7 10:09:00 2026 +0000

Primeira versão do armazém, com cinco materiais

commit 9e286e9a180ba1f07c11706547f3b816cc9cb279
```

As primeiras linhas são as da tag: o nome, quem a criou, a data e a mensagem. A seguir vem o commit, como no `git show` de um commit.

Os nomes das tags seguem um costume. A `v0.1` é uma versão ainda a meio, a `v1.0` é a primeira versão completa, e a `v1.1` é uma pequena correção dela. Uma tag não anda: os commits seguintes ficam por cima, e a `v1.0` continua no mesmo commit. É isso que a distingue do `(HEAD -> main)`, que passa sempre para o commit mais recente.

## Exemplo guiado: o armazém documentado e marcado

Neste exemplo, o armazém do tema 01 ganha um README, mais um material, uma correção e a tag da primeira versão. Parte do repositório do exemplo guiado do tema 01, com três commits, e usa a mesma identidade inventada.

### Passo 1: De onde se parte

```bash
git status
git log --oneline
```

O `git status` não mostra alterações por guardar. O `git log --oneline` mostra os três commits do tema 01, com o `0760247`, que acrescentou o ferro, em cima. O `git log` completo é o da secção do `git log`.

### Passo 2: O README

Na pasta do armazém, cria-se o `README.md`, com o texto da secção do README. O `git status` mostra-o em `Untracked files`. Prepara-se, confirma-se e faz-se o commit:

```bash
git add README.md
git diff --cached
git commit -m "Acrescenta o README do armazém"
```

O `git diff --cached` mostra as 18 linhas do README, todas com `+`. O commit responde `1 file changed, 18 insertions(+)` e `create mode 100644 README.md`.

### Passo 3: Duas alterações, duas formas do git diff

Chegou carvão ao armazém. Em `armazem.py`, as duas listas passam a ter o carvão, com 8 unidades:

```python
materiais = ["troncos", "tábuas", "pedra", "ferro", "carvão"]
quantidades = [12, 30, 45, 20, 8]
```

O programa passa a escrever uma linha a mais, `carvão: 8`. Prepara-se o programa com `git add armazem.py`. A seguir, escreve-se no `README.md` a secção "O que faz", antes de "Como correr":

```text
## O que faz

Escreve, numa linha cada um, o nome de cada material e a quantidade que há.
```

O `git status` mostra o `armazem.py` em `Changes to be committed` e o `README.md` em `Changes not staged for commit`. O `git diff` mostra só a secção nova do README, como na secção do `git diff`. O `git diff --cached` mostra só as listas do programa:

```text
-materiais = ["troncos", "tábuas", "pedra", "ferro"]
-quantidades = [12, 30, 45, 20]
+materiais = ["troncos", "tábuas", "pedra", "ferro", "carvão"]
+quantidades = [12, 30, 45, 20, 8]
```

São duas alterações diferentes, e por isso guardam-se em dois commits. Primeiro o programa, que já está preparado:

```bash
git commit -m "Acrescenta o carvão ao inventário"
git diff --cached
git add README.md
git commit -m "Acrescenta ao README o que o programa faz"
```

Depois do primeiro commit, o `git diff --cached` não mostra nada: a área de preparação ficou vazia. O README ainda estava só na pasta de trabalho, e por isso prepara-se, e faz-se o commit dele a seguir.

### Passo 4: Um engano na mensagem

A pedra passa de 45 para 50 unidades. Muda-se o `armazem.py`, prepara-se, e o commit sai com um erro na mensagem:

```bash
git add armazem.py
git commit -m "Muda a quantidade de pedar"
git log --oneline -2
```

O `-2` mostra só os dois últimos commits:

```text
15a0c6a Muda a quantidade de pedar
f6af7a6 Acrescenta ao README o que o programa faz
```

É o último commit, e só existe neste computador. Corrige-se:

```bash
git commit --amend -m "Muda a quantidade de pedra para 50"
git log --oneline -2
```

```text
9e286e9 Muda a quantidade de pedra para 50
f6af7a6 Acrescenta ao README o que o programa faz
```

O commit `15a0c6a` foi substituído pelo `9e286e9`, com a mensagem certa. O commit de baixo, `f6af7a6`, não mudou.

### Passo 5: A versão 1.0

O armazém faz agora tudo o que o plano pedia, e por isso marca-se a versão:

```bash
git tag -a v1.0 -m "Primeira versão do armazém, com cinco materiais"
git log --oneline
```

```text
9e286e9 (HEAD -> main, tag: v1.0) Muda a quantidade de pedra para 50
f6af7a6 Acrescenta ao README o que o programa faz
c606bd3 Acrescenta o carvão ao inventário
d1bfe08 Acrescenta o README do armazém
0760247 Acrescenta o ferro ao inventário
5a6fa8f Acrescenta o plano do armazém
75d35a4 Guarda a primeira versão do armazém
```

Sete commits, cada um com uma alteração, e a tag `v1.0` no último. O programa escreve os cinco materiais, com a pedra a 50. Num repositório teu, os códigos são outros.

## Erros frequentes

### O git commit --amend abre um editor

O que se vê: escreveste o `git commit --amend` sem o `-m`. O terminal enche-se de linhas começadas por `~`, ou abre-se no VS Code um separador `COMMIT_EDITMSG`, com a mensagem antiga.

Porque acontece: sem o `-m`, o Git pede-te a mensagem nova num editor.

Como se corrige: se vês as linhas `~`, sai do editor com Esc, depois `:q!` e Enter. Se é o separador `COMMIT_EDITMSG`, fecha-o sem mudar nada. Nos dois casos, a mensagem do commit não muda. Repete o `--amend` com o `-m` e a mensagem certa.

### fatal: ambiguous argument

O que se vê: o `git show` responde `fatal: ambiguous argument` e o código que escreveste.

Porque acontece: o código não é o de nenhum commit desta pasta. Copiaste mal, ou estás noutra pasta.

Como se corrige: corre o `git log --oneline` nesta pasta e copia o código de lá, com o rato.

### fatal: tag 'v1.0' already exists

O que se vê: o `git tag -a` responde `fatal: tag 'v1.0' already exists`.

Porque acontece: já há uma tag com esse nome nesta pasta. Uma tag é um nome para um só commit.

Como se corrige: vê as tags com o `git tag`. Se a versão é outra, dá-lhe outro nome, como `v1.1`.

## Palavras novas deste guia

- README: o ficheiro `README.md`, em Markdown, que diz o que é o projeto, como se corre e o que tem cada ficheiro.
- Tag: um nome preso a um commit, como `v1.0`, para encontrar essa versão mais tarde.
- Tag anotada: uma tag que guarda também quem a criou, a data e uma mensagem.

O que faz cada comando deste guia:

- `git log`: mostra o histórico, com o código, o autor, a data e a mensagem de cada commit.
- `git log --oneline -2`: mostra só os dois últimos commits, numa linha cada um.
- `git show` e o código de um commit: mostra esse commit e as linhas que ele mudou.
- `git diff`: mostra o que mudaste e ainda não preparaste.
- `git commit --amend -m "mensagem"`: substitui o último commit por um corrigido.
- `git tag -a v1.0 -m "mensagem"`: cria uma tag anotada no commit onde estás. `git tag`: mostra as tags.
- `git show v1.0`: mostra a tag e o commit dela.

## O que vem a seguir

No tema 03, GitHub e remotos, envias o teu jogo do galo para o GitHub e trazes de lá as alterações.

## Para saber mais

- Scott Chacon e Ben Straub, [Pro Git](https://git-scm.com/book/pt-br/v2), em português do Brasil: o livro oficial do Git. No capítulo 2, lê "Vendo o histórico de Commits", "Desfazendo coisas" e "Criando Tags".
- GitHub Docs, [About READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes), em inglês: o que o GitHub faz com o README de um repositório.

![Rodapé](../imagens/rodape.png)
