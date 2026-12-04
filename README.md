# Pipoca & Nuvem — Sistema de Gestão para Doceria

Aplicação web desenvolvida para gerenciar o dia a dia de uma doceria com operação móvel e fixa, tendo a pipoca gourmet recheada como produto principal, além de algodão doce, bebidas, kits e itens sazonais.

Membros: 
- Eduardo Sá
- Isaías da Silva
- Pablo Felipe
- Vitor Amâncio

🔗 **Acesse o sistema online:** [https://pablosantostl.github.io/pipocaenuvem/](https://pablosantostl.github.io/pipocaenuvem/)

CLIQUE EM ENTRAR COMO DONO PARA ACESSAR O PAINEL. 

<img width="185" height="78" alt="image" src="https://github.com/user-attachments/assets/bf95eef3-35fa-4dbd-b063-f0777d04a517" />


---
Painel de Login
![Painel de Login](login.png)

Painel Geral (Dashboard)
![Painel Geral (Dashboard)](dashboard.png)

Firebase, Banco de dados
![Firebase, Banco de dados](firebase.png)

## Sobre o Projeto

Docerias que trabalham tanto em ponto fixo quanto em trailer e eventos costumam enfrentar dificuldade para controlar o que saiu de cada local, o que sobrou após uma feira e qual foi o lucro real de cada operação. 

O **Pipoca & Nuvem** resolve esse fluxo reunindo frente de caixa, estoque por local, financeiro e fechamento de eventos em uma única interface leve, pensada prioritariamente para uso no celular durante o atendimento.

### Principais recursos

- **Acesso por perfil:** Login com e-mail e senha (ou acesso rápido para testes) dividido entre **Dono** (acesso completo) e **Funcionário** (acesso restrito ao atendimento, caixa e estoque).
- **PDV rápido:** Seleção do ponto de venda ou evento ativo, busca e filtro por categoria, escolha de variações (sabor, recheio e tamanho), desconto e baixa automática no estoque e no caixa.
- **Catálogo flexível:** Criação livre de categorias, ativação/pausa de produtos por temporada, cadastro separado de insumos (milho, açúcar, recheios, embalagens) e ficha técnica com cálculo automático de custo e margem.
- **Estoque multi-ponto:** Saldo separado por ponto de venda (Loja Fixa, Trailer, Eventos), movimentações de entrada, saída, transferência entre pontos e alertas de estoque baixo.
- **Controle financeiro e caixa:** Abertura e fechamento de caixa com conferência de saldo, sangrias, suprimentos, despesas e extrato em tempo real.
- **Gestão de eventos:** Cadastro de evento com data, local e custos fixos, registro do estoque levado, vendas vinculadas pelo PDV, cálculo de sobras com devolução ao estoque e apuração do lucro líquido.
- **Dashboard e relatórios:** Gráficos de faturamento, vendas por ponto e produtos mais vendidos, além de relatórios filtráveis por período e local com exportação em **CSV** e **PDF**.

---

## Tecnologias

- **Front-end:** HTML5, CSS3 (Tailwind CSS) e JavaScript (ES Modules)
- **Banco de Dados e Autenticação:** Firebase (Cloud Firestore e Authentication)
- **Gráficos e Relatórios:** Chart.js e jsPDF
- **Hospedagem:** GitHub Pages

---

## Estrutura do Firestore

Os dados da aplicação ficam organizados sob o caminho `artifacts/pipoca-e-nuvem-doceria/public/data/` nas seguintes coleções:

- `users`: dados e perfil de acesso dos usuários (`owner` ou `employee`).
- `pointsOfSale`: pontos de venda cadastrados (loja, trailer, eventos).
- `categories`: categorias dos produtos.
- `products`: produtos finais, variações, preços e composição de custos.
- `supplies`: insumos e embalagens.
- `stockLevels`: quantidade disponível de cada item por ponto de venda.
- `stockMovements`: histórico de entradas, saídas e transferências.
- `cashSessions`: registros de abertura e fechamento de caixa.
- `transactions`: vendas, suprimentos, sangrias e despesas.
- `events`: dados dos eventos, estoque levado e sobras.

---

## Como rodar localmente

Por utilizar módulos JavaScript (`type="module"`), o projeto precisa ser aberto através de um servidor local (não funciona abrindo o arquivo diretamente pelo explorador via `file://`).

1. Clone este repositório:
   ```bash
   git clone https://github.com/PabloSantosTL/pipocaenuvem.git
   cd pipocaenuvem
   ```

2. Inicie um servidor local na pasta do projeto:
   - Com a extensão **Live Server** no VS Code (clique em *Go Live*), ou
   - Via terminal com Python:
     ```bash
     python -m http.server 8000
     ```

3. Abra `http://localhost:8000` no navegador.

---

## Como testar o sistema

1. Acesse [https://pablosantostl.github.io/pipocaenuvem/](https://pablosantostl.github.io/pipocaenuvem/).
2. Utilize os botões **Entrar como Dono** ou **Entrar como Func.** para testar os diferentes níveis de permissão.
3. Caso o banco esteja vazio no primeiro acesso, clique em **Carregar Dados Exemplo** no topo do Dashboard para popular o sistema com produtos, insumos, pontos de venda e um evento pronto para teste.
