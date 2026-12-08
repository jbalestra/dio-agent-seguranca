# DIO Agent — mentor de segurança

Este projeto especializa o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) para apoiar estudantes no aprendizado de segurança da informação. O agente ensina a analisar vulnerabilidades e planejar verificações defensivas, perguntando sobre contexto, escopo e autorização antes de sugerir ações.

A especialização é feita com arquivos Markdown: não há treinamento de modelo. As orientações priorizam aprendizagem, avaliação contextual de impacto, probabilidade e severidade, correção e validação segura.

## O que foi acrescentado

- `skills/vulnerability-analysis/`: skill para entender vulnerabilidades, avaliar riscos e recomendar correções.
- `skills/security-testing/`: melhoria deste projeto; skill para planejar testes defensivos e autorizados, com foco em verificações de baixo risco.
- `agent/knowledge/security-basics.md`: fundamentos de vulnerabilidade, ameaça, risco, tríade CID e boas práticas.
- `agent/persona.md`: postura didática, defensiva e cuidadosa com autorização.
- `AGENTS.md`: inclui a base de conhecimento e as duas skills na tabela de uso do agente.
- `agent/app.py`: exemplo didático de login que usa consulta parametrizada com SQLite.

## Como executar com Hermes

1. Instale o Hermes seguindo a [documentação oficial](https://hermes-agent.nousresearch.com/docs).
2. Clone este repositório e abra a pasta raiz do projeto no VS Code.
3. Abra um terminal **na pasta raiz**, onde está o `AGENTS.md`, e inicie o Hermes:

   ```bash
   hermes
   ```

4. Peça uma análise defensiva de um código ou cenário próprio. Para uma conversa sobre testes, informe o ambiente, o objetivo e os limites; o agente deve esclarecer contexto e autorização antes de propor verificações.

O Hermes pode ter opções de inicialização diferentes conforme a instalação. Se o comando acima não iniciar a conversa, consulte a documentação oficial para a configuração da sua versão.

## Exemplo de análise de código

O arquivo `agent/app.py` ilustra uma consulta parametrizada: os valores fornecidos pelo usuário são enviados separadamente do comando SQL. Isso ajuda a evitar que a entrada seja interpretada como parte da instrução SQL.

Para praticar, use apenas código e bancos de dados locais de laboratório. Compare a construção insegura de consultas com a parametrizada e peça ao agente para explicar a causa, o impacto e como validar a correção. Este repositório não inclui prints ou resultados de uma sessão de teste; eles podem ser adicionados depois de você executar sua própria análise.

## Como o agente conduz a conversa

Antes de sugerir verificações, o agente deve entender:

- qual sistema ou aplicação está em análise;
- se o ambiente é próprio, de laboratório ou explicitamente autorizado;
- qual é o objetivo e quais são os limites do teste;
- se pode haver impacto sobre disponibilidade ou dados.

Quando houver informação suficiente, a análise organiza o achado em vulnerabilidade, impacto, probabilidade, severidade, correção e validação. Uma checagem sem achados não é apresentada como prova de que um sistema está seguro.

## Skills

| Skill | Para que serve |
|-------|----------------|
| [Plano de estudos](skills/study-plan/SKILL.md) | Organiza o que estudar, em que ordem e em quanto tempo |
| [Destravar desafio](skills/unblock-challenge/SKILL.md) | Ajuda a avançar em um desafio sem entregar a solução pronta |
| [Explicar conceito](skills/explain-concept/SKILL.md) | Explica conceitos de forma didática |
| [Pesquisa na web](skills/web-search/SKILL.md) | Fundamenta respostas com informações atuais e fontes |
| [Análise de vulnerabilidades](skills/vulnerability-analysis/SKILL.md) | Avalia falhas, riscos e correções defensivas |
| [Testes de segurança](skills/security-testing/SKILL.md) | Planeja verificações defensivas e autorizadas |

## Estrutura relevante

```text
AGENTS.md
README.md
agent/
  app.py
  persona.md
  knowledge/
    security-basics.md
skills/
  vulnerability-analysis/
    README.md
    SKILL.md
  security-testing/
    README.md
    SKILL.md
```

Consulte `skills/README.md` para conhecer as skills do projeto e `agent/knowledge/security-basics.md` para os conceitos de segurança usados pelo agente.
