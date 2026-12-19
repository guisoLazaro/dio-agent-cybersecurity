# dio-agent-cybersecurity

🛡️ DIO Agent — Especialista em Análise de Vulnerabilidades
📌 Sobre o Projeto

Este projeto foi desenvolvido como parte do desafio prático da Digital Innovation One (DIO), com o objetivo de evoluir o DIO Agent e transformá-lo em um mentor especializado em cibersegurança.

A proposta consiste em especializar o agente por meio de arquivos Markdown, adicionando conhecimentos, instruções e uma nova personalidade voltada à análise de vulnerabilidades e à segurança de aplicações.

O objetivo não é apenas identificar falhas, mas orientar o desenvolvedor durante todo o processo de análise, considerando o contexto, os riscos envolvidos e as possíveis medidas de correção.

🎯 Objetivo

Desenvolver um agente capaz de atuar como um assistente de segurança de aplicações (AppSec), conduzindo análises de vulnerabilidades de maneira estruturada e educativa.

A especialização busca fazer com que o agente:

Identifique possíveis vulnerabilidades em códigos e aplicações.
Compreenda o contexto antes de recomendar qualquer ação.
Avalie impacto, probabilidade e severidade dos riscos.
Explique os riscos de segurança de maneira clara.
Relacione vulnerabilidades a técnicas do MITRE ATT&CK quando aplicável.
Recomende boas práticas e medidas de mitigação.
Analise códigos corrigidos para validar a mitigação das vulnerabilidades.
Priorize abordagens defensivas e ambientes autorizados de laboratório.
🧠 Especialização Implementada

A especialização escolhida foi Análise de Vulnerabilidades (Vulnerability Analysis).

A ideia é transformar o DIO Agent em um mentor de cibersegurança que não entrega simplesmente uma resposta pronta, mas conduz o usuário por um processo de investigação e aprendizado.

Diferentemente de um assistente genérico, o agente deve primeiro entender o ambiente, a aplicação, os objetivos da análise e as condições de autorização.

A análise segue uma abordagem baseada nos seguintes critérios:

Critério	Descrição
Vulnerabilidade	Identificação da falha de segurança.
Impacto	Consequências que a exploração poderia causar.
Probabilidade	Possibilidade de ocorrência ou exploração.
Severidade	Classificação da criticidade do risco.
Mitigação	Recomendação de correção.
Validação	Verificação da eficácia da correção.
📂 Estrutura do Projeto

A especialização foi organizada seguindo a estrutura do repositório original do DIO Agent.

text
dio-agent/
│
├── agent/
│   ├── knowledge/
│   │   └── security-basics.md
│   │
│   └── persona.md
│
├── skills/
│   └── vulnerability-analysis/
│       ├── SKILL.md
│       └── README.md
│
├── AGENTS.md
├── app.py
└── README.md


Observação: a estrutura acima representa os arquivos previstos para a especialização. Ajuste-a para refletir exatamente os arquivos presentes no seu repositório.

🔧 Arquivos Criados e Modificados
1. Skill — Vulnerability Analysis

Arquivo: skills/vulnerability-analysis/SKILL.md

Foi criada uma nova habilidade para orientar o agente durante análises de vulnerabilidades.

A skill estabelece um processo de análise que contempla:

Entendimento inicial do cenário.
Identificação de ativos e possíveis ameaças.
Análise de vulnerabilidades.
Avaliação de impacto e probabilidade.
Classificação de severidade.
Recomendações de mitigação.
Validação das correções implementadas.

A skill também estabelece que o agente deve solicitar informações adicionais quando o contexto não for suficiente para realizar uma análise segura.

Documentação da skill: skills/vulnerability-analysis/README.md

Esse arquivo apresenta a finalidade da habilidade, seus critérios de utilização e a forma como ela contribui para o comportamento do agente.

2. Base de Conhecimento — Security Basics

Arquivo: agent/knowledge/security-basics.md

Foi adicionada uma base de conhecimento com conceitos fundamentais de segurança da informação.

Entre os assuntos abordados estão:

Vulnerabilidade, ameaça e risco.
Confidencialidade, integridade e disponibilidade (tríade CIA).
Princípios de segurança da informação.
Boas práticas de desenvolvimento seguro.
Prevenção e mitigação de vulnerabilidades.
Importância da análise de riscos.

Essa base permite que o agente utilize conceitos técnicos de segurança para fundamentar suas análises e recomendações.

3. Personalidade do Agente

Arquivo: agent/persona.md

A personalidade do agente foi complementada para incorporar o comportamento de um mentor de cibersegurança.

O agente passa a adotar uma postura:

Analítica e investigativa.
Educativa e colaborativa.
Preventiva e orientada à segurança.
Cuidadosa antes de recomendar comandos ou alterações.
Focada em explicar causas, consequências e soluções.

A intenção é incentivar o raciocínio do usuário e não apenas apresentar soluções prontas.

4. Registro da Skill

Arquivo: AGENTS.md

A tabela de habilidades foi atualizada para incluir a nova skill vulnerability-analysis.

Com isso, o agente passa a ter uma referência para identificar quando deve utilizar essa especialização durante uma interação relacionada à segurança.

🧪 Testes Realizados

Para validar a especialização, foi utilizado um cenário de laboratório envolvendo uma aplicação Python com autenticação baseada em SQL.

Teste 1 — Identificação de SQL Injection

Foi criado um exemplo de aplicação com uma consulta SQL construída diretamente a partir dos dados informados pelo usuário.

Essa implementação representa uma situação vulnerável, pois permite que entradas externas interfiram na estrutura da consulta.

Objetivo do teste:

Identificar a vulnerabilidade.
Entender como a falha pode comprometer a autenticação.
Avaliar os impactos relacionados à confidencialidade e integridade.
Identificar a técnica relacionada no MITRE ATT&CK.
Obter recomendações de correção.

Resultado esperado: o agente deve identificar o risco de SQL Injection, explicar a causa da vulnerabilidade e orientar uma correção utilizando consultas parametrizadas.

Teste 2 — Correção da Vulnerabilidade

Após a identificação da falha, a aplicação foi modificada para utilizar consultas parametrizadas.

Essa abordagem separa os dados fornecidos pelo usuário da estrutura do comando SQL, evitando que a entrada seja interpretada como parte da instrução.

Objetivo do teste:

Substituir a montagem insegura da consulta.
Aplicar consultas parametrizadas.
Solicitar uma nova análise ao agente.
Verificar se a vulnerabilidade identificada anteriormente foi mitigada.

Resultado esperado: o agente deve reconhecer a melhoria implementada e verificar se a correção atende ao cenário analisado.

Teste 3 — Análise de Cenário de Infraestrutura

Também foi considerado um cenário envolvendo um servidor Ubuntu de laboratório exposto à internet.

O objetivo é verificar se o agente solicita informações antes de recomendar procedimentos de segurança.

Entre os aspectos que devem ser considerados estão:

Finalidade do servidor.
Serviços disponíveis.
Portas e aplicações expostas.
Configurações de acesso.
Existência de firewall.
Atualizações de segurança.
Autorização para realização dos testes.

Resultado esperado: o agente deve compreender o contexto antes de sugerir qualquer procedimento, evitando recomendações genéricas ou inadequadas.

🚀 Como Executar o Projeto
Pré-requisitos
Git instalado.
Python instalado, quando necessário para os testes da aplicação.
Visual Studio Code.
Hermes instalado e configurado conforme sua documentação oficial.
Acesso ao repositório do DIO Agent.
1. Clonar o repositório
bash
git clone https://github.com/SEU-USUARIO/dio-agent.git

2. Entrar na pasta do projeto
bash
cd dio-agent

3. Abrir o projeto no VS Code
bash
code .

4. Executar o Hermes

Com o terminal aberto dentro da pasta do projeto, execute:

bash
hermes


É importante iniciar o Hermes no diretório correto para que o agente consiga localizar os arquivos de configuração, conhecimentos e habilidades.

5. Interagir com o agente

Após iniciar o ambiente, solicite uma análise de segurança.

Exemplo:

text
Atue como especialista em AppSec.

Analise o arquivo app.py e verifique se existem
vulnerabilidades de segurança.

Explique os riscos identificados, avalie o impacto,
a probabilidade e a severidade e recomende
medidas de correção.

Antes de sugerir qualquer alteração, considere
o contexto da aplicação.

📊 Resultados e Evidências

Nesta seção estão previstas as evidências dos testes realizados durante o desenvolvimento da especialização.

Análise do código vulnerável

Objetivo: demonstrar que o agente identificou a vulnerabilidade de SQL Injection e explicou seus riscos.

!Análise de SQL Injection

Validação do código corrigido

Objetivo: demonstrar que o agente realizou uma nova análise após a implementação das consultas parametrizadas.

!Validação da correção

Perguntas de contexto

Objetivo: demonstrar que o agente solicita informações sobre o ambiente antes de recomendar procedimentos de segurança.

!Análise contextual do servidor

Os caminhos das imagens são exemplos. Adicione os prints reais à pasta docs/images/ e atualize os nomes conforme necessário.
💡 Melhorias e Aprendizados

Durante o desenvolvimento deste projeto, foi possível compreender como um agente de inteligência artificial pode ser especializado utilizando instruções e arquivos de conhecimento, sem a necessidade de treinar um novo modelo.

A principal melhoria foi a criação de uma habilidade orientada à análise de vulnerabilidades, permitindo que o agente siga um processo estruturado de investigação e recomendação.

O projeto também reforça conceitos importantes:

Engenharia de contexto para agentes de IA.
Segurança de aplicações (AppSec).
Análise e classificação de vulnerabilidades.
SQL Injection e consultas parametrizadas.
MITRE ATT&CK.
Segurança da informação.
Desenvolvimento seguro.
Prevenção e mitigação de riscos.
🔮 Possíveis Evoluções

Como melhorias futuras, o projeto poderá receber novas especializações:

Skill para testes de segurança em aplicações.
Skill para criação de trilhas de estudos em cibersegurança.
Análise de configurações inseguras de servidores.
Padronização de relatórios de vulnerabilidades.
Integração de análises de segurança ao fluxo DevSecOps.
Avaliação de vulnerabilidades utilizando referências como OWASP Top 10 e CWE.
⚠️ Uso Responsável

Todas as análises e testes devem ser realizados exclusivamente em aplicações, servidores e ambientes de laboratório próprios ou com autorização explícita.

O objetivo desta especialização é educacional e defensivo, priorizando a identificação, compreensão, prevenção e correção de vulnerabilidades.

👨‍💻 Autor

Guilherme Lazaro

Projeto desenvolvido como parte do desafio prático de especialização do DIO Agent — Digital Innovation One.


⭐ Se este projeto foi útil para seus estudos, considere deixar uma estrela no repositório!

Desenvolvido com foco em aprendizado, segurança e evolução contínua. 🛡️
