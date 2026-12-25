# Relatório de validação — ciclo 1

- **Data:** 24/12/2026
- **Branch:** `auditoria/fase-a-diagnostico`, criada a partir da `main` do fork (`8892108`, que já contém o PR nº 5)
- **Ambiente:** `wrangler dev` local, Node 22.24, Chrome 159 sem interface, Lighthouse 13.9.1

Nada foi publicado. A `main` não foi alterada.

## Implementado

| ID | Arquivo | Mudança |
| :--- | :--- | :--- |
| B-06 | `public/_headers` | Removidos do bloco `/` os três cabeçalhos de segurança que o bloco `/*` já aplica |
| B-08 | `public/404.html`, `wrangler.json`, `wrangler.toml` | Página "Página não encontrada" com link para o início; `not_found_handling = "404-page"` |
| B-09 | `public/robots.txt`, `public/sitemap.xml` | `robots.txt` liberando o site e apontando o sitemap; sitemap com a URL única |
| B-10 | `public/visit-navigation.css` | Em telas de até 860 px, o texto reserva 60 px à direita para a trilha de pontos |
| C-03 | `public/index.html` | `visit-navigation.css` movido do fim do `<body>` para o `<head>` |

A página 404 traz apenas o nome da congregação e o link de retorno. Nenhuma informação institucional foi criada ou alterada.

## Validado

| Verificação | Antes | Depois |
| :--- | :--- | :--- |
| Cabeçalhos da página inicial (`curl -I`) | `referrer-policy`, `x-content-type-options` e `x-frame-options` duas vezes cada | Uma vez cada |
| Cabeçalhos de outro arquivo (`/visit-navigation.css`) | — | Os três presentes, uma vez cada |
| `/robots.txt` | 404 local | 200, `text/plain` |
| `/sitemap.xml` | 404 | 200, `application/xml`, XML bem formado |
| URL inexistente | 404 com 0 bytes | 404 com a página de erro (1.410 bytes) |
| URL inexistente em navegação de navegador | — | 404 |
| Arquivo inexistente em `/scroll-world/` (passa pelo Worker) | — | 404, com e sem `Range` |
| Vídeo com `Range: 0-1023` | — | 206 com 1.024 bytes |
| Vídeo com `Range` no fim do arquivo | — | 206 com 105 bytes |
| Vídeo com `Range` fora do arquivo | — | 416 |
| Sobreposição texto × trilha, 7 cenas, larguras 320/360/390/430 px | até 32 px | 0 px em todas |
| Mesma medição em 768/860/1.024 px | 0 px | 0 px |
| Rolagem horizontal | ausente | ausente |
| `wrangler deploy --dry-run` | — | Concluído sem erro |
| Lighthouse celular (3 execuções) | Performance 97 (fork) | 100 / 100 / 98; Acessibilidade 100; SEO 100 |
| Lighthouse desktop | 98 (fork) | 100 |

## Efeito colateral observado

O CLS local no celular passou de 0,0006 para 0,007. O Lighthouse atribui o deslocamento à troca de fontes: com a coluna de texto mais estreita, a chegada da fonte definitiva muda a quebra de linha. O valor segue muito abaixo do limite de 0,1.

## Não validado neste ciclo

- Comportamento em produção: nada foi publicado.
- Como o `robots.txt` do repositório se combina com o `robots.txt` gerenciado pela Cloudflare. Conferir após o deploy.
- Aparelhos reais (iPhone, Android de entrada) e leitores de tela.
- Fluidez da rolagem e INP.
- O passo de verificação do GitHub Actions não foi executado para esta branch.

## Como reverter

Cada mudança está isolada em poucos arquivos. Basta não incorporar a branch, ou reverter o commit correspondente.

---

# Relatório de validação — ciclo 2

- **Data:** 24/12/2026
- **Branch:** `auditoria/ciclo-2-links-e-dados`, criada a partir de `auditoria/fase-a-diagnostico`
- **Ambiente:** o mesmo do ciclo 1

Nada foi publicado. A `main` não foi alterada.

## Implementado

| ID | Arquivo | Mudança |
| :--- | :--- | :--- |
| B-02 | `public/scroll-world/scrub-engine.js` | O endereço com o nome da cena abre nela (`#cultos`, `#visite`, `#sonho`, `#dna`, `#missao`, `#revelacao`). Tocar no menu ou nos pontos grava o nome da cena no endereço, sem criar entradas no histórico. Mudar o endereço à mão também rola até a cena |
| B-04 (parte) | `public/scroll-world/scrub-engine.js` | Quando o navegador informa preferência por economia de dados, nenhum vídeo é baixado: as imagens ficam no lugar, como já acontecia com "reduzir movimento" |
| C-02 (parte) | `ARCHITECTURE.md` | Aviso datado no topo, apontando o que está desatualizado e o que não tem confirmação |

Os nomes das cenas já existiam na configuração do site; nenhum texto foi criado ou alterado.

## Validado

Roteiro automatizado em Chrome 159, celular (390×844) e desktop (1.440×900), executado antes e depois, e repetido no estado final.

| Verificação | Antes | Depois |
| :--- | :--- | :--- |
| Abrir `/#cultos` | Ficava no topo | Abre em "A semana tem ritmo", texto totalmente visível, nos dois perfis |
| Abrir `/#visite` | Ficava no topo | Abre em "Venha sonhar com a gente", botões visíveis |
| Abrir `/#dna` | Ficava no topo | Abre em "Seis verdades nos unem" |
| Abrir `/`, `/#voo` e `/#nao-existe` | Topo | Topo, sem erro |
| Clique em "Cultos" no menu (desktop) | Endereço sem alteração | Endereço vira `#cultos`; histórico continua com o mesmo tamanho |
| Toque no ponto "Visite" (celular) | Endereço sem alteração | Endereço vira `#visite`; botões de WhatsApp e mapa visíveis |
| Mudar o endereço para `#dna` com a página aberta | Nada acontecia | Rola até a cena DNA |
| Teclado ao abrir em `#visite` | Botões da cena fora da ordem do Tab | Depois do menu, o Tab chega a "Conversar no WhatsApp" e "Como chegar" |
| Economia de dados ativa | 5 pedidos de vídeo após rolar até o meio | 0 pedidos de vídeo; imagem da cena visível carregada |
| "Reduzir movimento" ativo | 0 vídeos | 0 vídeos (sem mudança) |
| Uso normal | 2 vídeos na abertura | 2 vídeos na abertura (sem mudança) |
| Erros de página ou de console | Nenhum | Nenhum |
| Página inicial, vídeo com `Range`, `wrangler deploy --dry-run` | — | 200, 206 com 1.024 bytes, concluído |
| Lighthouse celular, página inicial (2 execuções) | 100 / 100 / 98 no ciclo 1 | 98 / 100; LCP 1,7–2,4 s; CLS 0,007; Acessibilidade 100; SEO 100 |
| Lighthouse desktop, página inicial (1 execução) | 100 | 98; LCP 1,1 s. O fork original também marcou 98 com LCP 1,1 s; a diferença está dentro da variação entre execuções |

## Limite medido

Abrir direto em `/#cultos` no celular é mais pesado que abrir a página inicial: Performance 92, LCP simulado de 3,3 s (acima da meta de 2,5 s) e 9,3 MB transferidos, porque os três vídeos em volta dessa cena são maiores que os dois primeiros. O texto com dia, horário e endereço aparece assim que o script monta a cena.

Uma tentativa de dar prioridade à imagem da cena de abertura não melhorou o número (Performance 88–89, LCP 3,7 s em três execuções) e foi desfeita. O elemento medido é o parágrafo de texto, não a imagem.

## Não validado neste ciclo

- A economia de dados depende de o navegador informar essa preferência (`navigator.connection.saveData` ou `prefers-reduced-data`). O teste simulou o sinal; não foi conferido em quais aparelhos e navegadores reais ele chega.
- Rolagem suave até a cena em aparelhos reais.
- Comportamento em produção: nada foi publicado.

## Como reverter

As duas mudanças de comportamento estão em um único arquivo e em um único commit.
