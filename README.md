# Cadastro de produtos com n8n e Supabase

Trabalho desenvolvido em sala de aula para praticar o cadastro de produtos e o controle de estoque por chat. O projeto conecta um agente de IA no n8n a uma tabela do Supabase. O exercício explora como identificar o produto correto antes de alterar o estoque e como pedir confirmação antes de excluir um registro.

## Como funciona

O usuário envia uma mensagem pelo chat do n8n. O agente usa o Google Gemini para interpretar o pedido e tem acesso a quatro ferramentas do Supabase. A memória de conversa mantém o contexto entre mensagens, por exemplo, entre um pedido de exclusão e a resposta de confirmação.

| Operação | Configuração no fluxo |
| --- | --- |
| Cadastrar | Envia nome do produto, código EAN, preço e quantidade em estoque. |
| Consultar | Busca um registro pelo ID para consultar seus dados. |
| Atualizar | Seleciona o registro pelo ID e envia os campos de atualização. |
| Excluir | Remove o registro pelo ID. O agente é instruído a apresentar o produto e aguardar confirmação explícita. |

## Como executar

1. No Supabase, prepare a tabela `public."Produtos"`, com **P maiúsculo**. O fluxo utiliza as colunas `id`, `produto`, `ean`, `preço` e `estoque`. Configure o ID para ser gerado pelo banco, o EAN como texto e o estoque como inteiro (`int4`).
2. No n8n, importe o arquivo `Cadastro.json`.
3. Selecione sua credencial do Google Gemini no nó de modelo. Nos quatro nós do Supabase, configure sua credencial, selecione seu projeto e confira a tabela.
4. Abra o chat de teste e consulte um ID existente. Use registros de teste para experimentar as alterações.

## Exemplo de uso

Supondo que exista um produto de teste com ID 12, envie **“Qual é o estoque do produto de ID 12?”**. Para testar a exclusão, envie **“Exclua o produto de ID 12”**. O comportamento esperado é que o agente identifique o produto e peça confirmação. Responda **“Cancelar”** e consulte o mesmo ID para verificar que o registro continua disponível.

## Limites da versão entregue

O agente recebe instruções para consultar duplicidades por nome ou EAN e distinguir produtos com nomes iguais. A ferramenta de leitura do arquivo exportado consulta apenas por ID. Para testar esses cenários, é necessário acrescentar uma busca por nome e EAN que retorne os registros correspondentes.

Na atualização, os quatro campos estão mapeados e o EAN está configurado como número. Antes de testar uma alteração isolada de estoque, ajuste o nó para preservar os demais valores e tratar o EAN como texto, inclusive quando começar com zero.
