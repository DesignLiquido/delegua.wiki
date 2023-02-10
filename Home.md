# Introdução

## Égua 

Égua é uma linguagem de programação nascida e mantida em Belém do Pará, Brasil. O principal objetivo da linguagem é auxiliar no aprendizado de lógica de programação em língua portuguesa, visto que todos os comandos da linguagem são feitos em português, fazendo com que os desenvolvedores que não possuem conhecimento da língua inglesa consigam entender de fato o código escrito.

Égua é uma linguagem em código aberto e gratuita para a utilização de todos. O site oficial é https://egua.tech.

## Delégua

Delégua é uma variação da linguagem Égua patrocinada pela Design Líquido – empresa brasileira sediada em Curitiba, Paraná, Brasil. Seu principal objetivo começou sendo uma abordagem mais comercial em cima da linguagem Égua, com algumas capacidades adicionais, como trabalhar com o ecossistema Node.js e a composição das bibliotecas, que não fazem parte do núcleo da linguagem. Atualmente este repositório contém apenas o núcleo da linguagem, que é universal com qualquer modelo de JavaScript, seja no navegador de internet, seja em servidores. No entanto, a parte compatível com Node.js [é feita em outra biblioteca](https://github.com/DesignLiquido/delegua-node), que utiliza a implementação deste repositório como base.

Mesmo com a abordagem mais comercial, a licença da linguagem é MIT, o que significa que a linguagem sempre foi e sempre será gratuita para qualquer uso. A ideia é apenas torná-la mais robusta, para o caso de aplicações grandes, escaláveis, com valor além do educacional. 

Delégua começou tendo como base o código-fonte de Égua até a versão 1.2.0, quando nasceu, no começo de 2022, mas é radicalmente diferente na implementação. Toda a lógica da linguagem é traduzida ao máximo para o português, para também servir aos fins didáticos de como construir uma linguagem interpretada. Égua, até então, é implementada em cima de JavaScript. Delégua usa TypeScript e é mais modularizada. 

### Componentes internos

Delégua tem os seguintes componentes internos:

* Um importador, classe responsável por abrir um arquivo de fonte, analisá-lo e, caso o conteúdo esteja semanticamente correto, prover a lista de declarações para os demais componentes. Dentro do importador, vivem outros dois componentes:
  - Um lexador, ou analisador léxico, que obtém todos os lexemas (ou [radicais](https://pt.wikipedia.org/wiki/Radical_(lingu%C3%ADstica))) do código e os transforma em _tokens_ (ou símbolos), que são unidades de categorização de função linguística, como literais, variáveis, funções, classes etc.
  - Um _parser_, ou analisador sintático, que confere todos os símbolos definidos pelo lexador e transforma-os em estruturas de alto nível, que serão usadas para a execução lógica do código.
* Um interpretador, que efetivamente executa a lógica do código, visitando as estruturas de alto nível criadas pelo analisador sintático. 

O dialeto Égua clássico possui um componente a mais que vive dentro do interpretador:

* Resolvedor, que organiza a tabela de símbolos lógicos (literais, variáveis, funções, classes etc., por seus nomes) por distâncias de escopos. 
  - Por exemplo, as variáveis de uma classe podem ser acessadas por seus métodos, mas as variáveis declaradas dentro de métodos não podem ser acessadas por outros métodos da mesma classe. Em outras palavras, o escopo dos métodos é mais restritivo que o escopo da classe à qual pertencem.
  - Todas as referências usadas pelo código, como acesso a objetos, métodos e variáveis, são intermediadas (ou resolvidas) pelo resolvedor.
  - Delégua e EguaP abandonaram o resolvedor na versão 0.6.0 [conforme explicado aqui](https://github.com/DesignLiquido/delegua/pull/90).

[Mais detalhes podem ser encontrados aqui](https://github.com/DesignLiquido/delegua/wiki/Dialetos#%C3%89gua-cl%C3%A1ssico).

### Mecanismo de interpretação

A interpretação e execução de código Delégua é feita usando Node.js, um motor bastante conhecido na indústria da Tecnologia de Informação, que interpreta JavaScript e é escrito em C/C++. 

O código fonte é em [TypeScript](https://www.typescriptlang.org/), que é [transpilado](https://pt.stackoverflow.com/questions/189894/o-que-%C3%A9-transpila%C3%A7%C3%A3o) para JavaScript no momento em que uma nova versão de Delégua é lançada. Há também a interpretação direta em TypeScript quando desenvolvemos ou depuramos o motor da linguagem usando [ts-node](https://typestrong.org/ts-node/). 

# Aderência à Língua Portuguesa

Delégua adere à [norma culta da Língua Portuguesa](https://www.normaculta.com.br/) quanto a lexemas acentuados, mas também permite lexemas não acentuados por uma questão de acessibilidade. Certos equipamentos eletrônicos não permitem acentuação por uma série de motivos, e Delégua considera palavras reservadas com ou sem acentos equivalentes. Exemplos:

- `padrão` e `padrao`;
- `senão` e `senao`.