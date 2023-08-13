Delégua suporta a tradução de código em Delégua para outras linguagens, e de outras linguagens para Delégua (tradução reversa).

```sh
delegua --traduzir {linguagem-origem}-para-{linguagem-destino} meu-arquivo.{extensão}
```

Exemplos:

```sh
delegua --traduzir delegua-para-javascript meu-arquivo.delegua
```
ou

```sh
delegua --traduzir javascript-para-delegua meu-arquivo.js
```

De uma forma resumida, podemos alterar o `--traduzir` para `-t`, assim como para gerar um arquivo de saída basta passar o parâmetro `--saida` ou `-s`:

```sh
delegua --traduzir delegua-para-javascript --saida meu-arquivo.delegua
```

Traduções suportadas até o momento:
 
- Delégua para JavaScript (`delegua-para-javascript` ou `delegua-para-js`)
- Delégua para Python (`delegua-para-python` ou `delegua-para-py`)
- Delégua para VisuAlg (`delegua-para-visualg` ou `delegua-para-alg`)

Traduções reversas suportadas até o momento:

- JavaScript para Delégua (`javascript-para-delegua` ou `js-para-delegua`)
- Python para Delégua (`python-para-delegua`)
- VisuAlg para Delégua (`visualg-para-delegua`)