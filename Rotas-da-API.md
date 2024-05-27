```
router.post('/', UserController.createUser);
router.get('/', UserController.getAllUsers);
router.get('/:id', UserController.getUserById);
router.put('/:id', UserController.updateUser);
router.delete('/:id', UserController.deleteUser);
```

### Autenticação

- **POST** `/api/auth/login`: Autentica o usuário e retorna um token JWT.

### Usuários

- **POST** `/api/users`: Cria um novo usuário.
- **GET** `/api/users`: Lista todos os usuários (somente ADMIN).
- **GET** `/api/users/:id`: Obtém os detalhes de um usuário específico.
- **PUT** `/api/users/:id`: Atualiza as informações de um usuário.
- **DELETE** `/api/users/:id`: Remove um usuário.

### Tarefas

- **POST** `/api/tasks`: Cria uma nova tarefa.
- **GET** `/api/tasks`: Lista todas as tarefas.
- **GET** `/api/tasks/:id`: Obtém os detalhes de uma tarefa específica.
- **PUT** `/api/tasks/:id`: Atualiza as informações de uma tarefa.
- **DELETE** `/api/tasks/:id`: Remove uma tarefa.