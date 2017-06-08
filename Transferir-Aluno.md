### Descrição
Efetuar transferência de alunos.

### Atores
1. Secretaria/Atendente
2. Coordenador

### Pré-Condições
1. Ter executado [Cadastrar Aluno](Cadastrar-Aluno)
2. Ter executado [Cadastrar Curso](Cadastrar-Curso)
3. Ter executado [Cadastrar Turma](Cadastrar-Turma)
2. Ter Executado [Cadastrar Responsável](Cadastrar-Responsável)

### Fluxo Principal
1. Usuário acessa a tela de transferência.
2. Sistema exibe a listagem de turmas do ano letivo atual.
3. Usuário seleciona "Transferência de turma".
4. Usuário seleciona turma.
5. Sistema exibe listagem dos alunos na turma selecionada.
6. Usuário seleciona o aluno(s) a serem transferidos.
7. Usuário clica no botão "transferir aluno".
8. Sistema exibe turmas disponíveis para transferência.
9. Usuário seleciona turma desejada.
10. Sistema valida regra RN1 - Validar número máximo de alunos por turma.
11. Sistema valida regra RN2 - Não permitir transferência de aluno para turma de outro ano.
12. Sistema valida regra RN3 - Não permitir transferência de aluno com pendência financeira.
13. Sistema atualiza listagem de alunos na turma.
14. Usuário seleciona opção "Finalizar".
15. Sistema atualiza listagem de turmas com contadores.

### Fluxos Alternativos
**Alternativa ao passo 10.**
1. Usuário seleciona mais alunos do que permitido no cadastro da turma.
2. Sistema exibe mensagem "Turma acima do limite".
3. Sistema não efetua a transferência.

**Alternativa ao passo 11.**
1. Usuário seleciona turma de ano letivo maior ou menor do qual aluno ha ser transferido esta.
2. Sistema exibe mensagem "Aluno esta em pendencia financeira".
3. Sistema não efetua a transferência.

**Alternativa ao passo 12.**
1. Usuário seleciona aluno com pendencias financeiras.
2. Sistema exibe mensagem "Aluno com pendencia financeira"
3. Sistema não efetua a transferência.

### Estrutura de Dados
**Transferência**

1. Turma.
2. Aluno.

### Regras de negócio
1. RN1 - Validar número máximo de alunos por turma.
2. RN2 - Não permitir transferência de aluno pra turmas de outros anos.
3. RN3 - Não permitir enturmação de aluno com pendência financeira.