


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

## Marcos André Batista Ribeiro:

### [Testes rspec com cobertura > 90 %](https://github.com/vmg192/CAMAAR/tree/test/rspec-controllers-concern)
- `spec/controllers/concerns/authenticatable_spec.rb`
- `spec/controllers/concerns/authentication_spec.rb`

### [Aplicação](https://github.com/vmg192/CAMAAR/tree/correcao/corrige-bugs-ui%2395)
- Correção de problemas na interface de usuário e limpeza de arquivos em locais inadequados

### [Infra](https://github.com/vmg192/CAMAAR/tree/chore/simplecov-config)
- Configuração das gemas necessárias para a sprint3(rubycritic/simplecov)

## William Alves Virissimo (SM)
- Atualizada as informações da wiki sprint 2 com as respectivas atribuições e que foram concluidas de minha parte  

