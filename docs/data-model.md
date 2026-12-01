# Modelo de dados (ERD)

Visão simplificada do modelo relacional do AEMS (PostgreSQL 15, **45 tabelas**, **158 migrations** Alembic).
Os diagramas mostram só as entidades centrais e os relacionamentos principais, sem dados do cliente.

## Núcleo operacional: O.S., lojas e catálogo

```mermaid
erDiagram
    BRANDS ||--o{ STORES : "marca da loja"
    BRANDS ||--o{ VEHICLE_MODELS : "modelos"
    BRANDS ||--o{ SERVICES : "serviços por marca"
    STORES ||--o{ SERVICE_ORDERS : "recebe"
    DEALERSHIPS ||--o{ SERVICE_ORDERS : "origem"
    DEALERSHIPS ||--o{ CONSULTANTS : "equipe"
    CONSULTANTS ||--o{ SERVICE_ORDERS : "atende"
    VEHICLE_MODELS ||--o{ SERVICE_ORDERS : "classifica"
    SERVICE_ORDERS ||--|{ SERVICE_ORDER_ITEMS : "contém"
    SERVICES ||--o{ SERVICE_ORDER_ITEMS : "define"
    SERVICE_ORDERS ||--o{ STATUS_HISTORY : "registra"
    SERVICE_ORDERS ||--o{ SERVICE_ORDER_WORKERS : "executada por"
    EMPLOYEES ||--o{ SERVICE_ORDER_WORKERS : "participa"
```

## Estoque de película como extrato (*ledger*)

O saldo da bobina **não é um campo editável**: é derivado do extrato de consumos
([ADR 0002](adr/0002-estoque-como-extrato-e-retalho-como-marcacao.md)).

```mermaid
erDiagram
    FILM_TYPES ||--o{ FILM_ROLLS : "tipo"
    MATERIAL_REQUESTS ||--o{ MATERIAL_PURCHASE_LINES : "linhas"
    MATERIAL_REQUESTS ||--o{ FILM_ROLLS : "origina"
    SUPPLIERS ||--o{ FILM_ROLLS : "fornece"
    FILM_ROLLS ||--o{ FILM_CONSUMPTIONS : "extrato"
    SERVICE_ORDER_ITEMS ||--o{ FILM_CONSUMPTIONS : "consome"
    FILM_ROLLS ||--o{ FILM_WITHDRAWALS : "retiradas"
    STORES ||--o{ FILM_ROLLS : "guarda"
```

## Pessoas, acesso e auditoria

```mermaid
erDiagram
    USERS ||--o{ ACCESS_LOGS : "gera"
    USERS ||--o{ AUDIT_LOGS : "autor"
    ACCESS_PROFILES ||--o{ ACCESS_PROFILE_MODULE_PERMISSIONS : "permissões"
    EMPLOYEES ||--o{ TIME_CLOCK_RECORDS : "ponto"
    EMPLOYEES ||--o{ EMPLOYEE_MOVEMENTS : "movimentações"
```

## Decisões de modelagem

| Decisão | Motivo |
|---|---|
| Saldo de bobina derivado do extrato | Auditável por consumo; evita saldo "editado à mão" |
| Status calculado a partir de fatos imutáveis | Elimina inconsistências entre status e realidade ([ADR 0003](adr/0003-status-calculado-pelo-fato-de-negocio.md)) |
| `status_history` e `audit_logs` | Rastro de quem mudou o quê e quando |
| Escopo por loja em toda consulta | Isolamento de dados entre lojas ([ADR 0001](adr/0001-perfis-de-acesso-granulares.md)) |
| Migrations versionadas e aditivas | Evolução do schema sem perder histórico; *backfills* idempotentes com *dry-run* |
