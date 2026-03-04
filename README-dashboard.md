# Leads Dashboard

Dashboard de atendimento WhatsApp.

## Configuração

Antes de fazer o deploy, atualiza a URL da API nos arquivos HTML:

- `dashboard-leads.html` → linha com `const API = 'http://localhost:3001'`
- `relatorio-ia.html` → linha com `const API = 'http://localhost:3001'`

Troca `http://localhost:3001` pela URL da sua API no EasyPanel.

## Deploy no EasyPanel

1. Conecta o repositório GitHub
2. Seleciona **Dockerfile** como método de build
3. Implanta
