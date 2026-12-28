![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Histórico e documentação

Praticas a leitura do histórico, o README, as duas formas do `git diff`, o `--amend` e as tags. Os exercícios 1 a 9 são obrigatórios. Trabalha numa pasta `ficha-git-02`, em Documentos, com as respostas num ficheiro `respostas.md`, cada uma com o número e, quando a há, a letra. As respostas do Git ficam dentro de um bloco de código, para não perderem a forma. Para rever: o [guia do tema](../02-historico-e-documentacao.md) e o [laboratório](../laboratorios/02-historico-e-documentacao-laboratorio.md).

## Os dois projetos

A `filmes` é a pasta que puseste no Git na ficha do tema 01, dentro da `ficha-git-01`. Abre-a numa janela do VS Code só dela, e deixa o `respostas.md` na outra. Se não a tens, faz primeiro os exercícios 2 e 6 [dessa ficha](01-versoes-e-ambiente-exercicios.md). Antes de começares, o `git status` dela tem de dizer `nothing to commit, working tree clean`. Se ainda tem mudanças dos desafios, guarda-as primeiro num commit.

O quiz de capitais é um programa pequeno, `quiz.py`, que faz perguntas sobre as capitais de alguns países e, no fim, diz quantas respostas acertaste. Esta é a primeira versão:

```python
# quiz.py: um quiz de capitais, que conta as respostas certas.

perguntas = ["Qual é a capital de Espanha?", "Qual é a capital de França?"]
respostas = ["Madrid", "Paris"]

certas = 0
for i in range(len(perguntas)):
    resposta = input(perguntas[i] + " ")
    if resposta == respostas[i]:
        certas = certas + 1

print("Acertaste", certas, "de", len(perguntas))
```

## Exercício 1: Ler um git log

A Rita e o Tiago fizeram o quiz juntos, no mesmo repositório. Este é o `git log` do repositório:

```text
commit 19b03a445e594d7a3cb53decf625dbe52fec7933 (HEAD -> main)
Author: Tiago Exemplo <tiago.exemplo@example.com>
Date:   Fri Dec 4 11:20:00 2026 +0000

    Muda a mensagem do fim do quiz

commit c6e32af5734360494d20a65b0bcb1db2f3004bc6
Author: Rita Exemplo <rita.exemplo@example.com>
Date:   Thu Dec 3 10:05:00 2026 +0000

    Acrescenta o README do quiz

commit 4349b646fb328f6fe63e318978177f0c292dadbe
Author: Tiago Exemplo <tiago.exemplo@example.com>
Date:   Wed Dec 2 16:40:00 2026 +0000

    Acrescenta a pergunta sobre Itália

commit fe643e5a460ebefffa17317f266288edf59ee4e9
Author: Rita Exemplo <rita.exemplo@example.com>
Date:   Tue Dec 1 09:15:00 2026 +0000

    Guarda a primeira versão do quiz
```

**a)** Quem acrescentou a pergunta sobre Itália, e em que dia?

**b)** Qual é o código curto do commit mais antigo, o que aparece no `git log --oneline`?

**c)** Qual foi o último commit da Rita, e quantos commits se fizeram depois dele?

Rever: [O git log mostra quem, quando e porquê](../02-historico-e-documentacao.md#o-git-log-mostra-quem-quando-e-porquê).

## Exercício 2: Ler um git show

Noutra cópia do quiz, já com três perguntas, a Rita fez este commit. O `git show` responde isto:

```text
commit f759fbd7f37d116f8ebeb7e84c62dfd10f20e4ad (HEAD -> main)
Author: Rita Exemplo <rita.exemplo@example.com>
Date:   Sat Dec 5 09:30:00 2026 +0000

    Acrescenta a pergunta sobre Portugal

diff --git a/quiz.py b/quiz.py
index fa48b59..aeacbd7 100644
--- a/quiz.py
+++ b/quiz.py
@@ -1,7 +1,7 @@
 # quiz.py: um quiz de capitais, que conta as respostas certas.
 
-perguntas = ["Qual é a capital de Espanha?", "Qual é a capital de França?", "Qual é a capital de Itália?"]
-respostas = ["Madrid", "Paris", "Roma"]
+perguntas = ["Qual é a capital de Espanha?", "Qual é a capital de França?", "Qual é a capital de Itália?", "Qual é a capital de Portugal?"]
+respostas = ["Madrid", "Paris", "Roma", "Lisboa"]
 
 certas = 0
 for i in range(len(perguntas)):
@@ -9,4 +9,4 @@ for i in range(len(perguntas)):
     if resposta == respostas[i]:
         certas = certas + 1
 
-print("Acertaste", certas, "de", len(perguntas))
+print("Fim do quiz! Acertaste", certas, "de", len(perguntas))
```

**a)** Diz por palavras tuas as duas coisas que este commit mudou no programa.

**b)** A mensagem do commit diz tudo o que ele faz? Escreve como devia ter ficado o histórico, com a mensagem de cada commit.

Rever: [O git show mostra o que um commit mudou](../02-historico-e-documentacao.md#o-git-show-mostra-o-que-um-commit-mudou).

## Exercício 3: O README dos filmes

Escreve o README da pasta `filmes`. Leva um título, uma frase que diz o que a pasta tem e uma tabela com os ficheiros que estão no Git. Vê na pré-visualização do VS Code se a tabela aparece formatada, e guarda o README num commit.

Rever: [O README diz o que é o projeto e como se usa](../02-historico-e-documentacao.md#o-readme-diz-o-que-é-o-projeto-e-como-se-usa).

## Exercício 4: Duas alterações, dois commits

Na `filmes`, acrescenta um filme ao `filmes.md` e prepara-o. A seguir, muda a frase do `README.md` e guarda o ficheiro, sem o preparares.

Um comando mostra só a mudança do README, e outro só a do filme. Cola no `respostas.md` as duas respostas, cada uma com o comando por cima. Depois guarda cada alteração no seu commit.

Rever: [O git diff mostra o que ainda não preparaste](../02-historico-e-documentacao.md#o-git-diff-mostra-o-que-ainda-não-preparaste).

## Exercício 5: O mesmo ficheiro nas duas zonas

O repositório do quiz tem outra vez a primeira versão, com duas perguntas. Acabou de receber um commit, e o `git status` diz `nothing to commit, working tree clean`. A seguir, fazes isto, por esta ordem, sempre no `quiz.py`:

1. a última linha passa a `print("Acertaste", certas, "de", len(perguntas), "perguntas.")`, e guardas;
2. escreves `git add quiz.py`;
3. acrescentas às duas listas a pergunta sobre Itália, com a resposta "Roma", e guardas.

**a)** Diz por palavras tuas o que mostra o `git diff` e o que mostra o `git diff --cached`.

**b)** A seguir, fazes `git commit -m "Muda a mensagem do fim do quiz"`. O que fica de fora do commit? Que comando o mostra?

Rever: [O git diff e o git diff --cached comparam zonas diferentes](../02-historico-e-documentacao.md#o-git-diff-e-o-git-diff---cached-comparam-zonas-diferentes).

## Exercício 6: O engano na mensagem

Na `filmes`, acrescenta outro filme à lista e guarda-o num commit com a mensagem `Acresenta um filme`, com esse erro. Agora corrige a mensagem. Podes fazê-lo aqui porque nenhum commit da `filmes` saiu deste computador. No fim, o histórico tem só um commit a mais do que antes do exercício.

Rever: [O git commit --amend substitui o último commit](../02-historico-e-documentacao.md#o-git-commit---amend-substitui-o-último-commit).

## Exercício 7: Commit novo ou --amend

Estás na cópia de treino do quiz, e nenhum commit saiu deste computador. Para cada situação, escreve o comando, ou os comandos, que a resolvem, e diz porquê.

**a)** O último commit tem a mensagem "Acrescneta a pergunta sobre Itália".

**b)** No último commit, "Acrescenta a pergunta sobre Itália", entrou o `quiz.py` com a pergunta nova. O `README.md`, onde mudaste "duas perguntas" para "três perguntas", ficou de fora, por engano.

**c)** Reparas que o penúltimo commit escreveu "Pariz" em vez de "Paris" nas respostas.

Rever: [O git commit --amend substitui o último commit](../02-historico-e-documentacao.md#o-git-commit---amend-substitui-o-último-commit).

## Exercício 8: A primeira versão da lista

Marca o último commit da `filmes` com uma tag anotada, `v1.0`, e uma mensagem que diga o que esta versão tem. Cola no `respostas.md` a resposta do `git log --oneline`.

Rever: [Uma tag dá nome a uma versão](../02-historico-e-documentacao.md#uma-tag-dá-nome-a-uma-versão).

## Exercício 9: Um README e uma tag

Dentro da pasta da ficha, cria a pasta `quiz`, com o `quiz.py` da primeira versão, copiado do início da ficha tal como está. Põe a pasta no Git, com uma identidade inventada e o mesmo `.gitignore` do laboratório do tema 01. Faz o `git init` com a pasta `quiz` aberta no VS Code.

Antes de escreveres o README, corre o quiz duas vezes: na primeira, responde `Madrid` e `Paris`; na segunda, `madrid` e `Paris`.

O histórico tem de contar esta história:

1. entram o `.gitignore` e o programa;
2. entra o `README.md` do quiz, escrito por ti. Diz o que é o programa, como se corre, como se escreve uma resposta e o que tem cada ficheiro;
3. a versão fica marcada com uma tag anotada, com o nome e a mensagem que escolheres.

No fim, o `git status` da `quiz` tem de dizer `nothing to commit, working tree clean`. Cola no `respostas.md` a resposta do `git log --oneline`, com a tag, e explica numa frase porque escolheste esse nome para a tag.

Rever: [O README diz o que é o projeto e como se usa](../02-historico-e-documentacao.md#o-readme-diz-o-que-é-o-projeto-e-como-se-usa) e [Uma tag dá nome a uma versão](../02-historico-e-documentacao.md#uma-tag-dá-nome-a-uma-versão).

<details>
<summary>Pista</summary>

Compara o que o quiz escreveu nas duas vezes que o correste. Quem joga pela primeira vez não sabe porque é que perdeu um ponto, e o README pode dizer-lho.

</details>

## Desafios

1. No quiz do exercício 9, acrescenta a pergunta sobre Portugal, com a resposta "Lisboa", e atualiza o README, se for preciso. Faz o commit e marca a versão com outra tag. Explica no `respostas.md` o nome que lhe deste, comparado com o da tag do exercício 9.
2. Faz este desafio na `treino-git`, a cópia de treino do laboratório, e nunca na `filmes`. Cria uma tag anotada `v1.0` no último commit e corrige a mensagem desse commit com o `--amend`. Antes de o fazeres, escreve no `respostas.md` onde achas que a tag vai ficar. Depois, vê com o `git log --oneline`, o `git tag` e o `git show v1.0`, e explica o que aconteceu.

## Critérios de conclusão

- O `respostas.md` responde aos exercícios 1, 2, 4, 5 e 7, e aos desafios que fizeres.
- A pasta `filmes` tem o README, quatro commits novos e a tag `v1.0` no último. O `git status` dela não mostra alterações.
- A pasta `quiz` é um repositório com dois commits, o programa e o README, e uma tag anotada no último. Com o desafio 1, tem mais um commit e mais uma tag.
- O `git status` da `quiz` também não mostra alterações.
- O `README.md` do quiz diz o que é o programa, como se corre, como se escreve uma resposta e o que tem cada ficheiro.
- O `respostas.md` tem o `git log --oneline` da `filmes` e o da `quiz`, e a razão do nome da tag do quiz.

![Rodapé](../../imagens/rodape.png)
