# 🛒 Pedidos API: Pedidos e Estoque de uma Loja

API REST em **Java com Spring Boot** para uma loja pequena: cadastro de produtos e clientes, registro de pedidos e controle de estoque.

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4-6DB33F?style=flat&logo=springboot&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apachemaven&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow?style=flat)

## 💡 Sobre o projeto

Lojas pequenas costumam controlar pedidos e estoque em cadernos ou planilhas. Isso gera venda de produto que já acabou e pouca noção do que sai mais.

Esta API organiza essa rotina: cada pedido confere e baixa o estoque automaticamente. O projeto faz parte do meu portfólio e está sendo construído em etapas, da versão júnior até a sênior.

## 🗺️ Roadmap

- [x] Criar o projeto com Spring Initializr e publicar no GitHub
- [ ] Banco PostgreSQL com Docker Compose
- [ ] CRUD de Produto com migrations (Flyway)
- [ ] DTOs, validação e tratamento global de erros
- [ ] Cliente e Pedido, com regra de estoque
- [ ] Testes unitários com JUnit 5 e Mockito
- [ ] Login com JWT e senha com BCrypt
- [ ] Documentação com Swagger/OpenAPI
- [ ] CI com GitHub Actions
- [ ] Deploy online

## 🛠️ Tecnologias

| Tecnologia | Uso no projeto |
|---|---|
| Java 21 (LTS) | Linguagem |
| Spring Boot 4 | Framework da API |
| Spring Web MVC | Endpoints REST |
| Maven | Dependências e build |

## 🏗️ Estrutura do projeto

```
src/
├── main/
│   ├── java/com/damazio/pedidos/   # código da aplicação
│   └── resources/                  # configurações (application.yaml)
└── test/java/com/damazio/pedidos/  # testes
```

## ▶️ Como executar

**Pré-requisitos:** [Java 21](https://www.oracle.com/java/technologies/downloads/) instalado, com a variável `JAVA_HOME` configurada.

```bash
git clone https://github.com/Damazio-Silva/pedidos-api.git
cd pedidos-api
./mvnw spring-boot:run
```

No Windows (PowerShell), use `.\mvnw.cmd spring-boot:run`.

A API sobe em `http://localhost:8080`.

## 👤 Autor

**Damazio da Silva Maia**
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/damazio-da-silva-maia) [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Damazio-Silva)