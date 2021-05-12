### Teste do caso de uso de Criar perfil 

TST 001 - Validação de username único

| Ações do usuário  |  Resposta do sistema  |
| ------------------- | ------------------- |
|  1. Preenche o campo de username |  2. Sistema verifica se já existe um registro com esse username no banco de dados |
|  3. Preenche o resto do formulário e clica no botão de criar cadastro |  4. Caso o username seja único, sistema atualiza o banco de dados com o novo perfil  <br> 4. Caso já exista, sistema exibe uma mensagem para o usuário: "Username já existente" |

--------------------

TST 002 - Validação de email único

| Ações do usuário  |  Resposta do sistema  |
| ------------------- | ------------------- |
|  1. Preenche o campo de email |  2. Sistema verifica se já existe um registro com esse email no banco de dados |
|  3. Preenche o resto do formulário e clica no botão de criar cadastro |  4. Caso o email seja único, sistema atualiza o banco de dados com o novo perfil  <br> 4. Caso já exista, sistema exibe uma mensagem para o usuário: "Email já cadastrado" |

--------------------

TST 003 - Validação do tamanho de nome 

| Ações do usuário  |  Resposta do sistema  |
| ------------------- | ------------------- |
|  1. Preenche o campo de nome |  2. Sistema verifica o tamanho do nome |
|  3. Preenche o resto do formulário e clica no botão de criar cadastro |  4. Caso o nome seja entre 2 a 150 caracteres, sistema atualiza o banco de dados com o novo perfil  <br> 4. Caso o nome seja menor que 2 ou maior que 150 caracteres, sistema exibe uma mensagem para o usuário: "Nome deve ter entre 2 e 150 caracteres" |

--------------------


TST 004 - Validação do tamanho de username 

| Ações do usuário  |  Resposta do sistema  |
| ------------------- | ------------------- |
|  1. Preenche o campo de username |  2. Sistema verifica o tamanho do username |
|  3. Preenche o resto do formulário e clica no botão de criar cadastro |  4. Caso o username seja entre 3 a 30 caracteres, sistema atualiza o banco de dados com o novo perfil  <br> 4. Caso o username seja menor que 3 ou maior que 30 caracteres, sistema exibe uma mensagem para o usuário: "Username deve ter entre 3 e 30 caracteres" |

--------------------

TST 005 - Validação do tamanho de email 

| Ações do usuário  |  Resposta do sistema  |
| ------------------- | ------------------- |
|  1. Preenche o campo de email |  2. Sistema verifica o tamanho do email |
|  3. Preenche o resto do formulário e clica no botão de criar cadastro |  4. Caso o email seja entre 4 a 150 caracteres, sistema atualiza o banco de dados com o novo perfil  <br> 4. Caso o email seja menor que 4 ou maior que 150 caracteres, sistema exibe uma mensagem para o usuário: "Email deve ter entre 4 e 150 caracteres" |

--------------------

TST 006 - Validação do tamanho de senha 

| Ações do usuário  |  Resposta do sistema  |
| ------------------- | ------------------- |
|  1. Preenche o campo de senha |  2. Sistema verifica o tamanho da senha |
|  3. Preenche o resto do formulário e clica no botão de criar cadastro |  4. Caso a senha seja entre 7 a 150 caracteres, sistema atualiza o banco de dados com o novo perfil  <br> 4. Caso a senha seja menor que 7 ou maior que 150 caracteres, sistema exibe uma mensagem para o usuário: "Senha deve ter entre 7 e 150 caracteres" |

--------------------

TST 007 - Validação de confirmação de senha 

| Ações do usuário  |  Resposta do sistema  |
| ------------------- | ------------------- |
|  1. Preenche o campo de senha e de confirmação de senha|  2. Sistema verifica se as senhas inseridas são iguais |
|  3. Preenche o resto do formulário e clica no botão de criar cadastro |  4. Caso as senhas sejam iguais, sistema atualiza o banco de dados com o novo perfil  <br> 4. Caso sejam diferentes, sistema exibe uma mensagem para o usuário: "Senhas não coincidem" |