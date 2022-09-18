Delégua tenta ser uma linguagem puramente orientada a objetos, embora ainda não seja. 

Para estruturas de dados, como [`texto`](https://github.com/DesignLiquido/delegua/wiki/Estruturas-de-dados#texto), alguns métodos são implementados por padrão. Por exemplo: 

```js
var t = "TUDO EM MAIÚSCULO"
escreva(t.minusculo()) // Irá imprimir "tudo em maiúsculo"
```

Na atribuição acima, Delégua tenta inferir o tipo da variável. Como o lado direito contém um literal de texto, Delégua infere a variável como sendo do tipo `texto`, sendo assim possível chamar o método `.maiusculo()`. 