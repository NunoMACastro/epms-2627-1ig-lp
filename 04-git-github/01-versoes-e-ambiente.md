![Cabeçalho](../imagens/cabecalho.png)

# Versões e ambiente

Neste guia aprendes a guardar versões dos teus programas com o Git, e vês por onde passa uma alteração até ficar guardada. Vês também como se faz o mesmo com os botões do VS Code. O exemplo é uma Pokédex, um programa que mostra os Pokémon, as criaturas que apanhas num jogo.

Usa o terminal do VS Code, os comandos e os caminhos das pastas. Rever: [O terminal trabalha numa pasta](../02-python/01-do-algoritmo-ao-programa.md#o-terminal-trabalha-numa-pasta). Para praticar: [laboratório](laboratorios/01-versoes-e-ambiente-laboratorio.md) e [ficha de exercícios](exercicios/01-versoes-e-ambiente-exercicios.md).

## Neste guia

1. [Parte 1: O controlo de versões](#parte-1-o-controlo-de-versões)
2. [Parte 2: O Git no teu computador](#parte-2-o-git-no-teu-computador)
3. [Parte 3: As três zonas](#parte-3-as-três-zonas)
4. [Parte 4: O primeiro commit](#parte-4-o-primeiro-commit)
5. [Parte 5: O Git no VS Code](#parte-5-o-git-no-vs-code)
6. [Exemplo guiado: a Pokédex no Git](#exemplo-guiado-a-pokédex-no-git)

## Parte 1: O controlo de versões

### Guardar cópias não chega

Esta é a pasta de um trabalho de grupo ao fim de uma semana:

```text
jogo-do-grupo/
├── jogo.py
├── jogo-final.py
├── jogo-final-a-serio.py
└── jogo-final-2-corrigido-pelo-joao.py
```

Qual é a versão boa? O que mudou entre a segunda e a terceira? Quem apagou a contagem dos pontos, e porquê? Os nomes não respondem a nada disto. E se o João corrigiu uma cópia antiga, as correções dos colegas perderam-se.

Para isto existe o **controlo de versões**: um programa que guarda as versões de uma pasta. Sempre que lhe pedes, guarda os ficheiros como estão nesse momento, com a data, o autor e uma frase que diz o que mudou. Cada versão guardada chama-se um **commit**, uma palavra inglesa que se usa como está: "fazer um commit".

Com o controlo de versões, cada ficheiro tem um só nome, `jogo.py`. As versões antigas ficam todas guardadas, e podes sempre ver o que mudou, quando, quem o mudou e porquê.

Uma cópia de segurança serve para outra coisa. Guarda a pasta noutro sítio, como uma pen, para o caso de o computador avariar, mas não diz o que mudou. O controlo de versões não a substitui: as versões ficam dentro da pasta, e se o disco avariar perdem-se com ela.

### O Git e o GitHub não são a mesma coisa

O **Git** é o programa de controlo de versões que usamos. Instala-se no computador e trabalha na tua pasta, sem precisar de Internet.

O **GitHub** é um site onde se guardam cópias de pastas com Git, para as partilhar e trabalhar em equipa. Já lá estiveste: os materiais da disciplina estão no GitHub.

Pensa numa máquina fotográfica e num álbum partilhado na Internet. O Git é a máquina, que guarda as fotografias no teu computador. O GitHub é o álbum, que recebe as fotografias que lhe envias, para outras pessoas as verem. Neste tema só usas o Git. O GitHub fica para o tema 03.

## Parte 2: O Git no teu computador

### O terminal recebe comandos

O Git usa-se no terminal, como o Python: escreves um comando, carregas em Enter e lês a resposta. O terminal do VS Code abre-se no menu Terminal, com New Terminal, já dentro da pasta que tens aberta.

Um comando do Git começa sempre pela palavra `git`, seguida do que queres que ele faça. Este pergunta-lhe a versão:

```bash
git --version
```

A resposta é uma linha como `git version 2.51.0.windows.1`, com os números da versão instalada. As palavras que começam por hífens, como `--version`, são opções, que dizem ao comando como trabalhar. Os comandos escrevem-se exatamente assim, em minúsculas e com os espaços no sítio. As respostas do Git vêm em inglês.

Nos portáteis da escola, o Git já está instalado, e confirmas que ele lá está com este comando.

<details>
<summary>Para ires mais longe: instalar o Git no teu computador</summary>

No Windows, abre `https://git-scm.com/downloads/win`, descarrega a versão mais recente e abre o instalador. As respostas que já vêm escolhidas servem, menos uma. No ecrã "Choosing the default editor used by Git", escolhe "Use Visual Studio Code as Git's default editor". Nos outros ecrãs, carrega em Next.

No Mac, abre o Terminal e escreve `git --version`. Se o Git não estiver instalado, o macOS oferece-se para instalar as ferramentas de linha de comandos, que o trazem. Carrega em Instalar e espera que acabe.

Nos dois, confirmas que ficou instalado com `git --version`. Se o VS Code já estava aberto, fecha-o e volta a abri-lo, para o terminal dele encontrar o Git.

</details>

### Um repositório é uma pasta com memória

Para o Git guardar as versões de uma pasta, tens de lhe dizer qual. Abres a pasta no VS Code, abres o terminal e escreves:

```bash
git init -b main
```

A resposta é uma linha como esta, com o caminho da tua pasta:

```text
Initialized empty Git repository in C:/Users/aluno/Documents/pokedex/.git/
```

Quer dizer "criei um repositório vazio": ainda não tem versões guardadas, e os teus ficheiros continuam na pasta. Um **repositório** é uma pasta com memória. É a pasta de sempre, com uma pasta escondida lá dentro, chamada `.git`, onde o Git guarda todas as versões:

```text
pokedex/
├── .git/                 a memória do Git, escondida
├── pokedex.py
└── pokedex_plano.md
```

O `init` (de *initialize*, iniciar) cria a pasta `.git`. O `-b main` dá o nome `main` ao histórico desta pasta, o mesmo nome que o GitHub usa.

Para evitar os problemas mais comuns:

- faz o `git init` uma só vez em cada pasta, no início;
- fá-lo com a pasta do projeto aberta no VS Code, e nunca com outra pasta aberta, como a `lp-python` inteira ou a pasta Documentos;
- não mexas na pasta `.git` nem a apagues, porque apagá-la apaga todas as versões. O Windows e o VS Code escondem-na para não lhe tocares por engano.

## Parte 3: As três zonas

### A pasta de trabalho, a área de preparação e o histórico

Imagina que corrigiste um erro no `pokedex.py` e começaste a escrever o plano, que ainda não acabaste. Queres guardar a correção, mas não o plano a meio. Se o Git guardasse tudo o que mudou, guardava as duas coisas juntas.

Por isso, o Git funciona como uma fotografia de grupo: primeiro escolhes quem entra no enquadramento, e só depois carregas no botão. Cada alteração passa por três zonas:

- A **pasta de trabalho** é a pasta que vês e editas no VS Code, onde mudas os ficheiros.
- A **área de preparação** guarda uma cópia do que vai entrar no próximo commit, como estava quando a preparaste. É o enquadramento da fotografia.
- O **histórico** é a sequência dos commits guardados, dentro da pasta `.git`.

```mermaid
flowchart LR
    T["Pasta de trabalho<br>os ficheiros que editas"] -- "git add" --> P["Área de preparação<br>o que entra no próximo commit"]
    P -- "git commit" --> H["Histórico<br>os commits guardados"]
```

O diagrama mostra o caminho de uma alteração. O comando `git add` copia-a da pasta de trabalho para a área de preparação. O comando `git commit` guarda no histórico o que está na área de preparação.

No caso do início, pões só o `pokedex.py` na área de preparação e fazes o commit. O plano fica na pasta de trabalho, à espera de estar pronto.

Repara que há três coisas diferentes. Guardar o ficheiro, com Ctrl+S, muda-o só na pasta de trabalho. O `git add` prepara-o. Só o commit o guarda no histórico.

### O comando git status diz em que zona está cada ficheiro

Para saberes em que zona está cada ficheiro, pergunta ao Git com `git status`. É o comando que mais vais usar: antes de cada comando, para saberes de onde partes, e depois, para confirmares o que mudou.

Logo a seguir ao `git init` na pasta da Pokédex, a resposta é esta:

```text
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	pokedex.py
	pokedex_plano.md

nothing added to commit but untracked files present (use "git add" to track)
```

`On branch main` quer dizer que estás no histórico chamado `main`. `No commits yet` quer dizer que ainda não há commits. Depois vem a lista dos ficheiros que o Git ainda não segue. A última linha diz que ainda não puseste nada na área de preparação. As linhas entre parênteses são sugestões do Git. Lê-as, mas não as sigas sem saber o que fazem: a que diz `discard changes` deita fora as tuas alterações.

Um ficheiro passa a ser **seguido** pelo Git quando o preparas pela primeira vez com `git add`. Daí em diante, o Git compara-o sempre com o último commit, e diz-te quando ele muda.

A resposta do `git status` arruma os ficheiros em grupos, cada um com um título em inglês:

| O que o Git escreve | O que quer dizer | Em que zona está a alteração |
| --- | --- | --- |
| `Untracked files` | Ficheiros novos, que o Git ainda não segue | Só na pasta de trabalho |
| `Changes to be committed` | O que vai entrar no próximo commit | Na área de preparação |
| `Changes not staged for commit` | Ficheiros seguidos, mudados depois do último commit e ainda não preparados | Só na pasta de trabalho |
| `nothing to commit, working tree clean` | Nada mudou desde o último commit | A pasta de trabalho é igual ao último commit |

Dentro dos grupos, `new file` é um ficheiro novo, e `modified` é um ficheiro mudado.

## Parte 4: O primeiro commit

### A identidade do autor

Cada commit guarda quem o fez, com um nome e um email. Antes do primeiro commit numa pasta, dizes ao Git quem és, com dois comandos:

```bash
git config user.name "Ana Exemplo"
git config user.email "ana.exemplo@example.com"
```

O `config` muda uma configuração do Git, e o valor vai entre aspas, por causa do espaço. Para confirmares, `git config user.name`, sem valor, mostra o nome guardado. Se não mostrar nada, ainda não há nome.

Escritos assim, os comandos guardam a identidade só nesta pasta. Os portáteis da escola são partilhados, e uma identidade guardada para o portátil inteiro ia parar aos commits do colega que o usasse a seguir. Por isso, configuras a identidade em cada repositório novo.

A identidade que usas depende da pasta:

- num **repositório de treino**, usa uma identidade inventada, como a do exemplo. É uma cópia de uma pasta, só para experimentares, e podes estragá-la à vontade;
- no repositório do teu projeto, usa o teu nome e apelido e o email `nome.apelido@example.com`. No lugar de `nome.apelido`, escreve o teu nome e apelido, sem acentos.

O domínio `example.com` existe só para exemplos e não recebe emails. Assim, o teu email verdadeiro não fica no histórico, que mais tarde vai para o GitHub. No tema 03, trocas este email pelo que o GitHub te der.

<details>
<summary>Para ires mais longe: a identidade para o computador todo</summary>

Na documentação vais encontrar `git config --global user.name "..."`. Com a opção `--global`, a identidade fica guardada para todos os repositórios do computador, e não precisas de a repetir em cada pasta. Num computador só teu, em casa, é prático. Num portátil partilhado, como os da escola, não se usa.

</details>

### O .gitignore diz o que fica de fora

O sistema operativo cria às vezes ficheiros nas pastas que não são teus: o Windows cria `Thumbs.db` e `desktop.ini`, e o Mac cria `.DS_Store`. Não fazem parte do projeto e não devem entrar no histórico.

O ficheiro `.gitignore`, na pasta do repositório, diz ao Git que ficheiros deve ignorar, um nome por linha. Um ficheiro ignorado não aparece no `git status` e não entra nos commits, mesmo que exista na pasta. As linhas que começam por `#` são comentários:

```text
# Ficheiros que o sistema operativo cria sozinho e que não são do projeto.
.DS_Store
Thumbs.db
desktop.ini
```

O `.gitignore` faz-se antes do primeiro commit, porque só vale para os ficheiros que o Git ainda não segue. Um ficheiro que já entrou num commit fica no histórico, e o Git continua a segui-lo, mesmo que depois o escrevas no `.gitignore`.

O nome começa por um ponto e não tem extensão. Cria-o no VS Code, porque o Windows esconde às vezes as extensões, e um `.gitignore.txt` não serve.

### O comando git add escolhe o que entra no commit

O comando `git add` põe um ficheiro na área de preparação. Escreves a seguir o nome do ficheiro. Na pasta da Pokédex, já com o `.gitignore`, preparas primeiro o `.gitignore` e depois o programa:

```bash
git add .gitignore
git add pokedex.py
```

Prevê: depois destes dois comandos, em que grupo do `git status` aparece o `pokedex_plano.md`?

```text
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
	new file:   .gitignore
	new file:   pokedex.py

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	pokedex_plano.md
```

O `.gitignore` e o `pokedex.py` passaram para `Changes to be committed`, com `new file` à frente. O `pokedex_plano.md` ficou em `Untracked files`, porque não estava em nenhum comando. Nada foi guardado ainda: escolheste quem entra na fotografia, mas ainda não carregaste no botão.

O `git add` copia o ficheiro como está nesse momento. Se o mudares depois do `git add`, a mudança nova fica só na pasta de trabalho, e tens de o preparar outra vez. Se fizeres o commit sem o segundo `git add`, ele leva a versão que preparaste, e a mudança nova continua em `Changes not staged for commit`.

Nas aulas, preparas um ficheiro de cada vez, com um `git add` para cada um, e confirmas com o `git status`. Assim, nenhum ficheiro entra no histórico sem o teres visto.

<details>
<summary>Para ires mais longe: o git add com um ponto</summary>

O comando `git add .`, com um ponto, prepara de uma vez todos os ficheiros novos e mudados da pasta onde estás. É rápido, mas leva também o que não querias, como um ficheiro de testes esquecido. Quem o usa vê sempre o `git status` antes. Nas aulas, preparamos os ficheiros um a um.

</details>

### O git diff --cached mostra o que vai entrar no commit

O `git status` diz que ficheiros estão preparados, mas não diz o que têm. Antes de um commit, queres ver exatamente o que vai ficar guardado. Para isso existe o `git diff` (de *difference*, diferença) com a opção `--cached`, que lhe diz para olhar para a área de preparação:

```bash
git diff --cached
```

Depois de preparares o `.gitignore` e o `pokedex.py`, a resposta é esta:

```text
diff --git a/.gitignore b/.gitignore
new file mode 100644
index 0000000..3d84104
--- /dev/null
+++ b/.gitignore
@@ -0,0 +1,4 @@
+# Ficheiros que o sistema operativo cria sozinho e que não são do projeto.
+.DS_Store
+Thumbs.db
+desktop.ini
diff --git a/pokedex.py b/pokedex.py
new file mode 100644
index 0000000..75d95f1
--- /dev/null
+++ b/pokedex.py
@@ -0,0 +1,8 @@
+# pokedex.py: os Pokémon que apanhaste num jogo, e quantos são de cada um.
+
+nomes = ["Pidgey", "Rattata", "Magikarp"]
+capturas = [12, 30, 45]
+
+# Escreve cada Pokémon e quantos apanhaste.
+for i in range(len(nomes)):
+    print(nomes[i] + ":", capturas[i])
```

Aqui, cada ficheiro começa por um cabeçalho de seis linhas. A primeira, `diff --git`, diz o nome do ficheiro. As linhas `---` e `+++` dizem o nome antes e depois da mudança, e num ficheiro novo a primeira diz `/dev/null`. São do cabeçalho, e não contam como linhas mudadas. As linhas `new file mode` e `index` são informação do Git, que não precisas de ler. A linha com `@@` diz onde está a mudança: aqui, as linhas 1 a 8 do ficheiro novo. Como os dois ficheiros são novos, todas as linhas têm `+` à frente: vão todas entrar. O `pokedex_plano.md` não aparece, porque não está na área de preparação.

Depois do primeiro commit, quando mudas e preparas um ficheiro que o Git já segue, o `git diff --cached` mostra só o que mudou. Uma linha com `+` à frente foi acrescentada, e uma linha com `-` foi apagada. Uma linha alterada aparece duas vezes: a antiga, com `-`, e a nova, com `+`. As linhas sem sinal à frente não mudaram e estão lá para dar contexto. Aparecem só as que estão à volta da mudança, e não o ficheiro inteiro.

Se o `git diff --cached` não mostrar nada, a área de preparação está vazia: faltou o `git add`.

Se a resposta não couber no terminal, a última linha fica `:` ou `(END)`, e o terminal deixa de aceitar comandos. Anda com as setas e sai com a tecla `q`.

### Um commit guarda uma alteração com sentido

Com a área de preparação confirmada, o commit guarda-a no histórico:

```bash
git commit -m "Guarda a primeira versão da Pokédex"
```

O `-m` (de *message*, mensagem) dá a mensagem do commit, entre aspas. A resposta diz o que ficou guardado:

```text
[main (root-commit) 2946444] Guarda a primeira versão da Pokédex
 2 files changed, 12 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 pokedex.py
```

O `main` é o histórico onde o commit entrou, e `root-commit` diz que é o primeiro. O `2946444` é o início do código que identifica o commit, e o teu vai ser outro. A segunda linha diz que mudaram 2 ficheiros, com 12 linhas acrescentadas. Cada `create mode` é um ficheiro que entrou no histórico pela primeira vez.

A mensagem diz o que a alteração faz, para quem ler o histórico daqui a um mês, que podes ser tu. Uma boa mensagem:

- começa por um verbo, como "Acrescenta", "Corrige", "Muda" ou "Tira";
- diz o quê e onde: "Corrige as capturas do Magikarp", e não "Correções";
- nunca é "update", "alterações", "teste" ou "asdf", que não dizem nada.

Cada commit leva uma só alteração com sentido. Uma correção no programa e um plano novo são duas alterações, e por isso dois commits. O número de commits não mede o trabalho. Um commit por cada linha é tão difícil de ler como um só commit no fim do ano.

Para veres a lista dos commits, usa o `git log` (o registo dos commits) com a opção `--oneline` (numa linha):

```bash
git log --oneline
```

Mostra-os do mais recente para o mais antigo:

```text
2946444 (HEAD -> main) Guarda a primeira versão da Pokédex
```

Cada linha tem o código do commit e a mensagem. O `(HEAD -> main)` marca o commit mais recente.

## Parte 5: O Git no VS Code

### O painel Source Control

Tudo o que fizeste no terminal também se faz no VS Code, com o rato. Na barra da esquerda, o ícone Source Control, com três círculos ligados por linhas, abre o painel do Git. Também se abre com Ctrl+Shift+G, no Windows e no Mac.

O painel mostra as mesmas zonas, com outros nomes:

| No terminal | No painel Source Control |
| --- | --- |
| `Untracked files` e `Changes not staged for commit` | O grupo Changes |
| `Changes to be committed` | O grupo Staged Changes |
| `git add` | O botão `+`, Stage Changes, ao lado do ficheiro |
| `git diff --cached` | Carregar no nome de um ficheiro em Staged Changes |
| `git commit -m` | A caixa Message, para a mensagem, e o botão Commit |

Ao lado de cada ficheiro há uma letra:

- `U` (de *untracked*): um ficheiro que o Git ainda não segue;
- `A` (de *added*): um ficheiro novo, já preparado;
- `M` (de *modified*): um ficheiro mudado.

Carregar no nome de um ficheiro mudado mostra as duas versões lado a lado: a do último commit à esquerda, e a tua à direita. O terminal e o painel mexem no mesmo repositório: o que fazes num aparece logo no outro, e podes misturá-los.

Atenção a estes casos:

- O botão da seta curva, Discard Changes, deita fora as alterações do ficheiro. O VS Code pergunta antes, e, se confirmares, as alterações perdem-se. Não carregues nele.
- Num ficheiro com `U`, o Discard Changes apaga o ficheiro da pasta, porque não há nenhum commit dele para onde voltar. Só o recuperas da Reciclagem.
- Se carregares em Commit sem nada em Staged Changes, o VS Code pergunta se queres preparar todas as alterações e fazer o commit. Os botões são Yes, Always e Never. Fecha a pergunta e prepara os ficheiros um a um. Nunca carregues em Always, porque o VS Code passa a fazê-lo sempre, para todos os alunos que usam o portátil.

## Exemplo guiado: a Pokédex no Git

Neste exemplo, a Pokédex entra no Git, com três commits. A pasta `pokedex` tem dois ficheiros: o programa, `pokedex.py`, e o plano, `pokedex_plano.md`. O programa escreve cada Pokémon e quantos apanhaste:

```python
# pokedex.py: os Pokémon que apanhaste num jogo, e quantos são de cada um.

nomes = ["Pidgey", "Rattata", "Magikarp"]
capturas = [12, 30, 45]

# Escreve cada Pokémon e quantos apanhaste.
for i in range(len(nomes)):
    print(nomes[i] + ":", capturas[i])
```

O plano diz, em português, o que o programa faz e que dados usa:

```text
# Plano da Pokédex

O programa mostra cada Pokémon e quantos apanhaste.

Os dados são duas listas, pela mesma ordem: os nomes dos Pokémon e as capturas de cada um.
```

### Passo 1: Do zero aos dois primeiros commits

A pasta `pokedex` está aberta no VS Code, e o terminal também. A tabela junta os comandos das partes 2 a 4, pela ordem em que se usam, com uma identidade inventada:

| O que se faz | O que o Git responde | Onde ficam os ficheiros |
| --- | --- | --- |
| `git init -b main` | `Initialized empty Git repository in` e o caminho | Os dois só na pasta de trabalho, em `Untracked files` |
| `git config user.name "Ana Exemplo"` e `git config user.email "ana.exemplo@example.com"` | Nada | Como estavam |
| Cria-se o `.gitignore`, com as quatro linhas da parte 4 | Nada, porque não é um comando do Git | São agora três em `Untracked files` |
| `git add .gitignore` e `git add pokedex.py` | Nada | O `.gitignore` e o programa na área de preparação, e o plano na pasta de trabalho |
| `git diff --cached` | As 4 linhas do `.gitignore` e as 8 do programa, com `+` | Como estavam |
| `git commit -m "Guarda a primeira versão da Pokédex"` | `root-commit`, 2 ficheiros e 12 linhas | O `.gitignore` e o programa no histórico |
| `git add pokedex_plano.md` e `git diff --cached` | As 5 linhas do plano, com `+` | O plano na área de preparação |
| `git commit -m "Acrescenta o plano da Pokédex"` | 1 ficheiro e 5 linhas | Os três no histórico |

O plano fica num commit à parte, porque é outra alteração. Entre um comando e o outro, o `git status` confirma em que zona está cada ficheiro. No fim, responde `nothing to commit, working tree clean`: a pasta de trabalho é igual ao último commit.

### Passo 2: Uma alteração, do status ao commit

Apanhaste 20 Zubat, que ainda não estavam na Pokédex. As duas listas do `pokedex.py` ganham um elemento cada uma:

```python
nomes = ["Pidgey", "Rattata", "Magikarp", "Zubat"]
capturas = [12, 30, 45, 20]
```

Guardado o ficheiro, o programa corre e escreve uma linha a mais, `Zubat: 20`. O `git status` mostra o `pokedex.py` em `Changes not staged for commit`, com `modified` à frente. O ficheiro é seguido e mudou, mas ainda não foi preparado. O `git diff --cached`, nesta altura, não mostra nada, porque a área de preparação está vazia.

Prepara-se o ficheiro e confirma-se o que vai entrar:

```bash
git add pokedex.py
git diff --cached
```

```text
diff --git a/pokedex.py b/pokedex.py
index 75d95f1..87bddb6 100644
--- a/pokedex.py
+++ b/pokedex.py
@@ -1,7 +1,7 @@
 # pokedex.py: os Pokémon que apanhaste num jogo, e quantos são de cada um.
 
-nomes = ["Pidgey", "Rattata", "Magikarp"]
-capturas = [12, 30, 45]
+nomes = ["Pidgey", "Rattata", "Magikarp", "Zubat"]
+capturas = [12, 30, 45, 20]
 
 # Escreve cada Pokémon e quantos apanhaste.
 for i in range(len(nomes)):
```

As duas listas antigas aparecem com `-`, e as novas com `+`. As linhas sem sinal não mudaram. É só isso que vai entrar, e por isso guarda-se:

```bash
git commit -m "Acrescenta o Zubat à Pokédex"
```

A resposta diz `1 file changed, 2 insertions(+), 2 deletions(-)`. Uma linha alterada conta como uma linha apagada e uma acrescentada.

A tabela mostra o caminho do `pokedex.py` pelas três zonas, comando a comando:

| Depois de | O `git status` mostra o `pokedex.py` em | A alteração está |
| --- | --- | --- |
| Editar e guardar o ficheiro | `Changes not staged for commit` | Só na pasta de trabalho |
| `git add pokedex.py` | `Changes to be committed` | Na área de preparação |
| `git commit` | Não aparece: `nothing to commit, working tree clean` | No histórico |

### Passo 3: Os três commits

```bash
git log --oneline
```

```text
9870e93 (HEAD -> main) Acrescenta o Zubat à Pokédex
80582da Acrescenta o plano da Pokédex
2946444 Guarda a primeira versão da Pokédex
```

Três commits, do mais recente para o mais antigo, e cada mensagem diz o que mudou. Os códigos de um repositório teu vão ser outros.

## Erros frequentes

### O terminal diz que git não é reconhecido

O que se vê: depois de escreveres um comando do Git, aparece uma mensagem que começa por `git : The term 'git' is not recognized`.

Porque acontece: o Git não está instalado, ou o VS Code já estava aberto quando o Git foi instalado e ainda não o encontra.

Como se corrige: fecha o VS Code e volta a abri-lo. Se continuar, o Git não está instalado: num computador teu, instala-o, e na escola chama o professor.

### fatal: not a git repository

O que se vê: `fatal: not a git repository (or any of the parent directories): .git`.

Porque acontece: o terminal está numa pasta que não é um repositório. Ou abriste outra pasta no VS Code, ou ainda não fizeste o `git init`.

Como se corrige: vê na linha do terminal em que pasta estás. Abre no VS Code a pasta certa, com Open Folder, e abre um terminal novo. Só faz o `git init` se a pasta ainda não for um repositório.

### O commit não guarda nada

O que se vê: o `git commit` responde `nothing added to commit but untracked files present` ou `no changes added to commit`, e nenhum commit novo aparece.

Porque acontece: a área de preparação está vazia, porque faltou o `git add`.

Como se corrige: vê o `git status`, faz o `git add` dos ficheiros que queres e repete o commit.

### A última linha aparece com - e com +

O que se vê: acrescentaste uma linha no fim de um ficheiro. O `git diff --cached` mostra duas vezes a linha que já lá estava, com `-` e com `+`, e a linha `\ No newline at end of file`. O commit conta uma linha apagada.

Porque acontece: o ficheiro acabava sem mudança de linha depois da última linha, e o VS Code não a põe sozinho. Quando escreves uma linha nova, a antiga última linha ganha essa mudança de linha, e o Git conta-a como alterada.

Como se corrige: não é um erro, e não tens de corrigir nada. Para evitar, carrega em Enter no fim da última linha antes de guardares o ficheiro.

### O commit abre um ecrã estranho

O que se vê: depois do `git commit`, o terminal enche-se de linhas começadas por `~` e deixa de responder como antes. Ou abre-se no VS Code um separador chamado `COMMIT_EDITMSG`.

Porque acontece: escreveste o `git commit` sem o `-m` e a mensagem, ou carregaste no botão Commit do VS Code com a caixa Message vazia. O Git abriu um editor para escreveres a mensagem.

Como se corrige: no terminal com as linhas `~`, carrega em Esc, escreve `:q!` e carrega em Enter. No separador `COMMIT_EDITMSG`, fecha-o sem escrever nada. Nos dois casos, o commit é cancelado. Repete-o com o `-m "mensagem"`, ou com a mensagem escrita na caixa Message.

### fatal: pathspec did not match any files

O que se vê: o `git add` responde `fatal: pathspec`, o nome do ficheiro e `did not match any files`.

Porque acontece: o nome está mal escrito, ou o terminal está noutra pasta, e o ficheiro não está nela.

Como se corrige: vê o fim da linha do terminal. Se a pasta for a certa, copia o nome tal como o `git status` o mostra. Se não for, abre a pasta certa no VS Code e um terminal novo.

### warning: LF will be replaced by CRLF

O que se vê: no Windows, o `git add` responde com um aviso que diz `LF will be replaced by CRLF`.

Porque acontece: o Windows marca o fim de cada linha de uma maneira, e os outros sistemas de outra. O Git avisa que vai mudar essa marca.

Como se corrige: não é um erro, e o ficheiro ficou preparado. Continua.

### Author identity unknown

O que se vê: o commit falha, com `Author identity unknown` e `Please tell me who you are`.

Porque acontece: a identidade não está configurada nesta pasta. Num Mac, o commit pode não falhar: o Git usa o nome da conta do computador e avisa com `configured automatically`.

Como se corrige: a mensagem do Git sugere os comandos com `--global`. Não os copies, porque num portátil partilhado a identidade ficava para o colega seguinte. Escreve-os sem `--global`, como diz a linha `Omit --global to set the identity only in this repository`, e repete o commit.

### Juntaste um ficheiro que não querias

O que se vê: o `git status` mostra em `Changes to be committed` um ficheiro que não era para este commit.

Porque acontece: escreveste o nome errado no `git add`.

Como se corrige: usa o comando que o próprio `git status` sugere, na linha entre parênteses por baixo de `Changes to be committed`. Antes do primeiro commit, é `git rm --cached` seguido do nome do ficheiro; depois, é `git restore --staged` seguido do nome. Os dois tiram o ficheiro da área de preparação e não lhe mexem na pasta.

### O git status mostra ficheiros que não são do projeto

O que se vê: o `git status` mostra pastas que não são do teu projeto, como `lp-python/`, ou `Desktop/` e `Downloads/`.

Porque acontece: o `git init` foi feito com outra pasta aberta no VS Code, como a pasta Documentos, ou com nenhuma.

Como se corrige: não faças nenhum commit e chama o professor, que tira o repositório criado por engano. Depois abre a pasta do projeto no VS Code e faz lá o `git init`.

## Palavras novas deste guia

- Controlo de versões: um programa que guarda as versões de uma pasta, com o que mudou, quando, quem e porquê.
- Commit: uma versão guardada, com a data, o autor e uma mensagem que diz o que mudou.
- Git: o programa de controlo de versões que trabalha na tua pasta, no teu computador.
- GitHub: o site onde se guardam cópias de pastas com Git, para as partilhar e trabalhar em equipa.
- Repositório: uma pasta com uma pasta `.git` lá dentro, onde o Git guarda todas as versões.
- Pasta de trabalho: a pasta que vês e editas, onde mudas os ficheiros.
- Área de preparação: a zona com uma cópia do que vai entrar no próximo commit, como estava quando fizeste o `git add`.
- Histórico: a sequência dos commits guardados, dentro da pasta `.git`.
- Ficheiro seguido: um ficheiro que já foi preparado com `git add`, e que o Git compara sempre com o último commit.
- Repositório de treino: uma cópia de uma pasta, só para experimentar, que se pode estragar à vontade.

Os comandos deste guia, e o que cada um faz:

- `git --version`: mostra a versão do Git instalada.
- `git init -b main`: cria um repositório na pasta onde estás, com o histórico chamado `main`.
- `git status`: diz em que zona está cada ficheiro.
- `git config user.name` e `git config user.email`: guardam o nome e o email do autor nesta pasta.
- `git add`: copia um ficheiro para a área de preparação.
- `git diff --cached`: mostra o que está na área de preparação, e por isso o que vai entrar no próximo commit.
- `git commit -m "mensagem"`: guarda no histórico o que está na área de preparação.
- `git log --oneline`: mostra a lista dos commits, um por linha.

## O que vem a seguir

No tema 02, Histórico e documentação, lês o histórico com mais pormenor, escreves o README do projeto e marcas uma versão.

## Para saber mais

- Git, [página de transferências para Windows](https://git-scm.com/downloads/win), em inglês: o instalador do Git para o teu computador.
- Scott Chacon e Ben Straub, [Pro Git](https://git-scm.com/book/pt-br/v2), em português do Brasil: o livro oficial do Git, gratuito. O capítulo 2 trata do que viste neste guia.
- Visual Studio Code, [Source Control](https://code.visualstudio.com/docs/sourcecontrol/overview), em inglês: o painel do Git no VS Code, com imagens de cada botão.

![Rodapé](../imagens/rodape.png)
