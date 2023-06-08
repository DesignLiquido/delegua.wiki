Delégua suporta a tradução de código em Delégua para outras linguagens, e de outras linguagens para Delégua (tradução reversa).

```sh
delegua --traduzir {linguagem-origem}-para-{linguagem-destino} meu-arquivo.{extensão}
```

exemplos:

```sh
delegua --traduzir delegua-para-javascript meu-arquivo.delegua
```
ou
```sh
delegua --traduzir javascript-para-delegua meu-arquivo.js
```

De uma forma resumida, pode alterar o `--traduzir` por `-t` assim como para gerar um arquivo de saída basta passar o parâmetro `--saida` ou `-s`.

```sh
delegua --traduzir delegua-para-javascript --saida meu-arquivo.delegua
```

# Traduções suportadas até o momento:
 
- delegua-para-javascript
- delegua-para-js
- delegua-para-python
- delegua-para-py
- delegua-para-visualg
- delegua-para-alg

- javascript-para-delegua
- js-para-delegua
- python-para-delegua
- visualg-para-delegua