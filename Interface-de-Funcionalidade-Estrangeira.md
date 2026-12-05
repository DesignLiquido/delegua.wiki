Conhecida em inglês como FFI (_Foreign Function Interface_), permite utilizar o mecanismo de classes estrangeiras de Delégua com classes e métodos escritos em outras linguagens de programação, em sua maioria independentes de sistema operacional. 

Este núcleo implementa apenas [o contrato básico do despachador](https://github.com/DesignLiquido/delegua/blob/principal/fontes/ffi/despachador-ffi-interface.ts), deixando a resolução de cada elemento estrangeiro a cargo da biblioteca de ambiente correspondente. Por exemplo, [`delegua-node` implementa um mecanismo de despachador usando uma biblioteca chamada Koffi](https://github.com/DesignLiquido/delegua-node/blob/principal/fontes/ffi/despachador-ffi-node.ts). 

Um exemplo de uso é o seguinte, para um arquivo `teste-ffi.delegua` executado por `delegua-node` ou pela [solução completa](https://www.npmjs.com/package/delegua):

```js
// Exemplo de Interface de Funcionalidade Estrangeira (FFI)
// Demonstra como chamar funções da biblioteca matemática C (libm) a partir de Delégua.
// Em Linux/macOS, o sistema carrega libm.so / libm.dylib.
// Em Windows, as funções de libm fazem parte do runtime C (msvcrt.dll).

@definicao(biblioteca="m", prefixo="")
classe estrangeira LibM {
    @definicao(simbolo="cos")
    cosseno(x: numero): numero

    @definicao(simbolo="sin")
    seno(x: numero): numero

    @definicao(simbolo="sqrt")
    raizQuadrada(x: numero): numero

    @definicao(simbolo="pow")
    potencia(base: numero, expoente: numero): numero

    @definicao(simbolo="fabs")
    valorAbsoluto(x: numero): numero
}

// cos(0) = 1
escreva(LibM.cosseno(0.0))

// sin(0) = 0
escreva(LibM.seno(0.0))

// sqrt(9) = 3
escreva(LibM.raizQuadrada(9.0))

// pow(2, 10) = 1024
escreva(LibM.potencia(2.0, 10.0))

// fabs(-42.5) = 42.5
escreva(LibM.valorAbsoluto(-42.5))
```

# Estruturas estrangeiras e `tamanhoEmBytes()`

Uma classe estrangeira também pode descrever uma estrutura de dados de outra linguagem, como uma `struct` de C, declarando apenas propriedades:

```js
classe estrangeira Registro {
    marca: byte
    valor: longo
    ativo: lógico
    fator: número
    contagem: inteiro
}
```

[A partir da versão 1.29.0 de Delégua](https://github.com/DesignLiquido/delegua/releases/tag/1.29.0), toda classe estrangeira possui implicitamente o método `tamanhoEmBytes()`, que devolve um `inteiro` com o tamanho da estrutura na plataforma em que o programa executa, considerando o alinhamento de cada propriedade. É útil, por exemplo, para conferir se o leiaute da estrutura em Delégua é o mesmo da estrutura na biblioteca estrangeira:

```js
var tamanhoDelegua = Registro.tamanhoEmBytes()
se tamanhoDelegua == Sondagem.tamanho_registro() {
    escreva("Leiaute igual ao da biblioteca em C.")
}
```

O método não precisa ser declarado, e não existe em classes que não são estrangeiras:

```js
classe Comum {
    valor: inteiro
}

var c: Comum = Comum()
escreva(c.tamanhoEmBytes()) // Erro: Método não encontrado na classe 'Comum': tamanhoEmBytes.
```

O cálculo do tamanho depende da plataforma alvo. Por isso, a implementação de `tamanhoEmBytes()` fica a cargo de quem executa ou compila o código, como a [compilação para código de máquina por LLVM](https://github.com/DesignLiquido/delegua/wiki/Compila%C3%A7%C3%A3o-para-c%C3%B3digo-de-m%C3%A1quina). O núcleo de Delégua reconhece o método e o tipa como `inteiro`, de modo que `var tamanho = Registro.tamanhoEmBytes()` é uma variável do tipo `inteiro`.