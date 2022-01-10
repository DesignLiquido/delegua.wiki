## Se - Se não se - Se não 

Delégua fornece instruções `se`, `se não se` e `se não` para um fluxo condicional. 

```js
se (verdadeiro) {
  escreva('sim'); // Escreva "sim"
}
```

Instruções `se não se` e `se não` devem ser anexadas a uma instrução `se` e são opcionais. Cada declaração é seguida por um bloco de escopo que é executado de acordo com a condição da declaração. 

O bloco de escopo de uma instrução `se` é executado se a condição for avaliada como verdadeira. Caso contrário, quaisquer instruções `se não se` anexadas serão avaliadas na ordem fornecida e, se qualquer uma dessas condições for avaliada como verdadeira, seus blocos de escopo serão executados. 

Se a instrução `se` não for executada e nenhuma instrução `se não se` executada, o bloco `se não` será executado, se fornecido.

```js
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

## Caso - escolha 

As instruções 'caso' e 'escolha' em Delégua são uma maneira eficiente de encadear várias instruções 'se'. A sintaxe requer um valor (que é comparado a cada caso), blocos de caso e uma ramificação padrão opcional. No início da 'escolha', o valor é avaliado e comparado ao valor de cada bloco de 'caso' - se os valores corresponderem, o bloco de escopo do 'caso' relevante será executado. 

Se nenhum 'caso' for executado, o bloco de escopo padrão será executado, se fornecido.

```js
// Escreve como resultado "correspondente à opção 2"
escolha (1) {
  caso "1":
    escreva("correspondente à opção 1");

  caso 1:
    escreva("correspondente à opção 2");

  padrao:
    escreva("Sem opção correspondente");
}

// Escreve como resultado "Sem opção correspondente"
escolha (2) {
  caso "1":
    escreva("correspondente à opção 1");

  caso 1:
    escreva("correspondente à opção 2");

  padrao:
    print("Sem opção correspondente");
}
```