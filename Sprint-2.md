# Segunda sprint

Para a entrega da segunda sprint fizemos uma reunião e definimos os papéis de cada um dos 5 integrantes, atribuindo 7 tarefas do backlog para cada um. Cada integrante realizou suas tarefas com o objetivo de completar o MVP.

Fizemos as divisões das issues de acordo com o que achamos ser necessário para o MVP. Cada issue que será discutida aqui está listada na aba "Issues" do repositório, e podem ser vistas no kanban que foi utilizado: https://github.com/users/vmg192/projects/1/views/1

As features implementadas estão no comentário das issues que contem "MVP" em seu título. Fizemos a divisão para que cada issue fosse com a menor complexidade possível, e que todas fossem levar o mesmo tempo.

Todas as issues que estão como Accepted foram icluidas por meio de um PR, utilizando as branches descritas a seguir, na sprint 2. Cada participante do grupo ficou responsável por escrever a sua parte aqui na wiki.

# Divisão dos cenários e papéis

Durante a reunião, foi defininido quem seria o Product Owner e o Scrum Master da equipe. A distribuição de tarefas foi feita da seguinte maneira:

Vítor Matos Guimarães(SM): #20, #34, #44, #45, #46, #51, #56, #57, #76

Fiz as minha implementações nas branches branch_vitor_1, branch_vitor_2 e branch_vitor_teste. 

As duas primeiras contem as implementaçcões presentes nos PRs https://github.com/vmg192/CAMAAR/pull/74 e https://github.com/vmg192/CAMAAR/pull/75.

A branch branch_vitor_teste contem todos os ajustes que foram necessários para fazer o site rodar. Além disso, ela possui o teste BDD para uma das features desenvolvida, mas não foi possível implementar os outros. No entanto, por meio de uma navegação manual é esperado que o website tenha a implementação correta para as features do MVP.

Bruno Tarquinio Silva(PO): #24, #25, #30, #31, #32, #33

- branch: branch_bruno_1 - Implementadas as migrations e as models para as entidades Usuario, Modelo e Pergunta. Foi configurada a autenticação segura de usuários utilizando has_secure_password (BCrypt) com validações de unicidade e presença para login, email e matrícula, além de outros campos. Para a gestão de templates, foi estabelecido o relacionamento entre Modelo e Pergunta com suporte a armazenamento em formato json.


Pedro Saldanha Peregrino: #26, #27, #28, #29, #35, #36, #37

- branch: branch_pedro_1 - Issues #26 e #27 
Implementada a migration para a tabela turmas e implementado o Model Turma correspondente, adicionando validações de presença para garantir a integridade dos dados cadastrais.

- branch: branch_pedro_1 - Issues #28
 Implementada a tabela associativa matricula_turmas contendo as chaves estrangeiras para usuário e turma, além do campo papel. 

- branch: branch_pedro_1 - #29
Implementadas as associações has_many :through nos models User e Turma para efetivar o relacionamento N:N entre usuários e turmas.

- branch: branch_pedro_1 - Issue #35 
Geradas as classes ApplicationMailer e UserMailer, preparando a infraestrutura necessária para o envio de notificações e senhas, e implementada a configuração do ambiente de desenvolvimento para disparo de e-mails, configurado letter_opener e as definições de host.

- branch: branch_pedro_1 - Issues #36 e #37
 Implementado o SigaaImportService, uma classe de serviço responsável por ler e processar arquivos JSON/CSV, a implementação utiliza transações e lógica de upsert (find_or_initialize_by) para criar ou atualizar Turmas e Usuários. O fluxo inclui a geração automática de senhas seguras para novos usuários e o disparo imediato do e-mail com as credenciais.

Marcos André Batista Ribeiro: #21, #22, #23, #38, #39, #40, #41, #42, #43

- branch: infra/CriarArquivodeCoresTheme-MVP_21 - Issue #21
Adicionado a configuração de cores e fontes do projeto no arquivo application.css do tailwind, para que facilitasse a criação dos componentes de acordo com o mockup de tela presente no figma.

- branch: backend/implementar-autenticacao-logout-MVP_42 - Issue #40 #42 
Implementado o sistema de autenticação de usuários utilizando a nova ferramenta de autenticação na versão 8 do rails. A feature logout não foi implementada pois havia dependência da implementação do header da página principal.

- branch: fullstack/implementar-autenticacao-logout-viewLogin-layoutMain - Issues #22 #41 #42
Implementado a parte visual do login de acordo com o mockup do figma, para finalizar a parte de logout foi criado o layout principal de telas adicionando a estrutura HTML necessária como head, body, header, aside, etc.

- branch: fullstack/impletar-card-navbar-sidebar-corrige-tests - Issues #23 #38 #39 
Implementado os componentes visuais reutilizáveis do figma como card, menu lateral, header e frames. Além disso, como havia erros nos testes por conta da mudança necessária da entidade "usuarios" para "users" utilizada na autenticação fiz a correção dos testes para se adequar a nova estrutura.

- branch: frontend/adiciona-dashboard-admin - Issue #43
Implementado o componente visual do dashboard admin de acordo com o figma.


William alves virissimo: #49,#55,#48,#47,#50,#54,#53,#52

* Fiz as minhas implementações nas branches branch_william_1_arrumada, branch_william_1, branch-william-1, branch_william.
- implementei  Resposta de Formulários (Aluno/Professor) 
* Arquivos BDD: features/responder_formulario.feature, features/visualização_formulário.feature.
* Tarefas (Backlog -> Doing): Listagem de formulários pendentes para o aluno; Tela de resposta (renderizar as questões do template); Salvar respostas no banco (Modelo Resposta vinculado a Aluno e Formulario); Validar obrigatoriedade das respostas antes de salvar.
*  Testes RSpec
*  Model: Garantir que não se pode responder o mesmo formulário duas vezes.

