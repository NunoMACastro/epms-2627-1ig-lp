![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Testar, depurar e melhorar

Praticas a escolher casos de teste, a depurar com método, a melhorar um algoritmo e a escrever funções. Os exercícios 1 a 15 são obrigatórios. Trabalhas em papel, com os algoritmos em pseudocódigo ou em frases claras que não deixem dúvidas. Para rever: o [guia do tema](../05-testar-depurar-e-melhorar.md).

## Testar

### Exercício 1: A idade para abrir conta

Para abrir conta numa rede social, é preciso ter 13 anos ou mais. Um algoritmo lê a idade e escreve "Podes abrir conta" ou "Ainda não podes". Escreve a tabela de casos esperados deste algoritmo, com as colunas do guia.

Rever: [A tabela de casos esperados](../05-testar-depurar-e-melhorar.md#a-tabela-de-casos-esperados).

### Exercício 2: Escolher os casos antes de ver o algoritmo

A app do teu tarifário avisa-te conforme os dados móveis que te restam este mês, num número inteiro de gigabytes. Com menos de 5, escreve "Usa o Wi-Fi". Com 5 ou mais, escreve "Tens dados que cheguem". Um número negativo é um erro da app, e o algoritmo escreve "Valor inválido".

a) Antes de leres o algoritmo de baixo, escreve a tabela de casos esperados. Tem de ter um caso normal, os três casos do limite 5 e os três do limite da validação.

b) Executa o algoritmo com os teus casos, e junta à tabela o resultado obtido e se o teste passou. Para cada caso, basta anotares a primeira condição que dá verdadeiro.

```text
const LIMITE_POUCOS = 5
Escreve: "Quantos gigabytes restam? "
int gigabytes = ler valor
Se gigabytes <= 0
    Escreve: "Valor inválido"
Senão se gigabytes < LIMITE_POUCOS
    Escreve: "Usa o Wi-Fi"
Senão
    Escreve: "Tens dados que cheguem"
```

c) Que caso revelou o erro? Explica porque é que uma tabela só com casos normais, como 2 e 12, não o mostrava.

Rever: [Casos normais, de fronteira e inválidos](../05-testar-depurar-e-melhorar.md#casos-normais-de-fronteira-e-inválidos) e [O resultado esperado decide-se antes de executar](../05-testar-depurar-e-melhorar.md#o-resultado-esperado-decide-se-antes-de-executar).

<details>
<summary>Pista</summary>

Desenha a reta dos valores inteiros, de -2 a 8, e marca por cima de cada região a resposta que o enunciado dá. O limite da validação é o menor valor que o enunciado aceita.

</details>

## Depurar

### Exercício 3: O resultado que falta

Um algoritmo lê os golos da tua equipa e os da outra, e devia escrever "Vitória", "Empate" ou "Derrota":

```text
Escreve: "Golos da tua equipa? "
int golos = ler valor
Escreve: "Golos da outra equipa? "
int golosDaOutra = ler valor
Se golos > golosDaOutra
    Escreve: "Vitória"
Senão
    Escreve: "Derrota"
```

Escolhe um caso que mostre o erro e corrige o algoritmo. Depois preenche o registo de depuração, que num erro pequeno como este fica só com três linhas:

| Passo do método | O que foi feito |
| --- | --- |
| Erro observado: o caso, o esperado e o obtido | |
| Correção | |
| Novo teste: um caso de cada resultado | |

Rever: [Ramo em falta](../05-testar-depurar-e-melhorar.md#ramo-em-falta) e [O registo de depuração](../05-testar-depurar-e-melhorar.md#o-registo-de-depuração).

### Exercício 4: Depurar com método

Numa limpeza de praia, escreves quantas equipas apareceram e, para cada uma, quantos sacos de lixo encheu. O algoritmo mostra o total de sacos e quantas equipas ganham um prémio, isto é, as que encheram 10 sacos ou mais.

```text
const SACOS_PARA_PREMIO = 10
Escreve: "Quantas equipas? "
int numeroEquipas = ler valor
int totalSacos = 0
int premiadas = 0
Para equipa de 1 até numeroEquipas
    Escreve: "Sacos da equipa ", equipa, "? "
    int sacos = ler valor
    totalSacos = sacos
    Se sacos >= SACOS_PARA_PREMIO
        premiadas = premiadas + 1
Escreve: "Total de sacos: ", totalSacos
Escreve: "Equipas com prémio: ", premiadas
```

No sábado apareceram 2 equipas, que encheram 12 e 4 sacos. O algoritmo escreveu "Total de sacos: 4" e "Equipas com prémio: 1". Encontra a causa do erro, corrige-a e preenche o registo de depuração:

| Passo do método | O que foi feito |
| --- | --- |
| Erro observado | |
| Hipótese | |
| Verificação com o trace | |
| Correção | |
| Novo teste | |

Para a verificação, faz a tabela de iterações desse sábado. Na última coluna, mostra o valor que cada atribuição dá a `totalSacos`:

| Teste | equipa | sacos | totalSacos | premiadas | Condição | Durante a iteração |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| 1.º | 1 | sem valor | 0 | 0 | `1 <= 2` dá `true` | |

Para o novo teste, executa a tua versão corrigida com estes casos:

| Caso | Equipas e sacos | Resultado esperado |
| ---: | --- | --- |
| 1 | 2 equipas, com 12 e 4 sacos | Total 16, com prémio 1 |
| 2 | 0 equipas | Total 0, com prémio 0 |
| 3 | 1 equipa, com 10 sacos | Total 10, com prémio 1 |

Rever: [Depurar com método](../05-testar-depurar-e-melhorar.md#depurar-com-método), [O registo de depuração](../05-testar-depurar-e-melhorar.md#o-registo-de-depuração) e, no guia 04, [Padrão totalizador](../04-repeticao-e-padroes.md#padrão-totalizador).

<details>
<summary>Pista</summary>

Compara o total obtido, 4, com os sacos de cada equipa. Antes de escreveres a hipótese, lê todas as linhas que mexem em `totalSacos`, e não só a primeira. Se a tabela desmentir a hipótese, escreve outra no registo.

</details>

## Contar passos e melhorar

### Exercício 5: As bolas de cada nível

Num jogo de Pokémon, cada nível que sobes dá-te 3 Poké Balls, as bolas com que se apanham os Pokémon:

```text
const BOLAS_POR_NIVEL = 3
Escreve: "Quantos níveis subiste? "
int niveis = ler valor
int bolas = 0
int contados = 0
Enquanto contados < niveis
    bolas = bolas + BOLAS_POR_NIVEL
    contados = contados + 1
Escreve: "Ganhaste ", bolas, " Poké Balls"
```

Conta os passos deste algoritmo com 5 níveis, por partes:

| Parte | Passos |
| --- | ---: |
| Antes do ciclo: o `Escreve:`, a leitura e as duas atribuições | 4 |
| As 5 iterações, todas juntas | |
| A última avaliação da condição | |
| Depois do ciclo | |
| Total | |

Rever: [Contar passos](../05-testar-depurar-e-melhorar.md#contar-passos).

### Exercício 6: A mesma resposta sem ciclo

Escreve outra versão do algoritmo do exercício 5, sem ciclo, que dê sempre o mesmo ecrã. O número de níveis nunca é negativo. Quantos passos faz a tua versão com 5 níveis, e quantos faz com 50?

Rever: [Melhorar um algoritmo sem mudar o que ele faz](../05-testar-depurar-e-melhorar.md#melhorar-um-algoritmo-sem-mudar-o-que-ele-faz).

### Exercício 7: Contar passos e melhorar sem mudar o resultado

Um festival escolhe o palco de cada banda pelo número de seguidores. Até 999, toca no palco pequeno. De 1000 a 4999, toca no médio. De 5000 para cima, toca no principal. O algoritmo lê os seguidores de cada banda, sempre um número positivo, até aparecer um 0. No fim, mostra quantas bandas há em cada palco. Já passou em todos os testes:

```text
const LIMITE_MEDIO = 1000
const LIMITE_PRINCIPAL = 5000
const SENTINELA = 0
int noPequeno = 0
int noMedio = 0
int noPrincipal = 0
Escreve: "Seguidores da banda (0 para terminar)? "
int seguidores = ler valor
Enquanto seguidores != SENTINELA
    Se seguidores < LIMITE_MEDIO
        noPequeno = noPequeno + 1
    Se seguidores >= LIMITE_MEDIO e seguidores < LIMITE_PRINCIPAL
        noMedio = noMedio + 1
    Se seguidores >= LIMITE_PRINCIPAL
        noPrincipal = noPrincipal + 1
    Escreve: "Seguidores da banda (0 para terminar)? "
    seguidores = ler valor
Escreve: "Palco pequeno: ", noPequeno
Escreve: "Palco médio: ", noMedio
Escreve: "Palco principal: ", noPrincipal
```

a) Conta, por partes, os passos deste algoritmo para duas bandas, com 500 e 7000 seguidores, e depois 0.

b) Em cada iteração avaliam-se as três condições, mas para a mesma banda só uma pode ser verdadeira. Escreve a cadeia, com `Senão se` e `Senão`, que substitui os três `Se`.

c) Conta os passos da tua versão para as mesmas duas bandas, e calcula a diferença.

d) Explica porque é que a tua versão escreve sempre o mesmo que a original, para qualquer número positivo de seguidores.

Rever: [Contar passos](../05-testar-depurar-e-melhorar.md#contar-passos) e, no guia 03, [Seleção encadeada](../03-decisoes-e-validacao.md#seleção-encadeada).

<details>
<summary>Pista</summary>

Em cada iteração, conta quantas condições se avaliam e quantas atualizações se fazem. Quando o algoritmo chega à segunda condição da cadeia, o que é que já sabe sobre os seguidores?

</details>

## Do problema ao algoritmo testado

### Exercício 8: Construir um algoritmo pequeno a partir dos casos de teste

Uma app de caminhadas dá 1 ponto por cada 100 metros completos de uma caminhada. Uma caminhada de 250 metros dá 2 pontos, e uma de 99 não dá nenhum. Uma caminhada de 2000 metros ou mais ganha ainda 10 pontos de bónus. Ao fim do dia, escreves a distância de cada caminhada, em metros, e 0 quando acabares. As distâncias são sempre positivas. No fim, o algoritmo mostra os pontos do dia.

a) Escreve o contrato do problema, com as respostas às quatro perguntas do guia 01. Se o enunciado deixar alguma dúvida, escreve a decisão que tomaste.

b) Escreve a tabela de casos esperados, a partir do contrato. Tem de ter um caso normal, um dia sem caminhadas e os dois lados da fronteira do bónus. Cada caso é uma sequência de distâncias, acabada em 0.

c) Escreve o algoritmo, com uma constante para cada valor fixo do enunciado.

d) Faz a tabela de iterações do teu caso normal e executa os outros casos. Junta à tabela o resultado obtido e se o teste passou. Se algum falhar, corrige a causa e volta a executar a tabela inteira.

Rever: no guia 01, [O contrato do problema](../01-do-problema-ao-algoritmo.md#o-contrato-do-problema-entradas-saídas-restrições-e-condições), no guia 02, [`div` e `resto`](../02-pseudocodigo.md#div-e-resto), e, no guia 04, [Padrão sentinela](../04-repeticao-e-padroes.md#padrão-sentinela).

<details>
<summary>Pista</summary>

A estrutura é a do exemplo guiado das Poké Balls, com a leitura antecipada, antes do ciclo, e outra no fim do corpo. Os pontos de uma caminhada calculam-se com uma operação do guia 02 que dá o número de vezes que 100 cabe na distância. Na tabela, calcula os pontos de cada caminhada em duas partes: os dos metros e o bónus, se o houver.

</details>

## Escrever e usar funções

### Exercício 9: O refrão

Escreve a função `escreveRefrao()`, que escreve as duas linhas "Hoje há jogo" e "E ninguém vai faltar". Depois escreve o algoritmo principal da música: "Primeira estrofe", o refrão, "Segunda estrofe" e outra vez o refrão.

Rever: [Escrever uma função](../05-testar-depurar-e-melhorar.md#escrever-uma-função) e [Chamar uma função](../05-testar-depurar-e-melhorar.md#chamar-uma-função).

### Exercício 10: O próximo episódio

Escreve a função `anunciaEpisodio(numero)`, que escreve uma linha como "A seguir: episódio 4". Depois escreve as chamadas que anunciam os episódios 4 e 5.

Rever: [Parâmetros e argumentos](../05-testar-depurar-e-melhorar.md#parâmetros-e-argumentos).

### Exercício 11: A apresentação dos Pokémon

Escreve a função `apresentaPokemon(nome, nivel)`, que escreve uma linha como "Pikachu, nível 12". Depois escreve as chamadas que apresentam o Pikachu, de nível 12, e o Eevee, de nível 9. O que aparece no ecrã se trocares os argumentos da primeira?

Rever: [Parâmetros e argumentos](../05-testar-depurar-e-melhorar.md#parâmetros-e-argumentos) e [O que acontece numa chamada](../05-testar-depurar-e-melhorar.md#o-que-acontece-numa-chamada).

### Exercício 12: Ler uma função e as suas chamadas

Um jogo de Pokémon escreve, para cada combate que ganhas, o nível do adversário e os pontos de experiência que recebes. Um adversário acima do nível 50 dá 400 pontos, e os outros dão 100.

```text
const NIVEL_FORTE = 50
const PONTOS_FORTE = 400
const PONTOS_NORMAL = 100

Função mostraCombate(numero, nivelAdversario)
    Escreve: "Combate ", numero, ": adversário de nível ", nivelAdversario
    Se nivelAdversario > NIVEL_FORTE
        Escreve: "Recebes ", PONTOS_FORTE, " pontos"
    Senão
        Escreve: "Recebes ", PONTOS_NORMAL, " pontos"

int nivelPrimeiro = 55
mostraCombate(1, nivelPrimeiro)
mostraCombate(2, 49)
mostraCombate(3, 50)
```

a) Escreve o ecrã deste algoritmo, linha a linha.

b) Faz a tabela da chamada `mostraCombate(2, 49)`, com uma linha por cada instrução executada. A primeira linha já está feita:

| Passo | Instrução executada | numero | nivelAdversario | Condição e resultado | Ecrã |
| ---: | --- | ---: | ---: | --- | --- |
| 0 | os argumentos passam para os parâmetros | 2 | 49 | nenhuma | nada |

c) Escreve o contrato da função, em três linhas: o que recebe, o que escreve e um exemplo.

Rever: [O que acontece numa chamada](../05-testar-depurar-e-melhorar.md#o-que-acontece-numa-chamada), [O trace de uma chamada](../05-testar-depurar-e-melhorar.md#o-trace-de-uma-chamada) e [Testar uma função sozinha](../05-testar-depurar-e-melhorar.md#testar-uma-função-sozinha).

<details>
<summary>Pista</summary>

Antes de cada chamada, escreve que valor recebe cada parâmetro. Na chamada 1, o que passa para a função é o valor da variável. O `Senão` não avalia nenhuma condição, e por isso não tem linha na tabela.

</details>

### Exercício 13: Escrever uma função a partir do contrato

A escola organiza uma visita de estudo para várias turmas. Cada turma vai num autocarro pequeno, de 30 lugares, e só vai se houver pelo menos 15 inscritos. O contrato da função que mostra a decisão de uma turma é este:

- recebe: o nome da turma, um texto como `"10C"`, e o número de inscritos, um inteiro igual ou maior do que zero, por esta ordem;
- escreve: uma linha com a turma e os inscritos e, numa segunda linha, "Visita confirmada". Se os inscritos não chegarem a 15 ou não couberem no autocarro, a segunda linha é "Visita por confirmar";
- exemplo: `mostraVisita("10C", 23)` escreve "Turma 10C: 23 inscritos" e "Visita confirmada".

a) A 10A tem 14 inscritos, a 10B tem 30, a 10D tem 15 e a 10E tem 31. A partir do contrato, escreve numa tabela os argumentos e o ecrã esperado de cada turma.

b) Escreve a função `mostraVisita(turma, inscritos)`, com constantes para os dois limites.

c) Escreve o algoritmo principal, com as quatro chamadas, e confirma que o ecrã é o que esperavas.

Rever: [Testar uma função sozinha](../05-testar-depurar-e-melhorar.md#testar-uma-função-sozinha) e, no guia 03, [Intervalos](../03-decisoes-e-validacao.md#intervalos).

<details>
<summary>Pista</summary>

A primeira linha do corpo é um `Escreve:` com várias partes, como o de `mostraObjeto` no guia. Para a segunda, decide, a partir das palavras do contrato, se 15 e 30 ficam dentro ou fora do intervalo.

</details>

### Exercício 14: Os lembretes iguais

Este algoritmo escreve os lembretes dos trabalhos da semana:

```text
Escreve: "Trabalho de Português"
Escreve: "Confirma a data no calendário"
Escreve: "Trabalho de Inglês"
Escreve: "Confirma a data no calendário"
Escreve: "Trabalho de Matemática"
Escreve: "Confirma a data no calendário"
```

Escreve uma função que faz um lembrete, e as três chamadas que dão o mesmo ecrã.

Rever: [Funções: dar nome a uma parte do algoritmo](../05-testar-depurar-e-melhorar.md#funções-dar-nome-a-uma-parte-do-algoritmo) e [Trocar uma repetição por uma função](../05-testar-depurar-e-melhorar.md#trocar-uma-repetição-por-uma-função).

### Exercício 15: Trocar a repetição por uma função

Antes de saíres de casa, este algoritmo diz que aparelhos tens de pôr a carregar. Cada um tem o seu mínimo de bateria. O algoritmo está certo, mas tem a mesma parte escrita três vezes:

```text
const MINIMO_TELEMOVEL = 20
const MINIMO_RELOGIO = 30
const MINIMO_TABLET = 25
Escreve: "Bateria do telemóvel? "
int telemovel = ler valor
Escreve: "Bateria do relógio? "
int relogio = ler valor
Escreve: "Bateria do tablet? "
int tablet = ler valor
Escreve: "O telemóvel tem ", telemovel, " por cento"
Se telemovel < MINIMO_TELEMOVEL
    Escreve: "Põe a carregar o telemóvel"
Escreve: "O relógio tem ", relogio, " por cento"
Se relogio < MINIMO_RELOGIO
    Escreve: "Põe a carregar o relógio"
Escreve: "O tablet tem ", tablet, " por cento"
Se tablet < MINIMO_TABLET
    Escreve: "Põe a carregar o tablet"
```

a) Compara os três blocos do fim, linha a linha, e escreve numa frase tudo o que muda de um para o outro.

b) Escreve o contrato de uma função que faz o trabalho de um bloco. Depois escreve a função e as três chamadas que substituem os três blocos.

c) O telemóvel tem 20 por cento, o relógio 29 e o tablet 24. Mostra que as duas versões escrevem o mesmo com estes valores.

Rever: [Trocar uma repetição por uma função](../05-testar-depurar-e-melhorar.md#trocar-uma-repetição-por-uma-função) e [Testar uma função sozinha](../05-testar-depurar-e-melhorar.md#testar-uma-função-sozinha).

<details>
<summary>Pista</summary>

Sublinha em cada bloco tudo o que não é igual nos três. Repara também nos espaços: em `"O telemóvel tem "`, há um antes e outro depois da palavra que muda.

</details>

## Desafios

### Desafio 1: Uma restrição nova

Volta ao exercício 8, com todos os testes a passar. Uma distância acima de 50000 metros passa a ser um erro do GPS. O algoritmo escreve "Distância acima do limite" e não dá pontos por ela.

Antes de mexeres no algoritmo:

a) Diz que casos da tua tabela mudam de resultado esperado.

b) Diz que casos novos são precisos, e porquê.

Só depois:

c) Altera o algoritmo e diz que linhas acrescentaste ou mudaste.

d) Executa a tabela inteira na versão alterada.

### Desafio 2: O caso mínimo e a correção do sintoma

a) Executa a versão original do algoritmo do exercício 4 com uma só equipa, que encheu 12 sacos. O erro aparece? Explica porquê, e diz qual é o caso mais pequeno que ainda mostra o erro no total.

b) Um colega propôs outra correção: deixar o ciclo como está e trocar o penúltimo `Escreve:` por `Escreve: "Total de sacos: ", totalSacos * numeroEquipas`. Encontra um caso em que a proposta dá o total certo e outro em que dá o total errado. Explica, com as palavras causa e sintoma, porque é que ela não corrige o erro.

Rever: [Corrigir a causa e não o sintoma](../05-testar-depurar-e-melhorar.md#corrigir-a-causa-e-não-o-sintoma).

<details>
<summary>Pista</summary>

Na alínea b), calcula o que a proposta escreve com equipas e sacos diferentes, e repara em que casos acerta.

</details>

### Desafio 3: Quanto se poupa em cada palco

a) Uma banda com 1000 seguidores vai para o palco médio. Conta os passos dessa iteração na versão original do exercício 7 e na tua.

b) Diz quantos passos a tua versão poupa por cada banda, em cada um dos três palcos. Explica porque é que não poupa o mesmo nos três.

c) Mostra a equivalência também pelos testes. Escreve uma tabela de casos com os dois lados de cada fronteira e um festival sem bandas, e executa-a nas duas versões.

<details>
<summary>Pista</summary>

Na alínea b), conta quantas condições a tua cadeia avalia até chegar à atualização de cada palco.

</details>

### Desafio 4: Dois erros em funções

Cada um destes algoritmos tem um erro. Para cada um, diz o que o algoritmo escreve, explica porque é que está errado e corrige-o.

a) Num combate, usas 5 poções, que dão vida a um Pokémon ferido, e queres ver com quantas ficas.

```text
Função usaPocoes(pocoes, usadas)
    pocoes = pocoes - usadas
    Escreve: "Poções usadas: ", usadas

int mochila = 12
usaPocoes(mochila, 5)
Escreve: "Poções na mochila: ", mochila
```

b) A lista dos combates do exercício 12 devia abrir com a linha "Combates do dia", uma só vez.

```text
const NIVEL_FORTE = 50
const PONTOS_FORTE = 400
const PONTOS_NORMAL = 100

Função mostraCombate(numero, nivelAdversario)
    Escreve: "Combate ", numero, ": adversário de nível ", nivelAdversario
    Se nivelAdversario > NIVEL_FORTE
        Escreve: "Recebes ", PONTOS_FORTE, " pontos"
    Senão
        Escreve: "Recebes ", PONTOS_NORMAL, " pontos"
    Escreve: "Combates do dia"

mostraCombate(1, 55)
mostraCombate(2, 49)
```

Rever: [As variáveis da função são da função](../05-testar-depurar-e-melhorar.md#as-variáveis-da-função-são-da-função) e [Escrever uma função](../05-testar-depurar-e-melhorar.md#escrever-uma-função).

<details>
<summary>Pista</summary>

Na alínea a), que variáveis existem depois de a chamada acabar? Na alínea b), conta quantas vezes aparece "Combates do dia", e em que momentos.

</details>

## Critérios de conclusão

- Escrevi cada tabela de casos antes de ler ou de escrever o algoritmo. Têm os casos de cada limite e, quando o enunciado os prevê, os inválidos.
- O meu registo de depuração do exercício 3 tem as três linhas, e o do exercício 4 tem as cinco.
- Quem só ler o registo do exercício 4 percebe o erro e a correção.
- Nos exercícios 5 a 7, contei os passos sempre com a mesma regra.
- As versões novas dos exercícios 6, 7, 14 e 15 escrevem o mesmo que as originais.
- No exercício 8, escrevi o contrato e os casos antes do algoritmo, e a tabela inteira passa.
- As minhas funções só usam os seus parâmetros, as suas variáveis e as constantes.
- Em cada chamada, os argumentos estão pela ordem dos parâmetros.

![Rodapé](../../imagens/rodape.png)
