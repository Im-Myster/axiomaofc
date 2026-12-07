# Multiplayer, plataformas e persistência

**AXIOMA 2D • Fundação documental • 07/12/2026**

Fonte: AXIOMA_PROMPT_MESTRE.md (03/12/2026), consolidada para a edição navegador em 07/12/2026. Requisitos não equivalem a implementação. Em conflitos, DECISIONS.md e as decisões mais recentes do proprietário prevalecem.

## 5. Multiplayer, plataformas e persistência

Servidor dedicado autoritativo, universo privado, quatro vagas humanas, autenticação, convites, reconexão, predição e interpolação quando adequadas, replicação seletiva, regiões de interesse, inventários e permissões, ações concorrentes, prevenção de duplicação, versionamento de protocolo, backups, recuperação e administração. Jogadores podem estar em cidades, casas ou dimensões diferentes. Testar quatro clientes reais ou automatizados. Não confundir clientes de teste com jogadores humanos. Host pode operar servidor próprio; não exigir que seu PC permaneça ligado se houver servidor remoto.

Priorizar cliente no navegador desde o início e servidor dedicado. Protocolos compatíveis com navegadores, sem presumir sockets nativos. Build web, recuperação de falhas, salvamentos locais/remotos, exportação e migração versionada; outras plataformas são expansão a decidir.

Mundo configurável: pausar, continuar enquanto alguém joga ou manter ativo 24 horas; simulação simplificada e velocidade reduzida offline; economia e pesquisas independentes configuráveis; resumo ao voltar; votação de pausa; proteger desconectados de morte, possessão e perdas pessoais permanentes injustas. Eventos narrativos essenciais podem aguardar jogadores envolvidos. Empresas e investimentos continuam sujeitos às regras selecionadas. Evitar simular cada segundo de ausência longa; garantir consistência de catch-up e evitar duplicação.

Teste obrigatório: quatro clientes distintos conectados simultaneamente; separação em mapas/atividades, reconexão, concorrência de itens, compras idempotentes, persistência após reinício, latência e perda simuladas. Não confundir abas de interface estática com multiplayer.