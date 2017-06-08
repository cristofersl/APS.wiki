### Descrição
Efetuar o agendamento de avaliações.

### Atores
1. Professor.

### Pré-Condições
1. Ter executado [Cadastrar Turma](Cadastrar-Turma)
2. Ter executado [Cadastrar Disciplina](Cadastrar-Disciplina)

### Fluxo Principal
1. Usuário acessa a tela de agendamento das avaliações.
2. Sistema exibe a listagem de avaliações.
3. Usuário seleciona "Disciplina e Turma".
4. Sistema exibe listagem de dia e horários disponíveis para a avaliação.
5. Usuário seleciona "Agendar Data".
6. Usuário preenche campo de agendamento das avaliações.
7. Sistema valida RN1 - Valida dia e horário solicitado para agendamento.
8. Sistema valida RN2 - Valida preenchimento dos campos obrigatórios.
9. Usuário seleciona opção "Finalizar".
10. Sistema atualiza listagem de agendamento.

### Fluxos Alternativos
**Alternativa ao passo 7.**
1. Usuário escolhe dia e ou horário que não tem avaliação.
2. Sistema exibe mensagem "Dia e ou horário não existem avaliações marcadas".
3. Sistema não autoriza o agendamento da avaliação.

**Alternativa ao passo 8.**
1. Usuário não preencheu os campos obrigatórios.
2. Sistema exibe mensagem "Preencha os campos obrigatórios".
3. Sistema não autoriza o agendamento da avaliação.

### Estrutura de Dados
**Agendar avaliações**

1. Aluno.
2. Turma.
3. Disciplina.
4. Data.
5. Assunto da avaliação.

### Regras de negócio
1. RN1 - Valida dia e horário solicitado para agendamento.
2. RN2 - Valida preenchimento dos campos obrigatórios.