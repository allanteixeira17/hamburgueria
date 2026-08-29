# SPEC — Site Iron Burger (Hamburgueria Artesanal)
**Versão:** 1.0  
**Data:** 18/08/2026  
**Autor:** Analista de Requisitos Sênior (IA)  
**Status:** Rascunho para Validação  

---

## 1. Visão Geral
> Criação de um site/landing page moderno e interativo para a Iron Burger. O objetivo é apresentar o cardápio digital, direcionar pedidos para o sistema de delivery/WhatsApp, divulgar promoções e atrair clientes para o espaço físico, com uma estética "street/industrial".

## 2. Contexto e Problema
> A hamburgueria precisa de uma presença digital mais robusta, que reduza a dependência de taxas de aplicativos de entrega de terceiros (iFood, etc) direcionando clientes para seu delivery próprio/WhatsApp. Além disso, precisam transmitir a qualidade dos produtos (blend especial, pães de fermentação natural, fogo de verdade) de maneira visualmente irresistível ("comer com os olhos").

## 3. Objetivos
- OBJ-01: Aumentar as vendas pelo canal de delivery próprio/WhatsApp.
- OBJ-02: Fornecer um cardápio digital interativo e de fácil navegação.
- OBJ-03: Comunicar a identidade e diferenciais da marca (artesanal, fogo, street).
- OBJ-04: Informar claramente horários e localização para o público presencial e área de entrega.

## 4. Atores / Usuários
| Ator | Descrição | Permissões esperadas |
|------|-----------|----------------------|
| Cliente | Usuário final acessando o site para ver cardápio e pedir | Nenhuma especial |
| Administrador | Equipe da hamburgueria | (Fora de escopo, site estático ou CMS simples não detalhado ainda) |

## 5. Requisitos Funcionais

### 5.1 Navegação e Apresentação
- **RF-01** [OBRIGATÓRIO]: O sistema deve exibir as informações de horário de funcionamento (salão e delivery) no topo/header do site (ex: Terça a Domingo, das 18h às 23h30).
- **RF-02** [OBRIGATÓRIO]: O sistema deve apresentar as seções: Home, Cardápio Digital, Promoções & Combos, Nossa História/Qualidade, Onde Estamos (Localização), Reservas/Eventos e Contato.
- **RF-03** [OBRIGATÓRIO]: O sistema deve exibir um pop-up ou banner de destaque para o "Burger do Mês" ou promoções do dia na página inicial.

### 5.2 Cardápio e Pedidos
- **RF-04** [OBRIGATÓRIO]: O sistema deve ter um cardápio digital com filtros por categoria: Smash, Artesanal, Porções, Bebidas, Veggie.
- **RF-05** [OBRIGATÓRIO]: O sistema deve permitir visualizar fotos de alta definição nos itens do cardápio.
- **RF-06** [OBRIGATÓRIO]: O sistema deve ter botões de CTA ("Fazer Pedido" / "Adicionar ao Pedido") que direcionam para o WhatsApp (ou sistema Goomer/Anota AI).

### 5.3 Localização
- **RF-07** [OBRIGATÓRIO]: O sistema deve exibir um mapa interativo do Google Maps indicando o local físico e o raio de entrega do delivery.

## 6. Requisitos Não Funcionais
- **RNF-01** Design/UX: Estilo moderno, urbano, "street/industrial". Fundo escuro, forte contraste (Preto Grafite, Amarelo Mostarda/Laranja, detalhes Branco/Vermelho), iluminação quente nas fotos para estimular apetite.
- **RNF-02** SEO: Otimizado para "Hamburgueria artesanal perto de mim", "Melhor hambúrguer de Natal", "Delivery de hambúrguer artesanal", etc.
- **RNF-03** Responsividade: Mobile-first (maioria dos acessos prováveis pelo celular).
- **RNF-04** Acessibilidade: Cumprimento básico de tags HTML para leitores de tela e contraste legível.

## 7. Fluxos Principais (Happy Path)

**Fluxo 1: Cliente faz pedido**
1. Cliente acessa o site
2. Navega pelas categorias no Cardápio Digital usando os filtros
3. Escolhe o hambúrguer e clica em "Fazer Pedido"
4. É redirecionado para o WhatsApp da hamburgueria ou app Goomer com mensagem pré-configurada ou carrinho aberto.

**Fluxo 2: Cliente consulta local**
1. Cliente acessa o site e vai para a seção "Onde Estamos"
2. Visualiza o Google Maps
3. Confere o raio de entrega ou clica para roteirizar pelo app de GPS.

## 8. Fluxos Alternativos e Exceções
| Situação | Comportamento esperado |
|----------|------------------------|
| Tenta pedir fora do horário | Aviso visível no topo (Horário: Ter-Dom 18h-23h30) para evitar frustração |

## 9. Regras de Negócio
- **RN-01**: A política de devolução/troca (Código de Defesa do Consumidor, 24h para estorno PIX) deve estar descrita no site.
- **RN-02**: Os links de redes sociais (Insta, TikTok, Face) devem estar no rodapé ou cabeçalho.

## 10. Integrações e Dependências
| Sistema | Tipo de integração | Dados trocados |
|---------|--------------------|----------------|
| Google Maps | Embed via iframe/API | Exibição de mapa e raio |
| WhatsApp/App Delivery | Link parametrizado (URL) | Redirecionamento de tráfego |

## 11. Critérios de Aceite
- [ ] O layout atende às diretrizes visuais (fundo escuro, industrial, cores especificadas).
- [ ] O cardápio digital possui os filtros funcionais.
- [ ] CTAs redirecionam corretamente para os contatos fornecidos.
- [ ] Horário de funcionamento em destaque no topo da página.
- [ ] Textos incluem os gatilhos e tom de voz "sem frescura, com muita suculência".

## 12. Fora de Escopo
- Sistema interno de gerenciamento de pedidos (backoffice complexo). O pedido final é feito fora do site (WhatsApp/Goomer).
- Sistema de reservas complexo em banco de dados (reserva pode ser via form simples ou zap).

## 13. Dúvidas e Pontos em Aberto
| # | Dúvida | Para quem | Status |
|---|--------|-----------|--------|
| 1 | URL exata do delivery (Anota AI / Goomer)? Usaremos apenas o WhatsApp provisoriamente? | Cliente | Em aberto |
| 2 | Como deve funcionar a seção de "Reservas para Eventos"? Apenas um botão pro WhatsApp ou formulário de envio de e-mail? | Cliente | Em aberto |

## 14. Sugestões de Melhoria (Visão de Produto)
- Integração do feed do Instagram para mostrar ambiente e novidades diárias dinamicamente.
- Botão flutuante de WhatsApp persistente na tela inteira.

## 15. Histórico de Versões
| Versão | Data | Alteração |
|--------|------|-----------|
| 1.0 | 18/08/2026 | Criação inicial com base no briefing fornecido |
