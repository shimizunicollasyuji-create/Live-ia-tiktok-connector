# VERSSARY: revisão, ideias e o que falta

Revisão feita em 20/12/2026, cobrindo as fases 1 a 4 e as características e filtros.

---

## 1. Revisão do que fizemos

### O que conferi e está certo
- **Permissões do painel:** todas as ações conferem o perfil de quem está logado antes de fazer qualquer coisa. Só o Dono mexe em usuários, e só Dono e Admin abrem documentos; cada abertura fica registrada.
- **Logins:** as senhas são guardadas com criptografia forte. Os logins usam cookies assinados e expiram (8h para a equipe, 30 dias para a anunciante). Há limite de tentativas, e o "desconectar agora" funciona.
- **Arquivos:** documentos e fotos ficam fora da pasta pública e só são entregues depois de conferir a permissão. Ninguém consegue ler um arquivo trocando o nome dele no endereço. Toda foto é regravada, o que apaga o GPS e os dados do aparelho.
- **Cadastro:** menores de 18 são barrados pela data de nascimento, e a idade é conferida no documento pela equipe.
- **Denúncias:** cada aparelho conta uma vez por anúncio, com limite de 5 por hora. As críticas tiram o perfil do ar na hora.
- **Chat, Telegram e automações:** só funcionam com as chaves secretas certas, e os avisos não são enviados repetidos.
- **Site:** já avisa o Google que é conteúdo adulto (`rating: adult`), mantém o rodízio igual para todos e tira do Google os bairros sem anúncio.
- **Testes:** 26 testes automáticos passam, o código não tem nenhum aviso e o site é montado sem erros (172 páginas).

### O que corrigi agora
1. **A idade do anúncio não mudava no aniversário.** Era calculada só no cadastro, então depois de um ano o perfil mostraria a idade errada. Agora a automação de 15 em 15 minutos corrige pela data de nascimento conferida no documento.
2. **Denúncia grave agora avisa a equipe na hora pelo Telegram.** O perfil sai do ar automaticamente, mas pode ser uma denúncia falsa feita por concorrente. Com o aviso, a equipe analisa logo e devolve o perfil se for o caso.
3. **Proteções do navegador:** o site não pode mais ser aberto dentro de outro site (golpe de clique), não envia o endereço completo para sites externos e bloqueia câmera, microfone e localização.

### Pontos de atenção (não são erros, mas valem decisão)
| Ponto | Risco | Sugestão |
|---|---|---|
| Denúncia "possível menor" derruba o perfil na hora | Concorrente pode usar isso para tirar alguém do ar | Manter assim, porque é a escolha segura para proteger menores. O aviso no Telegram já reduz o tempo fora do ar. |
| "Estão usando as minhas fotos" não derruba na hora | O Marco Civil (art. 21) responsabiliza o site se não remover imagem íntima depois de avisado | Perguntar ao advogado se esse motivo deve virar "crítico". |
| Documentos guardados para sempre e sem criptografia própria | Se o servidor ou um backup vazar, os RGs aparecem | Criptografar os documentos no servidor e apagar depois de um prazo definido pelo advogado (por exemplo, 6 meses depois de encerrar a conta). Posso implementar. |
| Aviso 18+ é só "Tenho 18 anos" | **O ECA Digital proíbe a autodeclaração** (ver item 2.1) | Prioridade alta. |
| O limite de tentativas fica na memória do servidor | Zera quando o site reinicia | Aceitável com um servidor só. |
| Backup só dentro do próprio VPS | Se o servidor for perdido, o backup vai junto | Ativar os snapshots da Hostinger e guardar uma cópia fora. |

---

## 2. Pesquisa: o que agregaria

### 2.1 Obrigatório por lei, antes ou logo depois de lançar
**ECA Digital (Lei 15.211/2025): verificação de idade dos visitantes.** A lei está em vigor desde março de 2026. Sites com conteúdo impróprio para menores precisam usar uma verificação de idade confiável, e **a simples autodeclaração ("tenho 18 anos") não basta mais**. A ANPD fiscaliza e prevê ações sobre verificação de idade a partir de **janeiro de 2027**. Os critérios técnicos ainda estão sendo definidos.
- O VERSSARY não tem nudez, mas anúncio de acompanhante é claramente conteúdo para maiores. É muito provável que a lei se aplique: **confirme com o advogado**.
- Como resolver: contratar um serviço de verificação de idade (por estimativa de idade pelo rosto, pelo CPF ou pelo gov.br) e mostrar os perfis só depois de verificado. Até lá, o conteúdo fica desfocado.
- O impacto no SEO precisa ser pensado junto: o Google precisa continuar lendo as páginas. Os serviços desse tipo costumam oferecer um caminho para isso; preciso saber qual você escolher para implementar.

**Marco Civil, art. 21: imagem íntima sem consentimento.** Depois de uma notificação simples da vítima, sem precisar de ordem judicial, o site passa a responder se não remover o conteúdo. Hoje já existe o motivo "Estão usando as minhas fotos" no formulário de denúncia. Falta decidir com o advogado se ele derruba o perfil na hora e qual é o prazo de resposta da equipe.

### 2.2 Diferenciais
As principais reclamações de anunciantes contra o maior concorrente são cobrança para alterar dados, cobrança para impulsionar anúncio e cadastros recusados sem explicação. Ele também tem verificação facial com mídia de comparação, seguidores e anúncio visível em cidades vizinhas. Ideias para o VERSSARY, da maior para a menor prioridade:

1. **Páginas de busca para o Google, por exemplo "Acompanhantes loiras em Curitiba".** Aproveitam as características novas: cada combinação com anúncios suficientes ganha página própria, com título e texto. É a maior oportunidade de SEO agora, porque muita gente pesquisa assim. Para não parecerem páginas vazias, só entram no Google as que tiverem pelo menos 4 anúncios.
2. **"Online agora" ligado pela própria anunciante,** na área dela ou pelo Telegram, desligando sozinho depois de algumas horas. Hoje só a equipe liga. Isso movimenta a vitrine e é o que o cliente mais procura.
3. **Marca d'água discreta nas fotos ("VERSSARY")** para dificultar o roubo de fotos por perfis falsos em outros sites.
4. **Detector de foto repetida:** quando uma foto nova é parecida com a de outro perfil, ela vai marcada para a equipe. Pega perfil falso e golpe.
5. **Selo "vídeo verificado":** a anunciante grava um vídeo curto falando o código do dia, conferido pela equipe. Fica no mesmo nível da verificação do concorrente.
6. **Favoritos para o cliente, sem cadastro:** um coração no card, guardado no aparelho, e uma página "Meus favoritos". Fácil de fazer e faz o cliente voltar.
7. **Usar como argumento de venda o que o concorrente cobra:** "alterar dados é grátis", "rodízio justo, sem pagar para subir" e "cadastro recusado sempre com o motivo". Isso já é verdade no site; dá para destacar na página de planos.
8. **"Em viagem":** anúncio temporário em outra cidade, para quando houver mais cidades.

O que **não** recomendo:
- **Avaliação de clientes:** traz relatos de serviços sexuais para dentro do site, aumenta o risco jurídico, gera difamação e dá muito trabalho de moderação.
- **Lista de práticas sexuais:** pelos mesmos motivos.

### 2.3 Operação
- **Pagamento automático por Pix:** não encontrei nenhum gateway que aceite publicamente esse tipo de negócio. Muitos proíbem serviços adultos nos termos de uso. Caminho: lançar com **Pix manual**, que já funciona (chave nas Configurações, equipe confirma no painel), e consultar os provedores diretamente antes de integrar.
- **Monitoramento:** um alerta grátis de "site fora do ar" (UptimeRobot ou similar) mandando para o Telegram da equipe.
- **Estatísticas sem cookies de terceiros:** Umami ou Plausible no próprio servidor. Mostram as visitas sem precisar de aviso de cookies, o que é bom para a LGPD.
- **Verificação em duas etapas (2FA) no painel,** pelo menos para Dono e Admin.

---

## 3. O que falta para lançar

### Bloqueia o lançamento
- [ ] **Servidor:** contratar o VPS e seguir o `HOSPEDAGEM.md`. Eu faço com você, ou pelo seu computador conectado.
- [ ] **Advogado:** revisar termos de uso, privacidade, política contra exploração e o enquadramento do negócio, e decidir sobre **ECA Digital** e o art. 21.
- [ ] **Configurações no painel:** chave Pix e instruções de pagamento, WhatsApp de suporte, horário de atendimento e endereço do estúdio de ensaio.
- [ ] **Banco limpo na estreia,** sem os anúncios de exemplo. O passo está no guia.
- [ ] **Usuário Dono com senha forte** e os acessos da equipe criados no painel.

### Logo depois de lançar
- [ ] Google Search Console, com o sitemap enviado.
- [ ] Verificação de idade dos visitantes (ECA Digital), com prazo até a fiscalização de janeiro de 2027. Se o advogado disser que já é necessária, ela passa a bloquear o lançamento.
- [ ] Backup fora do servidor e monitoramento de site fora do ar.
- [ ] Telegram da equipe (bot), para alertas e resumo do dia.
- [ ] Textos de SEO de Curitiba e dos principais bairros (Painel › Localidades).

### Melhorias que posso fazer em seguida
✓ Feitas em 20/12/2026: páginas de busca por característica, marca d'água nas fotos, detector de foto repetida e selo de vídeo verificado.

Na ordem que eu sugiro:
1. Páginas de busca por característica (SEO).
2. "Online agora" pela anunciante.
3. Marca d'água nas fotos.
4. Criptografia e prazo de retenção dos documentos.
5. 2FA no painel.
6. Favoritos.
7. Detector de foto repetida.
8. Selo de vídeo verificado.

---

### Fontes
- [Lei 15.352/2026 fixa a vigência do ECA Digital (Ministério da Justiça)](https://www.gov.br/mj/pt-br/assuntos/noticias/sancionado-projeto-que-fortalece-a-anpd-e-fixa-inicio-da-vigencia-do-eca-digital)
- [Sedigi discute o ECA Digital com o mercado adulto (Ministério da Justiça)](https://www.gov.br/mj/pt-br/assuntos/noticias/sedigi-discute-implantacao-do-eca-digital-com-setores-do-mercado-adulto)
- [ECA Digital e sites adultos: o que a lei exige em 2026](https://parceriajuridica.com.br/eca-digital-sites-conteudo-adulto/)
- [ECA Digital: o que muda para apps, sites e plataformas](https://www.higorpazadvogados.com.br/conteudo/eca-digital-o-que-muda-para-empresas)
- [Marco Civil da Internet, art. 21](https://modeloinicial.com.br/lei/L-12965-2014/array-0x555dfa62cbb0/art-21)
- [Revenge porn e o Marco Civil (Âmbito Jurídico)](https://ambitojuridico.com.br/revenge-porn-e-a-tutela-constitucional-da-privacidade-a-luz-do-marco-civil-da-internet/)
- [Diretrizes do Google para sites com conteúdo explícito](https://developers.google.com/search/docs/crawling-indexing/safesearch?hl=pt-br)
- [Concorrente: verificação facial e mídia 360º (ABC da Comunicação)](https://www.abcdacomunicacao.com.br/fatal-model-cresce-no-entretenimento-e-planeja-patrocinio-ao-big-brother-brasil/)
- [Reclamações de anunciantes sobre cobranças (ICL Notícias)](https://iclnoticias.com.br/?p=37138)
- [Reportagem Outras Palavras sobre o concorrente](https://outraspalavras.net/outrasmidias/fatal-model-a-extorsao-do-trabalho-sexual-uberizado/)
- [Reclame Aqui: cadastro recusado por erro no documento](https://www.reclameaqui.com.br/fatal-model/cadastro-recusado-por-erro-no-envio-de-documento-solicitacao-de-reanalise_j2lyHcdVwR7ElAan/)
