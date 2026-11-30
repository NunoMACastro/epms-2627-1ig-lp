![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Decompor e documentar

Praticas os dicionários, o `import` e a leitura da documentação, e treinas o plano e o contrato de dados. Os exercícios 1 a 5 são obrigatórios. Guarda os ficheiros na tua pasta `lp-python`; as respostas por palavras vão em comentários, no fim de cada ficheiro. Cada função que escreveres leva a sua docstring e as suas linhas de teste, desligadas com `#` quando batem certo. Para rever: o [guia do tema](../08-decompor-e-documentar.md) e o [laboratório](../laboratorios/08-decompor-e-documentar-laboratorio.md).

## Exercício 1: O hangar das naves

No hangar de um jogo de naves, cada nave tem o combustível de 0 a 100. Escreve o programa `hangar.py`, que começa com o dicionário `naves = {"Cometa": 40, "Órion": 75, "Vega": 10}`. O programa escreve o combustível da Vega e depois, por esta ordem:

- a Vega enche o depósito;
- a Órion gasta 30 numa missão;
- a nave Lira chega ao hangar, com 60;
- o programa escreve o dicionário e quantas naves há.

O ecrã fica assim:

```text
Vega: 10
{'Cometa': 40, 'Órion': 45, 'Vega': 100, 'Lira': 60}
Naves no hangar: 4
```

Rever: [Mudar e acrescentar valores num dicionário](../08-decompor-e-documentar.md#mudar-e-acrescentar-valores-num-dicionário).

## Exercício 2: As traduções do jogo

Um jogo de plataformas está em inglês, e este dicionário guarda a tradução de algumas palavras dos menus:

```python
traducoes = {
    "start": "começar",
    "options": "opções",
    "exit": "sair",
    "save": "guardar",
}
```

No ficheiro `traducoes.py`, escreve a função `traduzir(traducoes, palavra)`, que devolve a tradução da palavra. Uma palavra sem tradução aparece no jogo como está, em inglês. Os casos de teste são estes:

| Chamada | Esperado |
| --- | --- |
| `traduzir(traducoes, "start")` | `começar` |
| `traduzir(traducoes, "exit")` | `sair` |
| `traduzir(traducoes, "load")` | `load` |
| `traduzir(traducoes, "Start")` | `Start` |
| `traduzir({}, "start")` | `start` |

Num comentário no fim, diz o que acontecia com `traduzir(traducoes, "load")` se o corpo da função fosse só `return traducoes[palavra]`.

Rever: [Perguntar se a chave existe, com `in`](../08-decompor-e-documentar.md#perguntar-se-a-chave-existe-com-in).

## Exercício 3: O líder do torneio de matraquilhos

No torneio de matraquilhos da sala de jogos, o dicionário `placar` guarda os pontos de cada equipa. Tem sempre pelo menos uma equipa, e os pontos nunca são negativos. No ficheiro `matraquilhos.py`, escreve a função `lider(placar)`, que devolve o nome da equipa com mais pontos. Num empate, fica a primeira das empatadas, pela ordem do dicionário. Os casos de teste:

| Chamada | Esperado |
| --- | --- |
| `lider({"Raio": 7, "Trovão": 9, "Tufão": 4})` | `Trovão` |
| `lider({"Raio": 9, "Trovão": 9})` | `Raio` |
| `lider({"Tufão": 0})` | `Tufão` |

Na parte principal, com o placar do primeiro caso, o programa escreve `O líder é o Trovão, com 9 pontos.`.

Rever: [Percorrer um dicionário com `for`](../08-decompor-e-documentar.md#percorrer-um-dicionário-com-for).

<details>
<summary>Pista</summary>

No tema 05, o maior começava no primeiro elemento da lista. Num dicionário, não há `placar[0]`. Pergunta-te que nome e que pontos pode ter o melhor antes da primeira volta.

</details>

## Exercício 4: As mesas do torneio de cartas

Num torneio de um jogo de cartas, cada mesa leva 4 jogadores. Na consola do Python, lê a documentação do `math.floor`, com o `help`. Depois, no ficheiro `mesas.py`, escreve duas funções. A `mesas_precisas(jogadores)` diz quantas mesas são precisas para sentar toda a gente. A `mesas_completas(jogadores)` diz quantas mesas ficam com os 4 lugares ocupados. Uma usa o `math.ceil`, e a outra o `math.floor`. Os casos de teste:

| Jogadores | Mesas precisas | Mesas completas |
| ---: | ---: | ---: |
| 0 | 0 | 0 |
| 7 | 2 | 1 |
| 8 | 2 | 2 |
| 9 | 3 | 2 |

Num comentário no fim, escreve por palavras tuas o que diz a documentação do `floor`.

Rever: [Usar o que o Python já tem, com `import`](../08-decompor-e-documentar.md#usar-o-que-o-python-já-tem-com-import) e [Ler a documentação de uma função](../08-decompor-e-documentar.md#ler-a-documentação-de-uma-função).

## Exercício 5: O plano do estábulo de dragões

Lê o enunciado de um programa.

Queremos um programa para o estábulo de dragões de um jogo. O estábulo guarda cada dragão pelo nome e a energia que tem. O nome não se repete, e a energia vai de 0 a 100.

Exemplo: Brasa com 80, Faísca com 35 e Granizo com 100. Os dragões aparecem assim:

```text
Brasa: 80
Faísca: 35
Granizo: 100
```

Deves poder:

- ver os dragões;
- alimentar um dragão, que ganha 30 de energia, sem passar de 100;
- mandar um dragão numa missão, que gasta 40 de energia;
- juntar um dragão novo, que chega com 100;
- sair.

O programa recusa, e nada muda:

- uma opção que não está no menu;
- alimentar ou mandar numa missão um dragão que não está no estábulo;
- uma missão de um dragão com menos de 40 de energia;
- juntar um dragão com um nome que já existe.

No ficheiro `estabulo.py`, escreve só o topo do programa: o comentário que diz o que ele faz, o plano e o contrato de dados. No plano, cada requisito tem:

- quem o faz: uma função, com o nome e o que recebe, ou a parte principal;
- pelo menos um teste: uma chamada com o resultado esperado, ou o que escreves no menu e o que deves ver.

Ainda não escreves código.

Rever: [Um requisito, uma função: o plano](../08-decompor-e-documentar.md#um-requisito-uma-função-o-plano) e [O contrato de dados diz o que o programa guarda](../08-decompor-e-documentar.md#o-contrato-de-dados-diz-o-que-o-programa-guarda).

<details>
<summary>Pista</summary>

Conta primeiro os requisitos: cada coisa de "Deves poder" e cada recusa é um. Depois, para cada um, pergunta-te se é uma conta ou uma pergunta que se pode testar sozinha. Se for, é uma função.

</details>

## Desafios

1. O mapa do castelo. No mapa de um jogo, cada sala leva a outra: `{"entrada": "corredor", "corredor": "torre", "torre": "tesouro"}`. Uma sala que não é chave do mapa é o fim do caminho. Escreve a função `passos_ate_ao_fim(salas, sala)`, que devolve quantos passos faltam, a partir de uma sala, até ao fim. Com o mapa do exemplo, a partir da `entrada` são 3, da `torre` é 1 e do `tesouro` são 0. Num comentário, diz o que acontecia com o mapa `{"a": "b", "b": "a"}`.

2. O estábulo a funcionar. Constrói o programa do estábulo a partir do teu plano do exercício 5, com as funções, as linhas de teste e o menu. No fim, confirma que cada requisito do plano tem o seu teste a passar.

## Critérios de conclusão

- Os programas dos exercícios 1 a 4 dão o que o enunciado pede.
- As funções dos exercícios 2 a 4 têm docstring e linhas de teste.
- O `estabulo.py` tem o plano, com um teste para cada requisito, e o contrato de dados.

![Rodapé](../../imagens/rodape.png)
