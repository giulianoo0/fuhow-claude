# Notas do fūhow para Claude Desktop

Abra a nota enquanto conversa com o Claude. Peça para encontrar uma frase ou atualizar apenas uma célula da tabela. As alterações ficam na mesma nota do fūhow.

## Instalar

1. No Claude Desktop, abra **Personalizar → Plugins → Adicionar → Adicionar marketplace**.
2. Cole `giulianoo0/fuhow-claude`. Escolha **Notas do fūhow** e clique em **Adicionar**.
3. Em **Conectores** do plugin, clique em **Conectar**. Entre com a mesma conta Google, GitHub ou Apple que usa no fūhow. Confira a conta e o destino, depois clique em **Permitir**.

Se o marketplace estiver vazio, baixe [fuhow-notas.zip](https://github.com/giulianoo0/fuhow-claude/releases/latest/download/fuhow-notas.zip) e selecione **Adicionar → Enviar plugin**. Use uma das duas formas.

## Conectar direto no Claude

Se a opção de conectar pelo plugin estiver indisponível, abra **Personalizar → Conectores → Adicionar conector personalizado**. Use o nome **fuhow** e a URL abaixo.

```text
https://fuhow-api.1luig.workers.dev/mcp
```

Selecione **OAuth** e, se solicitado, **Registro automático (DCR)**. Em contas de equipe, um administrador pode precisar habilitar o conector.

## Experimentar

> Abra minhas notas do fūhow.

> Na nota “Planejamento”, procure o trecho sobre o lançamento.

> Mude apenas a data de lançamento para 15 de março.

A abertura do editor na conversa ou em um painel lateral depende da versão e da conta do Claude. O conector tem acesso a localizar projetos e documentos, ler e editar notas e ver suas imagens, sempre com as permissões da pessoa. Para encerrar o acesso, abra **fūhow → Ajustes → Conectores → IAs de código** e revogue a conexão OAuth.

Veja também as orientações da Anthropic sobre [plugins](https://claude.com/docs/plugins/overview), [autenticação](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) e [o painel interativo](https://support.claude.com/en/articles/13454812-use-interactive-connectors-in-claude).
