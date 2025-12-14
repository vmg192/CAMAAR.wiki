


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

