# Aleatoriedade

Delégua possui duas funções para geração de variáveis aleatórias.

## `aleatorio`

Retorna um número real aleatório entre 0 e 1.

```js
var numeroAleatorio = aleatorio();

escreva(numeroAleatorio);
// 0.8540051495195808
```

## `aleatorioEntre`

Retorna um número inteiro aleatório entre os valores passados para a função. O primeiro parâmetro é o número `mínimo` e o segundo é o `máximo`.
O valor gerado aleatoriamente nunca será igual ao número máximo passado para a função: sempre será um a menos que o máximo.

```js
var numeroAleatorio = aleatorioEntre(1, 9);
escreva(numeroAleatorio); // Retornará um valor entre 1 e 8.
```

# Conversões de tipos

## `inteiro`

Converte um número flutuante ou texto, que não apresente letras, em um número inteiro.

```js
// Variável para teste
var testeTexto = "111";

escreva(111 + inteiro(testeTexto));
// 222
```

## `real`

Converte um número inteiro ou texto, que não apresente letras, em um número flutuante.

```js
// Variável para teste
var testeTexto = "504.69";

escreva(0.01 + real(testeTexto));
// 504.7
```

## `texto`

Transforma números flutuantes ou inteiros em texto.

```js
// Variável para teste
var testeNumero = 123;

escreva("123" + texto(testeNumero));
// 123123
```

# Funções para vetores

## `concatenar`

Concatena um vetor com outro.

```js
var vetor = [1, 2, 3];

escreva(vetor.concatenar([4, 5, 6]));
// [1, 2, 3, 4, 5, 6]
```