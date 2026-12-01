# Migração e qualidade de dados (ETL)

Antes do AEMS, a operação vivia em planilhas e em um sistema anterior (exportado em CSV). A migração para o
PostgreSQL foi feita com **scripts Python reexecutáveis**, sempre em três passos: validar, simular e gravar.

> Os scripts pertencem ao projeto proprietário e não são publicados. Aqui estão o desenho, as regras e as
> decisões. Nenhum dado real do cliente aparece neste repositório.

## Visão geral do fluxo

```mermaid
flowchart LR
    A["Planilhas de O.S.<br/>(.xlsx)"] --> P
    B["Histórico de compras<br/>(.xlsx)"] --> P
    C["Exportação do sistema anterior<br/>(.csv + fotos)"] --> P

    P["Parse e validação<br/>layout, datas, serviços"] --> D["Dry-run<br/>lookups + relatório,<br/>sem gravar"]
    D --> L["Apply<br/>SQLAlchemy async"]
    L --> PG[("PostgreSQL<br/>base única")]
    L --> S3[("Storage<br/>fotos")]
    PG --> Q["Relatórios de conferência<br/>(xref, órfãos, duplicados)"]
```

## Fontes e o que cada carga faz

| Fonte | Destino | Pontos de atenção |
|---|---|---|
| Planilhas de O.S. (layouts diferentes por período) | `service_orders`, `service_order_items`, `status_history` | Preserva datas históricas; mapeamento de colunas por **posição**; separação de vários serviços numa mesma célula; carimbo na `status_history` que marca o que a carga inseriu |
| Histórico de compras (aba de planilha) | `material_requests` + `material_purchase_lines` | Linhas da mesma loja e data agrupadas em um pedido; normalização de nomes de loja; não cria estoque nem EPI, é registro fiel |
| Exportação do sistema anterior (CSV) | `service_orders.photos` | Casamento por **placa + data**; CSV com **duas colunas de mesmo nome** (a data real é a primeira), por isso o mapeamento usa índice, não cabeçalho |
| Fotos | Storage do AEMS | Download da origem, upload pela API e troca da URL frágil por URL durável |

## Regras de qualidade aplicadas

| Regra | Como foi tratada |
|---|---|
| **Duplicidade de O.S.** | Mesma placa/chassi + mesmo mês + ao menos 1 serviço em comum, ignorando canceladas e erradas. O registro entra com status `duplicate` para revisão, em vez de ser descartado |
| **Normalização de placa** | Remoção de espaços, hífen e caixa, para o casamento entre fontes |
| **Datas** | Parser tolerante a formatos diferentes; registros sem data válida vão para relatório, não para o banco |
| **Status** | A carga nunca cria registro como "finalizado" ou "verificado": a validação humana continua no sistema |
| **Fotos ausentes** | URL substituída por *placeholder* e contabilizada no relatório |
| **Situação de cada linha do CSV** | Classificada em `aems` (foto durável), `wixstatic` (foto ainda na origem), `vazia` ou `sem_os` |

## Segurança operacional

- **`--parse-only`:** valida layout, datas e divisão de serviços sem tocar em banco nem API.
- **`--dry-run`:** conecta ao banco para os *lookups* e o guard de idempotência, mas não grava.
- **`--limit N`:** carga de teste com poucas linhas antes da carga completa.
- **Idempotência:** a reexecução não duplica. Pode ser por marcador na `status_history` ou por limpeza prévia dos registros da própria origem.
- **Credenciais fora do código:** URL, usuário e banco vêm de variáveis de ambiente.

## Correção de dados históricos

Quando uma versão antiga do sistema deixou 231 consumos de bobina sem vínculo com o item de serviço, a correção
seguiu a mesma disciplina: corrigir a causa, depois religar **só os casos 1:1 inequívocos** (24 de 231), com
*dry-run* por padrão e sem tocar no estoque. Veja o [ADR 0005](adr/0005-consumo-orfao-gap-fix-e-backfill-conservador.md).

## O que eu aprendi

1. Dado legado quebra por onde menos se espera (cabeçalho repetido, data em formato misto, mesma loja escrita de vários jeitos).
2. Ver o relatório do *dry-run* antes de gravar evita a maior parte do retrabalho.
3. Melhor não corrigir um dado ambíguo do que corrigir errado.
