# Servidor de jogo online

Projeto pessoal e comunitário de um MMORPG. Cuido da plataforma em volta do jogo e da operação do servidor.

## O que construí

- **Site** com notícias, notas de atualização e perguntas frequentes
- **Painel do jogador** com conta, personagens, missões e recompensas
- **Bot do Discord** para suporte por chamados, avisos e ranking de convites
- **Atualizador** que baixa somente o que mudou e confere a assinatura dos arquivos
- **Ferramentas de administração** e edição de dados do jogo

## Decisões técnicas

- **Uma fonte para os textos:** site e Discord leem o mesmo arquivo de configuração, então a informação não diverge.
- **Nada direto em produção:** toda mudança é testada em uma cópia local antes de ir para o servidor.
- **Rotina de operação:** scripts de instalação, backup e publicação.

## Situação

Beta aberto a jogadores em novembro de 2026, em servidor Linux dedicado ao projeto.

## Tecnologias

Astro, React, TypeScript, Node.js, Fastify, SQLite, discord.js, C#/.NET, Linux (Debian)

[Voltar ao portfólio](README.md)
