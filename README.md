# Fecha360

Plataforma de fechamento mensal e conciliação financeira, em SQL Server (arquitetura medalhão), Power BI, Power Apps e Power Automate.

> **Aviso:** este é um projeto de portfólio. A empresa, os CNPJs, os clientes e todos os valores são **fictícios**. Nenhum dado ou informação confidencial de empregador foi usado.

## O que é

O Fecha360 é o desenho de uma solução para conciliar, todos os dias, o que bancos e marketplaces pagaram com o que está registrado no ERP. A empresa do exemplo, a Atlas Comércio Group, é fictícia.

## Problema que resolve

Hoje essa conciliação é manual, feita em planilhas a partir de três origens (ERP, Qlik e CSV de bancos e marketplaces). O processo é lento, sujeito a erro, não registra quem decidiu o quê e atrasa o fechamento mensal. O Fecha360 automatiza o ciclo, torna cada divergência rastreável e mostra o status do fechamento em painéis.

## O que o projeto demonstra

- Levantamento de requisitos: escopo, requisitos funcionais e não funcionais, regras de negócio, indicadores e critérios de aceite.
- Modelagem de processo: situação atual e situação futura.
- Desenho de dados em camadas (bronze, silver e gold).
- Governança, segurança por perfil e qualidade de dados.

## Estado atual

| Etapa | Situação |
|---|---|
| Documento de requisitos | Concluído, aguardando aprovação |
| Diagramas do fluxo e da arquitetura | Concluídos |
| Documento de arquitetura e dicionário de dados | A elaborar |
| Implementação | Próximo passo |

Ainda não há código. O repositório contém apenas a documentação.

## Tecnologias previstas

| Tecnologia | Por quê |
|---|---|
| SQL Server | Guarda os dados nas camadas bronze, silver e gold e roda as regras de conciliação. |
| Power BI | Entrega os painéis executivo, gerencial e operacional, com segurança por empresa (RLS). |
| Power Apps | Dá ao analista a tela para tratar e justificar as exceções. |
| Power Automate | Cuida do fluxo de aprovação e dos alertas. |
| Mermaid | Desenha os diagramas dentro do próprio repositório. |

## Documentação

- [Documento de requisitos](docs/01-documento-de-requisitos.md)
- [Fluxo de conciliação e arquitetura (diagramas)](docs/fluxo-de-conciliacao.md)

## Regras do projeto

Veja o [CLAUDE.md](CLAUDE.md) e o [AGENTS.md](AGENTS.md).
