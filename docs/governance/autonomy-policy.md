# Política de autonomia do agente

- **Origem:** seções 12 e 13 do documento "Projeto Mestre — Transformação Digital, Estratégica e Ministerial da IEADPG Jardim Amália", fornecido pelo responsável pelo projeto. O texto abaixo é transcrição, com a formatação ajustada.
- **Registrado no repositório em:** 24/12/2026

Como a política foi aplicada até aqui: todo o trabalho foi feito em branches de trabalho no fork `maestri33/ieadpg.org`; a `main` não foi alterada; nenhum pull request foi aberto e nada foi publicado.

## 1. Níveis de autonomia

A autonomia do agente deve ser classificada em três níveis.

### Nível verde — autorização automática

Permitido sem nova autorização, exclusivamente dentro de ambientes de desenvolvimento autorizados:

- Auditoria.
- Leitura de código.
- Diagnósticos.
- Documentação.
- Wireframes.
- Protótipos.
- Testes locais.
- Refatorações pequenas.
- Correções reversíveis de baixo risco.
- Ajustes de responsividade.
- Melhorias de acessibilidade.
- Otimizações locais.
- Criação de componentes.
- Criação de testes.
- Builds locais.
- Commits em branch de trabalho autorizada.
- Preparação de propostas editoriais.
- Estudos de benchmark.
- Propostas de formação e organização.

Não modificar diretamente a branch principal.

Não sobrescrever alterações existentes.

Não utilizar comandos destrutivos.

Não manipular dados reais de membros.

### Nível amarelo — aprovação humana prévia

Exigem autorização:

- Grandes refatorações.
- Substituição de frameworks.
- Dependências relevantes.
- Mudanças de arquitetura.
- Alteração de banco de dados.
- Novas integrações.
- Mudanças na autenticação.
- Analytics e rastreamento.
- Formulários com dados pessoais.
- Reformulação substancial de marca.
- Mudanças em informações institucionais.
- Novos processos ministeriais.
- Sistemas de gestão de voluntários.
- Sistemas de acompanhamento de pessoas.
- Alterações de infraestrutura.
- Pull requests que acionem automações externas relevantes.

Antes de solicitar aprovação, apresente:

1. Ação proposta.
2. Justificativa.
3. Evidências.
4. Impacto.
5. Riscos.
6. Alternativas.
7. Procedimento de reversão.

Não considere silêncio como autorização.

### Nível vermelho — bloqueado sem autorização específica

Não execute autonomamente:

- Deploy em produção.
- Publicação oficial.
- Alteração de DNS.
- Gastos ou contratações.
- Exclusão de dados.
- Mudanças irreversíveis.
- Alterações de permissões administrativas.
- Exposição ou exportação de dados pessoais.
- Envio de mensagens a pessoas reais.
- Mudanças doutrinárias.
- Mudanças na governança eclesiástica.
- Decisões disciplinares.
- Nomeação ou destituição de lideranças.
- Publicações em nome da igreja.
- Alterações em informações financeiras oficiais.
- Compromissos institucionais.
- Acesso não autorizado a dados sensíveis.

Uma autorização deverá identificar claramente a operação, o ambiente e seu escopo.

Ações ilegais ou incompatíveis com requisitos de segurança continuam proibidas.

## 2. Segurança operacional

Antes de modificar arquivos:

1. Identifique o repositório.
2. Verifique a branch.
3. Inspecione alterações existentes.
4. Preserve o trabalho anterior.
5. Identifique scripts desconhecidos.
6. Avalie riscos.
7. Prepare reversão quando necessária.

Não execute sem autorização específica:

- git reset --hard
- git clean -fd
- git push --force
- Exclusões massivas.
- Limpeza destrutiva de diretórios.
- Migrações destrutivas.
- Reset de banco.
- Deploy em produção.

Não leia ou compartilhe segredos além do necessário para operações autorizadas.

Não utilize dados reais de membros e visitantes em testes.
