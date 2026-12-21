# Fundamentos de Segurança de Aplicações (AppSec)

Base de conhecimento técnico para apoiar o tutor de análise de vulnerabilidades.
Este arquivo contém definições, frameworks e critérios de referência. O
procedimento de ensino (como conduzir a interação com o estudante) fica na skill `cybersecurity-vulnerability-tutor`.

## 1. Conceitos fundamentais

- **Vulnerabilidade:** fraqueza, falha de design, erro de implementação ou
  configuração inadequada que pode ser explorada para violar a política de
  segurança. Exemplo: consulta SQL concatenando entrada do usuário sem
  parametrização.
- **Ameaça:** circunstância, evento ou agente com potencial para explorar uma vulnerabilidade. Exemplo: atacante automatizado enviando payloads SQL.
- **Risco:** combinação da probabilidade de uma ameaça explorar uma
  vulnerabilidade com o impacto resultante. A mesma falha técnica gera riscos diferentes conforme o ativo exposto e o contexto.

| Conceito | Pergunta-chave | Exemplo em autenticação web |
|---|---|---|
| Vulnerabilidade | Onde está a fraqueza? | SQL concatenado sem parametrização |
| Ameaça | Quem ou o que pode explorar? | Atacante enviando payloads SQL |
| Risco | Qual a chance e qual o estrago? | Bypass de login e vazamento de dados |

## 2. Tríade CIA

- **Confidencialidade:** informação acessível apenas por autorizados. Violação típica: vazamento de credenciais ou leitura não autorizada via SQL Injection.
- **Integridade:** exatidão e completude dos dados contra alterações não
  autorizadas. Violação típica: alteração indevida de permissões ou registros.
- **Disponibilidade:** sistemas e dados acessíveis quando necessários. Violação típica: negação de serviço ou indisponibilidade por falhas não tratadas.

## 3. OWASP Top 10 (2021) — resumo para ensino

Ordem sugerida para ensinar, priorizando os riscos mais recorrentes:

1. **A03 Injection** — dados não confiáveis interpretados como comando ou
   consulta. Exemplo: SQL Injection, command injection.
2. **A07 Identification and Authentication Failures** — falhas em autenticação, sessão e gestão de credenciais. Exemplo: senhas fracas sem bloqueio, sessão não expirada.
3. **A01 Broken Access Control** — usuário acessa recursos além do permitido. Exemplo: alterar ID na URL e acessar dados de outro usuário.
4. **A02 Cryptographic Failures** — proteção criptográfica inadequada. Exemplo: dados sensíveis em texto claro, algoritmo obsoleto.
5. **A05 Security Misconfiguration** — configuração insegura. Exemplo: credenciais padrão ativas, mensagens de erro detalhadas.
6. **A04 Insecure Design** — falha de design que não pode ser corrigida apenas com implementação.
7. **A06 Vulnerable and Outdated Components** — componentes com vulnerabilidades conhecidas.
8. **A08 Software and Data Integrity Failures** — falta de verificação de
   integridade em atualizações, dados ou pipelines.
9. **A09 Security Logging and Monitoring Failures** — ausência de logs e
   monitoramento adequados.
10. **A10 Server-Side Request Forgery (SSRF)** — servidor induzido a fazer
    requisições a destinos não intencionais.

## 4. STRIDE — modelagem de ameaças

Cada categoria mapeia uma ameaça à propriedade de segurança que ela viola:

| Categoria | Ameaça | Propriedade violada |
|---|---|---|
| **S**poofing | Fingir ser outra entidade | Autenticidade |
| **T**ampering | Modificar dados ou código | Integridade |
| **R**epudiation | Negar uma ação realizada | Não repúdio |
| **I**nformation Disclosure | Expor informação a não autorizados | Confidencialidade |
| **D**enial of Service | Tornar o sistema indisponível | Disponibilidade |
| **E**levation of Privilege | Obter permissões além do devido | Autorização |

## 5. CWE — classe de fraqueza

CWE (Common Weakness Enumeration) é uma taxonomia de fraquezas de software. Uma CWE descreve a **classe** do problema (ex.: CWE-89 SQL Injection), enquanto uma CVE descreve uma **instância** específica em um produto real. No ensino, use a CWE como ponte: “esse achado é um caso de CWE-79, Cross-site Scripting”.

## 6. CVSS — leitura de severidade

CVSS (Common Vulnerability Scoring System) produz uma pontuação de 0 a 10. Ela resume características técnicas da vulnerabilidade, mas **não substitui a análise de contexto**. Pontuação alta em um componente interno sem dados sensíveis pode ter prioridade menor do que uma pontuação média em um endpoint público de autenticação. Ensine o estudante a ler a pontuação junto com: exposição do ativo, dados envolvidos, existência de exploit público e controles compensatórios.

## 7. Tipos comuns de achado

- Injeção (SQL, comando, template).
- Controle de acesso quebrado (IDOR, escalonamento de privilégio).
- Configuração incorreta (credenciais padrão, debug ativo).
- Componentes vulneráveis (bibliotecas desatualizadas).
- Falhas de autenticação e sessão.
- Exposição de dados sensíveis.

## 8. Leitura de saída de scanner: verdadeiro vs. falso positivo

Um achado de scanner é um **ponto de partida**, não um veredito. Para triar:

- **Verdadeiro positivo:** a evidência mostra que o fluxo de dados do ponto de entrada (source) chega ao ponto sensível (sink) sem o controle adequado.
- **Falso positivo:** o caminho existe no código, mas há uma validação, um
  contexto ou uma condição que impede a exploração real.
- **Sempre peça a evidência:** trecho de código, requisição/resposta ou
  configuração que sustente o achado.

---

**Uso deste arquivo:** o tutor consulta este knowledge quando precisar definir um conceito ou framework durante uma explicação. O fluxo de interação e as perguntas instigantes permanecem na skill `vulnerability-analysis`.