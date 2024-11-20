Bem-vindo(a) à seção de contribuição do **Urban Mobility Management System (UMMS)**! Aqui você encontrará todas as orientações necessárias para colaborar com o projeto de forma organizada e eficiente.

---

## **Como Contribuir**

### 1. **Faça um Fork do Repositório**
Crie uma cópia do repositório principal na sua conta do GitHub. Isso permitirá que você trabalhe nas suas alterações sem afetar diretamente o código principal.

### 2. **Clone o Repositório**
Depois de realizar o fork, clone o repositório para sua máquina local:
```bash
git clone https://github.com/seu-usuario/umms.git
```
### 3. **Crie uma Nova Branch**
Adote uma estratégia de branch baseada em funcionalidade ou correção. Use um nome descritivo, como:
```bash
git checkout -b feature/nome-da-funcionalidade
```
ou para correções:
```bash
git checkout -b fix/nome-do-bug
```

### 4. **Implemente Suas Alterações**
Siga as boas práticas de código, escreva comentários claros e mantenha o código o mais limpo possível. Caso esteja criando novos recursos, escreva testes automatizados para validar seu código.

### 5. **Faça Commits com Mensagens Claras**
Certifique-se de que suas mensagens de commit sejam descritivas e sigam o padrão:
```bash
<tipo>: <resumo curto>
Descrição detalhada (se necessário).
```
Exemplos:
* feat: adicionar endpoint para criação de eventos programados
* fix: corrigir erro de validação em eventos não programados
* docs: atualizar documentação da API

### 6. **Sincronize com o Repositório Principal**
Antes de enviar suas alterações, atualize sua branch local com as alterações mais recentes do repositório principal:
```bash
git fetch origin
git merge origin/main
```

### 7. **Envie Suas Alterações**
Envie sua branch para o repositório remoto:
```bash
git push origin feature/nome-da-funcionalidade
```

### 8. **Crie um Pull Request**
Acesse o repositório no GitHub e crie um Pull Request (PR) para que sua contribuição seja analisada. Descreva suas alterações de forma clara e adicione qualquer informação adicional necessária.

___
## **Boas Práticas**
* Código Limpo: Escreva código legível e modular. Siga os princípios DRY e SOLID.
* Testes: Adicione testes unitários e de integração para qualquer nova funcionalidade ou correção.
* Documentação: Atualize a documentação correspondente, seja na Wiki ou nos arquivos de código.
* Respeito à Arquitetura: Certifique-se de que suas alterações estão alinhadas com a arquitetura do sistema.
* Discussão: Antes de implementar mudanças grandes, abra uma discussão na aba Issues para alinhamento.

___
## **Estrutura do Projeto**
Certifique-se de compreender a estrutura do projeto antes de realizar contribuições. O repositório é organizado em uma arquitetura de microsserviços com os seguintes diretórios principais:
* /event-service: Microsserviço responsável pela gestão de eventos.
* /config-server: Servidor de configuração para centralizar propriedades.
* /discovery-server: Servidor de descoberta para registro de serviços.
Consulte a seção [Arquitetura](https://github.com/FellipeToledo/Urban-Mobility-Management-System/wiki/Arquitetura) para mais informações.

___
## **Fluxo de Revisão**
1. Após a submissão do PR, ele será analisado pela equipe do projeto.
2. Feedback será fornecido se ajustes forem necessários.
3. Quando aprovado, o PR será mesclado à branch principal.

___
## **Agradecimentos**
Agradecemos sua contribuição para o Urban Mobility Management System (UMMS). Sua ajuda é essencial para tornar este projeto um sucesso e impactar positivamente a mobilidade urbana.

Se tiver dúvidas, entre em contato através da aba Issues ou envie um e-mail para equipe@umms.com.


