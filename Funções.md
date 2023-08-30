Funções são blocos de código que podem ou não devolver um valor ao final de sua execução.

Funções em Delégua podem ser identificadas por um nome ou não. 

# Função com nome

Funções com nome podem ser declaradas usando a palavra-chave `funcao` (ou `função`), seguida de um nome de função, uma lista de parâmetros dentro de parênteses, sendo cada elemento separado por vírgula (argumentos), e, por fim, um bloco de escopo para o corpo da função dentro das chaves de escopo:

```js
funcao principal() {
  escreva("sim!")
}

escreva(principal) // saídas <função principal>
```

Funções com nome são declaradas como variáveis e também vinculadas ao escopo local, como qualquer outra variável.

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

## Retorno

Uma função pode ou não retornar valores do dado processado.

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

`retorna` pode utilizar parênteses:

```js
funcao principal() {
  retorna(1)
}
```

Também pode ser usada quantas vezes for necessária dentro de uma função. Por exemplo, uma implementação do cálculo da [sequência de Fibonacci](https://pt.wikipedia.org/wiki/Sequ%C3%AAncia_de_Fibonacci) pode ser implementada da seguinte forma:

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