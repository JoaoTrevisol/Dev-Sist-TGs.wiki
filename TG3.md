# TG3 - Levantamento e especificação de requisitos:

# 📌 1. Compreensão do Problema

## Principal objetivo do projeto

- O setor imobiliário enfrenta desafios como a falta de transparência nas informações, dificuldades na gestão de clientes e processos de negociação demorados. Há uma oportunidade de melhorar a intermediação entre corretores, clientes e imobiliárias por meio de um sistema integrado que otimize esses processos.


## Quais problemas ele precisa resolver?

- facilitar a comunicação cliente/vendedor e automatizar processos que podem aumentar a produtividade dos corretores e a satisfação dos clientes.

## Usuários e suas necessidades

- Clientes: Buscam imóveis com informações claras, processo rápido e fácil comunicação.

- Usuários: Corretores de imóveis que precisam gerenciar clientes, anúncios e negociações de forma eficiente.

### Envolvidos/Impactados:
             
- Proprietários → Querem mais visibilidade e agilidade na venda/locação.

- Administradores do Sistema → Devem manter a plataforma funcionando e segura.

- Bancos/Financeiras → Podem oferecer simulações de financiamento e serviços integrados.


# 📌  2. Identificação dos Requisitos Funcionais (O que o sistema deve fazer)

## Quais são as principais funcionalidades?

- O software será uma plataforma web e mobile para administrar clientes e imóveis, oferecendo recursos como **cadastro de imóveis**, **gestão de leads**, **agendamento de visitas**, **automação de propostas** e **integração com sites de anúncios**.

## Como os dados serão processados e exibidos?

### Processamento de Dados:

- Cadastro de Imóveis: Os dados dos imóveis (como preço, localização, características) serão armazenados em um banco de dados centralizado.

- Gestão de Leads: Os dados dos clientes (nome, CPF, contato) serão organizados e classificados automaticamente.

- Agendamento de Visitas: O sistema permitirá a inserção de horários e informações das visitas, sincronizando com o calendário dos corretores.

- Automação de Propostas: O sistema gerará propostas personalizadas automaticamente com base nas preferências e históricos dos clientes.

- Integração com Plataformas de Anúncio: As informações dos imóveis serão automaticamente sincronizadas com plataformas externas, mantendo os anúncios atualizados.


### Exibição de Dados:

- Interface Web e Mobile: O usuário visualizará as informações de forma clara e organizada, com filtros de busca para facilitar a localização de imóveis.

- Dashboards para Corretores/Imobiliárias: Relatórios e estatísticas de performance estarão disponíveis para uma análise rápida ou mais aprofundadas.

- Notificações: Alertas para novos leads, agendamentos e propostas serão exibidos em tempo real para facilitar a comunicação.

# 📌  3. Requisitos Não Funcionais (Como o sistema deve se comportar)

## Performance:

- O sistema deve ser capaz de processar e exibir informações rapidamente, mesmo com grande volume de dados (imóveis, leads, visitas, etc.).

- A busca e filtragem de imóveis devem ser ágeis, com resposta rápida, independentemente da quantidade de registros.

## Usabilidade:

- O sistema deve ter uma interface intuitiva, fácil de usar, tanto para corretores quanto para clientes.

- O design deve ser responsivo, proporcionando uma boa experiência em dispositivos móveis e desktop.

- Funcionalidades como cadastro de imóveis e agendamento de visitas devem ser simples e diretas.

## Segurança:

- Dados dos usuários, clientes e imóveis devem ser armazenados e transmitidos de forma segura, com criptografia para proteger informações privadas.

- Acesso ao sistema deve ser controlado com autenticação de login e senha, juntamente com registros de entrada no sistema.

## Escalabilidade:

- O sistema deve ser capaz de lidar com o aumento de usuários e dados sem perder desempenho.

- Deve ser projetado para fácil expansão, permitindo a adição de novas funcionalidades ou integrações no futuro.

## Compatibilidade:

- O sistema deve ser compatível com os principais navegadores (Chrome, Firefox, Safari, etc.) e dispositivos móveis (iOS, Android).

- As integrações com plataformas de anúncios externas devem ser compatíveis com suas APIs.