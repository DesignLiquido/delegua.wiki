## Se - Se não se - Se não 

Delégua fornece instruções `se`, `se não se` e `se não` para um fluxo condicional. 

Instruções `se não se` e `se não` devem ser anexadas a uma instrução `se` e são opcionais. Você pode fornecer apenas mais uma declaração. Cada declaração é seguida por um corpo que é executado de acordo com a condição da declaração. O corpo de uma instrução `se` é executado se a condição for avaliada como verdadeira, caso contrário, quaisquer instruções `se não se` anexadas serão avaliadas na ordem fornecida e se qualquer uma dessas condições avaliadas como verdadeira, seus corpos serão executados. Apenas um bloco `se não se` pode ser executado. Se a instrução `se` não for executada e nenhuma instrução `se não se` executada, o bloco `se não` será executado, se fornecido.

```js
// Escreva "sim"
se (verdade) {
  escreva('sim');
}

// Escreva "correspondente 2"
var a = 2;
se (a == 1) {
  escreva('correspondente 1');
} senao se (a == 2) {
  escreva('correspondente 2');
} senao {
  escreva('sem valor correspondente');
}

// Escreva "sem comparação"
var a = 3;
se (a == 1) {
  escreva('correspondente 1');
} senao se (a == 2) {
  escreva('correspondente 2');
} senao {
  escreva('Sem valor correspondente');
}
```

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

## Caso - escolha 

As instruções 'caso' e 'escolha' em Delégua são uma maneira eficiente de encadear várias instruções 'se'. A sintaxe requer um valor (que é comparado a cada caso), ramificações de caso e uma ramificação padrão opcional. No início da 'escolha', o valor é avaliado e comparado ao valor de cada ramificação de 'caso' - se os valores corresponderem, o corpo do 'caso' relevante será executado e se nenhum 'caso' for executado, o corpo padrão será executado, se fornecido.

```js
// Escreva "correspondente à opção 2"
escolha (1) {
  caso "1":
    escreva("correspondente à opção 1");

  caso 1:
    escreva("correspondente à opção 2");

  padrao:
    escreva("Sem opção correspondente");
}

// Escreva "Sem opção correspondente"
escolha (2) {
  caso "1":
    escreva("correspondente à opção 1");

  caso 1:
    escreva("correspondente à opção 2");

  padrao:
    print("Sem opção correspondente");
}
```