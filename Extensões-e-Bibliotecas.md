Este tópico foi onde Delégua nasceu. 

Égua, até a versão 1.2.0, tinha duas bibliotecas apenas: tempo e eguamat. Ambas as bibliotecas vivem no código fonte da linguagem. Novos métodos e funcionalidades, portanto, requerem uma atualização na linguagem como um todo. 

Em Delégua, cada biblioteca é um pacote NPM, desenvolvido à parte. Isso permite não apenas usar os mais de 1 milhão de pacotes do ecossistema do NPM, mas também qualquer pessoa começar sua própria biblioteca sem precisar da equipe do Delégua para fazê-lo. 

Atualmente, as duas bibliotecas originais de Égua foram portadas para pacotes NPM, para que possam ser usadas com Delégua:

- [`@designliquido/delegua-matematica`](https://github.com/DesignLiquido/delegua-matematica)
- [`@designliquido/delegua-tempo`](https://github.com/DesignLiquido/delegua-tempo)

# Importando bibliotecas

A função `importar()` em Égua permite a importação de outros arquivos com a extensão `.egua` e as bibliotecas padrão. Em Delégua, `importar()` permite a importação de:

- Arquivos com a extensão `.egua`;
- Bibliotecas do NPM.

Por ora, não há bibliotecas específicas implementadas em Delégua.