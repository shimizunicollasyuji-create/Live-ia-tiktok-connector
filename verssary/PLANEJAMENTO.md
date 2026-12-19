# VERSSARY — Planejamento do novo site (v0.2)

> Esboço visual: `verssary/esboco-visual.html` (abra no navegador; 6 telas na barra superior).

---

## 1. Nomes dos planos (v0.2)

Escolhido: **tema "Grife"**.

| Posição no site | Nome | Mensal (30 dias) | Semanal (7 dias) |
|---|---|---|---|
| Pódium (carrossel no topo) + Top 1 | **Signature** | R$ 499 | R$ 199 (*Signature 7*) |
| Top 1 | **Prestige** | R$ 299 | R$ 99 (*Prestige 7*) |
| Top 2 | **Select** | R$ 199 | — |
| Top 3 | **Essential** | R$ 149 | — |

Bônus para qualquer plano: **1 ensaio fotográfico**.

Outras opções (topo → base):
- **Passarela:** Capa · Editorial · Vitrine · Destaque
- **Hotelaria de luxo:** Penthouse · Suíte Master · Suíte · Lounge
- **Francês:** Haute · Élite · Privé · Select
- **Tapete vermelho:** Red Carpet · Spotlight · Backstage · Lounge
- **Perfumaria:** Absolu · Intense · Essence · Eau

No painel, os nomes ficam editáveis: dá para trocar depois sem mexer no código.

---

## 1.1 Rodízio "escada rolante" (a cada 2 horas)

- Vale para **todos os planos**. O plano nunca muda de lugar na página; só gira a ordem das anunciantes **dentro** dele.
- A cada 2h, a 1ª posição vai para o fim da fila e todas sobem uma posição: `[A,B,C,D] → [B,C,D,A] → [C,D,A,B] ...`
- **Como calcular:** `bloco = floor(horário atual / 2h)` e `deslocamento = bloco mod nº de anúncios do plano`. Todos os visitantes, e o Google, veem a mesma ordem durante o mesmo bloco de 2h. Isso não atrapalha o SEO e permite deixar a página em cache, renovada a cada 2h.
- Uma anunciante nova entra no **fim da fila** do plano dela. Quando um anúncio vence, ele sai e a fila continua.
- No Pódium (carrossel), o 1º da fila é o primeiro slide. O carrossel também passa sozinho a cada 5s.
- No painel: tela "Planos & rodízio" com a ordem atual e a próxima, uma contagem regressiva e a opção de fixar uma posição manualmente em casos especiais.
- Argumento de venda: "todas passam pelo 1º lugar várias vezes por dia". Por exemplo, com 9 anúncios na Signature, cada uma fica 2h em 1º lugar a cada 18h.

## 1.15 Formato dos cards na Home

- **Topo da página:** mantém a estrutura da primeira sugestão: breadcrumb, H1 por cidade, busca por cidade, bairro e faixa de valor, e filtros rápidos em chips.
- **Pódium (Signature):** carrossel com fotos **verticais 9:16**, só com o nome da anunciante. Mostra 4 por vez no computador, 3 no tablet e 2 no celular.
- **Top 1, 2 e 3 (Prestige, Select, Essential):** fotos **horizontais 16:9** com nome, ✓ verificada, bairro, idade, valor, status online e número de fotos sobre a imagem. São 3, 4 e 5 colunas no computador; no celular, 1, 1 e 2.
- Cada plano fica numa caixa própria, e a Signature tem o contorno dourado.
- A anunciante envia duas fotos de capa: uma 9:16 (para quando estiver na Signature) e uma 16:9 (para os demais planos). Isso entra no passo "Fotos" do cadastro.

## 1.2 Identidade visual

Cores do site atual: fundo creme (`#faf7f0` / `#f3eee2`), topo e rodapé pretos (`#0b0b0b`), dourado bronze nos títulos e destaques (`#8f6a1c`, `#d8b25a` sobre o preto), títulos com serifa (Noto Serif) e textos em Roboto. Cards brancos com a foto em cima e o nome em dourado com serifa embaixo.

---

## 2. Navegação do cliente (o que funciona nesses sites)

Padrões dos sites de anúncios do setor (ex.: Fatal Model, que funciona como marketplace de anunciantes independentes, com verificação de identidade e visibilidade paga):

1. **A cidade vem primeiro.** O cliente chega pelo Google digitando "acompanhantes em Curitiba" ou "… no Batel". Cada cidade e bairro precisa de uma página própria.
2. **Uma grade de fotos acima da dobra.** Pouco texto no topo; o Pódium (Signature, em carrossel) aparece logo na primeira tela.
3. **Filtros rápidos em chips:** verificadas, disponível agora, com local, hotel, com vídeo, novas, faixa de valor.
4. **Confiança:** selo "✓ Verificada" (documento + selfie), data da última atualização, botão "denunciar perfil". Golpes são a maior dor do cliente nesse mercado; a verificação é um diferencial que vende.
5. **Contato em um toque:** botão grande de WhatsApp e ligação, com cada clique registrado (vira relatório para a anunciante e argumento de venda dos planos).
6. **Perfis parecidos** no fim de cada perfil: mantém o cliente navegando (bom para SEO e para os planos mais baixos).
7. **Mobile first:** mais de 85% do tráfego virá do celular. Grade de 2 colunas, botão de WhatsApp fixo no rodapé do perfil.

---

## 3. Estratégia de SEO (a principal razão para refazer)

**Arquitetura de URLs**
```
/                                → escolha de cidade + destaques
/curitiba                        → "Acompanhantes em Curitiba"
/curitiba/batel                  → "Acompanhantes no Batel, Curitiba"
/curitiba/batel/isabela-a1b2     → perfil
/curitiba/verificadas            → páginas de filtro com demanda de busca
/blog/...                        → conteúdo (segurança, guias de bairro)
```

**Técnico**
- **Next.js com renderização no servidor (SSR/ISR)**: o Google recebe o HTML pronto. Hoje, muitos sites do setor carregam tudo por JavaScript e não são indexados.
- Core Web Vitals: imagens em WebP/AVIF, `lazy-load`, CDN, LCP abaixo de 2,5 s no 4G.
- Schema.org: `BreadcrumbList`, `FAQPage`, `ItemList` nas páginas de cidade.
- `sitemap.xml` dinâmico (cidades, bairros, perfis ativos) e `robots.txt`.
- `canonical` em filtros e paginação, para não gerar conteúdo duplicado.
- Perfil expirado: em vez de dar 404, redireciona (301) para a página do bairro, para preservar a autoridade da URL.
- Title e meta description gerados por modelo e editáveis no painel.

**Conteúdo**
- Texto único de 300 a 600 palavras por cidade e por bairro, mais um FAQ.
- Blog: guias de segurança, "como identificar perfis falsos", bairros.
- Links internos entre bairros vizinhos e entre perfis.

**Limitações reais**
- O Google classifica o site como adulto: ele **não aparece com SafeSearch ligado** e **Google Ads é proibido**. O tráfego virá do orgânico, de busca direta e de indicação.
- Sem compra de backlinks em massa (risco de penalização). Prefira diretórios do nicho e menções.
- Migração do site atual: **não é necessária**. O site antigo tinha só 3 cadastros de teste, então o novo começa do zero, sem redirecionamentos.

---

## 4. Painel administrativo — módulos

| Módulo | O que faz |
|---|---|
| Visão geral | Receita, anúncios ativos, vencimentos, cliques, tráfego orgânico |
| Aprovações | Fila de cadastros: documento, selfie, fotos, moderação de texto |
| Criadoras | Ficha completa, histórico de planos, notas internas, bloqueio |
| Anúncios | Editar, pausar, trocar de posição, agendar início |
| Planos & rodízio | **Sem limite de vagas.** Ordem atual do rodízio de 2h, preços, nomes editáveis |
| Pagamentos | Pix, cartão, status, comprovantes, conciliação |
| Assinaturas | Renovação, lembretes automáticos (3 dias e 1 dia antes), expiração automática |
| Cupons | Descontos, primeira semana grátis, indicação |
| Atendimento IA | Caixa de entrada unificada com resumo e ações |
| Agenda de ensaios | Calendário do fotógrafo, vinculado ao plano pago |
| Denúncias | Reclamações de clientes, perfis suspeitos |
| **Localidades** | Estados → cidades → bairros (detalhes abaixo) |
| Categorias & filtros | Opções dos filtros (atende em hotel, com local etc.) editáveis |
| SEO & páginas | Textos de cidades e bairros, titles, FAQ, redirecionamentos |
| Relatórios | Receita por plano e por cidade, conversão, churn |
| Usuários & permissões | Admin, moderador, atendimento (cada papel vê só o que precisa) |

**Painel da criadora** (área logada dela): editar perfil e fotos, ver cliques e visitas, renovar ou fazer upgrade do plano, agendar o ensaio, falar com o suporte.

---

### 4.1 Localidades (Estados → Cidades → Bairros)

Lançamento **só em Curitiba**, mas tudo fica pronto para expandir sem programar nada:

- **Navegação em 3 colunas:** clicar no estado mostra as cidades; clicar na cidade mostra os bairros. Cada coluna tem busca, contagem, status e arrastar para ordenar.
- **Botões + Estado / + Cidade / + Bairro** e importação por CSV. Tudo nasce como **rascunho** e só aparece no site quando você ativa.
- **Status:** Ativo (público), Rascunho (só no painel) ou Oculto.
- **Cada localidade ativa vira uma página:** `/pr`, `/curitiba`, `/curitiba/batel`. O slug é gerado sozinho, sem acentos.
- **SEO por página:** title e meta description com contador de caracteres, texto único, perguntas frequentes (schema FAQ) e prévia de como aparece no Google. Botão "✨ Gerar texto com IA" para o rascunho do texto.
- **Bairros vizinhos:** alimentam os links internos e o "perto de você" do site.
- **Proteção de SEO:** bairro sem anúncio fica fora do Google (noindex) automaticamente até ter perfis, para não gerar página vazia.
- **Ligação com o resto do sistema:** a lista de localidades ativas alimenta a busca do site, o menu, o sitemap e o campo de cidade e bairro no cadastro da criadora.
- **Estrutura de banco:** `estados (id, nome, uf, status, ordem)` → `cidades (id, estado_id, nome, slug, status, seo...)` → `bairros (id, cidade_id, nome, slug, status, vizinhos[], seo...)`.

---

### 4.2 Agenda de ensaios

**Regras definidas:** dias e horários **variáveis** (abertos por você a cada semana), duração média de **2h**, **sempre no mesmo local** (Estúdio VERSSARY), o fotógrafo não aparece no sistema e **não existe cancelamento: só remarcação**.

- **Calendário semanal com linha do tempo (8h–22h):** clicar num espaço vazio **abre um horário livre** de 2h naquele dia e hora; clicar num horário livre **agenda** uma criadora. Os dias sem ensaio ficam marcados como "Sem ensaios" ou como feriado.
- Cores por situação: confirmado, aguardando confirmação, realizado e livre.
- **Remarcar / Faltou → remarcar:** escolhe o ensaio, clica em outro horário livre (ou abre um novo) e ele muda. O horário antigo volta a ficar livre.
- **Aguardando agendamento:** quem pagou o plano e ainda não marcou. A IA envia o link logo após o pagamento e lembra a cada 3 dias.
- **Passo a passo de cada ensaio (no lugar de caixinhas soltas):** cada etapa é um cartão com **um botão grande** para a próxima ação, e a etapa da vez fica destacada:
  1. Pagamento do plano: **automático** (vem do módulo de pagamentos).
  2. Lembrete na véspera: **automático**, com botão "Reenviar".
  3. Presença confirmada: a criadora confirma pelo link da mensagem, ou a equipe toca em **"✓ Confirmou"**.
  4. Ensaio realizado: **"✓ Realizado"**, liberado depois da confirmação.
  5. Capas fotografadas: toca em **9:16** e **16:9** quando cada uma estiver feita.
  6. Fotos entregues: **"📤 Enviar fotos"**, que vai para a edição e a publicação no perfil.
- Cada marcação registra **quem fez e quando** (ex.: "Carla (equipe) · 19/12 14:32") e tem "desfazer" para erros de toque.
- **Acesso "Equipe de agendamento":** menu só com a Agenda. Pode abrir horários, agendar, remarcar e marcar etapas. **Não vê** pagamentos, valores, documentos nem as outras áreas. Configurado em *Usuários & permissões*.
- **Visão da criadora:** vê só os horários livres que você abriu, escolhe e confirma. Se tiver um imprevisto, remarca pelo painel dela.

### 4.3 Pagamentos

- **Indicadores:** recebido no período, recebido hoje, pendentes, falhas e renovações previstas para os próximos 7 dias.
- **Gráfico de recebimento por dia** e **receita por plano**, além da divisão Pix × cartão, mensal × semanal e o ticket médio.
- **Transações** com filtro (pagas, pendentes, recusadas, reembolsadas) e busca. Ao clicar, aparece a **linha do tempo** de cada cobrança: criada → Pix enviado → pago (webhook) → anúncio ativado → ensaio liberado.
- **Ações:** reenviar Pix, copiar link, marcar como pago (baixa manual), gerar Pix quando o cartão é recusado, reembolsar, recibo.
- **Cobrança manual:** escolhe criadora, plano, período e cupom, e gera o Pix copia-e-cola e o link de pagamento.
- **Renovações:** lista de vencimentos, renovação automática ou lembretes 3 dias e 1 dia antes. Sem pagamento, o anúncio sai do ar sozinho no vencimento.
- **Automação ligada aos outros módulos:** o pagamento confirmado ativa o anúncio no plano, entra no fim da fila do rodízio, libera o ensaio e avisa a criadora.
- Exportação em CSV para a contabilidade.

---

### 4.4 Atendimento com IA (painel)

- **Indicadores:** conversas do dia por canal, % resolvidas pela IA, quantas precisam de você, tempo de resposta e vendas fechadas pela IA.
- **Conversas** com filtro (🔴 precisa de você / IA atendendo / resolvidas), canal (WhatsApp, chat do painel, Telegram), etiquetas automáticas (Cadastro, Pagamento, Ensaio, Lead, Reclamação…) e prioridade.
- **Resumo da IA em cada conversa:** situação, intenção, o que fazer (com atalhos para Aprovações, Pagamentos e Ensaio), dados e valor em jogo.
- **Assumir conversa:** a IA pausa só naquela conversa, você responde (com respostas sugeridas) e depois devolve para a IA. Há também o botão "Marcar como resolvida".
- **Ações rápidas:** gerar Pix, link de cadastro, link de agendamento, enviar planos.
- **Resumo do dia:** texto curto com o que importa, a lista do que precisa de você, o que a IA resolveu, oportunidades (leads, pedidos de outras cidades, renovações) e alertas. Também vai **por mensagem às 20h**.
- **Configurar IA:** o que ela sabe (sincronizado sozinho com planos, ensaios, agenda, localidades e status de cada criadora), tom de voz, o que pode fazer, quando transfere para você e o que nunca faz (aprovar cadastro, dar desconto, prometer posição fixa, conteúdo explícito).
- **Regra de segurança fixa:** qualquer sinal de menor de idade ou de terceiros controlando o anúncio transfere na hora e bloqueia o cadastro.
- Botão geral **IA ligada/pausada**: quando pausada, tudo vem para você.

---

### 4.5 Aprovações

- **Fila única** com filtro (novos cadastros, alterações de perfil, fotos novas), ordenada por **🚩 alertas primeiro**, depois ⚠ a revisar, depois ✓ tudo ok, e por tempo de espera.
- **Verificação automática** antes de chegar a você: maior de 18 anos, CPF válido, nome igual ao documento, selfie × documento (semelhança), prova de vida, telefone único, pagador = própria criadora, aparelho único, fotos originais (sem marca de outros sites) e texto sem termos proibidos. Cada item aparece em verde, amarelo ou vermelho com o motivo.
- **Documentos** (frente, verso, selfie, vídeo) **visíveis só para Admin**, com cada abertura registrada (LGPD). A equipe de agendamento não vê.
- **Fotos e capas 9:16 / 16:9:** recusar foto a foto com um toque. As fotos do ensaio VERSSARY entram por aqui também.
- **Alterações de perfil** mostram o antes e o depois lado a lado.
- **Decisão com um clique:** Aprovar e publicar (ou "vai ao ar quando pagar"), Pedir correção (motivos prontos; a IA avisa a criadora com instruções), Reprovar (estorna se pago).
- **Alerta de segurança 🚩** (telefone, aparelho ou pagador repetidos em vários perfis, sinais de menor ou de terceiros): o botão aprovar fica **desativado**; as opções são "Bloquear e registrar" (bloqueia cadastro, telefone, aparelho e CPF do pagador, e estorna) ou pedir mais informações.

---

### 4.6 Criadoras

- **Indicadores:** total, ativas, vencendo em 7 dias, inativas (podem voltar) e valor médio pago por criadora.
- **Lista** com filtros (ativas, vencendo, inativas, em análise, bloqueadas), plano, bairro e busca por nome, telefone ou bairro. Mostra plano, status, dias para vencer (destaque quando faltam 3 dias ou menos), cliques no WhatsApp em 30 dias e situação do ensaio.
- **Ficha da criadora**, em abas:
  - **Resumo:** cliques, visitas, **posição atual no rodízio**, plano, vencimento, renovação automática ou manual, total pago. Ações: Renovar/Reativar (Pix pela IA), Trocar plano (diferença proporcional), Pausar anúncio (guarda os dias restantes), Ver anúncio, Conversa.
  - **Pagamentos** e **Ensaio** (com atalhos para os módulos).
  - **Histórico & notas:** linha do tempo de tudo o que aconteceu e notas internas.
- **Dados sensíveis:** o nome civil e o documento ficam escondidos ("mostrar" só para Admin, com o acesso registrado).
- **Ações em massa:** selecionar várias e enviar mensagem, oferecer upgrade ou disparar uma **campanha de reativação pela IA** (ex.: "Volte esta semana com 10% de desconto").

---

### 4.7 Anúncios

- **Lista** com filtros No ar / Agendados / Pausados / Expirados, busca, plano, posição atual no rodízio, período (início–fim), visualizações e cliques.
- **Editor** com prévia ao vivo do card (9:16 do carrossel Signature e 16:9 dos demais planos):
  - *Conteúdo*: nome artístico, bairro, descrição (checagem de termos proibidos), valores 30 min / 1 hora (vai no card) / pernoite.
  - *Fotos*: ordem da galeria, foto de capa, foto 9:16 do carrossel.
  - *Visibilidade*: plano e período, selo "Online agora", 📌 fixar em 1º por 24h (dentro do próprio plano), "perfis parecidos", indexar no Google.
  - *Desempenho*: visualizações, cliques no WhatsApp, CTR e evolução diária.
- **Ações**: pausar/retomar, renovar, trocar de plano, ver no site.
- Edição feita pela equipe publica na hora; edição feita pela criadora vai para **Aprovações**.

### 4.8 Planos & rodízio

- **Planos**: tabela com os 4 planos na ordem fixa da página (🔒), preço de 30 dias, preço de 7 dias (só se a versão semanal estiver ligada), quantidade de anúncios e status (à venda ou pausado).
- **Editar plano**: nome, preços, benefícios (um por linha, vão para a página pública de planos), plano à venda, inclui 1 ensaio. O formato do card e a posição na página não são editáveis.
  - Preço novo vale só para novas compras e renovações; quem já pagou mantém o valor até vencer.
  - Toda alteração fica no histórico (quem mudou e quando).
- **Onde cada plano aparece**: esquema da página (topo, Signature 9:16, Prestige, Select, Essential, perfis básicos) destacando o plano selecionado.
- **Rodízio "escada rolante"**:
  - intervalo configurável (1h, 2h, 3h, 4h; padrão 2h);
  - nova anunciante entra no fim da fila (ou logo depois do 1º);
  - fixar em 1º: exceção, só Admin, máx. 24h e 1 por plano;
  - "Online agora" não muda a ordem;
  - ordem calculada pelo relógio, igual para todo visitante e para o Google.
- **Simulador**: grade das próximas 12 trocas por plano, com a posição de cada anunciante, e o cálculo de quantas vezes cada uma fica em 1º por dia.

### 4.9 Cupons

- **Lista** com filtros Ativos / Agendados / Pausados / Encerrados: código, desconto, planos e período em que vale, usos (com barra até o limite), validade e status. 🤖 marca os cupons que a IA pode oferecer.
- **Tipos de desconto**: % do valor, valor fixo (R$) ou dias extras (ex.: +7 dias na indicação).
- **Regras por cupom**: planos (Signature, Prestige, Select, Essential), período (mensal e/ou semanal), início e fim, limite total de usos, limite por criadora, só na primeira compra, se vale na renovação automática.
- **Simulação no checkout**: preço original e preço com cupom para cada plano marcado; alerta quando o desconto passa de 50% e exigência de Admin para descontos altos.
- **IA do atendimento**: só oferece cupons marcados (ex.: VOLTA50 para quem deixou vencer). Qualquer outro pedido de desconto vai para a equipe.
- **Link pronto**: `verssary.com.br/anunciar?cupom=CODIGO` abre o cadastro com o cupom aplicado.
- **Últimos usos** ligados aos Pagamentos (valor original, valor pago, data). Cupons não acumulam. Código duplicado é bloqueado. Histórico de alterações.

### 4.10 Denúncias

- **Fila por gravidade** (Crítica, Alta, Média, Baixa) com filtros Abertas / Resolvidas / Todas: motivo, anúncio, origem (visitante anônimo, criadora, e-mail), quando e status. Denúncias iguais no mesmo anúncio viram um caso só.
- **Detalhe do caso**: anúncio afetado (atalhos para Anúncios e Criadoras), relato com identidade protegida, prints anexados, checagens automáticas (documento, selfie, fotos do ensaio oficial, busca reversa, troca de WhatsApp, denúncias anteriores).
- **Casos críticos** (possível menor de idade, exploração ou terceiro no controle): o anúncio é suspenso na hora, o Admin é avisado e há um procedimento obrigatório. Ele inclui revisar documento e selfie, pedir selfie ao vivo com código do dia, guardar todos os registros sem apagar e, havendo indício real, comunicar às autoridades (SaferNet Brasil, Disque 100, Polícia Federal).
- **Decisão**: improcedente, pedir correção (48h), nova verificação, manter suspenso ou banir (bloqueia documento e telefone). Há uma sugestão automática por tipo de caso, nota interna, aviso à criadora pelo atendimento sem revelar quem denunciou, e histórico com responsável e horário.
- **Regras automáticas**: suspensão imediata em casos críticos (sempre ligada), 3 denúncias de golpe em 24h suspendem o anúncio, troca de WhatsApp com denúncia sobe a prioridade, busca reversa de fotos, agrupamento e proteção contra denúncia em massa (limite por aparelho e captcha).
- **No site**: botão "Denunciar anúncio" em todo perfil e link no rodapé, com lista de motivos.

### 4.11 Relatórios

- **Período**: 7 dias, mês atual ou 30 dias; exportar planilha.
- **Indicadores**: receita, visitas, cliques no WhatsApp, taxa de clique e renovação, com comparação com o período anterior.
- **Gráfico por dia**: visitas, cliques ou receita.
- **De onde vêm as visitas**: Google orgânico, direto, redes sociais, outros sites.
- **Desempenho por plano**: visualizações e cliques por anúncio, receita e renovação. Serve de argumento de venda (ex.: Signature recebe 2,9× mais cliques que Essential).
- **Bairros**: visitas, anúncios e visitas por anúncio, com destaque "falta oferta" para captar criadoras.
- **Funil de cadastro**: iniciaram → enviaram documento → aprovadas → pagaram → no ar, com a taxa de cada etapa.
- **Google (Search Console)**: páginas indexadas, cliques, posição média e posição das principais buscas por bairro.
- **Relatório mensal automático para a criadora** (Signature e Prestige) pelo WhatsApp: visualizações, cliques, vezes em 1º lugar, dicas e lembrete de renovação.
- **Resumos para o dono**: diário (WhatsApp), semanal (e-mail), alertas (queda de visitas, pagamentos recusados, denúncia crítica) e fechamento do mês para a contabilidade.

### 4.12 Usuários & permissões

- **Pessoas**: cada membro da equipe tem login próprio. A lista mostra perfil, último acesso, verificação em 2 etapas e status (ativo, convite enviado, desativado).
- **Detalhe da pessoa**: trocar perfil, o que pode editar e o que só pode ver, último acesso e aparelho, desconectar agora, redefinir senha, desativar ou reativar o acesso (o histórico continua guardado).
- **Convite**: nome, e-mail e perfil. O link vale 48h, e a pessoa cria a senha e ativa as 2 etapas no primeiro acesso.
- **Perfis**:
  - Dono;
  - Admin;
  - Moderação (aprovações, anúncios, denúncias);
  - Atendimento (conversas e IA);
  - Agendamento (só a agenda de ensaios, o "Ver como Equipe");
  - Financeiro (pagamentos, cupons, relatórios).
- **Matriz de acesso** por área do painel: sem acesso / Ver / Editar, editável por clique. Itens fixos por segurança: documentos e selfies só Dono e Admin (LGPD); usuários e exportação de dados só o Dono.
- **Registro de atividade**: quem fez o quê e quando, inclusive quem abriu documentos. Não pode ser apagado.
- **Segurança**: 2 etapas obrigatória, tempo de sessão, aviso ao Dono de login em aparelho novo, telefone e e-mail das criadoras mascarados para quem não é Admin, horário de acesso da equipe (opcional).

### 4.13 Configurações

Página com menu lateral próprio e barra "Alterações não salvas" (Salvar / Descartar). Só Dono e Admin mudam.
- **Geral**: nome do site, domínio, WhatsApp e e-mail de suporte, cidade padrão, logo, cores.
- **Pagamento** (a definir): Pix direto ou intermediário, chave Pix, confirmação automática ou manual, validade do Pix, renovação automática, lembretes, tolerância depois do vencimento, recibo.
- **Mensagens automáticas** (WhatsApp): boas-vindas, pagamento confirmado, ensaio marcado, anúncio no ar, lembrete de vencimento, foto reprovada. Cada uma tem editor com campos automáticos ({nome}, {plano}, {vencimento}, {link}...), prévia como balão de WhatsApp e envio de teste.
- **Cadastro e fotos**: idade mínima 18 e selfie com documento (fixos), quantidade e tamanho de fotos, marca d'água, remoção de GPS das fotos, rosto pode ser ocultado, lista de termos proibidos.
- **Ensaios**: endereço fixo do estúdio, duração média 2h, antecedência mínima, prazo para remarcar, lembretes, sem cancelamento (só remarcação), IA pode marcar e remarcar.
- **Site e aviso 18+**: aviso de entrada (fixo), modo manutenção, aviso de cookies, páginas legais (termos, privacidade, política contra exploração e menores, regras para anunciantes).
- **Integrações**: Search Console, Analytics, WhatsApp, pagamento, armazenamento de fotos com CDN, backup diário.
- **Privacidade e dados**: encarregado LGPD, prazos de guarda (confirmar com advogado; registros de acesso por no mínimo 6 meses pelo Marco Civil), exclusão e download dos dados pela criadora, documentos criptografados, dados de denúncia crítica preservados.

## 5. Cadastro e verificação (obrigatório, não opcional)

Fluxo: Conta → **Verificação 18+** (documento, selfie com documento, prova de vida) → Perfil → Fotos → Plano e pagamento → Revisão manual → Publicado.

- Documentos guardados criptografados, fora do site público, com acesso registrado em log (LGPD).
- Revisão humana de cada anúncio antes de publicar.
- Sinais de alerta bloqueiam o cadastro: o mesmo telefone ou pagador em vários perfis, alguém de fora fazendo o cadastro, idade duvidosa.
- Isso protege as anunciantes e o negócio: o maior risco jurídico de uma plataforma desse tipo é anunciar uma menor de idade ou uma pessoa explorada por terceiros.

---

## 6. Pagamentos

- **Pix com confirmação automática por webhook** é a forma mais simples: pagou, o anúncio sobe sozinho.
- ⚠️ **Atenção:** muitos gateways (Mercado Pago, Stripe, PagSeguro) proíbem serviços adultos nos termos de uso e podem bloquear a conta e reter o saldo. Antes de integrar, confirme por escrito com o gateway, ou use um provedor de "alto risco"/adulto. A cobrança é pelo **espaço publicitário** (valor fixo), nunca uma porcentagem do que a anunciante ganha.
- Recomendo uma conversa rápida com um advogado sobre o enquadramento da plataforma como classificados (art. 228–230 do Código Penal) e sobre os termos de uso.

---

## 7. Atendimento automatizado com IA

**Fluxo:** a criadora envia mensagem → a IA responde dúvidas frequentes (planos, valores, ensaio, status do cadastro e do pagamento) → gera o **resumo** (situação, ação necessária, dados, prioridade) → passa para você só o que precisa de decisão humana.

**Ações com um clique a partir do resumo:** abrir cadastro, ativar plano, gerar Pix, confirmar ensaio.

**Canais, com ressalvas:**
- **WhatsApp Business API:** a política comercial da Meta proíbe serviços sexuais para adultos, e o número pode ser banido. Use para o atendimento *às anunciantes* sobre planos e pagamentos, nunca para conteúdo explícito, e tenha um plano B.
- **Chat no próprio painel da criadora:** sob seu controle, sem risco de banimento. Recomendo como canal principal.
- **Telegram:** alternativa mais tolerante.
- O modelo de IA (Claude ou outro) cuida de suporte comercial: planos, pagamentos, agenda. Confira a política de uso do provedor escolhido e mantenha a IA fora de conteúdo explícito.

---

## 8. Stack sugerida

- **Front + SSR:** Next.js (App Router) + Tailwind
- **Banco:** PostgreSQL (Supabase ou Neon) + Prisma
- **Arquivos/fotos:** armazenamento S3 ou R2 + CDN com redimensionamento automático
- **Auth:** e-mail/telefone com OTP; 2FA obrigatório para admins
- **Filas e agendamentos:** expiração de planos, lembretes, sitemap
- **Hospedagem:** confirme que o provedor aceita conteúdo adulto (Vercel e outros têm restrições; uma VPS própria ou um provedor *adult-friendly* é mais seguro)

---

## 9. Roadmap em fases

| Fase | Entrega | Duração estimada |
|---|---|---|
| **0. Definições** | ✓ Esboço aprovado, ✓ nomes dos planos, ✓ logos; falta escolher pagamento (depois) e hospedagem | concluída |
| **1. Site público + SEO** | Home, cidade, bairro, perfil, planos; SSR, schema, sitemap | 3–4 semanas |
| **2. Cadastro + verificação** | Wizard da criadora, upload seguro, fila de aprovação | 2 semanas |
| **3. Painel admin + pagamentos** | Módulos da seção 4, Pix com webhook, localidades, renovações | 3 semanas |
| **4. Atendimento IA** | Chat no painel e/ou Telegram/WhatsApp, resumos, ações rápidas | 2 semanas |
| **5. Crescimento** | Textos de cidades, blog, relatórios, novas cidades | contínuo |

---

## 10. Situação das definições

1. ✓ **Esboço aprovado** (18 telas) e **nomes dos planos** (Signature, Prestige, Select, Essential).
2. ✓ **Cidades**: só Curitiba no início. **Bairros**: a base começa com os 75 bairros oficiais de Curitiba. Cada bairro vira página no Google quando tiver anúncios; antes disso, fica fora do índice.
3. ✓ **Site antigo**: não precisa migrar (só 3 cadastros de teste).
4. ✓ **Logos** com fundo transparente: `assets/v-dourado.png` (ícone e favicon) e `assets/verssary-dourado.png` (nome).
5. ⏳ **Pagamento / Pix**: será definido depois. O sistema nasce com a cobrança separada do resto, para ligar o meio escolhido sem refazer nada.
6. ✓ **Vagas por plano**: sem limite.
