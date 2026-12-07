![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Histórico e documentação

Praticas a leitura do histórico, as duas formas do `git diff`, o README, o `--amend` e as tags. Os exercícios 1 a 5 são obrigatórios. Cria uma pasta `ficha-git-02` na pasta Documentos, com um ficheiro `respostas.md` para as respostas escritas. Em cada resposta, escreve o número do exercício e a letra da alínea. Para rever: o [guia do tema](../02-historico-e-documentacao.md) e o [laboratório](../laboratorios/02-historico-e-documentacao-laboratorio.md).

## O cenário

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

## Exercício 2: O mesmo ficheiro nas duas zonas

O repositório do quiz acabou de receber um commit, e o `git status` diz `nothing to commit, working tree clean`. A seguir, fazes isto, por esta ordem, sempre no `quiz.py`:

1. a última linha passa a `print("Acertaste", certas, "de", len(perguntas), "perguntas.")`, e guardas;
2. escreves `git add quiz.py`;
3. acrescentas às duas listas a pergunta sobre Itália, com a resposta "Roma", e guardas.

**a)** Diz por palavras tuas o que mostra o `git diff` e o que mostra o `git diff --cached`.

**b)** A seguir, fazes `git commit -m "Muda a mensagem do fim do quiz"`. O que fica de fora do commit, e que comando to mostra?

Rever: [O git diff e o git diff --cached comparam zonas diferentes](../02-historico-e-documentacao.md#o-git-diff-e-o-git-diff---cached-comparam-zonas-diferentes).

## Exercício 3: Ler um git show

Noutra cópia do quiz, já com três perguntas, a Rita fez este commit. O `git show` responde isto:

```text
commit f759fbd7f37d116f8ebeb7e84c62dfd10f20e4ad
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

## Exercício 4: Commit novo ou --amend

Estás na cópia de treino do quiz, e nenhum commit saiu deste computador. Para cada situação, escreve o comando, ou os comandos, que a resolvem, e diz porquê.

**a)** O último commit tem a mensagem "Acrescneta a pergunta sobre Itália".

**b)** No último commit, "Acrescenta a pergunta sobre Itália", entrou o `quiz.py` com a pergunta nova. O `README.md`, onde mudaste "duas perguntas" para "três perguntas", ficou de fora, por engano.

**c)** Reparas que o penúltimo commit escreveu "Pariz" em vez de "Paris" nas respostas.

Rever: [O git commit --amend substitui o último commit](../02-historico-e-documentacao.md#o-git-commit---amend-substitui-o-último-commit).

## Exercício 5: Um README e uma tag

Dentro da pasta da ficha, cria a pasta `quiz`, com o `quiz.py` da primeira versão, copiado do cenário tal como está. Põe a pasta no Git, com uma identidade inventada e o mesmo `.gitignore` do laboratório do tema 01. Faz o `git init` com a pasta `quiz` aberta no VS Code.

Antes de escreveres o README, corre o quiz duas vezes: na primeira, responde `Madrid` e `Paris`; na segunda, `madrid` e `Paris`.

O histórico tem de contar esta história:

1. entram o `.gitignore` e o programa;
2. entra o `README.md` do quiz, escrito por ti. Diz o que é o programa, como se corre, como se escreve uma resposta e o que tem cada ficheiro;
3. a versão fica marcada com uma tag anotada, com o nome e a mensagem que escolheres.

No fim, não pode ficar nada por guardar na pasta `quiz`. Cola no `respostas.md` a resposta do `git log --oneline`, com a tag, e explica numa frase porque escolheste esse nome para a tag.

Rever: [O README diz o que é o projeto e como se usa](../02-historico-e-documentacao.md#o-readme-diz-o-que-é-o-projeto-e-como-se-usa) e [Uma tag dá nome a uma versão](../02-historico-e-documentacao.md#uma-tag-dá-nome-a-uma-versão).

<details>
<summary>Pista</summary>

Compara o que o quiz escreveu nas duas vezes que o correste. Quem joga pela primeira vez não sabe porque é que perdeu um ponto, e o README pode dizer-lho.

</details>

## Desafios

1. No quiz do exercício 5, acrescenta a pergunta sobre Portugal, com a resposta "Lisboa", e atualiza o README, se for preciso. Faz o commit e marca a versão com outra tag. Explica no `respostas.md` o nome que lhe deste, comparado com o da tag do exercício 5.
2. Num repositório de treino, a tag `v1.0` está no último commit, e fazes um `git commit --amend` a esse commit. Antes de experimentares, escreve no `respostas.md` onde achas que a tag fica. Depois experimenta, vê com o `git log --oneline` e explica o que aconteceu.

## Critérios de conclusão

- O `respostas.md` responde aos exercícios 1 a 4, cada resposta com o número e a letra.
- A pasta `quiz` é um repositório com dois commits, o programa e o README, e uma tag anotada no último.
- Na pasta `quiz`, o `git status` não mostra nada por guardar.
- O `README.md` do quiz diz o que é o programa, como se corre, como se escreve uma resposta e o que tem cada ficheiro.
- O `respostas.md` tem a resposta do `git log --oneline` da pasta `quiz` e a razão do nome da tag.

![Rodapé](../../imagens/rodape.png)
