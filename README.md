# Identificação #
FÁBIO FRANZONI
RU: 4581594

# 🥟 Baozi Store - API REST

API REST simples desenvolvida para o gerenciamento de clientes, produtos e pedidos da **Baozi Store**, uma loja especializada na venda de pão chinês tradicional.
Projeto desenvolvido como Atividade Prática da disciplina de **Desenvolvimento Web Back-End** do curso de Desenvolvimento Web Back-End na **UNINTER**.

## 📐 Arquitetura do Projeto

O projeto segue a arquitetura em camadas do padrão **MVC (Model-View-Controller)** do Spring Framework:

```text
com.baozistore.api
├── controller     # Camada de controle (Endpoints REST)
│   ├── ClienteController.java
│   ├── ProdutoController.java
│   └── PedidoController.java
├── model          # Entidades de domínio JPA
│   ├── Cliente.java
│   ├── Produto.java
│   └── Pedido.java
└── repository     # Interfaces para acesso a dados (Spring Data JPA)
    ├── ClienteRepository.java
    ├── ProdutoRepository.java
    └── PedidoRepository.java
