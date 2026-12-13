Delégua possui duas funções nativas para entrada e saída de dados:

* `escreva()`: usado para escrever uma variável ou literal na saída-padrão;
* `leia()`: usado para ler uma variável na entrada-padrão.

A entrada-padrão e saída-padrão dependem do ambiente em que estamos executando código:

- Se for nossa [Demonstração Web](https://designliquido.github.io/delegua-web), a saída-padrão é o painel à direita ou abaixo do painel de código. Nos exemplos abaixo, onde fica a mensagem "Olá Mundo":

![image](https://github.com/user-attachments/assets/ed26b00e-c353-4da5-b858-6b7223200ec4)
![image](https://github.com/user-attachments/assets/b22087e5-6e3a-46dc-84a1-63802fcd4ab6)

- Se for dentro do Visual Studio Code, por meio [da nossa extensão para VSCode](https://github.com/DesignLiquido/vscode), a saída-padrão fica no painel "Entrada e Saída":

![image](https://github.com/user-attachments/assets/28787e16-6322-4a99-b11e-b5d12ab9248d)

- Quando Delégua executa no modo LAIR, ou por linha de comando, a entrada e a saída-padrão são o próprio terminal em que a linguagem está executando. 

# `escreva()`

Delégua possui o método `escreva()`, que aceita N argumentos. 

Exemplos: 

```js
escreva(1) // Escreverá 1
var a = "Texto"
escreva(a) // Escreverá Texto
escreva(a, 1, 2, 3) // Escreverá Texto 1 2 3
```

Quando há mais de um argumento, os valores são separados por um espaço. Espaços no início e no final de cada texto são preservados:

```js
escreva("x  ")      // Escreverá 'x  '
escreva("a", "b  ") // Escreverá 'a b  '
```

[A partir da versão 1.30.0 de Delégua](https://github.com/DesignLiquido/delegua/releases/tag/1.30.0), dentro de vetores, tuplas e dicionários, textos são escritos entre aspas duplas, e [caracteres](https://github.com/DesignLiquido/delegua/wiki/Estruturas-de-dados-elementares#caractere) entre aspas simples. [A partir da versão 1.31.1](https://github.com/DesignLiquido/delegua/releases/tag/1.31.1), dicionários também são escritos com espaços após `:` e `,`, de forma coerente com vetores e tuplas:

```js
escreva([1, "2", 3])          // Escreverá [1, "2", 3]
escreva((1, "a"))             // Escreverá (1, "a")
escreva({ "a": [1, "b"] })    // Escreverá {"a": [1, "b"]}
escreva(["a", 'b'])           // Escreverá ["a", 'b']
```

Em Pituguês, textos dentro de vetores continuam escritos entre aspas simples, como em Python.

Objetos de classes que possuem o método `paraTexto()` são escritos usando o retorno desse método. Veja mais em [Orientação a objetos](https://github.com/DesignLiquido/delegua/wiki/Orientação-a-objetos).

Se o argumento de `escreva()` for diretamente uma atribuição, como em `escreva(x = 2)`, o que é escrito é a representação da atribuição, e não o valor atribuído. Para escrever o valor, faça a atribuição antes de `escreva()`.

## Interpolação de variáveis em `escreva()`

Em Delégua, `escreva()` suporta interpolação de variáveis. Por exemplo:

```js
var comidaFavorita = "strogonoff"
escreva("Minha comida favorita é ${comidaFavorita}")
```

Cada valor interpolado é escrito da mesma forma que `escreva()` o escreveria sozinho. Por exemplo, um texto com aspas é escrito sem escapes, e um dicionário é escrito na sua forma de texto:

```js
var s = "a\"b"
var d = { "a": 1 }
escreva("${s} ${d}") // Escreverá a"b {"a": 1}
```

# `leia()`

Para ler dados da entrada do usuário, você pode usar o método `leia()`, que aceita 0 ou 1 argumentos. 

```js
var teste = leia()
escreva("Resultado: " + teste)
```

O retorno de `leia()` é _sempre_ um literal do tipo texto. Se precisar converter em outro tipo, [use uma das funções nativas da nossa biblioteca padrão](https://github.com/DesignLiquido/delegua/wiki/Fun%C3%A7%C3%B5es-nativas#convers%C3%B5es-de-tipos). 

Se executando dentro do [Visual Studio Code](https://github.com/DesignLiquido/vscode), a leitura é feita digitando dados no painel de "Entrada e Saída", pressionando `Enter` para finalizar a entrada.

![image](https://github.com/user-attachments/assets/587ae762-483c-4bb3-918b-ce79ccb91f2d)

Se executando num ambiente por linha de comando (Node.js), Delégua usa o próprio _console_ para obter dados do usuário. 

![image](https://github.com/user-attachments/assets/8364da35-3ee8-4e60-a085-94e6e3c507cd)