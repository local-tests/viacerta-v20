# Site Via Certa Internet — versão 02 (várias páginas)

Teste de estrutura no modelo da Adyl. A página inicial mostra só os três tipos de conexão, e cada um abre a sua própria página. A `versão-01` (página única) continua intacta na pasta ao lado, para comparar.

Continua sendo HTML, CSS e JavaScript puros, sem build. Funciona no GitHub Pages ou em qualquer hospedagem estática.

## Páginas

| Arquivo | Conteúdo |
|---|---|
| `index.html` | Início: cartões **Para sua casa**, **Para sua empresa** e **Para seu evento** (com selo "Novo"), atalhos de cliente, avaliações do Google e "Em resumo" |
| `residencial.html` | Planos, cobertura, benefícios, FAQ, Indique e ganhe e app |
| `empresas.html` | Tipos de negócio, o que oferecemos, formulário de proposta e FAQ |
| `eventos.html` | Soluções para eventos, tipos de evento, como funciona, formulário de orçamento e FAQ |
| `atendimento.html` | Vendas, suporte e financeiro, 0800, 2ª via, lojas com mapa e FAQ de clientes |
| `politica-de-privacidade.html` | Política de privacidade e cookies |

Nas páginas internas, abaixo do menu, há abas **Casa · Empresas · Eventos** para trocar de página com um toque.

O cabeçalho, o rodapé, a barra inferior do celular e as janelas são **iguais em todas as páginas**. Se mudar um deles, repita a mudança nas 6 páginas. Os blocos estão marcados com o comentário `(igual em todas as páginas)`.

Os ícones (WhatsApp, Google, Instagram, Facebook, TikTok etc.) ficam **dentro de cada página**, no início do `<body>`. Assim eles aparecem até quando o `index.html` é aberto direto da pasta, com duplo clique.

## Imagens dos serviços (maquetes 3D)

| Arquivo | Onde aparece |
|---|---|
| `assets/img/casa-3d.webp` (e `-360`, `-600`, `-800`) | cartão "Para sua casa" no início e topo de `residencial.html` |
| `assets/img/empresa-3d.webp` (e `-360`, `-600`, `-800`) | cartão "Para sua empresa" e topo de `empresas.html` |
| `assets/img/evento-3d.webp` (e `-360`, `-600`, `-800`) | cartão "Para seu evento" e topo de `eventos.html` |

São maquetes 3D no estilo de projeto de arquitetura, com fundo transparente e o vermelho da marca nas luzes. Cada uma tem 4 tamanhos (360, 600, 800 e 1200 px), e o navegador baixa só o que a tela precisa. Ao trocar uma imagem, gere os 4 tamanhos com o mesmo nome. O modelo 3D fica em `ferramentas/maquetes-3d/`, na raiz do projeto, para mudar cores e objetos e renderizar de novo.

**Fotos reais do cliente funcionam ainda melhor**: equipe instalando, loja, um evento atendido. Para trocar, salve a foto em `assets/img/` (de preferência `.webp`, com até 1200 px de largura) e troque o `src` e o `srcset` da imagem nas páginas.

## Contatos (26/11/2026)

- Telefone principal: **0800 211 0010** (ligação gratuita), no topo, no rodapé, nas lojas e no menu do celular.
- WhatsApp: **(54) 2110-0010**. Todos os botões de WhatsApp usam esse número (`config.js`).
- App: **Via Certa Digital**, na Google Play e na App Store (desde 07/12/2026).

## Cabeçalho, privacidade e UX (30/11/2026)

### O que mudou

- **Barra do topo:** saíram a frase das cidades e o horário.
  - **Computador:** atalhos para os planos (700 Mega, 850 Mega e 1 Giga), botão da 2ª via, 0800 grande e o botão verde "Fale agora pelo WhatsApp", sem o número. Cada atalho leva direto ao cartão do plano, de qualquer página.
  - **Celular:** a barra, que ficava escondida, agora mostra o 0800 e o WhatsApp. Planos e 2ª via continuam na barra de baixo, e o menu também ganhou os dois.
- **Títulos:** "Internet fibra óptica para sua casa", "…para empresas" e "…para eventos". As cidades foram para o texto logo abaixo e continuam no título da aba e na descrição do Google, para não perder as buscas.
- **Planos:**
  - "Até 100% de download e 50% de upload" virou velocidade em Mega, em duas linhas. Agora são 10 itens em cada cartão;
  - o Ultra mostra que 1000 Mega é 1 Giga;
  - depois dos cartões, 3 passos explicam o que acontece depois da escolha.
- **Ordem da página Para casa:** Planos → Cobertura → Benefícios → Dúvidas → Indique e Ganhe → App. Antes, no celular, a consulta de cobertura ficava 5.200 px abaixo do topo, depois do Indique e Ganhe.
- **Atendimento:**
  - botão "Ligar grátis" no topo;
  - atalhos para 0800, 2ª via e Área do Assinante;
  - o site agora diferencia o suporte (todos os dias) das lojas (segunda a sábado).
- **Perguntas novas:**
  - 1000 Mega x 1 Giga;
  - velocidade no Wi-Fi;
  - suporte no fim de semana;
  - o que fazer sem internet.
- **Carrossel dos planos:** no celular, o primeiro e o último cartão agora param no centro. Depois que a pessoa mexe, ele não volta sozinho para o Ideal.
- **Avaliações do Google:** 93 (eram 86), conferidas no mapa em 30/11/2026. A data de "Em resumo" também foi atualizada.

### Aviso de cookies e política de privacidade

- **Aviso:** uma frase, o link da política e um botão "OK", no formato que a Nio usa. Não bloqueia a página, não cobre a barra do celular nem o botão do WhatsApp, e some enquanto a pessoa digita. Depois do OK, só volta em 12 meses. O código fica em `assets/js/main.js` ("Aviso de cookies").
- **Por que um botão só é possível:** o site não usa cookies de publicidade nem de análise de visitas. O mapa do Google é aberto com o atributo `credentialless`, que no Chrome e no Edge impede cookies duradouros. Nos outros navegadores, o Google ainda pode usar cookies dele, e a política diz isso.
- **ATENÇÃO:** se um dia entrar **Google Analytics, Google Ads, Meta Pixel ou outro rastreador**, o aviso com um botão só deixa de servir. A pessoa precisa poder recusar, e o rastreador só pode carregar depois do "sim". O mesmo cuidado vale para as avaliações do Google ao vivo (`google.apiKey` no `config.js`). Antes de ativar, revise o aviso e a política.
- **Política (`politica-de-privacidade.html`):** tem texto próprio, com a estrutura usada pela Virtex e o destaque aos direitos que a Nio dá. Segue a LGPD (arts. 9º, 18 e 41) e o Marco Civil (arts. 13 e 14). O link fica no rodapé, no aviso e embaixo dos formulários.

### Confirmar com o cliente antes de publicar

1. **Encarregado de dados (LGPD, art. 41):** nome e e-mail. O lugar está pronto, em comentário, no fim da política.
2. **Revisão da política** por um advogado ou pela contabilidade, em especial:
   - se os dados são compartilhados só com quem está na lista, e se a empresa consulta ou registra clientes em serviços de proteção ao crédito (a política não cita isso);
   - quem guarda os registros de conexão por 1 ano: a Via Certa ou quem administra a rede;
   - se a frase "Não vendemos seus dados" pode ser mantida.
3. **Suporte todos os dias:** qual é o horário, se inclui feriados e por quais canais (WhatsApp, 0800 ou os dois).
4. **Upload:** 350, 425 e 500 Mega, calculados a partir dos 50% informados.
5. **Perguntas que o site ainda não responde** e que os clientes costumam fazer:
   - qual é a plataforma de filmes e séries;
   - se o roteador é emprestado (comodato) ou fica com o cliente;
   - quanto tempo leva a instalação;
   - quais são as formas de pagamento e os dias de vencimento.

## App e Indique e Ganhe (07/12/2026)

- **App na App Store:** https://apps.apple.com/br/app/via-certa-digital/id6838875663 (em `config.js`, campo `app.ios`). O botão "Baixe na App Store" passou a aparecer ao lado do Google Play. "Baixar o app" na Área do Assinante abre a loja certa: a App Store no iPhone e a Google Play no Android. Os textos que diziam "só Android" foram corrigidos (FAQ, seção do app e `llms.txt`).
- **Indique e ganhe no cabeçalho fixo:**
  - **Computador:** é o último item do menu, em destaque: pílula vermelha com ícone de presente. A etiqueta "1 mês grátis" saiu do botão em 07/12/2026.
  - **Celular e tablet:** um botão de presente com ponto vermelho fica ao lado do "Assine já", a partir de 360 px. No menu aberto, a linha "Indique e ganhe" vem em destaque.
  - Os links levam à seção `#indique` da página Para casa (na versão 01, à seção da própria página).
- **Ajustes no cabeçalho (07/12/2026, segunda rodada):**
  - "Novo" saiu da aba Eventos. O selo "Novo" do cartão "Para seu evento", na página inicial, continua;
  - os atalhos de planos agora mostram "360 Mb", "700 Mb" e "850 Mb". O "1 Giga" ficou como estava;
  - "Ligue grátis" saiu de perto do 0800, e o botão verde mostra só "WhatsApp";
  - "Área do Assinante" voltou a ter texto no botão com ícone de pessoa a partir de 1241 px de largura. Para caber, o espaço entre os itens do menu ficou um pouco menor. Entre 1081 e 1240 px, o botão fica só com o ícone, e o nome aparece ao passar o mouse.
- **Terceira rodada (07/12/2026):**
  - **Indique e ganhe:** no computador, saiu do menu e foi para a barra de cima, entre a 2ª via e o 0800. Ela não fica presa no topo ao rolar a página. No celular e no tablet, continua o botão de presente ao lado do "Assine já" e a linha em destaque no menu aberto.
  - **Área do Assinante:** sem o item extra no menu, o botão voltou a mostrar o nome em todas as larguras de computador. Os apertos de espaço feitos antes foram desfeitos.
  - **Selo "Novo":** saiu de tudo que fala de eventos. O cartão "Para seu evento", na página inicial, agora tem o tipo de serviço ("Internet temporária"), como os outros cartões.
  - **Avaliações do Google:** agora aparecem como "100+" ou "mais de 100", sem número exato, para não ficarem desatualizadas. Isso vale para o selo do topo, o cartão das avaliações, o "Em resumo", a pergunta "A Via Certa é bem avaliada?" (também no schema) e o `llms.txt`. Se as avaliações ao vivo forem ligadas (`google.apiKey` e `google.placeId` no `config.js`), o site mostra o número exato atualizado.
- **Promoção agora de 1 mensalidade grátis** (era 2):
  - título da seção, passo "Você ganha", regras e pergunta do FAQ, na página e no schema;
  - janela da Área do Assinante e `llms.txt`;
  - o "2" gigante decorativo no fundo da seção virou "1".
  - A condição continua a mesma: vale depois que o indicado contrata e paga a 2ª mensalidade.

## Planos (05/12/2026): 4 principais + DUO

| Plano | Velocidade | Por mês | Roteador | Filmes e séries | App de livros | Indicado para |
|---|---|---|---|---|---|---|
| Básico (entrada) | 360 Mega | R$ 89,90 | Wi-Fi 5 | não | não | até 2 pessoas |
| Essencial | 700 Mega | R$ 99,90 | Wi-Fi de alto desempenho | não | não | até 3 pessoas |
| **Ideal (recomendado)** | **850 Mega** | **R$ 109,90** | Wi-Fi de alto desempenho | sim | não | 3 a 5 pessoas |
| Ultra | 1000 Mega (1 Giga) | R$ 119,90 | Wi-Fi 6 ou Wi-Fi 7 | sim | sim | 6 pessoas ou mais |
| DUO | 1000 Mega (1 Giga) **+ roteador extra** | R$ 149,90 | Wi-Fi 6 ou Wi-Fi 7 + roteador extra | sim | sim | casas grandes ou com mais de um andar |

Todos têm:
- internet fibra óptica, instalação grátis e suporte todos os dias;
- download até a velocidade do plano e upload até a metade dela (180, 350, 425 e 500 Mega);
- **Leveduca (+200 cursos)** e o **app de TV ViaTV**;
- nenhuma fidelidade ou multa.

Como a página leva a escolha para o Ideal 850:

- **Os 4 planos principais ficam lado a lado**, com o Ideal em cartão escuro e o selo "Recomendado". O **DUO** fica num cartão largo logo abaixo, como opção para casas grandes.
- **Os cartões listam os mesmos itens, na mesma ordem.** O que o plano não tem aparece riscado, com um X, sempre no fim da lista:
  - Básico e Essencial: "Filmes e séries online" e "App de livros";
  - Ideal: "App de livros".
- **Avisos que levam ao cartão do Ideal:**
  - Básico: "Por + R$ 20, o Ideal tem 850 Mega e filmes e séries online";
  - Essencial: "Por + R$ 10, o Ideal tem 850 Mega e filmes e séries online".
- **O Ideal mostra a vantagem:** "+150 Mega e filmes e séries online por só R$ 10 a mais que o 700 Mega".
- **O Ultra aponta para o DUO** em casas grandes ou com mais de um andar.
- **No topo da página**, a caixa "Recomendado · 850 Mega · R$ 109,90" leva direto ao cartão. Na barra do topo há atalhos para 360, 700, 850 Mega e 1 Giga.
- **No celular e no tablet**, os 4 planos ficam em carrossel, que abre no Ideal. Isso vale também quando um tablet é girado e a grade vira carrossel. O seletor de velocidade marca o 850 com um ponto vermelho.
- **FAQ, na página e no schema:** a pergunta nova é "O que é o plano DUO?". As respostas sobre preço, qual plano escolher, a internet mais rápida, o upload e "1000 Mega x 1 Giga" foram atualizadas.

Também foram atualizados:
- meta descrições e "Em resumo", que agora tem a linha "Em todos os planos";
- `priceRange` (R$ 89,90 a R$ 149,90), schema `OfferCatalog` (5 ofertas) e `llms.txt`;
- **seção de benefícios:**
  - "Jogue sem travar" deu lugar ao **ViaTV**;
  - filmes e séries valem a partir do 850;
  - o app de livros fica nos planos de 1 Giga.

### Outros ajustes de 05/12/2026

- Saiu a frase "Internet fibra em Nova Araçá e Paraí" do topo da página inicial. As cidades continuam no título da aba, na descrição do Google e no restante da página.
- "Desde 2009" virou **"desde 2017"** no título "Sobre", no schema (`foundingDate`) e no `llms.txt`.
- O endereço de Nova Araçá agora tem **"Sala 102"** em todos os textos: na pergunta "Tem internet fibra óptica em Nova Araçá?" e na descrição da página de Atendimento.

### Confirmar com o cliente

1. **DUO:**
   - o roteador extra está incluso nos R$ 149,90?
   - é um segundo roteador ou um ponto de Wi-Fi mesh?
   - o site diz "roteador extra incluso".
2. **ViaTV:** o que vem no app (canais ao vivo, filmes, quantos canais) e em quais aparelhos funciona. Com isso, o cartão do ViaTV e uma pergunta no FAQ podem explicar melhor.
3. **Roteador do Básico 360:** o site diz "Wi-Fi 5", conforme a informação de 26/11.
4. **Velocidade do Ideal.** Na lista do cliente de 29/11, o plano de 850 dizia "Velocidade de 800 Mb". O site usa 850 Mega.
5. **Selo do Ideal:** é "Recomendado". "Mais escolhido" só quando for verdade.
6. **Upload em Mega** (180, 350, 425 e 500): calculado a partir dos 50% informados.

## Cidade antes do WhatsApp

Todo botão de contato abre uma janela perguntando a cidade. A pergunta muda conforme o assunto:

| Assunto (`data-wa-ctx`) | Pergunta | Opções |
|---|---|---|
| `casa` | Onde você mora? | Moro em Nova Araçá · Moro em Paraí · Moro em outra cidade |
| `empresa` | Onde fica a sua empresa? | Em Nova Araçá · Em Paraí · Em outra cidade |
| `evento` | Onde será o evento? | Em Nova Araçá · Em Paraí · Em outra cidade da região |
| `cliente` | Onde fica a sua conexão? | Em Nova Araçá · Em Paraí · Em outra cidade |
| `geral` | De onde você fala? | Sou de Nova Araçá · Sou de Paraí · Sou de outra cidade |

A cidade entra no lugar de `{cidade}` na mensagem do botão (atributo `data-wa`). Por exemplo, o botão do plano Ideal tem:

```
data-wa="Olá! Quero contratar o plano IDEAL 850 Mega por R$ 109,90/mês em {cidade}."
```

Se a pessoa escolhe Paraí, a mensagem chega assim: *"Olá! Quero contratar o plano IDEAL 850 Mega por R$ 109,90/mês em Paraí-RS."* Em "outra cidade", ela digita o nome e o nome entra na mensagem.

- A última cidade escolhida fica destacada na próxima vez, até a pessoa fechar o navegador.
- Para um link pular a pergunta, use `data-wa-direto` (é o caso de "Mora em outra cidade da região? Pergunte pra gente").
- Os formulários (cobertura, indicação, empresa e evento) já pedem a cidade num campo próprio, então não abrem a janela.

## Velocidade, SEO e IA (revisão de 29/11/2026)

O site já era leve: a página mais pesada tem cerca de 15 KB de HTML compactado, o CSS tem 18 KB e o JavaScript, 6 KB. Também não pula na tela enquanto carrega (CLS 0). O que mudou:

- **Imagens 3D em 4 tamanhos** (360, 600, 800 e 1200 px), e o navegador baixa só o que a tela precisa:
  - no celular, os 3 cartões do início baixam 36 KB em vez de 66 KB;
  - o topo das páginas internas pesa de 23 a 40 KB em vez de 36 a 62 KB.
- **Abertura quase instantânea entre as páginas**: no Chrome e no Edge, a página seguinte começa a carregar quando a pessoa passa o mouse ou encosta o dedo no link. É o bloco `<script type="speculationrules">` no `<head>` de cada página. Os outros navegadores ignoram.
- **Logo do celular ilustrado** (seção do app) em WebP: 12 KB em vez de 22 KB.
- **Data de atualização no schema** (`dateModified`) em todas as páginas, e `lastmod` no `sitemap.xml`. Buscadores e IAs usam isso para saber que as informações são recentes. As páginas de casa, empresas e eventos ganharam um nó `WebPage` próprio.
- **FAQ nova**, na página e no schema: "Qual é a velocidade de upload?".
- **`llms.txt`** ganhou "Perguntas frequentes" (preço, qual plano escolher, fidelidade, instalação, upload e como contratar), no formato que os assistentes de IA citam melhor.
- **`robots.txt`** libera mais assistentes de IA: Perplexity, Apple, Meta, Amazon (Alexa), DuckDuckGo e Common Crawl, que alimenta vários modelos.

Medido e mantido como está:
- **CSS:** só cerca de 1 KB compactado não é usado em nenhuma página. Limpar não compensa o risco de quebrar algo.
- **Ícones:** ficam dentro de cada página e somam 3 KB compactados.

**Ainda depende do domínio**, e é o que mais falta para o SEO:
- `canonical` e `og:url`;
- `og:image` com endereço completo;
- trocar `SEU-DOMINIO` no `sitemap.xml` e no `robots.txt`.

Com o domínio no ar:
- cadastrar o site no Google Search Console e no Bing Webmaster Tools;
- enviar o sitemap.

## SEO

- Cada página tem título, descrição e H1 próprios, focados em uma busca: "planos de internet fibra Nova Araçá e Paraí", "internet para empresas…" e "internet para eventos…". Isso dá mais chance de aparecer em buscas diferentes do que uma página única.
- Schema por página:
  - `LocalBusiness` completo no início;
  - `Service` + `OfferCatalog` com os planos;
  - `Service` de empresas e de eventos;
  - `FAQPage` em cada página com FAQ;
  - `BreadcrumbList` nas páginas internas.
- O `sitemap.xml` lista as 6 páginas. O `llms.txt` ganhou empresas, eventos e a lista de páginas.

## Acessibilidade (revisão de 17/10/2026)

Foi feita uma auditoria automática nas 5 páginas, em 320, 375, 768, 1024 e 1280 px, com as janelas abertas e fechadas. Ela conferiu:
- contraste de todo texto visível (mínimo 4,5:1, ou 3:1 em títulos grandes);
- botões e links sem nome;
- campos sem rótulo;
- ordem dos títulos;
- IDs repetidos;
- áreas de toque menores que 24 px;
- textos estourando botões;
- conteúdo saindo da tela.

O que foi corrigido:
- Painel "Seu evento conectado": o texto estava escuro sobre o fundo escuro (1,4:1). Agora é branco.
- "Indique e ganhe": o degradê vermelho ficou mais escuro para o texto branco passar de 4,5:1.
- "WhatsApp" na barra inferior do celular (4,3:1) e textos do mockup do app (3,8:1).
- Bordas dos campos com 3:1 e texto de exemplo (placeholder) mais escuro.
- Áreas de toque maiores em "Início" (trilha), "Voltar ao topo" e no telefone da loja.
- Em telas de 320 a 400 px: o cabeçalho cabe inteiro, os botões quebram linha em vez de estourar e a grade de tipos de evento vira uma coluna.
- Leitores de tela:
  - o seletor de planos anuncia qual velocidade está marcada;
  - o carrossel de avaliações é anunciado como região;
  - campos com erro são marcados como inválidos.

As mesmas correções de contraste, toque e tela estreita foram aplicadas na `versão-01`.

Ao trocar cores, mantenha texto branco só sobre vermelhos iguais ou mais escuros que `#e10010`, e texto escuro só sobre fundos claros.

## Para confirmar com o cliente antes de publicar

### Loja de Paraí (adicionada em 17/10/2026)

- Endereço: Rua Sete de Setembro, 250, Centro, Paraí - RS, 95360-000. Mesmo telefone e WhatsApp de Nova Araçá.
- **Confirmar o horário.** O site usa o mesmo horário de Nova Araçá nas duas lojas, inclusive no schema.
- **Criar o Perfil da Empresa no Google para a loja de Paraí.** Hoje o Google Maps só mostra o endereço, sem a Via Certa. Um perfil próprio, com fotos, horário e avaliações, é o que mais ajuda a aparecer em "internet Paraí" no mapa e na busca local. Quando existir, troque o mapa e o "Como chegar" da loja de Paraí pelo link do perfil.


O texto das páginas **Empresas** e **Eventos** foi escrito a partir de modelos do mercado (a Infotech, no caso de eventos). Nada disso veio do cliente, então ele precisa confirmar:

1. **Eventos:**
   - quais destes serviços a Via Certa realmente oferece: link de internet temporário, Wi-Fi para o público, rede separada para maquininhas, transmissão ao vivo e suporte no local;
   - se atende fora de Nova Araçá e Paraí;
   - se faz visita técnica ao local;
   - se tem fotos de eventos já atendidos (ajudam muito) e se há algum evento ou cliente que pode ser citado.
2. **Empresas:**
   - quais produtos existem (planos empresariais, link dedicado, IP fixo);
   - se há atendimento prioritário para empresas.
3. Itens que continuam da versão 01: domínio, regras do Indique e ganhe e horário de segunda-feira.
4. Planos: ver "Confirmar com o cliente" em "Planos (05/12/2026)".

## Ver localmente

```bash
python -m http.server 5502 --directory versão-02
```

Depois é só abrir http://localhost:5502.

## Subir no GitHub

Igual à versão 01. Os arquivos `.gitignore`, `.gitattributes` e `.nojekyll` já estão na pasta. Com o GitHub Pages, os endereços ficam `/residencial.html`, `/empresas.html` etc. O GitHub Pages também aceita sem o `.html`.
