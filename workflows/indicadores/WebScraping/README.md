# Ocupações com mais vínculos formais no Recife

Este fluxo do n8n coleta o ranking de ocupações por quantidade de vínculos formais publicado pelo Observatório de Pernambuco. Os dados vêm da RAIS e representam vínculos ativos em 31 de dezembro do ano de referência. A configuração atual espera **15 registros de 2025** para Recife (IBGE `2611606`). [Página oficial do Recife](https://cf.pe.gov.br/observatorio/municipios/2611606)

## Como executar

1. No editor do n8n, abra o menu do workflow e escolha **Import from File**.
2. Selecione o arquivo [Web_Scraping_Ocupacoes_Recife_n8n.json](./Web_Scraping_Ocupacoes_Recife_n8n.json).
3. Clique em **Execute workflow** para iniciar a coleta manual.
4. Abra o nó **Code - Resumo da coleta** e consulte a aba **Output** na visualização **JSON**.

A coleta usa uma página pública e dispensa credenciais. O resultado fica disponível na saída da execução do n8n.

## Como os dados passam pelo fluxo

| Nó | O que faz |
| --- | --- |
| **Iniciar coleta** | Dispara o fluxo quando você clica em **Execute workflow**. |
| **Configuração** | Define a URL da fonte, a identificação do município, o ano esperado e a quantidade esperada de registros. |
| **HTTP Request - Acessar página** | Faz uma requisição GET à URL e entrega o HTML como texto no campo `data`. |
| **HTML - Extrair tabela de ocupações** | Localiza a tabela após o título “Ocupações com mais vínculos”. Extrai a legenda e três listas, com os nomes das ocupações, os códigos CBO e as quantidades de vínculos na ordem da tabela. |
| **Code - Organizar registros** | Combina as três listas pela posição de cada linha, lê o ano na legenda e converte valores como `50.787` para o número `50787`. Um CBO vazio vira `null`. Se os tamanhos das listas divergirem, registra um erro para evitar combinar dados de linhas diferentes. |
| **Code - Validar registros** | Compara o ano da legenda com o ano esperado, confere a quantidade de registros e verifica nome, CBO e total de vínculos de cada linha. O CBO pode ser `null` para “Ocupação não informada”. |
| **Code - Resumo da coleta** | Reúne os registros, a fonte, o município, o ano, a contagem, o status e as mensagens de validação em um único objeto JSON. |

## Como interpretar a saída

- **`SUCESSO`** indica que a coleta passou nas verificações. O campo `registros` contém as linhas da tabela na ordem publicada.
- **`ATENÇÃO`** indica que uma checagem falhou. Consulte `erros` para ver o motivo, como tabela vazia, ano divergente ou quantidade inválida. O campo `registros` pode conter dados parciais ou ficar vazio.

Exemplo de um item do campo `registros`:

```json
{
  "ocupacao": "Assistente administrativo",
  "codigo_cbo": "411010",
  "quantidade_vinculos": 50787,
  "ano_referencia": 2025,
  "municipio": "Recife"
}
```

## Configuração e diagnóstico

- No nó **Configuração**, `anoReferencia` é o ano aceito pela validação. O Observatório exibe o ranking disponível na página, e o fluxo usa a legenda para identificar o ano publicado. Alterar `anoReferencia` muda o ano esperado pela validação, enquanto a URL continua apontando para a mesma página.
- `limiteRegistros` define a quantidade esperada pela validação. A extração lê todas as linhas da tabela.
- Se a execução parar no **HTTP Request**, confira a mensagem do próprio nó. Se a requisição funcionar, mas a tabela vier vazia, verifique a saída do nó **HTML - Extrair tabela de ocupações**. Uma mudança no título ou na estrutura da tabela pode exigir ajustar os seletores nesse nó.
