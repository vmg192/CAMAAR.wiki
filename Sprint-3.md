


Mudanças feitas durante a refatoração, por cada participante:

## [Vítor Matos Guimarães](https://github.com/vmg192/CAMAAR/tree/vitor_refactor):

### Testes Cucumber BDD
- Corrigidos todos os 25 cenários (133 steps) - **100% passando**
- Todas as features implementadas por completo têm Happy e Sad paths.
- Algumas features parcialmente implementadas com alguns testes faltando,

### Aplicação
- `sigaa_import_service.rb`: corrigido mapeamento de nomes de turmas
- `csv_formatter_service.rb`: CSV anonimizado (sem matrícula/nome)
- `resultados.html.erb`: alteração no estilo de visualização dos resultados

### Infraestrutura
- `reset_db.sh` e `seeds.rb`: corrigido para ter todos os usuários iniciais

### [Testes Rspec](https://github.com/vmg192/CAMAAR/pull/100)
`spec/controllers/sigaa_imports_controller_spec.rb`
`spec/controllers/respostas_controller_spec.rb`

### [Rdoc](https://github.com/vmg192/CAMAAR/pull/102)

## Marcos André Batista Ribeiro(PO):

### [Testes rspec com cobertura > 90 %](https://github.com/vmg192/CAMAAR/tree/test/rspec-controllers-concern)
- `spec/controllers/concerns/authenticatable_spec.rb`
- `spec/controllers/concerns/authentication_spec.rb`
- `spec/controllers/pages_controller_spec.rb`
- `spec/controllers/passwords_controller_spec.rb`
- `spec/controllers/sessions_controller_spec.rb`

### [Aplicação](https://github.com/vmg192/CAMAAR/tree/correcao/corrige-bugs-ui%2395)
- Correção de problemas na interface de usuário e limpeza de arquivos em locais inadequados
- `app/views`: Adicionado `<% content_for :page_title, "Nome da pagina" %>` para específicar os nomes das "tab names" e tornar o header dinamico
- `app/helpers/application_helper.rb`: Adicionado helper para acrescentar estados de ativo e inativo dos botões no menu lateral
- `app/controllers/passwords_controller.rb`: correção do layout utilizado.

### [Infra](https://github.com/vmg192/CAMAAR/tree/chore/simplecov-config)
- Configuração das gemas necessárias para a sprint3(rubycritic/simplecov)

## [William Alves Virissimo (SM)](https://github.com/vmg192/CAMAAR/tree/sprint3-william):
- Atualizada as informações da wiki sprint 2 com as respectivas atribuições e que foram concluidas de minha parte
### [Testes rspec com cobertura > 90 %](https://github.com/vmg192/CAMAAR/tree/sprint3-william)
- `spec/controllers/avaliacao_controller_spec.rb`
- `spec/controllers/modelos_controller_spec.rb`

## [Bruno Tarquinio Silva](https://github.com/vmg192/CAMAAR/tree/bruno_sprint_3):

### Testes Rspec com cobertura ≅ 100%

- `spec/models/modelo_spec.rb`
- `spec/models/submissao_spec.rb`
- `spec/controllers/home_controller_spec.rb`
- `spec/requests/avaliacoes_spec.rb`

### Refatoração e Documentação

- `app/models/pergunta.rb`: Refatoração para remover código duplicado
- `app/models/modelo.rb`: Correção no método clonar_com_perguntas
- `Documentação`: Implementação de documentação via RDoc descrevendo métodos, argumentos e retornos nas classes Modelo, Pergunta e User.
- `Rubycritic`: Garantia de nota A do Rubycritic nos arquivos refatorados e aplicação de correções de rubocop lint no projeto.