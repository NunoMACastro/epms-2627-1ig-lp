![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: GitHub e remotos

Praticas o envio e a receção de commits, a leitura do `git status` com um remoto e os cuidados com a conta do GitHub. Os exercícios 1 a 9 são obrigatórios. Trabalha numa pasta `ficha-git-03`, em Documentos, com as respostas num ficheiro `respostas.md`, cada uma com o número e a letra. Para rever: o [guia do tema](../03-github-e-remotos.md) e o [laboratório](../laboratorios/03-github-e-remotos-laboratorio.md).

## Os dois projetos

A `filmes` é a pasta que usaste nas fichas dos temas 01 e 02, dentro da `ficha-git-01`, com a tag `v1.0`. Se te falta a pasta, faz primeiro os exercícios 2 e 6 [da ficha 01](01-versoes-e-ambiente-exercicios.md). Se te falta a tag, faz os exercícios 3, 4, 6 e 8 [da ficha 02](02-historico-e-documentacao-exercicios.md).

O torneio de jogos de tabuleiro da escola tem uma lista dos jogos, num ficheiro `jogos.md`. A Rita trabalha na lista na escola e em casa, com um repositório remoto que as duas pastas partilham.

## Exercício 1: Que comando usar

Para cada situação, escreve o comando do Git que a resolve.

**a)** Num computador novo, a Rita quer uma pasta com a lista e o histórico inteiro, que está no remoto, `../torneio-remoto.git`.

**b)** No fim da aula, ela quer que o remoto fique com os commits que fez.

**c)** Tem um repositório local que ainda não tem remoto, e quer ligá-lo a uma pasta `../torneio-remoto.git`.

**d)** Marcou a lista com a tag `v1.0`, e quer que a tag chegue ao remoto.

Rever: [Clonar copia um repositório inteiro](../03-github-e-remotos.md#clonar-copia-um-repositório-inteiro), [O remoto tem um nome e um endereço](../03-github-e-remotos.md#o-remoto-tem-um-nome-e-um-endereço) e [As tags enviam-se à parte](../03-github-e-remotos.md#as-tags-enviam-se-à-parte).

## Exercício 2: Um remoto para os filmes

Abre a `filmes` numa janela do VS Code só dela. Ao lado, cria uma pasta que faz de GitHub, `filmes-remoto.git`. Liga a `filmes` a ela e envia para lá o histórico e a tag `v1.0`. Cola no `respostas.md` a resposta do envio da tag e a primeira linha do `git log --oneline`, que tem de mostrar também o `origin/main`.

Rever: [O remoto tem um nome e um endereço](../03-github-e-remotos.md#o-remoto-tem-um-nome-e-um-endereço), [O git push envia os commits](../03-github-e-remotos.md#o-git-push-envia-os-commits) e [As tags enviam-se à parte](../03-github-e-remotos.md#as-tags-enviam-se-à-parte).

## Exercício 3: Ler o git status com um remoto

Estas são as primeiras linhas de três respostas do `git status`, em momentos diferentes, numa pasta da Rita. Para cada uma, diz por palavras tuas o que tem a pasta e o que tem o remoto. Escreve também o comando, ou os comandos, que a Rita deve correr a seguir.

**a)**

```text
On branch main
Your branch is ahead of 'origin/main' by 2 commits.
```

**b)**

```text
On branch main
Your branch is behind 'origin/main' by 1 commit, and can be fast-forwarded.
```

**c)**

```text
On branch main
Your branch and 'origin/main' have diverged,
and have 1 and 1 different commits each, respectively.
```

Rever: [Antes de começar, pull; no fim, push](../03-github-e-remotos.md#antes-de-começar-pull-no-fim-push).

## Exercício 4: Os filmes noutro computador

Faz de conta que estás noutro computador. A partir do `filmes-remoto.git`, e com um só comando do Git, cria uma pasta `filmes-casa`, ao lado das outras. Abre-a numa janela só dela e configura lá uma identidade inventada.

Acrescenta um filme na `filmes-casa` e faz com que ele apareça no `filmes.md` da pasta `filmes`, sem o escreveres lá.

**a)** Escreve no `respostas.md` os comandos do Git que usaste, pela ordem, e diz em que pasta correste cada um.

**b)** O `rascunho.txt` está na `filmes-casa`? Porquê?

Rever: [Clonar copia um repositório inteiro](../03-github-e-remotos.md#clonar-copia-um-repositório-inteiro), [O git pull junta os commits do remoto aos teus](../03-github-e-remotos.md#o-git-pull-junta-os-commits-do-remoto-aos-teus) e [O .gitignore diz o que fica de fora](../01-versoes-e-ambiente.md#o-gitignore-diz-o-que-fica-de-fora).

## Exercício 5: O fetch e o pull

A pasta da escola foi criada com `git init`, ligada ao remoto com `git remote add` e enviada com `git push -u origin main`. A pasta e o remoto estão iguais, no commit `b75bb08`. Em casa, a Rita acrescenta a batalha naval à lista e envia o commit, que fica com o código `be759f1`. De volta à escola, corre o `git fetch`.

**a)** Depois do `git fetch`, o `jogos.md` da escola já tem a batalha naval?

**b)** Depois do `git fetch`, em que commit está o `main` da escola, e em que commit está o `origin/main`?

**c)** A seguir, a Rita corre o `git pull`. O que muda, e em que commit ficam o `main` e o `origin/main`?

**d)** Na pasta da escola, que nome guarda o que se sabe do `main` do remoto? Que comando ligou o `main` da escola a ele, e que parte desse comando o fez?

Rever: [O git fetch traz os commits sem mexer nos teus ficheiros](../03-github-e-remotos.md#o-git-fetch-traz-os-commits-sem-mexer-nos-teus-ficheiros) e [O git push envia os commits](../03-github-e-remotos.md#o-git-push-envia-os-commits).

## Exercício 6: Um envio recusado

Nas duas pastas dos filmes, faz com que um envio seja recusado:

1. na `filmes-casa`, acrescenta um filme ao fim do `filmes.md`, faz o commit e envia-o;
2. na `filmes`, sem trazeres nada do remoto, muda a frase do `README.md`, faz o commit e tenta enviá-lo.

A resposta do segundo envio tem de ter esta linha:

```text
 ! [rejected]        main -> main (fetch first)
```

Depois, resolve a recusa. No fim, a `filmes`, a `filmes-casa` e o remoto têm o filme novo e a frase nova.

**a)** Porque é que o Git recusou o envio? Que comandos usaste para resolver a recusa, e em que pasta correste cada um?

**b)** Quantos commits novos ganhou o histórico da `filmes`, em relação a antes do `git push` recusado? Explica porquê.

Rever: [Antes de começar, pull; no fim, push](../03-github-e-remotos.md#antes-de-começar-pull-no-fim-push).

## Exercício 7: O que fica onde

Os portáteis da escola têm uma só conta do Windows para todos os alunos. Para cada coisa da lista, diz onde fica, ou se não fica em lado nenhum. Diz também o que consegue fazer com ela um colega que use o mesmo portátil a seguir a ti.

**a)** A tua sessão do `gh`, depois de correres o `gh auth logout`.

**b)** A tua sessão do `gh`, se te esqueceres do `gh auth logout` no fim da aula.

**c)** A palavra-passe da tua conta do GitHub.

**d)** O email privado do GitHub, que configuraste na pasta do jogo com `git config user.email`.

**e)** O teu nome e apelido, nos commits do jogo do galo: no repositório privado do GitHub e na pasta do jogo, no portátil.

Rever: [A conta e o email privado](../03-github-e-remotos.md#a-conta-e-o-email-privado), [Sais do GitHub com gh auth logout](../03-github-e-remotos.md#sais-do-github-com-gh-auth-logout) e [Um repositório privado no GitHub](../03-github-e-remotos.md#um-repositório-privado-no-github).

## Exercício 8: Duas pastas sincronizadas

Dentro da pasta da ficha, cria a pasta `torneio`, com o ficheiro `jogos.md`, copiado tal como está:

```text
# Jogos do torneio

1. Xadrez
2. Damas
3. Quatro em linha
```

Abre a `torneio` numa janela do VS Code só dela. Põe-na no Git, com uma identidade inventada e o mesmo `.gitignore` do laboratório do tema 01, e faz o primeiro commit. Depois, sem GitHub, faz com que esta história aconteça:

1. o histórico vai para uma pasta que faz de GitHub, `torneio-remoto.git`, ao lado da `torneio`;
2. uma segunda pasta, `torneio-casa`, ao lado das outras, recebe o histórico inteiro;
3. na `torneio-casa`, a lista ganha um quarto jogo, "Batalha naval", num commit que chega ao remoto;
4. a `torneio` fica com esse commit e com a batalha naval no `jogos.md`;
5. na `torneio`, a versão fica marcada com uma tag anotada, `v1.0`, e a `torneio-casa` passa a ter essa tag, sem a criar lá.

No fim, o `git log --oneline` das duas pastas mostra os mesmos dois commits, com a tag. Cola no `respostas.md` a resposta do `git log --oneline` de cada pasta, e os comandos que levaram a tag à `torneio-casa`.

Rever: [Para treinar, uma pasta faz de GitHub](../03-github-e-remotos.md#para-treinar-uma-pasta-faz-de-github), [As tags enviam-se à parte](../03-github-e-remotos.md#as-tags-enviam-se-à-parte) e [O git fetch traz os commits sem mexer nos teus ficheiros](../03-github-e-remotos.md#o-git-fetch-traz-os-commits-sem-mexer-nos-teus-ficheiros).

<details>
<summary>Pista</summary>

Antes de cada comando, confirma no fim da linha do terminal em que pasta estás. Os comandos que criam e copiam pastas levam `../`, para a pasta nova ficar ao lado, e não dentro.

</details>

## Exercício 9: As duas pontas da lista

Nas pastas do exercício 8, escreve na `torneio` uma frase por baixo do título do `jogos.md`, e faz o commit sem enviar. Na `torneio-casa`, acrescenta um quinto jogo no fim da lista, faz o commit e envia. Faz com que as duas alterações cheguem às duas pastas e ao remoto.

Cola no `respostas.md` a resposta do `git log --oneline --graph -4`. O `--graph` desenha à esquerda as linhas que ligam os commits: cada `*` é um commit, e o mais recente está em cima. Explica o desenho, comparado com o diagrama do commit de junção do guia.

Rever: [Antes de começar, pull; no fim, push](../03-github-e-remotos.md#antes-de-começar-pull-no-fim-push).

## Critérios de conclusão

- O `respostas.md` responde aos exercícios 1 a 9, cada resposta com o número e, quando a há, a letra.
- A `filmes` e a `filmes-casa` têm o mesmo histórico e a tag `v1.0`. Têm também os dois filmes que acrescentaste na `filmes-casa` e a frase nova do README.
- A `torneio`, a `torneio-casa` e a `torneio-remoto.git` estão na pasta da ficha, lado a lado, com o mesmo histórico e a tag `v1.0`.
- O `respostas.md` tem o `git log --oneline` da `torneio` e da `torneio-casa`, como ficou no fim do exercício 8, e os comandos da tag. Do exercício 9, tem o desenho e a explicação.
- Nenhum commit tem o teu email verdadeiro.

![Rodapé](../../imagens/rodape.png)
