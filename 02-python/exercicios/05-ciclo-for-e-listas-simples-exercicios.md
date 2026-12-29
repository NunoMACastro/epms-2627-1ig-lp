![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Ciclo for e listas simples

Praticas as listas, o `for` pelo valor e pelo índice, o `range`, o `append` e a pesquisa com `break`. Praticas também as listas de listas e, no desafio 3, o `continue` e o `in`. Os exercícios 1 a 9 são obrigatórios. Guarda os ficheiros na tua pasta `lp-python`, e escreve as respostas por palavras em comentários, nos próprios ficheiros. Para rever: o [guia do tema](../05-ciclo-for-e-listas-simples.md) e o [laboratório](../laboratorios/05-ciclo-for-e-listas-simples-laboratorio.md).

## Exercício 1: A equipa

Para um combate, levas uma equipa de seis Pokémon, do lugar 1 ao lugar 6:

```python
equipa = ["Pikachu", "Charmander", "Squirtle", "Bulbasaur", "Eevee", "Onix"]
```

Escreve o programa `minha_equipa.py`. Mostra quantos Pokémon tem a equipa, o primeiro e o último. Depois, pergunta que lugar queres ver e mostra o Pokémon que lá está. Um lugar que não existe dá `Esse lugar não existe.`. Com o lugar 5, o ecrã fica assim:

```text
Pokémon na equipa: 6
Primeiro: Pikachu
Último: Onix
Que lugar queres ver? 5
No lugar 5 está: Eevee
```

Experimenta-o também com os lugares 1, 6, 0 e 7.

Rever: [O índice é a posição de cada elemento](../05-ciclo-for-e-listas-simples.md#o-índice-é-a-posição-de-cada-elemento) e [O `len` diz quantos elementos tem a lista](../05-ciclo-for-e-listas-simples.md#o-len-diz-quantos-elementos-tem-a-lista). Para o lugar que não existe: [Validar um valor: dentro e fora de um intervalo](../03-selecao.md#validar-um-valor-dentro-e-fora-de-um-intervalo).

<details>
<summary>Pista</summary>

Que números de lugar são válidos? Confirma o lugar antes de o passares a índice.

</details>

## Exercício 2: O nível de experiência

Em cada combate, o teu Pokémon ganha pontos de experiência. Começa no nível 0 e sobe um nível por cada 100 pontos. Os pontos dos combates que fez estão nesta lista:

```python
xp = [120, 0, 75, 200, 40]
```

Escreve o programa `nivel_experiencia.py`, que mostra o total de pontos e o nível a que chegou. Faz a soma com um `for`, sem o `sum`. Com a lista acima, o ecrã fica assim:

```text
Pontos de experiência: 435
Nível: 4
```

Experimenta-o também com as listas `[]`, `[99]` e `[100]`.

Rever: [Percorrer a lista pelo valor, com `for`](../05-ciclo-for-e-listas-simples.md#percorrer-a-lista-pelo-valor-com-for) e [A divisão inteira e o resto](../02-dados-e-interacao.md#a-divisão-inteira-e-o-resto).

## Exercício 3: Os quartos do hotel

No segundo piso de um hotel, os quartos vão do 201 ao 206. Escreve o programa `quartos.py`, que escreve uma linha por quarto, com um `for` e o `range`:

```text
Quarto 201
Quarto 202
Quarto 203
Quarto 204
Quarto 205
Quarto 206
```

O primeiro e o último quarto ficam em constantes. Experimenta-o também com o primeiro piso, do 101 ao 103, e com o terceiro, que só tem o quarto 301.

Rever: [Contar voltas com `for` e `range`](../05-ciclo-for-e-listas-simples.md#contar-voltas-com-for-e-range).

## Exercício 4: As rondas acima da média

Num jogo de ritmo, cada ronda dá de 0 a 100 pontos. Escreve o programa `rondas.py`, que pergunta os pontos de cada ronda até escreveres -1. No fim, mostra quantas rondas jogaste, a média dos pontos e quantas rondas ficaram acima da média:

```text
Pontos da ronda (-1 para acabar)? 40
Pontos da ronda (-1 para acabar)? 80
Pontos da ronda (-1 para acabar)? 60
Pontos da ronda (-1 para acabar)? 0
Pontos da ronda (-1 para acabar)? -1
Rondas jogadas: 4
Média: 45.0
Rondas acima da média: 2
```

Sem nenhuma ronda, a seguir a `Rondas jogadas: 0`, mostra `Não jogaste nenhuma ronda.`, em vez da média e da contagem. Experimenta-o também com estas entradas: só o `-1`; o `50` e o `-1`; o `10`, o `20`, o `30` e o `-1`.

Rever: [Juntar elementos com `append`](../05-ciclo-for-e-listas-simples.md#juntar-elementos-com-append) e [A média, só quando há valores](../04-ciclo-while.md#a-média-só-quando-há-valores).

<details>
<summary>Pista</summary>

Em que momento do programa já sabes a média? E, nesse momento, onde estão os pontos de cada ronda?

Faz por partes: primeiro a lista, depois a média, e só no fim a contagem.

</details>

## Exercício 5: A equipa envenenada

A tua equipa de Pokémon está envenenada. A lista tem a vida de cada um:

```python
vidas = [40, 3, 25, 0, 12]
```

O veneno tira 5 de vida a cada Pokémon, mas nenhum fica abaixo de 0. Escreve o programa `veneno.py`, que muda os valores da própria lista e, no fim, a mostra numa linha como `Depois do veneno: [...]`. Experimenta-o com a lista acima e com as listas `[]`, `[5]` e `[3]`.

Rever: [Mudar um elemento pelo índice](../05-ciclo-for-e-listas-simples.md#mudar-um-elemento-pelo-índice).

## Exercício 6: Os passos seguros

Num jogo de blocos, o caminho é uma lista, do primeiro bloco ao último:

```python
caminho = ["relva", "areia", "lava", "relva", "lava"]
```

O jogador anda bloco a bloco e para antes da primeira lava. Escreve o programa `caminho.py`, que diz quantos passos seguros o jogador pode dar, numa linha como `Passos seguros: 2`. São os blocos antes da primeira lava, ou todos, se o caminho não tiver lava. O programa deixa de procurar quando encontra a primeira lava.

Experimenta-o com estes caminhos:

- `["relva", "areia", "lava", "relva", "lava"]`
- `["lava"]`
- `["relva", "relva", "relva"]`
- `[]`

Rever: [Procurar um valor com uma bandeira](../05-ciclo-for-e-listas-simples.md#procurar-um-valor-com-uma-bandeira) e [Parar a pesquisa com `break`](../05-ciclo-for-e-listas-simples.md#parar-a-pesquisa-com-break).

<details>
<summary>Pista</summary>

Pensa primeiro no caminho sem lava: qual é a resposta, e de onde vem esse número?

</details>

## Exercício 7: A máquina de venda

A máquina de venda da escola tem 3 prateleiras, com 4 lugares em cada uma. A tabela diz quantos pacotes há em cada lugar:

```python
maquina = [
    [5, 2, 0, 4],
    [1, 3, 6, 7],
    [4, 0, 1, 5],
]
```

Hoje, o lugar 3 da prateleira 1 foi cheio e ficou com 8 pacotes. No lugar 4 da prateleira 2, venderam-se 3 pacotes. Escreve o programa `maquina.py`, que começa com esta tabela, muda nela os dois lugares e, no fim, a mostra com uma prateleira por linha:

```text
[5, 2, 8, 4]
[1, 3, 6, 4]
[4, 0, 1, 5]
```

Experimenta-o também com uma máquina que começa com 3 pacotes em todos os lugares. As duas primeiras linhas passam a ser `[3, 3, 8, 3]` e `[3, 3, 3, 0]`.

Rever: [Mudar um valor da tabela](../05-ciclo-for-e-listas-simples.md#mudar-um-valor-da-tabela).

## Exercício 8: O mapa das moedas

O mapa de um nível tem 3 linhas e 4 colunas, e cada casa guarda as moedas que lá estão:

```python
mapa = [
    [0, 2, 0, 1],
    [3, 0, 0, 0],
    [1, 1, 5, 0],
]
```

Escreve o programa `mapa.py`, que mostra as moedas de cada linha e, no fim, quantas casas do mapa estão vazias, sem moedas. Com o mapa acima, o ecrã fica assim:

```text
Linha 1 tem 3 moedas
Linha 2 tem 3 moedas
Linha 3 tem 7 moedas
Casas vazias: 6
```

Experimenta-o também com os mapas `[[0]]`, `[[2, 3]]` e `[]`.

Rever: [Listas de listas: uma tabela numa só variável](../05-ciclo-for-e-listas-simples.md#listas-de-listas-uma-tabela-numa-só-variável) e [Percorrer uma lista de listas: um `for` dentro de outro](../05-ciclo-for-e-listas-simples.md#percorrer-uma-lista-de-listas-um-for-dentro-de-outro).

<details>
<summary>Pista</summary>

Faz primeiro só as moedas de cada linha, e confirma-as. Depois, para as casas vazias, pergunta-te se a contagem é de uma linha ou do mapa todo.

</details>

## Exercício 9: A temperatura mais alta

Na Serra da Estrela, regista-se a temperatura de cada hora, e há sempre pelo menos um registo. O programa `temperatura.py` devia mostrar a temperatura mais alta, mas tem dois erros, de propósito.

```python
# temperatura.py: mostra a temperatura mais alta registada na Serra da Estrela.
# Este programa tem dois erros, de propósito.
temperaturas = [-5, -2, -8, -3]
maior = 0
for i in range(temperaturas):
    if temperaturas[i] > maior:
        maior = temperaturas[i]
print("Temperatura mais alta:", maior)
```

| Lista | Resultado esperado |
| --- | --- |
| `[-5, -2, -8, -3]` | `Temperatura mais alta: -2` |
| `[-7]` | `Temperatura mais alta: -7` |
| `[3, -1, 0]` | `Temperatura mais alta: 3` |

Copia o programa para o ficheiro `temperatura.py` e corrige-o, mudando o mínimo possível, até dar o esperado nas três listas. No fim do ficheiro, escreve só sobre o erro de lógica, em três linhas:

```python
# Caso: o que devia aparecer e o que apareceu.
# Causa: porque é que acontece.
# Mudei: a linha, antes e depois.
```

Rever: [Os três tipos de erro](../01-do-algoritmo-ao-programa.md#os-três-tipos-de-erro) e [Depurar com método, agora no computador](../01-do-algoritmo-ao-programa.md#depurar-com-método-agora-no-computador).

<details>
<summary>Pista</summary>

O primeiro erro para o programa, e a mensagem diz em que linha. O segundo não dá mensagem: compara o obtido com o esperado em cada lista, e procura o que têm em comum as listas que falham.

</details>

## Desafios

### Desafio 1: As voltas da pesquisa

No `caminho.py` do exercício 6, acrescenta um contador provisório das voltas do ciclo. Corre-o com estes quatro caminhos, todos de 5 blocos:

- `["lava", "relva", "relva", "relva", "relva"]`
- `["relva", "areia", "lava", "relva", "lava"]`
- `["relva", "relva", "relva", "relva", "lava"]`
- `["relva", "relva", "areia", "relva", "relva"]`

Num comentário no fim do ficheiro, escreve as voltas que o ciclo deu em cada caminho e responde a três perguntas. Que caminho é o melhor caso, com menos voltas, e quais são os piores, com mais? Quantas voltas dava o ciclo num caminho de 100 blocos sem lava? E, sem o `break`, o programa dava a resposta certa?

Rever: [Contar as voltas: a pesquisa com e sem `break`](../05-ciclo-for-e-listas-simples.md#contar-as-voltas-a-pesquisa-com-e-sem-break).

### Desafio 2: Três em linha

No jogo do galo, o tabuleiro tem 3 linhas e 3 colunas, e cada casa tem `"X"`, `"O"` ou um espaço, `" "`, quando está vazia:

```python
tabuleiro = [
    ["X", "O", "X"],
    ["O", "O", "O"],
    ["X", " ", "X"],
]
```

Escreve o programa `galo.py`, que diz se algum jogador fez três em linha numa das linhas do tabuleiro, como `O fez três em linha na linha 2`. Se ninguém fez, mostra `Nenhum jogador completou uma linha.`. Escolhe três tabuleiros de teste, um deles com uma linha toda vazia, e escreve-os num comentário no fim do ficheiro, com o resultado esperado. Se quiseres ir mais longe, procura também nas colunas.

Rever: [Listas de listas: uma tabela numa só variável](../05-ciclo-for-e-listas-simples.md#listas-de-listas-uma-tabela-numa-só-variável).

### Desafio 3: A mochila do explorador

Na mochila do explorador, os objetos que se partiram ficaram registados como `"partido"`:

```python
mochila = ["espada", "partido", "tocha", "pão", "partido"]
```

Escreve o programa `mochila_explorador.py`, que mostra, um por linha, os objetos que se podem usar, e diz quantos são. Salta os partidos com o `continue`. No fim, diz com o `in` se há uma tocha na mochila: `Tens uma tocha.` ou `Não tens nenhuma tocha.`. Com a mochila acima, o ecrã fica assim:

```text
espada
tocha
pão
Objetos que se podem usar: 3
Tens uma tocha.
```

Experimenta-o também com as mochilas `[]`, `["partido"]` e `["pão", "pão"]`.

Rever: [Saltar uma volta com `continue`](../05-ciclo-for-e-listas-simples.md#saltar-uma-volta-com-continue) e [As funções prontas: `sum`, `max`, `min` e `in`](../05-ciclo-for-e-listas-simples.md#as-funções-prontas-sum-max-min-e-in).

## Critérios de conclusão

- O `minha_equipa.py` mostra o Pokémon certo nos lugares 1, 5 e 6, e a mensagem nos lugares 0 e 7.
- O `nivel_experiencia.py` dá o total e o nível certos nas quatro listas, com a soma feita num `for`.
- O `rondas.py` dá o resultado certo nas quatro entradas, também sem nenhuma ronda.
- O `quartos.py` escreve todos os quartos, do primeiro ao último, nos três pisos.
- O `veneno.py` muda a própria lista, e nenhuma vida fica abaixo de 0.
- O `caminho.py` dá os passos certos nos quatro caminhos e para de procurar na primeira lava.
- O `maquina.py` muda os dois lugares na própria tabela, e dá o esperado com as duas máquinas.
- O `mapa.py` dá as moedas de cada linha e as casas vazias nos quatro mapas.
- O `temperatura.py` dá o esperado nas três listas, e o comentário do fim tem as três linhas sobre o erro de lógica.

![Rodapé](../../imagens/rodape.png)
