# Plano de Medição Organizacional

#### Conteúdo
1. [Escopo](#1-Escopo)  
1.1 [Contexto Organizacional](#1.1-contexto-organizacional)  
1.2 [Problemas](#1.2-problemas)  
1.3 [Motivação](#1.3-motivação)  
1.4 [Glossário de Termos](#1.4-glossário-de-termos)  
2. [Plano GQ(I)M](#2-Plano-GQ(I)M)  
2.1 [Modelo GQ(I)M](#2.1-modelo-gq(i)m)  
2.2 [Definição Operacional de Indicadores](#2.2-definição-operacional-de-indicadores-e-respectivas-medidas)  
3. [Recursos](#3-Recursos)  
3.1 [Perfil do Recurso Humano](#3.1-perfil-do-recurso-humano)  
3.2 [Infra-estrutura](#3.2-infra-estrutura)  
4. [Riscos](#4-Riscos)  
4.1 [Pressupostos](#4.1-pressupostos)  
4.2 [Gestão de Riscos](#4.2-gestão-de-riscos)  
4.3 [Avaliação](#4.3-avaliação)  
5. [Referências](#5-Referências)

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

[Topo](#Plano-de-Medição-Organizacional)

## 2. Plano GQ(I)M

### 2.1. Modelo GQ(I)M

- Objetivo 1: Obter nota 10 na disciplina até 12/2017
    - Objetivo 1.1: Entregar Projeto
        - Objetivo 1.1.1: Elaborar Artefatos
            - Objetivo 1.1.1.1: Elaborar Documentos de Descrição do Sistema (Casos de Uso, Requisitos e Diagrama de Classes)
            - Objetivo 1.1.1.2: Elaborar Plano de Medição
                - Objetivo 1.1.1.2.1: Elaborar Objetivos, Métricas e Indicadores

        - Objetivo 1.1.2: Desenvolvimento
            - Questão 1: Quanta dívida técnica foi gerada ao final de uma iteração?
                - Métrica: Taxa de Dívida Técnica

            - Questão 2: As estimativas de tempo dadas às tarefas foram adequadas ao processo de desenvolvimento?
                - Métrica: Taxa de Acerto na Estimativa de Tempo das Tarefas

            - Questão 3: Quantos requisitos foram atendidos?
                - Métrica: Taxa de Cumprimento dos Requisitos

    - Objetivo 1.2: Assimilar conteúdo teórico

    - Objetivo 1.3: Fazer a prova do dia 16/10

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

[Topo](#Plano-de-Medição-Organizacional)

## 3. Recursos

### 3.1. Perfil do Recurso Humano

### 3.2. Infra-estrutura

[Topo](#Plano-de-Medição-Organizacional)

## 4. Riscos

### 4.1. Pressupostos

### 4.2. Gestão de Riscos

### 4.3 Avaliação

[Topo](#Plano-de-Medição-Organizacional)

## 5. Referências

* Raquel Aparecida Pegoraro, Métricas de Avaliação para Abordagens Ágeis em Processos de Software - Tese de Doutorado - Escola de Engenharia da UFRGS, Programa de Pós-Graduação em Engenharia de Produção - Porto Alegre, 2014

[Topo](#Plano-de-Medição-Organizacional)