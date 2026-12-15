# AI Customer Support Automation

Projeto de automação inteligente de atendimento ao cliente utilizando n8n e Google Gemini API.

A solução recebe mensagens por meio do chat do n8n, processa as solicitações com inteligência artificial e gera respostas automatizadas, simulando um atendimento ao cliente.

## Objetivo

Desenvolver uma automação que utilize inteligência artificial generativa para interpretar solicitações, elaborar respostas contextualizadas e orientar usuários de forma clara e objetiva.

## Tecnologias

- **n8n:** automação e orquestração do workflow.
- **Google Gemini API:** processamento de mensagens e geração de respostas com IA.
- **Docker:** configuração e execução do ambiente local.
- **Git e GitHub:** versionamento e documentação do projeto.

## Funcionalidades implementadas

- [x] Recebimento de mensagens por meio do Chat Trigger do n8n.
- [x] Processamento de mensagens utilizando AI Agent.
- [x] Integração com Google Gemini API.
- [x] Geração de respostas automatizadas.
- [x] Instruções para orientar o comportamento do assistente.
- [x] Tratamento de solicitações sem informações suficientes.
- [x] Orientação ao usuário respeitando as limitações de acesso a sistemas externos.

## Testes

Foram realizados testes manuais com diferentes cenários de atendimento:

- Atraso na entrega.
- Confirmação de pagamento.
- Solicitação de reembolso.
- Problema não especificado.
- Produto danificado e solicitação de troca.

Os testes permitiram identificar e ajustar comportamentos do assistente, especialmente em relação à transparência sobre suas limitações.

Consulte os resultados e detalhes em [Testes Funcionais](docs/testes.md).

## Como importar o workflow

1. Baixe o clone do repositório.
2. Abra o n8n.
3. Importe o arquivo workflows/ai-customer-support.json
4. Configure uma credencial própria do Google Gemini API no nó correspondente.
5. Abra o chat do workflow e realize um teste.

## Documentação

- [Arquitetura do projeto](docs/arquitetura.md)
- [Testes funcionais](docs/testes.md)

## Próximas evoluções

- [ ] Aprimorar a formatação e a objetividade das respostas.
- [ ] Avaliar a integração com sistemas externos por meio de Webhooks.
- [ ] Avaliar o armazenamento do histórico de conversas.

## Status do projeto

Em desenvolvimento.

## Objetivo de aprendizado

Explorar automação de processos, integração de APIs, construção de workflows e aplicação de inteligência artificial generativa em soluções práticas.
