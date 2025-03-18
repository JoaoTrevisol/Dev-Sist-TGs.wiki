# 📌 Modelagem de Domínio do Sistema de Gestão Imobiliária

## 📖 Introdução

Este repositório contém a modelagem de domínio para um Sistema de Gestão Imobiliária, visando otimizar a intermediação entre corretores, clientes e imobiliárias. A modelagem foi realizada combinando **padrões de análise** e **levantamento de casos de uso** para garantir um sistema bem estruturado e eficiente.

## 📌 Modelagem com Padrões de Análise

### A modelagem baseou-se em dois padrões de análise principais:

**Lista de Categorias**: Utilizada para identificar as principais classes do sistema, agrupando-as em categorias como:

       - Entidades Principais: Imóvel, Cliente, Corretor.

       - Processos: Cadastro, Agendamento.

       - Serviços: Gerenciamento de Leads, Automação de Propostas.

**Modelo de Responsabilidade**: Definiu as funções de cada entidade no sistema. Exemplo:

       - Corretores → Responsáveis pelo cadastro e gerenciamento de imóveis.

       - Clientes → Podem buscar imóveis, agendar visitas e enviar propostas.

## 📌 Modelagem Baseada em Casos de Uso

### A modelagem foi refinada a partir dos seguintes casos de uso:

       - Cadastrar Imóvel → Define os atributos e validações.

       - Gerenciar Leads → Relaciona Cliente, Lead e Corretor.

       - Agendar Visitas → Conecta Cliente, Corretor e Imóvel.

       - Enviar Propostas → Registra interações entre Cliente e Corretor para negociações.

## 📌 Modelo Conceitual UML

### O modelo UML de classes inclui os seguintes relacionamentos:

       - Um corretor pode cadastrar vários imóveis.

       - Um imóvel pode ter múltiplas visitas agendadas.

       - Um cliente pode enviar várias propostas para diferentes imóveis.

       - Um administrador gerencia diversos corretores.

       - Um imóvel pode estar associado a diversas plataformas de anúncio.


![image](https://github.com/user-attachments/assets/d769f5e3-2519-4e13-8149-d79fb32fb2d0)


## 📌 Descrição de Modificações e Justificativas

### Durante o processo de modelagem, algumas modificações foram realizadas para melhorar a estrutura e garantir um melhor alinhamento com os requisitos do sistema:


- Relacionamento entre Cliente, Lead e Corretor → Inicialmente, Leads eram tratados apenas como registros simples. No entanto, foi necessário adicionar um vínculo explícito entre Clientes e Leads para rastrear melhor as interações e o nível de interesse.


- Reelaboração da entidade Proposta → No início, Propostas estavam diretamente associadas a um imóvel. Após a análise dos casos de uso, percebeu-se que deveriam ser ligadas a um Cliente e um Corretor, permitindo um histórico mais detalhado de negociações.


- Aprimoramento do modelo de Agendamento → Originalmente, o agendamento de visitas não considerava sobreposição de horários. Foi adicionada uma validação para evitar conflitos e garantir uma experiência mais fluida para clientes e corretores.


## 📌 Relacionamento com Critérios de Qualidade

### A modelagem foi estruturada considerando os principais critérios de qualidade do sistema:


- Usabilidade → A separação clara de responsabilidades entre entidades permite um design mais intuitivo para os usuários finais, facilitando a navegação e a interação com o sistema.


- Segurança → A modelagem garante que informações sensíveis, como propostas e dados de clientes, estejam organizadas corretamente, possibilitando a implementação de camadas de segurança, como autenticação e controle de acesso.


- Escalabilidade → A estrutura modular do domínio facilita a adição de novas funcionalidades, como integração com mais plataformas de anúncio ou novos métodos de pagamento.


- Performance → O refinamento dos relacionamentos e processos ajuda a otimizar as consultas ao banco de dados, reduzindo o tempo de resposta do sistema.



## 📌Prototipação: 

![image](https://github.com/user-attachments/assets/d2482a96-60ab-42b1-9ab6-ff9ca271eacf)

![image](https://github.com/user-attachments/assets/06f2ba4d-c533-4d3c-9ae6-a44e294112b5)

![image](https://github.com/user-attachments/assets/4da5e4a3-e76b-4cc6-8287-7e0e627ed343)

![image](https://github.com/user-attachments/assets/cb5b8019-3575-4a75-9369-97a8c08ea59a)

![image](https://github.com/user-attachments/assets/02d146eb-d254-400b-9f6e-e36ace55ef5a)

![image](https://github.com/user-attachments/assets/982ec6b9-bae9-44d2-ade7-c26136bb3274)

![image](https://github.com/user-attachments/assets/833c7b4d-3c97-4686-9e39-0c852bc3bcde)




## 🚀 Conclusão

### A modelagem de domínio foi elaborada combinando:

✅ Padrões de Análise (Lista de Categorias e Modelo de Responsabilidade)

✅ Casos de Uso para identificar fluxos do sistema.

✅ Refinamentos Baseados em Boas Práticas para garantir escalabilidade.



### Integrantes do grupo:

- Joao Trevisol Pisaneschi; 10277893

- Fernando Lacava Olival Rodrigues; 10438026

- Rafael Trindade Dal Maso; 10431850

- Matheus Fernandes; 10435788

- Henrique Totti Ulbricht Lapa; 10436584



