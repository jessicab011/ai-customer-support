# Arquitetura do Projeto

## 1. Visão geral

O AI Customer Support Automation é um projeto de automação inteligente de atendimento que utiliza n8n e inteligência artificial generativa para processar mensagens e gerar respostas automatizadas.

O objetivo é demonstrar a integração entre ferramentas de automação e serviços de IA por meio de um fluxo simples e funcional.

## 2. Componentes da arquitetura

### n8n

Responsável por orquestrar o fluxo de automação, receber mensagens, organizar os dados e conectar os diferentes serviços.

### Google Gemini API

Responsável pelo processamento das mensagens utilizando inteligência artificial generativa e pela elaboração das respostas.

### Docker

Utilizado para configurar e executar o ambiente de desenvolvimento do n8n.

### AI Agent

Componente do n8n responsável por receber o conteúdo da mensagem, utilizar o modelo Gemini e gerar uma resposta de acordo com as instruções definidas.

## 3. Fluxo de funcionamento implementado

1. O usuário envia uma mensagem por meio do chat do n8n.
2. O Chat Trigger identifica o recebimento da mensagem e inicia o fluxo.
3. O AI Agent recebe o conteúdo da solicitação.
4. A mensagem é processada pelo Google Gemini por meio da API.
5. O modelo gera uma resposta de acordo com o contexto e as instruções configuradas.
6. O n8n retorna a resposta ao usuário pelo chat.

## 4. Segurança 

- Credenciais da Google Gemini API configuradas no gerenciador de credenciais do n8n.
- Não disponibilizar chaves de API ou tokens no repositório.
- Workflow exportado sem o bloco de credenciais.
- Revisão dos arquivos antes de disponibilizá-los publicamente.

## 5. Evoluções futuras

- Armazenamento do histórico de conversas.
- Integração com banco de dados.
- Encaminhamento para atendimento humano.

## 6. Status

Arquitetura implementada e validada por meio de testes manuais de atendimento.