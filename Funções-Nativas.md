# Entrada e Saída

Delégua possui o método `escreva()`, que aceita N argumentos. 

Exemplos: 

```js
escreva(1) // Irá escrever 1
var a = 'Texto'
escreva(a) // Irá escrever 'Texto'
escreva(a, 1, 2, 3) // Irá escrever 'Texto' 1 2 3
```

Em Égua Clássico, `escreva()` aceita apenas um argumento.

Por padrão, `escreva()` chama `console.log()` do JavaScript, mas outro método pode ser passado na inicialização de Delégua para ser usado. Por exemplo, numa página Web, você pode querer escrever diretamente no HTML usando uma função customizada do JavaScript. 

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
O valor gerado aleatoriamente nunca será igual ao número máximo passado pra função: sempre será um a menos que o máximo.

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

# Funções para Vetores

## `mapear`

Percorre um vetor executando uma função para cada item desse mesmo vetor.

```js
var array = [1, 2, 3];

var fn = funcao(valor){
  retorna valor * 2;
};

escreva(mapear(array, fn));
// [2, 4, 6]
```

## `ordenar`

Delégua, assim como Égua, fornece a função `ordenar()` para realizar a ordenação dos valores em ordem crescente. Esta função só aceita vetores.

```js
// Vetor de strings
var vetorNomes = ["Lucas", "Heictor", "Julio", "Brennus", "Arleson"];

// Vetor de números
var vetorNumeros = [1, 2, 6, 7, 3, 4];

vetorNomes = ordenar(vetorNomes);
escreva(vetorNomes);
// Saída: Arleson, Brennus, Heictor, Julio, Lucas

vetorNumeros = ordenar(vetorNumeros);
escreva(vetorNumeros);
// Saída: 1, 2, 3, 4, 6, 7
```

## `tamanho`

Retorna o número de elementos que compõem um vetor.

```js
// Vetor de strings
var vetorNomes = ["Lucas", "Heictor", "Julio", "Brennus", "Arleson"];
var texto = "Egua";

escreva(tamanho(vetorNomes));
// 5

escreva(tamanho(texto));
// 4
```