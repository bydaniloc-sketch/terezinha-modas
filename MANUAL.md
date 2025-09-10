Terezinha Modas - Manual detalhado para execução e apresentação
===============================================================

Visão geral
-----------
Este projeto exemplifica uma API REST para a empresa "Terezinha Modas" (locação de
vestidos de casamento e aluguel de fantasias). O backend foi implementado com:
- Spring Boot
- Spring Data JPA
- Banco H2 (in-memory)
- Lombok (para reduzir boilerplate)

Estrutura do projeto
--------------------
- src/main/java/com/terezinhamodas
  - TerezinhaModasApplication.java  (classe principal)
  - controller/ProdutoController.java
  - entity/Produto.java
  - entity/Categoria.java
  - repository/ProdutoRepository.java
- src/main/resources/application.properties
- pom.xml

Pré-requisitos
--------------
- Java 17 instalado
- Maven instalado
- VS Code com Extension Pack for Java (recomendado)
- Plugin Lombok e Annotation Processing habilitado (Preferences -> Annotation Processing)

Como rodar localmente
---------------------
1. Abra um terminal na pasta do projeto (onde está o pom.xml).
2. Execute:
   mvn spring-boot:run

3. A aplicação irá subir no endereço padrão:
   http://localhost:8080

H2 Console
----------
- Acesse: http://localhost:8080/h2-console
- JDBC URL: jdbc:h2:mem:terezinhamodas
- User: sa
- Password: (em branco)
Após conectar, você verá a tabela PRODUTO criada automaticamente.

Endpoints (REST)
----------------
Base: /produtos

- POST /produtos
  Cria um novo produto.
  Exemplo body (JSON):
  {
    "nome": "Vestido Princesa",
    "descricao": "Vestido de noiva, tamanho M",
    "precoAluguel": 400.0,
    "disponivel": true,
    "categoria": "VESTIDO_CASAMENTO"
  }

- GET /produtos
  Lista todos os produtos.

- GET /produtos/{id}
  Busca um produto por id.

- PUT /produtos/{id}
  Atualiza um produto existente (envie os campos no body).

- DELETE /produtos/{id}
  Deleta o produto com o id informado.

Testando com Insomnia / Postman
------------------------------
1. POST -> http://localhost:8080/produtos (criar)
2. GET  -> http://localhost:8080/produtos (listar)
3. PUT  -> http://localhost:8080/produtos/{id} (atualizar)
4. DELETE -> http://localhost:8080/produtos/{id} (deletar)

Dicas para apresentação (professora Angélica)
---------------------------------------------
- Mostre o `pom.xml` e explique o uso de JPA + H2 + Lombok.
- Explique a entidade Produto e os campos (por que precoAluguel, disponivel, categoria).
- Demonstre no Insomnia: POST -> GET -> PUT -> DELETE (cada integrante pode executar uma requisição).
- Abra o H2 Console para mostrar a tabela e os dados persistidos.
- Explique que H2 em modo 'mem' apaga os dados quando a aplicação para; para persistência entre execuções usar arquivo (jdbc:h2:file:./data/terezinhamodas).
- Se quiser evidenciar arquitetura, comente que seria interessante adicionar uma camada Service para regras de negócio (no trabalho atual o Controller chama diretamente o Repository).

Material para colar nos slides
-----------------------------
- Lista de endpoints (com verbos e exemplos).
- Trecho de código do controller (mostre o método POST e GET).
- Screenshots do Insomnia (recomendo inserir 4 prints: POST, GET, PUT, DELETE).
- Breve script de apresentação (quem fala o que, 1-2 minutos cada).

Encerramento
-----------
Pronto! Este manual cobre os passos essenciais para rodar e demonstrar o CRUD para a Terezinha Modas.
