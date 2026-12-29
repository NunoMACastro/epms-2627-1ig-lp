![Cabeçalho](../../imagens/cabecalho.png)

# Projeto 1: Duelo de dados

Dois jogadores escolhem números de 1 a 6, durante um máximo de cinco rondas, e o duelo acaba logo que alguém ganhe três. O algoritmo diz quem ganhou cada ronda e quem ganhou o duelo. Neste projeto levas um problema do enunciado até um algoritmo testado e corrigido, pelos passos que a avaliação pede. Faz-se com o professor ao quadro: ele escreve, tu respondes às perguntas e escreves tudo nas tuas folhas, a lápis. Para rever: os guias [01](../01-do-problema-ao-algoritmo.md), [02](../02-pseudocodigo.md), [03](../03-decisoes-e-validacao.md) e [04](../04-repeticao-e-padroes.md), e a parte de testar e depurar do [guia 05](../05-testar-depurar-e-melhorar.md#um-algoritmo-que-parece-certo-ainda-não-está-provado).

## O jogo

> Dois jogadores disputam um duelo de até cinco rondas. Em cada ronda, o jogador 1 escolhe um número inteiro de 1 a 6 e escreve-o. Depois, o jogador 2 faz o mesmo. Quem escolher o número maior ganha a ronda. O algoritmo escreve "Ronda para o jogador 1" ou "Ronda para o jogador 2". Se os dois escolherem o mesmo número, escreve "Ronda empatada". O duelo termina logo que um jogador ganha três rondas ou quando se completam cinco rondas. Ganha o duelo quem ganhou mais rondas. O algoritmo escreve então "Ganhou o jogador 1" ou "Ganhou o jogador 2".

Por exemplo, se o jogador 1 escolher 4 e o jogador 2 escolher 2, o algoritmo escreve "Ronda para o jogador 1". Se o jogador 1 escolher 3 e o jogador 2 escolher 6, escreve "Ronda para o jogador 2".

## Passo 1: o contrato

Lê o enunciado duas vezes. Na segunda, de lápis na mão, sublinha os números e as mensagens que o algoritmo tem de escrever. Sublinha também as palavras que dizem quando acontece cada coisa, como "em cada ronda" e "o duelo termina".

Depois, escreve o contrato: as entradas, as saídas, as restrições e as condições, e as decisões sobre o que o enunciado não diz. É dele que saem os resultados esperados do passo 2. Rever: [O contrato do problema: entradas, saídas, restrições e condições](../01-do-problema-ao-algoritmo.md#o-contrato-do-problema-entradas-saídas-restrições-e-condições) e [O que o contrato supõe e o que decide](../03-decisoes-e-validacao.md#o-que-o-contrato-supõe-e-o-que-decide).

Responde a estas perguntas a lápis, na margem da folha:

1. Que valores pode ter cada entrada? O algoritmo não os verifica: que suposição escreves nas entradas?
2. Que números do enunciado fixam os limites do jogo e nunca mudam? Como escreves cada um no pseudocódigo?

### O que o enunciado não diz

Pensa em todos os finais possíveis do duelo, contando as rondas ganhas de cada jogador. Para um deles, a última frase do enunciado não diz o que escrever. Rever: [Instruções ambíguas](../01-do-problema-ao-algoritmo.md#instruções-ambíguas).

3. Que final é esse, e o que decides que o algoritmo escreve? A decisão tem de ser justa para os dois jogadores. Não pode mudar o que o enunciado fixou, como o máximo de rondas.

Antes de passares ao passo seguinte: o contrato tem as quatro partes, a suposição nas entradas e a decisão numa linha "Decisão:".

## Passo 2: a tabela de casos esperados, antes do algoritmo

Escreve a tabela de casos esperados antes de haver algoritmo. O resultado esperado calcula-se a partir do enunciado e do contrato. Calculado depois de ver o que o algoritmo escreve, era o algoritmo a concordar consigo próprio. Rever: [O resultado esperado decide-se antes de executar](../05-testar-depurar-e-melhorar.md#o-resultado-esperado-decide-se-antes-de-executar) e [A tabela de casos esperados](../05-testar-depurar-e-melhorar.md#a-tabela-de-casos-esperados).

Cada caso é um duelo inteiro. Escreve cada ronda como um par entre parênteses, com o valor do jogador 1 primeiro. O par (4, 2) quer dizer que o jogador 1 escolheu 4 e o jogador 2 escolheu 2. Prepara sempre cinco pares, um por cada ronda possível. Se alguém ganhar três rondas antes, os pares seguintes ficam por ler, e servem para mostrar que o algoritmo para a tempo. A coluna "Rondas lidas" diz quantos pares se leem.

O resultado esperado é a mensagem de cada ronda jogada e a mensagem do fim, sem as perguntas aos jogadores. As rondas abreviam-se: J1 para "Ronda para o jogador 1", J2 para "Ronda para o jogador 2" e E para "Ronda empatada". A mensagem do fim escreve-se por inteiro. Um algoritmo que acerta no fim e escreve mal uma ronda está errado, e só uma tabela com as rondas o mostra. Para calcular o esperado, decide cada ronda pelo enunciado e faz um risco ao lado de quem a ganhou.

| N.º | Tipo | Entradas preparadas, ronda a ronda | Rondas lidas | Resultado esperado | Porque foi escolhido |
| ---: | --- | --- | ---: | --- | --- |

Deixa espaço à direita para as colunas "Resultado obtido" e "Passou?", que se preenchem no passo 5.

Cada caso diz o seu tipo: normal, de fronteira ou inválido. Rever: [Casos normais, de fronteira e inválidos](../05-testar-depurar-e-melhorar.md#casos-normais-de-fronteira-e-inválidos). Este jogo tem fronteiras em três sítios: em cada ronda, no fim do duelo e na paragem à terceira vitória. Não há casos inválidos, porque o contrato diz que essas entradas ficam de fora.

Responde antes de escreveres os casos:

1. Numa ronda, que pares estão no limite entre ganhar e perder, e quais ficam a um ponto dele?
2. Que casos mostram que o algoritmo para à terceira vitória, sem ler mais nenhum par?
3. Se ninguém chegar a três vitórias nas cinco rondas, como se decide o duelo? Que casos escolhes para o mostrar?

Antes de passares ao passo seguinte: a tabela tem paragens à terceira vitória para os dois jogadores e casos que chegam à quinta ronda.

## Passo 3: o algoritmo

Escreve o algoritmo na forma das aulas. A tabela do passo 2 é o alvo: para cada caso, o algoritmo tem de escrever exatamente o resultado esperado. Se não souberes como se escreve uma linha, escreve-a em frases claras. Rever: [A forma do pseudocódigo nas aulas](../02-pseudocodigo.md#a-forma-do-pseudocódigo-nas-aulas) e [Frases claras também valem](../02-pseudocodigo.md#frases-claras-também-valem).

Antes da primeira linha, decompõe o problema em três partes:

- o que se faz uma vez, antes do ciclo;
- o que se repete em cada ronda;
- o que se faz uma vez, depois do ciclo.

As palavras que sublinhaste no passo 1 dizem o que vai para cada parte. Rever: [Decompor um problema em subproblemas](../01-do-problema-ao-algoritmo.md#decompor-um-problema-em-subproblemas).

Antes de cada decisão, responde à pergunta que lhe diz respeito. Rever: [Escolher entre Enquanto e Para](../04-repeticao-e-padroes.md#escolher-entre-enquanto-e-para), [Um ciclo com duas maneiras de acabar](../04-repeticao-e-padroes.md#um-ciclo-com-duas-maneiras-de-acabar) e [O contrário de um intervalo](../03-decisoes-e-validacao.md#o-contrário-de-um-intervalo).

1. `Enquanto` ou `Para`? Em que situações deve o ciclo continuar?
2. Que variáveis guardam o que é preciso para decidir, no fim, quem ganhou? Nascem antes do ciclo ou dentro dele?
3. Por que ordem perguntas pelos três resultados de uma ronda, e qual deles fica no `Senão`?

Antes de passares ao passo seguinte, olha para o algoritmo, e não para a tabela. Há algum ramo de um `Se` por onde nenhum caso passa? É a pergunta da coluna "Com o algoritmo escrito", em [Duas maneiras de escolher casos](../05-testar-depurar-e-melhorar.md#duas-maneiras-de-escolher-casos). Se houver, acrescenta um caso que passe por ele, com o resultado esperado calculado pelo enunciado.

## Passo 4: a tabela de iterações

Faz, na tua folha, a tabela de iterações de um dos casos, com uma linha por cada teste da condição do ciclo. Rever: [A tabela de iterações](../04-repeticao-e-padroes.md#a-tabela-de-iterações).

| Teste | Ronda | Número do jogador 1 | Número do jogador 2 | Rondas ganhas pelo jogador 1 | Rondas ganhas pelo jogador 2 | Condição | Durante a iteração |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| | | | | | | | |

Na condição, escreve os valores no lugar das variáveis e o resultado. Em "Durante a iteração", escreve o que é lido, que condição da ronda dá `true`, que mensagem aparece e que contador muda.

Responde antes de escreveres a primeira linha:

1. Que caso escolhes para esta tabela, e porquê esse?
2. Quantas linhas vai ter a tabela, contando o último teste, que dá `false`?

Antes de passares ao passo seguinte: a tabela tem a linha do último teste, o que dá `false` e faz sair do ciclo. Compara a mensagem do fim com o resultado esperado do passo 2.

## Passo 5: executar os outros casos e completar a tabela

Executa os outros casos, sem uma tabela inteira para cada um. Segue cada ronda pela cadeia de decisões, anota a mensagem e faz um risco no contador que muda. Quando o duelo terminar, aplica a decisão do fim aos riscos e confirma que não leste pares depois da terceira vitória. Rever: [Testar é comparar o obtido com o esperado](../05-testar-depurar-e-melhorar.md#testar-é-comparar-o-obtido-com-o-esperado) e [A tabela de trace](../02-pseudocodigo.md#a-tabela-de-trace).

Preenche, caso a caso, as colunas "Resultado obtido" e "Passou?".

Responde a estas perguntas:

1. Se um caso falhar, o erro está no algoritmo ou no resultado esperado? Se for no esperado, de onde vem o valor novo?
2. Qual dos teus casos apanharia mais erros, se o algoritmo os tivesse, e porquê?

Antes de passares ao passo seguinte: todos os casos têm o resultado obtido e a coluna "Passou?" preenchida.

## Passo 6: depurar o erro

Depura o erro com o método do guia 05, e escreve o registo de depuração, uma linha por passo do método. Se nenhum caso falhou, depura a versão com o erro que aparece no quadro. Guarda as duas versões do algoritmo, a versão com o erro e a corrigida. Rever: [Depurar com método](../05-testar-depurar-e-melhorar.md#depurar-com-método), [Corrigir a causa e não o sintoma](../05-testar-depurar-e-melhorar.md#corrigir-a-causa-e-não-o-sintoma) e [O registo de depuração](../05-testar-depurar-e-melhorar.md#o-registo-de-depuração).

| Passo do método | O que se escreve |
| --- | --- |
| Erro observado | O caso que falhou, o resultado esperado, o resultado obtido e a mensagem que está errada; e o caso mínimo |
| Hipótese | Uma frase sobre a causa, que pode ser verdadeira ou falsa |
| Verificação com o trace | O que a tabela de iterações mostrou: a primeira linha onde uma variável fica com um valor diferente do que devia ter |
| Correção | A instrução que mudou, e onde, mudando o menos possível |
| Novo teste | O resultado de voltar a executar a tabela inteira, e não só o caso que falhou |

Antes da correção, pensa nisto:

1. Como simplificas o caso que falhou, até chegares ao caso mínimo, sem desrespeitar as regras de quando o duelo acaba?
2. A correção que vais escrever tira a causa do erro, ou só acerta o valor no fim?

## Antes de terminares

Os projetos 1 e 2 não contam para a avaliação prática, porque são feitos com ajuda. O trabalho neles conta no empenho e na autonomia, como o das outras aulas. As folhas de cada projeto ficam no teu portefólio, uma capa, e podes consultá-las na avaliação.

- [ ] O contrato tem as quatro partes e as decisões, com a suposição nas entradas e a decisão numa linha que começa por "Decisão:".
- [ ] A tabela de casos foi escrita antes do algoritmo, e cada caso tem o tipo e a razão da escolha.
- [ ] Cada mensagem do enunciado, e a da decisão, se ela criar uma, aparece no resultado esperado de pelo menos um caso.
- [ ] A tabela tem paragens à terceira vitória para os dois jogadores e casos que chegam à quinta ronda.
- [ ] Nenhum ramo de um `Se` ficou sem caso.
- [ ] A tabela de iterações tem a linha do último teste.
- [ ] Todos os casos têm o resultado obtido e a coluna "Passou?" preenchida.
- [ ] O registo de depuração tem as cinco linhas, e tens a versão com o erro e a corrigida.
- [ ] Na capa do portefólio estão as folhas do projeto: o problema e o contrato, o pseudocódigo, os testes e as correções.

A seguir vem o [projeto 2, Adivinha o número](05-projeto-2-adivinha-o-numero.md), em pares.

![Rodapé](../../imagens/rodape.png)
