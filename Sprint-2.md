# Segunda sprint

Para a entrega da segunda sprint fizemos uma reunião e definimos os papéis de cada um dos 5 integrantes, atribuindo 7 tarefas do backlog para cada um. Cada integrante realizou suas tarefas com o objetivo de completar o MVP.

# Divisão dos cenários e papéis

Durante a reunião, foi defininido quem seria o Product Owner e o Scrum Master da equipe. A distribuição de tarefas foi feita da seguinte maneira:

Bruno Tarquinio Silva(PO): #24, #25, #30, #31, #32, #33

- branch: branch_bruno_1 - Implementadas as migrations e as models para as entidades Usuario, Modelo e Pergunta. Foi configurada a autenticação segura de usuários utilizando has_secure_password (BCrypt) com validações de unicidade e presença para login, email e matrícula, além de outros campos. Para a gestão de templates, foi estabelecido o relacionamento entre Modelo e Pergunta com suporte a armazenamento em formato json.

- Pedro Saldanha Peregrino: #26, #27, #28, #29, #35, #36, #37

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




