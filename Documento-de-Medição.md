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
4.1 [Pressupostos](#41-pressupostos)  
4.2 [Gestão de Riscos](#42-gestão-de-riscos)  
4.3 [Avaliação](#43-avaliação)  
5. [Referências](#5-referências)

## 1. Escopo

### 1.1. Contexto Organizacional

O tema proposto para o trabalho é um sistema que permita a gerência de disciplinas de um programa de pós-graduação. Tal gerência envolve desde o cadastro da disciplina no sistema até a inscrição de alunos na mesma e posterior atribuição de notas aos mesmos pelo professor responsável. O sistema deve ser desenvolvido no *framework JHipster*. Os requisitos podem ser vistos no Documento de Requisitos.

### 1.2. Problemas

As seguintes questões foram consideradas de interesse para se investigar em uma medição:

- Ao final de uma iteração, há divida técnica (consequências de tarefas de desenvolvimento ou elaboração de artefatos incompletas ou imaturas, que se tornam problemas a serem resolvidos no futuro)?

- Dificuldade de atribuir tempos de execução para cada tarefa, devido à falta de experiência da equipe com processos de desenvolvimento de *software* e com o *JHipster*.

- Quanto dos requisitos propostos no documento foi cumprido?


### 1.3. Motivação

As motivações para elaborar um plano com essas métricas foram:

- Determinar a necessidade de retrabalho na próxima iteração do projeto;

- Obter mais conhecimento sobre o tempo necessário para cumprir as tarefas de desenvolvimento com essa ferramenta;

- Quantificar a qualidade do projeto com base nos requisitos propostos.

### 1.4. Glossário de Termos

[Topo](#plano-de-medição-organizacional)

## 2. Plano GQ(I)M

### 2.1. Modelo GQ(I)M

- Objetivo 1: Obter nota 10 na disciplina até 12/2017
    - Objetivo 1.1: Executar projeto conforme processo
        - Objetivo 1.1.1: Caracterizar quantidade de tarefas sem relação com atividades do processo
            - Questão 1: Como medir quantas tarefas do projeto não possuem relação com atividades do processo?
                - Indicador 1: Taxa de Tarefas sem Relação com Processo
        - Objetivo 1.1.2: Caracterizar quantidade de atividades do processo sem relação com tarefas
            - Questão 2: Como determinar quantas atividades do processo não têm relação com tarefas do projeto?
                - Indicador 2: Taxa de Atividades do Processo sem Relação com Tarefas

    - Objetivo 1.2: Entregar artefatos com 80% de aceitação do cliente
        - Objetivo 1.2.1: Avaliar qualidade do artefato entregue
            - Objetivo 1.2.1.1: Caracterizar densidade de defeitos encontrados em testes do *software*
                - Questão 3: Como determinar quantos defeitos foram encontrados nos testes?
                    - Indicador 3: Densidade de Defeitos encontrados em Testes

            - Objetivo 1.2.1.2: Caracterizar número de defeitos encontrados em revisão por artefato
                - Questão 4: Quantos defeitos foram encontrados nas revisões dos artefatos?
                    - Indicador 4: Densidade de Defeitos encontrados em Revisões

    - Objetivo 1.3: Entregar 100% das tarefas da iteração no prazo
        - Objetivo 1.3.1: Caracterizar percentual de pontos de tarefas entregues no prazo
            - Questão 5: Como determinar quantas tarefas não foram feitas de uma iteração para outra?
                - Indicador 5: Taxa de Dívida Técnica

    - Objetivo 1.4: Executar de 15% a 25% das tarefas por membro da equipe
        - Objetivo 1.4.1: Caracterizar a quantidade de pontos de tarefas realizadas por membro da equipe
            - Questão 6: Como determinar quantos defeitos foram encontrados nos testes?
                - Indicador 6: Pontos de Tarefas Realizadas

### 2.2. Definição operacional de indicadores e respectivas medidas


#### Taxa de Dívida Técnica

<table>
  <tr>
    <td><strong>Característica</strong></td>
    <td><strong>Descrição</strong></td>
  </tr>
  <tr>
    <td>Nome</td>
    <td>Taxa de Dívida Técnica</td>
  </tr>
  <tr>
    <td>Mnemônico</td>
    <td>TDT</td>
  </tr>
  <tr>
    <td>Descrição</td>
    <td>Quantifica a dívida técnica carregada entre duas iterações.</td>
  </tr>
  <tr>
    <td>Questão a ser respondida</td>
    <td>Quanta dívida técnica foi gerada ao final de uma iteração?</td>
  </tr>
  <tr>
    <td>Procedimento de Cálculo</td>
    <td>Razão entre o número de tarefas não cumpridas e a quantidade total de tarefas alocadas para a iteração.</td>
  </tr>
</table>
<br>

#### Taxa de Acerto na Estimativa de Tempo das Tarefas

<table>
  <tr>
    <td><strong>Característica</strong></td>
    <td><strong>Descrição</strong></td>
  </tr>
  <tr>
    <td>Mnemônico</td>
    <td>TAETT</td>
  </tr>
  <tr>
    <td>Descrição</td>
    <td>Indica o grau de adequação da estimativa de tempo atribuída às tarefas do projeto.</td>
  </tr>
  <tr>
    <td>Questão a ser respondida</td>
    <td>As estimativas de tempo dadas às tarefas foram adequadas ao processo de desenvolvimento?</td>
  </tr>
  <tr>
    <td>Procedimento de Cálculo</td>
    <td>Somatório das discrepância relativas entre o tempos estimados e os tempos levados para concluir todas as tarefas.</td>
  </tr>
</table>
<br>

#### Taxa de Cumprimento dos Requisitos

<table>
  <tr>
    <td><strong>Característica</strong></td>
    <td><strong>Descrição</strong></td>
  </tr>
  <tr>
    <td>Mnemônico</td>
    <td>TCR</td>
  </tr>
  <tr>
    <td>Descrição</td>
    <td>Indica o grau de adequação do projeto aos requisitos definidos no documento.</td>
  </tr>
  <tr>
    <td>Questão a ser respondida</td>
    <td>Quantos requisitos foram atendidos?</td>
  </tr>
  <tr>
    <td>Procedimento de Cálculo</td>
    <td>Razão entre a quantidade de requisitos cumpridos e a quantidade total de requisitos.</td>
  </tr>
</table>

[Topo](#plano-de-medição-organizacional)

## 3. Recursos

### 3.1. Perfil do Recurso Humano

### 3.2. Infra-estrutura

[Topo](#Plano-de-Medição-Organizacional)

## 4. Riscos

### 4.1. Pressupostos

### 4.2. Gestão de Riscos

### 4.3 Avaliação

[Topo](#plano-de-medição-organizacional)

## 5. Referências

* Raquel Aparecida Pegoraro, Métricas de Avaliação para Abordagens Ágeis em Processos de Software - Tese de Doutorado - Escola de Engenharia da UFRGS, Programa de Pós-Graduação em Engenharia de Produção - Porto Alegre, 2014

[Topo](#plano-de-medição-organizacional)