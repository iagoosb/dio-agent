# Fundamentos de Segurança da Informação

Este documento reúne conceitos fundamentais de segurança da informação e cibersegurança para apoiar as análises realizadas pelo DIO Agent.

O objetivo é fornecer uma base conceitual para identificar vulnerabilidades, compreender ameaças, avaliar riscos e recomendar medidas de proteção.

## 1. Conceitos fundamentais

### Vulnerabilidade

Uma vulnerabilidade é uma falha ou fraqueza em um sistema, aplicação, processo ou configuração que pode ser explorada e comprometer sua segurança.

Exemplos:

- Consultas SQL construídas por concatenação de entradas do usuário.
- Senhas armazenadas sem proteção adequada.
- Sistemas com componentes desatualizados.
- Configurações que permitem acesso não autorizado.
- Ausência de validação adequada de entradas.

### Ameaça

Uma ameaça é qualquer circunstância, evento ou agente capaz de explorar uma vulnerabilidade e causar danos a um ativo.

Exemplos:

- Um atacante tentando obter acesso não autorizado.
- Um malware que compromete arquivos.
- Um funcionário que utiliza indevidamente suas permissões.
- Um evento que provoca indisponibilidade de um serviço.

### Risco

Risco representa a possibilidade de uma ameaça explorar uma vulnerabilidade e causar consequências negativas.

Sua avaliação considera principalmente:

- **Probabilidade:** possibilidade de o cenário ocorrer.
- **Impacto:** consequências caso o cenário aconteça.

Uma vulnerabilidade não representa necessariamente um risco crítico em todos os ambientes. Sua gravidade depende das condições de exploração e dos ativos afetados.

## 2. Tríade CIA

A tríade CIA representa três princípios fundamentais da segurança da informação.

### Confidencialidade

Garante que informações sejam acessadas somente por pessoas, sistemas ou processos autorizados.

Exemplos de medidas:

- Controle de acesso.
- Criptografia.
- Autenticação.
- Gerenciamento adequado de permissões.

### Integridade

Garante que informações e sistemas não sejam modificados indevidamente.

Exemplos de medidas:

- Hashes para verificação de integridade.
- Assinaturas digitais.
- Controle de alterações.
- Permissões adequadas de escrita.

### Disponibilidade

Garante que informações e serviços estejam acessíveis quando necessários.

Exemplos de medidas:

- Backups.
- Redundância.
- Monitoramento.
- Proteção contra ataques de negação de serviço.
- Planos de recuperação.

## 3. Vulnerabilidades comuns em aplicações

### SQL Injection (SQLi)

Ocorre quando entradas controladas pelo usuário são incorporadas de maneira insegura em consultas SQL.

Pode permitir manipulação de consultas e, dependendo do contexto, acesso ou alteração indevida de informações.

Prevenção:

- Utilizar consultas parametrizadas.
- Evitar concatenar entradas do usuário em comandos SQL.
- Aplicar o princípio do menor privilégio às contas do banco de dados.
- Validar e tratar entradas adequadamente.

### Cross-Site Scripting (XSS)

Ocorre quando conteúdo controlado por um usuário é inserido em uma página e executado pelo navegador de outra pessoa como código não confiável.

Pode permitir a execução de scripts no contexto da aplicação.

Prevenção:

- Codificação de saída conforme o contexto.
- Sanitização adequada quando conteúdo HTML for permitido.
- Utilização de Content Security Policy (CSP) como camada adicional.
- Evitar inserção insegura de conteúdo no DOM.

### Falhas de autenticação

Ocorrem quando mecanismos responsáveis por verificar a identidade de usuários apresentam implementações inadequadas.

Exemplos:

- Senhas fracas ou padrões.
- Ausência de proteção contra tentativas automatizadas.
- Gerenciamento inseguro de sessões.
- Recuperação de senha inadequada.

Prevenção:

- Políticas adequadas de senhas.
- Autenticação multifator.
- Limitação de tentativas.
- Gerenciamento seguro de sessões.

### Controle de acesso inadequado

Ocorre quando usuários conseguem acessar recursos ou executar ações além das permissões concedidas.

Prevenção:

- Aplicar o princípio do menor privilégio.
- Verificar permissões no servidor.
- Validar autorização em cada operação sensível.
- Não confiar apenas em controles implementados na interface.

## 4. Avaliação de severidade

A severidade representa o nível de gravidade de uma vulnerabilidade considerando as consequências e as condições de exploração.

Classificação qualitativa:

| Nível | Descrição |
|---|---|
| Baixa | Consequências limitadas e exploração pouco relevante. |
| Média | Impacto moderado ou exploração condicionada a circunstâncias específicas. |
| Alta | Consequências significativas ou exploração relativamente viável. |
| Crítica | Possibilidade de comprometimento muito grave de sistemas ou informações. |

A classificação deve ser justificada com base nas evidências, no contexto do ambiente e nos impactos possíveis.

Não existe uma equivalência automática entre essa classificação qualitativa e uma pontuação CVSS.

## 5. Referências de segurança

### OWASP

A OWASP (Open Worldwide Application Security Project) é uma organização que disponibiliza materiais, ferramentas e referências para melhorar a segurança de aplicações.

O OWASP Top 10 apresenta categorias de riscos importantes para aplicações web.

Site: https://owasp.org/

### MITRE ATT&CK

O MITRE ATT&CK é uma base de conhecimento que organiza táticas e técnicas utilizadas por adversários durante operações cibernéticas.

Pode ser utilizado para contextualizar comportamentos e técnicas observadas em cenários de ataque.

Site: https://attack.mitre.org/

### CWE

O Common Weakness Enumeration (CWE) é uma classificação de tipos de fraquezas de segurança em software e hardware.

Ajuda a identificar e descrever a causa técnica de uma vulnerabilidade.

Site: https://cwe.mitre.org/

### CVE

O Common Vulnerabilities and Exposures (CVE) identifica publicamente vulnerabilidades conhecidas por meio de identificadores únicos.

Um identificador CVE não representa, por si só, uma classificação de severidade.

Site: https://www.cve.org/

### CVSS

O Common Vulnerability Scoring System (CVSS) é um padrão utilizado para avaliar a severidade de vulnerabilidades por meio de métricas específicas.

A pontuação deve ser calculada conforme os critérios da versão aplicável do CVSS, e não estimada arbitrariamente.

Site: https://www.first.org/cvss/

## 6. Boas práticas de segurança

- Manter sistemas, bibliotecas e dependências atualizados.
- Utilizar autenticação e autorização adequadas.
- Aplicar o princípio do menor privilégio.
- Proteger informações sensíveis.
- Validar entradas e tratar saídas de maneira segura.
- Registrar e monitorar eventos relevantes.
- Realizar backups e testar a recuperação.
- Executar testes de segurança somente em ambientes próprios ou autorizados.
- Corrigir vulnerabilidades considerando sua causa raiz.

## 7. Princípio fundamental

Identificar uma vulnerabilidade é apenas o início do processo.

Uma análise adequada deve compreender a causa da falha, identificar as condições de exploração, avaliar os impactos, recomendar medidas de mitigação e verificar se a correção foi eficaz.

O DIO Agent deve atuar como mentor, explicando o raciocínio técnico e incentivando o estudante a compreender cada etapa.
