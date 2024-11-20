O **Urban Mobility Management System (UMMS)** segue uma metodologia de desenvolvimento estruturada, com foco em planejamento, organização e execução eficiente. Esta seção detalha as etapas, marcos e cronograma do projeto, garantindo alinhamento com os objetivos e prazos estabelecidos.

---

## **Metodologia de Trabalho**

Adotamos um ciclo de desenvolvimento baseado nas melhores práticas de gerenciamento de projetos e engenharia de software, composto pelas seguintes etapas:

1. **Planejamento:** Definição de requisitos, objetivos e prioridades.
2. **Documentação:** Elaboração de registros detalhados sobre cada funcionalidade e componente.
3. **Desenvolvimento:** Implementação do código utilizando TDD (Test-Driven Development) como base.
4. **Testes:** Validação das funcionalidades com testes unitários, de integração e end-to-end.
5. **Implantação:** Entrega de funcionalidades para o ambiente de produção.

---

## **Cronograma de Desenvolvimento**

### **Marcos do Projeto**

1. **Configuração do Ambiente** *(Concluído)*  
   - Estruturação do repositório GitHub.
   - Configuração inicial do Spring Boot e microsserviços.  

2. **CRUD de Eventos** *(Concluído)*  
   - Implementação do serviço de gestão de eventos programados e não programados.  

3. **Gestão em Tempo Real** *(Em Progresso)*  
   - Integração com serviços externos para gerenciamento de eventos em tempo real.  
   - Atualizações automáticas de status e notificações de usuários.  

4. **Segurança** *(Em Progresso)*  
   - Implementação de autenticação e autorização utilizando Keycloak.  
   - Configuração de proteção para APIs e microsserviços.  

5. **Integração com APIs Externas** *(Futuro)*  
   - Integração com APIs de tráfego e clima.  
   - Adição de previsões e dados externos ao sistema.

6. **Relatórios e Estatísticas** *(Futuro)*  
   - Desenvolvimento de funcionalidades para geração de relatórios históricos e estatísticas de mobilidade.

---

## **Ferramentas e Tecnologias**

As ferramentas utilizadas no planejamento e execução incluem:  
- **GitHub Projects:** Organização das tarefas, acompanhamento de progresso e priorização.  
- **Spring Boot:** Desenvolvimento backend eficiente.  
- **Keycloak:** Autenticação e autorização.  
- **PostgreSQL e H2:** Gerenciamento de banco de dados.  
- **JUnit:** Criação e execução de testes automatizados.  

---

## **Estratégia de Organização**

### **Tarefas e Issues**
- Cada tarefa é rastreada por meio de *issues* no GitHub, que incluem:
  - **Descrição detalhada do problema ou funcionalidade.**
  - **Critérios de aceitação.**
  - **Vinculação a milestones e pull requests.**

### **Milestones**
As tarefas são agrupadas em *milestones*, que representam etapas do desenvolvimento.  
Exemplo:  
- **Milestone: Gestão em Tempo Real**  
  - *Issue 1:* Configurar integração com serviço de notificações.  
  - *Issue 2:* Atualizar status de eventos em tempo real.  

---

## **Processo de Revisão**

1. **Criação de Pull Requests:** Todas as alterações devem ser submetidas como PRs.  
2. **Revisão de Código:** O código será analisado para garantir conformidade com os padrões do projeto.  
3. **Testes Automatizados:** Cada PR será validado com a execução dos testes.  
4. **Aprovação e Merge:** Após aprovação, a alteração será mesclada na branch principal.

---

## **Próximos Passos**

- Finalizar a integração de eventos em tempo real.  
- Ampliar os testes automatizados para cobertura total das funcionalidades.  
- Planejar etapas futuras, como relatórios estatísticos e notificações avançadas.  

---

O planejamento será continuamente revisado para garantir alinhamento com os objetivos do projeto. Caso tenha dúvidas ou sugestões, utilize a aba *Issues* ou envie um e-mail para **equipe@umms.com**.
