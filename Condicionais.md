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