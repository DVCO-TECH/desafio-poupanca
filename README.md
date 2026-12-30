# Desafio da Poupança 2027 — Carteira Digital (317 Quadradinhos)

Aplicativo web responsivo (**mobile-first**) com experiência de carteira digital para acompanhar o **Desafio da Poupança 2027**, baseado na tabela flexível de depósitos sem ordem fixa, com **acesso progressivo (guest-first)**, lembretes diários e persistência local.

## Regras do Desafio

- **Total de espaços:** 317 quadradinhos (grade adaptável ao celular e ao desktop).
- **Progressão:** começa em **R$ 0,10** e soma **+R$ 0,20** a cada espaço até **R$ 63,30**.
- **Meta acumulada:** **R$ 10.048,90**.
- **Execução flexível:** não exige ordem cronológica. Em dias de orçamento apertado, marque os menores valores; quando entrar renda extra, elimine os maiores.

## Identidade Visual (Regra 60-30-10)

- **60% — Névoa Carteira:** fundos e superfícies neutras (`#F2F5F7` / `#FFFFFF`).
- **30% — Verde Petróleo:** cabeçalho de saldo, barras de progresso e itens concluídos (`#0F4C5C` / `#115E63`).
- **10% — Coral Recebimento:** destaques, CTAs, sugestões rápidas e alertas (`#FF6B4A`).

## Principais Funcionalidades

- **Acesso progressivo (guest-first):** abre direto na carteira, sem tela de login ou senha bloqueante.
- **Card de saldo:** total acumulado, valor restante para R$ 10.048,90, percentual concluído e contagem `X / 317`.
- **Filtros e sugestões:** visualização por *Todos*, *Pendentes*, *Pagos*, *Menores valores* e *Maiores valores*, além de atalhos para o dia.
- **Extrato:** histórico de depósitos realizados com data e valor.
- **Lembretes diários:** configuração de horário, permissão via *Web Notifications API*, banner interno diário e botão de teste.
- **Backup e evolução:** persistência automática em `localStorage`, exportar/importar **JSON**, reset com confirmação e base desacoplada para futura sincronização na nuvem.

## Como Rodar

Se o projeto estiver em um único arquivo `index.html` (com Tailwind CSS via CDN e JavaScript puro):

1. Clone o repositório:
   ```bash
   git clone <url-do-repositorio>
