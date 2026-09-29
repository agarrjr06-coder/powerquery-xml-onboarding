# Power Query XML Onboarding

Material de onboarding criado para orientar a equipe na extração e estruturação de dados de XML de NF-e usando Power Query.

## Objetivo

Transformar arquivos XML de NF-e em uma tabela estruturada, pronta para validação, análise e uso em fluxos de Business Intelligence.

O material cobre:

- importação de XML no Power Query;
- navegação pela estrutura da NF-e;
- expansão de itens (`det`) e dados de produto;
- tratamento de campos opcionais;
- tipagem e padronização de colunas;
- validação antes do carregamento;
- cuidados com diferentes estruturas de ICMS.

## Material de treinamento

A versão revisada do onboarding está disponível em:

[`docs/ONBOARDING_POWERQUERY_REVISADO.xlsx`](docs/ONBOARDING_POWERQUERY_REVISADO.xlsx)

O arquivo foi reorganizado em três partes:

1. **Onboarding Power Query** — visão geral e mapa de campos;
2. **Passo a Passo** — fluxo operacional único para execução;
3. **Exemplo** — modelo de saída com dados fictícios.

## Fluxo resumido

```text
XML NF-e
   ↓
Power Query
   ↓
Localização da estrutura da NF-e
   ↓
Expansão dos itens (det)
   ↓
Extração de produto, valores e impostos
   ↓
Tratamento de campos opcionais
   ↓
Tipagem e validação
   ↓
Tabela estruturada para análise / BI
```

## Observações técnicas

- A estrutura do XML pode variar conforme o conteúdo da NF-e.
- Campos opcionais devem ser tratados para evitar quebra da consulta.
- Grupos de ICMS não devem ser assumidos como fixos para todas as notas.
- Códigos como NCM, GTIN e identificadores podem exigir tratamento como texto para preservar zeros à esquerda.

## Contexto

Este material nasceu como documentação interna de treinamento de equipe e foi revisado para servir também como exemplo de documentação técnica e transformação de dados com Power Query.

> Os exemplos desta versão utilizam dados fictícios e não representam informações operacionais reais.
