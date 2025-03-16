# TG1 - Cenário de negócio, concepção do sistema e modelo de caso de uso:

## 💼 Cenário de negócio / Concepção:

###  1️⃣ Problema ou oportunidade percebida: 
- O mercado imobiliário enfrenta desafios com a falta de transparência nas informações, dificuldade na gestão de clientes e processos demorados de negociação. Há uma oportunidade de otimizar a intermediação entre corretores, clientes e imobiliárias por meio de um sistema integrado.****

### 2️⃣ Razão ou justificativa para esta demanda: 
- A digitalização do setor imobiliário tem sido crescente, mas ainda há ineficiências. Um sistema que centralize informações de imóveis, facilite comunicação e automatize processos pode aumentar a produtividade dos corretores e a satisfação dos clientes.

### 3️⃣ Descrição sucinta do produto de software: 
- O software será um sistema web e mobile para gestão de clientes e imóveis, com funcionalidades como cadastro de imóveis, gerenciamento de leads, agendamento de visitas, automação de propostas e integração com plataformas de anúncio.

### 4️⃣ Clientes, usuários e envolvidos:

- Clientes: Corretores autônomos, imobiliárias e clientes finais interessados em comprar, vender ou alugar imóveis.

- Usuários: Corretores de imóveis, administradores de imobiliárias e clientes.

- Envolvidos/Impactados: Desenvolvedores, investidores, plataformas de anúncio de imóveis e órgãos reguladores do setor.

### 5️⃣ Principais critérios de qualidade:

- Usabilidade: Interface intuitiva e responsiva.

- Segurança: Proteção de dados sensíveis e autenticação segura.

- Disponibilidade: Alta taxa de uptime para garantir acessibilidade contínua.

- Performance: Tempo de resposta rápido e otimização de consultas.

- Escalabilidade: Capacidade de crescimento conforme aumento do número de usuários.

# Modelo de casos de uso:

## 📌 Sistema de Gestão Imobiliária

### 📂 Casos de Uso de Negócio por Ator

### 🏠 Corretores de Imóveis

- Cadastrar imóvel – Inserir informações detalhadas sobre um imóvel, incluindo fotos, descrição e preço.

- Gerenciar leads – Acompanhar e organizar potenciais clientes interessados nos imóveis.

- Agendar visitas – Marcar e gerenciar visitas aos imóveis, com notificações automáticas.

- Automação de propostas – Criar, enviar e acompanhar propostas para clientes e imobiliárias.

- Integrar anúncios – Publicar imóveis automaticamente em plataformas de terceiros.

### 🏢 Administradores de Imobiliárias

- Gerenciar corretores – Controlar o acesso e as atividades dos corretores cadastrados.

- Monitorar desempenho – Visualizar métricas e relatórios sobre conversão de leads e vendas.

- Gerenciar imóveis – Atualizar status e preços dos imóveis no sistema.

### 🏡 Clientes

- Buscar imóveis – Filtrar e visualizar imóveis disponíveis conforme preferências.

- Solicitar visita – Agendar visitas diretamente pelo sistema.

- Enviar propostas – Formalizar propostas de compra ou locação.



## 🔍 Descrição dos Casos de Uso

### 📌 Corretores de Imóveis

### 1️⃣ Cadastrar imóvel

- O corretor preenche um formulário com informações detalhadas do imóvel e faz upload de fotos. O sistema valida os dados, salva o cadastro e disponibiliza o imóvel para consultas e publicação em plataformas de anúncio.

### 2️⃣ Gerenciar leads

- O corretor visualiza e organiza os contatos de clientes interessados em imóveis. O sistema exibe uma lista de leads, permite adicionar observações e classificar os interessados por nível de interesse.

### 3️⃣ Agendar visitas

- O corretor agenda uma visita para um cliente interessado em um imóvel. O sistema confirma a disponibilidade do horário, agenda a visita e envia notificações automáticas para o corretor e o cliente.

### 4️⃣ Automação de propostas

- O corretor cria uma proposta de compra ou locação e envia ao cliente. O sistema gera um documento digital, registra a proposta e permite ao cliente visualizar e aceitar/rejeitar a oferta.

### 5️⃣ Integrar anúncios

- O corretor seleciona um imóvel e escolhe as plataformas onde deseja publicá-lo. O sistema conecta-se às plataformas de anúncios e publica automaticamente o imóvel, atualizando status e informações conforme necessário.

### 📌 Clientes

### 1️⃣ Buscar imóveis

- O cliente pesquisa imóveis aplicando filtros como: localização, preço e tipo de imóvel. O sistema exibe uma lista de imóveis compatíveis com os critérios de busca e permite visualizar detalhes e fotos.

### 2️⃣ Solicitar visita

- O cliente escolhe um imóvel e agenda uma visita pelo sistema. O sistema verifica a disponibilidade, agenda a visita e envia confirmações ao cliente e ao corretor.

### 3️⃣ Enviar propostas

- O cliente faz uma oferta de compra ou locação para um imóvel desejado. O sistema registra a proposta e notifica o corretor responsável, permitindo negociações e alterações.

### 📌 Administradores de Imobiliárias

### 1️⃣ Gerenciar corretores

- O administrador adiciona, remove ou edita perfis de corretores dentro do sistema. O sistema atualiza as permissões de acesso e mantém um registro das alterações feitas.

### 2️⃣ Monitorar desempenho

- O administrador acessa relatórios e estatísticas de conversão de leads e vendas. O sistema exibe gráficos e métricas sobre o desempenho dos corretores, imóveis mais visualizados e tempo médio de fechamento de negócios.

### 3️⃣ Gerenciar imóveis

- O administrador edita informações, remove ou altera o status dos imóveis cadastrados. O sistema atualiza os dados do imóvel e reflete as alterações em todas as plataformas integradas.


## 🚀 Caso de Uso Crítico

### 📝 Nome: Cadastrar Imóvel

### Ator Principal: Corretor de Imóveis

- Descrição: O corretor registra um novo imóvel no sistema, preenchendo informações como localização, valor, descrição, fotos e condições de venda/aluguel.

### 🔄 Fluxo Principal

1.  O corretor acessa o sistema e seleciona a opção Cadastrar Imóvel.

2.  O sistema exibe a tela de cadastro com campos obrigatórios e opcionais, além da opção de upload de imagens.

3.  O sistema apresenta um formulário para preenchimento das informações do imóvel.

4.  O corretor insere os dados obrigatórios (endereço, valor, tipo do imóvel, descrição).

5.  O sistema valida se os campos obrigatórios foram preenchidos corretamente. Se houver erros, exibe mensagens indicando os campos que precisam ser corrigidos.

6.  O corretor faz o upload das imagens do imóvel.

7.  O sistema verifica a compatibilidade dos arquivos (formato e tamanho), armazena as imagens e exibe miniaturas para visualização.

8.  O sistema realiza validações finais e salva o cadastro do imóvel.

9.  O imóvel fica disponível para consulta e publicação em plataformas integradas.

### 🔄 Fluxos Alternativos

- Erro no preenchimento: Se o corretor deixar campos obrigatórios em branco, o sistema exibe mensagens de erro.

- Falha no upload de imagens: Se houver erro no envio das fotos, o sistema permite tentar novamente.

### ✅ Pré-condições

- O corretor precisa estar autenticado no sistema.

### 🎯 Pós-condições

- O imóvel estará disponível no sistema para gestão e divulgação.


## Diagrama de caso de uso UML

![image](https://github.com/user-attachments/assets/2f4ee774-f426-427e-93f2-7bb338758220)

Link do Lucidchart onde desenvolvemos o diagrama:

(https://lucid.app/lucidchart/8cdbbcb0-089a-4b79-96b0-db70bf2db58b/edit?viewport_loc=-179%2C-7%2C2651%2C1343%2C0_0&invitationId=inv_691b1295-a36e-4612-8513-922368fb6952)



### Integrantes do grupo:
- Joao Trevisol Pisaneschi; 10277893

- Fernando Lacava Olival Rodrigues; 10438026

- Rafael Trindade Dal Maso; 10431850

- Matheus Fernandes; 10435788

- Henrique Totti Ulbricht Lapa; 10436584



