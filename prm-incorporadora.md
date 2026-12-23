# PRM para incorporadora

Novos módulos para o sistema de gestão de parceiros (PRM) de uma incorporadora de Santa Catarina, que organiza o relacionamento com corretores e imobiliárias.

## O problema

Vendas e previsões eram montadas à mão em planilhas. A comunicação com corretores não passava pelo sistema, e dúvidas sobre os empreendimentos dependiam de alguém para responder.

## O que construí

- **WhatsApp oficial:** modelos de mensagem, disparos para eventos, relatórios e caixa de mensagens
- **Integração com o CRM:** reservas, vendas e previsão de vendas dentro do PRM
- **Agente de IA:** responde a corretores com base nos documentos de cada empreendimento
- **Controle de custo:** gasto por campanha e por resposta da IA, com limite mensal e alertas

```mermaid
flowchart LR
  A["Documentos dos empreendimentos"] --> B["Trechos e embeddings"]
  B --> C["Busca por sentido e por palavra"]
  D["Pergunta do corretor"] --> C
  C --> E["Resposta da IA"]
  E --> F["Revisão automática"]
  F --> G["WhatsApp"]
```

## Decisões técnicas

- **Busca híbrida:** a busca por sentido encontra "playground" quando perguntam por "área para criança". A busca por palavra garante o número exato de uma unidade. Usei as duas.
- **Plano para falhas:** se o serviço de embeddings cair, a busca continua por palavra.
- **Envio controlado:** a IA só pode enviar arquivos encontrados na busca daquela conversa. O bloqueio está no código, não apenas no prompt.

## Situação

Módulos entregues por etapas entre novembro e dezembro de 2026. O projeto continua em evolução.

## Tecnologias

Next.js, TypeScript, Supabase (PostgreSQL e pgvector), Gemini, WhatsApp Cloud API, Vercel

[Voltar ao portfólio](README.md)
