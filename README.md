# Bancada — Reparo de Placas

Painel de controle para reparo de placas de ar-condicionado (convencional e inverter) em bancada.

## O que faz
- **Painel**: faturado/lucro do mês, placas na bancada, a receber, valor em estoque, alerta de estoque baixo.
- **Placas / Ordens**: OS numerada, cliente, placa/equipamento, defeito, serviço feito, data de entrada e de entrega, status (aguardando → reparando → pronta → entregue / sem conserto), componentes usados (baixa automática do estoque), valor cobrado, garantia, pago ou não, forma de pagamento, impressão da OS e botão de WhatsApp para avisar o cliente.
- **Componentes**: cadastro por gaveta, código/referência, quantidade, estoque mínimo com alerta, custo unitário (quanto pagou no componente), link do datasheet e observações.
- **Clientes**: instaladores parceiros e clientes finais, WhatsApp, quantas placas já trouxeram e total já pago.
- **Faturamento**: por mês — faturado, custo dos componentes, lucro, recebido — e lista do que está a receber.

## Privacidade (importante)
O código fica público no GitHub, mas **nenhum dado de cliente, valor ou estoque vai para o GitHub**.
Os dados ficam salvos só no navegador do aparelho onde o painel é aberto (`localStorage`).
Use o botão **Backup** para baixar um arquivo JSON com tudo e **Restaurar** para voltar os dados
em outro aparelho. Faça backup de vez em quando — se limpar o navegador, os dados somem.

## Como usar
Abrir o `index.html` no navegador (ou a página publicada no GitHub Pages). Funciona no celular e no PC, sem instalar nada.
