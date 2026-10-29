# Product Backlog

## HU1 - Login de usuários
### Como usuário,
* quero realizar login na plataforma com e-mail e senha
* para ter acesso à plataforma.

**Moscow** - Must have 
<br>
**Justificativa** - Garante a autenticação, permitindo que cada usuário tenha acesso ás funcionalidades do seu perfil


### Critérios de aceitação
**Cenário 1:**
* Dado que o usuário possui uma conta cadastrada e está na página de login
* Quando informar e-mail e senha válidos e selecionar “Entrar”
* Então o sistema deve autenticar o usuário e direciona-lo para a página principal do usuário

**Cenário 2:**
* Dado que o usuário possui uma conta cadastrada e está na página de login
* Quando informar uma senha ou e-mail incorreto e selecionar “Entrar”
* Então o sistema deve impedir o acesso e informar que a senha ou e-mail é inválido

---

## HU2 - Cadastro de orientadores
### Como usuário,
* quero conseguir me cadastrar na plataforma
* para conseguir ter acesso a ela.

**Moscow** - Must have 
<br>
**Justificativa** - É necessário para que os orientador possam acessar a plataforma e serem vinculados á TCCs.


### Critérios de aceitação
**Cenário 1:**
* Dado que o professor está na tela de cadastro
* Quando preencher nome, cpf, e-mail, numero de vagas e confirmar cadastro
* Então o sistema deve validar os dados, cadastrar o professor e dizer que o cadastro foi um sucesso.

**Cenário 2:**
* Dado que o professor está na tela de cadastro
* Quando preencher um cpf já cadastrado
* Então o sistema deve impedir o cadastro e informar que os dados já estão associados a outro professor.

---

## HU3 - Cadastro de alunos
## HU4 - Consultar orientadores por área de atuação
## HU5 - Agendar reunião
## HU6 - Registrar feedback
## HU7 - Visualizar feedback
## HU8 - Criar tarefa
## HU9 - Visualizar e movimentar tarefas no quadro de tarefas kanban
## HU10 - Cadastrar TCC
## HU11 - Visualizar orientadores
## HU12 - Receber notificações por e-mail
