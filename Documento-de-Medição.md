# Plano de Medição Organizacional

#### Conteúdo
1. [Escopo](#1-escopo)  
1.1 [Contexto Organizacional](#11-contexto-organizacional)  
1.2 [Problemas](#12-problemas)  
1.3 [Motivação](#13-motivação)  
1.4 [Glossário de Termos](#14-glossário-de-termos)  
2. [Plano GQ(I)M](#2-plano-gqim)  
2.1 [Modelo GQ(I)M](#2.1-modelo-gqim)  
2.2 [Definição Operacional de Indicadores](#22-definição-operacional-de-indicadores-e-respectivas-medidas)  
3. [Recursos](#3-recursos)  
3.1 [Perfil do Recurso Humano](#31-perfil-do-recurso-humano)  
3.2 [Infra-estrutura](#32-infra-estrutura)  
4. [Riscos](#4-riscos)   
5. [Referências](#5-referências)

## 1. Escopo

### 1.1. Contexto Organizacional

O tema proposto para o trabalho é um sistema que permita a gerência de disciplinas de um programa de pós-graduação. Tal gerência envolve desde o cadastro da disciplina no sistema até a inscrição de alunos na mesma e posterior atribuição de notas aos mesmos pelo professor responsável. O sistema deve ser desenvolvido no *framework JHipster*. Os requisitos podem ser vistos no Documento de Requisitos.

### 1.2. Problemas

As seguintes questões foram consideradas de interesse para se investigar em uma medição:

- Ao final de uma iteração, há divida técnica (consequência de tarefas de desenvolvimento ou elaboração de artefatos incompletas ou imaturas, que se tornam problemas a serem resolvidos no futuro)?

- Quanto dos requisitos propostos no documento foi cumprido?

- Qual foi a adequação do projeto ao processo Scrub, que devemos adotar?

- Qual foi a adequação do Scrub ao projeto realizado?

- Quantos defeitos foram encontrados na fase de testes? (Essa questão indica a qualidade do código escrito e se há necessidade de retrabalho)


### 1.3. Motivação

As motivações para elaborar um plano com essas métricas foram:

- Determinar a necessidade de retrabalho;

- Quantificar a qualidade do projeto e do código;

- Determinar a adequação do Scrub ao projeto e do projeto ao Scrub


[Topo](#plano-de-medição-organizacional)

## 2. Plano GQ(I)M

### 2.1. Modelo GQ(I)M

[Diagrama do Modelo](https://github.com/RenanBasilio/QS_Trabalho/blob/desenvolvimento/artefatos/gqim.png) (adicionado como link externo devido ao tamanho).

- Objetivo 1: Obter nota 10 na disciplina até 12/2017
    - Objetivo 1.1: Executar projeto conforme processo
        - Objetivo 1.1.1: Caracterizar quantidade de tarefas sem relação com atividades do processo
            - Questão 1: Quantas tarefas do projeto não possuem relação com atividades do processo?
                - Indicador 1: Quantidade de Tarefas sem Relação com Processo

        - Objetivo 1.1.2: Caracterizar quantidade de atividades do processo sem relação com tarefas
            - Questão 2: Quantas atividades do processo não têm relação com tarefas do projeto?
                - Indicador 2: Quantidade de Atividades do Processo sem Relação com Tarefas

    - Objetivo 1.2: Entregar artefatos com 80% de aceitação do cliente
        - Objetivo 1.2.1: Avaliar qualidade do artefato entregue
            - Objetivo 1.2.1.1: Caracterizar densidade de defeitos encontrados em testes do *software*
                - Questão 3: Quantos defeitos foram encontrados nos testes?
                    - Indicador 3: Índice de defeitos encontrados na fase de testes

            - Objetivo 1.2.1.2: Caracterizar número de requisitos atendidos em uma iteração
                - Questão 4: Quantos requisitos foram atendidos em uma iteração?
                    - Indicador 4: Grau de atendimento aos requisitos funcionais

    - Objetivo 1.3: Entregar 100% das tarefas da iteração no prazo
        - Objetivo 1.3.1: Caracterizar percentual de pontos de tarefas entregues no prazo
            - Questão 5: Quantas tarefas não foram feitas de uma iteração para outra?
                - Indicador 5: Taxa de Dívida Técnica

### 2.2. Definição operacional de indicadores e respectivas medidas

#### Indicador 1: Quantidade de Tarefas Sem Relação com Processo

<table>
  <tr>
    <td><strong>Característica</strong></td>
    <td><strong>Descrição</strong></td>
  </tr>
  <tr>
    <td>Mnemônico</td>
    <td>QTSRP</td>
  </tr>
  <tr>
    <td>Definição</td>
    <td>Quantidade de tarefas do projeto que não possuem relação com as atividades definidas no processo Scrub, que deve-se seguir para esse projeto.</td>
  </tr>
  <tr>
    <td>Objetivos</td>
    <td>1.1.1: Caracterizar quantidade de tarefas sem relação com atividades do processo</td>
  </tr>
  <tr>
    <td>Questões</td>
    <td>1: Quantas tarefas do projeto não possuem relação com atividades do processo?</td>
  </tr>
  <tr>
    <td>Entidades Mensuráveis</td>
    <td>Quantidade de tarefas do projeto que não possuem relação com as atividades definidas no processo Scrub.</td>
  </tr>
  <tr>
    <td>Unidade de Medida</td>
    <td>Tarefas</td>
  </tr>
  <tr>
    <td>Intervalo de dados</td>
    <td>0 até a quantidade de tarefas do projeto</td>
  </tr>
  <tr>
    <td>Tipo de Escala</td>
    <td>Razão</td>
  </tr>
  <tr>
    <td>Valores da Escala</td>
    <td>Números inteiros</td>
  </tr>
  <tr>
    <td>Função de Medição</td>
    <td>QTSRP = quantidade de tarefas do projeto que não possuem relação com as atividades definidas no processo</td>
  </tr>
  <tr>
    <td>Momento de Medição</td>
    <td>Final do projeto</td>
  </tr>
  <tr>
    <td>Procedimento de Medição</td>
    <td>Ao final do projeto, contar quais tarefas no RedMine não possuem no campo <i>Task Def</i> uma tarefa do Scrub.</td>
  </tr>
  <tr>
    <td>Ferramentas</td>
    <td>RedMine</td>
  </tr>
  <tr>
    <td>Repositório de Dados</td>
    <td>RedMine</td>
  </tr>
  <tr>
    <td>Agentes</td>
    <td>Desenvolvedores: cálculo da métrica</td>
  </tr>
  <tr>
    <td>Fonte</td>
    <td>Elaborada pela equipe</td>
  </tr>
</table>
<br>

#### Indicador 2: Quantidade de Atividades do Processo sem Relação com Tarefas

<table>
  <tr>
    <td><strong>Característica</strong></td>
    <td><strong>Descrição</strong></td>
  </tr>
  <tr>
    <td>Mnemônico</td>
    <td>QAPSRT</td>
  </tr>
  <tr>
    <td>Definição</td>
    <td>Quantidade de atividades do processo Scrub que não possuem associação com nenhuma tarefa do projeto.</td>
  </tr>
  <tr>
    <td>Objetivos</td>
    <td>1.1.2: Caracterizar quantidade de atividades do processo sem relação com tarefas</td>
  </tr>
  <tr>
    <td>Questões</td>
    <td>2: Quantas atividades do processo não têm relação com tarefas do projeto?</td>
  </tr>
  <tr>
    <td>Entidades Mensuráveis</td>
    <td>Quantidade de tarefas do processo sem associação com tarefas do projeto.</td>
  </tr>
  <tr>
    <td>Unidade de Medida</td>
    <td>Tarefas</td>
  </tr>
  <tr>
    <td>Intervalo de dados</td>
    <td>0 até a quantidade de tarefas definidas no Scrub.</td>
  </tr>
  <tr>
    <td>Tipo de Escala</td>
    <td>Razão</td>
  </tr>
  <tr>
    <td>Valores da Escala</td>
    <td>Números inteiros</td>
  </tr>
  <tr>
    <td>Função de Medição</td>
    <td>QAPSRT = quantidade de atividades do processo que não possuem relação com as tarefas do projeto</td>
  </tr>
  <tr>
    <td>Momento de Medição</td>
    <td>Final do projeto</td>
  </tr>
  <tr>
    <td>Procedimento de Medição</td>
    <td>Ao final do projeto, determinar quais atividades do Scrub possuem pelo menos uma tarefa do projeto relacionada, por observação do campo <i>Task Def</i> das tarefas no RedMine. Depois, comparar com o processo e contar quantas atividades não são contempladas.</td>
  </tr>
  <tr>
    <td>Ferramentas</td>
    <td>RedMine</td>
  </tr>
  <tr>
    <td>Repositório de Dados</td>
    <td>RedMine</td>
  </tr>
  <tr>
    <td>Agentes</td>
    <td>Desenvolvedores: cálculo da métrica</td>
  </tr>
  <tr>
    <td>Fonte</td>
    <td>Elaborada pela equipe</td>
  </tr>
</table>
<br>

#### Indicador 3: Índice de defeitos encontrados na fase de testes

<table>
  <tr>
    <td><strong>Característica</strong></td>
    <td><strong>Descrição</strong></td>
  </tr>
  <tr>
    <td>Mnemônico</td>
    <td>In_Dfi (i corresponde ao número da iteração)</td>
  </tr>
  <tr>
    <td>Definição</td>
    <td>Razão entre o número de testes nos quais foram encontrados defeitos e o número de testes realizados na iteração</td>
  </tr>
  <tr>
    <td>Objetivos</td>
    <td>1.2.1.1: Caracterizar densidade de defeitos encontrados em testes do <i>software</i></td>
  </tr>
  <tr>
    <td>Questões</td>
    <td>3: Quantos defeitos foram encontrados nos testes?</td>
  </tr>
  <tr>
    <td>Entidades Mensuráveis</td>
    <td>Número de testes nos quais foram encontrados defeitos e número de testes realizados na iteração.</td>
  </tr>
  <tr>
    <td>Unidade de Medida</td>
    <td>Adimensional.</td>
  </tr>
  <tr>
    <td>Intervalo de dados</td>
    <td>0 a 100%</td>
  </tr>
  <tr>
    <td>Tipo de Escala</td>
    <td>Razão</td>
  </tr>
  <tr>
    <td>Valores da Escala</td>
    <td>Números reais</td>
  </tr>
  <tr>
    <td>Função de Medição</td>
    <td>In_Dfi = 100 * (TST_Dfi / TSTi), onde TST_Dfi é a quantidade de testes com defeitos e TSTi é a quantidade de testes realizados em uma iteração i.</td>
  </tr>
  <tr>
    <td>Momento de Medição</td>
    <td>Final de uma iteração.</td>
  </tr>
  <tr>
    <td>Procedimento de Medição</td>
    <td>Ao executar os casos de teste, registrar o total de casos executados e a quantidade de testes que falharam.</td>
  </tr>
  <tr>
    <td>Ferramentas</td>
    <td>Casos de teste, Selenium IDE</td>
  </tr>
  <tr>
    <td>Repositório de Dados</td>
    <td>Casos de teste</td>
  </tr>
  <tr>
    <td>Agentes</td>
    <td>Desenvolvedores: execução dos casos e coleta das medidas</td>
  </tr>
  <tr>
    <td>Fonte</td>
    <td>[1]</td>
  </tr>
</table>
<br>

#### Indicador 4: Grau de atendimento aos requisitos funcionais

<table>
  <tr>
    <td><strong>Característica</strong></td>
    <td><strong>Descrição</strong></td>
  </tr>
  <tr>
    <td>Mnemônico</td>
    <td>G_RFi (i corresponde ao número da iteração)</td>
  </tr>
  <tr>
    <td>Definição</td>
    <td>Razão entre o número de requisitos funcionais que foram atendidos e o número total de requisitos funcionais.</td>
  </tr>
  <tr>
    <td>Objetivos</td>
    <td>1.2.1.2: Caracterizar número de requisitos atendidos em uma iteração</td>
  </tr>
  <tr>
    <td>Questões</td>
    <td>4: Quantos requisitos foram atendidos em uma iteração?</td>
  </tr>
  <tr>
    <td>Entidades Mensuráveis</td>
    <td>Número de requisitos funcionais que foram atendidos e número total de requisitos funcionais.</td>
  </tr>
  <tr>
    <td>Unidade de Medida</td>
    <td>Adimensional.</td>
  </tr>
  <tr>
    <td>Intervalo de dados</td>
    <td>0 a 100%</td>
  </tr>
  <tr>
    <td>Tipo de Escala</td>
    <td>Razão</td>
  </tr>
  <tr>
    <td>Valores da Escala</td>
    <td>Números reais</td>
  </tr>
  <tr>
    <td>Função de Medição</td>
    <td>G_RFi = 100 * (RF_ati / RFi), onde RF_ati é a quantidade de requisitos funcionais atendidos na iteração i e RFi é o total de requisitos funcionais na iteração i.</td>
  </tr>
  <tr>
    <td>Momento de Medição</td>
    <td>Final de uma iteração.</td>
  </tr>
  <tr>
    <td>Procedimento de Medição</td>
    <td>Ao final de uma iteração, inspecionar o documento de requisitos e verificar quantos requisitos funcionais são atendidos pelo sistema e a quantidade total de requisitos funcionais ao final desta iteração (considera-se que é possível o documento de requisitos sofrer alterações em uma iteração posterior).</td>
  </tr>
  <tr>
    <td>Ferramentas</td>
    <td>Documento de requisitos, Sistema</td>
  </tr>
  <tr>
    <td>Repositório de Dados</td>
    <td>Documento de requisitos</td>
  </tr>
  <tr>
    <td>Agentes</td>
    <td>Desenvolvedores ou Gerentes de Projeto: inspeção do documento, comparação com o sistema, cálculo da métrica</td>
  </tr>
  <tr>
    <td>Fonte</td>
    <td>Adaptada da medida homônima definida em [1]</td>
  </tr>
</table>
<br>

#### Indicador 5: Taxa de Dívida Técnica

<table>
  <tr>
    <td><strong>Característica</strong></td>
    <td><strong>Descrição</strong></td>
  </tr>
  <tr>
    <td>Mnemônico</td>
    <td>TDTi (i indica o número da iteração)</td>
  </tr>
  <tr>
    <td>Definição</td>
    <td>Quantifica a dívida técnica carregada entre duas iterações.</td>
  </tr>
  <tr>
    <td>Objetivos</td>
    <td>1.3.1: Caracterizar percentual de pontos de tarefas entregues no prazo</td>
  </tr>
  <tr>
    <td>Questões</td>
    <td>5: Quantas tarefas não foram feitas de uma iteração para outra?</td>
  </tr>
  <tr>
    <td>Entidades Mensuráveis</td>
    <td>Tarefas de uma iteração que não foram realizadas dentro do prazo.</td>
  </tr>
  <tr>
    <td>Unidade de Medida</td>
    <td>Adimensional.</td>
  </tr>
  <tr>
    <td>Intervalo de dados</td>
    <td>0 a 100%</td>
  </tr>
  <tr>
    <td>Tipo de Escala</td>
    <td>Razão</td>
  </tr>
  <tr>
    <td>Valores da Escala</td>
    <td>Números reais</td>
  </tr>
  <tr>
    <td>Função de Medição</td>
    <td>TDTi = 100 * (NTDTi/NTi), onde NTDTi é o número de tarefas em dívida técnica na iteração i e NTi é o número de tarefas da iteração i.</td>
  </tr>
  <tr>
    <td>Momento de Medição</td>
    <td>Final de uma iteração.</td>
  </tr>
  <tr>
    <td>Procedimento de Medição</td>
    <td>Inspecionar pelo RedMine quantas tarefas de uma iteração não foram cumpridas, e usar esse valor junto com o total de tarefas para a iteração para calcular a métrica.</td>
  </tr>
  <tr>
    <td>Ferramentas</td>
    <td>RedMine</td>
  </tr>
  <tr>
    <td>Repositório de Dados</td>
    <td>RedMine</td>
  </tr>
  <tr>
    <td>Agentes</td>
    <td>Desenvolvedores: coleta das quantidades necessárias e cálculo da métrica</td>
  </tr>
  <tr>
    <td>Fonte</td>
    <td>[1]</td>
  </tr>
</table>
<br>

[Topo](#plano-de-medição-organizacional)

## 3. Recursos

### 3.1. Perfil do Recurso Humano
Os agentes envolvidos na medição não necessitam de conhecimentos especiais para calcular as métricas. Apenas necessitam de acesso aos artefatos, às tarefas definidas pelo Scrub, ao sistema desenvolvido e ao RedMine.

### 3.2. Infra-estrutura
A medição das métricas propostas requer o uso do RedMine, sistema de gestão de projetos já instalado e hospedado para o projeto, e o acesso aos artefatos, hospedados na Wiki do repositório do GitHub para esse projeto.

[Topo](#Plano-de-Medição-Organizacional)

## 4. Riscos

Não foram identificados riscos que possam afetar a execução de uma medição.

[Topo](#plano-de-medição-organizacional)

## 5. Referências

[1] Raquel Aparecida Pegoraro, Métricas de Avaliação para Abordagens Ágeis em Processos de Software - Tese de Doutorado - Escola de Engenharia da UFRGS, Programa de Pós-Graduação em Engenharia de Produção - Porto Alegre, 2014

[Topo](#plano-de-medição-organizacional)