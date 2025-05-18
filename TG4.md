# TG4 - Modelos de interação com aplicação de padrões GRASP

![image](https://github.com/user-attachments/assets/3251d475-8242-4ae5-b7f5-0f196be77996)


# Aplicação dos Padrões GRASP

### Os padrões GRASP (General Responsibility Assignment Software Patterns) foram aplicados para distribuir adequadamente as responsabilidades entre os objetos do sistema. Abaixo, estão os padrões utilizados:

### ✅ Controller (Controlador)

Classe: Sistema Imóvel

     -Responsável por receber as requisições do Cliente, orquestrar o processo de busca e solicitação de visita, e repassar as tarefas aos objetos 
     apropriados (Corretor, Imóvel, Visita).

     -Justificativa: Esse padrão foi aplicado para centralizar o controle do fluxo de eventos do caso de uso, evitando que o Cliente interaja diretamente 
     com diversos objetos do sistema.

### ✅ Creator (Criador)

Classe: Sistema Imóvel cria a Visita

     -Ao receber a confirmação da disponibilidade pelo Corretor, o Sistema cria a instância de Visita.

     -Justificativa: O Creator recomenda que um objeto crie outro quando ele possui os dados necessários ou já utiliza intensamente o novo objeto — o que 
     é o caso do Sistema Imóvel.

### ✅ Information Expert (Especialista da Informação)

Classe:

 Sistema Imóvel → responsável por consultar imóveis.   
        Corretor → responsável por verificar disponibilidade e registrar a visita.

     -Justificativa: Cada objeto foi encarregado de tarefas para as quais ele tem os dados e o conhecimento necessário, promovendo um design lógico e 
     coeso.

### ✅ Low Coupling (Baixo Acoplamento)

Classe Aplicada: Entre Cliente, Sistema Imóvel e Corretor

     -O Cliente interage apenas com o Sistema, que repassa as requisições aos outros objetos.

     -Justificativa: Isso reduz dependências diretas entre objetos e facilita a manutenção do sistema.

### ✅ High Cohesion (Alta Coesão)

Classe Aplicada: Todas

     -Cada classe tem uma responsabilidade bem definida, sem sobreposição.

     -Justificativa: Isso torna o sistema mais compreensível e mais fácil de evoluir.



# Descrição e Justificativa da Aplicação dos Padrões

## A aplicação dos padrões GRASP neste sistema permitiu organizar a estrutura de forma clara e escalável:

- O Sistema Imóvel atua como um controller central, gerenciando todas as interações entre cliente, corretor e imóveis.

- O padrão Creator foi aplicado quando o sistema criou a Visita, já que ele detinha as informações necessárias (imóvel e confirmação de disponibilidade).

- Com Information Expert, cada objeto realiza tarefas sobre as quais possui informação (consultar imóveis, verificar disponibilidade, registrar visita).

- A separação entre Cliente, Sistema e Corretor garante baixo acoplamento, já que cada um depende minimamente dos outros.

- Com alta coesão, cada classe faz exatamente o que se espera dela, o que favorece clareza, manutenção e futuras expansões no sistema.



### Integrantes do grupo:

- Joao Trevisol Pisaneschi; 10277893

- Fernando Lacava Olival Rodrigues; 10438026

- Rafael Trindade Dal Maso; 10431850

- Matheus Fernandes; 10435788

- Henrique Totti Ulbricht Lapa; 10436584


