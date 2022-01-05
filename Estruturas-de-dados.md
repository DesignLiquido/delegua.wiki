# Variáveis

Variáveis são as primeiras estruturas de dados que todo programador aprende. São caracterizadas por ter um nome e armazenar um valor em memória.

São declaradas com `var`.

```js
var variavel = "1"; // Aqui declaro uma variável chamada `variável`, uma cadeia de caracteres, cujo valor é "1".
```

Variáveis podem ter seus valores alterados a qualquer momento do código.

```js
var a = "1";
a = "2";
escreva(a); // escreve 2 na saída
```

## Escopos

Variáveis declaradas no escopo geral podem ser acessadas pelo escopo interno, mas o contrário não é possível.

```js
{
  var a = "1";
}

escreva(a); // sinaliza erro
```

```js
var a = "1";
{
  escreva(a); // escreve 1
}
```

O escopo interno pode alterar variáveis externas sem necessidade de nova declaração.

```js
var a = "1";
{
  a = "2";
}

escreva(a); // escreve 2
```

```js
var a = "1";
{
  var a = "2";
  escreva(a); // escreve 2
}

escreva(a); // escreve 1
```

