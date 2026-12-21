# dio-agente-seguranca

## Evolução do Projeto: Especialização em Análise Defensiva de Vulnerabilidades

### Especialização e por quê
Evoluí o DIO Agent para atuar como mentor em **análise defensiva de vulnerabilidades**. Em vez de responder direto com comandos ou soluções prontas, o agente entende o contexto primeiro, respeita limites éticos e avalia cada falha com base na **Tríade CID** e em critérios objetivos de risco.

### Arquivos criados e alterados
- **Criado:** `skills/vulnerability-analysis/SKILL.md` — roteiro defensivo da skill (com `name` e `description`).
- **Criado:** `skills/vulnerability-analysis/README.md` — explicação da skill para pessoas.
- **Criado:** `agent/knowledge/security-basics.md` — base de conhecimento com vulnerabilidade, ameaça, risco, Tríade CID, matriz de severidade e boas práticas defensivas.
- **Alterado:** `agent/persona.md` — inclusão do olhar defensivo de segurança na persona do agente.
- **Alterado:** `AGENTS.md` — registro da skill na tabela e referência à base de conhecimento.

### Melhoria escolhida
**Padronização da saída de análise de risco:** defini uma matriz **Probabilidade × Impacto → Severidade** (`Baixa`, `Média`, `Alta` e `Crítica`) em `agent/knowledge/security-basics.md` e um **bloco obrigatório** no `SKILL.md` (incluindo o pilar afetado da **Tríade CID** e marcação *Confirmada* ou *Preliminar*), permitindo comparar diferentes casos com o mesmo critério.

> **Aprendizado prático durante o teste:** inicialmente, o agente não imprimiu o bloco padronizado em hipóteses parciais. Ao vincular explicitamente `agent/knowledge/security-basics.md` e tornar o bloco obrigatório no `SKILL.md`, a resposta passou a sair exatamente no formato definido.

### Como rodar no harness (Hermes)
1. Instale o Hermes pela documentação indicada no repositório base.
2. Abra o terminal **diretamente na pasta raiz do projeto** (a pasta onde está o arquivo `AGENTS.md`).
3. Execute:
   ```bash
   hermes
   ```
4. Envie um cenário de laboratório (ex.: código `app.py` com SQL Injection ou servidor Ubuntu de estudo) e confira se o agente pergunta o contexto e segue a análise padronizada.

### Evidências (prints)

**Antes (resposta genérica, fora da pasta do projeto):**
![Resposta genérica sem seguir a skill](prints/analise-generico.png)

**Depois — análise padronizada com Tríade CID, Probabilidade, Impacto e Severidade:**
![Análise padronizada do cenário](prints/analise-padronizada.png)
