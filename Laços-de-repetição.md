## Enquanto

As declarações `enquanto` de Delégua operam de maneira semelhante à maioria das linguagens. O laço de repetição `enquanto` funciona com uma condição e um bloco de escopo, com o bloco de escopo continuando a executar enquanto a condição é avaliada como verdadeira. A verificação da verdade é feita antes de cada vez que o corpo é executado, o que significa que nenhuma execução do bloco de escopo é garantida.

```js
// Laço de repetição infinito
enquanto (verdadeiro) {
  escreva("sim");
}
```

## Para

Para declarações dentro de Delégua, usamos 4 argumentos: um inicializador, uma condição, um passo e um bloco de escopo. Qualquer um pode ficar em branco. 

O inicializador é a primeira instrução executada no comando 'para'. Logo após, é executada a condição que decide se o corpo continua e executar, da mesma forma que um laço de repetição 'enquanto', que faz com que um bloco de escopo seja executado, e por último, a etapa a ser executada após o bloco de escopo durante cada laço de repetição. 

A instrução 'para' obtém o inicializador, a condição e a etapa entre parênteses, separados por ponto e vírgula e, em seguida, uma instrução de bloco de escopo, que contém a série de passos a serem repetidos.

```js
// Escreva os números inteiros de 0-4
// Inicializador, condição, etapa
para (var i = 0; i < 5; i = i + 1) {
  // bloco de escopo
  escreva(i);
}

// Inicializador e etapa emitida
// Imprime infinitamente devido à condição ser sempre verdadeira
para (; verdadeiro; ) {
  escreva("sim");
}
```

## Fazer - enquanto

Em Delégua, a instrução 'fazer' e 'enquanto' atuam de maneira semelhante à maioria dos idiomas - a palavra-chave 'fazer' é declarada, seguida por um bloco de escopo com as instruções a serem repetidas, uma palavra-chave 'enquanto' e, em seguida uma condição entre parênteses. 

Diferentemente das instruções 'enquanto', o teste da condição para decidir se continua a executar o bloco de escopo é feito após cade execução do bloco de escopo, o que significa que o bloco de escopo é garantido para executar pelo menos uma vez.

```js
// 'sim' é escrito uma vez
fazer {
  escreva("sim");
} enquanto (falso)

// Escreve números de 0-4
var i = 0;
fazer {
  escreva(i);
  i = i + 1;
} enquanto (i < 5)
```