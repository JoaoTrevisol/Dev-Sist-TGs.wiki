# 📦 TG6 – Diagrama de Pacotes do Sistema de Gestão Imobiliária
## 🧭 Introdução

Este artefato tem como finalidade apresentar a arquitetura lógica do sistema de gestão imobiliária com base na arquitetura em camadas, amplamente utilizada em sistemas corporativos. O Diagrama de Pacotes UML aqui proposto reflete as decisões de design adotadas durante o desenvolvimento e evolução do projeto, garantindo modularidade, clareza e aderência às boas práticas da Engenharia de Software.

A arquitetura em camadas foi escolhida por ser uma estrutura robusta, escalável e facilmente compreensível, e complementa os artefatos desenvolvidos nos TGs anteriores, especialmente o Diagrama de Componentes (TG5) e a aplicação dos padrões GRASP (TG4).

## 🧱 Visão Geral da Arquitetura
A estrutura do sistema está organizada em quatro camadas principais:

### 🔹 1. Camada de Apresentação (Apresentação)
É a camada de interface, responsável pela comunicação entre o usuário (cliente, corretor ou administrador) e o sistema. Ela não contém regras de negócio, apenas captura ações e apresenta resultados.

Pacotes:

- UIImovel: Tela para cadastro e edição de imóveis.

- UIVisita: Tela para agendamento, reagendamento e confirmação de visitas.

- UIProposta: Interface para envio e gestão de propostas de compra/locação.

### 🔹 2. Camada de Aplicação (Aplicação)
Contém os controladores de caso de uso. São responsáveis por coordenar o fluxo entre a interface e a lógica de negócio, orquestrando chamadas e mantendo a lógica de controle fora da UI.

Pacotes:

- ControladorImovel

- ControladorVisita

- ControladorProposta

### 🔹 3. Camada de Negócio (Negócio)
Representa as entidades centrais do domínio e as regras de negócio. Nessa camada residem os objetos ricos em comportamento e validação.

Pacotes:

- Imovel: Entidade que representa um bem disponível no sistema.

- Visita: Define as regras para agendamentos e conflitos de horário.

- Proposta: Contém lógica de cálculo de desconto, status e histórico.

- Corretor e Cliente: Modelos dos perfis de usuário no sistema.

### 🔹 4. Camada de Persistência (Persistência)
Essa camada encapsula o acesso ao banco de dados. Os DAOs são responsáveis por realizar operações como salvar, buscar, atualizar e excluir registros.

Pacotes:

- DAOImovel

- DAOVisita

- DAOProposta

- DAOCorretor

- DAOCliente

## 🎯 Racional por Trás da Arquitetura

Aspecto	Aplicação no Sistema: 

- Separação de Responsabilidades: Cada camada tem um escopo claro (UI, controle, lógica, dados).

- Baixo Acoplamento: Nenhuma camada depende diretamente de mais de uma inferior.

- Alta Coesão: Pacotes organizados por função, mantendo foco interno consistente.

- Escalabilidade: Fácil expansão com novas funcionalidades (ex: Notificações, Chat).

- Testabilidade: Possibilidade de testar camadas de forma isolada (ex: mock DAOs).

- Reuso de código: Entidades e controladores podem ser usados em novas interfaces.



## 🗂️ Justificativa do Diagrama de Pacotes
O diagrama segue o modelo de referência da arquitetura em camadas, utilizando dependências do tipo <<use>> para indicar que uma classe depende de outra. As relações são unidirecionais, o que evita acoplamentos circulares e garante uma fluidez lógica entre os módulos.

-> A interface apenas usa os controladores.

-> Os controladores usam as entidades da lógica de negócio.

-> As entidades usam os DAOs para persistência.



![image](https://github.com/user-attachments/assets/ff5bffe6-5d38-429d-96ac-f120321f0eb4)


## 🔄 Conexão com Artefatos Anteriores

- TG3	A separação entre requisitos funcionais (ex: agendar visita) e regras de negócio foi essencial para definir os pacotes.
- TG4	A aplicação de GRASP (Controller, Expert, Low Coupling) inspirou diretamente o design dos controladores e entidades.
- TG5	Os componentes definidos foram traduzidos em pacotes e organizados logicamente aqui.


## ✅ Benefícios Consolidadores do Modelo

🔐 Segurança: A lógica sensível está protegida fora da interface.

📦 Organização clara: Responsabilidades não se misturam entre as camadas.

🔁 Facilidade de manutenção: Atualizações localizadas em pacotes específicos.

🧪 Facilidade para testes automatizados em DAO, entidades e controladores.

📈 Pronto para evolução: Pode ser adaptado para uma arquitetura hexagonal ou micros serviços no futuro, se necessário.





### 👥 Integrantes do Grupo
Joao Trevisol Pisaneschi – 10277893

Fernando Lacava Olival Rodrigues – 10438026

Rafael Trindade Dal Maso – 10431850

Matheus Fernandes – 10435788

Henrique Totti Ulbricht Lapa – 10436584