![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Validar e depurar

Praticas o `try` e o `except ValueError`, a validação das entradas, os testes dos casos inválidos e a depuração com o depurador do VS Code. Os exercícios 1 a 7 são obrigatórios. Os ficheiros ficam na tua pasta `lp-python`, e as respostas por palavras vão em comentários, no fim dos próprios ficheiros. A partir do exercício 4, podes copiar do guia as funções `e_inteiro` e `e_inteiro_entre`. Cada função que escreveres leva a sua docstring, e as que devolvem um valor levam linhas de teste, desligadas com `#` quando batem certo. Para rever: o [guia do tema](../07-validar-e-depurar.md) e o [laboratório](../laboratorios/07-validar-e-depurar-laboratorio.md).

## Exercício 1: Os quilómetros do ovo

No Pokémon GO, um ovo choca com os quilómetros que andas. Este programa pergunta os quilómetros de dois dias:

```python
# ovo.py: os quilómetros que andaste em dois dias para chocar um ovo.
print("Registo do ovo")
primeiro = input("Quilómetros no 1.º dia? ")
segundo = input("Quilómetros no 2.º dia? ")
try:
    total = int(primeiro) + int(segundo)
    print("Andaste", total, "km")
    print("Média por dia:", total / 2)
except ValueError:
    print("Isso não é um número de quilómetros.")
print("Fim do registo")
```

Copia o programa para o ficheiro `ovo.py`. Os casos são três: `7` e `5`, `7` e `cinco`, `5` e `0`. Antes de o correres, escreve num comentário, no fim do ficheiro, as linhas que esperas ver em cada caso. Depois, corre-o com os três casos e confere. Explica, no mesmo comentário, cada linha que não previste bem.

Rever: [Apanhar o `ValueError` com `try` e `except`](../07-validar-e-depurar.md#apanhar-o-valueerror-com-try-e-except).

<details>
<summary>Pista</summary>

As duas perguntas estão antes do `try`. Dentro do `try`, procura a primeira linha que pode dar `ValueError`, e pergunta-te que linhas do `try` ficam por correr quando ela o dá.

</details>

## Exercício 2: As bolas de gelado

Cada bola de gelado custa 2 euros. Escreve o programa `gelados.py`, que pergunta quantas bolas queres e diz o preço. Quando a resposta não é um número inteiro, o programa apanha o erro com um `try` e avisa.

```text
Quantas bolas queres? 3
São 6 euros.
```

```text
Quantas bolas queres? três
Isso não é um número de bolas.
```

Testa-o também com `2.5` e com o Enter sem nada, que dão a mesma mensagem que `três`.

Rever: [Apanhar o `ValueError` com `try` e `except`](../07-validar-e-depurar.md#apanhar-o-valueerror-com-try-e-except).

## Exercício 3: As vidas do laser tag

Num jogo de laser tag, cada jogador escreve com quantas vidas quer começar. Quem não escrever um número inteiro começa com 3. Escreve o programa `laser_tag.py`, com uma função `vidas_iniciais(texto)`, que tem o seu próprio `try` e devolve o número de vidas:

| Chamada | Esperado |
| --- | ---: |
| `vidas_iniciais("5")` | 5 |
| `vidas_iniciais("muitas")` | 3 |
| `vidas_iniciais("")` | 3 |

A parte principal pergunta as vidas e escreve duas linhas:

```text
Com quantas vidas queres começar? 5
Começas com 5 vidas.
Se te acertarem uma vez, ficas com 4 vidas.
```

Com `muitas`, as duas linhas dizem 3 e 2 vidas.

Rever: [Perguntar se o texto é um número, antes de converter](../07-validar-e-depurar.md#perguntar-se-o-texto-é-um-número-antes-de-converter), que tem uma função com um `try` e dois `return`.

## Exercício 4: A pista de bowling

Num salão de bowling, as pistas têm números de 1 a 12. Escreve o programa `bowling.py`, que pergunta em que pista queres jogar, e volta a perguntar enquanto a resposta não for uma delas.

```text
Em que pista queres jogar (1 a 12)? a última
Essa pista não existe. Escreve de 1 a 12: 13
Essa pista não existe. Escreve de 1 a 12: 12
Pista reservada: 12
```

Testa-o também com `0`, que faz perguntar outra vez, e com `1` logo à primeira.

Rever: [Primeiro o número, depois o intervalo](../07-validar-e-depurar.md#primeiro-o-número-depois-o-intervalo).

## Exercício 5: O volume das definições

Nas definições de um jogo, o volume vai de 0 a 100. Um colega escreveu esta função, para validar o que o jogador escreve, e ela tem um erro:

```python
# definicoes.py: o volume das definições de um jogo.


def volume_valido(texto):
    """Diz se um texto é um volume válido.

    Recebe um texto, como o que o input devolve. Devolve True se o texto
    for um número inteiro de 0 a 100, e False se não for.
    """
    try:
        volume = int(texto)
        return volume >= 0 and volume <= 100
    except TypeError:
        return False
```

Copia a função para o ficheiro `definicoes.py`. A partir da docstring, escreve as linhas de teste. São um caso normal, os três casos de cada limite e três textos diferentes que não são números inteiros. Corre-as, encontra o erro e corrige-o, até todas baterem certo. Num comentário no fim, escreve o registo de depuração, com as cinco linhas do guia. Na verificação, em vez do depurador, usa a última linha da mensagem de erro. Diz também porque é que as linhas de teste com números inteiros não davam pelo erro.

Rever: [Os casos inválidos também se testam](../07-validar-e-depurar.md#os-casos-inválidos-também-se-testam) e [O registo de depuração, no fim do ficheiro](../07-validar-e-depurar.md#o-registo-de-depuração-no-fim-do-ficheiro).

## Exercício 6: Os três defeitos do aquário

Num jogo de aquário, compras peixes para um aquário que leva 12. O programa `aquario.py` devia fazer isto:

- pergunta quantos peixes já tens, de 0 a 12, e volta a perguntar, com `Escreve um número de 0 a 12:`, enquanto a resposta não servir;
- com o aquário cheio, escreve `O aquário está cheio.` e acaba;
- senão, pergunta quantos peixes queres comprar, de 1 até aos lugares que sobram, e volta a perguntar, com `Não cabem.`, enquanto a resposta não servir;
- no fim, diz com quantos peixes fica o aquário.

O programa tem três defeitos, de propósito: um de sintaxe, um de execução e um de lógica.

```python fragment erros de propósito: o exercício pede que o aluno os encontre
# aquario.py: compra peixes para o aquário de um jogo.
# Este programa tem três defeitos, de propósito.
LUGARES = 12


def e_inteiro(texto):
    """Diz se um texto é um número inteiro.

    Recebe um texto, como o que o input devolve. Devolve True se o int
    consegue converter o texto num inteiro, e False se não consegue.
    """
    try:
        int(texto)
        return True
    except ValueError:
        return False


def e_inteiro_entre(texto, minimo, maximo):
    """Diz se um texto é um número inteiro de minimo a maximo.

    Recebe um texto e os dois limites, inteiros, com minimo menor ou igual
    a maximo. Devolve True se o texto for um inteiro dentro dos limites,
    incluídos, e False se não for um inteiro ou se estiver fora deles.
    """
    if not e_inteiro(texto):
        return False
    numero = int(texto)
    return numero >= minimo and numero <= maximo


texto = input("Quantos peixes tens no aquário (0 a 12)? ")
while not e_inteiro_entre(texto, 0, LUGARES):
    texto = input("Escreve um número de 0 a 12: ")
peixes = int(texto)
livres = LUGARES - peixes
if livres == 0:
    print("O aquário está cheio.")
else:
    texto = input("Quantos peixes queres comprar (1 a " + livres + ")? ")
    while not e_inteiro_entre(texto, 1, livres - 1):
        texto = input("Não cabem. Escreve de 1 a " + str(livres) + ": ")
    peixes = peixes + int(texto)
    print("O aquário fica com", peixes, "peixes."
```

| O que escreves | O que deves ver no fim |
| --- | --- |
| `3`, depois `9` | `O aquário fica com 12 peixes.` |
| `3`, depois `10`, depois `2` | Um `Não cabem.`, e `O aquário fica com 5 peixes.` |
| `cinco`, depois `13`, depois `0`, depois `12` | Dois `Escreve um número de 0 a 12:`, e `O aquário fica com 12 peixes.` |
| `12` | `O aquário está cheio.` |
| `11`, depois `1` | `O aquário fica com 12 peixes.` |

Copia o programa para o ficheiro `aquario.py` e corrige-o até dar o esperado nos cinco casos. Corrige um defeito de cada vez, e volta a correr os casos depois de cada correção. Num comentário no fim, escreve o registo de depuração do defeito de lógica, com a verificação feita com o depurador.

Rever: [O depurador para num ponto de paragem](../07-validar-e-depurar.md#o-depurador-para-num-ponto-de-paragem) e [O registo de depuração, no fim do ficheiro](../07-validar-e-depurar.md#o-registo-de-depuração-no-fim-do-ficheiro).

<details>
<summary>Pista</summary>

O de lógica só se nota num caso de fronteira. Com o depurador, entra na função nesse caso.

</details>

## Exercício 7: O treino de tiro com arco

Queremos um programa para o treino de tiro com arco de um jogo, o `tiro_com_arco.py`. Em cada flecha, o jogador escreve os pontos que fez, um número inteiro de 0 a 10. Quando escreve `fim`, o treino acaba, e o programa mostra quantas flechas contaram e o total de pontos.

Um treino com três flechas:

```text
Pontos da flecha 1 (0 a 10, ou fim)? 8
Pontos da flecha 2 (0 a 10, ou fim)? dez
Isso não conta. Escreve de 0 a 10, ou fim: 10
Pontos da flecha 3 (0 a 10, ou fim)? 0
Pontos da flecha 4 (0 a 10, ou fim)? fim
Flechas: 3
Pontos: 18
```

Deves poder:

- escrever os pontos de cada flecha, uma de cada vez;
- acabar o treino com `fim` em qualquer altura, também antes da primeira flecha, e então aparece só `Não houve flechas.`.

O programa recusa:

- um texto que não é um número nem a palavra `fim`, como `dez`;
- um número fora de 0 a 10, como `11` ou `-1`.

Quando recusa, escreve `Isso não conta. Escreve de 0 a 10, ou fim:` e volta a pedir os pontos da mesma flecha. A resposta recusada não conta como flecha.

Testa-o com o treino de cima e com `fim` logo à primeira. Testa-o também com `11`, `-1`, `7` e `fim`, que dá uma só flecha, de 7 pontos.

Rever: [Perguntar se o texto é um número, antes de converter](../07-validar-e-depurar.md#perguntar-se-o-texto-é-um-número-antes-de-converter) e [Ler até à sentinela](../04-ciclo-while.md#ler-até-à-sentinela).

<details>
<summary>Pista</summary>

Antes de pensares nos números, decide o que é uma resposta que serve. O `fim` serve, mas não é um número, e por isso a pergunta sobre ele vem antes da conversão.

</details>

## Desafios

### Desafio 1: Os 100 metros

Num jogo de atletismo, o tempo de uma corrida de 100 metros escreve-se em segundos, com casas decimais, como `12.5`. O recorde é 12.5 segundos. Escreve o programa `cem_metros.py`, que pergunta o tempo da corrida até ele ser um número maior do que 0. Depois, escreve `Novo recorde!`, `Igualaste o recorde.` ou `Não bateste o recorde.`. Testa-o com `12,5`, `0`, `-3` e `doze`, que fazem perguntar outra vez, e com `12.4`, `12.5`, `13` e `0.1`, um de cada vez.

Rever: [Converter um texto num número](../02-dados-e-interacao.md#converter-um-texto-num-número).

### Desafio 2: A hora do alarme

O alarme do telemóvel marca-se com uma hora de cinco caracteres, como `07:30`. Escreve o programa `alarme.py`, com uma função `e_hora(texto)`. A função devolve `True` se o texto for uma hora assim. Tem as horas de 00 a 23, os dois pontos no meio e os minutos de 00 a 59. A parte principal pergunta a hora até ela servir. Testa a função com `07:30`, `00:00`, `23:59`, `24:00`, `07:60`, `7:30`, `07-30`, `ab:cd`, o texto vazio e `07:3`. O `len` também conta os caracteres de um texto: `len("07:30")` dá 5.

Rever: [Partes de um texto: índices e cortes](../02-dados-e-interacao.md#partes-de-um-texto-índices-e-cortes).

### Desafio 3: As partidas de flippers

Na sala de jogos de um parque, cada partida de flippers gasta 3 fichas, e tens 20 fichas. Escreve o programa `sala_de_jogos.py`, que pergunta quantas partidas queres jogar, de 1 até às que as tuas fichas pagam. Enquanto a resposta não servir, volta a perguntar. No fim, diz quantas fichas ficam. Com 20 fichas, o ecrã fica assim:

```text
Tens 20 fichas, e cada partida gasta 3.
Quantas partidas queres jogar (1 a 6)? sete
Escreve um número de 1 a 6: 7
Escreve um número de 1 a 6: 6
Partidas jogadas: 6. Fichas que ficam: 2.
```

O programa não pergunta as fichas: para experimentares, mudas o 20 no código. Com 17 fichas, a pergunta é de 1 a 5, e com 3 fichas, de 1 a 1. Com 2 fichas, a segunda linha é `Não tens fichas para uma partida.`, e o programa não pergunta nada.

Rever: [Primeiro o número, depois o intervalo](../07-validar-e-depurar.md#primeiro-o-número-depois-o-intervalo).

<details>
<summary>Pista</summary>

Com 2 fichas, pergunta-te que número a pessoa poderia escrever para o ciclo acabar.

</details>

## Critérios de conclusão

- O `ovo.py` tem, no comentário do fim, as linhas previstas para os três casos e a explicação das que falharam.
- O `gelados.py` diz o preço com um número inteiro, e avisa com `três`, com `2.5` e com o Enter sem nada.
- O `laser_tag.py` começa com as vidas escritas, ou com 3 quando a resposta não é um número inteiro.
- O `bowling.py` só aceita as pistas de 1 a 12, e volta a perguntar com `0`, com `13` e com `a última`.
- O `definicoes.py` tem as linhas de teste dos três tipos, todas a bater certo, e o registo de depuração do erro.
- O `aquario.py` dá o esperado nos cinco casos. O comentário do fim tem o registo de depuração do defeito de lógica.
- O `tiro_com_arco.py` faz e recusa o que o enunciado diz, nos três treinos.
- As tuas funções têm docstring, e as que devolvem um valor têm as suas linhas de teste, desligadas.

![Rodapé](../../imagens/rodape.png)
