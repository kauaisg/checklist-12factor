# Checklist de adocao 12 Factor App — atividade para o dia a dia

Use este checklist para avaliar **uma aplicação real do seu contexto de trabalho**. Não é avaliação: é um mapa de conversa honesta e próximos passos.

**Como usar**

1. Marque o status atual de cada fator (Sim / Parcial / Não / Não se aplica).
2. Anote um **exemplo ou contra-exemplo concreto** onde possível.
3. Escolha **até quatro fatores** para priorizar no próximo mês e defina um responsável.

---

## Legenda rápida

| Símbolo | Significado |
|---------|-------------|
| **S** | Sim — implementado e consolidado |
| **P** | Parcial — existe, mas é frágil ou inconsistente |
| **N** | Não — ausente ou ignorado |
| **NA** | Não se aplica ao meu contexto |

---

## Grupo 1 — Código e Dependências

### Fator I — Codebase
- [ ] A aplicação tem **um único repositório** de código rastreado em controle de versão.
- [ ] Não existem branches permanentes por ambiente (ex.: `branch-producao`, `branch-homologacao`).
- [ ] Cada serviço tem seu próprio codebase (sem código de múltiplos serviços no mesmo repositório sem estratégia clara).

**Observação / exemplo:** _______________________________________________

---

### Fator II — Dependencies
- [ ] Todas as dependências estão **declaradas explicitamente** em arquivo de manifesto (requirements.txt, package.json, pom.xml, etc.).
- [ ] Nenhuma dependência é instalada manualmente no servidor ou pressuposta no sistema operacional.
- [ ] O ambiente de execução é **isolado** (virtualenv, container, etc.) para evitar vazamento de dependências globais.

**Observação / exemplo:** _______________________________________________

---

### Fator III — Config
- [ ] Nenhuma configuração sensível (senha, URL, token) está **hardcoded no código ou comitada no repositório**.
- [ ] Toda configuração que varia entre ambientes é fornecida via **variáveis de ambiente**.
- [ ] A aplicação valida variáveis obrigatórias na inicialização e falha rapidamente se alguma estiver ausente.
- [ ] O arquivo `.env` (se existir) está no `.gitignore`.

**Observação / exemplo:** _______________________________________________

---

## Grupo 2 — Serviços e Build

### Fator IV — Backing Services
- [ ] Banco de dados, cache, fila e serviços externos são acessados via **URL ou credencial injetada por variável de ambiente**.
- [ ] Não existe lógica diferente no código para "banco local" vs "banco de produção".
- [ ] É possível trocar um backing service (ex.: banco) alterando apenas configuração, sem alterar código.

**Observação / exemplo:** _______________________________________________

---

### Fator V — Build, Release, Run
- [ ] O processo de build gera um **artefato imutável** (ex.: imagem Docker com tag de versão).
- [ ] Config e artefato são **combinados na etapa de release**, não durante o build.
- [ ] Ninguém altera código diretamente em produção (sem SSH direto, sem edição manual).
- [ ] Cada release tem **identificador único** e pode ser revertida sem rebuild.

**Observação / exemplo:** _______________________________________________

---

### Fator VI — Processes
- [ ] A aplicação é **stateless**: não armazena estado em memória local entre requisições.
- [ ] Sessões de usuário são armazenadas em **backing service externo** (Redis, banco, etc.).
- [ ] Uploads e arquivos gerados são armazenados em **storage externo** (S3, blob storage), não no disco da instância.

**Observação / exemplo:** _______________________________________________

---

## Grupo 3 — Escalabilidade e Operabilidade

### Fator VII — Port Binding
- [ ] A aplicação inclui o **servidor HTTP embutido** (sem dependência de Tomcat, JBoss ou Apache externos).
- [ ] A porta é configurável via variável de ambiente `PORT`.
- [ ] O serviço expõe sua interface sem necessidade de configuração especial no servidor.

**Observação / exemplo:** _______________________________________________

---

### Fator VIII — Concurrency
- [ ] Diferentes tipos de trabalho (web, worker, scheduler) rodam como **processos separados**.
- [ ] É possível escalar **cada tipo de processo de forma independente** (réplicas diferentes para web e worker).
- [ ] Não existe thread interna para tarefas assíncronas dentro do processo web principal.

**Observação / exemplo:** _______________________________________________

---

### Fator IX — Disposability
- [ ] A aplicação **inicia em poucos segundos** (sem aquecimento de minutos).
- [ ] Ao receber sinal de encerramento (SIGTERM), a aplicação **finaliza requisições em andamento** antes de encerrar (graceful shutdown).
- [ ] Jobs e tarefas em background são **idempotentes** e podem ser reiniciados sem duplicação ou perda de dados.

**Observação / exemplo:** _______________________________________________

---

## Grupo 4 — Paridade e Observabilidade

### Fator X — Dev/Prod Parity
- [ ] O banco de dados usado em desenvolvimento é o **mesmo tipo** usado em produção (ex.: PostgreSQL em ambos).
- [ ] O ambiente de desenvolvimento usa **Docker Compose ou equivalente** para replicar backing services.
- [ ] O tempo entre uma feature ficar pronta e chegar em produção é **medido e reduzido** continuamente.

**Observação / exemplo:** _______________________________________________

---

### Fator XI — Logs
- [ ] A aplicação escreve logs **apenas em stdout**, sem gerenciar arquivos de log próprios.
- [ ] Os logs têm **formato estruturado** (JSON preferencialmente) com campos padronizados (timestamp, level, service, message).
- [ ] Existe uma pilha de coleta e indexação de logs (Loki, ELK, Datadog, CloudWatch, etc.) configurada no ambiente.

**Observação / exemplo:** _______________________________________________

---

### Fator XII — Admin Processes
- [ ] Tarefas administrativas (migrations, seed de dados, limpeza) são executadas no **mesmo ambiente e versão** da aplicação em produção.
- [ ] Scripts administrativos são **versionados no repositório** junto com o código.
- [ ] Não existe script rodando na máquina local de um desenvolvedor apontando diretamente para produção.

**Observação / exemplo:** _______________________________________________

---

## Priorização (preencher após o checklist)

Com base nos itens marcados como **N (Não)** ou **P (Parcial)**, selecione até **quatro fatores** para atacar no próximo mês:

| Fator | Problema identificado | Impacto estimado | Responsável | Prazo |
|-------|-----------------------|------------------|-------------|-------|
| | | | | |
| | | | | |
| | | | | |
| | | | | |

---

## Pontuação de maturidade (opcional)

Atribua pontos por fator:
- **S** = 2 pontos
- **P** = 1 ponto
- **N** = 0 pontos
- **NA** = não conta

**Total máximo:** 48 pontos (24 itens × 2)

| Faixa | Maturidade |
|-------|------------|
| 40–48 | Alta — aplicação cloud-native madura |
| 28–39 | Média — boas práticas presentes, lacunas pontuais |
| 14–27 | Baixa — refatoração prioritária em fatores críticos |
| 0–13  | Crítica — risco operacional e de deploy elevado |
