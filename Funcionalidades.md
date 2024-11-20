O **Urban Mobility Management System (UMMS)** oferece diversas funcionalidades relacionadas à gestão de eventos programados e não programados, projetadas para atender às necessidades de monitoramento e acompanhamento em tempo real. Abaixo estão as principais funcionalidades implementadas com base no serviço de gerenciamento de eventos.

---

## **Cadastro e Atualização de Eventos**

### 1. **Criação de Eventos**
- **Eventos Programados:**  
  Permite o cadastro de eventos planejados com atributos específicos, como:
  - Bairro (*neighborhood*).
  - Data da regulamentação (*regulationDate*).
  - ID da regulamentação (*regulationId*).
  - Data de interdição de vias (*roadblockDate*).
  
  Método: `createScheduledEvent(ScheduledEventDto scheduledEventDTO)`

- **Eventos Não Programados:**  
  Permite o cadastro de incidentes inesperados, como acidentes e quedas de árvores. Principais atributos incluem:
  - Categoria do evento (*category*).

  Método: `createUnscheduledEvent(UnscheduledEventDto unscheduledEventDTO)`

### 2. **Atualização Parcial de Eventos**
Permite a atualização dos campos de um evento existente com suporte a:
- Descrição.
- Gravidade (*severity*).
- Status.
- Lista de vias interditadas.

Método: `updateEventFields(Long id, EventDto eventDTO)`

---

## **Consulta de Eventos**

### 1. **Listagem Geral**
- Retorna todos os eventos registrados no sistema.  
  Método: `getAllEvents()`

### 2. **Por ID**
- Busca um evento específico com base no identificador único.  
  Método: `getEventById(Long id)`

### 3. **Por Vias Interditadas**
- Lista eventos relacionados a uma via específica.  
  Método: `getEventsByRoadblock(String road)`

### 4. **Por Gravidade**
- Retorna eventos filtrados por nível de gravidade (ex.: *LOW*, *MEDIUM*, *HIGH*).  
  Método: `getEventsBySeverity(String severity)`

### 5. **Por Status**
- Lista eventos com base no status (ex.: *PENDING*, *ONGOING*, *RESOLVED*).  
  Método: `getEventsByStatus(String status)`

### 6. **Eventos Programados**
- **Por Data:** Retorna eventos programados para uma data específica.  
  Método: `getScheduledEventsByDate(LocalDate date)`
  
- **Por Bairro:** Lista eventos programados em um bairro específico.  
  Método: `getScheduledEventsByNeighborhood(String neighborhood)`

### 7. **Eventos Não Programados**
- Filtra eventos não programados por categoria (ex.: protesto, acidente).  
  Método: `getUnscheduledEventsByCategory(String category)`

---

## **Remoção de Eventos**

### 1. **Exclusão de Eventos**
- Remove um evento do sistema com base no ID fornecido.  
  Método: `deleteEvent(Long id)`

---

## **Regras de Negócio**

1. **Valores Padrão:**  
   - A gravidade (*severity*) padrão é configurada como *LOW*.  
   - O status padrão é configurado como *PENDING*.  
   - A data e hora de registro são atribuídas automaticamente caso não sejam informadas.

2. **Atualizações Condicionais:**  
   - Eventos programados e não programados possuem campos distintos que são validados antes de qualquer atualização.

3. **Validação e Persistência:**  
   - Todas as entradas são validadas utilizando o pacote `jakarta.validation` antes de serem salvas no banco de dados.

---

## **Visão Geral Técnica**

As funcionalidades foram implementadas utilizando:
- **DAO e Repositórios:** Para busca otimizada e operações no banco de dados.
- **DTOs e Mappers:** Para conversão de entidades e padronização de respostas.
- **Transações:** Gerenciadas pela anotação `@Transactional`, garantindo consistência dos dados.

---

Essa seção será atualizada à medida que novas funcionalidades forem adicionadas ao sistema. Para dúvidas ou sugestões, utilize a aba *Issues* ou entre em contato com a equipe de desenvolvimento.
