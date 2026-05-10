# Microsserviços Java - TechTaste

Projeto de microsserviços desenvolvido com **Java 21** e **Spring Boot 3.4.2**, composto por:

- **Config Server**
- **Service Registry (Eureka)**
- **API Gateway**
- **ms-usuarios**
- **ms-pedidos**
- **ms-pagamentos**

A solução utiliza:
- **Spring Cloud Config**
- **Eureka Server / Client**
- **Spring Cloud Gateway**
- **OpenFeign**
- **Resilience4j**
- **RabbitMQ**
- **Spring Data JPA**
- **H2**
- **PostgreSQL**
- **Spring Mail**
- **Flyway**

---

## Visão geral da arquitetura

O sistema foi dividido em microsserviços com responsabilidades separadas:

- **`config-server`**: centraliza as configurações dos serviços.
- **`service-registry`**: registra e descobre os microsserviços via Eureka.
- **`api-gateway`**: porta de entrada do sistema, com roteamento baseado no Eureka.
- **`ms-usuarios`**: gerencia usuários e envia e-mails de atualização de pedidos.
- **`ms-pedidos`**: gerencia pedidos, integra com pagamentos, publica mensagens e usa circuit breaker.
- **`ms-pagamentos`**: simula a autorização de pagamento.

---

## Módulos do projeto

### `config-server`
Servidor central de configurações.

- Porta padrão: `8888`
- Configurado para ler um repositório Git externo
- Suporta variáveis de ambiente para credenciais do Git

Arquivo principal:
- [`config-server/src/main/java/br/com/techtaste/config_server/ConfigServerApplication.java`](config-server/src/main/java/br/com/techtaste/config_server/ConfigServerApplication.java)

Configuração:
- [`config-server/src/main/resources/application.properties`](config-server/src/main/resources/application.properties)

---

### `service-registry`
Servidor Eureka para registro e descoberta de serviços.

- Porta padrão: `8081`
- Não se registra no próprio Eureka
- Não busca registro de outros serviços como cliente

Arquivo principal:
- [`service-registry/src/main/java/br/com/techtaste/service_registry/ServiceRegistryApplication.java`](service-registry/src/main/java/br/com/techtaste/service_registry/ServiceRegistryApplication.java)

Configuração local:
- [`configuracoes/service-registry.properties`](configuracoes/service-registry.properties)

---

### `api-gateway`
Gateway da aplicação com Spring Cloud Gateway.

- Porta padrão: `8082`
- Descobre rotas automaticamente pelo Eureka
- Usa `lower-case-service-id=true`

Arquivo principal:
- [`api-gateway/src/main/java/br/com/techtaste/api_gateway/ApiGatewayApplication.java`](api-gateway/src/main/java/br/com/techtaste/api_gateway/ApiGatewayApplication.java)

Configuração local:
- [`configuracoes/api-gateway.properties`](configuracoes/api-gateway.properties)

---

### `ms-usuarios`
Microsserviço de usuários.

Responsabilidades:
- cadastrar usuários
- listar usuários
- buscar usuário por CPF para envio de e-mail
- receber mensagens via RabbitMQ e enviar e-mails de status do pedido

Tecnologias:
- Spring Web
- Spring Data JPA
- H2
- RabbitMQ
- Spring Mail
- Eureka Client
- Spring Cloud Config

Arquivo principal:
- [`ms-usuarios/src/main/java/br/com/techtaste/ms_usuarios/MsUsuariosApplication.java`](ms-usuarios/src/main/java/br/com/techtaste/ms_usuarios/MsUsuariosApplication.java)

Principais arquivos:
- [`ms-usuarios/src/main/java/br/com/techtaste/ms_usuarios/controller/UsuarioController.java`](ms-usuarios/src/main/java/br/com/techtaste/ms_usuarios/controller/UsuarioController.java)
- [`ms-usuarios/src/main/java/br/com/techtaste/ms_usuarios/service/UsuarioService.java`](ms-usuarios/src/main/java/br/com/techtaste/ms_usuarios/service/UsuarioService.java)
- [`ms-usuarios/src/main/java/br/com/techtaste/ms_usuarios/model/Usuario.java`](ms-usuarios/src/main/java/br/com/techtaste/ms_usuarios/model/Usuario.java)

Configuração local:
- [`configuracoes/ms-usuarios.properties`](configuracoes/ms-usuarios.properties)

---

### `ms-pedidos`
Microsserviço de pedidos.

Responsabilidades:
- cadastrar pedidos
- calcular total do pedido
- consultar autorização de pagamento via Feign
- usar circuit breaker com fallback
- publicar mensagem para envio de e-mail ao usuário

Tecnologias:
- Spring Web
- Spring Data JPA
- PostgreSQL
- OpenFeign
- Resilience4j
- RabbitMQ
- Eureka Client
- Spring Cloud Config

Arquivo principal:
- [`ms-pedidos/src/main/java/br/com/techtaste/ms_pedidos/MsPedidosApplication.java`](ms-pedidos/src/main/java/br/com/techtaste/ms_pedidos/MsPedidosApplication.java)

Principais arquivos:
- [`ms-pedidos/src/main/java/br/com/techtaste/ms_pedidos/controller/PedidoController.java`](ms-pedidos/src/main/java/br/com/techtaste/ms_pedidos/controller/PedidoController.java)
- [`ms-pedidos/src/main/java/br/com/techtaste/ms_pedidos/service/PedidoService.java`](ms-pedidos/src/main/java/br/com/techtaste/ms_pedidos/service/PedidoService.java)
- [`ms-pedidos/src/main/java/br/com/techtaste/ms_pedidos/model/Pedido.java`](ms-pedidos/src/main/java/br/com/techtaste/ms_pedidos/model/Pedido.java)
- [`ms-pedidos/src/main/java/br/com/techtaste/ms_pedidos/model/ItemPedido.java`](ms-pedidos/src/main/java/br/com/techtaste/ms_pedidos/model/ItemPedido.java)
- [`ms-pedidos/src/main/java/br/com/techtaste/ms_pedidos/utils/AutorizacaoPagamentoClient.java`](ms-pedidos/src/main/java/br/com/techtaste/ms_pedidos/utils/AutorizacaoPagamentoClient.java)
- [`ms-pedidos/src/main/java/br/com/techtaste/ms_pedidos/producer/UsuarioProducer.java`](ms-pedidos/src/main/java/br/com/techtaste/ms_pedidos/producer/UsuarioProducer.java)

Configuração local:
- [`configuracoes/ms-pedidos.properties`](configuracoes/ms-pedidos.properties)

---

### `ms-pagamentos`
Microsserviço de pagamentos.

Responsabilidades:
- gerar autorização de pagamento aleatória
- persistir autorizações
- listar autorizações

Tecnologias:
- Spring Web
- Spring Data JPA
- PostgreSQL
- Eureka Client
- Spring Cloud Config

Arquivo principal:
- [`ms-pagamentos/src/main/java/br/com/techtaste/ms_pagamentos/MsPagamentosApplication.java`](ms-pagamentos/src/main/java/br/com/techtaste/ms_pagamentos/MsPagamentosApplication.java)

Principais arquivos:
- [`ms-pagamentos/src/main/java/br/com/techtaste/ms_pagamentos/controller/PagamentoController.java`](ms-pagamentos/src/main/java/br/com/techtaste/ms_pagamentos/controller/PagamentoController.java)
- [`ms-pagamentos/src/main/java/br/com/techtaste/ms_pagamentos/service/PagamentoService.java`](ms-pagamentos/src/main/java/br/com/techtaste/ms_pagamentos/service/PagamentoService.java)
- [`ms-pagamentos/src/main/java/br/com/techtaste/ms_pagamentos/model/Pagamento.java`](ms-pagamentos/src/main/java/br/com/techtaste/ms_pagamentos/model/Pagamento.java)

Configuração local:
- [`configuracoes/ms-pagamentos.properties`](configuracoes/ms-pagamentos.properties)

---

## Fluxo entre os serviços

### Cadastro de pedido
1. O cliente envia um pedido para o `ms-pedidos`.
2. O pedido é salvo com status `AGUARDANDO_PAGAMENTO`.
3. O `ms-pedidos` consulta o `ms-pagamentos` via **Feign**.
4. Se a autorização vier como `Autorizado`, o pedido muda para `PREPARANDO`.
5. Se vier como `Recusado`, o pedido muda para `RECUSADO`.
6. Se houver falha na consulta de pagamento, o circuit breaker usa fallback e o status vira `ERRO_CONSULTA_PGTO`.
7. O `ms-pedidos` publica uma mensagem em RabbitMQ para o `ms-usuarios`.
8. O `ms-usuarios` recebe a mensagem e envia e-mail para o usuário.

---

## Endpoints disponíveis

### `ms-usuarios`
Base: `/usuarios`

- `GET /usuarios`  
  Lista todos os usuários.

- `POST /usuarios`  
  Cadastra um novo usuário.

Exemplo de payload:
```json
{
  "cpf": "12345678900",
  "nome": "Matheus",
  "email": "matheus@email.com"
}
```

ms-pedidos
Base: /pedidos
POST /pedidos
Cadastra um pedido.
GET /pedidos
Lista todos os pedidos.
GET /pedidos/response
Retorna a porta da instância que respondeu.

{
"cpf": "12345678900",
"itens": [
{
"descricao": "Hambúrguer",
"valorUnitario": 25.90,
"quantidade": 2
}
]
}


ms-pagamentos
Base: /pagamentos
GET /pagamentos
Lista todas as autorizações geradas.
GET /pagamentos/autorizacao/{id}
Gera uma autorização para o pedido informado.

{
"idPedido": "123",
"status": "Autorizado"
}

Configuração centralizada

Os arquivos da pasta configuracoes/ representam as propriedades centralizadas dos serviços.
Principais valores definidos

service-registry → porta 8081

api-gateway → porta 8082

config-server → porta 8888

serviços de negócio → server.port=0 nas propriedades compartilhadas, permitindo instâncias aleatórias quando aplicável

Dependências externas esperadas

PostgreSQL

RabbitMQ

Servidor SMTP para envio de e-mails

Repositório Git para o Config Server

Como executar o projeto

Execute os serviços nesta ordem:

config-server

service-registry

ms-pagamentos

ms-usuarios

ms-pedidos

api-gateway

Acessos úteis
Eureka Server: http://localhost:8081
Config Server: http://localhost:8888
API Gateway: http://localhost:8082


Estrutura do repositório

microsserviços-java/
├── api-gateway/
├── config-server/
├── configuracoes/
├── ms-pagamentos/
├── ms-pedidos/
├── ms-usuarios/
├── service-registry/
└── README.md

Tecnologias utilizadas

Java 21

Spring Boot 3.4.2

Spring Cloud 2024.0.0

Spring Data JPA

Spring Cloud Config

Spring Cloud Gateway

Netflix Eureka

OpenFeign

Resilience4j

RabbitMQ

Flyway

H2 Database

PostgreSQL

Spring Mail