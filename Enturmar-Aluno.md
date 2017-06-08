### Descrição
Efetuar Enturmação de Alunos em Turmas Disponíveis

### Atores
1. Secretaria/Atendente
2. Coordenador

### Pré-Condições
1. Ter executado [Cadastrar Aluno](Cadastrar-Aluno)
2. Ter executado [Cadastrar Turma](Cadastrar-Turma)
2. Ter Executado [Cadastrar Responsável](Cadastrar-Responsável)

### Fluxo Principal
1. Usuário acessa a tela de enturmação.
2. Sistema exibe a listagem de turmas do ano letivo atual (consulta protótipo anexo 1).
3. Usuário seleciona turma.
4. Sistema exibe alunos já enturmados na turma selecionada.
5. Usuário seleciona pesquisa de alunos.
6. Sistema mostra os alunos aptos a fazer parte da turma.
7. Usuário seleciona aluno(s) a serem enturmados.
8. Usuário clica em "Enturmar".
9. Sistema valida regra RN1 - Validar número máximo de alunos por turma.
10. Sistema valida regra RN2 - Não permitir enturmação de aluno com pendência na biblioteca.
11. Sistema valida regra RN3 - Não permitir enturmação de aluno com pendência financeira.
12. Sistema atualiza listagem de alunos na turma.
13. Usuário seleciona opção "Finalizar".
14. Sistema atualiza listagem de turmas com contadores.

### Fluxos Alternativos
**Alternativa ao passo 9.**
1. Usuário seleciona mais alunos do que permitido no cadastro da turma.
2. Sistema exibe mensagem "Turma acima do limite".
3. Sistema não efetua enturmação.

**Alternativa ao passo 10.**
1. Usuário seleciona aluno com pendência financeira na biblioteca.
2. Sistema exibe mensagem "Aluno esta em pendencia financeira".
3. Sistema não efetua enturmação.

**Alternativa ao passo 11.**
1. Usuário seleciona aluno com pendência financeira na biblioteca.
2. Sistema exibe mensagem "Aluno esta em pendencia financeira".
3. Sistema não efetua enturmação.

### Estrutura de Dados
**Enturmação**

1. Aluno.
2. Turma.
3. Data e hora.
4. Usuário.

### Regras de negócio
1. RN1 - Validar número máximo de alunos por turma.
2. RN2 - Não permitir enturmação de aluno com pendência na biblioteca.
3. RN3 - Não permitir enturmação de aluno com pendência financeira.