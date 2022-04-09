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

A extensão do arquivo também define o dialeto:

```bash
delegua ./meu-arquivo.eguap
```