# Documentação do Serviço de Gestão de Eventos

---

## Visão Geral

O serviço de gestão de eventos tem como objetivo gerenciar eventos, tanto programados quanto não programados, utilizando a arquitetura Spring e várias anotações para facilitar a transação e a validação. Ele se vale de repositórios e DAOs para acessar e manipular dados do banco de dados. Está estruturado para fornecer métodos simplificados de criação, atualização, busca e exclusão de eventos.

---

## Componentes Principais

1. **EventService**: Serviço principal que implementa as regras de negócio.
   
2. **EventDAO**, **ScheduledEventDAO**, **UnscheduledEventDAO**: Objetos de acesso a dados personalizados para diferentes tipos de eventos.

3. **EventRepository**: Interface de repositório que facilita a persistência dos dados.

4. **EventMapper**: Classe de mapeamento entre entidades e DTOs.

5. **EventDto**, **ScheduledEventDto**, **UnscheduledEventDto**: Data Transfer Objects usados para transportar dados entre diferentes camadas.

---

## Constantes

- **DEFAULT_SEVERITY**: Severidade padrão para novos eventos (`LOW`).
- **DEFAULT_STATUS**: Status padrão para novos eventos (`PENDING`).

---

## Métodos de Serviço

### Obter Todos os Eventos
```java
public List<EventDto> getAllEvents()
```
- **Descrição**: Recupera todos os eventos independente do tipo.
- **Retorno**: Lista de `EventDto`.

### Obter Eventos por Bloqueio de Vias
```java
public List<EventDto> getEventsByRoadblock(String road)
```
- **Descrição**: Filtra eventos com base no bloqueio de via especificado.
- **Retorno**: Lista de `EventDto` que correspondem à via especificada.

### Obter Evento por ID
```java
public Optional<EventDto> getEventById(Long id)
```
- **Descrição**: Recupera um evento específico pelo seu ID.
- **Retorno**: `Optional<EventDto>` contendo o evento, se encontrado.

### Criar Evento Programado
```java
public ScheduledEventDto createScheduledEvent(@Valid ScheduledEventDto scheduledEventDTO)
```
- **Descrição**: Cria e persiste um novo evento programado.
- **Retorno**: `ScheduledEventDto` do evento salvo.

### Criar Evento Não Programado
```java
public UnscheduledEventDto createUnscheduledEvent(@Valid UnscheduledEventDto unscheduledEventDTO)
```
- **Descrição**: Cria e persiste um novo evento não programado.
- **Retorno**: `UnscheduledEventDto` do evento salvo.

### Atualizar Campos de Evento
```java
public Optional<EventDto> updateEventFields(Long id, EventDto eventDTO)
```
- **Descrição**: Atualiza os campos de um evento existente.
- **Lógica Adicional**:
  - Diferencia se o evento é programado ou não programado para atualizar os campos específicos.
- **Retorno**: `Optional<EventDto>` contendo o evento atualizado, se encontrado.

### Excluir Evento
```java
public boolean deleteEvent(Long id)
```
- **Descrição**: Remove um evento existente pelo seu ID.
- **Retorno**: `boolean` indicando sucesso ou falha.

---

## Métodos Auxiliares

### Atualizar Campos Comuns
```java
private void updateCommonFields(Event existingEvent, EventDto eventDTO)
```
- **Descrição**: Atualiza campos comuns a todos os tipos de eventos.

### Atualizar Campos de Evento Programado
```java
private void updateScheduledEventFields(ScheduledEvent existingEvent, ScheduledEventDto scheduledEventDTO)
```
- **Descrição**: Atualiza campos específicos de eventos programados.

### Atualizar Campos de Evento Não Programado
```java
private void updateUnscheduledEventFields(UnscheduledEvent existingEvent, UnscheduledEventDto unscheduledEventDTO)
```
- **Descrição**: Atualiza campos específicos de eventos não programados.

### Ajustar Valores Padrão
```java
private void setDefaultValues(Event event)
```
- **Descrição**: Define valores padrão para novos eventos se esses não forem fornecidos.

---

## Métodos de Consulta Específica

### Buscar Eventos Programados por Data
```java
public List<ScheduledEventDto> getScheduledEventsByDate(LocalDate date)
```
- **Descrição**: Recupera eventos programados em uma data específica.

### Buscar Eventos Programados por Bairro
```java
public List<ScheduledEventDto> getScheduledEventsByNeighborhood(String neighborhood)
```
- **Descrição**: Recupera eventos programados por bairro.

### Buscar Eventos por Status
```java
public List<EventDto> getEventsByStatus(String status)
```
- **Descrição**: Recupera eventos por status.

### Buscar Eventos por Severidade
```java
public List<EventDto> getEventsBySeverity(String severity)
```
- **Descrição**: Recupera eventos por severidade.

### Buscar Eventos Não Programados por Categoria
```java
public List<UnscheduledEventDto> getUnscheduledEventsByCategory(String category)
```
- **Descrição**: Recupera eventos não programados por categoria.

---

## Conclusão

A classe `EventService` centraliza a lógica de negócio para gerenciamento de eventos, proporcionando uma interface consistente para operações de CRUD e consultas específicas. Utiliza-se fortemente de componentes Spring para criar uma arquitetura robusta, modular e fácil de manter. A divisão clara entre responsabilidade de dados e lógica de negócios simplifica a manutenção e a expansão do sistema.