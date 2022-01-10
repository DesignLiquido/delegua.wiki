## Enquanto

As declarações `enquanto` de Delégua operam de maneira semelhante à maioria das linguagens. O laço de repetição `enquanto` leva uma condição e um corpo, com o corpo continuando a executar enquanto a condição é avaliada como verdadeira. A verificação da verdade é feita antes de cada vez que o corpo é executado, o que significa que nenhuma execução é garantida.

```js
// Laço de repetição infinito
enquanto (verdade) {
  escreva("sim");
}
```

## Para

Para declarações dentro de Delégua, usamos 4 argumentos: um inicializador, uma condição, um passo e um corpo. Qualquer um pode ficar em branco. O inicializador é executado antes do laço de repetição 'para', a condição que decide se o corpo continua e executar, da mesma forma que um laço de repetição 'enquanto', que faz com que corpo seja executado e a etapa a ser executada após o corpo durante cada laço de repetição. A instrução 'para' obtém o inicializador, a condição e a etapa entre parênteses, separados por ponto e vírgula e, em seguida, uma instrução de bloco para o corpo.

```js
// Escreva os numeros de 0-4
// Inicializador, condição, etapa
para (var i = 0; i < 5; i = i + 1) {
  // corpo
  escreva(i);
}

// Inicializador e etapa emitida
// Imprime infinitamente devido à condição ser sempre verdadeira
para (; verdade; ) {
  escreva("sim");
}
```

## Fazer - enquanto

Em Delégua, a instrução 'fazer' e 'enquanto' atuam de maneira semelhante à maioria dos idiomas - a palavra-chave 'fazer' é declarada, seguida por um bloco para o corpo, uma palavra-chave 'enquanto' e, em seguida uma condição entre parênteses. Diferentemente das instruções 'enquanto', o teste da condição para decidir se continua a executar o corpo é feito após cade execução do corpo, o que significa que o corpo é garantido para executar pelo menos uma vez.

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