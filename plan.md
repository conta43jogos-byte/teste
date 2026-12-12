# TP BARBEARIA — Plano de implementação

## Implementação

A aplicação será uma landing page React responsiva servida pelo starter React/Express/tRPC/Drizzle já inicializado, com banco MySQL gerenciado. O domínio público consumirá serviços, barbeiros, horários e disponibilidade por procedimentos tRPC públicos. A confirmação criará o agendamento no servidor com uma restrição única por barbeiro/data/horário, retornará o resumo e abrirá o WhatsApp com uma mensagem pré-formatada. O painel `/admin` usará autenticação própria por senha via cookie HttpOnly, com senha fornecida por `ADMIN_PASSWORD` no ambiente, e procedimentos protegidos para consultar/cancelar agendamentos e manter serviços, barbeiros, horários e bloqueios.

A disponibilidade será calculada no backend a partir do horário de funcionamento da semana, intervalos de 30 minutos, bloqueios e agendamentos confirmados. Os defaults serão semeados somente quando as tabelas estiverem vazias, preservando edições posteriores. Sem uma configuração de WhatsApp, o sistema permanece utilizável e abre o número configurável em `WHATSAPP_NUMBER` ou no fallback visível de configuração.

## Estrutura

- `client/src/pages/Home.tsx`: experiência pública, seções institucionais, galeria e fluxo de agendamento.
- `client/src/pages/Admin.tsx`: painel protegido, agenda e manutenção básica dos dados operacionais.
- `client/src/index.css`: sistema visual escuro premium, responsividade e microinterações.
- `server/routers.ts`: catálogo, disponibilidade, criação/cancelamento e rotas administrativas.
- `server/db.ts`: pool existente e consultas/seed de domínio.
- `drizzle/schema.ts`: tabelas de serviços, barbeiros, horários, bloqueios e agendamentos.
- `drizzle/*.sql`: migração incremental do domínio.
- `public/manus-routes.json`: manifest das rotas públicas e administrativas.

## Direção visual

**Movimento:** alfaiataria masculina contemporânea com atmosfera de lounge noturno. **Probabilidades:** 0,04 / 0,06 / 0,08 para as alternativas; a escolha é a primeira.

**Princípios:** contraste profundo sem preto chapado; dourado usado como assinatura, não como decoração excessiva; fotografia com enquadramentos editoriais; conteúdo organizado como uma jornada de serviço, não como uma grade genérica.

**Filosofia de cor:** carvão e grafite criam a sensação de ambiente reservado e sofisticado; marfim traz legibilidade e pele; dourado queimado marca ação, precisão e cuidado artesanal.

**Paradigma de layout:** hero assimétrico com imagem editorial e painel de agendamento ancorado; seções com divisores horizontais finos, blocos de conteúdo em ritmos alternados e cards de serviço com bordas discretas.

**Elementos assinatura:** monograma TP em moldura circular; filetes dourados finos; etiqueta de seção em caixa alta com tracking amplo.

**Interação:** cada CTA conduz a uma decisão objetiva; seleção de serviço e horário responde sem recarregar; estados indisponíveis ficam claros; confirmação celebra o próximo passo sem modal invasivo.

**Animação:** entradas suaves de 400–700ms, hover com elevação mínima, brilho dourado contido e nenhum movimento contínuo que concorra com o conteúdo.

**Tipografia:** Cormorant Garamond para títulos e marca; DM Sans para interface, preços, labels e textos longos. Hierarquia com títulos grandes, corpo confortável e microcopy compacta.

**Essência:** uma barbearia de bairro com padrão de lounge premium para homens que valorizam corte preciso, ambiente e tempo bem cuidado. Personalidade: precisa, reservada, segura.

**Tom de voz:** direto, caloroso e sem clichês. Exemplos: “Seu próximo corte começa aqui.” / “Escolha o horário. O resto é com a gente.”

**Wordmark:** “TP” em monograma geométrico dentro de um círculo aberto, acompanhado por BARBEARIA em tracking amplo. **Cor proprietária:** dourado queimado `#C5A46D`.
