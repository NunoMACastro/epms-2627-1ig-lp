![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Versões e ambiente

Praticas os comandos deste tema e a leitura das respostas do Git. Os exercícios 1 a 8 são obrigatórios. Trabalha numa pasta `ficha-git-01`, em Documentos, com as respostas num ficheiro `respostas.md`, cada uma com o número e a letra. Para rever: o [guia do tema](../01-versoes-e-ambiente.md) e o [laboratório](../laboratorios/01-versoes-e-ambiente-laboratorio.md).

## O cenário

Quase todos os exercícios usam o mesmo projeto. O placar é um programa pequeno para um torneio de jogos de tabuleiro da escola. Tem dois ficheiros: o programa, `placar.py`, que escreve os pontos de cada jogador, e as regras do torneio, `regras.md`.

## Exercício 1: Git, GitHub ou cópia de segurança

Para cada situação, diz se é o Git, o GitHub ou uma cópia de segurança, e justifica numa frase.

**a)** A Rita copia a pasta `placar` para uma pen, antes das férias.

**b)** No portátil dele, na pasta `placar`, o Tiago vê o que ele próprio mudou nas regras do torneio na semana passada, e porquê.

**c)** A turma abre no browser a página dos materiais da disciplina e lê o guia deste tema.

**d)** No autocarro, sem Internet, o Duarte guarda uma versão do placar com a mensagem "Acrescenta o Duarte ao placar".

Rever: [Guardar cópias não chega](../01-versoes-e-ambiente.md#guardar-cópias-não-chega) e [O Git e o GitHub não são a mesma coisa](../01-versoes-e-ambiente.md#o-git-e-o-github-não-são-a-mesma-coisa).

## Exercício 2: O primeiro commit

Dentro da pasta da ficha, cria a pasta `filmes`. Abre a `filmes` numa janela do VS Code só dela, com um terminal novo: a linha do terminal tem de acabar em `filmes`. Cria lá o ficheiro `filmes.md`, com três filmes de que gostas.

Põe a pasta no Git, com uma identidade inventada, e guarda o ficheiro num commit. Corre o `git log --oneline` e cola a resposta no `respostas.md`, que está na outra janela.

Rever: [Um repositório é uma pasta com memória](../01-versoes-e-ambiente.md#um-repositório-é-uma-pasta-com-memória) e [A identidade do autor](../01-versoes-e-ambiente.md#a-identidade-do-autor).

## Exercício 3: Ler o git status

Esta é a resposta do `git status` no repositório do placar, a meio de uma tarde de trabalho:

```text
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	modified:   placar.py

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   regras.md

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	jogadores.md
```

**a)** Em que zona está a alteração de cada um dos três ficheiros?

**b)** Se agora fizeres um commit, que ficheiros entram nele?

**c)** Escreve o comando que prepara para o próximo commit o ficheiro novo dos jogadores, sem as regras.

Rever: [O comando git status diz em que zona está cada ficheiro](../01-versoes-e-ambiente.md#o-comando-git-status-diz-em-que-zona-está-cada-ficheiro).

## Exercício 4: Prever o git status

O repositório do placar acabou de receber um commit, e o `git status` diz `nothing to commit, working tree clean`. A seguir, fazes isto, por esta ordem:

1. crias o ficheiro `jogadores.md`;
2. mudas os pontos da Rita no `placar.py` e guardas;
3. escreves `git add jogadores.md`.

**a)** Em que grupo do `git status` aparece cada um dos dois ficheiros, e com que palavra à frente?

**b)** A seguir, fazes `git commit -m "Acrescenta a lista dos jogadores inscritos"`. O que diz o `git status` agora?

Rever: [O comando git add escolhe o que entra no commit](../01-versoes-e-ambiente.md#o-comando-git-add-escolhe-o-que-entra-no-commit).

## Exercício 5: Mensagens de commit

Para cada alteração, escreve a mensagem do commit. Se achares que devia ser dividida em mais do que um commit, escreve uma mensagem para cada um e diz porquê.

**a)** No `placar.py`, corrigiste os pontos do Tiago, que estavam trocados com os da Rita.

**b)** No `regras.md`, corrigiste "vitoria" para "vitória" em duas linhas.

**c)** Vais acrescentar uma jogadora nova ao `placar.py` e, já que lá estás, escrever no `regras.md` quantos jogos tem o torneio.

Rever: [Um commit guarda uma alteração com sentido](../01-versoes-e-ambiente.md#um-commit-guarda-uma-alteração-com-sentido).

## Exercício 6: O rascunho fica de fora

Na pasta `filmes`, do exercício 2, cria um ficheiro `rascunho.txt` com os filmes que ainda queres ver. O `rascunho.txt` fica na pasta, mas não pode aparecer no `git status` nem entrar no histórico. Faz o que for preciso e guarda essa mudança num commit. O `git status` tem de ficar limpo, com o `rascunho.txt` ainda na pasta.

Rever: [O .gitignore diz o que fica de fora](../01-versoes-e-ambiente.md#o-gitignore-diz-o-que-fica-de-fora).

## Exercício 7: Um histórico com quatro commits

Dentro da pasta da ficha, cria a pasta `placar`, com estes dois ficheiros, copiados tal como estão.

O `placar.py`:

```python
# placar.py: os pontos dos jogadores de um torneio de jogos de tabuleiro.

jogadores = ["Rita", "Tiago", "Inês"]
pontos = [7, 5, 9]

# Escreve cada jogador com os pontos que tem.
for i in range(len(jogadores)):
    print(jogadores[i] + ":", pontos[i], "pontos")
```

O `regras.md`:

```text
# Regras do torneio

Cada vitória dá 3 pontos, e cada empate dá 1 ponto.
```

Põe a pasta `placar` no Git, com uma identidade inventada e o mesmo `.gitignore` do laboratório. Faz o `git init` com a pasta `placar` aberta no VS Code, e não a pasta da ficha. O histórico tem de contar esta história, do commit mais antigo para o mais recente:

1. entram o `.gitignore` e as regras;
2. entra o programa;
3. a Inês passa a ter 10 pontos;
4. as regras ganham uma linha nova: "Em caso de empate nos pontos, ganha quem tiver mais vitórias."

Faz as duas últimas alterações, nos dois ficheiros, antes do commit de qualquer uma delas. O histórico tem de as ter em commits separados. As mensagens são tuas. No fim, o `git status` diz `nothing to commit, working tree clean`. A resposta do `git log --oneline` também vai para o `respostas.md`.

Rever: [O .gitignore diz o que fica de fora](../01-versoes-e-ambiente.md#o-gitignore-diz-o-que-fica-de-fora) e [Exemplo guiado: a Pokédex no Git](../01-versoes-e-ambiente.md#exemplo-guiado-a-pokédex-no-git).

<details>
<summary>Pista</summary>

Antes de cada commit, o `git diff --cached` tem de mostrar só as linhas desse passo da história. Se mostrar outro ficheiro, não faças ainda o commit: tira esse ficheiro da área de preparação, como diz [Juntaste um ficheiro que não querias](../01-versoes-e-ambiente.md#juntaste-um-ficheiro-que-não-querias). Se a última linha antiga das regras aparecer com `-` e com `+`, não é engano: vê os erros frequentes do guia.

</details>

## Exercício 8: Ler um git diff --cached

Mais tarde, alguém mudou o placar e preparou a alteração. O `git diff --cached` responde isto:

```text
diff --git a/placar.py b/placar.py
index 12b14ea..8a5d4a8 100644
--- a/placar.py
+++ b/placar.py
@@ -1,8 +1,8 @@
 # placar.py: os pontos dos jogadores de um torneio de jogos de tabuleiro.
 
-jogadores = ["Rita", "Tiago", "Inês"]
-pontos = [7, 5, 10]
+jogadores = ["Rita", "Tiago", "Inês", "Duarte"]
+pontos = [7, 5, 10, 4]
 
 # Escreve cada jogador com os pontos que tem.
 for i in range(len(jogadores)):
-    print(jogadores[i] + ":", pontos[i], "pontos")
+    print(jogadores[i], "tem", pontos[i], "pontos")
```

**a)** Quantas linhas foram apagadas, e quantas foram acrescentadas?

**b)** Depois deste commit, o que escreve o programa quando corre? Escreve as linhas todas.

Rever: [O git diff --cached mostra o que vai entrar no commit](../01-versoes-e-ambiente.md#o-git-diff---cached-mostra-o-que-vai-entrar-no-commit).

## Desafios

1. Na pasta `filmes`, guarda num commit um ficheiro `notas.txt`, com uma frase. Só depois o acrescentas ao `.gitignore`, noutro commit. Agora muda a frase do `notas.txt` e corre o `git status`. No `respostas.md`, diz o que o Git mostra, e porque é que continua a seguir o `notas.txt`, apesar do `.gitignore`.
2. Um colega diz que, no exercício 7, a Inês e a regra do desempate deviam estar num só commit, "porque se mudaram ao mesmo tempo". Responde-lhe no `respostas.md`, e dá um exemplo de duas mudanças, no placar, que juntarias num só commit.

## Critérios de conclusão

- O `respostas.md` tem as respostas aos exercícios 1, 3 a 5 e 8, com o número do exercício e a letra da alínea.
- A pasta `filmes` é um repositório com dois commits, ou quatro com o desafio 1, e o `rascunho.txt` está na pasta e em nenhum deles.
- A pasta `placar` é um repositório com quatro commits, pela ordem pedida, e o `git status` diz `nothing to commit, working tree clean`.
- O `respostas.md` tem a resposta do `git log --oneline` das pastas `filmes`, no exercício 2, e `placar`, no 7.
- Nenhum commit tem o teu email verdadeiro.

![Rodapé](../../imagens/rodape.png)
