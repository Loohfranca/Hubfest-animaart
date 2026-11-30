# Controle de Festas — Anima Art Animação

App para controlar as festas da Anima Art: quanto entra, quanto sai e quanto sobra.

- **Painel:** sobra do ano, média por mês, gráfico mês a mês, próximas festas e avisos de cobrança.
- **Festas:** cadastro com pacotes da tabela 2026, gastos da festa e cálculo automático da sobra.
- **Calendário, Gastos, Métricas e Ideias** de posts e ofertas.

Site estático (HTML/JS) publicado no Vercel. Dados e login no Supabase (`js/config.js`).
Tabelas `festas` e `compras`, cada linha ligada ao usuário (RLS).

O código do HubFest antigo está guardado no branch `hubfest-antigo`.
