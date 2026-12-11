# Arquitetura

## Visão Geral da Arquitetura

O **Academo** adota um estilo arquitetural **cliente-servidor desacoplado** baseado em uma **API RESTful stateless**. A interface com o estudante é estruturada como uma **Single Page Application (SPA)** no front-end, garantindo navegação fluida sem o recarregamento contínuo de páginas. O back-end é responsável de forma autônoma pela execução das regras de negócio, persistência relacional de dados e controle de autorização, comunicando-se com a aplicação cliente exclusivamente por meio de requisições e respostas no formato **JSON (JavaScript Object Notation)**.

## Arquitetura em Camadas (Back-end)

O back-end da aplicação é organizado no padrão de arquitetura em camadas para isolar responsabilidades e facilitar a manutenção do código:

- **Camada de Controle (** **Controller** **/** **Boundary** **):** Expõe os _endpoints_ da API RESTful, recebe as requisições HTTP do front-end, executa validações de dados via DTOs e retorna as respostas com os códigos de status adequados.
- **Camada de Serviço (** **Service** **):** Contém estritamente as regras de negócio da aplicação (como permissões de acesso, gerenciamento de assinaturas e lógicas de cálculo de médias). Inclui serviços especializados como o `CalculationService`, responsável pelo recálculo de notas em cascata.
- **Camada de Persistência (** **Repository** **):** Camada especializada na comunicação direta com a base de dados, utilizando Spring Data JPA e Hibernate para mapeamento objeto-relacional (ORM) e execução de consultas.

## Padrões de Projeto e Estilos Arquiteturais

- **Injeção de Dependências:** Gerenciada nativamente pelo framework Spring Boot para prover instâncias desacopladas entre as camadas de controle, serviço e repositório.
- **Data Transfer Object (DTO):** Utilização de objetos específicos para trafegar estritamente os campos necessários nas requisições e respostas da API, isolando os modelos de entidade do banco de dados.
- **Comunicação Stateless e Autenticação JWT:** O servidor não armazena estado de sessão. A autenticação de cada requisição é realizada de forma individual por meio de tokens digitais **JWT (JSON Web Token)** transmitidos no cabeçalho HTTP `Authorization: Bearer