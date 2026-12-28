![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Pseudocódigo

Praticas as peças do pseudocódigo uma de cada vez e, no fim, escreves e testas um algoritmo que junta várias. Os exercícios 1 a 11 são obrigatórios. Trabalhas em papel, e escreves os algoritmos em pseudocódigo ou em frases claras que não deixem dúvidas. Para rever: o [guia do tema](../02-pseudocodigo.md).

## Variáveis e atribuições

### Exercício 1: O tipo de quatro valores

Diz que tipo usarias para guardar cada valor, `int`, `float`, `string` ou `bool`. Justifica cada escolha numa frase que fale do que vais fazer com o valor. Um exemplo é a temperatura de uma sala, como 21,5 graus. A justificação pode ser esta: "`float`, porque vou fazer contas com ela, como a média do dia, e a parte decimal conta".

a) O número de episódios de uma série.

b) O preço de uma aplicação, que custa 4,99 euros.

c) O número do cartão de estudante de um aluno, como 0451.

d) Se o telemóvel está em silêncio ou não.

Rever: [Tipos de dados](../02-pseudocodigo.md#tipos-de-dados).

<details>
<summary>Pista</summary>

Para cada valor, pergunta: vou fazer contas com ele? Se não, é quase sempre texto. Se sim, a parte decimal interessa? Se o valor é só a resposta a uma pergunta de sim ou não, o tipo é outro. Num valor em dinheiro, relê no guia o parágrafo sobre o dinheiro.

</details>

### Exercício 2: A vida de um Pokémon

Num jogo, um Pokémon começa um combate com 60 pontos de vida. Um ataque tira-lhe 45, e depois uma poção, que cura, dá-lhe 20. Escreve as três instruções que fazem nascer a variável `vida` e a vão mudando. Com que valor fica no fim?

Rever: [Onde nasce uma variável, e com que tipo](../02-pseudocodigo.md#onde-nasce-uma-variável-e-com-que-tipo) e [Atribuição: dar um valor não é perguntar se é igual](../02-pseudocodigo.md#atribuição-dar-um-valor-não-é-perguntar-se-é-igual).

### Exercício 3: As Poké Balls lançadas

Para apanhar um Pokémon, lanças-lhe uma Poké Ball, uma bola que fica gasta. Este algoritmo regista as Poké Balls com que começaste o dia e as que já lançaste:

```text
int pokeBalls = 50
int lancadas = 12
pokeBalls = pokeBalls - lancadas
lancadas = lancadas + 8
```

a) Copia esta tabela de trace e completa os passos 2 a 4. Nenhuma instrução escreve no ecrã, e essa coluna fica com "nada" em todas as linhas.

| Passo | Instrução executada | pokeBalls | lancadas | Ecrã |
| ---: | --- | ---: | ---: | --- |
| 0 | antes de começar | sem valor | sem valor | nada |
| 1 | `int pokeBalls = 50` | 50 | sem valor | nada |
| 2 | `int lancadas = 12` | | | |
| 3 | `pokeBalls = pokeBalls - lancadas` | | | |
| 4 | `lancadas = lancadas + 8` | | | |

b) No passo 4, `lancadas` passa a valer outro número. O valor de `pokeBalls` mudou nesse passo? Explica numa frase, a partir do que a atribuição faz.

c) Nesta segunda versão, as duas últimas instruções estão pela ordem contrária:

```text
int pokeBalls = 50
int lancadas = 12
lancadas = lancadas + 8
pokeBalls = pokeBalls - lancadas
```

Os passos 0, 1 e 2 do trace são iguais aos da alínea a). Faz só os passos 3 e 4 e diz com que valor fica `pokeBalls`. Explica numa frase porque é que não é o mesmo valor da alínea a).

d) A primeira versão não descontou os últimos lançamentos. Escreve uma só instrução, para acrescentar no fim dela, que deixe `pokeBalls` com as bolas que te restam mesmo.

Rever: [A atribuição copia o valor](../02-pseudocodigo.md#a-atribuição-copia-o-valor) e [A tabela de trace](../02-pseudocodigo.md#a-tabela-de-trace).

<details>
<summary>Pista</summary>

Faz o trace por linhas, e não por variáveis. Numa atribuição, calcula primeiro o lado direito com os valores da linha de cima, e só depois guarda o resultado na variável da esquerda. Na alínea d), confirma com a conta à mão: quantas bolas lançaste ao todo?

</details>

### Exercício 4: Atribuições certas e erradas

Um jogo guarda o estado de uma partida numa constante e em quatro variáveis:

```text
const MAXIMO_DE_JOGADORES = 40
int vidas = 3
int pontos = 1000
int bonus = 150
bool pausa = true
```

Experimenta cada linha da tabela sozinha, logo a seguir às cinco de cima. Para cada uma, escreve "certa" ou "errada". Se estiver certa, diz com que valor fica a variável da esquerda. Se estiver errada, explica porquê numa frase. Por exemplo, `bonus = 350` está certa, e `bonus` fica com 350.

| Linha | Instrução |
| ---: | --- |
| 1 | `vidas = 5` |
| 2 | `pausa = 0` |
| 3 | `pontos = pontos + bonus` |
| 4 | `MAXIMO_DE_JOGADORES = 50` |
| 5 | `pausa = false` |
| 6 | `vidas = "5"` |

Rever: [Atribuição: dar um valor não é perguntar se é igual](../02-pseudocodigo.md#atribuição-dar-um-valor-não-é-perguntar-se-é-igual), [Tipos de dados](../02-pseudocodigo.md#tipos-de-dados) e [Constantes](../02-pseudocodigo.md#constantes).

<details>
<summary>Pista</summary>

Lê cada linha com a palavra "recebe" no lugar do `=`. O que está à esquerda do `=` pode receber um valor? Depois, volta às cinco primeiras linhas e vê como nasceu o nome que está à esquerda, e com que tipo.

</details>

## Contas e funções

### Exercício 5: Cinco expressões, com valor e tipo

Calcula à mão o valor de cada expressão, pela ordem das operações, e escreve o tipo do resultado, `int` ou `float`. Num resultado `float`, escreve a parte decimal. Confirma as linhas 3 e 4 com a verificação do guia: o divisor vezes o `div`, mais o `resto`, tem de dar 23.

| N.º | Expressão | Valor | Tipo |
| ---: | --- | --- | --- |
| 1 | `3 + 4 * 5` | | |
| 2 | `(3 + 4) * 5` | | |
| 3 | `23 div 4` | | |
| 4 | `23 resto 4` | | |
| 5 | `(23 - 23 resto 4) / 4` | | |

Rever: [Expressões aritméticas](../02-pseudocodigo.md#expressões-aritméticas).

<details>
<summary>Pista</summary>

Faz primeiro os parênteses, depois as multiplicações e as divisões, incluindo `div` e `resto`, e só no fim as somas e as subtrações. Dentro dos parênteses, a ordem é a mesma. Para o `div` e o `resto`, pensa em 23 alunos em grupos de 4: quantos grupos ficam completos, e quantos alunos sobram? Para o tipo, relê no guia o que dá cada operação.

</details>

### Exercício 6: Uma função predefinida para cada situação

Em cada alínea, escreve a linha onde nasce a variável que recebe o resultado, com o tipo à frente e a função predefinida certa. Diz também com que valor fica a variável. Cada uma das quatro funções, `abs`, `arredondar`, `truncar` e `raiz`, serve numa só alínea.

Exemplo do formato, com uma conta sem função: `int totalAPagar = quantidade * preco`; com `quantidade` a valer 3 e `preco` a valer 150 cêntimos, `totalAPagar` fica com 450.

a) A Rita tem 15,8 anos, guardados em `idadeExata`, do tipo `float`. Numa ficha de inscrição, a idade escreve-se em anos feitos. Guarda em `idade` a idade que a Rita escreve na ficha.

b) Numa pauta, as médias aparecem sem casas decimais: 14,6 aparece como 15, e 14,4 aparece como 14. A variável `mediaFinal`, do tipo `float`, vale `14.6`. Guarda em `notaDaPauta` o valor que aparece na pauta.

c) Numa loja com senhas, está a ser atendida a senha guardada em `senhaAtual`, do tipo `int`, que vale 42. Um cliente tem a senha guardada em `senhaCliente`, do tipo `int`, que vale 61. Guarda em `distancia` quantas senhas é preciso avançar de uma até à outra. A conta tem de dar o mesmo resultado se trocares as duas senhas de lugar.

d) Um tabuleiro de xadrez é quadrado e tem 64 casas ao todo, guardadas em `casas`, do tipo `int`. Guarda em `casasPorFila` quantas casas tem cada fila do tabuleiro.

Rever: [Funções predefinidas](../02-pseudocodigo.md#funções-predefinidas).

<details>
<summary>Pista</summary>

Para cada alínea, pergunta-te primeiro o que queres fazer ao número, por palavras tuas. Só depois procura, na tabela das funções do guia, a função que faz isso. Se uma função te parecer servir em duas alíneas, relê o que cada uma faz às casas decimais. Para o tipo da variável, vê na mesma tabela o tipo que a função devolve. Na alínea d), um tabuleiro quadrado tem tantas filas como casas em cada fila.

</details>

## Escrever algoritmos curtos

### Exercício 7: Os gostos de duas fotografias

Publicaste duas fotografias. Escreve um algoritmo que lê quantos gostos teve cada uma e mostra quantos tiveste ao todo. Com 48 e 35, mostra "Gostos: 83".

Rever: [Ler e escrever](../02-pseudocodigo.md#ler-e-escrever).

### Exercício 8: As poções

Uma poção dá 20 pontos de vida a um Pokémon ferido. Escreve um algoritmo, com esse número numa constante, que lê quantas poções tens e mostra quantos pontos de vida dão ao todo. Com 3 poções, mostra "Pontos de vida: 60".

Rever: [Constantes](../02-pseudocodigo.md#constantes).

### Exercício 9: A galeria do telemóvel

A galeria de um telemóvel mostra 4 fotografias em cada linha. Escreve um algoritmo, com esse número numa constante, que lê quantas fotografias há e mostra quantas linhas ficam cheias e quantas fotografias sobram. Com 30, ficam 7 linhas cheias e sobram 2. Diz também o que mostra com 20 e com 3.

Rever: [`div` e `resto`](../02-pseudocodigo.md#div-e-resto).

## Algoritmos com mais peças

### Exercício 10: O saco das bolas

Uma equipa de andebol leva as bolas para o treino, todas num só saco. Este algoritmo calcula quanto pesa o saco cheio:

```text
const PESO_DO_SACO_VAZIO = 200
Escreve: "Quantas bolas leva o saco? "
int bolas = ler valor
Escreve: "Quanto pesa cada bola, em gramas? "
int pesoPorBola = ler valor
int pesoTotal = bolas * pesoPorBola + PESO_DO_SACO_VAZIO
Escreve: "Peso total em gramas: ", pesoTotal
```

a) Faz o trace completo para 3 bolas de 450 gramas cada, com uma coluna por variável e uma para o ecrã.

b) Um colega escreveu a conta do peso assim:

```text
int pesoTotal = bolas * (pesoPorBola + PESO_DO_SACO_VAZIO)
```

Calcula o resultado da versão dele para as mesmas 3 bolas de 450 gramas.

c) Qual das duas versões está certa, a do algoritmo ou a do colega? Explica numa frase.

Rever: [Ler e escrever](../02-pseudocodigo.md#ler-e-escrever), [A ordem das operações](../02-pseudocodigo.md#a-ordem-das-operações), [A tabela de trace](../02-pseudocodigo.md#a-tabela-de-trace) e [O trace de três entradas](../02-pseudocodigo.md#o-trace-de-três-entradas).

<details>
<summary>Pista</summary>

O trace faz-se como o dos 30 doces, no exemplo guiado do guia. Na alínea b), faz primeiro a conta que está dentro dos parênteses. Na alínea c), faz as contas das duas versões para 2 bolas, e pensa em quantos sacos leva a equipa.

</details>

### Exercício 11: O sumo da festa

A tua turma vai fazer uma festa e compra o sumo em pacotes. Uma grade de 24 pacotes custa 1440 cêntimos, e um pacote solto custa 70. Dado o número de pacotes de que precisam, queremos saber quantas grades completas se compram, e quantos pacotes soltos além delas. Queremos saber também quanto se paga ao todo.

O contrato já está feito, para te concentrares no algoritmo:

| Pergunta | Resposta |
| --- | --- |
| Entradas | O número de pacotes de que a turma precisa, um inteiro igual ou maior do que zero |
| Saídas | O número de grades completas, o número de pacotes soltos, entre 0 e 23, e o total a pagar em cêntimos, os três inteiros |
| Restrições | Uma grade tem sempre 24 pacotes e custa 1440 cêntimos; um pacote solto custa 70 cêntimos |
| Condições | Não há caminhos alternativos: os passos são sempre os mesmos |

a) Escreve o algoritmo, com constantes para os três valores fixos. Se escreveres em frases, dá um nome a cada valor fixo e diz quanto vale.

b) Segue o teu algoritmo à mão, em rascunho, e preenche esta tabela para 100 e para 24 pacotes:

| Pacotes necessários | Grades | Pacotes soltos | Total a pagar, em cêntimos |
| ---: | ---: | ---: | ---: |
| 100 | | | |
| 24 | | | |

c) Escolhe uma terceira entrada que teste uma situação diferente das duas anteriores. Acrescenta-a à tabela e explica numa frase o que ela testa.

Rever: [A forma do pseudocódigo nas aulas](../02-pseudocodigo.md#a-forma-do-pseudocódigo-nas-aulas) e [Exemplo guiado: os doces do Pidgey](../02-pseudocodigo.md#exemplo-guiado-os-doces-do-pidgey).

<details>
<summary>Pista</summary>

Aqui também há uma quantidade, uma divisão inteira e um resto, como nos doces do Pidgey. A diferença é que no fim há um preço a calcular. Escreve primeiro só as grades e os soltos, e acrescenta o total depois de isso funcionar. Na alínea c), relê os três casos de teste do contrato do exemplo guiado. O que é que 100 e 24 já testam, e o que falta testar?

</details>

## Desafios

### Desafio 1: Trocar os valores de duas variáveis

O marcador de um jogo de basquetebol tem os pontos das duas equipas trocados:

```text
int pontosA = 12
int pontosB = 30
```

Escreve as instruções que trocam os valores das duas, de forma que no fim `pontosA` valha 30 e `pontosB` valha 12. Podes usar uma variável a mais, se precisares, com o tipo escrito na linha onde aparece pela primeira vez. Faz o trace da tua solução, desde as duas linhas acima, para mostrar que funciona.

Rever: [O valor antigo perde-se](../02-pseudocodigo.md#o-valor-antigo-perde-se).

<details>
<summary>Pista</summary>

Relê a troca que falha, no guia. Depois pensa no que farias com dois copos cheios, um de sumo e outro de água, se quisesses trocar os líquidos de copo.

</details>

### Desafio 2: O supermercado muda as grades

As grades do exercício 11 passam a ter 12 pacotes em vez de 24, e cada uma passa a custar 780 cêntimos. O pacote solto continua a custar 70 cêntimos.

a) Quantas linhas do teu pseudocódigo precisam de mudar? E se, em vez de constantes, tivesses escrito os números 24 e 1440 diretamente nas contas, quantos sítios terias de procurar e mudar?

b) Refaz a tabela de resultados para 100 pacotes com os valores novos.

c) Volta às grades antigas, de 24 pacotes a 1440 cêntimos. Há casos em que os pacotes soltos saem mais caros do que uma grade inteira, que ainda traz mais pacotes. Encontra um desses casos e mostra as contas. Com as grades novas, isso ainda pode acontecer? Justifica com contas.

Rever: [Constantes](../02-pseudocodigo.md#constantes).

### Desafio 3: O saco sem bolas

a) Qual é o resultado do algoritmo do exercício 10 para 0 bolas de 450 gramas? A conta está certa? E a resposta serve para alguma coisa? Explica.

b) `pesoTotal` é um peso, e mesmo assim nasce como `int`. Porque é que, neste algoritmo, isso não é um problema?

Rever: [Tipos de dados](../02-pseudocodigo.md#tipos-de-dados).

### Desafio 4: Os autocarros da visita de estudo

Os alunos de uma visita de estudo vão em autocarros, todos com a mesma capacidade. Queremos saber quantos autocarros ficam completamente cheios. Queremos saber também quantos alunos vão no último autocarro, o que não vai cheio, e quantos lugares livres ficam nesse autocarro.

a) Escreve o algoritmo completo. Decide se a capacidade é uma constante ou um dado que se lê, e justifica a decisão numa frase.

b) Escolhe três entradas que testem situações diferentes, explica numa frase porque escolheste cada uma, e faz a tabela de resultados.

c) Há pelo menos uma situação em que a fórmula dos lugares livres dá um resultado estranho. Descobre qual é e explica porque acontece. Não precisas de a resolver.

Rever: [Expressões aritméticas](../02-pseudocodigo.md#expressões-aritméticas) e [Exemplo guiado: os doces do Pidgey](../02-pseudocodigo.md#exemplo-guiado-os-doces-do-pidgey).

<details>
<summary>Pista</summary>

Na alínea c), experimenta os três tipos de caso de teste do exemplo guiado.

</details>

## Critérios de conclusão

- Escolhi o tipo de cada valor pelo que vou fazer com ele, e justifiquei.
- Nos traces, copiei em cada linha os valores da linha de cima e mudei só o que a instrução muda.
- Escrevi o tipo só na linha onde cada variável nasce, e reconheci as atribuições erradas.
- Calculei as expressões pela ordem das operações e escrevi o tipo de cada resultado.
- Usei cada função predefinida com o argumento entre parênteses e dei à variável o tipo que a função devolve.
- Os meus algoritmos leem os dados, fazem as contas e escrevem os resultados, e os valores fixos têm nome de constante.
- Os algoritmos dos exercícios 7 a 9 dão o que o enunciado diz, em todos os casos.
- Testei o algoritmo do exercício 11 com três entradas que testam coisas diferentes.
- Entrego as folhas com os exercícios 1 a 11.

![Rodapé](../../imagens/rodape.png)
