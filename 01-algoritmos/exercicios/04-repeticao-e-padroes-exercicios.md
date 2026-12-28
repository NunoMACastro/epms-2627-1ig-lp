![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Repetição e padrões

Praticas os ciclos, os cinco padrões e os arrays, pela ordem das três partes do guia. Os exercícios 1 a 19 são obrigatórios. Resolves em papel, em pseudocódigo ou em frases claras, que não deixem dúvidas. Para rever: o [guia do tema](../04-repeticao-e-padroes.md).

## Parte 1: Os ciclos

### Exercício 1: Seguir um ciclo já escrito

Tens 20 Poké Balls, as bolas com que se apanham os Pokémon. Em cada um dos próximos 3 dias, o jogo dá-te mais 15, e não gastas nenhuma. Este algoritmo mostra quantas tens no fim de cada dia:

```text
const BOLAS_INICIAIS = 20
const BOLAS_POR_DIA = 15
const NUMERO_DE_DIAS = 3
int bolas = BOLAS_INICIAIS
int dia = 1
Enquanto dia <= NUMERO_DE_DIAS
    bolas = bolas + BOLAS_POR_DIA
    Escreve: "Fim do dia ", dia, ": ", bolas, " bolas"
    dia = dia + 1
Escreve: "Total: ", bolas, " bolas"
```

A tabela de iterações já tem a primeira linha, para veres o formato. Só falta o número de bolas que aparece no ecrã:

| Teste | dia | bolas | Condição | Durante a iteração |
| --- | ---: | ---: | --- | --- |
| 1.º | 1 | 20 | `1 <= 3` dá `true` | escreve "Fim do dia 1: .......... bolas" |

a) Copia a tabela e completa-a, com uma linha por cada teste da condição, até ao teste que dá `false`.

b) Quantas iterações teve o ciclo? Quantas vezes foi testada a condição?

c) Que valores têm `dia` e `bolas` depois do ciclo? O que escreve a última instrução?

Rever: [O trace linha a linha do primeiro ciclo](../04-repeticao-e-padroes.md#o-trace-linha-a-linha-do-primeiro-ciclo) e [A tabela de iterações](../04-repeticao-e-padroes.md#a-tabela-de-iterações).

<details>
<summary>Pista</summary>

Cada linha da tabela mostra os valores no momento em que o algoritmo chega ao `Enquanto`, antes de o corpo se executar. Para o número que aparece no ecrã, faz primeiro o trace linha a linha da primeira iteração. Depois compara-o com a linha que já está feita.

</details>

### Exercício 2: Completar a peça que falta

A cada um destes três ciclos falta uma linha, marcada com pontos. Para cada um, escreve a linha e diz qual das três peças ela é.

a) Mostrar as faixas de um disco, da 1 à 4, com a constante `const NUMERO_DE_FAIXAS = 4`:

```text
..........
Enquanto faixa <= NUMERO_DE_FAIXAS
    Escreve: "Faixa ", faixa
    faixa = faixa + 1
```

b) Mostrar as jornadas de um torneio, da 1 à 5, com a constante `const ULTIMA_JORNADA = 5`:

```text
int jornada = 1
Enquanto ..........
    Escreve: "Jornada ", jornada
    jornada = jornada + 1
```

c) Mostrar os capítulos de manga que te faltam ler, do 101 ao 103, com as constantes `const PRIMEIRO_CAPITULO = 101` e `const ULTIMO_CAPITULO = 103`:

```text
int capitulo = PRIMEIRO_CAPITULO
Enquanto capitulo <= ULTIMO_CAPITULO
    Escreve: "Capítulo ", capitulo
    ..........
```

Rever: [As três peças de um ciclo](../04-repeticao-e-padroes.md#as-três-peças-de-um-ciclo).

<details>
<summary>Pista</summary>

Faz as três perguntas das peças a cada ciclo. A pergunta a que o fragmento não responde é a da peça que falta. Olha também para a margem dos pontos.

</details>

### Exercício 3: Os doces do Pidgey

Um Pidgey evolui, isto é, passa a um Pokémon mais forte, com 12 doces. Começas com 0, e cada Pidgey que apanhas dá-te 3. Escreve um algoritmo, com `Enquanto`, que mostra os doces depois de cada Pidgey, até chegares aos 12. No fim, escreve "O Pidgey pode evoluir". Antes dessa frase, aparecem 3, 6, 9 e 12.

Rever: [Enquanto: repetir enquanto a condição for verdadeira](../04-repeticao-e-padroes.md#enquanto-repetir-enquanto-a-condição-for-verdadeira) e o exercício 1.

<details>
<summary>Pista</summary>

Compara o primeiro número que deve aparecer com o valor com que começas. O que tem de acontecer entre um e o outro?

</details>

### Exercício 4: O desafio dos cinco dias

Um desafio das redes sociais dura 5 dias.

a) Escreve um algoritmo, com `Para`, que mostra "Dia 1", "Dia 2", e assim por diante, até "Dia 5". No fim, escreve "Desafio completo".

b) Reescreve a linha do `Para` na outra forma, com as três peças à vista.

Rever: [Para: a forma curta do ciclo contado](../04-repeticao-e-padroes.md#para-a-forma-curta-do-ciclo-contado) e [O Para com as três peças à vista](../04-repeticao-e-padroes.md#o-para-com-as-três-peças-à-vista).

### Exercício 5: Contar as voltas

a) Diz quantas iterações tem cada um destes três ciclos, e o que aparece no ecrã.

```text
Para i = 0, i < 4, i++
    Escreve: i
```

```text
Para i = 1, i <= 4, i++
    Escreve: i
```

```text
Para i = 5, i < 5, i++
    Escreve: i
```

b) O nível de um Pokémon diz quão forte ele é, e os pontos de vida, quanto aguenta num combate. Um Pokémon tem 50 pontos de vida no nível 1 e ganha 10 em cada nível que sobe. Este algoritmo devia mostrar a vida nos níveis 1, 2 e 3, mas nunca acaba:

```text
int nivel = 1
int vida = 50
Enquanto nivel <= 3
    Escreve: "Nível ", nivel, ": ", vida, " de vida"
    vida = vida + 10
```

Explica porquê, numa frase, e corrige-o acrescentando uma só linha.

Rever: [O Para com as três peças à vista](../04-repeticao-e-padroes.md#o-para-com-as-três-peças-à-vista) e [O ciclo que nunca acaba](../04-repeticao-e-padroes.md#o-ciclo-que-nunca-acaba).

## Parte 2: Os padrões

### Exercício 6: As boas séries

Num treino de basquetebol, fazes 3 séries de lançamentos, e escreves quantos cestos marcaste em cada uma. Uma série com mais de 5 cestos é uma boa série. O algoritmo conta as boas séries, e começa com estas constantes:

```text
const NUMERO_DE_SERIES = 3
const MARCA_A_BATER = 5
(as tuas instruções)
```

a) Escreve o resto do algoritmo. Usa um `Para`, com `serie` como variável de controlo, e as variáveis `cestos` e `boasSeries`, as duas `int`.

b) Quantas boas séries esperas com 5, 9 e 7 cestos? Faz a tabela de iterações, com colunas para `serie`, `cestos` e `boasSeries`, e confirma.

c) Se a linha que aumenta `boasSeries` ficasse alinhada com o `Se`, quantas boas séries dava o algoritmo? Explica numa frase.

Rever: [Padrão contador](../04-repeticao-e-padroes.md#padrão-contador).

<details>
<summary>Pista</summary>

Para a condição do `Se`, relê o que o guia diz logo a seguir à tabela do `ContarPorCurar`. Faz a mesma pergunta com a regra deste enunciado.

</details>

### Exercício 7: O dinheiro para a pizza

Três amigos juntam dinheiro para uma pizza, e cada um escreve quantos euros dá, sem cêntimos.

a) Escreve um algoritmo que lê os euros de cada um e mostra o total. Com 5, 3 e 4, mostra "Total: 12 euros".

b) Muda-o para mostrar também, depois de cada amigo, quanto dinheiro já se juntou. Escreve o que esperas ver com os mesmos valores, e confirma-o com a tabela de iterações.

c) Se a linha que mostra quanto já se juntou passasse para antes da soma, dentro do `Para`, que números apareciam depois de cada amigo?

Rever: [Padrão totalizador](../04-repeticao-e-padroes.md#padrão-totalizador).

### Exercício 8: Encontrar o erro

Uma música é curta se durar 2 minutos ou menos. Este algoritmo devia contar as músicas curtas de uma lista de 4. Com músicas de 3, 1, 2 e 5 minutos, dá um número errado:

```text
const NUMERO_DE_MUSICAS = 4
const LIMITE_DE_MINUTOS = 2
int curtas = 0
Para musica de 1 até NUMERO_DE_MUSICAS
    Escreve: "Minutos da música ", musica, "?"
    int minutos = ler valor
    Se minutos <= LIMITE_DE_MINUTOS
        curtas = curtas + minutos
Escreve: "Músicas curtas: ", curtas
```

a) Faz a tabela de iterações com esses quatro valores, com colunas para `musica`, `minutos` e `curtas`.

b) Escreve o relatório do erro, em três linhas:

- Caso: o que devia aparecer no ecrã e o que apareceu.
- Causa: a linha errada, o padrão que ela segue e o que devia seguir.
- Mudei: a linha, antes e depois, e o que o ecrã passa a mostrar.

Rever: [Padrão contador](../04-repeticao-e-padroes.md#padrão-contador) e [Padrão totalizador](../04-repeticao-e-padroes.md#padrão-totalizador).

<details>
<summary>Pista</summary>

Na tabela, vê quanto aumenta `curtas` em cada iteração em que o `Se` dá `true`.

</details>

### Exercício 9: A conta do bar

No bar da escola, nada é grátis. Escreves o preço de cada coisa que levas, em cêntimos, e 0 quando não queres mais nada. Escreve um algoritmo que mostra quanto pagas. Com 150, 80, 60 e 0, mostra "Total: 290 cêntimos". Segue-o com estes valores e, depois, com o 0 logo de início.

Rever: [Padrão sentinela](../04-repeticao-e-padroes.md#padrão-sentinela).

### Exercício 10: As moedas das missões

Num jogo online, cada missão dá pelo menos uma moeda, e não sabes quantas missões vais fazer. Escreves as moedas de cada uma, e 0 quando sais do jogo. Antes da primeira missão, já tinhas 60 moedas.

a) Que ciclo usas neste problema? E que ciclo usavas se escrevesses, logo no início, quantas missões ias fazer? Responde em duas frases, com a razão.

b) Escreve um algoritmo que mostra com quantas moedas ficas quando sais do jogo.

c) Escreve com quantas moedas esperas ficar em dois casos: com 40, 8 e 0, e com o 0 logo à primeira. Confirma cada um com a tabela de iterações.

Rever: [Escolher entre Enquanto e Para](../04-repeticao-e-padroes.md#escolher-entre-enquanto-e-para) e [Padrão sentinela](../04-repeticao-e-padroes.md#padrão-sentinela).

<details>
<summary>Pista</summary>

Experimenta a tua versão com os dois casos da alínea c). Sem missões, com quantas moedas tens de ficar? Vê em que linha entram as 60.

</details>

### Exercício 11: O barco dos golfinhos

Um barco com 20 lugares, todos livres, leva pessoas a ver golfinhos no mar. Cada reserva pode ter de 1 a 6 lugares.

a) Escreve um algoritmo que pede o número de lugares. Enquanto não servir, escreve uma mensagem com o intervalo aceite e pede outra vez. No fim, escreve a reserva, como em "Reserva feita: 3 lugares".

b) Acrescenta uma linha que mostra quantos lugares ficam livres no barco. Faz a tabela de iterações quando a pessoa escreve 0, depois 7 e depois 3, e escreve o que aparece no fim.

c) A pessoa escreve logo 6. Quantas iterações tem o ciclo, e o que aparece no ecrã?

Rever: [Padrão validação repetida](../04-repeticao-e-padroes.md#padrão-validação-repetida) e [O contrário de um intervalo](../03-decisoes-e-validacao.md#o-contrário-de-um-intervalo).

<details>
<summary>Pista</summary>

Escreve primeiro a condição do ciclo à parte, e experimenta-a com 0, 1, 6 e 7. O número de lugares livres tem de bater certo com os lugares que ficaram mesmo reservados.

</details>

### Exercício 12: As temporadas da série

Uma série tem 2 temporadas, com 3 episódios cada uma.

a) Escreve um algoritmo, com dois `Para`, um dentro do outro, que mostra todos os episódios, um por linha. A primeira linha é "Temporada 1, episódio 1", e a última é "Temporada 2, episódio 3".

b) Outra série tem 4 temporadas de 10 episódios. O que mudas no algoritmo, e quantas linhas aparecem no ecrã?

Rever: [Um ciclo dentro de outro](../04-repeticao-e-padroes.md#um-ciclo-dentro-de-outro).

### Exercício 13: O concurso de talentos

No concurso de talentos da escola, há 3 jurados, e cada um dá de 1 a 10 pontos.

a) Escreve um algoritmo que lê os pontos de cada jurado, e volta a pedi-los enquanto não forem de 1 a 10. No fim, mostra o total dos três.

b) Segue-o quando se escreve 8, 0, 11, 7 e 10. Faz uma tabela com uma linha por cada teste do ciclo de dentro. As colunas são o jurado, os pontos, a condição e o que acontece a seguir. O total é 25.

Rever: [Um ciclo dentro de outro](../04-repeticao-e-padroes.md#um-ciclo-dentro-de-outro), [Padrão validação repetida](../04-repeticao-e-padroes.md#padrão-validação-repetida) e [Padrão totalizador](../04-repeticao-e-padroes.md#padrão-totalizador).

<details>
<summary>Pista</summary>

Começa pelos pontos de um só jurado. Depois decide que linhas se repetem para cada um, e quais só se executam uma vez.

</details>

## Parte 3: Os arrays e a flag

### Exercício 14: Os níveis da equipa

Estes são os níveis dos quatro Pokémon da tua equipa:

```text
niveis = [12, 30, 7, 25]
```

a) Quanto valem `niveis[0]` e `niveis[3]`? E `niveis[4]`?

b) Escreve um algoritmo que mostra o nível de cada Pokémon, um por linha, de "Pokémon 1: nível 12" a "Pokémon 4: nível 25". Usa o `Para` com as três peças à vista.

Rever: [O índice de cada elemento](../04-repeticao-e-padroes.md#o-índice-de-cada-elemento) e [Percorrer um array com o índice](../04-repeticao-e-padroes.md#percorrer-um-array-com-o-índice).

### Exercício 15: Os golos do torneio

Uma equipa de futsal guardou num array os golos que marcou em cada jogo de um torneio:

```text
golos = [4, 0, 7, 0]
```

a) Escreve um algoritmo, com o `Para cada`, que soma os golos e mostra o total. Com este array, mostra "Golos: 11".

b) Muda-o para contar também, no mesmo ciclo, os jogos em que a equipa não marcou. Escreve o número que esperas, e confirma-o numa tabela com uma linha por iteração, com os valores no fim dela.

c) A equipa fez mais um jogo, e o array passou a `[4, 0, 7, 0, 3]`. Que linhas do teu algoritmo mudam, e que resultados dá?

Rever: [Percorrer um array com o para cada](../04-repeticao-e-padroes.md#percorrer-um-array-com-o-para-cada), [Padrão totalizador](../04-repeticao-e-padroes.md#padrão-totalizador) e [Padrão contador](../04-repeticao-e-padroes.md#padrão-contador).

### Exercício 16: Uma poção para quem precisa

Um array guarda a vida dos quatro Pokémon da tua equipa. Uma poção dá 20 pontos de vida. Os que têm menos de 80 recebem uma, e os outros ficam na mesma. Um colega escreveu este algoritmo:

```text
vidas = [25, 100, 60, 80]
Para cada vida em vidas
    Se vida < 80
        vida = vida + 20
Escreve: vidas[0], " ", vidas[1], " ", vidas[2], " ", vidas[3]
```

a) Reescreve-o com o `Para` e o índice, para as vidas mudarem mesmo no array, e diz o que o ecrã passa a mostrar.

b) Faz a tabela de iterações do teu `Para`, com `i`, a condição do `Se` e o array no fim de cada iteração.

Rever: [O para cada não muda o array](../04-repeticao-e-padroes.md#o-para-cada-não-muda-o-array) e [Percorrer um array com o índice](../04-repeticao-e-padroes.md#percorrer-um-array-com-o-índice).

<details>
<summary>Pista</summary>

A última linha do ciclo do colega muda a cópia ou o elemento? No teu algoritmo, escreve por extenso o que a condição compara quando `i` vale 0.

</details>

### Exercício 17: As mochilas do avião

Numa companhia aérea, uma mochila com mais de 10 kg paga. Quatro amigos pesaram as suas, em quilos:

```text
pesos = [3, 10, 12, 8]
```

a) Escreve um algoritmo, com uma flag, que diz se há alguma mochila que paga. Escreve "Há pelo menos uma mochila que paga" ou "Nenhuma mochila paga".

b) Escreve a resposta que esperas. Depois faz a tabela de iterações, com o peso, a condição do `Se` e a flag no fim de cada iteração.

c) Um colega pôs a linha que começa a flag em `false` dentro do ciclo, logo a seguir ao `Para cada`. O que responde o algoritmo dele com o mesmo array? Explica numa frase.

Rever: [Padrão flag](../04-repeticao-e-padroes.md#padrão-flag).

<details>
<summary>Pista</summary>

Antes de escreveres a condição, escreve ao lado de cada peso do array se essa mochila paga, pela regra do enunciado. Na alínea c), segue a flag do colega peso a peso.

</details>

### Exercício 18: Quatro Poké Balls

Encontras um Pokémon raro, que pode escapar da bola, e só tens 4 Poké Balls. Depois de cada lançamento, escreves 1 se o apanhaste e 0 se ele escapou. Escreve um algoritmo que para quando apanhas o Pokémon ou quando acabam as bolas. No fim, escreve "Apanhaste o Pokémon" ou "O Pokémon fugiu". Segue-o com 0, 0 e 1, com quatro zeros, e com 0, 0, 0 e 1.

Rever: [Um ciclo com duas maneiras de acabar](../04-repeticao-e-padroes.md#um-ciclo-com-duas-maneiras-de-acabar).

<details>
<summary>Pista</summary>

Escreve por palavras quando é que o algoritmo para. A condição do `Enquanto` é o contrário.

</details>

### Exercício 19: O desafio dos 30 quilómetros

Queremos um algoritmo para um desafio de bicicleta: juntar 30 quilómetros em 5 dias, no máximo. No fim de cada dia, escreves os quilómetros que fizeste, um número inteiro, que pode ser 0. O desafio acaba assim que chegas aos 30, ou ao fim do 5.º dia. Se conseguiste, o algoritmo escreve em quantos dias. Se não, escreve quantos quilómetros faltaram.

a) Escreve o contrato: as entradas, as saídas, as restrições e as condições.

b) Escreve o algoritmo. O ciclo, os padrões e os nomes são escolha tua.

c) Segue o teu algoritmo com estes três casos. No primeiro, faz a tabela de iterações.

| Quilómetros de cada dia | No ecrã |
| --- | --- |
| 9, 12, 10 | Conseguiste em 3 dias |
| 5, 6, 0, 7, 6 | Faltaram 6 quilómetros |
| 10, 5, 5, 4, 6 | Conseguiste em 5 dias |

Rever: [Parte 2: Os padrões](../04-repeticao-e-padroes.md#parte-2-os-padrões), [Parte 3: Os arrays e a flag](../04-repeticao-e-padroes.md#parte-3-os-arrays-e-a-flag) e [O contrato](../04-repeticao-e-padroes.md#o-contrato).

<details>
<summary>Pista</summary>

O que é preciso saber no fim do 3.º dia para decidir se há um 4.º? É isso que o algoritmo tem de ir guardando.

</details>

## Desafios

O 3 faz-se com a Parte 1 do guia, o 1 e o 4 com a Parte 2, e o 2 com a Parte 3.

### Desafio 1: Contar as tentativas inválidas

Volta ao teu algoritmo do exercício 11.

a) Acrescenta um contador das tentativas inválidas, e mostra o seu valor no fim. Diz com que valor começa, e se o aumento fica antes, dentro ou depois do ciclo.

b) Refaz a tabela de iterações com 0, 7 e 3, agora com uma coluna para o contador.

c) Qual é o menor número de vezes que se pode ler o número de lugares neste algoritmo? E o maior? Responde numa frase.

Rever: [Padrão contador](../04-repeticao-e-padroes.md#padrão-contador) e [Padrão validação repetida](../04-repeticao-e-padroes.md#padrão-validação-repetida).

<details>
<summary>Pista</summary>

Repara que cada iteração do ciclo só acontece porque o valor lido foi inválido.

</details>

### Desafio 2: Três tentativas no máximo

Volta ao exercício 11 e muda uma só restrição: a pessoa passa a ter no máximo 3 tentativas, contando com a primeira. Se a terceira também for inválida, o algoritmo não pede mais nenhum valor e escreve "Reserva cancelada: foram usadas as 3 tentativas.". Se uma das três for válida, escreve a reserva e os lugares livres, como antes.

a) O ciclo pode agora terminar por duas razões. Diz quais são e escreve a condição do ciclo. Como mistura `e` com `ou`, usa parênteses para mostrar o que se avalia primeiro.

b) Escreve a parte do algoritmo que decide, depois do ciclo, que mensagem aparece. Há uma forma de decidir que parece certa e falha num dos casos da alínea c).

c) Monta a tabela de casos esperados. Tem de ter um valor válido à primeira, um válido só à terceira tentativa, três inválidos e um extremo do intervalo. No caso dos três inválidos, confirma com a tabela de iterações que a leitura se executa exatamente 3 vezes.

Rever: [Padrão validação repetida](../04-repeticao-e-padroes.md#padrão-validação-repetida), [Um ciclo com duas maneiras de acabar](../04-repeticao-e-padroes.md#um-ciclo-com-duas-maneiras-de-acabar) e [Misturar `e` e `ou`](../03-decisoes-e-validacao.md#misturar-e-e-ou).

<details>
<summary>Pista</summary>

Se fizeste o desafio 1, já contas as tentativas. Depois do ciclo, qual das duas razões de paragem aconteceu?

</details>

### Desafio 3: As casas do lado esquerdo

Numa rua, as casas têm os números de 1 a 8, e as de número ímpar ficam do lado esquerdo. Este algoritmo devia escrever, por ordem, os números das casas do lado esquerdo:

```text
const ULTIMA_CASA = 8
int casa = 1
Enquanto casa != ULTIMA_CASA
    Escreve: "Casa ", casa
    casa = casa + 2
```

a) Faz a tabela de iterações até ao 6.º teste.

b) O ciclo termina? Olha para os valores que `casa` vai tomando, e explica porque é que a condição nunca chega a ser falsa.

c) Corrige o algoritmo mudando uma só linha. Diz quantas iterações tem a versão corrigida e com que valor fica `casa` depois do ciclo.

d) Constrói-se mais uma casa, a 9, e a constante passa a 9. A tua correção escreve todas as casas do lado esquerdo, incluindo a 9? Se não escrever, encontra outra correção que funcione com 8 e com 9.

Rever: [O ciclo que nunca acaba](../04-repeticao-e-padroes.md#o-ciclo-que-nunca-acaba).

<details>
<summary>Pista</summary>

Escreve só a coluna `casa`, lado a lado. Que tipo de números são todos, e que tipo de número é o 8?

</details>

### Desafio 4: Quando o 0 é um dado verdadeiro

A Marta escreve quantos comentários teve cada publicação que fez, uma de cada vez, e não sabe à partida quantas são. Uma publicação sem comentários também conta. No fim, o algoritmo mostra quantas publicações foram, o total de comentários e a média de comentários por publicação.

a) Explica porque é que, neste problema, o 0 não pode ser a sentinela. Escolhe outro valor, e justifica a escolha numa frase.

b) Escreve o algoritmo. A média pode ter parte decimal, e por isso calcula-se com `/` e guarda-se numa variável `float`.

c) O que deve o algoritmo mostrar se a Marta escrever logo a sentinela? Explica porque é que, nesse caso, não se pode calcular a média, e corrige o teu algoritmo se for preciso.

d) Escreve o resultado que esperas com 3, 0, 5, 2 e a sentinela, e faz a tabela de iterações.

Rever: [Padrão sentinela](../04-repeticao-e-padroes.md#padrão-sentinela).

<details>
<summary>Pista</summary>

Que números nunca podem ser um número de comentários?

</details>

## Critérios de conclusão

- Em cada tabela de iterações, as linhas mostram o estado no momento do teste, e a última é a do teste que dá `false`. Nas do `Para cada` e na do exercício 16, há uma linha por iteração, com os valores no fim dela.
- Quando o enunciado o pede, escrevi o resultado esperado antes de fazer a tabela.
- Em cada ciclo que escrevi, sei dizer com que valor começa, em que situação continua e o que muda em cada iteração.
- Os meus contadores, totalizadores e flags começam antes do ciclo e leem-se depois dele.
- Nos ciclos com sentinela, ela nunca é tratada como um dado, e testei o caso de zero voltas.
- Nas validações, a condição do ciclo descreve o valor inválido, e testei um valor válido à primeira.
- Quando percorro um array pelo índice, o último índice que uso é o número de elementos menos 1.
- Nos exercícios 18 e 19, o algoritmo para por qualquer das duas razões, e a mensagem do fim está certa em todos os casos.
- Entrego a folha com os exercícios 1 a 19.

![Rodapé](../../imagens/rodape.png)
