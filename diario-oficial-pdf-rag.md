---
layout: default
title: "Como transformar PDFs do Diário Oficial em Markdown, tabelas e trechos para RAG"
description: "Como extrair Markdown, tabelas e trechos com número de página de PDFs do Diário Oficial e de outros documentos públicos brasileiros para RAG."
lang: pt
permalink: /diario-oficial-pdf-rag/
---

Leis, medidas provisórias, portarias e edições do Diário Oficial são publicadas em PDF. Para usá-las em busca semântica ou num assistente de IA, é preciso texto limpo, tabelas estruturadas e, principalmente, **a página de origem de cada trecho**, para que a resposta possa ser conferida.

Este tutorial usa o Actor [PDF to Markdown, Tables & RAG Chunks Extractor](https://apify.com/rendaia/pdf-markdown-tables-rag-extractor?utm_source=rendaia-site&utm_medium=site), que roda na Apify. Aviso: a ferramenta é da RendaIA, que também publica este texto. O texto foi preparado com auxílio de IA, e todos os resultados mostrados vêm de execuções reais.

> Atos oficiais (leis, decretos, regulamentos e demais atos oficiais) não são protegidos por direito autoral no Brasil, conforme a Lei 9.610/98, art. 8º, IV.

## 1. Código (Python)

```python
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("rendaia/pdf-markdown-tables-rag-extractor").call(logger=None, run_input={
    "urls": ["https://www2.camara.leg.br/legin/fed/medpro/2026/medidaprovisoria-1368-18-junho-2026-799372-anexo-pe.pdf"],
    "outputFormat": "markdown", "enableChunking": True, "chunkSizeTokens": 250, "chunkOverlapTokens": 25,
})
for linha in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(linha["status"], linha["pageCount"], len(linha["tables"]))
    print(linha["markdown"][:1200])
```

## 2. Resultado real (MP nº 1.368/2026, Diário Oficial, Seção 1)

```text
Status: ok | páginas: 1 | tabelas: 1

# Atos do Poder Executivo

MEDIDA PROVISÓRIA Nº 1.368, DE 18 DE JUNHO DE 2026

Abre crédito extraordinário, em favor do Ministério de Portos e Aeroportos, no valor de R$ 8.000.000.000,00, para o fim que especifica.
...
Art. 2º Esta Medida Provisória entra em vigor na data de sua publicação.

12 trechos para RAG; o primeiro cita a página 1.
```

Os acentos, os símbolos (º, §) e os valores em reais saem corretos. A tabela do anexo vem também como `headers` e `rows` em JSON.

## 3. Documentos longos

A Constituição publicada pelo STF tem 286 páginas. Cada execução processa até 100 páginas, então a leitura é feita em fatias com `pageRange`:

- `1-100`, `101-200` e `187-286`. Na Apify, as fatias `1-100` e `187-286` levaram 11,1 s e 8,6 s.

## 4. Limitações honestas

- **PDFs nativos.** Páginas escaneadas são sinalizadas (`scanned_warning`) e não são cobradas; não há OCR.
- **Diário Oficial em 3 colunas.** O texto vem completo, mas a ordem de leitura entre a 2ª e a 3ª colunas pode exigir revisão.

## 5. Custo

US$ 0,0015 por documento extraído com sucesso, mais US$ 0,0002 por página. A MP acima custou US$ 0,0017. Documentos com erro não são cobrados. Com o plano gratuito da Apify (US$ 5 mensais em créditos de uso), dá para testar sem cartão.

Exemplos completos: https://github.com/rendaia/pdf-rag-extractor-examples

## Experimente

**[Use o PDF to Markdown, Tables & RAG Chunks Extractor na Apify](https://apify.com/rendaia/pdf-markdown-tables-rag-extractor?utm_source=rendaia-site&utm_medium=cta&utm_campaign=diario-oficial-pdf-rag)**. Informe a URL de um PDF público e receba Markdown, tabelas e trechos com página. US$ 0,0015 por documento + US$ 0,0002 por página; documentos com falha ou escaneados não são cobrados. Código: [exemplos de integração](https://github.com/rendaia/pdf-rag-extractor-examples).
