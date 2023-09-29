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
### Divisão de Tarefas 

* **Pré-Requisito:** Estar em uma organização.

* **Ator Principal:** Usuário.

* **Interessados:**
Usuários que desejam trabalhar coletivamente em prol de um bem maior.

* **Garantia de sucesso:** O aplicativo irá indicar a seus usuários o que eles devem fazer para que eles consigam dividir suas tarefas igualmente sem nenhum problema maior comitente.

* **Fluxo Principal:**

    O sistema recebe atualização de atividade ou de usuário.
    O servidor de atualização de tarefas  contata o servidor de conclusão de tarefas, para que assim possa incluir tarefas já concluídas.
    O servidor da conclusão de tarefas retorna a posição atualizada ao servidor de tarefas concluídas.
    O sistema atualiza todas as notificações de conclusão e vai para o histórico de tarefas concluídas.
* **Fluxo Alternativo:**

    O Servidor da tarefa pode colocar outros usuários como secundárias para a que os mesmo concluam as tarefa, na forma que receberam 
    pagamento após conclusão da tarefa
    O Servidor de Pagamentos pode incluir todos os métodos possíveis de pagamento, incluindo a troca de tarefas como um deles.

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

   ### Métodos de Pagamento

* **Pré-Requisito:** Adicionar formas de Pagamento.

* **Ator Principal:** Sistema.

* **Interessados:**
Usuários que desejam trabalhar a mais e receber pelo serviço prestado.

* **Garantia de sucesso:** O aplicativo iŕá indicar tarefas aos usuários que queiram trabalhar mais e  recebendo pagamento por fazer uma tarefa que não é sua.

* **Fluxo Principal:**

    * O sistema recebe atualização de atividade que o usuário não deseja concluir.
    * O sistema recebe atualização de formas de pagamento que o usuário deseja incluir.
    * O servidor de atualização de tarefas  contata o servidor de conclusão de tarefas, para que assim possa incluir tarefas já concluídas.
    * O servidor da conclusão de tarefas retorna a posição atualizada ao servidor de tarefas concluídas, mas com o nome do usuário que se 
       colocou para fazer a tarefa. Para que assim o mesmo receba pelo serviço prestado.
    * O sistema atualiza todas as notificações de conclusão e vai para o histórico de tarefas concluídas.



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
  









