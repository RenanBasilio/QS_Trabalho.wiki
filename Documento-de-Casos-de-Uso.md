# Documento de Casos de Uso

1 **Diagrama de Casos de Uso**

![image alt text](image_0.png)

2 **Descrição de Casos de Uso**

    1. Caso de Uso UC01 – Cadastro de Disciplina

<table>
  <tr>
    <td>Breve Descrição</td>
    <td>Usuário Secretaria cadastra uma disciplina</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Secretaria</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo Principal</td>
    <td>
    <ol>
<li>Secretaria acessa a página de gerência de disciplinas</li>
<li>Secretaria solicita o cadastro de uma nova disciplina</li>
<li>Sistema exibe campos em branco para preenchimento</li>
<li>Secretaria preenche campos com informações da disciplina que pretende cadastrar</li>
<li>Secretaria confirma o cadastro</li>
<li>Sistema exibe mensagem de confirmação de cadastro </li>
<li>Sistema retorna a página de gerência de disciplinas</li>
</ol>
</td>
  </tr>
  <tr>
    <td>Fluxos Alternativos</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo de Exceção</td>
    <td>E1 - Campos(s) obrigatório(s) deixados em branco<ol>
<li>Sistema exibe uma mensagem de alerta ao usuário e sinaliza o campo não preenchido</li>
<li>Volta ao estágio 4 do fluxo principal</li></ol>
</td>
  </tr>
  <tr>
    <td>Pós-Condições</td>
    <td>As informações devem ser salvas no banco de dados</td>
  </tr>
</table>


    2. Caso de Uso UC02 – Edição de Disciplina

<table>
  <tr>
    <td>Breve Descrição</td>
    <td>Usuário Secretaria edita uma disciplina</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Secretaria</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Existem disciplinas cadastradas</td>
  </tr>
  <tr>
    <td>Fluxo Principal</td>
    <td><ol>
<li>Secretaria acessa a página de gerência de disciplinas</li>
<li>Secretaria solicita a edição de uma disciplina cadastrada</li>
<li>Sistema exibe campos com dados para preenchimento</li>
<li>Secretaria altera campos que pretende alterar</li>
<li>Secretaria confirma o edição</li>
<li>Sistema exibe mensagem de confirmação de edição</li>
<li>Sistema retorna a página de gerência de disciplinas</li>
</ol></td>
  </tr>
  <tr>
    <td>Fluxos Alternativos</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo de Exceção</td>
    <td>E1 - Campos(s) obrigatório(s) deixados em branco<ol>
<li>Sistema exibe uma mensagem de alerta ao usuário e sinaliza o campo não preenchido</li>
<li>Retorna ao estágio 4 do fluxo principal</li></ol>
</td>
  </tr>
  <tr>
    <td>Pós-Condições</td>
    <td>As informações devem ser salvas no banco de dados</td>
  </tr>
</table>


    3. Caso de Uso UC03 – Deleção de Disciplina

<table>
  <tr>
    <td>Breve Descrição</td>
    <td>Usuário Secretaria deleta uma disciplina</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Secretaria</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Existem disciplinas cadastradas</td>
  </tr>
  <tr>
    <td>Fluxo Principal</td>
    <td><ol>
<li>Secretaria acessa a página de gerência de disciplinas</li>
<li>Secretaria solicita a deleção de uma disciplina cadastrada</li>
<li>Sistema solicita confirmação da deleção</li>
<li>Secretaria confirma a deleção [A1]</li>
<li>Sistema exibe mensagem de confirmação de deleção</li>
<li>Sistema retorna a página de gerência de disciplinas</li>
</ol></td>
  </tr>
  <tr>
    <td>Fluxos Alternativos</td>
    <td>A1 - Secretaria não confirma a deleção
<ol><li>Segue para o estágio 6 do fluxo principal</li></ol></td>
  </tr>
  <tr>
    <td>Fluxo de Exceção</td>
    <td></td>
  </tr>
  <tr>
    <td>Pós-Condições</td>
    <td>As informações devem ser salvas no banco de dados</td>
  </tr>
</table>


    4. Caso de Uso UC04 – Cadastro de Turma

<table>
  <tr>
    <td>Breve Descrição</td>
    <td>Usuário Secretaria cadastra uma turma</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Secretaria</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo Principal</td>
    <td><ol>
<li>Secretaria acessa a página de gerência de turmas</li>
<li>Secretaria solicita o cadastro de uma nova turma</li>
<li>Sistema exibe campos em branco para preenchimento</li>
<li>Secretaria preenche campos com informações da disciplina que pretende cadastrar</li>
<li>Secretaria confirma o cadastro</li>
<li>Sistema exibe mensagem de confirmação de cadastro </li>
<li>Sistema retorna a página de gerência de turmas</li></ol>
</td>
  </tr>
  <tr>
    <td>Fluxos Alternativos</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo de Exceção</td>
    <td>E1 - Campos(s) obrigatório(s) deixados em branco<ol>
<li>Sistema exibe uma mensagem de alerta ao usuário e sinaliza o campo não preenchido</li>
<li>Retorna ao estágio 4 do fluxo principal</li></ol>
</td>
  </tr>
  <tr>
    <td>Pós-Condições</td>
    <td>As informações devem ser salvas no banco de dados</td>
  </tr>
</table>


    5. Caso de Uso UC05 – Edição de Turma

<table>
  <tr>
    <td>Breve Descrição</td>
    <td>Usuário Secretaria edita uma turma</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Secretaria</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Existem turmas cadastradas</td>
  </tr>
  <tr>
    <td>Fluxo Principal</td>
    <td><ol>
<li>Secretaria acessa a página de gerência de turmas</li>
<li>Secretaria solicita a edição de uma turma cadastrada</li>
<li>Sistema exibe campos com dados para preenchimento</li>
<li>Secretaria altera campos que pretende alterar</li>
<li>Secretaria confirma o edição</li>
<li>Sistema exibe mensagem de confirmação de edição</li>
<li>Sistema retorna a página de gerência de turmas</li>
</ol></td>
  </tr>
  <tr>
    <td>Fluxos Alternativos</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo de Exceção</td>
    <td>E1 - Campos(s) obrigatório(s) deixados em branco
<ol><li>Sistema exibe uma mensagem de alerta ao usuário e sinaliza o campo não preenchido</li>
<li>Volta ao estágio 4 do fluxo principal</li></ol>
</td>
  </tr>
  <tr>
    <td>Pós-Condições</td>
    <td>As informações devem ser salvas no banco de dados</td>
  </tr>
</table>


    6. Caso de Uso UC06 – Deleção de Disciplina

<table>
  <tr>
    <td>Breve Descrição</td>
    <td>Usuário Secretaria deleta uma turma</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Secretaria</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Existem turmas cadastradas</td>
  </tr>
  <tr>
    <td>Fluxo Principal</td>
    <td><ol>
<li>Secretaria acessa a página de gerência de turmas</li>
<li>Secretaria solicita a deleção de uma turma cadastrada</li>
<li>Sistema solicita confirmação da deleção</li>
<li>Secretaria confirma a deleção [A1]</li>
<li>Sistema exibe mensagem de confirmação de deleção</li>
<li>Sistema retorna a página de gerência de turmas</li>
</ol></td>
  </tr>
  <tr>
    <td>Fluxos Alternativos</td>
    <td>A1 - Secretaria não confirma a deleção<ol>
<li>Segue para o estágio 6 do fluxo principal</li></td>
  </ol></tr>
  <tr>
    <td>Fluxo de Exceção</td>
    <td></td>
  </tr>
  <tr>
    <td>Pós-Condições</td>
    <td>As informações devem ser salvas no banco de dados</td>
  </tr>
</table>


    7. Caso de Uso UC07 – Cadastro de Nota

<table>
  <tr>
    <td>Breve Descrição</td>
    <td>Usuário Professor cadastra uma nota</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Há turmas cadastradas, cujo professor responsável é o usuário</td>
  </tr>
  <tr>
    <td>Fluxo Principal</td>
    <td><ol>
<li>Professor acessa a página de gerência de notas</li>
<li>Professor solicita o cadastro de uma nova nota</li>
<li>Sistema exibe campos para preenchimento</li>
<li>Professor preenche campos com informações da nota que pretende cadastrar</li>
<li>Professor confirma o cadastro</li>
<li>Sistema exibe mensagem de confirmação de cadastro </li>
<li>Sistema retorna a página de gerência de notas</li>
</ol></td>
  </tr>
  <tr>
    <td>Fluxos Alternativos</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo de Exceção</td>
    <td>E1 - Campos(s) obrigatório(s) deixados em branco<ol>
<li>Sistema exibe uma mensagem de alerta ao usuário e sinaliza o campo não preenchido</li>
<li>Retorna ao estágio 4 do fluxo principal</li></ol>
</td>
  </tr>
  <tr>
    <td>Pós-Condições</td>
    <td>As informações devem ser salvas no banco de dados</td>
  </tr>
</table>


    8. Caso de Uso UC08 – Edição de Nota

<table>
  <tr>
    <td>Breve Descrição</td>
    <td>Usuário Professor edita uma nota</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Há turmas cadastradas, cujo professor responsável é o usuário</td>
  </tr>
  <tr>
    <td>Fluxo Principal</td>
    <td><ol>
<li>Professor acessa a página de gerência de notas</li>
<li>Professor solicita a edição de uma nota cadastrada</li>
<li>Sistema exibe campos com dados para preenchimento</li>
<li>Professor altera campos que pretende alterar</li>
<li>Professor confirma o edição</li>
<li>Sistema exibe mensagem de confirmação de edição</li>
<li>Sistema retorna a página de gerência de notas</li>
</ol></td>
  </tr>
  <tr>
    <td>Fluxos Alternativos</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo de Exceção</td>
    <td>E1 - Campos(s) obrigatório(s) deixados em branco<ol>
<li>Sistema exibe uma mensagem de alerta ao usuário e sinaliza o campo não preenchido</li>
<li>Volta ao estágio 4 do fluxo principal</li></ol>
</td>
  </tr>
  <tr>
    <td>Pós-Condições</td>
    <td>As informações devem ser salvas no banco de dados</td>
  </tr>
</table>


    9. Caso de Uso UC09 – Solicitação de inscrição em turma

<table>
  <tr>
    <td>Breve Descrição</td>
    <td>Usuário  Aluno solicita inscrição em turma</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Aluno</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Há turmas cadastradas</td>
  </tr>
  <tr>
    <td>Fluxo Principal</td>
    <td><ol>
<li>Aluno acessa a página de gerência de inscrições</li>
<li>Sistema exibe turmas nas quais o aluno pode se cadastrar</li>
<li>Aluno solicita a inscrição em uma turma cadastrada</li>
<li>Sistema solicita confirmação de inscrição</li>
<li>Aluno confirma a solicitação [A1]</li>
<li>Sistema exibe mensagem de confirmação de solicitação</li>
<li>Sistema retorna a página de gerência de inscrições</li>
</ol></td>
  </tr>
  <tr>
    <td>Fluxos Alternativos</td>
    <td>A1 - Aluno não confirma a solicitação<ol>
<li>Segue para o estágio 7 do fluxo principal</li></ol></td>
  </tr>
  <tr>
    <td>Fluxo de Exceção</td>
    <td></td>
  </tr>
  <tr>
    <td>Pós-Condições</td>
    <td>As informações devem ser salvas no banco de dados.
O sistema notificará ao aluno quando a situação de seu pedido de inscrição for alterada.</td>
  </tr>
</table>


    10. Caso de Uso UC10 – Visualização de notas obtidas

<table>
  <tr>
    <td>Breve Descrição</td>
    <td>Usuário  Aluno visualiza notas obtidas</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Aluno</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Há turmas cadastradas</td>
  </tr>
  <tr>
    <td>Fluxo Principal</td>
    <td><ol>
<li>Aluno acessa a página de gerência de notas</li>
<li>Sistema exibe notas que o aluno obteve, e turmas vinculadas</li></ol>
</td>
  </tr>
  <tr>
    <td>Fluxos Alternativos</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo de Exceção</td>
    <td>E1 - Aluno não possui notas cadastradas<ol>
<li>Sistema exibe aviso sinalizando que não há notas cadastradas</li></ol>
</td>
  </tr>
  <tr>
    <td>Pós-Condições</td>
    <td></td>
  </tr>
</table>


3. **Glossário**

<table>
  <tr>
    <td>Termo</td>
    <td>Descrição</td>
  </tr>
  <tr>
    <td>Disciplina</td>
    <td>Curso ministrado durante 1 trimestre na universidade. Oferecidos em dias e horários fixados durante a semana. Também são associados a uma sala de aula, local onde serão dadas as aulas, e a um professor responsável pela disciplina, que pode alterar as suas características.</td>
  </tr>
  <tr>
    <td>Regras de inscrição</td>
    <td>Critérios associados a disciplinas que serão utilizados para vetar ou aprovar automaticamente a inscrição de um aluno na disciplina.</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
</table>


4. **Apêndice**

    4.1 Código PlantUML do diagrama de casos de uso.

```plantuml
/’Para gerar, basta colar todo o código em https://www.planttext.com/ ‘/

@startuml

/’Atores’/
:Aluno:
:Professor:
:Secretaria:

skinparam packageStyle rectangle

rectangle "Gerência de Disciplinas" {

left to right direction

/'Casos do Professor'/
:Professor: -- (Visualizar disciplinas cadastradas)
:Professor: -- (Visualizar turmas cadastradas)
:Professor: -- (Visualizar disciplinas que lecionará no período letivo)
:Professor: -- (Cadastrar notas nas turmas em que leciona)
:Professor: -- (Editar notas nas turmas em que leciona)
:Professor: -- (Visualizar notas nas turmas em que leciona)


/'Casos de Secretaria’/
:Secretaria: -- (Cadastrar disciplina)
:Secretaria: -- (Editar disciplina)
:Secretaria: -- (Excluir disciplina)
:Secretaria: -- (Cadastrar turma)
:Secretaria: -- (Editar turma)
:Secretaria: -- (Excluir turma)
:Secretaria: -- (Visualizar disciplinas cadastradas)
:Secretaria: -- (Visualizar turmas cadastradas)

/'Casos do Aluno’/
:Aluno: -- (Visualizar disciplinas cadastradas)
:Aluno: -- (Visualizar turmas cadastradas)
:Aluno: -- (Visualizar turmas nas quais pode realizar inscrição)
:Aluno: -- (Visualizar notas obtidas)
:Aluno: -- (Solicitar inscrição em turma)

(Visualizar disciplinas cadastradas) <.. (Visualizar disciplinas que lecionará no período letivo) : <<includes>>
(Visualizar turmas cadastradas) <.. (Visualizar turmas nas quais pode realizar inscrição): <<includes>>
}

@enduml
```


