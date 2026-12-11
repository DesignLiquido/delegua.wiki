Inferência de tipos foi implementada pela primeira vez em Delégua na versão 0.6.1. Inferir o tipo de uma variável é um esforço de dedução do [tipo da estrutura de dados](https://github.com/DesignLiquido/delegua/wiki/Estruturas-de-dados) da variável por meio do valor sendo atribuído a ela. Ocorre em declarações como:

```js
var a = 1 // Infere o tipo como 'número'
var b = "texto" // Infere o tipo como 'texto'
```

[No modo LAIR](https://github.com/DesignLiquido/delegua#usando-como-lair-leia-avalie-imprima-repita-em-console), podemos verificar a variável e o resultado da inferência:

```sh
delegua> var a = 1

delegua> a
{"valor":1,"tipo":"número"}
```

Quando a variável é declarada sem tipo explícito, o tipo inferido acompanha cada novo valor atribuído a ela:

```js
var a = 1
a = "x"
escreva(tipo de a) // texto
```

Já uma variável declarada com tipo explícito (`var a: número = 1`) mantém esse tipo até o final da execução, e só aceita valores compatíveis com ele. Veja mais em [Tipos de dados](https://github.com/DesignLiquido/delegua/wiki/Estruturas-de-dados-elementares#tipos-de-dados).

## `tipo de`

Para obter o tipo de uma variável, podemos usar a expressão `tipo de`. Para variáveis sem tipo explícito, o tipo devolvido é o do valor atual da variável.

```js
var a = 1
escreva(tipo de a) // "número"
escreva(tipo de "a") // "texto"
escreva(tipo de 'a') // "caractere"
```