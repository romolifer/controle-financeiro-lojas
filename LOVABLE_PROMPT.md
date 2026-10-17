# Prompt para o Lovable — Controle Financeiro das Lojas

Crie um aplicativo web responsivo, moderno e simples de usar para substituir a planilha de controle financeiro de 2026.

## Contexto

O negócio possui inicialmente 3 lojas:
- Brasília
- Em Cruz
- Itararé

Os nomes das lojas devem ser configuráveis futuramente pelo administrador.

A aplicação será usada principalmente para registrar o movimento diário de cada loja e acompanhar o resultado consolidado.

## Stack desejada

- React + TypeScript
- Tailwind CSS
- Componentes modernos e responsivos
- Supabase para banco de dados e autenticação quando a integração for configurada
- Gráficos no dashboard

## Módulos da primeira versão

### 1. Dashboard
Mostrar cards para:
- vendas do dia;
- vendas do mês;
- total de saídas;
- saldo líquido;
- total em dinheiro;
- total no crédito;
- total no débito;
- total em Pix;
- taxas das maquininhas;
- vendas líquidas após taxas.

Adicionar filtro por período e por loja.

Mostrar também um comparativo entre Brasília, Em Cruz e Itararé.

### 2. Lançamento diário
Criar formulário simples para registrar uma movimentação por loja e data.

Campos de entrada:
- Data
- Loja
- Dinheiro (R$)
- Crédito (R$)
- Débito (R$)
- Pix (R$)
- Refeição funcionários (R$)
- Sangria / outras saídas (R$)
- Taxa motoboy (R$)
- Observações
- Sangria em dinheiro (R$)
- Dinheiro contado no caixa (R$)
- Taxa de crédito (%)
- Taxa de débito (%)

**Não criar campo de fundo inicial, fundo de caixa ou troco. Essa informação não será controlada pelo aplicativo.**

Calcular automaticamente:
- Total de vendas = dinheiro + crédito + débito + Pix
- Total de saídas = refeição funcionários + sangria/outras saídas + taxa motoboy
- Saldo do dia = total de vendas - total de saídas
- Dinheiro esperado no caixa = vendas em dinheiro - sangria em dinheiro
- Diferença de caixa = dinheiro contado - dinheiro esperado
- Taxa de crédito em R$ = crédito × percentual de crédito
- Crédito líquido = crédito - taxa de crédito em R$
- Taxa de débito em R$ = débito × percentual de débito
- Débito líquido = débito - taxa de débito em R$
- Total taxas maquininhas = taxa de crédito + taxa de débito
- Vendas líquidas após taxas = total de vendas - total de taxas maquininhas

Importante: despesas pagas por Pix ou cartão não devem reduzir o dinheiro físico contado no caixa. A sangria em dinheiro deve ser registrada separadamente.

### 3. Fechamento de caixa
Criar uma tela específica para fechamento por loja e data.

Campos:
- Data
- Loja
- Vendas em dinheiro
- Sangria em dinheiro
- Dinheiro esperado
- Dinheiro contado
- Diferença
- Responsável
- Observações

**Não incluir fundo inicial, fundo de caixa ou troco.**

Mostrar visualmente:
- Caixa conferido quando diferença = 0
- Falta quando diferença < 0
- Sobra quando diferença > 0

### 4. Histórico
Criar tabela com os lançamentos e filtros por:
- período;
- loja;
- forma de pagamento.

Permitir visualizar, editar e excluir lançamentos, respeitando as permissões do usuário.

### 5. Relatórios
Criar relatórios:
- diário;
- mensal;
- por loja;
- por forma de pagamento;
- entradas x saídas;
- taxas de maquininhas;
- fechamento de caixa.

Permitir exportação para CSV futuramente.

### 6. Configurações
Criar área para administrador configurar:
- lojas;
- usuários;
- taxas padrão de crédito e débito;
- permissões.

## Usuários e permissões

Criar dois perfis:

### Administrador
Pode:
- visualizar todas as lojas;
- cadastrar/editar lojas;
- cadastrar usuários;
- editar e excluir lançamentos;
- visualizar todos os relatórios;
- fazer lançamentos e fechamentos.

### Funcionário
Pode:
- acessar somente a loja vinculada a ele;
- lançar o movimento da sua loja;
- fazer o fechamento da sua loja;
- visualizar os próprios lançamentos conforme permitido.

## Banco de dados

Quando o Supabase estiver conectado, criar estrutura normalizada com tabelas equivalentes a:

- stores
- profiles/users
- daily_entries
- cash_closings

Usar UUIDs, timestamps e relacionamento entre usuário e loja.

Implementar RLS para impedir que um funcionário visualize ou altere dados de outra loja.

## Interface

Criar uma interface profissional, limpa e muito fácil de usar.

Menu lateral no desktop e menu adaptado para celular.

Dashboard com cards, tabelas e gráficos.

Usar moeda brasileira BRL e datas no padrão brasileiro.

Não criar campos desnecessários.

Priorizar rapidez no lançamento diário.

Não exibir nem solicitar fundo de caixa, fundo inicial ou troco em nenhuma tela.

## Regra importante

Não inventar valores de taxas. As taxas de crédito e débito devem ser configuráveis e, inicialmente, podem começar vazias/zero até o administrador informar as porcentagens reais.

## Ordem de implementação

1. Criar layout e navegação.
2. Criar dashboard com dados mockados para testar a interface.
3. Criar tela de lançamento diário.
4. Criar fechamento de caixa.
5. Criar histórico e filtros.
6. Criar relatórios.
7. Conectar Supabase.
8. Criar autenticação e permissões.
9. Criar tabelas e RLS.
10. Testar todos os cálculos e fluxos.

Não apagar funcionalidades existentes sem necessidade. Faça alterações incrementais e mantenha o projeto funcionando após cada etapa.
