# 🚗 Teste Técnico – Desenvolvedor Flutter Júnior

## 📌 Objetivo

O objetivo deste teste é avaliar os conhecimentos práticos do(a) candidato(a) no desenvolvimento de aplicações **Flutter**, incluindo:

- Organização e arquitetura de projeto
- Gerenciamento de estado
- Persistência local de dados
- Navegação entre telas
- Boas práticas de desenvolvimento de software

---

## 📝 Descrição do Desafio

Você deverá desenvolver um aplicativo Flutter para **cadastro e gerenciamento de Apontamentos de Abastecimento de Veículos**.

O aplicativo deve funcionar **offline**, utilizando **SQLite** para persistência de dados.

---

## 🏗️ Arquitetura

### Diretrizes da Arquitetura

- Separação clara de responsabilidades
- Camadas bem definidas, como:
  - **Data** (fontes de dados, repositórios, SQLite)
  - **Domain** (modelos, regras de negócio)
  - **UI / Presentation** (widgets, telas, estado)
- Uso de **controllers / view models** para gerenciar estado e lógica
- UI reagindo apenas ao estado (sem lógica de negócio nos widgets)

---

## 📱 Funcionalidades Obrigatórias

### 1. Cadastro de Abastecimento
Cada apontamento de abastecimento deve conter, no mínimo, os seguintes campos:

- **Placa do veículo**
- **Data do abastecimento**
- **Quantidade de litros**
- **Valor total**
- **Tipo de combustível**  
  - Gasolina  
  - Etanol  
  - Diesel  
- **Observações** (opcional)

---

### 2. Listagem de Abastecimentos
- Exibir uma lista com todos os abastecimentos cadastrados
- Mostrar informações principais:
  - Placa
  - Data
  - Quantidade
  - Valor total
- Permitir clicar em um item para visualizar os detalhes

---

### 3. Edição e Exclusão
- Permitir **editar** um abastecimento existente
- Permitir **excluir** um abastecimento

---

## 🧠 Requisitos Técnicos

### Gerenciamento de Estado
Utilizar **uma das opções abaixo**:

- `ChangeNotifier` / `ValueNotifier`  
**ou**
- `MobX`

> ⚠️ A escolha deve ser justificada brevemente no README do projeto.

---

### Injeção de Dependências
Utilizar **uma das opções abaixo**:
- `Provider`  
**ou**
- `Modular`

> ⚠️ A escolha deve ser justificada brevemente no README do projeto.

---

### Persistência de Dados
- Utilizar **SQLite** para armazenamento local
- Pode ser usado:
  - `sqflite`
  - `drift`
  - outra biblioteca SQLite compatível com Flutter

---

### Navegação
- Utilizar **GoRouter** para navegação entre telas
- Rotas mínimas esperadas:
  - Lista de abastecimentos
  - Cadastro/Edição de abastecimento
  - Detalhes do abastecimento

---

## 🎨 Interface do Usuário

- Utilizar **Material Design**
- Interface simples, funcional e organizada
- Não é necessário foco em design avançado

---

## 📄 README (Obrigatório)

O projeto deve conter um arquivo `README.md` com:

- Descrição do projeto
- Instruções para rodar o app
- Tecnologias utilizadas
- Justificativa das escolhas técnicas:
  - Gerenciamento de estado
  - Arquitetura
  - Injeção de Dependência
  - Persistência de dados

---

## ✅ Critérios de Avaliação

- Organização e legibilidade do código
- Uso correto do gerenciamento de estado
- Uso adequado de injeção de dependência
- Persistência funcional com SQLite
- Navegação correta com GoRouter
- Funcionamento offline
- Boas práticas em Flutter/Dart

---

## ⭐ Diferenciais (Opcional)

- Validação de formulário
- Filtros ou ordenação na listagem
- Testes unitários ou de widget
- Tratamento de erros e estados de carregamento

---

## ⏱️ Prazo

O prazo para entrega do teste é de **4 dias** a partir do recebimento.

---

## 📦 Entrega

- Repositório Git (GitHub, GitLab ou similar)
- Projeto deve compilar e rodar sem erros

Boa sorte e bom código! 🚀

