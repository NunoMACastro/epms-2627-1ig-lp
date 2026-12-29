![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Ciclo while

Praticas o `while`: as voltas de um ciclo, a validação repetida, a sentinela, o contador, o acumulador e a média. Os exercícios 1 a 10 são obrigatórios. Guarda os ficheiros na tua pasta `lp-python`, e escreve as respostas que se pedem em comentários, nos próprios ficheiros. Para rever: o [guia do tema](../04-ciclo-while.md) e o [laboratório](../laboratorios/04-ciclo-while-laboratorio.md).

## Exercício 1: As partilhas de um vídeo

As partilhas de um vídeo duplicam a cada hora. Este programa conta as horas até passarem de 50:

```python
# partilhas.py: conta as horas até as partilhas de um vídeo passarem de 50.
LIMITE = 50

partilhas = 3
horas = 0
while partilhas <= LIMITE:
    partilhas = partilhas * 2
    horas += 1
print("Horas:", horas)
print("Partilhas:", partilhas)
```

O objetivo é a tabela de iterações deste ciclo, prevista por ti e confirmada pelo computador. Copia o programa para o ficheiro `partilhas.py`. Completa a tabela num comentário no fim do ficheiro, até ao teste que dá `False`, e diz o que o programa escreve. Confirma-a com linhas de observação, e tira-as quando a tabela observada for igual à tua.

| Teste | `partilhas` | `horas` | Condição |
| --- | ---: | ---: | --- |
| 1.º | 3 | 0 | `3 <= 50` dá `True` |
| 2.º | 6 | 1 | |

Por fim, corre o programa com 60 partilhas no início, e depois volta a pôr 3. Num segundo comentário, diz quantas voltas deu o ciclo com 60 e o que apareceu no ecrã.

Rever: [Repetir com `while`](../04-ciclo-while.md#repetir-com-while) e [Ver as voltas com linhas de observação](../04-ciclo-while.md#ver-as-voltas-com-linhas-de-observação).

<details>
<summary>Pista</summary>

Preenche primeiro a coluna `partilhas`, a duplicar de linha para linha, e só depois a condição de cada linha. A tabela acaba na primeira condição que dá `False`.

</details>

## Exercício 2: O carrossel

Um carrossel dá 5 voltas em cada viagem. Escreve o programa `carrossel.py`, que escreve uma linha por volta e, no fim, diz que o carrossel parou:

```text
Volta 1
Volta 2
Volta 3
Volta 4
Volta 5
O carrossel parou.
```

O número de voltas fica numa constante. Experimenta-o também com 1 volta, e com 0 voltas, em que só aparece a última linha.

Rever: [As três peças de um ciclo](../04-ciclo-while.md#as-três-peças-de-um-ciclo).

## Exercício 3: A palavra mágica

Uma arca só abre com a palavra mágica, `abracadabra`. Escreve o programa `arca.py`, que pergunta a palavra e volta a perguntar enquanto ela não estiver certa:

```text
Palavra mágica? abre-te
Não é essa. Palavra mágica? abracadabra
A arca abriu.
```

Experimenta-o também com a palavra certa à primeira.

Rever: [A validação repetida pede o valor outra vez](../04-ciclo-while.md#a-validação-repetida-pede-o-valor-outra-vez).

## Exercício 4: O tipo do inicial

Num jogo de Pokémon, começas com um Pokémon, o inicial, que pode ser do tipo fogo, água ou planta. O tipo escolhe-se com uma letra maiúscula: `F`, `A` ou `P`. Escreve o programa `tipo_inicial.py`, que pergunta o tipo. Enquanto a resposta não for uma das três letras, escreve `Tipo desconhecido. Escreve F, A ou P:` e pergunta outra vez. No fim, escreve o tipo escolhido. Com `x` e depois `A`, o ecrã fica assim:

```text
Tipo do inicial (F, A ou P)? x
Tipo desconhecido. Escreve F, A ou P: A
Tipo escolhido: A
```

Experimenta-o também com `P` à primeira, e com `Z`, `fogo`, `f` e `F`, por esta ordem.

Rever: [A validação repetida pede o valor outra vez](../04-ciclo-while.md#a-validação-repetida-pede-o-valor-outra-vez) e [Juntar condições com `and`, `or` e `not`](../03-selecao.md#juntar-condições-com-and-or-e-not).

<details>
<summary>Pista</summary>

Escreve primeiro a condição de uma resposta válida, como no `guardar.py` do tema 03. A do `while` é a contrária.

</details>

## Exercício 5: A paragem do autocarro

O autocarro da escola tem 8 paragens, numeradas de 1 a 8. Escreve o programa `paragens.py`, que pergunta em que paragem queres sair, e volta a perguntar enquanto ela não existir. Depois, escreve cada paragem por onde o autocarro passa, até à tua:

```text
Em que paragem queres sair (1 a 8)? 12
Essa paragem não existe. Escreve de 1 a 8: 3
Paragem 1
Paragem 2
Paragem 3
Sais aqui.
```

Experimenta-o também com 8, com 1, e com 0, -2 e 2, por esta ordem.

Rever: [A validação repetida pede o valor outra vez](../04-ciclo-while.md#a-validação-repetida-pede-o-valor-outra-vez) e [As três peças de um ciclo](../04-ciclo-while.md#as-três-peças-de-um-ciclo).

<details>
<summary>Pista</summary>

Faz primeiro só a pergunta, e confirma que o programa recusa o 0 e o 12. As paragens escrevem-se depois, e a última já não é sempre a mesma.

</details>

## Exercício 6: As partidas de um dia

Num dia de férias, escreves quantos minutos durou cada partida que jogaste, e 0 quando paras de jogar. Escreve o programa `partidas_do_dia.py`, que mostra cada partida numa frase:

```text
Minutos da partida (0 para terminar)? 12
Jogaste 12 minutos.
Minutos da partida (0 para terminar)? 30
Jogaste 30 minutos.
Minutos da partida (0 para terminar)? 0
Acabou o dia de jogos.
```

Experimenta-o também com o 0 logo à primeira.

Rever: [Ler até à sentinela](../04-ciclo-while.md#ler-até-à-sentinela).

## Exercício 7: Os minutos de jogo

Acrescenta ao `partidas_do_dia.py` o total de minutos que jogaste, numa última linha. Com 12, 30 e 0, a última linha é `Minutos: 42`. Com o 0 logo à primeira, é `Minutos: 0`.

Rever: [O contador e o acumulador](../04-ciclo-while.md#o-contador-e-o-acumulador).

## Exercício 8: A sala de espera

Num jogo online, os jogadores esperam numa sala, e uma partida só começa com pelo menos 4 jogadores. Escreve o programa `sala_de_espera.py`, que lê o nome de cada jogador que entra, até se escrever `fim`. No fim, escreve quantos jogadores entraram. Com pelo menos 4, escreve `A partida pode começar.`; com menos, escreve quantos faltam, como `Jogadores em falta: 3`. Com cinco jogadores, o ecrã fica assim:

```text
Nome do jogador (fim para terminar)? Ana
Nome do jogador (fim para terminar)? Rui
Nome do jogador (fim para terminar)? Eva
Nome do jogador (fim para terminar)? Tó
Nome do jogador (fim para terminar)? Zé
Nome do jogador (fim para terminar)? fim
Jogadores na sala: 5
A partida pode começar.
```

Experimenta-o também com Ana, Rui, Eva, Tó e `fim`; com Ana e `fim`; e com `fim` logo à primeira. O número mínimo de jogadores fica numa constante.

Rever: [Ler até à sentinela](../04-ciclo-while.md#ler-até-à-sentinela) e [O contador e o acumulador](../04-ciclo-while.md#o-contador-e-o-acumulador).

<details>
<summary>Pista</summary>

Se o programa parar com `ValueError`, lê na última linha o que o `int` recebeu.

</details>

## Exercício 9: Subir de nível

Para subir ao nível seguinte, o teu Pokémon precisa de 100 pontos de experiência, que ganha em combates. Cada combate dá pelo menos 1 ponto. Escreve o programa `experiencia.py`, que pergunta os pontos de cada combate e os soma, até a soma chegar aos 100. No fim, escreve `Subiu de nível.`, quantos combates fez e com quantos pontos ficou. Com 40, 35 e 30, o ecrã fica assim:

```text
Pontos deste combate? 40
Pontos deste combate? 35
Pontos deste combate? 30
Subiu de nível.
Combates feitos: 3
Experiência: 105
```

Experimenta-o também com 100 à primeira, com 60 e 40, e com 99 e 1.

Rever: [As três peças de um ciclo](../04-ciclo-while.md#as-três-peças-de-um-ciclo) e [O contador e o acumulador](../04-ciclo-while.md#o-contador-e-o-acumulador).

<details>
<summary>Pista</summary>

Aqui não há sentinela: ninguém escreve um valor para acabar. Pensa nas três peças. Que variável decide se há mais um combate, com que valor começa e onde muda?

</details>

## Exercício 10: A visita ao jardim zoológico

No jardim zoológico, quem tem menos de 12 anos conta como criança. Escreve o programa `zoo.py`, que lê a idade de cada pessoa de um grupo, até se escrever -1. No fim, escreve quantas pessoas entraram, quantas são crianças e a média das idades:

```text
Idade (-1 para terminar)? 45
Idade (-1 para terminar)? 11
Idade (-1 para terminar)? 12
Idade (-1 para terminar)? 9
Idade (-1 para terminar)? -1
Pessoas: 4
Crianças: 2
Média das idades: 19.25
```

Com o -1 logo à primeira, escreve `Pessoas: 0`, `Crianças: 0` e `Não entrou ninguém.`. Experimenta-o também com um bebé de 0 anos e uma pessoa de 40, que dão 1 criança e a média `20.0`.

Rever: [Contar só algumas voltas](../04-ciclo-while.md#contar-só-algumas-voltas) e [A média, só quando há valores](../04-ciclo-while.md#a-média-só-quando-há-valores).

<details>
<summary>Pista</summary>

Que linhas correm para todas as pessoas, e qual corre só para as crianças?

</details>

## Desafios

### Desafio 1: O PIN do telemóvel

Um telemóvel desbloqueia com o PIN 4729, e quem errar três vezes deixa-o bloqueado. Escreve o programa `pin.py`, que pergunta o PIN até acertares ou até gastares as 3 tentativas. No fim, escreve `Desbloqueado à tentativa 2`, com o número da tentativa certa, ou `Telemóvel bloqueado`. Escolhe os casos de teste, com pelo menos um para cada maneira de o ciclo acabar. Escreve-os num comentário no fim do ficheiro, com o resultado esperado de cada um.

Rever: [Um ciclo com duas maneiras de acabar](../../01-algoritmos/04-repeticao-e-padroes.md#um-ciclo-com-duas-maneiras-de-acabar).

### Desafio 2: A escada de blocos

Escreve o programa `escada.py`, que pergunta quantos degraus tem a escada, de 1 a 10. Enquanto o número estiver fora desse intervalo, volta a perguntar. Depois, desenha a escada com `#`: um bloco no primeiro degrau, e mais um em cada degrau seguinte. Usa um `while` para os degraus e outro, lá dentro, para juntar os blocos de cada degrau. Com 4 degraus, o desenho é este:

```text
#
##
###
####
```

Experimenta-o também com 0, depois 11 e depois 1, e com 10.

Rever: [Um ciclo dentro de outro](../../01-algoritmos/04-repeticao-e-padroes.md#um-ciclo-dentro-de-outro) e [Juntar textos](../02-dados-e-interacao.md#juntar-textos).

### Desafio 3: Os erros da pesca

Num minijogo de pesca, o programa regista os peixes de cada lançamento da cana, até se escrever -1. No fim, mostra os lançamentos, os peixes apanhados, as pescas boas, que têm 3 peixes ou mais, e a média de peixes por lançamento. O programa tem três erros, de propósito.

```python
# pesca.py: o minijogo de pesca, com os peixes de cada lançamento lidos até ao -1.
# Este programa tem três erros, de propósito.
SENTINELA = -1
PESCA_BOA = 3

lancamentos = 0
peixes = 0
apanhados = int(input("Peixes deste lançamento (-1 para terminar)? "))
while apanhados != SENTINELA:
    lancamentos += 1
    peixes =+ apanhados
    if apanhados >= PESCA_BOA:
        pescas_boas += 1
    apanhados = int(input("Peixes deste lançamento (-1 para terminar)? "))
print("Lançamentos:", lancamentos)
print("Peixes apanhados:", peixes)
print("Pescas boas:", pescas_boas)
if lancamentos > 0:
    print("Peixes por lançamento, em média:", peixes // lancamentos)
else:
    print("Sem lançamentos, não há média.")
```

Com 5, 0, 4, 1 e -1, o ecrã devia ser este:

```text
Peixes deste lançamento (-1 para terminar)? 5
Peixes deste lançamento (-1 para terminar)? 0
Peixes deste lançamento (-1 para terminar)? 4
Peixes deste lançamento (-1 para terminar)? 1
Peixes deste lançamento (-1 para terminar)? -1
Lançamentos: 4
Peixes apanhados: 10
Pescas boas: 2
Peixes por lançamento, em média: 2.5
```

Com o -1 logo à primeira, devia escrever `Lançamentos: 0`, `Peixes apanhados: 0`, `Pescas boas: 0` e `Sem lançamentos, não há média.`.

Copia o programa para o ficheiro `pesca.py` e corrige-o, mudando o mínimo possível, até os dois casos darem o ecrã esperado. No fim do ficheiro, escreve só sobre o erro dos peixes apanhados, em três linhas:

```python
# Caso: o que devia aparecer e o que apareceu.
# Causa: porque é que acontece.
# Mudei: a linha, antes e depois.
```

Rever: [Os três tipos de erro](../01-do-algoritmo-ao-programa.md#os-três-tipos-de-erro), [Depurar com método, agora no computador](../01-do-algoritmo-ao-programa.md#depurar-com-método-agora-no-computador) e [Ver as voltas com linhas de observação](../04-ciclo-while.md#ver-as-voltas-com-linhas-de-observação).

<details>
<summary>Pista</summary>

Começa pelo erro que dá mensagem. Nos outros, compara o ecrã com o esperado, linha a linha: a primeira linha diferente diz-te que variável seguir com uma linha de observação.

</details>

## Critérios de conclusão

- O `partilhas.py` tem a tabela prevista num comentário, igual à observada, e o segundo comentário diz o que acontece com 60 partilhas.
- O `carrossel.py` escreve uma linha por volta, com 5, com 1 e com 0 voltas.
- O `arca.py` volta a perguntar até a palavra estar certa.
- O `tipo_inicial.py` aceita só `F`, `A` e `P`, e dá o ecrã certo nos três casos do enunciado.
- O `paragens.py` só aceita uma paragem de 1 a 8, e escreve todas até à tua, nos quatro casos.
- O `partidas_do_dia.py` escreve uma frase por partida e, no fim, o total de minutos, também com o 0 logo à primeira.
- O `sala_de_espera.py` dá o resultado certo nos quatro casos, também com `fim` logo à primeira.
- O `experiencia.py` dá o resultado certo nos quatro casos, e para assim que a soma chega aos 100.
- O `zoo.py` dá o resultado certo nos três casos, também sem ninguém.

![Rodapé](../../imagens/rodape.png)
