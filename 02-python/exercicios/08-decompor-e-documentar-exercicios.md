![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Decompor e documentar

Praticas os dicionários, o `import`, a leitura da documentação e o menu, e treinas o plano e o contrato de dados. Os exercícios 1 a 9 são obrigatórios. Guarda os ficheiros na tua pasta `lp-python`; as respostas por palavras vão em comentários, no fim de cada ficheiro. Cada função que escreveres leva a sua docstring e as suas linhas de teste, desligadas com `#` quando batem certo. Para rever: o [guia do tema](../08-decompor-e-documentar.md) e o [laboratório](../laboratorios/08-decompor-e-documentar-laboratorio.md).

## Exercício 1: A vida da equipa

Cada Pokémon da tua equipa tem de 0 a 100 de vida. Escreve o programa `vida_equipa.py`, que começa com o dicionário `equipa = {"Pikachu": 40, "Onix": 75, "Vulpix": 10}`. O programa escreve a vida do Vulpix e depois, por esta ordem:

- o Vulpix vai ao Centro Pokémon e fica com a vida toda;
- o Onix perde 30 num combate;
- o Psyduck entra na equipa, com 60;
- o programa escreve o dicionário e quantos Pokémon há na equipa.

O ecrã fica assim:

```text
Vulpix: 10
{'Pikachu': 40, 'Onix': 45, 'Vulpix': 100, 'Psyduck': 60}
Pokémon na equipa: 4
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

## Exercício 3: As mensagens por ler

No telemóvel, cada grupo de conversa tem mensagens por ler. Escreve o programa `mensagens.py`, que começa com o dicionário `por_ler = {"Turma": 12, "Futebol": 5, "Família": 4}`. O programa escreve cada grupo numa linha, com as suas mensagens, e no fim o total:

```text
Turma: 12
Futebol: 5
Família: 4
Total por ler: 21
```

Junta depois `"Primos": 8` ao dicionário. Sem mudares mais nada, aparece uma linha nova, e o total passa a 29.

Rever: [Percorrer um dicionário com `for`](../08-decompor-e-documentar.md#percorrer-um-dicionário-com-for).

## Exercício 4: O líder do torneio de matraquilhos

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

## Exercício 5: As mesas do torneio de cartas

Num torneio de um jogo de cartas, cada mesa leva 4 jogadores. Na consola do Python, lê a documentação do `math.floor`, com o `help`. Depois, no ficheiro `mesas.py`, escreve duas funções. A `mesas_precisas(jogadores)` diz quantas mesas são precisas para sentar toda a gente. A `mesas_completas(jogadores)` diz quantas mesas ficam com os 4 lugares ocupados. Uma usa o `math.ceil`, e a outra o `math.floor`. Os casos de teste:

| Jogadores | Mesas precisas | Mesas completas |
| ---: | ---: | ---: |
| 0 | 0 | 0 |
| 7 | 2 | 1 |
| 8 | 2 | 2 |
| 9 | 3 | 2 |

Num comentário no fim, escreve por palavras tuas o que diz a documentação do `floor`.

Rever: [Usar o que o Python já tem, com `import`](../08-decompor-e-documentar.md#usar-o-que-o-python-já-tem-com-import) e [Ler a documentação de uma função](../08-decompor-e-documentar.md#ler-a-documentação-de-uma-função).

## Exercício 6: À procura de um shiny

Um Pokémon shiny tem uma cor diferente e é muito raro. Quem o procura conta os encontros até ele aparecer. Escreve o programa `shiny.py`, com um menu que se repete. A opção 1 mostra quantos encontros já houve, a 2 conta mais um, e a 0 acaba. Outra resposta qualquer é recusada. A contagem começa em 0.

```text
1 Ver, 2 Mais um encontro, 0 Acabar. Escolhe: 2
1 Ver, 2 Mais um encontro, 0 Acabar. Escolhe: 2
1 Ver, 2 Mais um encontro, 0 Acabar. Escolhe: x
Essa opção não existe.
1 Ver, 2 Mais um encontro, 0 Acabar. Escolhe: 1
Encontros: 2
1 Ver, 2 Mais um encontro, 0 Acabar. Escolhe: 0
A procura acabou.
```

Testa-o também com `0` logo à primeira: aparece só `A procura acabou.`.

Rever: [O menu repete-se até escolheres sair](../08-decompor-e-documentar.md#o-menu-repete-se-até-escolheres-sair).

## Exercício 7: As poções da equipa

Uma poção dá 20 de vida a um Pokémon. Escreve o programa `curar.py`, que começa com a vida que falta a cada um: `em_falta = {"Pikachu": 20, "Onix": 40, "Vulpix": 8}`. Podes partir do teu menu do exercício 6. As opções são três:

- a 1 mostra a vida que falta a cada Pokémon e quantas poções são precisas para ele;
- a 2 pergunta que Pokémon levou um golpe e junta-lhe 10 de vida em falta, ou recusa um que não está na equipa;
- a 0 acaba.

Outra resposta qualquer é recusada, como no exercício 6.

```text
1 Ver, 2 Levou um golpe, 0 Acabar. Escolhe: 2
Que Pokémon? Onix
1 Ver, 2 Levou um golpe, 0 Acabar. Escolhe: 2
Que Pokémon? Eevee
Esse Pokémon não está na equipa.
1 Ver, 2 Levou um golpe, 0 Acabar. Escolhe: 1
Pikachu: faltam 20 de vida. Poções: 1
Onix: faltam 50 de vida. Poções: 3
Vulpix: faltam 8 de vida. Poções: 1
1 Ver, 2 Levou um golpe, 0 Acabar. Escolhe: 0
Boa sorte no combate.
```

Rever: [Perguntar se a chave existe, com `in`](../08-decompor-e-documentar.md#perguntar-se-a-chave-existe-com-in) e [Usar o que o Python já tem, com `import`](../08-decompor-e-documentar.md#usar-o-que-o-python-já-tem-com-import).

## Exercício 8: O plano das músicas

Queremos um programa que guarda quantas vezes ouviste cada música, como `Estrelas` com 12 e `Verão` com 3. O nome não se repete, e o número de vezes nunca é negativo. As músicas são sempre as mesmas.

Deves poder:

- ver quantas vezes ouviste uma música;
- somar 1 às vezes de uma música, quando a voltas a ouvir.

O programa recusa, e nada muda:

- uma música que não está guardada.

No ficheiro `musicas.py`, escreve só o topo do programa: o comentário que diz o que ele faz, o plano e o contrato de dados. No plano, cada requisito tem quem o faz e um teste. Ainda não escreves código.

Rever: [Um requisito, uma função: o plano](../08-decompor-e-documentar.md#um-requisito-uma-função-o-plano) e [O contrato de dados diz o que o programa guarda](../08-decompor-e-documentar.md#o-contrato-de-dados-diz-o-que-o-programa-guarda).

## Exercício 9: O plano do treinador

Lê o enunciado de um programa.

Queremos um programa para um treinador de Pokémon. O programa guarda cada Pokémon da equipa pelo nome e a vida que tem. O nome não se repete, e a vida vai de 0 a 100. Neste programa, a equipa não tem limite de Pokémon.

Exemplo: Pikachu com 80, Eevee com 35 e Snorlax com 100. A equipa aparece assim:

```text
Pikachu: 80
Eevee: 35
Snorlax: 100
```

Deves poder:

- ver a equipa;
- dar uma baga a um Pokémon, que ganha 30 de vida, sem passar de 100;
- mandar um Pokémon a um combate, que lhe tira 40 de vida;
- juntar um Pokémon novo, que chega com 100;
- sair.

O programa recusa, e nada muda:

- uma opção que não está no menu;
- dar uma baga ou mandar a um combate um Pokémon que não está na equipa;
- um combate de um Pokémon com menos de 40 de vida;
- juntar um Pokémon com um nome que já existe.

No ficheiro `treinador.py`, escreve só o topo do programa: o comentário que diz o que ele faz, o plano e o contrato de dados. No plano, cada requisito tem:

- quem o faz: uma função, com o nome e o que recebe, ou a parte principal;
- pelo menos um teste: uma chamada com o resultado esperado, ou o que escreves no menu e o que deves ver.

Ainda não escreves código.

Rever: [Um requisito, uma função: o plano](../08-decompor-e-documentar.md#um-requisito-uma-função-o-plano) e [O contrato de dados diz o que o programa guarda](../08-decompor-e-documentar.md#o-contrato-de-dados-diz-o-que-o-programa-guarda).

<details>
<summary>Pista</summary>

Conta primeiro os requisitos: cada coisa de "Deves poder" e cada recusa é um. Depois, para cada um, pergunta-te se é uma conta ou uma pergunta que se pode testar sozinha. Se for, é uma função.

</details>

## Desafios

1. As evoluções. Evoluir é passar a outro Pokémon, mais forte. Este dicionário diz a que Pokémon passa cada um: `{"Charmander": "Charmeleon", "Charmeleon": "Charizard", "Pichu": "Pikachu", "Pikachu": "Raichu"}`. Um Pokémon que não é chave do dicionário já não evolui. Escreve a função `evolucoes_que_faltam(evolucoes, pokemon)`, que devolve quantas evoluções ainda pode ter. Com o dicionário do exemplo, o `Charmander` tem 2, o `Pikachu` tem 1, e o `Charizard` e o `Snorlax` têm 0. Num comentário, diz o que acontecia com o dicionário `{"a": "b", "b": "a"}`.

2. O treinador a funcionar. Constrói o programa do treinador a partir do teu plano do exercício 9, com as funções, as linhas de teste e o menu. No fim, confirma que cada requisito do plano tem o seu teste a passar.

## Critérios de conclusão

- Os programas dos exercícios 1, 2, 4 e 5 dão o que o enunciado pede.
- As funções dos exercícios 2, 4 e 5 têm docstring e linhas de teste.
- O `mensagens.py` escreve um grupo por linha e o total, também depois de juntares os primos.
- O menu do `shiny.py` conta os encontros, recusa o `x` e acaba com `0`, também logo à primeira.
- O `curar.py` junta 10 à vida em falta do Pokémon pedido, recusa o `Eevee` e mostra as poções certas de cada um.
- O `musicas.py` tem o plano dos três requisitos, cada um com quem o faz e um teste, e o contrato de dados.
- O `treinador.py` tem o plano, com um teste para cada requisito, e o contrato de dados.

![Rodapé](../../imagens/rodape.png)
