# VacinePlus

Sistema desktop para registrar aplicações de vacinas e consultar o histórico de vacinação dos pacientes. Projeto acadêmico com foco em manipulação e persistência de dados.

## Funcionalidades
- Registro de aplicações por paciente, vacina, lote e posto de saúde
- Consulta do histórico de vacinação

## Tecnologias
- Java
- Java Swing
- PostgreSQL

## Estrutura
- **Padrão DAO (Data Access Object):** separa o acesso ao banco do restante da aplicação. Cada entidade possui seu próprio DAO.
- **Herança:** as entidades principais do domínio estendem a classe abstrata `Entidade`.
- **Polimorfismo:** a interface `DAO<T>` permite tratar qualquer DAO de forma uniforme.

## Como executar
1. Crie um banco PostgreSQL chamado `vacineplus` e restaure o arquivo `Vacineplus.sql`. Ele é um backup no formato do `pg_dump`, então use o `pg_restore` (PostgreSQL 18 ou mais recente):

   ```
   createdb -U postgres vacineplus
   pg_restore -U postgres -d vacineplus Vacineplus.sql
   ```

2. Ajuste o usuário e a senha do banco em `src/util/Conexao.java` e recompile o projeto pelo Eclipse.
3. Na pasta do projeto, no Windows, execute:

   ```
   java --module-path "bin;postgresql-42.7.11.jar" --module VacinePlus/view.MainFrame
   ```

## Tela
<img width="1917" height="1032" alt="Tela de registro de aplicação do VacinePlus" src="https://github.com/user-attachments/assets/2022a7b8-926c-4fab-9e99-05be191a87e7" />
