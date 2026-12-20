# dio-agenteee

Objetivo do projeto


O objetivo do projeto foi desenvolver uma especialização para o DIO Agent, transformando-o em um agente com capacidade de atuar como especialista em segurança de aplicações (AppSec).

A proposta foi fazer com que o agente não apenas identificasse vulnerabilidades, mas também analisasse o contexto, avaliasse os riscos envolvidos, considerasse a probabilidade e a severidade dos problemas encontrados e apresentasse recomendações de correção.


Preparação do ambiente


Inicialmente, foi realizada a preparação do ambiente de desenvolvimento, seguindo as orientações do repositório do DIO Agent.

Foram realizadas as seguintes etapas:
- Instalação e configuração do Hermes.
- Download do repositório DIO Agent.
- Organização dos diretórios necessários para a implementação da nova especialização.
- Análise da estrutura existente do agente, incluindo arquivos de configuração, persona e skills.
3. Criação de uma aplicação vulnerável
Para testar a capacidade de análise do agente, foi desenvolvida uma aplicação em Python (app.py) contendo um sistema simples de autenticação.

Inicialmente, o código utilizava concatenação de strings para construir consultas SQL com os dados fornecidos pelo usuário.

Essa implementação foi utilizada como cenário de teste para verificar se o agente conseguiria identificar uma vulnerabilidade de SQL Injection.

VULNERABILIDADE IDENTIFICADA
SQL Injection — CWE-89
O agente foi solicitado a realizar uma análise de segurança, identificando:
- O ponto vulnerável da aplicação.
- Os riscos associados à falha.
- As possíveis consequências para a segurança dos dados.
- A classificação da técnica utilizando referências do MITRE ATT&CK.
- As recomendações para correção do problema.
4. Correção e validação
Após a identificação da vulnerabilidade, foi realizada a correção do código utilizando consultas SQL parametrizadas (Prepared Statements).

Essa abordagem impede que os dados fornecidos pelo usuário sejam interpretados diretamente como parte da estrutura da consulta SQL.

Em seguida, foi solicitada uma nova análise ao agente, com o objetivo de verificar se a vulnerabilidade havia sido mitigada.
Correção aplicada
Resultado esperado da validação: a aplicação deixou de utilizar concatenação de entradas na consulta SQL, reduzindo o risco de SQL Injection.
5. Desenvolvimento da nova Skill
Com os testes iniciais, foi desenvolvida uma nova especialização chamada vulnerability-analysis.

A skill foi organizada dentro do diretório skills/, contendo dois arquivos principais:

SKILL.md

Responsável por definir o comportamento do agente durante uma análise de vulnerabilidades, estabelecendo um roteiro com etapas como:
- Compreensão do ambiente analisado.
- Identificação das vulnerabilidades.
- Avaliação de impacto, probabilidade e severidade.
- Classificação dos riscos.
- Recomendações de mitigação.
- Validação das correções.


Base de conhecimento


Também foi criado o arquivo security-basics.md, dentro de agent/knowledge/.

Esse documento reúne conceitos fundamentais de segurança da informação utilizados pelo agente durante suas análises:
- Vulnerabilidade: fraqueza que pode ser explorada.
- Ameaça: situação ou agente capaz de causar danos.
- Risco: combinação entre probabilidade e impacto de um evento.
- Confidencialidade: proteção contra acesso não autorizado.
- Integridade: garantia de que os dados não sejam alterados indevidamente.
- Disponibilidade: garantia de acesso aos sistemas e informações quando necessário.
Também foram incluídas boas práticas de segurança, como controle de acesso, atualização de sistemas, validação de entradas e princípio do menor privilégio.
7. Integração com a persona do agente
Para integrar a nova especialização ao comportamento geral do DIO Agent, foram realizadas alterações em dois arquivos:
- agent/persona.md: inclusão de orientações para que o agente assuma uma postura de especialista em segurança de aplicações quando necessário.
- AGENTS.md: inclusão da nova skill na tabela de especializações, permitindo que o agente identifique quando deve utilizá-la.
A intenção foi fazer com que a análise de segurança se tornasse parte do comportamento orientado do agente, e não apenas uma resposta isolada.


Testes de comportamento


Após a implementação, foi considerado um cenário de laboratório envolvendo um servidor Ubuntu exposto à internet.

O agente foi solicitado a analisar a situação como especialista em segurança, considerando aspectos como exposição dos serviços, possíveis ameaças e riscos envolvidos.

O comportamento esperado era que o agente solicitasse informações adicionais sobre o ambiente antes de recomendar comandos ou alterações.

Essa etapa é importante porque uma recomendação de segurança sem conhecer o contexto pode causar indisponibilidade ou até introduzir novos problemas.
9. Resultados e aprendizados
O desenvolvimento dessa especialização demonstra como agentes de inteligência artificial podem ser adaptados para executar tarefas mais específicas dentro da cibersegurança.

Os principais resultados pretendidos com o projeto foram:
1. Estruturar uma skill dedicada à análise de vulnerabilidades.
2. Criar uma base de conhecimento com conceitos fundamentais de segurança.
3. Integrar a especialização à persona e à estrutura de skills do agente.
4. Utilizar SQL Injection como cenário prático de identificação e correção de vulnerabilidades.
5. Estabelecer um fluxo de análise baseado em contexto, impacto, probabilidade e severidade.
Conclusão

O projeto permitiu explorar um conceito importante na construção de agentes especializados: em segurança cibernética, identificar uma vulnerabilidade não é suficiente. É necessário compreender o ambiente, avaliar os riscos e propor medidas de correção adequadas.
