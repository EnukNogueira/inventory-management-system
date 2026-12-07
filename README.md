# Inventory Management System

Fiz este projeto em Java pra praticar orientação a objetos num problema simples: cadastrar equipamentos no terminal e recuperar a lista quando abrir o programa de novo.

O cadastro pede nome, quantidade, condição e localização do item. Se a quantidade não for um número inteiro, o programa pede o valor de novo. Ao encerrar, ele grava os itens no [estoque.json](estoque.json) com Gson. É um arquivo local, sem banco de dados.

## Onde está cada parte

- [Principal.java](src/principal/Principal.java) abre a sessão, carrega o estoque e salva os dados na saída.
- [DadosUsuario.java](src/calculos/DadosUsuario.java) lê os campos do cadastro.
- [GerenciadorDeEstoque.java](src/calculos/GerenciadorDeEstoque.java) mantém a lista de itens e lê e escreve o JSON.
- [Titulo.java](src/corpo/Titulo.java) representa um item.

O gerenciador já tem métodos de listagem e retirada, mas eles ainda não aparecem no fluxo do terminal. Por enquanto, o que dá pra testar por ali é o cadastro e a persistência entre sessões.

## Rodar no IntelliJ IDEA

1. Abra a pasta do repositório, configure um JDK e marque `src` como pasta de código-fonte se ela não vier marcada.
2. Adicione Gson ao módulo. O projeto referencia `com.google.code.gson:gson:2.10.1`.
3. Execute `principal.Principal` com a raiz do repositório como diretório de trabalho. É lá que o programa lê e salva `estoque.json`.

**Enuk Nogueira** · [LinkedIn](https://www.linkedin.com/in/enuknogueira/)
