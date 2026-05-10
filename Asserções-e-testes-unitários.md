Delégua se inspira no ecossistema de testes de outras três linguagens: Python, Rust, e D, bem como _frameworks_ de testes como Pytest e Jest. Uma parte deste ecossistema é implementada neste núcleo, outra parte é implementada em [`delegua-node`](https://github.com/DesignLiquido/delegua-node), e mais outra na [extensão da Design Líquido para VSCode e editores derivados](https://github.com/DesignLiquido/vscode).

A parte implementada aqui é feita pela palavra reservada `asserção`, que pode ser tanto uma declaração quanto uma função nativa:

```
var teste = asserção verdadeiro
escreva(teste) // verdadeiro
```