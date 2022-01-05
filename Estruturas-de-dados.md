# Variáveis

Variáveis são as primeiras estruturas de dados que todo programador aprende. São caracterizadas por ter um nome e armazenar um valor em memória.

São declaradas com `var`.

```js
var variavel = "1"; // Aqui declaro uma variável chamada `variável`, uma cadeia de caracteres, cujo valor é "1".
```

Variáveis podem ter seus valores alterados a qualquer momento do código.

```js
var a = "1";
a = "2";
escreva(a); // escreve 2 na saída
```

## Tipos de dados
### Texto

Variáveis do tipo texto são expressas com `" "` ou `' '`.

```js
var texto = "abc";
var texto2 = 'abc';

escreva("abc"[0]); // a
escreva(texto[-1]); // c
```

### Números

Números são inteiros ou de ponto flutuante (com parte decimal).

```js
var numeroInteiro = 3;

var numeroFlutuante = 8.5;
```

### Vetores

Vetores são variáveis com capacidade de armazenar 0 ou mais valores. São úteis em ocasiões em que é necessário executar uma lógica com múltiplos valores.

A declaração de um vetor é semelhante a uma variável simples, com a diferença de que um número de posições deve ser informado entre colchetes, após o nome da variável.

Vetores são declarados com `[]` e seus elementos são separados por `,`.

```js
var vetor = [1, "2"];
var vetorVazio = [];

escreva([1, "2"][0]); // retorna 1
escreva(vetor[2]); // retorna erro por estar fora do tamanho

var vetor = [1, "2"];
vetor[1] = 3; 
escreva(vetor); // retorna [1, 3]

var vetor = [1, "2"];
vetor[2] = 3; 
escreva(vetor); // retorna [1, 2, 3]

var vetor = [1, "2"];
vetor[3] = 3; 
escreva(vetor); // retorna [1, 2, nulo, 3]
```

### Dicionários

Dicionários são estruturas que contém uma chave de identificação, que é única, e um valor associado a ela: não existe dois elementos distintos em um dicionário com a mesma chave, mas duas chaves diferentes podem ter um mesmo valor.

```js
var dicionario = {}; // declarando dicionário vazio
dicionario = {'a': 'b'}; // atribuindo um dicionário à variável
escreva(dicionario['a']); // retorna 'b'

var dicionario = {};
dicionario['a'] = 'b'; // retorna novo dicionário {'a': 'b'}

var dicionario = {'a': 1};
dicionario['a'] = 2; // retorna novo dicionário {'a': 2}
escreva(dicionario['a']); // retorna 2
```

### Nulo

Estrutura de dados vazia.

```js
var variavel;
escreva(variavel); // retorna "nulo" pois não foi possui valores

var variavelNula = nulo; // também pode ser atribuído explicitamente o valor "nulo"
```

### Lógicas, Binárias ou Booleanos

Tipo de variável que pode conter apenas dois valores: `verdadeiro` ou `falso`.

```js
var variavel1 = verdadeiro;
var variavel0 = falso;
```

## Escopos

Variáveis declaradas no escopo geral podem ser acessadas pelo escopo interno, mas o contrário não é possível.

```js
{
  var a = "1";
}

escreva(a); // sinaliza erro
```

```js
var a = "1";
{
  escreva(a); // escreve 1
}
```

O escopo interno pode alterar variáveis externas sem necessidade de nova declaração.

```js
var a = "1";
{
  a = "2";
}

escreva(a); // escreve 2
```

```js
var a = "1";
{
  var a = "2";
  escreva(a); // escreve 2
}

escreva(a); // escreve 1
```