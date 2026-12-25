# Roteiro — ieadpg.org

- **Atualizado em:** 24/12/2026 (fim do ciclo 2)
- Detalhes: [`audit/initial-audit.md`](audit/initial-audit.md) · [`audit/issues-priority.md`](audit/issues-priority.md) · [`quality/validation-report.md`](quality/validation-report.md) · [`governance/autonomy-policy.md`](governance/autonomy-policy.md)

Este roteiro separa o que foi feito, o que está parado esperando decisão e o que ainda nem começou. Nada aqui foi publicado.

## Onde estamos

| Fase | O que é | Situação |
| :--- | :--- | :--- |
| A — Diagnóstico | Inventário do site e do código | Feito para o site público, o repositório original, o fork e os outros três repositórios. Faltam produção, aparelhos reais e leitor de tela |
| B — Planejamento | Matriz de prioridades e arquitetura proposta | Matriz feita. Arquitetura da informação ainda não proposta |
| C — Correções essenciais | Falhas de integridade, navegação e experiência | Sete correções prontas em duas branches, aguardando revisão |
| D — Modernização digital | Interface, componentes e conteúdo validado | Não iniciada. Depende do código-fonte e dos dados confirmados |
| E — SEO e performance | Otimização e medição | `robots.txt` e `sitemap.xml` prontos. Medição em produção pendente |
| F — Integração estratégica | Propostas de acolhimento, formação e organização | Não iniciada |
| G — Validação | Testes, revisão visual, antes e depois | Feita localmente a cada ciclo. Nada validado em produção |
| H — Entrega | Resultados, pendências e próximos passos | Relatórios dos ciclos 1 e 2 entregues |

## Branches de trabalho

| Branch | Base | Conteúdo |
| :--- | :--- | :--- |
| `auditoria/fase-a-diagnostico` | `main` do fork (inclui o PR nº 5) | Cabeçalhos duplicados, página 404, `robots.txt`, `sitemap.xml`, sobreposição de texto no celular, documentos da auditoria |
| `auditoria/ciclo-2-links-e-dados` | `auditoria/fase-a-diagnostico` | Endereços diretos por cena, economia de dados, aviso no `ARCHITECTURE.md`, política de autonomia, este roteiro |

## Decisões que travam o avanço

1. **Dados institucionais** (A-04): endereço, horário de quarta, link do Facebook e e-mail divergem entre fontes. Só a liderança pode confirmar.
2. **PR nº 5** (A-01): incorporar e publicar, ou não. Ele corrige a entrega de vídeo e dá atalhos no celular.
3. **Código-fonte** (B-01): não foi localizado. Ou o responsável indica onde está, ou se decide entre manter `public/` à mão e reconstruir o projeto.
4. **Texto sobre o vínculo institucional** (A-05): precisa de redação aprovada.

## Próximos ciclos

Em ordem de impacto. Os itens marcados com 🟢 podem ser feitos sem nova autorização; os marcados com 🟡 precisam de aprovação antes.

1. 🟢 Estudo de benchmark com a Elevation Church e proposta de arquitetura da informação (`architecture/information-architecture.md`), marcando para cada área o que existe hoje, o que falta e o que depende de confirmação.
2. 🟡 Primeira tela com dia, horário e endereço (A-03). Reorganiza informação já publicada, mas muda o texto da abertura.
3. 🟢 Carregar os vídeos vizinhos só quando o visitante começar a rolar (B-04). Reduz o peso da abertura direta em `#cultos`; precisa de teste em aparelho real antes de ir ao ar.
4. 🟢 Roteiro de teste com leitor de tela e em iPhone, para ser executado por uma pessoa (C-06, A-02).
5. 🟡 Cabeçalhos `Strict-Transport-Security`, `Content-Security-Policy` e `Permissions-Policy` (B-07).
6. 🟢 Propostas ministeriais, como documentos sujeitos à validação pastoral: `ministry/leadership-framework.md`, `ministry/discipleship-proposal.md` e `ministry/forty-day-plan.md`. O guia do Pr. Pedro Medina entra como referência do autor, com os limites definidos no documento mestre.
7. 🟡 Redes sociais e contato permanente na página (B-03), depois de A-04.

## O que este roteiro não promete

Não há nota geral do site, porque a rubrica de avaliação ainda não foi definida. As metas de desempenho só foram medidas em execução local.
