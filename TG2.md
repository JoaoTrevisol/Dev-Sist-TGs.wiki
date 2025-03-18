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


![diagrama_de_dominio](https://github.com/user-attachments/assets/200f892c-0b54-4d81-ac3d-e8e11a384892)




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


## 📌Prototipação de telas:

### Nesta tela o corretor insere suas credenciais (login, senha) para acessar o sistema, garantindo a segurança e evitando possíveis vazamento de dados:

![image](https://github.com/user-attachments/assets/4e980a91-fca0-4578-8437-4df5ddd100f4)

### Após fazer o login, o usuário tem acesso as funções do sistema, garantindo uma boa navegação para o usuário e uma boa acessibilidade as ferramentas do sistema:

![image](https://github.com/user-attachments/assets/84542e7e-89a6-48a3-b27e-fe569004762d)

### A primeira função CADASTRAR IMÓVEL, tem como objetivo permitir que o corretor cadastre o imóvel desejado, inserindo dados como endereç

![image](https://github.com/user-attachments/assets/7b644f3c-fb12-42e3-8e22-321b18c1475e)

![image](https://github.com/user-attachments/assets/c5bee32c-aac1-4c5a-97c4-a211784851f1)

![image](https://github.com/user-attachments/assets/a1e3d005-efe6-42b6-883f-28b01d06d266)

![image](https://github.com/user-attachments/assets/a8be3c44-cbe7-4b29-80f3-d19feb0b0010)

![image](https://github.com/user-attachments/assets/918caaf4-4396-432c-97eb-9637570719cc)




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



