# Velix API — CapRover 3rd-Party App Repo

One-click install para [Velix API](https://github.com/paulolinder/velix-api) no [CapRover](https://caprover.com).

## Como usar

No painel do CapRover:

1. Vá em **Apps → One-Click Apps/Databases**
2. Role até o final e clique em **3rd party repositories**
3. Cole a URL:

   ```
   https://raw.githubusercontent.com/paulolinder/caprover-velix/main/public/v4
   ```

4. Clique em **Connect New Repository**
5. Agora o **Velix API** aparece na lista de apps disponíveis
6. Selecione, configure nome + senhas (geradas automaticamente) e faça deploy

## O que é o Velix API

API de WhatsApp self-hosted construída em Go. Múltiplas instâncias, webhooks em tempo real, integração n8n e Chatwoot.

Docs: https://github.com/paulolinder/velix-api

## Estrutura

```
public/v4/
├── list                 → manifesto dos apps
├── apps/velix-api.yml   → definição do template
└── logos/velix-api.png  → ícone
```

## Licença

MIT
