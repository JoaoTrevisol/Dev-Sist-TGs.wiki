# TG1 - Cenário de negócio, concepção do sistema e modelo de caso de uso:

## Cenário de negócio / Concepção:

### 1. Problema ou oportunidade percebida: 
- O mercado imobiliário enfrenta desafios com a falta de transparência nas informações, dificuldade na gestão de clientes e processos demorados de negociação. Há uma oportunidade de otimizar a intermediação entre corretores, clientes e imobiliárias por meio de um sistema integrado.****

### 2. Razão ou justificativa para esta demanda: 
- A digitalização do setor imobiliário tem sido crescente, mas ainda há ineficiências. Um sistema que centralize informações de imóveis, facilite comunicação e automatize processos pode aumentar a produtividade dos corretores e a satisfação dos clientes.

### 3. Descrição sucinta do produto de software: 
- O software será um sistema web e mobile para gestão de clientes e imóveis, com funcionalidades como cadastro de imóveis, gerenciamento de leads, agendamento de visitas, automação de propostas e integração com plataformas de anúncio.

### 4. Clientes, usuários e envolvidos:

- Clientes: Corretores autônomos, imobiliárias e clientes finais interessados em comprar, vender ou alugar imóveis.

- Usuários: Corretores de imóveis, administradores de imobiliárias e clientes.

- Envolvidos/Impactados: Desenvolvedores, investidores, plataformas de anúncio de imóveis e órgãos reguladores do setor.

### 5. Principais critérios de qualidade:

- Usabilidade: Interface intuitiva e responsiva.

- Segurança: Proteção de dados sensíveis e autenticação segura.

- Disponibilidade: Alta taxa de uptime para garantir acessibilidade contínua.

- Performance: Tempo de resposta rápido e otimização de consultas.

- Escalabilidade: Capacidade de crescimento conforme aumento do número de usuários.

## Modelo de casos de uso:

### Casos de Uso de Negócio por Ator:

- Corretores de Imóveis:

1. Cadastrar imóvel – Inserir informações detalhadas sobre um imóvel, incluindo fotos, descrição e preço.

2. Gerenciar leads – Acompanhar e organizar potenciais clientes interessados nos imóveis.

3. Agendar visitas – Marcar e gerenciar visitas aos imóveis, com notificações automáticas.

4. Automação de propostas – Criar, enviar e acompanhar propostas para clientes e imobiliárias.

5. Integrar anúncios – Publicar imóveis automaticamente em plataformas de terceiros.

- Administradores de Imobiliárias: 

1. Gerenciar corretores – Controlar o acesso e as atividades dos corretores cadastrados.

2. Monitorar desempenho – Visualizar métricas e relatórios sobre conversão de leads e vendas.

3. Gerenciar imóveis – Atualizar status e preços dos imóveis no sistema.

- Clientes:

1. Buscar imóveis – Filtrar e visualizar imóveis disponíveis conforme preferências.

2. Solicitar visita – Agendar visitas diretamente pelo sistema.

3. Enviar propostas – Formalizar propostas de compra ou locação.

### Descrever os casos de uso de forma resumida:

Corretor de Imóveis: 

-- Cadastrar imóvel: 

- O corretor preenche um formulário com informações detalhadas do imóvel e faz upload de fotos. O sistema valida os dados, salva o cadastro e disponibiliza o imóvel para consultas e publicação em plataformas de anúncio.

2. Gerenciar leads: 

- O corretor visualiza e organiza os contatos de clientes interessados em imóveis. O sistema exibe uma lista de leads, permite adicionar observações e classificar os interessados por nível de interesse.

3. Agendar visitas:

- O corretor agenda uma visita para um cliente interessado em um imóvel. O sistema confirma a disponibilidade do horário, agenda a visita e envia notificações automáticas para o corretor e o cliente.

4. Automação de propostas:

- O corretor cria uma proposta de compra ou locação e envia ao cliente. O sistema gera um documento digital, registra a proposta e permite ao cliente visualizar e aceitar/rejeitar a oferta.

5. Integrar anúncios:

- O corretor seleciona um imóvel e escolhe as plataformas onde deseja publicá-lo. O sistema conecta-se às plataformas de anúncios e publica automaticamente o imóvel, atualizando status e informações conforme necessário.


### Descrever 1 caso de uso crítico/mais importante do sistema de forma completa:

### Agendar Visita:

1. Nome do Caso de Uso:
Agendar Visita

2. Atores Envolvidos:
- Cliente (Solicita a visita)
- Corretor (Confirma ou sugere novo horário)
- Sistema de Gestão Imobiliária (Gerencia o agendamento e envia notificações)
3. Descrição:
- O cliente seleciona um imóvel disponível e solicita uma visita informando sua disponibilidade. O corretor recebe a solicitação e pode confirmar ou sugerir um novo horário. O sistema notifica ambas as partes sobre o agendamento e registra o compromisso no calendário.

## Diagrama de caso de uso UML

![image](https://github.com/user-attachments/assets/b7f863a1-565c-416a-b2ac-6dc9ed616ccd)



### Integrantes do grupo:
- Joao Trevisol Pisaneschi; 10277893

- Fernando Lacava Olival Rodrigues; 10438026

- Rafael Trindade Dal Maso; 10431850

- Matheus Fernandes; 10435788

- Henrique Totti Ulbricht Lapa; 10436584



