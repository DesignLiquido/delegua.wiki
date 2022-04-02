Em programação, é natural haver partes da execução que causem eventos problemáticos. Esses eventos problemáticos são chamados de *exceções*, e pedem uma resolução pelo desenvolvedor. 

Um exemplo comum de exceção é uma operação entre tipos diferentes. Por exemplo:

```js
escreva(1 > "2")
```

Neste caso, o Interpretador Delégua levanta uma exceção do tipo `ErroEmTempoDeExecucao`, e a mensagem "Operandos precisam ser números.". Isso porque não é possível usar o operador maior para um literal inteiro e um literal texto. 

Exceções são bastante comuns em qualquer código de qualquer linguagem. Em Delégua, existe uma construção especial, chamada `tente ... pegue ... finalmente`, ou apenas `tente`, que executa esperando uma exceção dentro do escopo:

```js
tente {  
  1 > "2"; // Aqui ocorre uma exceção

  escreva("sucesso");
} pegue {
  escreva("Ocorreu uma exceção.");
} finalmente {
  escreva("Ocorrendo exceção ou não, eu sempre executo");
}
```