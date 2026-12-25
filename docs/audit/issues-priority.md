# Problemas e prioridades — ieadpg.org

- **Data:** 24/12/2026 · **Ciclo:** 1
- Evidências e contexto: [`initial-audit.md`](./initial-audit.md)

## Como a classificação foi feita

- **Severidade** — *Alta:* impede ou dificulta que um visitante descubra quem é a igreja, onde fica, quando se reúne ou como falar com ela; ou há risco de informação institucional errada no ar. *Média:* prejudica a experiência, a descoberta ou a manutenção, sem impedir o essencial. *Baixa:* higiene e melhoria.
- **Esforço** (estimativa) — *P:* até 1 hora. *M:* de meio dia a 1 dia. *G:* mais de 1 dia.
- **Risco** — risco de a correção quebrar algo existente.
- **Nível** — conforme a política de autonomia do projeto: verde (pode ser feito em branch de trabalho), amarelo (precisa de aprovação), vermelho (bloqueado sem autorização específica).

Não há nota geral do site neste ciclo: a rubrica de avaliação ainda não foi definida.

## Severidade alta

| ID | Problema | Evidência | Esforço | Risco | Nível | Critério de aceitação | Situação |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| A-01 | Melhorias prontas não estão no ar: o PR nº 5 não foi incorporado à `main` do repositório original | `git`: `main` original em `460097e`; PR nº 5 em `8892108`; JS publicado idêntico ao de `460097e` | P | Baixo | Vermelho (deploy) | Decisão registrada: incorporar e publicar, ou descartar | Aguarda decisão |
| A-02 | Vídeos sem suporte a `Range` na versão publicada; possível falha de reprodução no Safari/iPhone | Documentação da Cloudflare; versão publicada respondeu `200` com 5,1 MB a um pedido de 1 KB em execução local | — | Baixo | Vermelho (deploy) | Pedido `Range` em produção responde `206`; vídeo toca em um iPhone real | Resolvido no PR nº 5, não publicado |
| A-03 | No celular, horário e endereço só aparecem após 7 a 8 telas de rolagem, sem menu | Capturas de tela a 390×844; página com 8.820 px de rolagem; menu oculto abaixo de 1.000 px | M | Médio | Amarelo (conteúdo) | Dia, horário e endereço visíveis na primeira tela ou a um toque | Parcial no PR nº 5 (atalhos "Cultos" e "Visite") |
| A-04 | Dados institucionais divergem entre o site, a sede e o Facebook (endereço, horário de quarta, página do Facebook, e-mail) | Tabela da seção 4 da auditoria | P | Baixo | Amarelo (informação institucional) | Cada dado confirmado por escrito pela liderança e igual em todas as fontes | Aguarda confirmação |
| A-05 | Vínculo com a IEADPG, a CIEADEP e a CGADB não é explicado nem tem link | Leitura da página: só os links de WhatsApp e mapa | M | Baixo | Amarelo (texto institucional) | Texto aprovado, com link para a sede, visível na página | Aguarda texto aprovado |

## Severidade média

| ID | Problema | Evidência | Esforço | Risco | Nível | Critério de aceitação | Situação |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| B-01 | Repositório só tem o site compilado; correções são feitas à mão em arquivos gerados | Arquivos em `public/_astro/` com nome de build; nenhum `.astro` na `main`; os outros 3 repositórios só têm um README | G | Médio | Amarelo (arquitetura) | Código-fonte localizado ou reconstruído, com build reproduzível | **Não localizado** (ciclo 2). Depende de o responsável indicar onde está, ou de decisão sobre reconstruir |
| B-02 | Sem endereços diretos por seção | Menu feito de botões com rolagem por JavaScript | M | Médio | Verde | `ieadpg.org/#cultos` abre na cena dos cultos | **Corrigido na branch do ciclo 2** |
| B-03 | Redes sociais e contato permanente não aparecem na página | Links da página: WhatsApp e mapa | P | Baixo | Amarelo (depende de A-04) | Links confirmados e visíveis | Aguarda A-04 |
| B-04 | Consumo de dados alto: 3,3 MB de vídeo na abertura e 16,2 MB no percurso completo no celular; abrir direto em `#cultos` baixa 9,3 MB | Lighthouse e tamanho dos arquivos | M | Médio | Verde | Com economia de dados ativa, só imagens; vídeos vizinhos carregados sob demanda | **Parcial na branch do ciclo 2** (economia de dados). Carregamento sob demanda dos vizinhos segue proposto: precisa de teste em aparelho real |
| B-05 | Worker lê o vídeo inteiro na memória a cada pedido `Range` | `src/worker.js` | M | Médio | Amarelo (infraestrutura) | Uso de CPU e memória medido em produção; R2 avaliado | Acompanhar após deploy |
| B-06 | Cabeçalhos de segurança repetidos na página inicial | `curl -I` local mostrava cada um duas vezes; causa no próprio `_headers` | P | Baixo | Verde | Cada cabeçalho uma única vez | **Corrigido na branch** |
| B-07 | Faltam `Strict-Transport-Security`, `Content-Security-Policy` e `Permissions-Policy` no `_headers` | Leitura do arquivo; produção não verificada | M | Médio | Amarelo | Cabeçalhos presentes em produção, sem quebrar vídeo nem estatísticas | Proposto |
| B-08 | Endereço inexistente devolve página em branco | Resposta 404 com 0 bytes | P | Baixo | Verde | 404 com mensagem e link para o início | **Corrigido na branch** |
| B-09 | Sem `sitemap.xml`; `robots.txt` sem referência ao sitemap | 404 em produção | P | Baixo | Verde | Ambos respondem 200 com conteúdo válido | **Corrigido na branch** |
| B-10 | Texto passa por baixo da trilha de pontos em celulares | Medição: até 32 px em 320–430 px de largura | P | Baixo | Verde | Sobreposição zero de 320 a 1.024 px | **Corrigido na branch** |

## Severidade baixa

| ID | Problema | Evidência | Esforço | Risco | Nível | Critério de aceitação | Situação |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| C-01 | Dois arquivos de configuração do Wrangler com o mesmo conteúdo | `wrangler.json` e `wrangler.toml` | P | Médio | Amarelo | Um único arquivo, deploy conferido | Proposto |
| C-02 | `ARCHITECTURE.md` desatualizado e com conteúdo não confirmado (ministérios, PIX) | Descreve redirecionamento que não ocorre mais | P | Baixo | Verde | Documento reflete o estado atual; itens não confirmados marcados | Proposto |
| C-03 | Folha de estilo de navegação carregada no fim do `<body>` | `public/index.html` | P | Baixo | Verde | Carregada no `<head>` | **Corrigido na branch** |
| C-04 | Imagens com cache de 1 hora | `_headers`; Lighthouse estima 269 KiB poupados em revisitas | P | Baixo | Verde | Arquivos versionados com cache longo | Proposto |
| C-05 | Dados estruturados sem CEP e bairro | JSON-LD | P | Baixo | Amarelo (depende de A-04) | Endereço completo e confirmado | Aguarda A-04 |
| C-06 | Leitor de tela não testado; seções fora da tela ficam `inert` com o PR nº 5 | `scrub-engine.js` | M | Médio | Verde (teste) | Roteiro de teste com NVDA e VoiceOver executado e registrado | Não verificado |
| C-07 | Script de estatísticas sem aviso de privacidade | `public/index.html` | P | Baixo | Amarelo | Posição definida pelo responsável | Não avaliado |

## Ordem sugerida

1. Confirmar os dados da seção 4 (A-04). Destrava B-03, C-05 e parte de A-05.
2. Decidir sobre o PR nº 5 (A-01). Resolve A-02 e parte de A-03.
3. Revisar e, se aprovada, incorporar a branch `auditoria/fase-a-diagnostico` (B-06, B-08, B-09, B-10, C-03) e depois a `auditoria/ciclo-2-links-e-dados` (B-02 e parte de B-04).
4. Dizer onde está o código-fonte, ou decidir entre manter `public/` à mão e reconstruir o projeto (B-01), antes de qualquer mudança maior de interface.
5. Primeira tela com dia, horário e endereço (A-03).
