# Diagrama

![image](https://github.com/Gianmbraga/SistemasDistribuidos/assets/125613344/dcd47a8d-e5da-40c9-aa6e-6f8b25007956)

# Especificações dos Casos e Uso
## Realizar compra - UC_01

**Objetivo:** O usuário deseja comprar um produto online.

**Ator Principal:** Usuário

**Pré-condições:**
- O Usuário tem que estar conectado com o sistema
- O Usuário tem que possuir um identificador único.
- O carrinho tem que ter pelo menos um item.

**Pós-condições:**
- Mostra mensagem para o Usuário: "Carrinho criado! Enviando pedido para o servidor..."
- Usuário é desconectado do sistema.

**Fluxo Principal:**
1. O Usuário seleciona a opção "Comprar" no sistema.
2. O sistema envia a lista de proutos.
3. Usuário escolhe o produto.
4. Usuário escolhe uma quantidade do produto selecionado.
5. Usuário confirma a ação.
6. Sistema envia mensagem "Item adicionado com sucesso!"
7. Sistema adiciona produto no carrinho.
8. Sistema pergunta se Usuário quer adicionar mais item.
9. Usuário nega para adicionar mais item
10. Sistema envia os produtos do carrinho para o sistema.
11. Sistema processa o processa o pedido do Usuário.
12. Sistema retorna para o usuário se a compra foi efetuada com sucesso ou não.

**Fluxo Secundário:**
- 8.1. Usuário aceita adicionar mais items
- 8.2. Volta para o fluxo principal etapa 2.

***

## Visualizar extrato de venda - UC_02

**Objetivo:** O usuário deseja visualizar o extrato de compras.

**Ator Principal:** Usuário

**Pré-condições:**
- O Usuário tem que estar conectado com o sistema.

**Pós-condições:**
- Sistema mostra o extrato para o Usuário.
- Usuário é desconectado do sistema.

**Fluxo Principal:**
1. O Usuário seleciona a opção "Extrato" no sistema.
2. Sistema retorna extrato.