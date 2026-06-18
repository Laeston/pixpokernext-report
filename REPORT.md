# PixPoker Next — Relatório Final de Prontidão para Produção
### Documento executivo para decisão de negócio · 17/06/2026

> **Propósito.** Este documento é uma análise de apoio à decisão de negócio entre:
> **(A) prosseguir para produção**, **(B) corrigir os problemas antes de lançar** ou
> **(C) reconstruir a arquitetura do aplicativo**. Consolida toda a auditoria técnica realizada
> (motor de poker, transações e carteira, segurança, escalabilidade, auditoria, administração e
> prontidão operacional).
>
> Cada item está classificado por **Severidade** e por **Bloqueio**. Nenhum nome de arquivo ou
> detalhe de código é citado — apenas o problema, seu impacto de negócio e a urgência.

---

## Legenda

**Severidade:** 🔴 Crítico · 🟠 Alto · 🟡 Médio · ⚪ Baixo · ℹ️ Informativo / Ponto forte

**Bloqueio:**
- 🚫 **Bloqueador (P0)** — corrigir antes de **qualquer** lançamento (inclusive beta com dinheiro fictício).
- 🔒 **Bloqueador (P1)** — corrigir antes do lançamento com **dinheiro real** (correção financeira, integridade ou exigência legal).
- 📈 **Pré-escala** — não impede um lançamento pequeno, mas limita crescimento e disponibilidade.
- — **Não bloqueador** — melhoria de qualidade ou robustez.

---

## 1. Sumário executivo e veredito

O núcleo técnico do PixPoker Next está funcional e coberto por testes (mais de 2.300 testes
automatizados em execução). A contabilidade de dinheiro é consistente e auditável, as cartas dos
adversários não trafegam para o cliente antes do showdown e a lógica de jogo é validada por testes.
Por outro lado, o aplicativo **ainda não constitui um operador de dinheiro real seguro nem em
conformidade legal**: há defeitos críticos exploráveis e a camada de operador (compliance/KYC/AML,
certificação de gerador de números aleatórios — RNG, direitos de privacidade LGPD e recuperação de
desastres testada) está **ausente**.

**Veredito por cenário:**

| Cenário | Veredito | Justificativa |
|---|---|---|
| **Lançar com dinheiro real, hoje** | **NÃO PROSSEGUIR** | 7 defeitos críticos (incluem um vetor de retirada indevida de fundos e um embaralhamento previsível) e ausência da camada legal e operacional obrigatória. |
| **Beta fechado / dinheiro fictício** | **PROSSEGUIR CONDICIONAL** | Aceitável após corrigir os bloqueadores P0; sem dinheiro real, o risco legal sai do caminho crítico. |
| **Lançamento com dinheiro real (Brasil)** | **PROSSEGUIR apenas após P0 + P1** | Poker está fora da Lei 14.790 (classificado como jogo de habilidade — não há licença a obter). A operação é possível, mas exige correção financeira, compliance, recuperação de desastres testada e RNG certificado, com parecer jurídico formal. |

**Recomendação:** o veredito imediato é **não lançar com dinheiro real**. A escolha entre **corrigir
(B)** e **re-arquitetar (C)** depende do objetivo de produto:

- **Para um beta de pequena escala:** o caminho **B** (corrigir os bloqueadores P0) é suficiente e mais
  rápido. Mantém, porém, os limites estruturais da arquitetura atual (processo único, estado em
  memória, ponto único de falha e dívida no modelo de dados).
- **Para um produto profissional e escalável:** recomenda-se o caminho **C** (re-arquitetura faseada),
  pois o ponto único de falha, o teto de escala e a origem comum das inconsistências transacionais são
  **limitações estruturais** — não corrigíveis por ajuste de configuração (detalhado na Seção 5).

Os dois caminhos são complementares: aplicar os bloqueadores **P0** sobre a base atual habilita um
**beta com dinheiro fictício** desde já, enquanto a arquitetura-alvo é construída e migrada de forma
incremental. O **go-live com dinheiro real** deve ocorrer sobre a arquitetura-alvo, com compliance,
recuperação de desastres e RNG certificado.

**Confiança do diagnóstico:** alta no plano técnico (toda constatação Crítica e Alta foi reverificada
de forma independente no código). No plano jurídico, a classificação de poker como jogo de habilidade é
correta hoje, mas é candidata provável à próxima onda regulatória; um parecer jurídico formal é
pré-condição, não uma decisão de engenharia.

---

## 2. Pontos fortes (a preservar)

| | Ponto forte | Descrição |
|---|---|---|
| ℹ️ | **Núcleo financeiro consistente** | Existe um único ponto de código que altera saldo, sempre dentro de transação atômica, com travas e idempotência. O saldo de qualquer jogador é reconstruível a partir do livro-razão, com origem e marca temporal em milissegundos por movimento. |
| ℹ️ | **Sem vazamento de cartas** | O servidor envia a cada jogador apenas as próprias cartas; as dos adversários não trafegam antes do showdown. Um cliente adulterado não obtém informação extra. |
| ℹ️ | **Servidor como autoridade do jogo** | Identidade, vez de agir e posição são validadas no servidor. Perda de conexão ou estouro de tempo não evitam uma derrota. |
| ℹ️ | **Recuperação segura de dinheiro** | Após queda ou reinício, mãos em andamento são anuladas e os valores devolvidos à carteira de forma idempotente (sem pagamento em duplicidade). |
| ℹ️ | **Disciplina de testes e deploy** | Cobertura ampla da lógica de dinheiro; deploy com verificação de saúde e rollback automático. |
| ℹ️ | **Índices de banco adequados** | Índices alinhados às consultas de maior frequência (livro-razão e mãos). |

---

## 3. Registro de problemas por escopo

### 3.1 Transações, Carteira e Livro-razão (correção financeira)

| Sev | Bloqueio | Problema | Descrição / impacto |
|---|---|---|---|
| 🔴 | 🚫 P0 | **Saldo negativo por concorrência na entrada em mesa** | A entrada em mesa e a recarga verificam o saldo sem travar a conta. Entradas simultâneas em várias mesas (ou entrada concorrente com um saque) permitem deixar o saldo negativo e sacar valor inexistente. Explorável de forma intencional, sem depender de falha do sistema. |
| 🟠 | 🔒 P1 | **Pagamento de jackpot em duplicidade** | Em uma sequência específica de falha seguida de reinício, o prêmio de bad-beat pode ser creditado duas vezes. |
| 🟠 | 🔒 P1 | **Falha de gravação do resultado da mão não compensada** | Se a gravação do resultado falhar, a mesa pode travar e o estado em memória divergir do estado durável. |
| 🟠 | 🔒 P1 | **Saque sem proteção contra reenvio (duplo clique)** | Reenviar o pedido de saque cria duas retenções (duplo débito); aprovar ambas resulta em pagamento dobrado. |
| 🟠 | 🔒 P1 | **Recarga imediata creditada apenas em memória** | A recarga entre mãos debita o saldo, mas credita as fichas apenas em memória; uma queda no momento exato debita o jogador sem entregar as fichas. |
| 🟡 | — | **Marcação de recarga pendente sem proteção** | Janela rara de falha que pode perder fichas já debitadas. |
| 🟡 | 📈 | **Tempo-limite curto na transação de liquidação** | Em mãos grandes (all-in múltiplo), a gravação pode exceder o tempo padrão e ser abortada. |
| 🟡 | 🔒 P1 | **Auditoria financeira gravada fora da transação de dinheiro** | Em caso de queda, um movimento de dinheiro pode ficar sem o registro de auditoria correspondente. |
| 🟡 | — | **Pagamento de torneio sem trava final de unicidade no banco** | A proteção contra pagamento duplo depende de um único mecanismo de aplicação; falta uma restrição de unicidade no banco como última linha de defesa. |
| 🟡 | 🔒 P1 | **Sem reconciliação automática de saldo** | A ferramenta que confere saldo real contra o livro-razão existe, mas só roda sob demanda; não há varredura periódica com alerta de divergência. |
| 🟡 | — | **Risco de soma incorreta na reconciliação** | O livro-razão contém linhas de auditoria que não movem saldo; uma soma direta de todas as linhas conta valores em duplicidade (a consulta oficial trata isso; consultas improvisadas não). |
| 🟡 | — | **Rastreabilidade de origem incompleta em alguns fluxos** | Todo débito e crédito é rastreável até a categoria e a parte envolvida. Os fluxos de maior valor (depósito, saque, prêmio, bounty, comissão de afiliado, tesouraria, jackpot e mão) têm vínculo bidirecional com o registro de origem. Já as entradas em mesa (entrada, retirada e recarga) e as cobranças de torneio resolvem apenas para "mesa e assento" ou "torneio", sem chave estrangeira nem ponteiro reverso ao registro exato; o tipo "ajuste administrativo" também é genérico demais. Recomenda-se padronizar os metadados por tipo e gravar o ponteiro reverso. |
| ⚪ | — | **Itens menores de ordenação e metadados** | A ordenação no mesmo milissegundo depende de identificador não sequencial; o campo de origem em metadados é uma convenção, não obrigatória no banco. |

### 3.2 Escalabilidade e Disponibilidade

| Sev | Bloqueio | Problema | Descrição / impacto |
|---|---|---|---|
| 🟠 | 📈 | **Teto de processo único** | Todo o estado de jogo reside em um único processo, sem mecanismo de compartilhamento entre instâncias; não há escalonamento horizontal sem reengenharia. Teto estimado: poucas centenas de jogadores simultâneos. |
| 🟠 | 📈 | **Sem alta disponibilidade (ponto único de falha)** | Uma única instância e um único processo: qualquer falha indisponibiliza a plataforma inteira. |
| 🟡 | 📈 | **Pool de conexões do banco no padrão** | Tende a ser o primeiro gargalo sob carga; não está dimensionado. |
| 🟡 | 📈 | **Custo de transmissão por evento** | A cada ação, o estado completo da mesa é reconstruído e enviado a todos os participantes; degrada em mesas com muitos espectadores. |
| 🟡 | 📈 | **Cálculo pesado bloqueia o servidor** | O cálculo de equity (em situações de all-in) executa de forma síncrona e bloqueia todas as mesas do processo durante o cálculo. |
| 🟡 | — | **Liberação de recursos em memória** | Possível retenção de temporizadores ao remover mesas; caches por usuário não liberados ao sair. |

### 3.3 Auditoria e Rastreabilidade

| Sev | Bloqueio | Problema | Descrição / impacto |
|---|---|---|---|
| 🟡 | 🔒 P1 | **Ações administrativas de dinheiro sem registro de auditoria** | Diversas operações que afetam saldo ou comissão não geram trilha com autor, valores anterior/posterior e motivo. |
| 🟡 | 🔒 P1 | **Leituras de dados pessoais sem registro** | Consultas a e-mail, telefone, CPF e IP não são registradas — exigência de rastreabilidade da LGPD. |
| ⚪ | — | **Limpeza de log de torneio em cancelamento** | O log de eventos é removido em um caminho específico de cancelamento (apenas torneios sem participantes; impacto mitigado). |
| ℹ️ | — | **Pontos fortes** | Todo movimento de dinheiro grava em livro-razão somente-adição; mãos são totalmente reconstruíveis; retenção indefinida de livro-razão e mãos. |

### 3.4 Segurança — Backend

| Sev | Bloqueio | Problema | Descrição / impacto |
|---|---|---|---|
| 🟠 | 🚫 P0 | **Valor de aposta inválido contorna as validações** | Um valor não numérico (NaN/Infinito) ou fracionário passa por todas as checagens e corrompe o pote e as fichas de todos na mão — sabotagem possível por qualquer jogador na sua vez. |
| 🟠 | 🚫 P0 | **Rotas administrativas que emitem moeda sem permissão específica** | Operações que pagam prêmios e emitem moeda promocional exigem apenas perfil de administrador, sem permissão granular (ver também Administração). |
| 🟠 | 📈 | **Cálculo de equity bloqueia o servidor** | Ver Escalabilidade — risco de latência sob jogo real. |
| 🟠 | 📈 | **Transmissão de estado custosa por ação** | Ver Escalabilidade. |
| 🟡 | 📈 | **Sem limite de taxa nos eventos de tempo real** | Possibilita inundação (flood) pelo canal de jogo. |
| 🟡 | — | **Itens diversos** | Log síncrono pesado no caminho de maior frequência; enumeração de contas no cadastro; consulta sem limite de paginação em estatísticas. |
| ℹ️ | — | **Pontos fortes** | Sem brecha de injeção SQL; endpoints de depuração desligados em produção; perfil de administrador revalidado no banco. |

### 3.5 Segurança e Desempenho — Frontend

| Sev | Bloqueio | Problema | Descrição / impacto |
|---|---|---|---|
| 🟠 | 📈 | **Pacote único de ~1 MB sem divisão de código** | Todo usuário baixa o aplicativo inteiro (inclusive a área administrativa) na abertura. |
| 🟠 | 📈 | **Tela da mesa re-renderiza por completo a cada evento** | Sem otimização de renderização; custo elevado em multimesa (até 4 mesas ao vivo). |
| 🟡 | 🔒 P1 | **Token de sessão acessível por script (localStorage)** | Em caso de XSS, o token (inclusive de administrador) pode ser roubado. |
| ⚪ | 🔒 P1 | **Sem política de segurança de conteúdo (CSP)** | Ausência de CSP; a superfície administrativa é enviada no pacote público (divulgação de informação). |
| 🟡 | — | **Imagens grandes sempre carregadas** | Recursos pesados carregados no caminho do jogador. |
| ℹ️ | — | **Pontos fortes** | Sem segredos no cliente; CPF e telefone mascarados; entrada de aposta validada no cliente. |

### 3.6 Integridade do Jogo / Antifraude

| Sev | Bloqueio | Problema | Descrição / impacto |
|---|---|---|---|
| 🔴 | 🔒 P1 | **Sem prevenção em tempo real de conluio e multicontas** | Nada impede duas contas (mesmo dispositivo ou IP) de sentarem na mesma mesa e transferirem fichas (chip-dumping). Existe detecção posterior, mas não bloqueio ao vivo. |
| 🟠 | 🚫 P0 | **Valor de aposta inválido corrompe a mão** | Mesmo problema descrito em Backend — sabotagem da mão. |
| 🟠 | 🚫 P0 | **Conta suspensa ou banida mantém acesso ao dinheiro** | Após o bloqueio de uma conta, o jogador continua jogando e sacando por até 7 dias (a sessão e os saques não revalidam o bloqueio). Reduz a eficácia de toda a detecção de fraude. |
| 🟠 | 📈 | **Superfície aberta para automação (bots)** | Sem proteção antiautomação; um cliente programado pode jogar continuamente em até 4 mesas. |
| 🟡 | 🚫 P0 | **Valor de recarga ou entrada sem checagem de finitude** | Mesma classe do valor de aposta inválido — correção simples. |
| 🟡 | — | **Estatísticas (HUD) consultáveis de qualquer jogador** | Permite traçar perfil de toda a base, não apenas dos adversários de mesa. |
| 🟡 | — | **Chat e reações ao vivo durante a mão** | Canal de sinalização encoberto entre cúmplices. |
| ⚪ | — | **Itens menores** | Histórico de mão acessível sem login (metadados e nomes; cartas permanecem mascaradas); "sentar fora" para evitar blind (em grande parte neutralizado). |
| ℹ️ | — | **Pontos fortes** | Sem vazamento de cartas; servidor autoritativo; queda de conexão não evita derrota. |

### 3.7 Funcionalidades de Poker e Motor de Regras

| Sev | Bloqueio | Problema | Descrição / impacto |
|---|---|---|---|
| 🔴 | 🔒 P1 | **Embaralhamento previsível e sem certificação** | A semente do baralho usa gerador não criptográfico — a ordem das cartas é reconstruível. Não há certificação independente de RNG (iTech/GLI/BMM), requisito para dinheiro real. |
| 🟠 | 🔒 P1 | **Empate por duplo all-in deixa torneio sem campeão** | Em heads-up, a eliminação simultânea atribui o 1º lugar a um assento já eliminado (pagamento incorreto). |
| 🟠 | 🔒 P1 | **Flight tardio em torneio multidia descarta sobreviventes e premiação** | Em torneios de vários dias, o Dia 1 costuma ter vários *flights* (voos de largada em horários ou dias diferentes); quem sobrevive a cada flight avança para o **Dia Final** levando suas fichas. Quando um flight do Dia 1 é concluído **depois** de o Dia Final já ter começado (largada tardia ou atraso na agenda), a rotina de classificação **não inclui esses sobreviventes** no Dia Final — eles são descartados sem aviso nem mensagem de erro. **Consequência:** jogadores que tinham direito a assento e a prêmio ficam de fora e a parcela de premiação correspondente não é paga. É uma perda silenciosa de dinheiro real e quebra de integridade do torneio (o jogador pagou a entrada e foi eliminado por uma falha de agendamento, não no jogo). |
| 🟠 | 📈 | **Sem jogo "mão a mão" na bolha** | A **bolha** é o momento em que faltam poucos jogadores para começar a zona premiada — o próximo eliminado fica de fora do dinheiro e os demais entram na premiação. Nos torneios sérios, perto da bolha ativa-se o modo **mão a mão**: todas as mesas jogam **uma mão por vez e aguardam** as demais terminarem antes de iniciar a próxima. Isso garante que ninguém seja eliminado "fora de sincronia" e que eliminações simultâneas em mesas diferentes sejam tratadas com justiça. Aqui as mesas correm de forma **independente**: uma mesa mais rápida joga mais mãos no mesmo intervalo, o que (a) aumenta injustamente a chance de a eliminação da bolha ocorrer nessa mesa e (b) permite que jogadores em mesas lentas **enrolem (stall)** de propósito para entrar no dinheiro enquanto as mesas rápidas eliminam adversários. **Consequência:** quem alcança a premiação — e, portanto, quem recebe dinheiro real — pode ser determinado pela velocidade da mesa, e não pelo jogo. É um padrão da indústria em torneios (MTTs); sua ausência compromete a integridade e a percepção de justiça do torneio. |
| 🟡 | — | **Itens de torneio** | Casos que podem travar a liquidação; distribuição de envelopes-mistério esgotados; blinds devidos não rastreados em troca de mesa; testes de conservação dependentes de banco. |
| ⚪ | — | **Itens menores e nota** | Itens menores de cobertura e exibição. Nota: o suspeito de "vazamento" no mistério-PKO foi investigado e descartado (uma proteção de conservação reverte a operação). |

### 3.8 Modelo de Dados e Desempenho de Consultas

| Sev | Bloqueio | Problema | Descrição / impacto |
|---|---|---|---|
| 🟠 | 📈 | **Sem retenção ou particionamento de tabelas de crescimento contínuo** | Mãos, ações, estatísticas e livro-razão crescem indefinidamente; sem plano de arquivamento, o desempenho degrada ao longo do tempo. |
| 🟡 | 📈 | **Consultas e índices de relatório** | Leituras de tabela inteira em relatórios; falta de índice composto para relatórios financeiros; pool de conexões no padrão. |
| 🟡 | — | **Estrutura de tabelas** | Tabela de torneio muito larga, misturando unidades (fichas e centavos); colunas JSON grandes nas tabelas de maior volume. |
| ⚪ | — | **Integridade referencial** | Chaves estrangeiras presentes no núcleo financeiro, mas ausentes em cerca de 60% das tabelas; ausência de enums nativos (validação apenas por convenção). |
| ℹ️ | — | **Ponto forte** | Índices das consultas de maior frequência bem definidos. |

### 3.9 Administração / Backoffice

| Sev | Bloqueio | Problema | Descrição / impacto |
|---|---|---|---|
| 🔴 | 🚫 P0 | **Rotas que emitem moeda sem permissão granular nem auditoria** | Pagar prêmios e emitir moeda promocional (sem limite de valor) exige apenas perfil de administrador, sem permissão específica nem registro de auditoria. Qualquer funcionário com perfil de administrador pode emitir moeda sem deixar rastro. |
| 🟠 | 🚫 P0 | **Configuração de agentes e comissão sem permissão nem auditoria** | Definir percentual de rakeback e vínculos de agentes (que determinam pagamentos reais) está acessível a qualquer administrador, sem trilha de auditoria. |
| 🟠 | 🔒 P1 | **Leituras de dados pessoais sem auditoria (LGPD)** | E-mail, telefone, CPF, IP e dispositivos consultáveis sem registro de acesso. |
| 🟠 | 🔒 P1 | **Ferramentas investigativas com acesso amplo demais** | Texto de chat dos jogadores e o grafo de relacionamento acessíveis a perfis sem necessidade investigativa. |
| 🟠 | 🔒 P1 | **Backoffice embutido no mesmo aplicativo (PWA) dos jogadores, com o mesmo login e sem 2FA** | Toda a área administrativa é compilada no **mesmo pacote** entregue a qualquer jogador (qualquer pessoa baixa o código e mapeia as rotas do backoffice). O administrador autentica pelo **mesmo fluxo de login e com o mesmo token** (válido por 7 dias, acessível por script) usado pelos jogadores; **não há segundo fator (2FA), nem app separado, nem isolamento de rede, nem revogação de sessão**. Riscos: (1) o roubo de um único token concede acesso administrativo total e não revogável; (2) uma falha de XSS no app do jogador roda na **mesma origem** que o admin usa, podendo acionar operações do backoffice; (3) operações privilegiadas (tesouraria, agentes, caixa, investigações) não podem ser restringidas a rede corporativa/VPN/IPs autorizados. **Recomendação:** aplicativo de backoffice **separado** (domínio próprio, fora do pacote do jogador), **identidade de operador dedicada com 2FA obrigatório**, sessões curtas e revogáveis, e isolamento de rede (lista de IPs/VPN). Mitigações interinas: separar o código admin do pacote do jogador, exigir 2FA para admin e restringir as rotas administrativas por IP. |
| 🟡 | 🔒 P1 | **Chave Pix exibida em texto puro** | A lista do caixa exibe a chave Pix em texto puro (frequentemente é CPF, e-mail ou telefone), sem registro de acesso. |
| 🟡 | — | **Itens diversos** | Auditoria gravada fora da transação de dinheiro; revogação de dispositivo registrada apenas em log de texto; controle de permissões inconsistente entre rotas; atribuição de papéis sem a regra "conceder apenas o que se possui". |
| ⚪ | — | **Parâmetros de jackpot sem limite superior** | Mitigado por trava de reserva. |
| ℹ️ | — | **Pontos fortes** | Validação robusta de valores nas operações de dinheiro; CPF armazenado com hash; criação de administrador segura; não existem endpoints de ajuste direto de saldo nem de anulação de mão. |

### 3.10 Prontidão Operacional e Conformidade

| Sev | Bloqueio | Problema | Descrição / impacto |
|---|---|---|---|
| 🔴 | 🔒 P1 | **Sem controles de compliance** | Ausência de KYC, AML, verificação de idade, geobloqueio e jogo responsável (limites de depósito e perda, autoexclusão, monitoramento antilavagem). São pré-condições legais para operar dinheiro real. |
| 🔴 | 🔒 P1 | **Sem atendimento aos direitos da LGPD** | Sem captura de consentimento, política de privacidade, encarregado (DPO), direito ao esquecimento ou exportação de dados; dados pessoais armazenados em texto puro. Exigência legal no tratamento de CPF e dados financeiros. |
| 🔴 | 🔒 P1 | **Recuperação de desastres não testada** | Backups apenas por snapshot, sem recuperação ponto-a-ponto (PITR), sem metas de perda e tempo (RPO/RTO) e sem teste de restauração — inadequado para custódia de dinheiro real. |
| 🟠 | 🚫 P0 | **Sem varredura de dependências e vulnerabilidade ativa** | Existe uma falha conhecida de severidade alta na biblioteca de tempo real (corrigível por atualização) e nenhuma varredura automática de segurança de dependências. |
| 🟠 | 📈 | **Observabilidade insuficiente** | Rastreamento de erros instalado, porém não configurado em produção; sem métricas, alertas ou plantão; logs apenas na saída padrão. |
| 🟠 | 🔒 P1 | **Segurança de sessão** | Sem segundo fator (inclusive para administradores), sem bloqueio automático por tentativas, sem revogação de sessão, sem CSP, caixa sem limite de taxa e sem WAF/CDN. |
| 🟠 | 📈 | **Maturidade de testes** | Sem testes ponta a ponta, sem testes de carga e capacidade, sem trava de cobertura; o lint não roda na integração contínua. |
| 🟡 | — | **Entrega mobile** | Apenas aplicativo web instalável (PWA); sem aplicativo nativo iOS/Android e sem presença nas lojas — desvantagem de mercado (não é risco de segurança). |

---

## 4. Roteiro de remediação

**P0 — bloqueadores de código (antes de qualquer lançamento, inclusive beta). Estimativa: 2 a 4 semanas.**
1. Travar a conta na entrada em mesa e na recarga (elimina o saldo negativo por concorrência).
2. Validar o valor de aposta e de entrada (rejeitar não numérico, negativo e fracionário).
3. Fazer a sessão e os saques respeitarem o bloqueio/suspensão em tempo real (com revogação de sessão).
4. Exigir permissão específica e auditoria nas rotas que emitem moeda e configuram agentes.
5. Atualizar a dependência vulnerável e habilitar a varredura automática de segurança.

**P1 — pré-condições para dinheiro real (antes do go-live). Estimativa: 2 a 4 meses + contratações externas.**
6. **RNG:** semente criptográfica e certificação independente (idealmente com esquema verificável — *provably-fair*).
7. **Compliance:** KYC, verificação de idade, geobloqueio, jogo responsável (limites e autoexclusão) e monitoramento antilavagem.
8. **LGPD:** consentimento, política de privacidade, DPO, direito ao esquecimento, exportação e proteção de dados pessoais em repouso.
9. **Recuperação de desastres:** recuperação ponto-a-ponto, metas RPO/RTO e teste real de restauração.
10. **Integridade ao vivo:** converter a detecção de conluio em prevenção (checagem de dispositivo, IP e contas relacionadas ao sentar); habilitar monitoramento e alertas; segundo fator para administradores.
11. Correções financeiras restantes (jackpot em duplicidade, saque duplo, recarga em memória, pagamento incorreto de torneio).

**P2 — escala e crescimento (conforme a demanda).**
12. Alta disponibilidade (estado compartilhado entre instâncias) — remove o ponto único de falha e o teto de poucas centenas; testes de carga; suíte ponta a ponta.
13. Aplicativos móveis nativos e distribuição nas lojas; CDN/WAF.

**Em paralelo, iniciar desde já (fora da engenharia):** parecer jurídico sobre poker, PIX e o regime regulatório; contratação do laboratório de certificação de RNG (prazo longo).

---

## 5. Análise estrutural: limitações que exigem mudança de arquitetura

Três das constatações mais relevantes não são defeitos isolados, e sim **limitações estruturais** da
arquitetura atual. Por isso há um teto para o que a correção pontual (caminho B) pode alcançar.

1. **Ponto único de falha e teto de escala.** Todo o estado de jogo reside em um único processo, em
   memória, sem compartilhamento entre instâncias. Não há ajuste de configuração que resolva isso; é
   necessário externalizar e distribuir o estado das mesas e introduzir comunicação entre instâncias.
   O teto atual é de poucas centenas de jogadores simultâneos e qualquer falha indisponibiliza tudo.
2. **Inconsistências transacionais com origem comum.** Crédito em memória antes da persistência,
   recarga apenas em memória e falha de gravação não compensada decorrem do mesmo modelo: o estado em
   memória é a fonte de verdade durante a mão e o banco é atualizado depois. Um livro-razão baseado em
   eventos (*event-sourcing*) com persistência antecipada (registrar o evento antes de aplicá-lo)
   elimina essa classe de problemas por construção, em vez de corrigir cada ocorrência isoladamente.
3. **Dívida estrutural no modelo de dados.** Tabela de torneio excessivamente larga, misturando
   unidades (fichas e centavos); metadados de origem livres e sem esquema; ausência de chaves
   estrangeiras em cerca de 60% das tabelas; e nenhuma estratégia de particionamento ou retenção para
   tabelas de crescimento contínuo. Um modelo redesenhado é mais auditável e mais econômico de operar.

A essas limitações somam-se escolhas de tecnologia mais adequadas a um produto profissional: um runtime
melhor preparado para concorrência elevada e cálculo intensivo (equity) e um aplicativo móvel nativo.

**Restrição importante:** uma re-arquitetura não deve recomeçar do zero. Os ativos já validados — o
motor de regras de poker, a disciplina do livro-razão como fonte única e a suíte de mais de 2.300
testes — devem ser preservados; uma reescrita total reintroduziria os defeitos de dinheiro hoje
ausentes. O caminho de menor risco é a **migração incremental (padrão *strangler-fig*)**:
- Reaproveitar o motor de regras e os testes como especificação executável da nova implementação.
- Re-arquitetar primeiro o componente de tempo real (estado distribuído) e o livro-razão baseado em eventos; migrar mesa a mesa.
- Preservar o caixa PIX com custódia e os dados e históricos existentes.

---

## 6. Opções de decisão

| Opção | Quando se aplica | Avaliação |
|---|---|---|
| **(A) Prosseguir para produção agora** | — | **Não recomendada.** Defeitos críticos exploráveis e ausência da camada legal e operacional. Risco financeiro e jurídico imediato. |
| **(B) Corrigir e estabilizar** | Para habilitar um beta de pequena escala | **Adequada ao curto prazo.** Resolve os defeitos pontuais e permite um beta ou soft-launch reduzido, mas mantém os limites estruturais (ponto único de falha, processo único, dívida no modelo de dados). Não entrega, por si só, o resultado profissional e escalável. |
| **(C) Re-arquitetar (faseado, reaproveitando o núcleo validado)** | Para o produto profissional e escalável | **Recomendada quando o objetivo é escala e qualidade de operador.** O ponto único de falha, o teto de escala e a origem das inconsistências transacionais são estruturais e só são resolvidos por uma nova arquitetura (estado distribuído, livro-razão baseado em eventos, modelo de dados redesenhado e tecnologia adequada). Risco a mitigar: não recomeçar do zero — reaproveitar o motor de regras e os testes e migrar de forma incremental, preservando o caixa PIX e os dados. |

As opções B e C são complementares: aplicar os bloqueadores P0 sobre a base atual habilita um beta com
dinheiro fictício; em paralelo, construir e migrar para a arquitetura-alvo (C); o go-live com dinheiro
real ocorre apenas sobre a nova arquitetura, com compliance, recuperação de desastres e RNG certificado.

---

## 7. Conclusão e recomendação

O PixPoker Next possui um núcleo de jogo funcional, um diferencial de produto (caixa PIX nativo com
custódia) e uma base de correção financeira já validada — ativos que devem ser preservados. Contudo,
não está pronto para dinheiro real: há defeitos críticos exploráveis e a camada de operador (compliance,
LGPD, recuperação de desastres testada e RNG certificado) está ausente. Além disso, três limitações
(ponto único de falha, teto de escala e a origem comum das inconsistências transacionais) são
estruturais e definem o teto da abordagem de correção pontual.

**Recomendação final:**
1. **Não lançar com dinheiro real no estado atual.**
2. **Curto prazo:** corrigir os bloqueadores P0 e operar um **beta com dinheiro fictício** para validar
   produto e capacidade.
3. **Médio prazo:** executar a **re-arquitetura faseada** (estado distribuído, livro-razão baseado em
   eventos, modelo de dados redesenhado e tecnologia adequada), reaproveitando o motor de regras e a
   suíte de testes, em migração incremental.
4. **Go-live com dinheiro real apenas sobre a arquitetura-alvo**, com compliance, recuperação de
   desastres testada, RNG certificado e parecer jurídico formal.
