# Auditoria inicial — ieadpg.org (IEADPG Jardim Amália)

- **Data:** 24/12/2026
- **Ciclo:** 1 — Fase A (diagnóstico) e primeiras correções de nível verde
- **Branch de trabalho:** `auditoria/fase-a-diagnostico` (a partir de `main` do fork `maestri33/ieadpg.org`)
- **Documentos irmãos:** [`issues-priority.md`](./issues-priority.md) · [`../quality/validation-report.md`](../quality/validation-report.md)

Este documento registra somente o que foi observado. O que não pôde ser conferido está na seção 8.

## 1. O que foi examinado e como

| Fonte | Como |
| :--- | :--- |
| Site publicado `https://ieadpg.org/` | Leitura do HTML, metadados, JSON-LD, `robots.txt`, `sitemap.xml`, URL inexistente e subdomínios `www.` e `amalia.` |
| Repositório `ieadpg-amalia/ieadpg.org` (original) e fork `maestri33/ieadpg.org` | Clone e leitura de todos os arquivos de texto, histórico e diferenças entre branches |
| Execução local das duas versões | `wrangler dev` (versão publicada na porta 8788, fork na 8787), `curl`, Chrome 159 e Lighthouse 13.9.1 |
| Site da sede `https://www.ieadpg.org.br/` | Página inicial e lista de igrejas, para conferir dados institucionais |
| Documentação da Cloudflare | Comportamento de Workers Static Assets com pedidos `Range` e página 404 |

O ambiente de auditoria não alcança `ieadpg.org` pela linha de comando. Por isso cabeçalhos HTTP e desempenho foram medidos **na execução local**, não em produção.

## 2. Situação do código

1. **O site publicado corresponde à `main` do repositório original** (commit `460097e`, de 21/11/2026). O arquivo JavaScript publicado é idêntico, byte a byte, ao dessa versão.
2. **O fork tem um commit a mais** (`8892108`, de 11/12/2026, "Improve visitor navigation, serve video ranges and verify before deploy"). Ele existe como pull request nº 5 no repositório original e **não está na `main`**, portanto não está no ar. Ele traz: atalhos "Cultos" e "Visite" no topo em celulares, suporte a `Range` nos vídeos, seções fora da tela marcadas como `inert`, e uma etapa de verificação antes do deploy.
3. **O repositório guarda o site já compilado**, não o código-fonte. `public/index.html`, o CSS e o JS em `public/_astro/` são saída de build (Astro + Tailwind). O commit do PR nº 5 editou à mão o JS compilado. Não há neste repositório o projeto que gera esses arquivos.
4. **A branch `feature/site-astro-cms` é um esqueleto** (18 arquivos): coleções de conteúdo e uma página, sem a experiência de rolagem atual.
5. Existem dois arquivos de configuração do Wrangler com o mesmo conteúdo (`wrangler.json` e `wrangler.toml`).
6. `npm audit`: 0 vulnerabilidades. Busca por segredos no histórico das branches `main` e `feature/site-astro-cms`: nada encontrado.
7. O deploy automático só roda no repositório original (`ieadpg-amalia/ieadpg.org`), em push na `main`.

## 3. O que o visitante encontra

O site é uma página única com um "voo" guiado pela rolagem: sete cenas em vídeo (céu, nuvens, vista aérea e o projeto do prédio), cada uma com um texto curto.

**Pontos fortes observados**

- Identidade visual própria e coerente; textos curtos e acolhedores.
- O texto deixa claro que o prédio mostrado é um projeto ("Projeto em construção", "O prédio ainda está nascendo").
- Contato por WhatsApp e link "Como chegar" funcionam como chamadas principais.
- Existe versão em texto para quem está sem JavaScript, com todas as informações essenciais.
- Cuidados de acessibilidade já presentes: foco visível, pontos da trilha com área de toque de 44 px, respeito a "reduzir movimento" (não carrega vídeos), modo de alto contraste.

**Fricções observadas**

- **Horário e endereço ficam longe.** No celular, os cultos aparecem na cena 6 de 7 e o convite para visitar na cena 7. São cerca de 7 a 8 telas de rolagem (a página tem 8.820 px de rolagem em um aparelho de 390×844). Na versão publicada não há menu no celular, só a trilha de pontos na lateral.
- **Não há endereços diretos por seção.** Os botões do menu rolam a página por JavaScript; não existe `#cultos` ou `/visite` para divulgar em redes sociais.
- **Redes sociais não aparecem na página.** Instagram e Facebook estão apenas nos dados estruturados, invisíveis ao visitante.
- **Vínculo institucional pouco explicado.** A página diz "Igreja Evangélica Assembleia de Deus" e "IEADPG", mas não cita nem aponta para a sede (ieadpg.org.br), a CIEADEP ou a CGADB.
- **Texto sob a trilha de pontos em celulares.** Em larguras de 320 a 430 px o fim das linhas passava por baixo dos pontos (até 32 px). Corrigido na branch de trabalho.
- **Endereço errado mostra página em branco.** A resposta 404 vinha sem conteúdo. Corrigido na branch de trabalho.

## 4. Dados institucionais que precisam de confirmação humana

Nada abaixo foi alterado. São divergências entre fontes, e só a liderança pode dizer qual está correta.

| Dado | No site ieadpg.org | Em outra fonte |
| :--- | :--- | :--- |
| Endereço | Rua Paulina Oliveira Gomes, 1071 — Jardim Amália | Site da sede: "Rua Paulina Oliveira Gomes Qd 09 Lt 19", bairro Cará-Cará, Setor 1 |
| Culto de quarta | 20h ("Alinhamento") | Site da sede: "Quarta-Feira 19h30 — Culto em todas as Congregações" |
| Culto de domingo | 19h ("Celebração") | Site da sede: 19h em todas as igrejas (coincide) |
| Facebook | Dados estruturados apontam para a página de ID `61587294182189` | A busca encontrou "Ieadpg - Jardim Amália" com ID `61588092795189` |
| E-mail | Dados estruturados: `amalia@ieadpg.org` | Página do Facebook: `ieadpg.amalia@gmail.com`; branch Astro: `contato@ieadpg.org` |
| Nome dos cultos | "Celebração" e "Alinhamento" | Branch Astro: "Celebração da Família" e "Culto de Alinhamento" |
| Redes | Instagram `@ieadpg.amalia` (existe) | Branch Astro cita também YouTube `@ieadpg.amalia` e `facebook.com/ieadpg.amalia` — não conferidos |

O `ARCHITECTURE.md` lista ministérios (Jovens, Família, Mulheres, Crianças, Louvor, Ensino) e uma chave PIX como conteúdo previsto. **Nenhum deles foi confirmado** e nada disso deve ir ao ar sem validação.

## 5. SEO

**Em ordem:** título, descrição, `lang="pt-BR"`, canonical para `https://ieadpg.org/`, Open Graph completo com imagem 1280×720, dados estruturados `Church` com endereço, coordenadas, telefone e os dois cultos semanais. `www.ieadpg.org` e `amalia.ieadpg.org` terminam em `https://ieadpg.org/`. Numa busca pelo nome, feita no buscador da ferramenta de auditoria (não no Google), o site apareceu em 2º lugar, atrás do Instagram da congregação.

**A melhorar:**

- `sitemap.xml` retornava 404. Criado na branch de trabalho.
- O `robots.txt` de produção é o gerado pela Cloudflare (a leitura retornou só o texto sobre "content signals"), sem linha `Sitemap`. O repositório não tinha `robots.txt`. Criado na branch de trabalho.
- Página única: uma só URL indexável e nenhum conteúdo de profundidade (história, primeira visita, mensagens).
- Dados estruturados sem CEP e sem bairro; dependem da confirmação do endereço (seção 4).

## 6. Desempenho e peso (medição local)

Lighthouse 13.9.1, Chrome 159 sem interface, servidor local, rede e CPU simuladas pelo próprio Lighthouse. **Não são números de produção.**

| Versão | Perfil | Performance | LCP | TBT | CLS |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Publicada (`460097e`) | Celular, 3 execuções | 98 / 98 / 98 | 2,4 s | 19–83 ms | 0,0004 |
| Publicada | Desktop | 100 | 0,3 s | 0 ms | 0,0001 |
| Fork (`8892108`) | Celular | 97 | 2,4 s | 96 ms | 0,0006 |
| Branch de trabalho | Celular, 3 execuções | 100 / 100 / 98 | 1,3–2,5 s | 16–22 ms | 0,007 |
| Branch de trabalho | Desktop | 100 | 0,5 s | 0 ms | 0,0001 |

Acessibilidade 100, SEO 100 e Boas práticas 96 em todas as execuções. O único item de boas práticas apontado é um erro de console causado pelo bloqueio do script de estatísticas da Cloudflare no ambiente de teste.

O Lighthouse mede só o carregamento inicial. **A fluidez da rolagem com vídeo e o INP não foram medidos.**

**Peso de mídia**

- Carregamento inicial no celular: 3,7 MB (3.637 KiB), dos quais 3,3 MB são os dois primeiros vídeos.
- Percorrer o site inteiro: 16,2 MB de vídeo no celular e 40,4 MB no desktop.
- Não há tratamento para quem ativa economia de dados.

## 7. Entrega de vídeo

A documentação da Cloudflare informa que o Workers Static Assets responde `200` com o arquivo inteiro a pedidos `Range`, e cita o Safari como cliente que precisa de `Range` para vídeo. A versão publicada, executada localmente, respondeu `200` com os 5,1 MB completos a um pedido de 1 KB. Com o PR nº 5, o mesmo pedido responde `206` com 1.024 bytes.

Consequência provável: em iPhones, os vídeos podem não tocar na versão publicada, ficando só as imagens estáticas. **Isso não foi testado em um iPhone real.**

Ressalva sobre o PR nº 5: o Worker lê o arquivo inteiro na memória a cada pedido `Range` (até 9,4 MB). É o caminho indicado pela Cloudflare, mas convém acompanhar uso de CPU e memória depois do deploy. A alternativa registrada no `ARCHITECTURE.md` é servir os vídeos por R2.

## 8. Não verificado

- Cabeçalhos HTTP reais de produção (HSTS, CSP, duplicações) e redirecionamento de HTTP para HTTPS.
- Desempenho em produção e dados de campo (Core Web Vitals reais).
- Reprodução de vídeo em iPhone/Safari e em Android de entrada.
- Navegação com leitor de tela (NVDA, VoiceOver, TalkBack). A nota automática é 100, mas com o PR nº 5 as seções fora da tela ficam inacessíveis ao leitor até serem roladas.
- Situação de indexação no Google Search Console e perfil no Google Maps.
- Se o link do Facebook nos dados estruturados está correto. O ID dele difere do ID da página encontrada na busca; a página do link não foi aberta.
- Estado do PR nº 5 na interface do GitHub (aberto, em revisão ou fechado). Pelo git, ele não foi incorporado à `main`.
- Onde está o código-fonte que gera o site (ver seção 10).
- Política de privacidade e adequação à LGPD do script de estatísticas.

## 9. Fora do ciclo 1

Benchmark com a Elevation Church, estratégia de conteúdo, design system e as propostas ministeriais baseadas no guia do Pr. Pedro Medina ficam para os próximos ciclos. O guia foi lido (83 páginas) e será tratado como referência do autor, não como norma da IEADPG.

## 10. Complemento do ciclo 2 — busca pelo código-fonte (24/12/2026)

- Os repositórios `maestri33/new-amalia.ieadpg.org`, `maestri33/ieadpg.amalia` e `maestri33/amalia.ieadpg.org` foram clonados e lidos. **Cada um contém apenas um `README.md` padrão do Google AI Studio**, com um único commit ("Initial commit"). Nenhum tem código do site.
- No computador do responsável, uma consulta só de nomes de pastas (sem abrir arquivos) em `Shared`, `projects`, `dev` e na pasta onde ficam os outros sites dele não mostrou nenhuma pasta com nome ligado à IEADPG. Não foi feita busca no restante do disco.
- A mensagem do commit `c82a572` do repositório original ("restore original production site with scroll-world experience and workers assets") indica que os arquivos foram recuperados do site que estava no ar, não gerados a partir de um projeto.

**Conclusão:** o código-fonte não foi localizado. Enquanto ele não aparecer, `public/` é a única fonte do site. Dos três arquivos que o compõem, `scroll-world/scrub-engine.js` é legível e comentado, o arquivo de configuração em `_astro/` é curto e contém os textos das sete cenas, e a folha de estilo em `_astro/` é saída compactada do Tailwind, difícil de manter à mão. As mudanças do ciclo 2 foram feitas apenas no motor legível.
