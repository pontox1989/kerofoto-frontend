# KEROFOTO Frontend React Completo

Projeto base em React + Vite para o painel administrativo e checkout premium da KEROFOTO.

## O que está incluído

- Layout base premium KEROFOTO
- Sidebar administrativa
- Dashboard Master
- Pedidos Profissional
- Financeiro Monstro
- Comissões & Repasses
- Eventos
- Clientes CRM
- Fotógrafos Parceiros
- Relatórios Inteligentes
- Automação WhatsApp + Funil
- Integrações
- Configurações Gerais
- Checkout Premium
- Responsivo para desktop e mobile
- Componentes reutilizáveis
- Dados mockados prontos para integração com API

## Como rodar

```bash
npm install
npm run dev
```

Abra:

```bash
http://localhost:5173
```

## Próximo passo para o programador

Substituir os dados mockados por chamadas reais na API:

- GET /dashboard/summary
- GET /orders
- GET /events
- GET /customers
- GET /commissions
- POST /checkout/orders
- POST /payments/pix
- GET /downloads/order/:orderId

## API base recomendada

Use o arquivo OpenAPI já gerado:

- kerofoto_openapi_2026.yaml
- kerofoto_openapi_2026.json
