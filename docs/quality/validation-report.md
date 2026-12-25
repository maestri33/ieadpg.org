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
