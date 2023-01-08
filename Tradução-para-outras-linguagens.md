Delégua suporta a tradução de código em Delégua para outras linguagens, e de outras linguagens para Delégua (tradução reversa). A primeira tradução disponível é de Delégua para JavaScript puro. 

Para traduzir um arquivo, use:

```sh
delegua --traduzir js meu-arquivo.delegua
```

ou

```sh
delegua --traduzir javascript meu-arquivo.delegua
```

Ou, de uma forma resumida, pode alterar o `--traduzir` por `-t`.

Para gerar um arquivo de saída com a tradução basta passar o parametro `--saida` ou `-s`.

```sh
delegua --traduzir js --saida meu-arquivo.delegua
```

# Traduções reversas

Código em JavaScript puro pode ser traduzido para Delégua através do comando:

```sh
delegua -t delegua -s meu-arquivo.js
```