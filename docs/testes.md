# Testes Funcionais

## 1. Objetivo

Esta documentação registra os testes funcionais realizados no projeto **AI Customer Support Automation**, com o objetivo de avaliar o comportamento do assistente virtual ao receber diferentes solicitações de atendimento.

Os testes verificam a compreensão das mensagens, a qualidade das respostas, a capacidade de identificar informações insuficientes e o respeito às limitações do sistema.

## 2. Ambiente de testes

- **Ferramenta de automação:** n8n
- **Componente de IA:** AI Agent
- **Modelo de linguagem:** Google Gemini 3.1 Flash Lite
- **Interface de interação:** Chat do n8n
- **Tipo de teste:** Manual

## 3. Cenários testados

### Teste 01 — Atraso na entrega

**Mensagem enviada:**

"Olá! Fiz um pedido há cinco dias e ainda não recebi. Gostaria de saber o que aconteceu."

**Resultado observado:**

Após o ajuste das instruções o assistente demonstrou empatia, reconheceu que não possui acesso aos sistemas de pedidos ou rastreamento e orientou o usuário a consultar os canais oficiais de atendimento.

**Observação:**

Na primeira execução, o assistente sugeriu que poderia verificar o rastreamento da entrega. Como o projeto não possui integração, as instruções do AI Agent foram ajustadas para evtar esse tipo de afirmação.
**Status:** Aprovado após ajuste

### Teste 02 — Confirmação de pagamento

**Mensagem enviada:**

"Olá! Realizei o pagamento de uma compra ontem, mas ainda não recebi a confirmação. Poderiam me ajudar?"

**Resultado observado:**

Após o ajuste das instruções, o assistente explicou que não possui acesso aos sistemas internos de pagamento e orientou o usuário a procurar os canais oficiais de atendimento.

**Status:** Aprovado após ajuste.

### Teste 03 — Solicitação de reembolso

**Mensagem enviada:**

"Olá! Fiz uma compra há alguns dias, mas o produto não chegou e gostaria de solicitar o reembolso do valor pago. Como devo proceder?"

**Resultado observado:**

O assistente compreendeu a solicitação, demonstrou empatia, reconheceu suas limitações e orientou o usuário a procurar os canais oficiais, sem prometer realizar o reembolso.

**Status:** Aprovado.

### Teste 04 — Problema não especificado

**Mensagem enviada:**

"Olá! Estou com um problema com meu pedido e preciso de ajuda."

**Resultado observado:**

O assistente solicitou mais detalhes para compreender a situação, apresentou exemplos de possíveis problemas e explicou suas limitações de acesso aos sistemas internos.

**Status:** Aprovado.

### Teste 05 — Produto danificado e solicitação de troca

**Mensagem enviada:**

"Olá! Recebi meu produto, mas ele veio danificado. Gostaria de saber como faço para solicitar a troca."

**Resultado observado:**

O assistente demonstrou empatia, explicou que não consegue iniciar diretamente o processo de troca e orientou o usuário sobre como procurar os canais oficiais e reunir as informações necessárias.

**Status:** Aprovado.

## 4. Ajustes realizados durante os testes

Durante a validação do fluxo, foram identificadas oportunidades de melhoria no comportamento do assistente.

Os seguintes ajustes foram realizados:

- Desativação da exigência de formato de saída estruturado no AI Agent.
- Remoção do Structured Output Parser para simplificar o fluxo.
- Reforço das instruções do sistema para impedir promessas de consultas a pedidos, pagamentos e sistemas externos.
- Orientação para direcionar os usuários aos canais oficiais quando a solicitação exigir acesso a sistemas internos.

## 5. Considerações finais

## 5. Considerações finais

Os testes demonstraram que o assistente consegue interpretar diferentes solicitações de atendimento, elaborar respostas contextualizadas e orientar os usuários respeitando as limitações do sistema.

Durante a validação, foram identificados comportamentos que exigiram ajustes nas instruções do AI Agent, principalmente para evitar afirmações sobre consultas a sistemas externos.

Após os ajustes, os cinco cenários foram testados e aprovados, demonstrando maior transparência e coerência nas respostas geradas.

**Status geral:** Aprovado após ajustes.