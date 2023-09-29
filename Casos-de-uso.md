# Casos de Uso Completo

###  Notificar
  * **Pré-Requisito:** Tarefa precisa ter sido adicionada

*  **Ator principal:** Sistema

 * **Interessados:** Usuários que desejam receber informações sobre as tarefas sem ter que entrar no aplicativo 
 
 **Garantia de sucesso:** O aplicativo enviará alertas quando a tarefa estiver pendente e notificará quando quando uma tarefa for concluída. 

 * **Fluxo Principal:**

    o aplicativo notifica que a tarefa está próxima de seu tempo expirar:

      * Informa quanto tempo falta para concluir a tarefa
      * Informa quando passou até resolver a tarefa 
     
    Caso as notificações tenham sido desativadas: 
      * O usuário terá que entrar no aplicativo para ter informações sobre as tarefas.
    
    Caso a tarefa tenha sido concluída:
      * O aplicativo notificará que determinado usuário concluiu uma determinada tarefa.


***

### Divisão de Tarefas 

* **Pré-Requisito:** Estar em uma organização.

* **Ator Principal:** Usuário.

* **Interessados:**
Usuários que desejam trabalhar coletivamente.

* **Garantia de sucesso:** O usuário irá atribuir a outros usuários de uma organização as atividades.

* **Fluxo Principal:**
   Um usuário cadastra uma atividade em uma organização e seleciona outros usuários que irão participar da atividade selecionada. 
* **Fluxo Alternativo:**

    Um usuário cadastra uma atividade em uma organização e não seleciona nenhum usuário para realiza-la, desta forma qualquer participante de uma organização pode pegar a tarefa para realizar. 

***

### Configurar Conta
* **Pré-Requisito:** o usuário precisa ser adicionado

* **Ator Principal:** Usuário

* **Garantia de Sucesso:** O usuário deve cadastrar todas as suas informações
* **Fluxo Principal:**

     **Dados pessoais:**
    * Nome completo
    * Data de nascimento
        
  **Informações de login:**

    * Usuário 
    * E-mail 
    * Senha

   **Dados Bancários:** 
O usuário deve informar seu dados bancários para poder pagar ou receber quando comprar ou vender uma tarefa. tais como:
  * Chave Pix 
  * Dados para transferências

***

   ### Métodos de Pagamento

* **Pré-Requisito:** Estar em uma organização.

* **Ator Principal:** Sistema.

* **Interessados:**
Usuários que desejam vender suas atividades.

* **Garantia de sucesso:** Realização de pagamentos pela alteração na atividade. 

* **Fluxo Principal:**

    Um usuário expressa a sua vontade de não realizar a atividade, e seleciona que gostaria de vender a sua atividade para outra pessoa de sua organização, ele então conversa com um segundo usuário que escolher e negocia a venda de sua atividade e, uma vez vendido, a tarefa é atribuída para este segundo usuário e a tarefa deixará de aparecer para o usuário original da tarefa.



# Casos de Uso Informal

###  Descrição Créditos:
* Este caso de uso descreve como um usuário doméstico utiliza um sistema de gerenciamento de tarefas de casa que inclui um sistema de créditos e a opção de restaurar tarefas excluídas. Cada usuário começa com 6 créditos, e ao completar uma tarefa, ganha automaticamente 1 crédito, restaurando seu saldo para 6. Além disso, o usuário pode restaurar tarefas excluídas, se necessário.

###  Criar uma organização: 
* Criar uma organização consistem em criar um espaço virtual onde as pessoas que estejam em um mesmo ambiente físico possam colaborar entre si, realizando o cadastro de tarefas, notificações de conclusão, expiração, adiamento ou cancelamento das atividades

### Pontos de Extensão: 
* Este caso de uso pode ser estendido para incluir recursos adicionais, como a compra de créditos adicionais, a definição de recompensas por acumular créditos ou a competição amigável com outros usuários para ver quem acumula mais créditos

###  Restaurar tarefas excluídas: 
* Usuário percebe que uma tarefa importante foi acidentalmente excluída. Ele acessa a opção de "Tarefas Excluídas" ou "Lixeira" no sistema, em seguida o sistema exibe uma lista das tarefas excluídas anteriormente, o usuário seleciona a tarefa que deseja restaurar.


# Casos de Uso Resumido


###  **Conclusão de tarefa**
  * Selecione a tarefa na tela de rastreamento e clique em Concluída
  * As tarefas marcadas como concluídas irão para o histórico do usuário
###  **Remover uma Tarefa**
 * Selecione uma tarefa na tela de rastreamento e clique em remover
 * As tarefas selecionadas são removidas automaticamente sem ir para o histórico do usuário 

###  **Adicionar Tarefa**
  * Adicionar Tarefas com seus respectivos colaboradores.
  * Modificação de Colaboradores.
  * Marcar como concluída para adicionar a nova tarefa.
  * Incluir mais de um colaborador para uma determinada Tarefa.
  * Modificação de Horário de Tarefa.
    
### **Trocar Usuário Pendente (quando o usuário comprar ou vender uma tarefa)**
  * Modificar Colaborador e ser ressarcido.
  * Troca e venda de Tarefas(Métodos de pagamento).
  * Selecionar o Método de pagamento.
  * Trocar tarefa com outro usuário.
  









