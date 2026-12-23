# Helpdesk de operações

Sistema de chamados para o time de operações de uma empresa do mercado imobiliário, que atende cerca de 150 corretores.

## O problema

Os pedidos chegavam em uma caixa de e-mail compartilhada. Não havia responsável definido, prazo nem histórico fácil de consultar.

## O que construí

- **E-mail vira chamado**, com leitura da caixa compartilhada
- **Distribuição automática** por área e tipo de assunto
- **Prazos (SLA)** por prioridade e situações como "aguardando solicitante"
- **Histórico completo**, incluindo respostas enviadas direto pelo e-mail
- **Visão geral** do que está aberto

```mermaid
flowchart LR
  A["E-mail do solicitante"] --> B["Helpdesk"]
  B --> C["Regras por assunto"]
  C --> D["Responsável e prazo"]
  D --> E["Resposta por e-mail"]
  E --> B
```

## Decisões técnicas

- **Regras antes de IA:** os assuntos se repetem, então comecei com regras simples, que são previsíveis e fáceis de corrigir.
- **Acesso mínimo:** a integração lê somente a caixa do time.
- **Login em dois fatores** para quem atende e administra.

## Situação

Testado com a caixa real do time. Em implantação junto à TI da empresa em dezembro de 2026.

## Tecnologias

Node.js, Fastify, SQLite, Microsoft Graph

[Voltar ao portfólio](README.md)
