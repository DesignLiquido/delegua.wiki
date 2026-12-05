Funções são blocos de código que podem ou não devolver um valor ao final de sua execução.

Funções em Delégua podem ser identificadas por um nome ou não. 

# Função com nome

Funções com nome podem ser declaradas usando a palavra-chave `funcao` (ou `função`), seguida de um nome de função, uma lista de argumentos dentro de parênteses, sendo cada elemento separado por vírgula, e, por fim, um bloco de escopo para o corpo da função dentro das chaves de escopo:

```js
funcao principal() {
  escreva("sim!")
}

escreva(principal) // saídas <função principal>
```

Funções com nome são declaradas como variáveis e também vinculadas ao escopo local, como qualquer outra variável.

# Argumentos e parâmetros

Argumentos são variáveis ou constantes, obrigatórias ou opcionais, que são passadas na chamada da função. A passagem é por valor, ou seja, os valores dessas variáveis ou constantes são copiadas para o escopo da função. Variáveis ou constantes copiadas a partir de argumentos são chamadas de parâmetros.

Delégua aceita até 255 argumentos por função. Uma função com mais de 255 argumentos levantará erro. 

Argumentos podem ter um tipo especificado ou não:

```js
função soma3(a, b, c) {
    retorna a + b + c
}

funcao multiplica3(a: numero, b: numero, c: numero) {
    retorna a * b * c
}
```

Se mais argumentos são necessários, ou ainda, se o número de argumentos for variável, até a versão 1.16.3, pode-se usar o operador `*` para indicar que todos os argumentos passados serão agregados a um único parâmetro na execução da função. Por exemplo:

```js
função teste(*argumentos) {
    escreva(argumentos)
}

teste(1, 2, 3) // Escreve "[1, 2, 3]"
```

Neste caso, `*` é um operador de aglutinação de N argumentos em um único parâmetro.

O operador de aglutinação de argumentos só pode ser usado no último argumento da função. Por exemplo, o código abaixo é inválido e levantará erro:

```js
função teste(*argumentos, outroArgumento) {
    escreva(argumentos)
}

teste(1, 2, 3) // Nem executa, porque teremos um erro de avaliação sintática.
```

## Argumento de espalhamento e operador de espalhamento

[A partir da versão 1.17.0 de Delégua](https://github.com/DesignLiquido/delegua/releases/tag/1.17.0), o argumento de aglutinação deixa de existir, sendo substituído por um outro operador mais poderoso: o operador de espalhamento:

```js
função teste(...argumentos) {
    escreva(argumentos)
}

teste(1, 2, 3) // Escreve "[1, 2, 3]"
```

Este operador de espalhamento não funciona apenas com especificações de parâmetros: também pode ser usado como argumento:

```js
var meuVetor = [3, 4, 5]
teste(1, 2, ...meuVetor)
```

Textos, vetores e dicionários podem ter seus elementos espalhados. 

Assim como o operador de aglutinação de argumentos, o operador de espalhamento só pode ser usado no último argumento da função.

```js
função teste(...argumentos, outroArgumento) {
    escreva(argumentos)
}

teste(1, 2, 3) // Nem executa, porque teremos um erro de avaliação sintática.
```

# Função anônima

Delégua permite a criação de funções sem um nome especificado. São usadas normalmente como variáveis em outras funções que peçam como argumento outra função.

Um exemplo disso é a função `mapear()`, função global de Delégua e Égua. O primeiro parâmetro é um vetor de números, e o segundo parâmetro é uma função que `mapear()` chama para cada elemento do vetor.

```js
var funcaoParaMapear = funcao(a) { 
  retorna a * 2
};

escreva(mapear([5, 3], funcaoParaMapear))
```

# Chamada de função

Uma função que retorna dados como resultado. 

```js
var multiplicacaoPorDois = funcao(a) { 
  retorna a * 2
};

multiplicacaoPorDois(3) // retorna 6
```

## Retornos de função e `retorna`

Uma função pode ou não retornar valores de dados processados dentro de funções.

```js
funcao principal() {
  retorna 1
}

var dado = principal() // `dado` recebe o valor retornado por `principal()`
escreva(dado) // imprimirá 1
```

`retorna` é uma construção especial que, além de definir qual o valor a ser retornado, também quebra a execução no momento em que é chamada.

```js
funcao principal() {
  escreva("a") // saída a
  retorna
  escreva("b") // nunca executa, pois `retorna` finaliza a execução da função, quebrando seu fluxo na linha em que é executada.
}

var dado = principal() // `dado` recebe o valor `nulo` devido a nada ter sido retornado.
escreva(dado) // Saída nula
```

`retorna` pode opcionalmente utilizar parênteses:

```js
funcao principal() {
  retorna(1)
}
```

Também pode ser usada quantas vezes for necessário dentro de uma função. Por exemplo, uma implementação do cálculo da [sequência de Fibonacci](https://pt.wikipedia.org/wiki/Sequ%C3%AAncia_de_Fibonacci) pode ser implementada da seguinte forma:

```js
funcao fibonacci(n) {
  se n == 0 {
    retorna 0
  }
    
  se n == 1 {
    retorna 1
  }

  var n1 = n - 1
  var n2 = n - 2
  var f1 = fibonacci(n1)
  var f2 = fibonacci(n2)
  retorna f1 + f2
}

escreva(fibonacci(6)) // Escreve '8'.
```

## Retorno estruturado

[A partir da versão 1.29.0 de Delégua](https://github.com/DesignLiquido/delegua/releases/tag/1.29.0), quando o tipo de retorno de uma função é uma classe, `retorna` aceita uma lista de campos e valores entre chaves, em vez de uma chamada explícita ao construtor da classe:

```js
classe Ponto {
    x: número
    y: número

    construtor(x: número, y: número) {
        isto.x = x
        isto.y = y
    }
}

funcao origem(): Ponto {
    retorna {
        x: 0,
        y: 0,
    }
}

var p = origem()
escreva(p.x, p.y) // Escreve '0 0'.
```

O código acima é equivalente a `retorna Ponto(0, 0)`. Cada campo corresponde a um parâmetro do construtor da classe, pelo nome, e não pela posição. Por isso, os campos podem ser escritos em qualquer ordem:

```js
funcao invertido(p: Ponto): Ponto {
    retorna { y: p.x, x: p.y } // Equivale a `Ponto(p.y, p.x)`.
}
```

A vírgula depois do último campo é opcional. O retorno estruturado também pode ser usado em métodos que devolvem a própria classe:

```js
classe Ponto {
    x: número
    y: número

    construtor(x: número, y: número) {
        isto.x = x
        isto.y = y
    }

    trocado(): Ponto {
        retorna { x: isto.y, y: isto.x }
    }
}
```

Campos que não existem no construtor, assim como parâmetros do construtor que ficaram de fora, levantam erro de avaliação sintática:

```js
funcao origem(): Ponto {
    retorna { x: 0, z: 1 } // Erro: O construtor de 'Ponto' não tem parâmetro 'z'. Parâmetros: x, y.
}

funcao eixoX(): Ponto {
    retorna { x: 0 } // Erro: Falta o campo 'y' no retorno estruturado de 'Ponto'.
}
```

Se a classe é importada de outro módulo e seu construtor não é conhecido no momento da avaliação sintática, os valores são passados ao construtor na ordem em que os campos foram escritos.

Se o tipo de retorno da função não é uma classe, as chaves continuam sendo um [dicionário](https://github.com/DesignLiquido/delegua/wiki/Estruturas-de-dados-elementares#dicionário), como sempre foram:

```js
funcao dados(): dicionário {
    retorna { "a": 1 } // Dicionário, não retorno estruturado.
}
```