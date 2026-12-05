Um programa em Delégua pode ser dividido em vários arquivos-fonte. Cada arquivo-fonte é um módulo, e tudo o que é declarado no escopo global de um módulo, como classes, funções, variáveis e constantes, pode ser importado por outro módulo.

Em Delégua, a importação é feita em tempo de avaliação sintática, ou seja, erros de importação, como um arquivo que não existe ou um nome que o módulo não declara, são notados antes mesmo de o código executar.

# Importando nomes de um módulo

A forma mais comum de importação usa a palavra-chave `importar`, seguida de uma lista de nomes entre chaves, separados por vírgula, a palavra-chave `de` e o caminho do módulo, como texto:

```js
// Arquivo `geometria.delegua`
classe Ponto {
    x: número
    y: número

    construtor(x: número, y: número) {
        isto.x = x
        isto.y = y
    }
}

funcao distancia(a: Ponto, b: Ponto): número {
    retorna ((b.x - a.x) ** 2 + (b.y - a.y) ** 2) ** 0.5
}
```

```js
// Arquivo `principal.delegua`
importar { Ponto, distancia } de "./geometria"

var a = Ponto(0, 0)
var b = Ponto(3, 4)
escreva(distancia(a, b)) // Escreve 5
```

O caminho é relativo ao diretório do arquivo que importa, e a extensão `.delegua` pode ser omitida. Os tipos dos nomes importados também são conhecidos pelo módulo que importa: no exemplo acima, `a` é do tipo `Ponto`, e acessar uma propriedade que `Ponto` não possui é sinalizado como erro.

Se o módulo não declara algum dos nomes pedidos, a importação levanta erro:

```js
importar { Retangulo } de "./geometria" // Erro: `geometria` não declara `Retangulo`.
```

# Importando um módulo inteiro

Também é possível importar todos os nomes de um módulo de uma vez, sob um único nome, usando `importar tudo como`:

```js
importar tudo como geometria de "./geometria"

var a = geometria.Ponto(0, 0)
```

# Importando pacotes

Quando o caminho não começa com `./` ou `../`, Delégua entende que se trata de um pacote, e não de um arquivo. Pacotes instalados pela [Pacoteca](https://github.com/DesignLiquido/pacote-delegua) ficam no diretório `pacotes` do projeto, e cada um possui um arquivo `pacoteca.jsonc` que indica qual é o seu ponto de entrada:

```js
importar { Sondagem, Registro } de "sondagem"
```

Se não existir um pacote com esse nome, o caminho é tratado como uma biblioteca de Delégua, como `json` ou `arquivos`, que também pode ser importada pela forma de chamada:

```js
var json = importar("json")
escreva(json.objetoParaTextoJson({ "a": 1 }))
```

# Importações não utilizadas

O analisador semântico de Delégua avisa quando um nome importado nunca é usado no módulo:

```js
importar { Ponto, distancia } de "./geometria" // Aviso: Importação 'distancia' nunca é usada.

var a = Ponto(0, 0)
escreva(a.x)
```

O mesmo vale para variáveis e funções declaradas no escopo global de um módulo e não usadas dentro dele, ainda que outros módulos as importem. Isso é intencional: o analisador semântico avalia um módulo por vez, e um nome que só existe para ser importado por outros módulos deve ser uma decisão explícita de quem escreve o código.

# Importação para re-exportação

Às vezes um módulo existe apenas para reunir nomes de outros módulos, de modo que quem o importa não precise saber onde cada nome foi realmente declarado. Neste caso, os nomes importados não são usados no módulo, e o aviso de importação não utilizada não faz sentido.

[A partir da versão 1.29.0 de Delégua](https://github.com/DesignLiquido/delegua/releases/tag/1.29.0), existe para isso o sufixo `para re-exportacao` (ou `para re-exportação`, ou ainda `para reexportacao`):

```js
// Arquivo `formas.delegua`
importar { Ponto, distancia } de "./geometria" para re-exportacao
importar { Retangulo } de "./retangulo" para re-exportacao
```

```js
// Arquivo `principal.delegua`
importar { Ponto, Retangulo } de "./formas"

var p = Ponto(1, 2)
```

Nomes importados para re-exportação não produzem aviso de importação não utilizada, e podem ser importados por outros módulos como se tivessem sido declarados no próprio módulo que os re-exporta.

O sufixo precisa estar na mesma linha do caminho. Desta forma, um laço `para` logo abaixo de uma importação continua sendo um laço:

```js
importar { distancia } de "./geometria"
para (var i = 0; i < 3; i++) { // Laço `para`, não sufixo de importação.
    escreva(i)
}
```

Qualquer outra coisa após `para` na linha da importação levanta erro:

```js
importar { distancia } de "./geometria" para outra-coisa // Erro: Esperado 're-exportacao' após 'para' em declaração de importação.
```

# Ferramentas

O [servidor de linguagem de Delégua](https://github.com/DesignLiquido/delegua-lsp) e a [extensão para Visual Studio Code](https://github.com/DesignLiquido/vscode) resolvem importações de arquivos e de pacotes da mesma forma descrita aqui, incluindo alterações ainda não salvas nos arquivos abertos no editor. Os avisos e erros mostrados pelo editor são os mesmos produzidos pelo núcleo de Delégua, de modo que um aviso no editor corresponde a um aviso real no código.
