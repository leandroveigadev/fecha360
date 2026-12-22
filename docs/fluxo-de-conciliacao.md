# Fluxo de conciliação do Fecha360

Estes diagramas seguem o [documento de requisitos](01-documento-de-requisitos.md), seções 6.1, 6.2 e 15. Se o documento mudar, os diagramas devem mudar junto. Empresa, clientes e valores são fictícios.

## Sumário

1. [Processo atual (AS-IS)](#1-processo-atual-as-is)
2. [Processo com o Fecha360 (TO-BE)](#2-processo-com-o-fecha360-to-be)
3. [Arquitetura medalhão](#3-arquitetura-medalhão)

---

## 1. Processo atual (AS-IS)

```mermaid
flowchart LR
    A[Exportar relatórios<br/>TOTVS, Qlik, bancos] --> B[Ajustar formatos<br/>no Excel]
    B --> C[Cruzar com PROCV<br/>linha a linha]
    C --> D{Bateu?}
    D -- Sim --> E[Marcar como conciliado]
    D -- Não --> F[Investigar manualmente]
    F --> G[Anotar na planilha<br/>ou em e-mail]
    G --> H[Sem aprovação formal]
```

Hoje a conciliação é feita à mão, todos os dias. Alguém exporta os relatórios, ajusta os formatos no Excel e cruza os dados linha a linha. O que bate é marcado como conciliado. O que não bate é investigado, e a explicação fica em uma planilha ou em um e-mail, sem aprovação formal.

**Onde falha:** a formatação manual (P-07), o cruzamento sujeito a erro (P-01 a P-06) e as decisões sem registro (P-08).

## 2. Processo com o Fecha360 (TO-BE)

```mermaid
flowchart LR
    A[Arquivos e APIs<br/>chegam na pasta de entrada] --> B[Pipeline diário<br/>bronze → silver → gold]
    B --> C[Motor de conciliação<br/>regras automáticas]
    C --> D{Conciliado?}
    D -- Sim --> E[Registrado com<br/>regra aplicada]
    D -- Não --> F[Exceção criada<br/>com código de divergência]
    F --> G[Analista justifica<br/>no Power Apps]
    G --> H{Valor acima<br/>da alçada?}
    H -- Não --> I[Coordenador aprova]
    H -- Sim --> J[Controller aprova]
    I --> K[Power BI atualizado]
    J --> K
    E --> K
```

Os arquivos e as APIs chegam na pasta de entrada e o pipeline diário os processa. O motor aplica as regras de conciliação. Cada item conciliado fica registrado com a regra que o conciliou. Cada item que não bateu vira uma exceção, com um código do catálogo de divergências (seção 10 do documento).

O analista justifica a exceção no Power Apps. Se o valor ficar até a alçada, o coordenador aprova. Acima dela, aprova o controller. Em seguida, o Power BI é atualizado.

## 3. Arquitetura medalhão

```mermaid
flowchart TB
    subgraph Fontes
        F1[Extratos bancários CSV]
        F2[Repasses marketplaces CSV]
        F3[ERP TOTVS CSV]
        F4[Qlik XLSX]
        F5[APIs públicas<br/>Banco Central e BrasilAPI]
    end

    subgraph SQLServer[SQL Server — arquitetura medalhão]
        B[BRONZE<br/>dado bruto, como chegou]
        S[SILVER<br/>padronizado e validado]
        G[GOLD<br/>modelo estrela e conciliação]
        Q[Quarentena e logs]
        APP[Tabelas da aplicação<br/>exceções, aprovações, checklist]
    end

    F1 & F2 & F3 & F4 & F5 --> B
    B --> S
    S --> Q
    S --> G
    G --> PBI[Power BI<br/>painéis e RLS]
    G --> PA[Power Apps<br/>tratamento de exceções]
    PA --> APP
    APP --> G
    APP --> PAU[Power Automate<br/>aprovações e alertas]
```

Os dados passam por três camadas:

- **Bronze:** guarda o dado exatamente como chegou, vindo de bancos, marketplaces, ERP, Qlik e APIs públicas.
- **Silver:** padroniza os layouts e valida os dados. Registros que não passam nas regras de qualidade vão para a quarentena, com o motivo.
- **Gold:** tem o modelo final e o resultado da conciliação, pronto para consumo.

Há duas saídas. O **Power BI** mostra os painéis, com acesso por empresa (RLS). O **Power Apps** mostra as exceções para o analista tratar. O que o analista registra vai para as tabelas da aplicação, volta para a camada gold e dispara as aprovações e os alertas no Power Automate.

Este desenho é uma visão de alto nível. O detalhamento técnico fica para o documento de arquitetura (DOC-ARQ-002), ainda a elaborar.
