### Modelagem do Banco de Dados

## O modelo de banco de dados será apresentado em aula.

### Requisitos do Banco de Dados e Funcionalidades

### 1. Autenticação

Implementada pela tabela users, que contém os campos email e password.

Permite o login dos usuários e o acesso às áreas restritas do sistema.


### 2. CRUD

Todas as tabelas permitem operações de criação, leitura, atualização e exclusão.

users: cadastro e edição de usuários.

groups: criação e gerenciamento de grupos.

expenses(garantido que será feito): registro, edição e exclusão de despesas.

tags: criação de categorias personalizadas.

resources: upload e exclusão de arquivos relacionados às despesas.



### 3. Upload de Imagem (1xN)

A tabela resources armazena comprovantes ou anexos.

Relaciona-se 1:N com expenses (uma despesa pode ter vários arquivos).


### 4. Relações NxN

users ↔ groups: implementada pela tabela intermediária group_users.

expenses ↔ tags: implementada pela tabela intermediária expenses_tags.


### 5. Ajax

O modelo permite operações que podem ser consumidas de forma assíncrona (ex.: atualizar status da despesa, filtrar por tags, carregar grupos e membros sem recarregar a página).


### 6. Tipos de Campos

Campos de entrada:

text: users.name, expenses.title, tags.name.

email: users.email.

password: users.password.

date: expenses.expense_date, group_users.joined_at.

file: resources.file_path.


Campos de seleção (select):

expenses.status (pendente, pago, atrasado).

expenses.payment (cartão, pix, dinheiro).


Opções múltiplas (checkbox):

Uma despesa pode ter várias tags (expenses_tags).


Escolha única (radio):

Método de pagamento (payment), que só pode ter um valor selecionado


###  Modelagem do Banco de Dados
https://dbdiagram.io/d/68d09590960f6d821a1e4490

<img alt="Copy of Untitled Diagram" src="https://github.com/user-attachments/assets/aed1b67a-fe88-4267-9e3e-aba949ec20d4" />

