### Descrição
Digitalizar notas dos trabalhos.

### Atores
1. Secretaria.
2. Professor.

### Pré-Condições
1. Ter executado [Cadastrar Turma](Cadastrar-Turma)
2. Ter executado [Cadastrar Disciplina](Cadastrar-Disciplina)
3. Ter executado [Cadastrar Aluno](Cadastrar-Aluno)

### Fluxo Principal
1. Usuário acessa a tela de inserção das notas de trabalhos.
2. Sistema exibe a listagem de disciplinas.
3. Usuário seleciona disciplina e turma.
4. Sistema exibe aluno na turma selecionada.
5. Usuário preenche os campos necessários.
6. Sistema valida regra RN1 - Validar campos obrigatórios preenchidos.
7. Usuário seleciona opção "Finalizar".
8. Sistema atualiza listagem de notas dos alunos.

### Fluxos Alternativos
**Alternativa ao passo 7.**
1. Usuário deixa de preencher campos obrigatórios.
2. Sistema exibe mensagem "Preencha os campos obrigatórios".
3. Sistema não atualiza as notas.

### Estrutura de Dados
**Agendar trabalhos**

1. Aluno.
2. Turma.
3. Disciplina.
4. Notas

### Regras de negócio
1. RN1 - Valida preenchimento dos campos obrigatórios.