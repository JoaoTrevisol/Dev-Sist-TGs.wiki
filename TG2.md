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


## 📌 Modificações e Melhorias

### Algumas otimizações foram aplicadas durante a modelagem:

      - Refinamento das categorias → Ajustes na estrutura das entidades.

      - Melhoria na responsabilidade das classes → Para alinhamento com os processos do sistema.

      - Ajuste nos relacionamentos entre Cliente, Lead e Corretor → Melhor representação do fluxo de vendas.

## 🚀 Conclusão

### A modelagem de domínio foi elaborada combinando:

✅ Padrões de Análise (Lista de Categorias e Modelo de Responsabilidade)

✅ Casos de Uso para identificar fluxos do sistema.

✅ Refinamentos Baseados em Boas Práticas para garantir escalabilidade.



