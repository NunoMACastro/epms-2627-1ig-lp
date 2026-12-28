![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Dados e interação

Praticas as variáveis, as contas, a leitura do teclado com a conversão, os textos juntos com `+` e o dinheiro em cêntimos. Os exercícios 1 a 7 são obrigatórios. Trabalha na pasta `lp-python`, e escreve as respostas dos exercícios 1 e 6 num ficheiro `respostas-02.md`, com o número do exercício. Cada programa começa por um comentário que diz o que faz, e as regras fixas, como os 60 minutos de uma hora, ficam em constantes. Antes de correres, calcula à mão o resultado de cada caso. Para rever: o [guia do tema](../02-dados-e-interacao.md) e o [laboratório](../laboratorios/02-dados-e-interacao-laboratorio.md).

## Exercício 1: Prever na consola

Prevê o resultado de cada linha, como a consola do Python o mostraria, e confirma-o na consola. Para cada linha em que te enganaste, explica numa frase o que o Python fez.

```text
>>> 20 // 6
>>> 20 % 6
>>> 20 / 4
>>> 9 % 3
>>> 7 // 2 * 2
>>> abs(3 - 10)
>>> type(20 / 4)
```

Rever: [Os tipos dos valores e as contas](../02-dados-e-interacao.md#os-tipos-dos-valores-e-as-contas) e [Funções predefinidas](../02-dados-e-interacao.md#funções-predefinidas).

<details>
<summary>Pista</summary>

Em cada linha, pergunta-te primeiro se a conta dá um `int` ou um `float`.

</details>

## Exercício 2: A descarga do jogo

Queres descarregar um jogo que ocupa 60 gigabytes. Escreve o programa `descarga.py`, que pergunta quantos gigabytes a tua internet descarrega por hora e escreve quantas horas demora. Com 8, escreve:

```text
Gigabytes por hora? 8
Demora 7.5 horas
```

Com 20, escreve `Demora 3.0 horas`. Com 48, escreve `Demora 1.25 horas`.

Rever: [Converter um texto num número](../02-dados-e-interacao.md#converter-um-texto-num-número) e [As contas: os operadores](../02-dados-e-interacao.md#as-contas-os-operadores).

## Exercício 3: O tempo de jogo

O jogo regista em minutos o tempo de cada sessão. Escreve o programa `tempo.py`, que pergunta os minutos de duas sessões seguidas e escreve o tempo das duas juntas em horas e minutos. Com 70 e 65 minutos, escreve:

```text
Minutos da primeira sessão? 70
Minutos da segunda sessão? 65
Jogaste 2 horas e 15 minutos
```

O programa escreve sempre "horas", mesmo quando é só uma. Experimenta-o também com 30 e 29, com 30 e 30, e com 0 e 0 minutos.

Rever: [A divisão inteira e o resto](../02-dados-e-interacao.md#a-divisão-inteira-e-o-resto).

<details>
<summary>Pista</summary>

Começa pelas contas que farias à mão no caso de 70 e 65 minutos. Repara que contas fizeste, e por que ordem.

</details>

## Exercício 4: O cacifo ao lado

Os cacifos da escola têm uma letra e um número, como `B12`, e o cacifo ao lado tem o número a seguir. Escreve o programa `cacifo.py`, que pergunta a letra e o número do teu cacifo e diz qual é o do lado. O código do cacifo e o ponto final ficam juntos, sem espaços:

```text
Letra do teu cacifo? B
Número do teu cacifo? 12
O cacifo ao lado é o B13.
```

Com a letra C e o número 9, escreve `O cacifo ao lado é o C10.`.

Rever: [Juntar textos](../02-dados-e-interacao.md#juntar-textos).

## Exercício 5: A nota do filme

Dois amigos viram o mesmo filme, e cada um deu-lhe uma nota de 0 a 10, que pode ter parte decimal. Escreve o programa `filme.py`, que pergunta as duas notas e escreve a média, com `/10` logo a seguir ao número:

```text
Nota do primeiro amigo? 7.5
Nota do segundo amigo? 9
Média: 8.25/10
```

Com 6 e 8, escreve `Média: 7.0/10`. Com 10 e 0, escreve `Média: 5.0/10`.

Rever: [Converter um texto num número](../02-dados-e-interacao.md#converter-um-texto-num-número) e [A ordem das contas é a da matemática](../02-dados-e-interacao.md#a-ordem-das-contas-é-a-da-matemática).

## Exercício 6: Que erro é este?

Três colegas escreveram programas que leem um valor do teclado, e nenhum dá o resultado esperado. Para cada um, diz que tipo de erro é: de sintaxe, de execução ou de lógica. Diz também qual é a causa e como se corrige, no programa ou no que se escreve no teclado.

Programa A. Devia dizer a altura do salto do jogador em centímetros. A pessoa escreveu `2.5`.

```python
# salto.py: converte a altura de um salto de metros para centímetros.
CENTIMETROS_POR_METRO = 100
metros = int(input("Altura do salto, em metros? "))
print("Saltaste", metros * CENTIMETROS_POR_METRO, "centímetros")
```

```text
Altura do salto, em metros? 2.5
Traceback (most recent call last):
  File "C:\Users\aluno\Documents\lp-python\salto.py", line 3, in <module>
    metros = int(input("Altura do salto, em metros? "))
ValueError: invalid literal for int() with base 10: '2.5'
```

Programa B. Devia dizer o peso da mochila do jogador em gramas. A pessoa escreveu `2,5`.

```python
# mochila.py: converte o peso da mochila de quilos para gramas.
GRAMAS_POR_QUILO = 1000
quilos = float(input("Peso da mochila, em quilos? "))
print("A mochila pesa", quilos * GRAMAS_POR_QUILO, "gramas")
```

```text
Peso da mochila, em quilos? 2,5
Traceback (most recent call last):
  File "C:\Users\aluno\Documents\lp-python\mochila.py", line 3, in <module>
    quilos = float(input("Peso da mochila, em quilos? "))
ValueError: could not convert string to float: '2,5'
```

Programa C. Devia dizer quantas equipas de 4 jogadores se formam. A pessoa escreveu `18`, e o resultado esperado era 4 equipas.

```python
# equipas.py: forma equipas de 4 jogadores para um torneio.
JOGADORES_POR_EQUIPA = 4
jogadores = int(input("Quantos jogadores? "))
equipas = jogadores % JOGADORES_POR_EQUIPA
print("Equipas:", equipas)
```

```text
Quantos jogadores? 18
Equipas: 2
```

Rever: [Quando o texto não é um número](../02-dados-e-interacao.md#quando-o-texto-não-é-um-número), [A divisão inteira e o resto](../02-dados-e-interacao.md#a-divisão-inteira-e-o-resto) e [Os três tipos de erro](../01-do-algoritmo-ao-programa.md#os-três-tipos-de-erro).

<details>
<summary>Pista</summary>

Lê a última linha de cada mensagem e traduz as palavras. No programa C, que não tem mensagem, compara o resultado com o esperado e procura a conta que o produziu.

</details>

## Exercício 7: A conta do jogo

Alguns amigos querem comprar juntos um jogo que custa 20 € e dividir a conta em partes iguais. Escreve o programa `conta.py`, que pergunta quantos amigos pagam, escreve quanto paga cada um, em euros e cêntimos, e diz quantos cêntimos ficam por dividir. Com 3 amigos, escreve:

```text
Quantos amigos pagam? 3
Cada um paga 6 euros e 66 cêntimos
Ficam por dividir 2 cêntimos
```

O dinheiro guarda-se em cêntimos, num `int`. Experimenta-o também com 1 e com 7 amigos.

Rever: [O dinheiro guarda-se em cêntimos](../02-dados-e-interacao.md#o-dinheiro-guarda-se-em-cêntimos).

<details>
<summary>Pista</summary>

Quantas divisões há neste problema, e por que ordem se fazem?

</details>

## Desafios

### Desafio 1: A média das estrelas

Numa loja de aplicações, cada pessoa dá a uma app de 1 a 5 estrelas. A loja mostra a média das estrelas que duas pessoas deram, arredondada ao inteiro mais próximo como na escola, com as meias para cima.

Escreve o programa `estrelas.py`, que pergunta as estrelas das duas pessoas e escreve a média arredondada com `round`. Com 3 e 4, escreve:

```text
Estrelas da primeira pessoa? 3
Estrelas da segunda pessoa? 4
Média: 4 estrelas
```

Experimenta-o também com 4 e 5, com 3 e 5, e com 1 e 2.

Se algum caso não der o arredondamento da escola, explica porquê num comentário no fim do ficheiro. Depois muda o programa para dar o resultado certo nos quatro casos.

Rever: [O `round` dá o inteiro mais próximo](../02-dados-e-interacao.md#o-round-dá-o-inteiro-mais-próximo) e [A ordem das contas é a da matemática](../02-dados-e-interacao.md#a-ordem-das-contas-é-a-da-matemática).

<details>
<summary>Pista</summary>

Compara a média do caso que falhou com a dos casos que passaram. O que tem ela de diferente?

</details>

### Desafio 2: O tempo do evento

Um jogo mostra quanto falta para o fim de um evento em horas, minutos e segundos, mas guarda esse tempo só em segundos. Escreve o programa `cronometro.py`, que pergunta o tempo em segundos e o escreve nas três unidades. Com 3725 segundos, escreve `1 horas, 2 minutos e 5 segundos`. Testa-o com pelo menos quatro casos escolhidos por ti. Num comentário no fim do ficheiro, escreve a tabela de entradas e saídas desses casos, com a razão de cada um.

### Desafio 3: O `round` com casas decimais

O `round` aceita um segundo argumento, separado do primeiro por uma vírgula. Na consola, experimenta `round(3.14159, 2)`, `round(3.14159, 1)` e `round(2.71828, 3)`. Descobre o que faz o segundo argumento e explica-o, com um exemplo. Depois responde: o dinheiro guarda-se em cêntimos, num `int`; porque é que não se usa o `round` com duas casas para as contas do dinheiro? Escreve as duas respostas no `respostas-02.md`.

## Critérios de conclusão

- O `descarga.py` escreve as horas certas nos três casos do enunciado.
- O `tempo.py` dá o resultado certo nos quatro casos do enunciado.
- O `cacifo.py` escreve o código do cacifo do lado nos dois casos, sem espaços a mais.
- O `filme.py` dá a média certa nos três casos, com `/10` logo a seguir ao número.
- O `conta.py` usa só cêntimos nas contas e dá o resultado certo nos três casos.
- O `respostas-02.md` tem uma frase para cada linha do exercício 1 em que te enganaste.
- Tem também, para cada programa do exercício 6, o tipo de erro, a causa e a correção.

![Rodapé](../../imagens/rodape.png)
