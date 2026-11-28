# Arquitetura do Projeto

## 1. Visão geral

O AI Customer Support Automation é um projeto de automação inteligente de atendimento que utiliza n8n e inteligência artificial generativa para processar mensagens e gerar respostas automatizadas.

## 2. Componentes da arquitetura

### n8n

Responsável por orquestrar o fluxo de automação, receber mensagens, organizar os dados e conectar os diferentes serviços.

### Google Gemini API

Responsável pelo processamento das mensagens utilizando inteligência artificial generativa e pela elaboração das respostas.

### Docker

Utilizado para configurar e executar o ambiente de desenvolvimento do n8n.

## 3. Fluxo de funcionamento planejado

1. O sistema recebe a mensagem por meio de um Webhook.
2. O n8n recebe e organiza as informações.
3. A mensagem é encaminhada para a API do Google Gemini.
4. A inteligência artificial processa o conteúdo e gera uma resposta.
5. O n8n recebe a resposta e realiza o retorno ao usuário.

## 4. Segurança 

- Armazenamento de credenciais por meio de mecanismos seguros.
- Não disponibilizar chaves de API no repositório.
- Utilização de variáveis de ambiente quando aplicável.

## 5. Evoluções futuras

- Armazenamento do histórico de conversas.
- Integração com banco de dados.
- Encaminhamento para atendimento humano.

## 6. Status

Arquitetura inicial em planejamento. Os componentes e fluxos poderão ser atualizados conforme a implementação do projeto.