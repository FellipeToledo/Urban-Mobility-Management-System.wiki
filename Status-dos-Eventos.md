# **Status dos Eventos no UMMS**

## **Visão Geral**
Os **status dos eventos** no Urban Mobility Management System (UMMS) representam o ciclo de vida de um evento, desde seu planejamento até sua conclusão. Estes status auxiliam no monitoramento, organização e comunicação sobre os impactos dos eventos na mobilidade urbana, permitindo ações rápidas e eficazes pelas equipes responsáveis.  

Esta página detalha cada status, sua descrição, exemplos de uso e seu propósito no sistema.

---

## **Lista de Status**

### **1. Planejado**
- **Descrição**:  
  Representa eventos programados que ainda não estão ativos. Todas as informações relacionadas, como data, hora e vias impactadas, já estão disponíveis.  
- **Uso**:  
  Utilizado para eventos futuros, como desfiles, maratonas ou obras programadas.  
- **Exemplo**:  
  Um desfile planejado para o próximo domingo, com interdições previstas em avenidas centrais.  
- **Ações Possíveis**:   
  - Atualizar informações (data, horário, vias afetadas... ).  
  - Alterar status para **Em Monitoramento** quando o evento estiver próximo de iniciar.  
  - Alterar status para **Suspenso** caso o evento for temporariamente suspenso.
  - Alterar status para **Cancelado** caso o evento seja descontinuado.   
  - Alterar status para **Ativo** quando o evento iniciar.
  - Atualizar informações em tempo real (impactos, vias interditadas).
  - Alterar status para **Encerrado**  quando o evento for concluído.

---

### **2. Ativo**
- **Descrição**:  
  Indica que o evento está em andamento e seus impactos na mobilidade estão sendo monitorados.  
- **Uso**:  
  Ideal para eventos que causam alterações imediatas no trânsito, como protestos, obras iniciadas ou acidentes em andamento.  
- **Exemplo**:  
  Uma manifestação que iniciou às 14h, bloqueando o tráfego na Rua Central.  
- **Ações Possíveis**:  
  - Atualizar informações em tempo real (impactos, vias interditadas).  
  - Alterar status para **Encerrado** ou **Em Monitoramento** quando o evento for concluído.  

---

### **3. Encerrado**
- **Descrição**:  
  Indica que o evento foi concluído e seus impactos foram resolvidos.  
- **Uso**:  
  Aplicado após a liberação de vias ou o término do evento.  
- **Exemplo**:  
  Uma obra finalizada com todas as vias liberadas para o trânsito.  
- **Ações Possíveis**:  
  - Gerar relatórios de impacto para análise histórica.  
  - Mover para arquivamento ou relatórios mensais.  

---

### **4. Suspenso**
- **Descrição**:  
  Representa um evento temporariamente suspenso, mas que pode ser retomado futuramente.  
- **Uso**:  
  Utilizado em situações em que mudanças de planejamento ou fatores externos impactam a execução do evento.  
- **Exemplo**:  
  Uma corrida de rua adiada por condições climáticas adversas.  
- **Ações Possíveis**:  
  - Alterar status para **Em Análise** ou **Cancelado** dependendo da decisão de retomada.  

---

### **5. Cancelado**
- **Descrição**:  
  Representa eventos que não ocorrerão mais e cujas ações planejadas foram descontinuadas.  
- **Uso**:  
  Aplicado quando um evento é permanentemente interrompido.  
- **Exemplo**:  
  Um show cancelado devido a problemas de segurança pública.  
- **Ações Possíveis**:  
  - Arquivar informações para relatórios.  

---

### **6. Em Análise**
- **Descrição**:  
  Eventos reportados ou identificados, mas ainda em processo de validação e registro.  
- **Uso**:  
  Utilizado para eventos que precisam de confirmação das equipes responsáveis.  
- **Exemplo**:  
  Uma queda de árvore reportada por um cidadão, mas ainda não confirmada.  
- **Ações Possíveis**:  
  - Confirmar e alterar para **Em Monitoramento**,.  

---

### **10. Não Confirmado**
- **Descrição**:  
  Eventos reportados, mas sem confirmação oficial.  
- **Uso**:  
  Aplicado para evitar duplicidade de registros e organizar informações preliminares.  
- **Exemplo**:  
  Um alagamento reportado em redes sociais, mas ainda não verificado pelas equipes.  
- **Ações Possíveis**:  
  - Confirmar e alterar status para **Em Análise** ou excluir o registro.  

---

### **7. Em Monitoramento**
- **Descrição**:  
  Indica que o evento está sendo acompanhado de perto, seja porque está na iminência de se tornar **Ativo** ou porque acabou de ser encerrado, mas requer vigilância devido a potenciais impactos.  
- **Uso**:  
  Ideal para eventos que podem se intensificar, como chuvas fortes que podem evoluir para alagamentos, ou para eventos encerrados que ainda precisam de acompanhamento, como tráfego lento residual.  
- **Exemplo**:  
  Uma tempestade detectada em radar, monitorada para possíveis impactos no trânsito.  
- **Ações Possíveis**:  
  - Alterar status para **Ativo** caso o evento ocorra.  
  - Alterar status para **Suspenso** caso o evento for temporariamente suspenso.
  - Alterar status para **Cancelado**  caso o evento seja descontinuado.  

---

## **Fluxo de Alteração de Status**
1. **Criação do Evento**:
   - Os eventos podem começar com status como **Planejado**, **Em Análise**, ou **Ativo**.
2. **Ativação do Evento**:
   - Eventos com status como **Planejado** deverão passar para **Em Monitoramento** e então podem passar para **Ativo**.  
   - Eventos com status como **Em Análise** e **Em Monitoramento** podem passar para **Ativo**.
3. **Conclusão ou Cancelamento**:
   - Eventos com status como **Planejado** deverão passar para **Em Monitoramento** e então podem passar para **Suspenso** ou **Cancelado**.
   - Eventos com status como **Ativo** devem passar para **Encerrado** .
   - Eventos com status como **Suspenso** podem passar para **Cancelado**.
   - Eventos com status como **Em Análise** podem passar para **Não Confirmado**.
   - Eventos com status como **Em Monitoramento** podem passar para **Suspenso** ou **Cancelado**.
4. **Reintegração do Evento**:
    - Eventos com status como **Suspenso** podem passar para **Em Análise**.
    - Eventos com status como **Não Confirmado** podem passar para **Em Análise**.

---

## **Considerações Finais**
Os status dos eventos garantem uma visão clara do progresso e impacto de cada evento registrado no UMMS. Eles ajudam a priorizar ações e a manter todas as partes interessadas informadas sobre a situação atual da mobilidade urbana.  

**Sugestões adicionais ou alterações podem ser discutidas em novas reuniões de requisitos ou análise de processos.**
