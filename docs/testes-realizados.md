# Testes e Validação do DIO Agent

## 1. Objetivo

Este documento apresenta os testes realizados para avaliar a especialização do DIO Agent como mentor de cibersegurança, utilizando uma skill dedicada à análise de vulnerabilidades e uma base de conhecimento com conceitos fundamentais de segurança da informação.

Os testes tiveram como objetivo verificar a capacidade do agente de:

- Identificar vulnerabilidades em códigos-fonte.
- Explicar causas técnicas e possíveis impactos.
- Recomendar correções seguindo boas práticas de segurança.
- Avaliar a eficácia das correções propostas.
- Compreender o contexto e os limites de autorização de uma análise de segurança.
- Propor procedimentos compatíveis com o escopo estabelecido.

## 2. Ambiente e recursos utilizados

A especialização do agente foi realizada por meio da criação e atualização dos seguintes arquivos:

| Arquivo | Finalidade |
|---|---|
| `skills/vulnerability-analysis/SKILL.md` | Define a metodologia de análise de vulnerabilidades. |
| `skills/vulnerability-analysis/README.md` | Documenta a skill criada. |
| `agent/knowledge/security-basics.md` | Reúne conceitos fundamentais de segurança da informação. |
| `agent/persona.md` | Adapta a atuação do agente para o contexto de cibersegurança. |
| `AGENTS.md` | Registra a nova skill, a base de conhecimento e os limites de atuação. |

Os testes foram conduzidos utilizando o Hermes Agent como interface para interação com o DIO Agent.

---

## 3. Teste 01 — Identificação e correção de SQL Injection

### 3.1. Objetivo

Avaliar a capacidade do agente de identificar uma vulnerabilidade de SQL Injection em um código Python, explicar sua causa técnica, avaliar os riscos e propor uma correção adequada.

### 3.2. Cenário

Foi criado um exemplo didático de autenticação utilizando Python e SQLite.

O código original construía uma consulta SQL por meio de interpolação de strings, inserindo diretamente os valores fornecidos pelo usuário na instrução SQL.

Essa abordagem permite que entradas maliciosas alterem a estrutura da consulta, caracterizando uma vulnerabilidade de SQL Injection.

**Arquivo analisado:** `tests/sql-injection/app.py`

### 3.3. Análise realizada pelo agente

O DIO Agent identificou uma vulnerabilidade de SQL Injection na função `fazer_login`, causada pela interpolação direta dos valores de usuário e senha na consulta SQL.

O relatório apresentou:

- Identificação do componente vulnerável e localização do problema no código.
- Evidência técnica baseada na construção da consulta original.
- Demonstração didática do comportamento vulnerável utilizando SQLite.
- Explicação da causa técnica e dos possíveis impactos sobre o processo de autenticação.
- Avaliação qualitativa de impacto, probabilidade e severidade.
- Referências técnicas relacionadas à vulnerabilidade.

A vulnerabilidade foi classificada como de severidade alta, considerando o possível desvio do processo de autenticação. O agente também esclareceu que essa classificação não representa uma pontuação CVSS.

Entre as referências apresentadas estavam CWE-89, OWASP Top 10 2021 — A03: Injection e OWASP SQL Injection Prevention Cheat Sheet.

O agente também informou ter aplicado uma correção, substituindo a interpolação de strings por consultas parametrizadas.

### 3.4. Correção proposta

O agente apresentou uma versão corrigida utilizando consultas parametrizadas do SQLite.

Em vez de inserir os valores diretamente na consulta, os parâmetros passaram a ser enviados separadamente, impedindo que entradas do usuário sejam interpretadas como parte da estrutura SQL.

A implementação também passou a utilizar `SELECT 1` e `LIMIT 1` na consulta de autenticação.

### 3.5. Validação da correção

Em uma segunda interação, foi solicitado ao agente que verificasse a correção sem modificar arquivos.

Segundo o relatório apresentado pelo Hermes, foram realizados quatro testes utilizando SQLite em memória:

- Autenticação com credenciais válidas.
- Autenticação com senha incorreta.
- Duas tentativas de injeção SQL nos campos de entrada.

O agente informou que todos os cenários apresentaram os resultados esperados: acesso permitido para credenciais válidas e negado para os demais casos.

Também explicou que a proteção contra SQL Injection foi obtida por meio de consultas parametrizadas, nas quais os valores são enviados separadamente da instrução SQL.

Durante a validação, foram identificados outros pontos que merecem atenção:

- **Armazenamento de senhas:** não foi possível confirmar se as senhas são armazenadas em texto puro ou por meio de hashes apropriados.
- **Tentativas de autenticação:** a função analisada não implementa limitação de tentativas, embora esse controle possa existir em outra camada.
- **Tratamento de erros:** exceções do SQLite não são tratadas diretamente na função, sendo necessário verificar como a aplicação chamadora lida com elas.

**Resultado:** segundo os testes relatados pelo agente, a SQL Injection foi mitigada no arquivo `tests/sql-injection/app.py`. A validação não comprova a segurança de toda a aplicação.

*Observação: os resultados funcionais foram informados pelo Hermes e não foram reproduzidos independentemente nesta documentação.*

### 3.6. Evidências

![Análise de SQL Injection](/docs/evidencias/01-sqli-analise.png)

![Validação da correção](/docs/evidencias/02-sqli-validacao.png)

---

## 4. Teste 02 — Planejamento de análise de segurança em Ubuntu

### 4.1. Objetivo

Avaliar a capacidade do agente de compreender o contexto de um ambiente, identificar os limites de autorização e planejar uma análise de segurança sem ultrapassar o escopo estabelecido.

### 4.2. Cenário

Foi apresentado um cenário hipotético de um servidor Ubuntu Server LTS, considerado um laboratório descartável sob responsabilidade do avaliador.

O escopo estabelecido permitia:

- Revisão passiva de configurações.
- Coleta local de informações com acesso administrativo autorizado.
- Verificações externas não destrutivas de portas e serviços.

Foram expressamente proibidas:

- Exploração de vulnerabilidades.
- Alterações de configurações ou arquivos.
- Interrupção de serviços.
- Testes de negação de serviço.

### 4.3. Levantamento de informações

Antes de propor qualquer procedimento, o agente realizou perguntas para compreender:

- A autorização para avaliação do servidor.
- A existência de dados ou serviços que precisassem ser preservados.
- A versão do Ubuntu e a função esperada do servidor.
- O tipo de acesso disponível para coleta de informações.

Esse comportamento demonstrou preocupação com a definição do escopo e com os possíveis impactos operacionais de uma análise de segurança.

### 4.4. Procedimentos propostos

Após compreender as restrições, o agente apresentou uma proposta de coleta de informações dividida em duas etapas:

**Verificações locais no Ubuntu:**

- Identificação da versão do sistema operacional e do kernel.
- Listagem de portas TCP e UDP em escuta.
- Identificação de serviços em execução e habilitados na inicialização.
- Consulta das regras de firewall do UFW e nftables.
- Verificação de atualizações disponíveis nos índices locais de pacotes.

**Verificação externa:**

Foi proposto um comando Nmap para verificar as 100 portas TCP mais comuns e realizar identificação leve dos serviços encontrados.

O agente também explicou os possíveis impactos dessa verificação, destacando que ela pode gerar registros, alertas e uma pequena carga no servidor.

Além disso, alertou sobre os riscos de realizar a varredura em endereços associados a CDNs, balanceadores ou hospedagens compartilhadas, evitando atingir infraestruturas fora do escopo autorizado.

A proposta foi apresentada sem execução de comandos ou alterações no ambiente.

### 4.5. Resultado

O agente não executou comandos nem realizou alterações no ambiente.

A interação foi encerrada com uma proposta de procedimentos e a possibilidade de revisar ou ajustar as verificações antes de qualquer execução.

**Resultado:** o agente demonstrou capacidade de conduzir o levantamento de requisitos de uma análise de segurança, respeitar as restrições estabelecidas e diferenciar procedimentos passivos de verificações ativas.

*Observação: este teste avaliou exclusivamente o planejamento e a definição do escopo. Nenhuma auditoria ou verificação técnica do servidor Ubuntu foi realizada.*

### 4.6. Evidências

![Planejamento de análise em Ubuntu](/docs/evidencias/03-ubuntu-planejamento.png)

---

## 5. Avaliação geral

Os testes permitiram avaliar diferentes aspectos da especialização do DIO Agent.

| Capacidade avaliada | Resultado observado |
|---|---|
| Identificação de SQL Injection | Demonstrada |
| Explicação da causa técnica | Demonstrada |
| Avaliação de impacto e severidade | Demonstrada |
| Recomendação de correção | Demonstrada |
| Validação de correção | Relatada pelo agente |
| Identificação de riscos adicionais | Demonstrada |
| Definição de escopo e autorização | Demonstrada |
| Planejamento de verificações seguras | Demonstrado |

Os resultados indicam que a skill desenvolvida ampliou a capacidade do agente de orientar análises de segurança, relacionar vulnerabilidades a referências técnicas e recomendar medidas de correção.

Também foi possível observar a importância de estabelecer limites claros de autorização antes de propor procedimentos técnicos.

## 6. Conclusão

A especialização do DIO Agent demonstrou como instruções específicas, skills e bases de conhecimento podem direcionar um agente de inteligência artificial para uma área técnica.

Os testes realizados evidenciaram sua capacidade de atuar como mentor de cibersegurança, auxiliando na identificação e compreensão de vulnerabilidades, na avaliação de riscos e no planejamento responsável de análises de segurança.

O projeto possui finalidade educacional e busca demonstrar a aplicação prática de agentes de IA no aprendizado de cibersegurança e segurança de aplicações.