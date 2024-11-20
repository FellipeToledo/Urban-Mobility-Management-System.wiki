O **Urban Mobility Management System (UMMS)** foi projetado com uma arquitetura moderna e escalável baseada em microsserviços. Essa abordagem permite maior flexibilidade, modularidade e eficiência na gestão de dados relacionados à mobilidade urbana.

---

## **Visão Geral**

A arquitetura do UMMS segue os princípios de desacoplamento e alta coesão, onde cada microsserviço é responsável por um conjunto específico de funcionalidades. Esses serviços comunicam-se principalmente por meio de APIs RESTful, garantindo interoperabilidade e fácil integração com sistemas externos.

---

## **Principais Componentes**

### 1. **Microsserviços**
Os serviços principais da aplicação incluem:
- **Event-Service:** Responsável pela gestão de eventos, permitindo o cadastro, consulta, atualização e exclusão de eventos programados e não programados.
- **Config-Server:** Servidor centralizado para gerenciar propriedades e configurações de todos os microsserviços.
- **Discovery-Server:** Servidor de descoberta baseado em Eureka para registro dinâmico e localização de microsserviços.
- **Notification-Service (futuro):** Serviço dedicado ao envio de notificações e alertas em tempo real para usuários e sistemas externos.

---

### 2. **Camadas de Arquitetura**

#### **Camada de Apresentação**
- **Descrição:** Interface com o usuário, responsável por exibir informações de eventos e relatórios.
- **Ferramenta:** Planejada para integração com front-ends como Angular ou React (futuro).

#### **Camada de Serviços**
- **Descrição:** Gerencia a lógica de negócios centralizada, como manipulação de eventos e comunicação com APIs externas.
- **Framework:** Implementada com Spring Boot, utilizando módulos como Spring Web e Spring Data JPA.

#### **Camada de Persistência**
- **Descrição:** Gerencia o armazenamento de dados em bancos de dados relacionais.
- **Banco de Dados:** 
  - **Desenvolvimento:** H2 (in-memory).
  - **Produção:** PostgreSQL.

---

### 3. **Comunicação**

- **API RESTful:** A comunicação entre microsserviços é baseada em endpoints REST.
- **Serviço de Descoberta:** Gerenciado pelo **Discovery-Server**, que permite que os microsserviços se registrem dinamicamente e localizem uns aos outros.
- **Balanceamento de Carga:** Configurado para alta disponibilidade e distribuição eficiente de requisições.

---

### 4. **Segurança**

A segurança é integrada a partir de:
- **Keycloak:** Implementação de autenticação e autorização baseada em OAuth 2.0 e OpenID Connect.
- **Spring Security:** Proteção de endpoints e controle de acessos por nível de permissão.

---

### 5. **Diagrama da Arquitetura**

*(Diagrama a ser adicionado futuramente para ilustrar a estrutura e interação dos microsserviços.)*

---

## **Vantagens da Arquitetura**

- **Escalabilidade:** Cada microsserviço pode ser escalado individualmente com base na demanda.
- **Manutenibilidade:** Alterações em um serviço não afetam diretamente os outros.
- **Resiliência:** Falhas em um microsserviço não comprometem todo o sistema.
- **Flexibilidade:** Permite fácil integração com novas tecnologias e serviços.

---

## **Próximos Passos**

A arquitetura será continuamente aprimorada para incluir:
- Integração com serviços de terceiros, como APIs de tráfego e clima.
- Suporte para notificações em tempo real.
- Implementação de serviços de cache para otimização de desempenho.

---

## **Referências e Ferramentas**

- **Frameworks:** Spring Boot, Spring Cloud
- **Banco de Dados:** PostgreSQL, H2
- **Ferramentas de Configuração:** Spring Cloud Config
- **Autenticação:** Keycloak
- **Servidor de Descoberta:** Eureka
- **Build:** Apache Maven

---

A seção **"Arquitetura"** será atualizada à medida que novos microsserviços e funcionalidades forem adicionados ao projeto. Para dúvidas ou sugestões, entre em contato na aba *Issues*.
