![Cabeçalho](../imagens/cabecalho.png)

# Testar, depurar e melhorar

Neste guia, testas os teus algoritmos com casos escolhidos antes de os executar e, quando um caso falha, encontras a causa com um método. Contas os passos para comparar duas versões de um algoritmo e escreves as primeiras funções. Os exemplos são de um jogo de Pokémon, as criaturas que se apanham com umas bolas, as Poké Balls.

Usa a tabela de casos esperados do tema 03 e a tabela de iterações e os padrões do tema 04. Rever: [Fronteiras e casos de teste](03-decisoes-e-validacao.md#fronteiras-e-casos-de-teste), [A árvore de casos e a tabela de casos esperados](03-decisoes-e-validacao.md#a-árvore-de-casos-e-a-tabela-de-casos-esperados), [A tabela de iterações](04-repeticao-e-padroes.md#a-tabela-de-iterações) e [Padrão sentinela](04-repeticao-e-padroes.md#padrão-sentinela). Para praticar: [ficha de exercícios](exercicios/05-testar-depurar-e-melhorar-exercicios.md) e os projetos guiados [Duelo de dados](projetos-guiados/05-projeto-1-duelo-de-dados.md) e [Adivinha o número](projetos-guiados/05-projeto-2-adivinha-o-numero.md).

## Neste guia

1. [Parte 1: Testar](#parte-1-testar)
2. [Parte 2: Depurar](#parte-2-depurar)
3. [Parte 3: Contar passos e melhorar](#parte-3-contar-passos-e-melhorar)
4. [Parte 4: Escrever e chamar funções](#parte-4-escrever-e-chamar-funções)
5. [Parte 5: Seguir e testar uma função](#parte-5-seguir-e-testar-uma-função)
6. [Exemplo guiado: as Poké Balls da mochila](#exemplo-guiado-as-poké-balls-da-mochila)

## Parte 1: Testar

### Um algoritmo que parece certo ainda não está provado

Quando escreves um algoritmo, tens na cabeça um caso concreto, como uma mochila com 30 Poké Balls. Fazes o trace com esse caso, o resultado bate certo, e apetece dar o trabalho por acabado.

Esse trace só prova que o algoritmo funciona para aquele caso. No guia 03, a classificação com `nota > LIMIAR_POSITIVA` acertava no 9 e no 11 e errava no 10. Rever: [Limiar sem o igual](03-decisoes-e-validacao.md#limiar-sem-o-igual).

Um algoritmo assim executa até ao fim e escreve uma resposta, sem nenhum aviso. Num **erro de lógica**, o algoritmo faz o que está escrito, mas o que está escrito não é o que se queria.

Para apanhar estes erros, testa-se o algoritmo com casos escolhidos de propósito. Quando um caso falha, procura-se a causa e corrige-se. A isto chama-se **depurar**.

### Testar é comparar o obtido com o esperado

No guia 02, um caso de teste era uma entrada com o resultado calculado à mão, antes de executar o algoritmo. Rever: [O contrato](02-pseudocodigo.md#o-contrato). Esse resultado é o **resultado esperado**: o que o algoritmo deve dar com aquela entrada, segundo o contrato. O que o algoritmo dá quando o executas é o **resultado obtido**.

Testar é executar o algoritmo com a entrada de um caso e comparar o obtido com o esperado. Se forem iguais, o teste passou. Se forem diferentes, há um erro num de dois sítios: no algoritmo, ou no resultado esperado, se te enganaste a calculá-lo.

O pseudocódigo não corre num computador, e por isso executar um algoritmo é fazer o trace à mão. Um teste que falha é útil: mostra o erro no papel, antes de ele chegar a um jogo a sério.

### O resultado esperado decide-se antes de executar

O resultado esperado escreve-se antes de executar, a partir do enunciado, como na tabela de casos esperados do guia 03. Rever: [A árvore de casos e a tabela de casos esperados](03-decisoes-e-validacao.md#a-árvore-de-casos-e-a-tabela-de-casos-esperados). Um resultado copiado do algoritmo concorda sempre com o obtido, mesmo quando os dois estão errados.

Às vezes, o enunciado não diz o resultado de um caso, como o de uma quantidade que fica exatamente no limite. É uma ambiguidade, como as do guia 01. Rever: [Instruções ambíguas](01-do-problema-ao-algoritmo.md#instruções-ambíguas). Decide-se, escreve-se a decisão no contrato, e só depois se escreve o resultado esperado.

### Casos normais, de fronteira e inválidos

Uma loja do jogo vende poções, que dão vida a um Pokémon ferido. Quem compra 10 ou mais de uma vez leva mais uma de oferta. O algoritmo lê a quantidade e escreve "Com oferta" ou "Sem oferta". Pelo guia 03, uma fronteira é o sítio entre dois valores vizinhos onde a resposta muda. Aqui, está entre o 9 e o 10. Rever: [A reta com as regiões](03-decisoes-e-validacao.md#a-reta-com-as-regiões).

Os casos de teste são de três tipos, e cada tipo apanha erros diferentes:

| Tipo | O que é | Exemplo | Que erro apanha |
| --- | --- | --- | --- |
| Normal | A entrada típica, em que pensaste ao escrever o algoritmo | Uma compra de 25 poções | Os erros que estragam quase todas as entradas, como uma atualização esquecida. Um erro num limite passa-lhe ao lado |
| De fronteira | Um valor encostado a uma fronteira, de um lado ou do outro | O 9 e o 10 | Um `>` no lugar de um `>=`, que só se nota no 10 |
| Inválido | Uma entrada que o contrato não aceita | Uma quantidade negativa | Uma validação que falta ou está no sítio errado |

Os casos normais e os de fronteira vêm do guia 01, e o **caso inválido** é o que a validação do guia 03 recusava. Com ele, o algoritmo tem de fazer o que o contrato diz: escrever uma mensagem, ignorá-lo ou voltar a pedi-lo.

A validação também tem uma fronteira. Se só se compra a partir de 1 poção, ela está entre o 0 e o 1. O 0 é de dois tipos ao mesmo tempo: está encostado à fronteira e é inválido.

O guia 03 manda testar três valores por cada limite: o de baixo, o próprio limite e o de cima. No limite 10, são o 9, o 10 e o 11. O 11 já não está encostado à fronteira, e por isso é um caso normal. Se a tabela já tiver outro caso normal dessa região, como o 25, o 11 pode faltar.

Num ciclo, juntam-se os casos do guia 04: o de zero voltas, um com uma iteração e um com várias. Juntam-se também as fronteiras das decisões que estão lá dentro. Rever: [O ciclo que nunca começa](04-repeticao-e-padroes.md#o-ciclo-que-nunca-começa). O de zero voltas é o de fronteira, porque está encostado ao sítio onde o ciclo começa a trabalhar. Com ele, só se executa o que está antes e depois do ciclo, e apanha-se uma variável que só recebe valor lá dentro. O caso com várias iterações apanha o que só corre mal quando uma iteração usa o que a anterior deixou.

### Duas maneiras de escolher casos

Há duas perguntas para escolher os casos, e fazem-se as duas, por esta ordem:

| Antes de haver algoritmo | Com o algoritmo escrito |
| --- | --- |
| Olha-se só para o contrato: que entradas permite, onde estão os limites, que entradas são inválidas? | Olha-se para o algoritmo: há algum ramo de um `Se` por onde nenhum caso passa? Há algum ciclo sem o caso de zero voltas? |
| Como ainda não há algoritmo, não herdas os esquecimentos de quem o escreveu | Um ramo que nenhum caso executou não tem nenhuma prova de estar certo |

Quando a segunda pergunta encontra um ramo sem caso, acrescenta-se um caso que passe por ele.

### A tabela de casos esperados

No guia 03, a tabela tinha, em cada linha, uma entrada de teste, o resultado esperado e a razão da escolha. Aqui ganha uma coluna com o tipo de caso, que mostra de relance se falta algum tipo. Depois de executar, acrescentam-se mais duas: o resultado obtido e se o teste passou.

Na loja das poções, com menos de 1 poção o algoritmo escreve "Quantidade inválida". Antes de haver algoritmo, a tabela fica assim:

| N.º | Tipo | Poções | Resultado esperado | Porque foi escolhido |
| ---: | --- | ---: | --- | --- |
| 1 | normal | 25 | Com oferta | Uma compra grande típica |
| 2 | fronteira | 9 | Sem oferta | Logo abaixo do limite 10 |
| 3 | fronteira | 10 | Com oferta | O limite 10, que o enunciado diz ter oferta |
| 4 | normal | 11 | Com oferta | Logo acima do limite 10 |
| 5 | fronteira e inválido | 0 | Quantidade inválida | Logo abaixo do limite 1 |
| 6 | fronteira | 1 | Sem oferta | O limite 1, a primeira quantidade válida |
| 7 | normal | 2 | Sem oferta | Logo acima do limite 1 |
| 8 | inválido | -4 | Quantidade inválida | Um engano típico a escrever |

Cada limite, o 10 e o 1, tem os seus três casos.

Com a Parte 1, já podes fazer os [exercícios 1 e 2 da ficha](exercicios/05-testar-depurar-e-melhorar-exercicios.md#testar).

## Parte 2: Depurar

### Depurar com método

Quando um teste falha, sabes que há um erro, mas não sabes onde. Mudar uma linha ao acaso e ver se passa às vezes resulta, mas por sorte, e muitas vezes troca um erro por outro. Depura-se em cinco passos, sempre pela mesma ordem:

1. Observar e reproduzir o erro. Escreve o caso que falhou, o resultado esperado e o obtido, e diz que saída está errada. Depois procura o **caso mínimo**, o caso mais pequeno que ainda mostra o mesmo erro. Se o erro aparece com três compras, experimenta com uma, porque um caso mais pequeno dá um trace mais curto.
2. Formular uma hipótese, uma explicação possível para o erro, numa frase que os valores podem confirmar ou desmentir. "O contador volta a zero em cada iteração" é uma hipótese. "Está tudo mal" não é, porque não diz onde procurar.
3. Verificar a hipótese com o trace. Faz o trace do caso mínimo e procura a primeira linha onde uma variável fica com um valor que não devia ter. Se a hipótese cair, já sabes onde o erro não está, e formulas outra com o que o trace mostrou.
4. Corrigir a causa. Muda a instrução que produz o erro, uma de cada vez. Se mudares três linhas e o teste passar, não sabes qual era o erro, nem se as outras duas estragaram outra coisa.
5. Voltar a testar tudo. Executa outra vez a tabela inteira, e não só o caso que falhou.

O quinto passo chama-se **teste de regressão**. Regredir é andar para trás, e o teste confirma que a correção não fez o algoritmo voltar atrás em nada do que já fazia bem.

<details>
<summary>Para ires mais longe: porque se diz bug</summary>

Em inglês, um erro num programa chama-se *bug*, que quer dizer inseto. A palavra já se usava em engenharia no século XIX, e ficou famosa em 1947, na Universidade de Harvard. Os operadores de um dos primeiros computadores encontraram uma traça presa numa das peças da máquina e colaram-na no livro de registo. Encontrar e corrigir erros diz-se, por isso, *debugging*.

</details>

### Quatro erros que vais encontrar muitas vezes

Há quatro erros que aparecem vezes sem conta nos algoritmos com decisões e ciclos, e cada um tem um nome. Com o nome, a hipótese formula-se depressa. Estes três apareceram nos guias 03 e 04:

| Erro | O que se vê | A causa | O caso que o mostra | Rever |
| --- | --- | --- | --- | --- |
| Fronteira mal posta | O limite recebe a resposta do lado errado: na loja, 10 poções ficam sem oferta | Uma comparação sem o igual, ou com o igual a mais, como `>` onde devia estar `>=` | O próprio limite | [Limiar sem o igual](03-decisoes-e-validacao.md#limiar-sem-o-igual) |
| Atualização esquecida | Se a variável está na condição do ciclo, o ciclo nunca acaba; se não está, fica parada num valor antigo | Falta a instrução que muda a variável, como a leitura do fim do corpo | Um caso com pelo menos uma iteração; o de zero voltas não o mostra | [O ciclo que nunca acaba](04-repeticao-e-padroes.md#o-ciclo-que-nunca-acaba) |
| Inicialização no sítio errado | O contador ou o totalizador fica só com o valor da última iteração | A linha que o põe a zero está dentro do ciclo, e repete-se em cada iteração | Um caso com várias iterações; com zero voltas, a variável fica sem valor | [Padrão totalizador](04-repeticao-e-padroes.md#padrão-totalizador) |

#### Ramo em falta

Um **ramo em falta** é uma situação que o enunciado prevê e para a qual o algoritmo não tem caminho. Quando o teu Pokémon ganha um combate, recebe pontos de experiência, que o fazem subir de nível. Um adversário de nível 30 ou mais dá 400 pontos, e os outros dão 100:

```text
const NIVEL_FORTE = 30
const PONTOS_FORTE = 400
const PONTOS_NORMAL = 100
Escreve: "Nível do adversário? "
int nivel = ler valor
Se nivel >= NIVEL_FORTE
    int pontos = PONTOS_FORTE
Escreve: "Pontos ganhos: ", pontos
```

Com o nível 35, aparece "Pontos ganhos: 400", e o teste passa. Com o 12, a condição é falsa, e `pontos` chega ao `Escreve:` sem valor. Falta o ramo `Senão`, para todos os adversários abaixo do nível 30:

```text
const NIVEL_FORTE = 30
const PONTOS_FORTE = 400
const PONTOS_NORMAL = 100
Escreve: "Nível do adversário? "
int nivel = ler valor
int pontos = 0
Se nivel >= NIVEL_FORTE
    pontos = PONTOS_FORTE
Senão
    pontos = PONTOS_NORMAL
Escreve: "Pontos ganhos: ", pontos
```

A linha `int pontos = 0`, antes do `Se`, fica num sítio por onde passam todos os caminhos. Por isso, `pontos` existe sempre que se chega ao fim. Depois, cada ramo dá-lhe o valor do seu caso. Com o nível 12, são 100 pontos, e com o 30, o próprio limite, são 400.

Um ramo em falta também pode ser uma validação que não existe. A entrada inválida segue então por um caminho que não era o dela.

### Corrigir a causa e não o sintoma

Quando um teste falha, o que vês é o **sintoma**: o sítio onde o erro aparece, quase sempre uma saída errada. A **causa** é a instrução que produz o erro.

A tentação é emendar o algoritmo onde o número aparece, com uma conta no fim que o acerte. O caso que falhou passa a dar certo, e a causa fica onde estava, pronta a aparecer noutro caso.

Antes de corrigir, pergunta: esta alteração explica porque é que o valor ficou errado, ou só o acerta no fim? Se só o acerta no fim, é uma correção do sintoma.

Com a Parte 2, já podes fazer os [exercícios 3 e 4](exercicios/05-testar-depurar-e-melhorar-exercicios.md#depurar).

## Parte 3: Contar passos e melhorar

### Contar passos

Duas versões de um algoritmo podem dar os mesmos resultados com mais ou menos trabalho. Para as comparar, contam-se os **passos** de cada uma, sempre com a mesma regra:

- conta um passo cada `Escreve:` e cada atribuição executada, também as leituras e as linhas onde uma variável nasce com valor, como `int total = 0`;
- conta também um passo cada vez que se avalia a condição de um `Se`, de um `Senão se` ou de um `Enquanto`;
- a última avaliação do `Enquanto`, a que dá falso, também conta;
- as linhas `const` e o `Senão` não contam, porque não fazem trabalho durante a execução, e também não têm linha no trace.

Assim, os passos são as linhas de um trace linha a linha, sem a linha "antes de começar". Num algoritmo com um ciclo, conta-se por partes: antes do ciclo, as iterações, a última avaliação da condição e depois do ciclo. Se houver um `Se` lá dentro, contam-se à parte as iterações que vão por cada ramo. Multiplica-se cada tipo pelas vezes que acontece, e soma-se. As contagens usam o `Enquanto`, porque o `Para` faz o teste e a atualização sem linhas próprias.

No guia 02, calculavas com `div` e `resto` quantas evoluções se fazem com os doces de um Pokémon, o Pidgey. Evoluir é passar a um Pokémon mais forte, e cada evolução gasta 12 doces. Rever: [`div` e `resto`](02-pseudocodigo.md#div-e-resto). Quem não conhecesse estes operadores podia tirar 12 doces de cada vez, enquanto houvesse pelo menos 12:

```text
const DOCES_POR_EVOLUCAO = 12
Escreve: "Quantos doces tens? "
int doces = ler valor
int evolucoes = 0
int docesQueSobram = doces
Enquanto docesQueSobram >= DOCES_POR_EVOLUCAO
    evolucoes = evolucoes + 1
    docesQueSobram = docesQueSobram - DOCES_POR_EVOLUCAO
Escreve: "Evoluções que podes fazer: ", evolucoes
Escreve: "Doces que sobram: ", docesQueSobram
```

A versão com as contas:

```text
const DOCES_POR_EVOLUCAO = 12
Escreve: "Quantos doces tens? "
int doces = ler valor
int evolucoes = doces div DOCES_POR_EVOLUCAO
int docesQueSobram = doces resto DOCES_POR_EVOLUCAO
Escreve: "Evoluções que podes fazer: ", evolucoes
Escreve: "Doces que sobram: ", docesQueSobram
```

Com 30 doces, a versão com o ciclo conta-se assim:

| Parte | Passos |
| --- | ---: |
| Antes do ciclo: o `Escreve:`, a leitura e as duas atribuições | 4 |
| 2 iterações, cada uma com a condição e duas atribuições | 2 × 3 = 6 |
| A última avaliação da condição, `6 >= 12`, que dá falso | 1 |
| Depois do ciclo: os dois `Escreve:` | 2 |
| Total | 13 |

A versão com as contas faz sempre 6. As duas, com outras quantidades:

| Doces | Evoluções | Doces que sobram | Passos com o ciclo | Passos com as contas |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 0 | 0 | 7 | 6 |
| 11 | 0 | 11 | 7 | 6 |
| 12 | 1 | 0 | 10 | 6 |
| 30 | 2 | 6 | 13 | 6 |
| 120 | 10 | 0 | 37 | 6 |
| 1200 | 100 | 0 | 307 | 6 |

A versão com o ciclo gasta 3 passos por cada evolução, e por isso trabalha mais quantos mais doces houver. A versão com as contas faz 6 passos com 12 doces ou com 12 mil.

### Melhorar um algoritmo sem mudar o que ele faz

Trocar o ciclo dos doces pelas contas é uma melhoria: o algoritmo faz o mesmo com menos passos. A regra de uma melhoria é que o algoritmo novo faz exatamente o mesmo que o antigo. Dois algoritmos são **equivalentes** quando, para todas as entradas que o contrato aceita, escrevem exatamente o mesmo no ecrã.

A equivalência mostra-se pelos testes e por uma explicação, e são precisos os dois. Na tabela dos doces, as colunas "Evoluções" e "Doces que sobram" valem para as duas versões em todos os casos. A explicação diz porque é que vai ser sempre assim. Tirar 12 de cada vez e contar quantas vezes se tirou é a definição de `div`, e o que sobra é o `resto`. Os testes só cobrem os casos testados, e a explicação cobre os outros.

Uma "melhoria" que muda um resultado é um erro novo. Por isso, só se melhora um algoritmo que já passa em todos os testes, e depois da melhoria volta-se a executar a tabela inteira.

Há três maneiras simples de fazer menos passos. A primeira é trocar um ciclo por uma conta, como nos doces. A segunda é tirar do ciclo uma conta que só interessa no fim. Em vez de somar um preço em cada iteração, multiplica-se uma vez, depois do ciclo. A terceira é não voltar a perguntar o que já se sabe, com a regra da cadeia do guia 03. Rever: [Seleção encadeada](03-decisoes-e-validacao.md#seleção-encadeada).

Uma melhoria também deixa menos sítios onde errar. Uma linha que deixa de existir já não pode ter um erro, nem ser esquecida numa correção.

Com a Parte 3, já podes fazer os [exercícios 5 a 7](exercicios/05-testar-depurar-e-melhorar-exercicios.md#contar-passos-e-melhorar).

## Parte 4: Escrever e chamar funções

### Funções: dar nome a uma parte do algoritmo

Ao fim de um dia de jogo, queres saber o que tens na mochila: poções, Poké Balls e antídotos, que curam um Pokémon envenenado. Para cada objeto, o algoritmo escreve a quantidade e, se tiveres menos de 10, lembra-te de arranjar mais:

```text
const QUANTIDADE_MINIMA = 10
Escreve: "Quantas poções? "
int pocoes = ler valor
Escreve: "Quantas Poké Balls? "
int bolas = ler valor
Escreve: "Quantos antídotos? "
int antidotos = ler valor
Escreve: "Quantidade de poções: ", pocoes
Se pocoes < QUANTIDADE_MINIMA
    Escreve: "Arranja mais poções"
Escreve: "Quantidade de Poké Balls: ", bolas
Se bolas < QUANTIDADE_MINIMA
    Escreve: "Arranja mais Poké Balls"
Escreve: "Quantidade de antídotos: ", antidotos
Se antidotos < QUANTIDADE_MINIMA
    Escreve: "Arranja mais antídotos"
```

Com 12 poções, 7 Poké Balls e 25 antídotos, o algoritmo escreve as três quantidades e só pede mais Poké Balls. Está certo, mas as últimas nove linhas são três blocos que fazem o mesmo trabalho. De um bloco para o outro, mudam só o nome do objeto e a variável com a quantidade.

Um bloco repetido copia também os erros: uma fronteira mal posta no primeiro bloco ficava em três sítios. E uma mudança, como passar a mensagem a "Compra mais", faz-se três vezes. Esquecer uma é um erro novo, que só aparece num dos objetos.

A solução é escrever o bloco uma só vez, dar-lhe um nome e usá-lo três vezes. Uma **função** é um bloco de instruções com nome, escrito uma vez e usado sempre que for preciso. Num livro de receitas, o molho de tomate está numa página. As receitas da massa e da pizza dizem só "junta o molho da página 12".

### Escrever uma função

Na forma das aulas, uma função escreve-se assim:

```text
Função nome(parametro1, parametro2)
    instruções da função
```

A primeira linha é o **cabeçalho**. Tem a palavra `Função`, com maiúscula, como `Se` e `Enquanto`, o nome da função e, entre parênteses, os **parâmetros**, separados por vírgulas. Os parâmetros são os nomes que a função dá aos valores que vai receber, e escrevem-se sem tipo.

Por baixo do cabeçalho, quatro espaços para dentro, fica o corpo da função, como o corpo de um ciclo. Nenhuma palavra fecha a função: a primeira linha que volta à margem já não lhe pertence.

A função mais simples não recebe nada, e os parênteses escrevem-se vazios:

```text
Função escreveCabecalho()
    Escreve: "A tua mochila"
    Escreve: "Objetos ao fim do dia"
```

O nome segue as regras dos nomes das variáveis e diz o que a função faz, de preferência com um verbo, como `escreveCabecalho` ou `mostraObjeto`. Num algoritmo com funções, as constantes vêm primeiro, depois as funções e, no fim, a parte que as usa.

### Chamar uma função

Escrever uma função não a executa. A função fica à espera, como a receita do molho no livro. Para a executar, é preciso **chamar** a função: escrever o seu nome, com os parênteses, numa linha. A parte do algoritmo que faz as chamadas é o **algoritmo principal**, e começa na primeira linha encostada à margem depois da última função. Prevê o que aparece no ecrã, e por que ordem:

```text
Função escreveCabecalho()
    Escreve: "A tua mochila"
    Escreve: "Objetos ao fim do dia"

escreveCabecalho()
Escreve: "Fim da lista"
```

As três primeiras linhas só definem a função, e por isso a primeira instrução executada é a chamada. O algoritmo entra na função e escreve "A tua mochila" e "Objetos ao fim do dia". Depois volta à linha a seguir à chamada, que escreve "Fim da lista". Com duas chamadas, o ecrã ficava com cinco linhas, e sem nenhuma, só com "Fim da lista".

As funções predefinidas do guia 02, como `arredondar`, devolvem um valor, que se usa numa conta ou se guarda numa variável. As funções deste guia não devolvem nada: fazem um trabalho, que aqui é escrever no ecrã. Por isso, a chamada fica sozinha numa linha, e não do lado direito de um `=`.

### Parâmetros e argumentos

A função `escreveCabecalho` escreve sempre o mesmo. Com um parâmetro, passa a fazer o mesmo trabalho com um valor que muda, como o dia:

```text
Função escreveCabecalho(dia)
    Escreve: "A tua mochila"
    Escreve: "Objetos ao fim de ", dia
```

A chamada `escreveCabecalho("sábado")` põe "sábado" no parâmetro `dia`, e a segunda linha do ecrã é "Objetos ao fim de sábado". Com `escreveCabecalho("domingo")`, é "Objetos ao fim de domingo". O valor que se dá numa chamada é o argumento. É a palavra que o guia 02 usou para o valor de uma função predefinida, como o 2.5 em `arredondar(2.5)`. Rever: [Funções predefinidas](02-pseudocodigo.md#funções-predefinidas).

Nos três blocos da mochila mudam duas coisas, o nome do objeto e a quantidade. Por isso, a função que os substitui tem dois parâmetros:

```text
const QUANTIDADE_MINIMA = 10

Função mostraObjeto(objeto, quantidade)
    Escreve: "Quantidade de ", objeto, ": ", quantidade
    Se quantidade < QUANTIDADE_MINIMA
        Escreve: "Arranja mais ", objeto
```

O corpo é um dos blocos repetidos, com o parâmetro `objeto` onde estava o nome do objeto e o parâmetro `quantidade` onde estava a variável. É sempre assim que se escolhem os parâmetros. Comparam-se os blocos linha a linha. O que muda de um para o outro passa a parâmetro, e o que é igual fica dentro da função.

A chamada dá um argumento a cada parâmetro, como em `mostraObjeto("Poké Balls", 7)`:

```mermaid
graph LR
    A1["argumento: Poké Balls"] --> P1["parâmetro: objeto"]
    A2["argumento: 7"] --> P2["parâmetro: quantidade"]
```

O parâmetro é o nome que está no cabeçalho, e escreve-se uma vez. O argumento é o valor que esse nome recebe, e muda de chamada para chamada. Um argumento pode ser uma variável do algoritmo principal: em `mostraObjeto("Poké Balls", bolas)`, o parâmetro `quantidade` recebe o valor que `bolas` tiver nesse momento.

Com a Parte 4, já podes fazer os [exercícios 9 e 10](exercicios/05-testar-depurar-e-melhorar-exercicios.md#escrever-e-usar-funções).

## Parte 5: Seguir e testar uma função

### O que acontece numa chamada

Uma chamada executa-se em três fases, por esta ordem:

1. Os argumentos passam para os parâmetros pela ordem, e não pelo nome. O primeiro argumento vai para o primeiro parâmetro, e o segundo para o segundo.
2. O algoritmo entra na função e executa o corpo, de cima para baixo. Um `Se` ou um ciclo lá dentro funcionam como sempre.
3. Quando o corpo acaba, o algoritmo volta ao principal e continua na linha a seguir à chamada.

Nada passa de uma chamada para a seguinte. Na chamada seguinte, os parâmetros recebem valores novos.

Por causa da primeira fase, trocar os argumentos muda o resultado, sem nenhum aviso. Esta função escreve quantas evoluções podes fazer com os teus doces. O segundo parâmetro diz quantos gasta cada evolução, porque o número muda de Pokémon para Pokémon:

```text
Função escreveEvolucoes(doces, docesPorEvolucao)
    int evolucoes = doces div docesPorEvolucao
    int docesQueSobram = doces resto docesPorEvolucao
    Escreve: "Evoluções que podes fazer: ", evolucoes
    Escreve: "Doces que sobram: ", docesQueSobram
```

| Chamada | `doces` | `docesPorEvolucao` | O que escreve |
| --- | ---: | ---: | --- |
| `escreveEvolucoes(30, 12)` | 30 | 12 | Evoluções que podes fazer: 2<br>Doces que sobram: 6 |
| `escreveEvolucoes(12, 30)` | 12 | 30 | Evoluções que podes fazer: 0<br>Doces que sobram: 12 |

Quando um resultado não faz sentido, como 0 evoluções com 30 doces, compara a chamada com o cabeçalho, argumento a argumento.

### O trace de uma chamada

Com a função, o algoritmo da mochila fica assim:

```text
const QUANTIDADE_MINIMA = 10

Função mostraObjeto(objeto, quantidade)
    Escreve: "Quantidade de ", objeto, ": ", quantidade
    Se quantidade < QUANTIDADE_MINIMA
        Escreve: "Arranja mais ", objeto

Escreve: "Quantas poções? "
int pocoes = ler valor
Escreve: "Quantas Poké Balls? "
int bolas = ler valor
Escreve: "Quantos antídotos? "
int antidotos = ler valor
mostraObjeto("poções", pocoes)
mostraObjeto("Poké Balls", bolas)
mostraObjeto("antídotos", antidotos)
```

Os textos `"poções"`, `"Poké Balls"` e `"antídotos"` vão entre aspas, porque são o que aparece no ecrã. As variáveis `pocoes`, `bolas` e `antidotos` vão sem aspas, porque o que interessa é o valor delas.

A linha `const` e as linhas da função não fazem nada até haver uma chamada. Com 12 poções, 7 Poké Balls e 25 antídotos, a execução segue esta ordem:

```mermaid
graph LR
    P["Passos 1 a 6<br>lê 12, 7 e 25"] --> C1["Passo 7: chamada 1<br>poções, 12<br>escreve 1 linha"]
    C1 --> C2["Passo 8: chamada 2<br>Poké Balls, 7<br>escreve 2 linhas"]
    C2 --> C3["Passo 9: chamada 3<br>antídotos, 25<br>escreve 1 linha"]
```

Os passos 1 a 6 são as três perguntas e as três leituras. Cada chamada é um passo do principal, e no trace tem uma tabela própria, com os parâmetros. A chamada 2:

| Passo | Instrução executada | objeto | quantidade | Condição e resultado | Ecrã |
| ---: | --- | --- | ---: | --- | --- |
| 0 | os argumentos passam para os parâmetros | Poké Balls | 7 | nenhuma | nada |
| 1 | `Escreve: "Quantidade de ", objeto, ": ", quantidade` | Poké Balls | 7 | nenhuma | Quantidade de Poké Balls: 7 |
| 2 | `Se quantidade < QUANTIDADE_MINIMA` | Poké Balls | 7 | `7 < 10` dá `true` | nada |
| 3 | `Escreve: "Arranja mais ", objeto` | Poké Balls | 7 | nenhuma | Arranja mais Poké Balls |

Na linha 0, os parâmetros já têm os argumentos, porque a primeira fase acontece antes da primeira linha do corpo. Depois do passo 3, o corpo acabou, e o algoritmo continua no passo 9 do principal. Na chamada 1, `quantidade` recebe 12, `12 < 10` dá `false`, e a chamada escreve uma só linha.

### As variáveis da função são da função

Os parâmetros e as variáveis que nascem dentro de uma função só existem enquanto a chamada dura. Chamam-se **variáveis locais** da função. Por isso, a tabela da chamada não tem as colunas `pocoes`, `bolas` e `antidotos`.

Uma variável com o mesmo nome dentro e fora da função são duas variáveis diferentes, e mexer numa não mexe na outra. Com a função `escreveEvolucoes`, prevê o número da última linha do ecrã:

```text
int evolucoes = 5
escreveEvolucoes(30, 12)
Escreve: "Evoluções que já fizeste: ", evolucoes
```

O ecrã fica assim:

```text
Evoluções que podes fazer: 2
Doces que sobram: 6
Evoluções que já fizeste: 5
```

As duas variáveis `evolucoes`, lado a lado:

| Momento | `evolucoes` do principal | `evolucoes` da função |
| --- | ---: | ---: |
| Depois de `int evolucoes = 5` | 5 | não existe |
| Dentro da chamada `escreveEvolucoes(30, 12)` | 5 | 2 |
| Depois da chamada | 5 | já não existe |

A da função nasce com `30 div 12`, que dá 2, e desaparece quando a chamada acaba. A última linha escreve a do algoritmo principal, que nunca deixou de valer 5.

Daqui sai uma regra das aulas. Dentro de uma função só existem as suas variáveis locais, com os parâmetros incluídos, e as constantes, que valem em todo o algoritmo. Tudo o resto, a função recebe-o pelos parâmetros.

O engano mais comum é escrever `pocoes` em vez de `quantidade` no corpo de `mostraObjeto`, porque a função nasceu do bloco das poções. Dentro da chamada não existe nenhuma variável `pocoes`, e o algoritmo para nessa linha, logo na primeira chamada.

### Testar uma função sozinha

Uma função tem um contrato próprio, mais pequeno do que o do problema, escrito em três linhas ao lado dela. O de `mostraObjeto` é este:

- recebe: o nome do objeto, um texto, e a quantidade na mochila, um inteiro igual ou maior do que zero, por esta ordem;
- escreve: uma linha com a quantidade e, se ela for menor do que `QUANTIDADE_MINIMA`, uma segunda linha a lembrar que é preciso arranjar mais;
- exemplo: `mostraObjeto("Poké Balls", 7)` escreve "Quantidade de Poké Balls: 7" e "Arranja mais Poké Balls".

Com o contrato, a função testa-se antes de se juntar ao resto, com uma tabela de casos esperados escrita antes de executar. As entradas são os argumentos, e o resultado esperado é o que a função escreve:

| N.º | Tipo | Argumentos | Ecrã esperado | Porque foi escolhido |
| ---: | --- | --- | --- | --- |
| 1 | normal | `"poções"`, 25 | Quantidade de poções: 25 | Um objeto de que há muitos |
| 2 | fronteira | `"Poké Balls"`, 10 | Quantidade de Poké Balls: 10 | O limite, que não está abaixo de 10 |
| 3 | fronteira | `"Poké Balls"`, 9 | Quantidade de Poké Balls: 9<br>Arranja mais Poké Balls | Logo abaixo do limite |
| 4 | fronteira | `"antídotos"`, 0 | Quantidade de antídotos: 0<br>Arranja mais antídotos | Um objeto que acabou, a menor quantidade que o contrato aceita |

Para executar um caso, basta um algoritmo principal de uma linha, só com a chamada, como `mostraObjeto("Poké Balls", 10)`, e o trace dessa chamada.

É a decomposição do guia 01 levada até ao fim: cada parte é uma função com o seu contrato, testada com poucos casos. Se depois o algoritmo completo falhar, procura primeiro nas chamadas: nos argumentos, na ordem ou no sítio de cada uma.

### Trocar uma repetição por uma função

Passar o algoritmo da mochila dos três blocos para a função é uma melhoria, e por isso as duas versões têm de ser equivalentes. Pelos testes, escrevem o mesmo ecrã. Com 12 poções, 7 Poké Balls e 25 antídotos, escrevem estas quatro linhas depois das três perguntas:

```text
Quantidade de poções: 12
Quantidade de Poké Balls: 7
Arranja mais Poké Balls
Quantidade de antídotos: 25
```

Com 10 poções, 9 Poké Balls e 0 antídotos, que estão nas fronteiras, escrevem as mesmas cinco linhas:

```text
Quantidade de poções: 10
Quantidade de Poké Balls: 9
Arranja mais Poké Balls
Quantidade de antídotos: 0
Arranja mais antídotos
```

A explicação é que cada chamada executa as três linhas do bloco que substituiu, com `objeto` e `quantidade` a valerem o que estava nesse bloco. E as chamadas estão pela ordem dos blocos.

Esta melhoria não poupa passos ao algoritmo. Ganha-se outra coisa: a mensagem "Arranja mais" e a condição `quantidade < QUANTIDADE_MINIMA` ficam num só sítio. Uma mudança faz-se uma vez, e a tabela de casos da função testa-as para os três objetos.

Com a Parte 5, já podes fazer os [exercícios 11 a 15](exercicios/05-testar-depurar-e-melhorar-exercicios.md#escrever-e-usar-funções).

## Exemplo guiado: as Poké Balls da mochila

### O enunciado

> Um jogador quer saber quantas Poké Balls gasta num dia de jogo. De manhã, escreve quantas tem na mochila. Depois, de cada vez que vai apanhar Pokémon, escreve quantas bolas quer lançar. Quando para de jogar, escreve 0.
>
> Um lançamento só é aceite se houver bolas que cheguem. Se não houver, o algoritmo escreve que o lançamento foi recusado e quantas bolas restam, e a mochila não muda.
>
> Uma quantidade negativa é um engano a escrever. O algoritmo escreve "Quantidade inválida" e ignora-a.
>
> Cada bola custa 150 moedas. No fim do dia, o algoritmo mostra as bolas que restam, as bolas lançadas, o valor delas em moedas e o número de lançamentos recusados. Se restarem menos de 10 bolas, escreve também "Compra mais Poké Balls".

### O contrato

| Pergunta | Resposta |
| --- | --- |
| Entradas | As bolas que há de manhã, um inteiro igual ou maior do que zero, que o jogador lê na mochila e que não se valida; depois, as quantidades escritas ao longo do dia, todas inteiras |
| Saídas | Uma mensagem por cada lançamento recusado e por cada quantidade inválida; no fim, as bolas que restam, as bolas lançadas, o valor gasto, os lançamentos recusados e, se for caso disso, o aviso para comprar mais |
| Restrições | As bolas da mochila nunca ficam negativas; cada bola custa 150 moedas; o aviso aparece abaixo de 10 bolas |
| Condições | Um lançamento aceite, um lançamento recusado, uma quantidade inválida, um dia sem lançamentos, e as bolas do fim abaixo de 10 ou não |

Decisão: uma quantidade inválida não conta como lançamento recusado, porque o enunciado não o diz.

O 0 marca o fim do dia, e por isso é a sentinela. Há dois limites a confirmar no enunciado. Um lançamento de todas as bolas que restam é aceite, e deixa a mochila com 0. Um dia que acaba com exatamente 10 bolas não dá o aviso, porque 10 não está abaixo de 10.

### A tabela de casos esperados

A tabela escreve-se só a partir do contrato, antes de haver algoritmo:

| N.º | Tipo | Bolas de manhã | Quantidades escritas | Resultado esperado | Porque foi escolhido |
| ---: | --- | ---: | --- | --- | --- |
| 1 | normal | 20 | 5, 3, 0 | Restam 12, lançadas 8, valor 1200, recusados 0, sem aviso | Um dia normal com dois lançamentos |
| 2 | fronteira | 20 | 20, 0 | Restam 0, lançadas 20, valor 3000, recusados 0, aviso | Um lançamento de todas as bolas, que tem de ser aceite |
| 3 | fronteira | 20 | 15, 6, 0 | Mensagem de recusa com 5 bolas; restam 5, lançadas 15, valor 2250, recusados 1, aviso | Um lançamento com uma bola a mais do que as que restam |
| 4 | fronteira | 20 | 10, 0 | Restam 10, lançadas 10, valor 1500, recusados 0, sem aviso | O dia acaba no limite 10 |
| 5 | fronteira | 20 | 11, 0 | Restam 9, lançadas 11, valor 1650, recusados 0, aviso | O dia acaba logo abaixo do limite 10 |
| 6 | inválido | 20 | -3, 4, 0 | "Quantidade inválida"; restam 16, lançadas 4, valor 600, recusados 0, sem aviso | Um engano a escrever, no meio do dia |
| 7 | fronteira | 8 | 0 | Restam 8, lançadas 0, valor 0, recusados 0, aviso | Um dia sem lançamentos: o caso de zero voltas |

Na decisão de aceitar um lançamento, o limite são as bolas que restam. O caso 2 é o lançamento igual a esse limite, e o caso 3 é o lançamento logo acima dele. No caso 3, a mochila tem de descer no primeiro lançamento para o segundo, de 6, ficar acima das 5 que restam.

### A primeira versão

Esta é a versão 1, escrita a pensar no caso 1:

```text
const MINIMO_BOLAS = 10
const PRECO_BOLA = 150
const SENTINELA = 0
Escreve: "Poké Balls de manhã? "
int bolas = ler valor
int lancadas = 0
int recusados = 0
int valorGasto = 0
Escreve: "Quantas vais lançar (0 para terminar)? "
int quantidade = ler valor
Enquanto quantidade != SENTINELA
    Se quantidade < 0
        Escreve: "Quantidade inválida"
    Senão se quantidade <= bolas
        lancadas = lancadas + quantidade
        valorGasto = valorGasto + quantidade * PRECO_BOLA
    Senão
        Escreve: "Lançamento recusado: só há ", bolas, " Poké Balls"
        recusados = recusados + 1
    Escreve: "Quantas vais lançar (0 para terminar)? "
    quantidade = ler valor
Escreve: "Restam: ", bolas
Escreve: "Lançadas: ", lancadas
Escreve: "Valor gasto em moedas: ", valorGasto
Escreve: "Lançamentos recusados: ", recusados
Se bolas < MINIMO_BOLAS
    Escreve: "Compra mais Poké Balls"
```

Dentro do ciclo, a cadeia põe a validação em primeiro lugar. A pergunta e a leitura do fim do corpo estão alinhadas com o `Se`, a quatro espaços, e não a oito. Fazem-se em todas as iterações, qualquer que seja o ramo.

O algoritmo tem um erro. Antes de leres os testes, executa o caso 1 e escreve a tua hipótese.

### Testar a primeira versão

Os sete casos, executados na versão 1:

| N.º | Resultado obtido | Passou? |
| ---: | --- | --- |
| 1 | Restam 20, lançadas 8, valor 1200, recusados 0, sem aviso | Não |
| 2 | Restam 20, lançadas 20, valor 3000, recusados 0, sem aviso | Não |
| 3 | Sem recusa; restam 20, lançadas 21, valor 3150, recusados 0, sem aviso | Não |
| 4 | Restam 20, lançadas 10, valor 1500, recusados 0, sem aviso | Não |
| 5 | Restam 20, lançadas 11, valor 1650, recusados 0, sem aviso | Não |
| 6 | "Quantidade inválida"; restam 20, lançadas 4, valor 600, recusados 0, sem aviso | Não |
| 7 | Restam 8, lançadas 0, valor 0, recusados 0, aviso | Sim |

O padrão das falhas já diz muito. Em todos os casos que falham, as bolas do fim são as da manhã, como se nenhuma se tivesse lançado. As bolas lançadas e o valor estão certos nos casos 1, 2, 4, 5 e 6. E o único caso que passa é o de zero voltas. Tudo aponta para dentro do ciclo.

### Depurar com o método

Observar e reproduzir. O caso 1 falha nas bolas que restam: esperado 12, obtido 20. O caso mínimo é 20 bolas, um só lançamento de 5, e depois 0. O esperado é ficarem 15, e a versão 1 escreve 20.

Formular uma hipótese. A mochila pode não ter mudado porque o lançamento foi recusado, ou porque foi aceite e as bolas não desceram. A primeira cai logo, porque as bolas lançadas são 5 e não apareceu nenhuma recusa. Fica a segunda: as bolas da mochila não diminuem quando um lançamento é aceite.

Verificar com o trace. A tabela de iterações do caso mínimo:

| Teste | quantidade | bolas | lancadas | recusados | valorGasto | Condição | Durante a iteração |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| 1.º | 5 | 20 | 0 | 0 | 0 | `5 != 0` dá `true` | `5 < 0` dá `false`; `5 <= 20` dá `true`: `lancadas` passa a 5 e `valorGasto` a 750; lê 0 |
| 2.º | 0 | 20 | 5 | 0 | 750 | `0 != 0` dá `false` | o ciclo termina |

A variável `bolas` vale 20 nas duas linhas. No lançamento aceite, só mudam `lancadas` e `valorGasto`, e nenhuma instrução tira da mochila as bolas lançadas. A hipótese está confirmada.

É uma atualização esquecida. A variável `bolas` não está na condição do ciclo, e por isso o ciclo termina normalmente, com ela parada no valor da manhã.

### A correção da causa e a do sintoma

A causa está no ramo do lançamento aceite. A correção é acrescentar lá, com oito espaços, a instrução que falta:

```text
        bolas = bolas - quantidade
```

Há uma correção que parece mais fácil. O sintoma é o número errado de bolas no fim. Para o acertar, bastava escrever `bolas = bolas - lancadas` depois do ciclo, antes do primeiro `Escreve:` do fim. No caso mínimo dá 20 menos 5, que é 15, e o teste passa.

Com a tabela inteira, esta correção do sintoma passa nos casos 1, 2, 4, 5, 6 e 7, e falha no caso 3:

| Caso 3 | Restam | Lançadas | Valor | Recusados | Mensagem durante o dia | Aviso |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| Esperado | 5 | 15 | 2250 | 1 | Lançamento recusado: só há 5 Poké Balls | Sim |
| Obtido com a correção do sintoma | -1 | 21 | 3150 | 0 | nenhuma | Sim |

As bolas da mochila não servem só para se escreverem no fim. A condição `quantidade <= bolas` usa-as dentro do ciclo, para decidir cada lançamento. Com a correção do sintoma, essa decisão continua a usar as bolas da manhã. O lançamento de 6 é aceite sem haver bolas para ele. Sem o caso 3 na tabela, escrito antes de haver algoritmo, a correção do sintoma passava em todos os testes.

### A versão corrigida e o teste de regressão

A versão 2 é a versão 1 com a linha `bolas = bolas - quantidade` no ramo do lançamento aceite. A linha não leva `int`, porque a variável `bolas` já nasceu na leitura da manhã. O teste de regressão executa a tabela inteira outra vez, e os sete casos dão o resultado esperado. No caso 3:

| Teste | quantidade | bolas | lancadas | recusados | valorGasto | Condição | Durante a iteração |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| 1.º | 15 | 20 | 0 | 0 | 0 | `15 != 0` dá `true` | `15 <= 20` dá `true`: lançamento aceite, `bolas` passa a 5; lê 6 |
| 2.º | 6 | 5 | 15 | 0 | 2250 | `6 != 0` dá `true` | `6 <= 5` dá `false`: escreve "Lançamento recusado: só há 5 Poké Balls" e soma 1 aos recusados; lê 0 |
| 3.º | 0 | 5 | 15 | 1 | 2250 | `0 != 0` dá `false` | o ciclo termina |

Na primeira iteração, `bolas` desce para 5, e é esse 5 que a condição do lançamento usa na segunda. Depois do ciclo, o algoritmo escreve os quatro valores da última linha e, como `5 < 10` dá `true`, também "Compra mais Poké Balls".

### O registo de depuração

Cada depuração fica escrita num **registo de depuração**, com uma linha por passo do método. O registo, a versão com o erro e a versão corrigida vão para o portefólio. É a capa onde guardas, em papel, as folhas dos dois projetos guiados. O registo desta depuração:

| Passo do método | O que foi feito |
| --- | --- |
| Erro observado | Caso 1: esperado 12 bolas no fim, obtido 20. Caso mínimo: 20 bolas, lançamento de 5, depois 0; esperado 15, obtido 20 |
| Hipótese | As bolas da mochila não diminuem quando um lançamento é aceite |
| Verificação com o trace | Na tabela de iterações, `bolas` vale 20 nas duas linhas; no lançamento aceite só mudam `lancadas` e `valorGasto` |
| Correção | Acrescentada `bolas = bolas - quantidade` no ramo do lançamento aceite. Rejeitada a correção do sintoma `bolas = bolas - lancadas` no fim, porque falha o caso 3 |
| Novo teste | Os sete casos da tabela passam |

<details>
<summary>Para ires mais longe: melhorar as contas da mochila</summary>

Na versão 2, cada lançamento aceite soma `quantidade * PRECO_BOLA` ao valor gasto. Pela propriedade distributiva, 5 × 150 + 3 × 150 é o mesmo que (5 + 3) × 150. O valor gasto é sempre as bolas lançadas vezes o preço, e basta calculá-lo uma vez, depois do ciclo.

A versão 3 tira a linha `int valorGasto = 0`, de antes do ciclo, e a atualização do valor, do ramo do lançamento aceite. Acrescenta, depois do ciclo e antes do primeiro `Escreve:`, a linha onde o valor passa a nascer:

```text
int valorGasto = lancadas * PRECO_BOLA
```

Antes do ciclo, `lancadas` ainda valia 0, e a conta dava sempre 0. Os sete casos escrevem, na versão 3, o mesmo ecrã que na versão 2. Os passos, contados por partes:

| N.º | Lançamentos aceites | Passos da versão 2 | Passos da versão 3 | Diferença |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 2 | 29 | 27 | 2 |
| 2 | 1 | 22 | 21 | 1 |
| 3 | 1 | 29 | 28 | 1 |
| 4 | 1 | 21 | 20 | 1 |
| 5 | 1 | 22 | 21 | 1 |
| 6 | 1 | 26 | 25 | 1 |
| 7 | 0 | 14 | 14 | 0 |

No caso 1, a versão 2 faz 7 passos antes do ciclo e 8 em cada um dos 2 lançamentos. Faz ainda 1 na última avaliação e 5 depois: 29. A versão 3 faz 6 + 2 × 7 + 1 + 6 = 27. A diferença é sempre o número de lançamentos aceites, porque a versão 3 poupa a atualização do valor em cada um.

</details>

Depois deste exemplo, já podes fazer o [exercício 8](exercicios/05-testar-depurar-e-melhorar-exercicios.md#do-problema-ao-algoritmo-testado).

## Erros frequentes

### Um argumento a menos

Cada parâmetro precisa do seu argumento. A chamada `mostraObjeto(pocoes)` dá um valor só ao primeiro parâmetro, `objeto`, e nenhum a `quantidade`, e a função não pode ser executada assim. Uma chamada tem tantos argumentos quantos os parâmetros do cabeçalho.

### Uma linha da função encostada à margem

É a indentação que diz que linhas pertencem à função. Aqui, o `Se` ficou encostado à margem:

```text
const QUANTIDADE_MINIMA = 10

Função mostraObjeto(objeto, quantidade)
    Escreve: "Quantidade de ", objeto, ": ", quantidade
Se quantidade < QUANTIDADE_MINIMA
    Escreve: "Arranja mais ", objeto

mostraObjeto("Poké Balls", 7)
```

A função ficou só com o primeiro `Escreve:`. O `Se` passou a ser a primeira instrução do algoritmo principal, executada logo no início, antes da chamada. Nesse momento não existe nenhuma variável `quantidade`, porque os parâmetros só existem dentro de uma chamada. O `Se` tem de ficar quatro espaços para dentro, como o `Escreve:` de cima, e o `Escreve:` do aviso oito.

### `Função` escrito na chamada

A palavra `Função` escreve-se só no cabeçalho, uma vez, quando a função se define. A chamada é só o nome e os argumentos: `mostraObjeto("poções", pocoes)`, e não `Função mostraObjeto("poções", pocoes)`. Uma linha que começa por `Função` define uma função nova, e os parênteses de um cabeçalho levam nomes de parâmetros, e não valores.

## Palavras novas deste guia

- Erro de lógica: um erro em que o algoritmo faz o que está escrito, mas o que está escrito não é o que se queria.
- Depurar: encontrar a causa de um erro e corrigi-la.
- Resultado esperado: o que o algoritmo deve dar com a entrada de um caso, segundo o contrato.
- Resultado obtido: o que o algoritmo dá quando o executas com essa entrada.
- Caso inválido: uma entrada que o contrato não aceita.
- Caso mínimo: o caso mais pequeno que ainda mostra o mesmo erro.
- Teste de regressão: voltar a executar a tabela de casos inteira depois de uma correção, para confirmar que nada do que funcionava deixou de funcionar.
- Ramo em falta: uma situação que o enunciado prevê e para a qual o algoritmo não tem caminho.
- Sintoma: o sítio onde um erro aparece, quase sempre uma saída errada.
- Causa: a instrução que produz um erro.
- Passo: cada `Escreve:` e cada atribuição executados, e cada avaliação da condição de um `Se`, de um `Senão se` ou de um `Enquanto`.
- Equivalentes: dois algoritmos que, para todas as entradas que o contrato aceita, escrevem exatamente o mesmo no ecrã.
- Função: um bloco de instruções com nome, escrito uma vez e usado sempre que for preciso.
- Cabeçalho: a primeira linha de uma função, com a palavra `Função`, o nome e os parâmetros.
- Parâmetros: os nomes que a função dá aos valores que vai receber, escritos entre parênteses no cabeçalho.
- Chamar: escrever o nome de uma função, com os parênteses, numa linha, para que ela se execute.
- Algoritmo principal: a parte do algoritmo que faz as chamadas; começa na primeira linha encostada à margem depois da última função.
- Variáveis locais: os parâmetros e as variáveis que nascem dentro de uma função; só existem enquanto a chamada dura.
- Registo de depuração: o erro observado, a hipótese, o que o trace mostrou, a correção e o novo teste, uma linha por passo do método.

## O que vem a seguir

No tema seguinte, [Do algoritmo ao programa](../02-python/01-do-algoritmo-ao-programa.md), começas a programar em Python, e os teus algoritmos passam a ser executados pelo computador.

![Rodapé](../imagens/rodape.png)
