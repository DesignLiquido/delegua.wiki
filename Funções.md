Funções são blocos de código que podem ou não devolver um valor ao final de sua execução.

Funções em Delégua podem ser identificadas por um nome ou não. 

# Função com nome

Funções com nome podem ser declaradas usando a palavra-chave `funcao` (ou `função`), seguida de um nome de função, uma lista de argumentos dentro de parênteses, sendo cada elemento separado por vírgula, e, por fim, um bloco de escopo para o corpo da função dentro das chaves de escopo:

```js
funcao principal() {
  escreva("sim!")
}

escreva(principal) // saídas <função nome=principal />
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

## Argumentos com tipo

Quando um argumento tem tipo, o valor passado precisa ser compatível com esse tipo. Algumas conversões são feitas automaticamente: um número com parte decimal passado a um argumento `inteiro` tem sua parte decimal descartada, e qualquer valor passado a um argumento `texto` é convertido para texto. Valores incompatíveis geram erro de execução:

```js
funcao g(x: inteiro) {
    retorna x
}

escreva(g(1.7)) // 1
escreva(g("a")) // Erro: O argumento 'x' da função 'g' é do tipo 'inteiro' e não pode receber um valor do tipo 'texto'.

funcao h(t: texto) {
    retorna t
}

escreva(h(verdadeiro)) // verdadeiro, como texto
```

As mesmas regras de [variáveis com tipo explícito](https://github.com/DesignLiquido/delegua/wiki/Estruturas-de-dados-elementares#tipos-de-dados) valem para argumentos: tipos de referência (`texto`, vetores, dicionários e classes) aceitam `nulo`, escalares exigem `?` (`inteiro?`, `lógico?` etc.) para aceitar `nulo`, tipos compostos como `inteiro[]` e `dicionario<texto, inteiro>` são verificados, e o argumento mantém seu tipo se receber outro valor dentro da função.

Vetores são armazenados no montão e, portanto, passados **por referência** — inclusive quando passados a um parâmetro tipado como `T[]` (por exemplo, um vetor de `número` passado a um parâmetro `inteiro[]` mantém a mesma referência). Quando quiser passar uma cópia independente, use [`clonar()`](https://github.com/DesignLiquido/delegua/wiki/Funções-nativas#clonar):

```js
var guardado: inteiro[] = []
funcao guardar(v: inteiro[]) { guardado = v }

var v = [1, 2]
guardar(v)
v[0] = 9
escreva(guardado[0]) // 9 (mesma referência)

guardar(clonar(v))
v[0] = 5
escreva(guardado[0]) // 9 (cópia independente)
```

Parâmetros existem apenas dentro do escopo da função. Eles não ficam visíveis fora dela, mesmo que exista uma variável com o mesmo nome no escopo de fora.

## Valores padrão

Argumentos podem ter valores padrão, usados quando a chamada não informa um valor para o argumento:

```js
funcao g(a, b = 2) {
    retorna a + b
}

escreva(g(3)) // 5
```

[A partir da versão 1.30.0 de Delégua](https://github.com/DesignLiquido/delegua/releases/tag/1.30.0), o valor padrão pode ser qualquer expressão, inclusive chamadas de funções, operadores ternários e o operador Elvis, e pode usar os parâmetros anteriores:

```js
funcao h(a, b = a, c = a * 2, d = a > 0 ? "positivo" : "não positivo") {
    retorna [a, b, c, d]
}

escreva(h(5)) // [5, 5, 10, "positivo"]
```

O valor padrão é avaliado a cada chamada em que o argumento não é informado. A única expressão não aceita é a atribuição: `funcao f(a = x = 1) { }` é um erro de sintaxe.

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

Uma função anônima atribuída a uma variável pode chamar a si mesma pelo nome da variável:

```js
var fat = funcao(n) {
    se (n <= 1) { retorna 1 }
    retorna n * fat(n - 1)
}

escreva(fat(5)) // 120
```

# Funções aninhadas

Funções podem ser declaradas dentro de outras funções. Funções declaradas no mesmo escopo podem chamar umas às outras, independentemente da ordem de declaração:

```js
funcao fora(x) {
    funcao par(n) {
        se (n == 0) { retorna verdadeiro }
        retorna impar(n - 1)
    }

    funcao impar(n) {
        se (n == 0) { retorna falso }
        retorna par(n - 1)
    }

    retorna par(x)
}

escreva(fora(4)) // verdadeiro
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

O mesmo acontece com uma função que não usa `retorna`: seu resultado é `nulo`. Por exemplo, `mapear()` com uma função sem `retorna` produz um vetor de valores nulos.

## Tipo de retorno

O tipo de retorno de uma função pode ser informado após os parênteses dos argumentos. O valor retornado segue as mesmas regras de conversão dos argumentos com tipo, e um valor incompatível gera erro de execução:

```js
funcao g(x): inteiro {
    retorna x
}

escreva(g(2.5)) // 2
escreva(g("a")) // Erro: A função 'g' deve retornar um valor do tipo 'inteiro', mas retornou um valor do tipo 'texto'.
```

[A partir da versão 1.31.1 de Delégua](https://github.com/DesignLiquido/delegua/releases/tag/1.31.1), tanto parâmetros quanto tipos de retorno aceitam [tipos escalares anuláveis](https://github.com/DesignLiquido/delegua/wiki/Estruturas-de-dados-elementares#tipos-escalares-anuláveis) com `?`:

```js
funcao buscar(x: inteiro?): inteiro? {
    se x == nulo { retorna nulo }
    retorna x + 1
}

escreva(buscar(nulo))       // nulo
escreva(buscar(4) ?: 0)     // 5
```

Escrever uma função mostra seus argumentos e seu tipo de retorno:

```js
funcao g(x: inteiro): inteiro {
    retorna x
}

escreva(g) // <função nome=g argumentos=<x: inteiro> retorna=<inteiro> />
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