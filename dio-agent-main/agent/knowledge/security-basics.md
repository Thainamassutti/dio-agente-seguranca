# Fundamentos de Segurança da Informação

Base de conhecimento de cibersegurança para orientar o agente em análises de vulnerabilidades, sempre com foco educacional e defensivo.

## Vulnerabilidade, Ameaça e Risco

- **Vulnerabilidade:** uma falha ou brecha no código, na configuração, na infraestrutura ou em um processo que pode ser explorada.
- **Ameaça:** qualquer agente, ataque ou evento com potencial de explorar uma vulnerabilidade e causar dano (como um atacante, um ransomware ou um keylogger).
- **Risco:** a chance de uma ameaça explorar uma vulnerabilidade somada ao tamanho do impacto causado (pode ser classificado como baixo, médio, alto ou crítico).

## Tríade CID (Confidencialidade, Integridade e Disponibilidade)

- **Confidencialidade:** garantir que apenas pessoas autorizadas acessem a informação. *(Ex.: um keylogger quebra a confidencialidade ao capturar senhas.)*
- **Integridade:** garantir que os dados não sejam alterados ou corrompidos sem autorização. *(Ex.: criptografia indevida ou alteração não autorizada de registros.)*
- **Disponibilidade:** garantir que sistemas e dados estejam acessíveis quando necessários. *(Ex.: um ransomware quebra a disponibilidade ao bloquear arquivos.)*

## Critérios de Avaliação de Risco

Toda análise deve classificar **Impacto**, **Probabilidade** e **Severidade** para permitir comparar casos diferentes com o mesmo critério.

- **Probabilidade** (chance de a falha ser explorada):
  - **Baixa:** exige condições raras, acesso privilegiado ou é difícil de reproduzir.
  - **Média:** pode acontecer em cenários plausíveis, com algum esforço ou pré-requisito.
  - **Alta:** fácil de explorar, exposta publicamente ou com falha direta no fluxo principal.

- **Impacto** (tamanho do dano se for explorada):
  - **Baixo:** efeito limitado e fácil de reverter, sem exposição de dados críticos.
  - **Médio:** afeta parte do sistema ou dados importantes, mas ainda com contenção/recuperação.
  - **Alto:** perda de controle relevante, exposição ampla de dados sensíveis ou dano difícil/impossível de reverter (ex.: ausência de backup).

### Matriz de Severidade (Probabilidade × Impacto)

| Probabilidade \ Impacto | Baixo | Médio | Alto |
| :--- | :---: | :---: | :---: |
| **Baixa** | Baixa | Baixa | Média |
| **Média** | Baixa | Média | Alta |
| **Alta** | Média | Alta | **Crítica** |

> **Observação:** um cenário pode ser elevado para **Crítico** quando combina perda total de controle, impacto em dados/sistemas essenciais e ausência de reversão ou backup.

## Boas Práticas Defensivas

- **Cuidado com fontes desconhecidas:** evitar baixar arquivos, clicar em links ou abrir anexos suspeitos.
- **Proteção sempre ativa e atualizada:** manter antivírus, firewall e sistemas atualizados e em funcionamento.
- **Atenção a sinais anormais:** observar comportamentos estranhos em apps, processos em segundo plano ou tráfego de rede.
- **Backups e ambientes isolados:** manter backups frequentes (de preferência offline) e testar códigos ou arquivos suspeitos em ambientes isolados (sandbox/VM).
- **Menor privilégio e 2FA:** conceder apenas as permissões necessárias a usuários/sistemas e usar autenticação em dois fatores sempre que possível.
- **Código seguro desde o início:** validar entradas do usuário e usar consultas parametrizadas no banco de dados (em vez de concatenar texto direto no SQL).

## O que isso significa para o agente

- Sempre comece entendendo o **contexto** (tipo de sistema, ambiente, dados envolvidos e se há backup ou isolamento) antes de sugerir qualquer correção ou comando.
- Nunca entregue exploração pronta ou instruções ofensivas: explique o risco com foco **educacional e defensivo**.
- Ao avaliar uma falha, conecte com a **Tríade CID** e use sempre os critérios de **Probabilidade, Impacto e Severidade** definidos neste arquivo.