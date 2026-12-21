# Introdução

Esse é um agente derivado do DIO Agent, criado como projeto para o bootcamp **Santander - Cibersegurança do Zero a prática**.

A prática foi desenvolvida num laboratório próprio, apenas para fins educativos.

# O que o apoIA faz? 

Ou, se preferir, qual a especialização dele e porquê ela foi configurada dessa forma.

Além de conter as skills padrão do DIO Agent, o apoIA também possui uma especialização em cibersegurança. Seu objetivo principal é auxiliar estudantes que estejam ingressando na área e precisem de um tutor amigável, que auxile-os passo a passo, mas sem entregar respostas prontas. 

Antes mesmo de dar feedbacks, o apoIA age como um mentor socrático, fazendo perguntas que estimulem o pensamento e incentivem o aluno a pensar por conta própria, sem se apoiar integralmente na IA, o que poderia resultar em pouca aquisição real de conhecimento.

# Alterações feitas

A partir do repositório disponível em `dio-main-agent` foram feitas algumas mudanças:
- Adição do diretório `/skills/vulnerability-analysis/` e seu respectivo arquivo de SKILL.md para acrescentar a habilidade de análise de cibersegurança.
- Adição do arquivo `agent/knowledge/security-basics.md` para que o agente possa ter a base de onde pesquisar para os questionamentos de segurança feitos pelo usuário.
- Acréscimo do conhecimento `security-basics.md` na listagem de conhecimentos do arquivo `AGENTS.md`.
- Acréscimos da habilidade `vulnerability-analysis` na tabela disponível no arquivo `AGENTS.md`. 

Não houveram alterações no arquivo `agent/persona.md` pois a persona do agente já estava alinhada com os acréscimos feitos para acolher a habilidade de análise de vulnerabilidade.

# Como utilizar

Para executar o agente, utilize um terminal e acesse o diretório onde ele está armazenado.
A título de exemplo, será usado o caminho ~/Documentos/Estudos/apoIA. Após acessá-lo, digite o comando que inicia o harness (na configuração de teste foi utilizado o harness Hermes, portanto o comando era `hermes`).

Uma vez iniciado o sistema, a skill pode ser ativada ao se fazer qualquer menção a cibersegurança ou assuntos derivados (OWASP, vulnerabilidade, segurança da informação etc). 

# Testes realizados

- [Testes de segurança](analises/seguranca.md)
- [Testes de usabilidade](analises/usos.md)
