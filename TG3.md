# TG3 - Levantamento e especificação de requisitos:

## 1. Requisitos Funcionais descritos via Casos de Uso:

![image](https://github.com/user-attachments/assets/14108a52-7a21-4825-ab4c-3ca413aed146)


## 1.2 Detalhamento de Casos de Uso:

### RF001: Cadastrar Imóvel

● Atores: Corretor.

● Pré-condições: Corretor autenticado e verificado (RN001).

● Fluxo Principal:

     ○ Corretor acessa a opção "Cadastrar Imóvel".
     ○ Sistema exibe formulário com campos obrigatórios (preço, localização, tipo).
     ○ Corretor insere dados e faz upload de fotos (JPEG/PNG, até 10MB).
     ○ Sistema valida dados e salva o imóvel.
     ○ Imóvel é disponibilizado para busca e publicação.

● Fluxos Alternativos:

     ○ Dados inválidos: Sistema destaca campos incorretos e bloqueia o salvamento.
     ○ Falha no upload: Sistema sugere redução do tamanho das imagens.


DETALHAMENTO DE GERENCIAR LEADS VEM AQUI


### RF003: Agendar Visita:

● Atores: Corretor/Cliente.

● Pré-condições: Usuário autenticado; imóvel cadastrado.

● Fluxo Principal:

     ○ Usuário seleciona imóvel e escolhe data/hora.
     ○ Sistema verifica disponibilidade e confirma o agendamento.
     ○ Sistema envia confirmação por e-mail/SMS para ambas as partes.

● Fluxos Alternativos:

     ○ Conflito de horário: Sistema sugere alternativas disponíveis.

## 2. Requisitos Não Funcionais

### 2.1 Segurança

● RNF01: Autenticação obrigatória com senha (mínimo 8 caracteres, letras + números).

● RNF02: Autenticação em dois fatores (2FA) para administradores.

● RNF03: Criptografia AES-256 para dados sensíveis (ex.: CPF de clientes).

### 2.2 Usabilidade

● RNF04: Interface responsiva (mobile/desktop) com avaliação > 4.5/5 em testes de UX.

● RNF05: Design compatível com daltonismo (evitar combinações de vermelho/verde).

### 2.3 Desempenho

● RNF06: Tempo de resposta < 2 segundos, mesmo com 10.000 imóveis cadastrados.

● RNF07: Suporte a 50.000 usuários simultâneos sem degradação de performance.

### 2.4 Escalabilidade

● RNF08: Arquitetura modular para adição de novas funcionalidades (ex.: integração com
bancos).

### 2.5 Compatibilidade
● RNF09: Funcionalidade em Chrome, Firefox, Safari, Android 10+ e iOS 14+.

![image](https://github.com/user-attachments/assets/0dfc667d-22c2-4894-9e7f-29146b08cfb7)








