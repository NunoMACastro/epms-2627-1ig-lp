![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Decisões e validação

Praticas as condições e as seleções, desde o `Se` sozinho até um algoritmo que valida o que lê e decide. Os exercícios 1 a 13 são obrigatórios. Trabalhas em papel, e escreves os algoritmos em pseudocódigo ou em frases claras, que digam os limites e o que acontece em cada caso. Os limites podem ir em constantes ou escritos na condição. Até ao exercício 9, os valores lidos fazem sempre sentido, e não se validam. Seguir um algoritmo com vários valores é escrever uma linha por valor, com o que dá cada condição e o que aparece no ecrã. Para rever: o [guia do tema](../03-decisoes-e-validacao.md).

## Comparar e decidir

### Exercício 1: Calcular comparações

Uma pizza chegou cortada em 6 fatias, e à mesa são 6 pessoas. `fatias` vale 6, `pessoas` vale 6 e `resposta` vale `"N"`, a resposta à pergunta "Queres molho picante? (S/N)".

Nas alíneas a) a d), escreve a comparação com os valores no lugar das variáveis, e o resultado, `true` ou `false`. Por exemplo, `fatias > 0` fica `6 > 0`, que dá `true`.

a) `pessoas <= fatias`

b) `pessoas < fatias`

c) `fatias != 0`

d) `resposta == "S"`

e) As alíneas a) e b) deram resultados diferentes. Com `fatias` a valer 6, há outros valores de `pessoas` que também as façam discordar? Experimenta pelo menos três, abaixo e acima de 6, e explica o que descobriste.

Rever: [Operadores de comparação](../03-decisoes-e-validacao.md#operadores-de-comparação) e [Fronteiras e casos de teste](../03-decisoes-e-validacao.md#fronteiras-e-casos-de-teste).

<details>
<summary>Pista</summary>

Lê cada operador por palavras antes de calcular. O `<` lê-se "é menor do que", e o `<=` lê-se "é menor ou igual a". Na alínea d), compara os dois textos carácter a carácter. Na alínea e), experimenta um valor abaixo de 6 e um valor acima.

</details>

### Exercício 2: O comboio

Escreve um algoritmo que lê quantos minutos faltam para o comboio e escreve "Despacha-te" quando faltam menos de 10. Com 10 ou mais, não escreve nada. Segue-o com 9, 10 e 11.

Rever: [Seleção simples](../03-decisoes-e-validacao.md#seleção-simples).

### Exercício 3: A fase seguinte

Num torneio de voleibol, passa à fase seguinte a equipa que tem pelo menos 6 pontos. Escreve um algoritmo que lê os pontos de uma equipa e escreve "Passa à fase seguinte" ou "Fica pelo caminho". Segue-o com 5, 6 e 7.

Rever: [Seleção composta](../03-decisoes-e-validacao.md#seleção-composta).

### Exercício 4: A poção

Uma poção dá 20 pontos de vida a um Pokémon, mas a vida nunca passa do máximo, que neste é 50. Escreve um algoritmo que lê a vida do Pokémon e mostra com quanta vida fica depois da poção. Com 10 fica com 30, com 30 fica com 50, e com 45 fica com 50.

Rever: [Um bloco que muda uma variável](../03-decisoes-e-validacao.md#um-bloco-que-muda-uma-variável).

<details>
<summary>Pista</summary>

Faz primeiro as contas dos três casos à mão. Em qual deles a soma não serve?

</details>

## Mais do que dois caminhos

### Exercício 5: As evoluções do Charmander

O Charmander é um Pokémon que evolui duas vezes: passa a Charmeleon no nível 16 e a Charizard no nível 36. Este algoritmo lê o nível e escreve o nome:

```text
Escreve: "Nível? "
int nivel = ler valor
Se nivel < 16
    Escreve: "Charmander"
Senão se nivel < 36
    Escreve: "Charmeleon"
Senão
    Escreve: "Charizard"
```

a) Que nome aparece com cada um destes níveis: 5, 15, 16, 35, 36 e 80?

b) Com o nível 5, a condição do `Senão se` também é verdadeira. Porque é que não aparece "Charmeleon"?

Rever: [Seleção encadeada](../03-decisoes-e-validacao.md#seleção-encadeada).

<details>
<summary>Pista</summary>

Para cada nível, começa na primeira condição e desce, uma de cada vez.

</details>

### Exercício 6: O tempo de ecrã

No fim do dia, um telemóvel mostra uma cor conforme os minutos de ecrã. Com menos de 60, é "Verde". De 60 a 179, é "Amarelo". Com 180 ou mais, é "Vermelho". Escreve um algoritmo que lê os minutos e escreve a cor. Segue-o com 59, 60, 179 e 180.

Rever: [Seleção encadeada](../03-decisoes-e-validacao.md#seleção-encadeada).

## Duas perguntas numa condição

### Exercício 7: Juntar condições com `e`, `ou` e `não`

Copia as duas tabelas para a folha e preenche-as. A primeira linha da alínea a) já está feita.

a) À noite, só vês um episódio se já tiveres feito os trabalhos de casa e se ele couber no tempo que tens. Hoje, `tempoLivre` vale 20 minutos. `trabalhosFeitos` é do tipo `bool`, e a condição é `trabalhosFeitos e duracao <= tempoLivre`.

| trabalhosFeitos | duracao | `duracao <= tempoLivre` | `trabalhosFeitos e duracao <= tempoLivre` |
| --- | ---: | --- | --- |
| `true` | 18 | `18 <= 20` dá `true` | `true e true` dá `true` |
| `true` | 25 | | |
| `false` | 18 | | |
| `false` | 25 | | |

b) Uma música entra na tua lista se tiver menos de 3 minutos ou se for da tua banda preferida. `bandaPreferida` é do tipo `bool`, e a condição é `minutos < 3 ou bandaPreferida`.

| minutos | bandaPreferida | `minutos < 3` | `minutos < 3 ou bandaPreferida` |
| ---: | --- | --- | --- |
| 2 | `false` | | |
| 5 | `false` | | |
| 5 | `true` | | |
| 2 | `true` | | |

c) Queres um aviso quando o episódio não cabe no tempo que tens, e a condição é `não (duracao <= tempoLivre)`. Calcula-a com `duracao` a valer 25 e a valer 20. Depois escreve-a sem `não`, e confirma que dá os mesmos dois resultados.

Rever: [Operador `e`](../03-decisoes-e-validacao.md#operador-e), [Operador `ou`](../03-decisoes-e-validacao.md#operador-ou) e [Operador `não`](../03-decisoes-e-validacao.md#operador-não).

<details>
<summary>Pista</summary>

Escreve primeiro o resultado da comparação, na terceira coluna. Depois procura, na tabela de verdade do guia, a linha com os mesmos dois valores. Na alínea c), calcula primeiro o que está dentro dos parênteses.

</details>

### Exercício 8: O bilhete do concerto

Num concerto, paga bilhete reduzido quem for estudante ou tiver menos de 12 anos. Escreve um algoritmo que lê a idade e se a pessoa é estudante, com "S" ou "N", e escreve "Bilhete reduzido" ou "Bilhete normal". Segue-o com 11 e "N", com 12 e "N", e com 30 e "S".

Rever: [Operador `ou`](../03-decisoes-e-validacao.md#operador-ou) e, para comparar textos, [Operadores de comparação](../03-decisoes-e-validacao.md#operadores-de-comparação).

## Intervalos e validação

### Exercício 9: De palavras para condições

Escreve cada caso de teste com o resultado da condição, como "150: true".

a) Uma publicação aparece nas tendências quando tem mais de 100 comentários. Variável: `comentarios`. Escreve a condição e os três casos de teste do limite. Quais deles são os casos de fronteira?

b) O passe júnior dos autocarros é para quem tem pelo menos 6 anos e menos de 13. Variável: `idade`, em anos completos. Escreve a condição e os seis casos de teste, três por cada limite.

c) Escreve, sem usar `não`, a condição de quem não pode ter o passe júnior. Confirma que dá sempre o contrário da alínea b), nos mesmos seis casos.

d) Um jogo anuncia: "quem jogar entre 10 e 20 dias este mês ganha uma skin", um aspeto novo para a personagem. A frase não chega para escrever a condição. Escreve a pergunta que farias a quem fez a regra.

Rever: [Intervalos](../03-decisoes-e-validacao.md#intervalos), [O contrário de um intervalo](../03-decisoes-e-validacao.md#o-contrário-de-um-intervalo) e [Fronteiras e casos de teste](../03-decisoes-e-validacao.md#fronteiras-e-casos-de-teste).

<details>
<summary>Pista</summary>

Desenha uma reta pequena para cada regra e marca os valores que a regra aceita. Em cada limite, lê a regra com o próprio número: quem tem 13 anos tem "menos de 13"? Para a alínea c), marca na reta os valores que ficam de fora, e pergunta-te que comparações os descrevem.

</details>

### Exercício 10: A camisola

Na equipa de basquetebol da escola, as camisolas têm números de 1 a 99. Escreve um algoritmo que lê o número que um jogador quer e escreve "Número aceite" ou "Número inválido". Segue-o com 0, 1, 2, 98, 99 e 100.

Rever: [Validar os dados antes de os usar](../03-decisoes-e-validacao.md#validar-os-dados-antes-de-os-usar).

## Tudo junto

### Exercício 11: A poção certa

Há três poções, umas mais fortes do que outras. Se faltarem até 20 pontos de vida a um Pokémon, chega a Poção. Se faltarem mais de 20 e até 60, é preciso a Super Poção. Com mais de 60, é preciso a Hiper Poção. Este algoritmo devia dizer qual usar, mas tem um erro:

```text
Escreve: "Quantos pontos de vida faltam? "
int faltam = ler valor
Se faltam > 20
    Escreve: "Super Poção"
Senão se faltam > 60
    Escreve: "Hiper Poção"
Senão
    Escreve: "Poção"
```

Encontra o erro, corrige-o e escreve o relatório em três linhas:

- o caso: um valor que mostra o erro, o que devia aparecer e o que aparece;
- a causa;
- o que mudaste, antes e depois.

Rever: [Seleção encadeada](../03-decisoes-e-validacao.md#seleção-encadeada) e [Fronteiras e casos de teste](../03-decisoes-e-validacao.md#fronteiras-e-casos-de-teste).

<details>
<summary>Pista</summary>

Escreve primeiro o que o enunciado manda para um valor de cada lado de cada limite. Só depois segue o algoritmo com esses valores, e compara.

</details>

### Exercício 12: Planear a entrada no teleférico

> Um teleférico leva pessoas ao cimo de uma montanha, em várias viagens. Antes de deixar entrar um grupo, o funcionário escreve quantos lugares livres há e, depois, quantas pessoas tem o grupo. O grupo entra se tiver pelo menos 1 pessoa e não ultrapassar os lugares livres. Com menos de 1 pessoa, o algoritmo escreve "Número inválido". Se o grupo ultrapassar os lugares livres, escreve "Grupo recusado: não cabe". Nos outros casos, escreve "Grupo aceite". O número de lugares livres é sempre um inteiro igual ou maior do que zero, e por isso não se valida.

Aqui planeias o algoritmo, que escreves no exercício 13.

a) Desenha a reta do número de pessoas do grupo, com 40 lugares livres. Marca as regiões, a resposta de cada uma e as fronteiras.

b) Desenha a árvore de casos, com a condição de cada pergunta.

c) Constrói a tabela de casos esperados para 40 lugares livres, com os três casos de cada limite. Junta um sétimo caso, com o teleférico cheio: 0 lugares livres e um grupo de 1 pessoa.

Rever: [A reta com as regiões](../03-decisoes-e-validacao.md#a-reta-com-as-regiões), [Validar os dados antes de os usar](../03-decisoes-e-validacao.md#validar-os-dados-antes-de-os-usar) e [A árvore de casos e a tabela de casos esperados](../03-decisoes-e-validacao.md#a-árvore-de-casos-e-a-tabela-de-casos-esperados).

<details>
<summary>Pista</summary>

Um dos sítios onde a resposta muda depende de um valor que o funcionário escreve. Experimenta desenhar a reta também para 25 lugares livres, e vê o que muda. Para a árvore, sublinha no enunciado as mensagens que o algoritmo pode escrever. Depois compara com a [árvore da nota](../03-decisoes-e-validacao.md#a-árvore-da-nota): porque é que lá as duas regiões inválidas foram parar à mesma ponta?

</details>

### Exercício 13: Escrever o algoritmo do teleférico

a) Escreve o algoritmo do exercício 12, a partir da tua árvore. O número mínimo de pessoas de um grupo é uma constante.

b) Segue o teu algoritmo com estes quatro casos e completa a tabela. Se uma condição não chegar a ser avaliada, escreve isso.

| Lugares livres | Pessoas | 1.ª condição | 2.ª condição | Ramo executado | Mensagem |
| ---: | ---: | --- | --- | --- | --- |
| 40 | 0 | | | | |
| 40 | 40 | | | | |
| 40 | 41 | | | | |
| 0 | 1 | | | | |

Se uma mensagem não for a que previste no exercício 12, encontra a condição errada e corrige-a.

Rever: [O pseudocódigo](../03-decisoes-e-validacao.md#o-pseudocódigo) e [O trace dos casos de fronteira](../03-decisoes-e-validacao.md#o-trace-dos-casos-de-fronteira).

<details>
<summary>Pista</summary>

Cada pergunta da tua árvore é uma condição da cadeia, pela mesma ordem. Cada ponta é um ramo, com a sua mensagem recuada por baixo.

</details>

## Desafios

### Desafio 1: Uma regra nova de cada vez

Cada alínea muda uma regra ao problema do teleférico, e parte do teu algoritmo do exercício 13, e não da alínea anterior.

a) O teleférico passa a levar só grupos de 5 pessoas ou mais. Um grupo mais pequeno recebe "Número inválido". Que linhas do teu algoritmo mudam? Que casos mudam, saem ou entram na tua tabela? O que acontece a um grupo de 5 pessoas quando há 3 lugares livres?

b) O teleférico tem 60 lugares, e o funcionário pode enganar-se nos lugares livres. O algoritmo passa a validá-los: têm de estar entre 0 e 60, inclusive. Se não estiverem, escreve "Lugares inválidos". Onde entra a nova condição na cadeia, e porquê? Encontra um par de valores que mostre o que corre mal se a puseres no sítio errado. Se os lugares e as pessoas estiverem os dois errados, que mensagem aparece? Justifica a escolha.

c) Um grupo que não caiba todo passa a dividir-se: entram as pessoas que couberem, e as outras esperam pela viagem seguinte. O algoritmo escreve "Entram ", o número das que entram, ", esperam " e o número das que esperam. Escreve a nova versão e testa-a com o teleférico cheio e um grupo de 5 pessoas. A mensagem faz sentido? Se não fizer, o que mudavas?

Rever: [Validar os dados antes de os usar](../03-decisoes-e-validacao.md#validar-os-dados-antes-de-os-usar), [Seleção encadeada](../03-decisoes-e-validacao.md#seleção-encadeada) e, para a mensagem com contas da alínea c), [Ler e escrever](../02-pseudocodigo.md#ler-e-escrever), no guia 02.

### Desafio 2: O contrário de uma condição com `e` ou com `ou`

a) Cada Pokémon tem um tipo, como fogo, água ou planta. Num treino, só entram os de fogo ou os de água: `tipo == "fogo" ou tipo == "água"`. Escreve, sem usar `não`, a condição de um Pokémon que não entra no treino.

b) Um Pokémon combate se estiver no nível 20 ou acima e se ainda tiver vida: `nivel >= 20 e vida > 0`. Escreve, sem usar `não`, a condição de um Pokémon que não combate.

c) Confirma as duas respostas com valores. Na alínea a), com `tipo` a valer `"água"` e a valer `"planta"`. Na alínea b), com nível 20 e 30 de vida, com nível 20 e 0 de vida, e com nível 19 e 30 de vida. Em cada caso, a condição original e a tua têm de dar resultados opostos.

Rever: [Operador `não`](../03-decisoes-e-validacao.md#operador-não) e [O contrário de um intervalo](../03-decisoes-e-validacao.md#o-contrário-de-um-intervalo).

<details>
<summary>Pista</summary>

Se na alínea a) escreveste `tipo != "fogo" ou tipo != "água"`, calcula-a com o tipo água. Dá o contrário da original?

</details>

### Desafio 3: Limites que a frase não diz

a) Um Pokémon entra no torneio dos médios quando o nível tem dois algarismos. Variável: `nivel`, um inteiro a partir de 1. A frase não diz nenhum número. Descobre os dois limites e explica numa frase como chegaste a eles.

b) Escreve a condição de um Pokémon do torneio dos médios e os seis casos de teste, cada um com o resultado da condição.

c) Volta à regra da skin, na alínea d) do exercício 9. Há quatro respostas possíveis à tua pergunta, conforme o 10 e o 20 contem ou não. Para cada uma, escreve a condição que usarias.

Rever: [Intervalos](../03-decisoes-e-validacao.md#intervalos) e [Fronteiras e casos de teste](../03-decisoes-e-validacao.md#fronteiras-e-casos-de-teste).

<details>
<summary>Pista</summary>

Na alínea a), qual é o menor número que se escreve com dois algarismos? E o maior?

</details>

### Desafio 4: Quatro versões do mesmo algoritmo

> Uma aplicação entrega comida em casa. Os pedidos de valor inferior a 1500 cêntimos pagam a entrega. A partir de 1500 cêntimos, inclusive, a entrega é grátis. O valor do pedido é um número inteiro de cêntimos e tem de ser maior do que zero. Se não for, o algoritmo escreve "Valor inválido". As outras duas mensagens são "Paga entrega" e "Entrega grátis".

a) Antes de leres as versões, constrói a tabela de casos esperados deste problema, com os três casos de cada limite.

Quatro alunos escreveram quatro versões do algoritmo. Pode haver versões certas e versões erradas. Todas começam com estas três linhas, e a seleção de cada versão vem logo a seguir:

```text
const LIMITE_ENTREGA_GRATIS = 1500
Escreve: "Valor do pedido em cêntimos? "
int valorPedido = ler valor
```

Versão A:

```text
Se valorPedido < 0
    Escreve: "Valor inválido"
Senão se valorPedido < LIMITE_ENTREGA_GRATIS
    Escreve: "Paga entrega"
Senão
    Escreve: "Entrega grátis"
```

Versão B:

```text
Se valorPedido <= 0
    Escreve: "Valor inválido"
Senão se valorPedido < LIMITE_ENTREGA_GRATIS
    Escreve: "Paga entrega"
Senão se valorPedido > LIMITE_ENTREGA_GRATIS
    Escreve: "Entrega grátis"
```

Versão C:

```text
Se valorPedido >= LIMITE_ENTREGA_GRATIS
    Escreve: "Entrega grátis"
Senão se valorPedido <= 0
    Escreve: "Valor inválido"
Senão
    Escreve: "Paga entrega"
```

Versão D:

```text
Se valorPedido <= 0
    Escreve: "Valor inválido"
Senão se não (valorPedido > LIMITE_ENTREGA_GRATIS)
    Escreve: "Paga entrega"
Senão
    Escreve: "Entrega grátis"
```

b) Segue cada versão com os casos da tua tabela e diz se está certa ou errada. Se estiver errada, indica uma entrada que o mostre, o que a versão escreve, o que devia escrever e a condição responsável.

c) Uma das versões não segue o conselho do guia de pôr a validação em primeiro lugar. Está errada por causa disso? Justifica com os casos que testaste, e explica porque é que o conselho do guia continua a ser bom.

Rever: [Fronteiras e casos de teste](../03-decisoes-e-validacao.md#fronteiras-e-casos-de-teste), [Condições que não se sobrepõem e que cobrem todos os casos](../03-decisoes-e-validacao.md#condições-que-não-se-sobrepõem-e-que-cobrem-todos-os-casos) e [A validação vem primeiro](../03-decisoes-e-validacao.md#a-validação-vem-primeiro).

<details>
<summary>Pista</summary>

Não tentes adivinhar o erro a olhar para o código. Segue cada versão com todos os casos da tua tabela e compara o resultado com o esperado, linha a linha. Para a versão D, escreve a condição sem o `não`, com a tabela das contrárias do guia, antes de a seguires.

</details>

## Critérios de conclusão

- Calculei cada condição com os valores substituídos, e cada parte antes de as juntar com `e` ou com `ou`.
- Os algoritmos dos exercícios 2, 3, 4, 6, 8 e 10 dão o que o enunciado pede em todos os casos.
- Escrevi os intervalos com `e` e o contrário deles com `ou`, com cada limite do lado que a regra diz.
- Assinalei a regra ambígua em vez de adivinhar os limites.
- O relatório do exercício 11 tem o caso, a causa e o que mudei, antes e depois.
- Fiz a reta, a árvore de casos e a tabela de casos esperados antes do algoritmo do teleférico, que começa pela validação.
- Segui o algoritmo do teleférico com os quatro casos, e cada um chegou, por um só ramo, à mensagem esperada.
- Entrego a folha com os exercícios 1 a 13.

![Rodapé](../../imagens/rodape.png)
