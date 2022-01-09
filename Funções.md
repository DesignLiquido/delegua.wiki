Funções em Delégua podem seridentificadas por um nome ou não. 

# Função com nome

Funções com nome podem ser declaradas usando a palavra-chave `funcao`, seguida de um nome de função, uma lista de parâmetros dentro de parênteses, sendo cada elemento separado por vírgula (argumentos) e por fim um bloco de escopo para o corpo da função, dentro das chaves de escopo:

```js
funcao principal() {
  escreva("sim!");
}

escreva(principal); // saídas <função principal>
```

Funções com nome são declaradas como variáveis e também vinculadas ao escopo local como variáveis normais.

# Função anônima

Delégua permite a criação de funções sem um nome especificado. São usadas normalmente como variáveis, em outras funções que peçam como argumento outra função.

Um exemplo disso é a função `mapear()`, função global de Delégua e Égua. O primeiro parâmetro é um vetor de números, e o segundo parâmetro é uma função que `mapear()` chama para cada elemento do vetor.

```js
var funcaoParaMapear = funcao(a) { 
  retorna a * 2; 
};

escreva(mapear([5, 3], funcaoParaMapear));
```

# Chamada de função

Uma função que retorna dados como resultado. 

```js
var multiplicacaoPorDois = funcao(a) { 
  retorna a * 2; 
};

multiplicacaoPorDois(3); // retorna 6
```

## Retorno

Uma função retorna valores do dado processado.

```js
funcao principal() {
  retorna 1;
}

var dado = principal(); // `dado` se torna igual ao valor retornado por `principal()`
escreva(dado); // 1
```

```js
funcao principal() {
  escreva("a"); // saída a
  retorna;
  escreva("b"); // nunca executa, pois `retorna` finaliza a execução da função, quebrando seu fluxo na linha em que é executada.
}

var dado = principal(); // `dado` recebe o valor `nulo`, devido a nada ter sido retornado.
escreva(dado); // Saída nula
```
