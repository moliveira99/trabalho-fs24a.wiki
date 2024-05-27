1. **Criar um Novo Usuário (Create)**:

   - Faça uma requisição HTTP POST para a rota correspondente à criação de usuários (`/api/users`), enviando os dados do usuário no corpo da requisição no formato JSON. Por exemplo:

     ```
     POST http://localhost:4000/api/users
     Content-Type: application/json

     {
         "nome": "Nome do Usuário",
         "email": "usuario@email.com",
         "senha": "senha123",
         "papel": "USER"
     }
     ```

2. **Listar Todos os Usuários (Read)**:

   - Faça uma requisição HTTP GET para a rota correspondente à obtenção de todos os usuários (`/api/users`). Por exemplo:
     ```
     GET http://localhost:4000/api/users
     ```

3. **Obter Detalhes de um Usuário por ID (Read)**:

   - Faça uma requisição HTTP GET para a rota correspondente à obtenção de detalhes de um usuário específico (`/api/users/:id`), substituindo `:id` pelo ID do usuário desejado. Por exemplo:
     ```
     GET http://localhost:4000/api/users/5f87753d9d65e61610b8b870
     ```

4. **Atualizar Informações de um Usuário por ID (Update)**:

   - Faça uma requisição HTTP PUT para a rota correspondente à atualização de um usuário específico (`/api/users/:id`), substituindo `:id` pelo ID do usuário que deseja atualizar, e enviando os dados atualizados no corpo da requisição no formato JSON. Por exemplo:

     ```
     PUT http://localhost:4000/api/users/5f87753d9d65e61610b8b870
     Content-Type: application/json

     {
         "nome": "Novo Nome do Usuário",
         "email": "novoemail@email.com",
         "senha": "novasenha123"
     }
     ```

5. **Remover um Usuário por ID (Delete)**:

- Faça uma requisição HTTP DELETE para a rota correspondente à remoção de um usuário específico (`/api/users/:id`), substituindo `:id` pelo ID do usuário que deseja remover. Por exemplo:
  ```
  DELETE http://localhost:4000/api/users/5f87753d9d65e61610b8b870
  ```

Certifique-se de ajustar as URLs e os dados enviados conforme necessário para corresponder à configuração específica da sua aplicação. E lembre-se de verificar os retornos das requisições para garantir que as operações CRUD estejam funcionando conforme esperado.