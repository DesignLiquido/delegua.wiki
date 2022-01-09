# Variáveis

Variáveis são as primeiras estruturas de dados que todo programador aprende. São caracterizadas por ter um nome e armazenar um valor em memória.

São declaradas com `var`.

```js
var variavel = "1"; // Aqui declaro uma variável chamada `variável`, um texto, cujo valor é "1".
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

Por definição, variáveis e literais do tipo texto são vetores (ver mais abaixo).

### Números

Números são inteiros ou de ponto flutuante (com parte decimal). Por padrão, todos os números são armazenados como ponto flutuante.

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
escreva(vetor[2]); // retorna erro por índice solicitado ser maior que o tamanho do vetor
```

Vetores podem ter valores de diferentes tipos:

```js
var vetor = [1, "2"];
vetor[1] = 3; 
escreva(vetor); // retorna [1, 3]
```

Vetores aumentam de tamanho dinamicamente caso necessário:

```js
var vetor = [1, "2"];
vetor[2] = 3; 
escreva(vetor); // retorna [1, 2, 3]
```

Caso uma nova posição no vetor seja maior que o tamanho, todas as posições entre o último elemento anterior e o novo último elemento são preenchidas com `nulo`:

```js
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
escreva(variavel); // retorna `nulo` pois variável não possui valor

var variavelNula = nulo; // também pode ser atribuído explicitamente o valor `nulo`
```

### Lógicas, Binárias ou Booleanos

Tipo de variável que pode conter apenas dois valores: `verdadeiro` ou `falso`.

```js
var variavel1 = verdadeiro;
var variavel0 = falso;
```

## Comparação de igualdade

Para que dois objetos sejam comparados como verdade, eles devem ser do mesmo tipo e do mesmo valor. Caso os objetos sejam de diferentes tipos, ainda que o valor seja semelhante, a comparação de igualdade resultará no valor `falso`.

Considere os seguintes exemplos:

```js
1 == 1; // Verdade
"1" == "1"; // Verdade
nulo == nulo; // Verdade

"1" == "2"; // Falsa
1 == 2; // Falsa
1 == "1"; // Falsa
```

# Classes

A linguagem Delégua suporta orientação a objetos nativamente.

## Criando uma classe

Uma classe é criada com a palavra reservada `classe`:

```js
classe Teste {}
```

## Instanciando um objeto de uma classe

A instância de uma classe, ou seja, um objeto, é criada a partir da chamada do construtor de uma classe, ou seja, uma função cujo nome é o nome da classe:

```js
classe Teste {}

var teste = Teste();
escreva(teste); // escreve "<Teste instância>"
```

## Construtor

Construtor é um método padrão que é automaticamente chamado ao instanciar a classe.

```js
classe Teste {
  construtor() {
    escreva("começou");
  }
}

var teste = Teste(); // escreve "começou"
```

Como qualquer outra função, um construtor pode ter ou não argumentos. 

## Métodos

Métodos são funções de uma classe cujo nome é diferente do nome da classe. Diferentemente de funções, são criados sem a palavra chave de função.

```js
classe Teste {
  testeFuncao() {
    escreva("olá");
  }
}
```

Esses métodos podem ser acessados pela instância com `.`.

```js
classe Teste {
  testeFuncao() {
    escreva("olá");
  }
}

var teste = Teste();
teste.testeFuncao(); // escreve "olá"
```

## Isto

Dentro de cada instância de método existe a palavra reservada `isto`, que representa a instância da classe, ou o objeto, propriamente dito. Ela é auto declarativa.

```js
classe Teste {
  construtor() {
    escreva(isto);
  }
}

var teste = Teste(); // escreve "<Teste instância>"
```

## Propriedade

Uma propriedade (ou estado, em Égua), é uma variável dentro de uma classe. O acesso a propriedades (ler e definir) pode ser feito usando a palavra reservada `isto`.

```js
classe Teste {
  testeFuncao() {
    isto.a = 100;
    escreva(isto.a); // escreve "100"
  }
}

var teste = Teste();
teste.testeFuncao();
```

## Herança

Em Delégua, é possível criar uma classe filho a partir de uma classe ancestral, mantendo as suas características iniciais e permitindo a inclusão de novos elementos de classe, como propriedades, construtores e métodos.

```js
classe Animal {}

classe Cachorro herda Animal {}
```


```js
classe Animal {
  corre() {
    escreva("correndo");
  }
}

classe Cachorro herda Animal {}

var thor = Cachorro();

thor.corre();
```

É possível também fazer a chamada de um método pertencente a uma classe ancestral na classe herdada, basta usar a declaração `super`.

```js
classe A {
  data(data) {
    escreva(data);
  }
}

classe B herda A {
  construtor(data) {
    super.data(data);
  }
}

var a = B("13/12/1981");
```
