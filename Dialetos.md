Delégua possui um dialeto próprio, um pouco diferente de Égua, e implementa mais um dialeto que era parte de Égua, mas foi removido: EguaP. Por isso, temos suporte a vários dialetos. 

Ao executar o pacote sem parâmetros, o dialeto padrão é iniciado:

```bash
delegua
```

```bash
delegua ./meu-arquivo.egua
```

Podemos especificar um dialeto na inicialização. Por exemplo:

```bash
delegua --dialeto egua
```

Especifica o dialeto original de Égua (também chamado de Égua Clássico). Podemos também especificar o uso de dialetos ao executar um arquivo.

```bash
delegua --dialeto egua ./meu-arquivo.egua
```

Para EguaP:

```bash
delegua --dialeto eguap
```

A extensão do arquivo também define automaticamente o dialeto:

```bash
delegua ./meu-arquivo.eguap
```

# Égua Clássico

Esse dialeto segue à risca a implementação da linguagem original, Égua. Sua especificação [pode ser lida aqui](https://egua.tech/docs/) e [sua implementação, aqui](https://github.com/eguatech/egua). 

Mais do que isso, abaixo definimos, grosso modo, as principais diferenças entre este dialeto e Delégua:

- Em Égua, ponto-e-vírgula é obrigatório ao final de cada expressão. Em Delégua, o ponto-e-vírgula é opcional;
- Em Égua, expressões e declarações devem ser obrigatoriamente acentuadas. Por exemplo, Égua não aceita `funcao` ou `senao`. Precisa ser, respectivamente, `função` e `senão`. Delégua suporta as duas formas;
- Operadores `+=` (adição + atribuição), `-=` (subtração + atribuição), `*=` (multiplicação + atribuição) e `/=` (divisão + atribuição) não são suportados em Égua: apenas em Delégua;
- Égua não suporta comentários multilinha, ou seja, começados por `/*` e finalizados por `*/`. Apenas comentários de uma linha só são suportados. Delégua suporta comentários tanto de uma linha, começados por `//` quanto multilinhas;
- Em Égua, a interrupção de um laço de repetição é feita pela palavra reservada `pausa`, que não passa a ideia correta do que o comando faz. "Pausa" em português possui como [definição em dicionários da língua portuguesa](https://dicionario.priberam.org/pausa): "1. Breve interrupção; 2. Descanso, intervalo; 3. Tardança, lentidão, vagar.". Delégua aceita `pausa` por questões de retrocompatibilidade, mas a palavra reservada oficial em Delégua é `sustar`, que [possui como definição](https://dicionario.priberam.org/pausa): "verbo transitivo, intransitivo e pronominal: Fazer parar ou parar".