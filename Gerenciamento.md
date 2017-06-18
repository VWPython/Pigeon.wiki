## Planos de risco e cronograma

## Sumário

1. <a href="#objetivos">Objetivos.</a>
1. <a href="#riscos">Riscos.</a>
1. <a href="#tabela">Tabela dos riscos encontrados</a>
1. <a href="#qualidade">Qualificação dos riscos</a>
1. <a href="#controle">Controle de riscos</a>
1. <a href="#cronograma">Cronograma</a>
1. <a href="#analise">Análise e Resultados</a>

***

<a name="objetivos"></a>
## 1. Objetivos

Tem como objetivo a identificação dos possíveis riscos envolvidos no projeto Pigeon, tal como os planos para tratamento.

<a name="riscos"></a>
## 2. Riscos

Todos os riscos já identificados e futuros riscos serão documentados e apresentados neste documento, contendo suas características e possíveis soluções.

### 2.1 Processo de gerenciamento de riscos

Visa definir um processo para qual os membros da equipe de gerência devem seguir para controle dos riscos no projeto.

|Processo|Descrição|
|:------:|:--------|
|Identificar riscos|Visa identificar os riscos que podem atrapalhar o projeto|
|Analisar riscos|Visa planejar como os riscos que possam vir ocorrer serão controlados ou resolvidos.|
|Controlar riscos|Visa acompanhar os riscos durante o período do projeto, avaliando a forma de resolução dos mesmos durante toda a vida útil do projeto.|

<a name="tabela"></a>
## 3. Tabela dos riscos encontrados

Todos os riscos encontrados que podem prejudicar de alguma forma o projeto.

|Risco|Impacto|Principais causas|
|:---:|:-----:|:----------------|
|Desistência|Projeto não será concluído até o fim das aulas|Desmotivação ou falta de conhecimento|
|Falha no planejamento do projeto|Projeto incompleto até a data estipulada|Inexperiência da equipe|
|Mudanças no escopo|Ajustes em toda a documentação e funcionalidades do projeto|Falha de planejamento|
|Não cumprimento do escopo|Projeto final faltando funcionalidades|Falta de conhecimento ou motivação|
|Baixo domínio sobre a tecnologia|Implementações incorretas, necessitando de refatorações e aumentando o custo do projeto|Falta de conhecimento|
|Funcionalidades com maior dificuldade que o esperado|Aumento do tempo de desenvolvimento do projeto, aumentando o custo|Falta de conhecimento|
|Não respeito aos prazos e cronogramas|Atraso no desenvolvimento das atividades e entregas|Falta de comprometimento|
|Arquitetura não estar sólida para a construção do sistema|Possibilidade de a aplicação não conseguir ser construída e entregue|Falta de priorização e comprometimento|


<a name="qualidade"></a>
## 4. Qualificação dos riscos

### 4.1 Probabilidade de impacto dos riscos

A seguir está a probabilidade de impacto dos riscos

|Probabilidade|Intervalo|Peso|
|:-----------:|:-------:|:--:|
|Muito baixa  |0-20%  |1|
|Baixa        |21-40% |2|
|Moderada     |41-60% |3|
|Alta         |61-80% |4|
|Muito alta   |81-100%|5|

O impacto mede o quão prejudicial um risco é ao projeto como um todo, a seguir, está demonstrado como o impacto será representado.

|Impacto|Descrição|Peso|
|:-----------:|:-------:|:--:|
|Muito baixa  |Impacto no projeto não é expressivo|1|
|Baixa        |Impacto pouco expressivo|2|
|Moderada     |Pode prejudicar o projeto de maneira moderada|3|
|Alta         |Prejudica o andamento do projeto|4|
|Muito alta   |Prejudica gravemente o andamento do projeto|5|

### 4.2 Matriz de probabilidade de impacto

|Probabilidade|1|2|3|4|5|
|:-----------:|:-:|:-:|:-:|:-:|:-:|
|**1**|1|2 |3 |4 |5 |
|**2**|2|4 |6 |8 |10|
|**3**|3|6 |9 |12|15|
|**4**|4|8 |12|16|20|
|**5**|5|10|15|20|25|

Com o resultado da matriz de probabilidade, temos a seguinte estratégia de gerenciamento de riscos.

* **Aceitação do risco**: Não fazer nada a respeito do risco, porém tentar resolver o problema que será gerado no projeto, isso significa que se o problema realmente acontecer, vai lidar com ele, em vez de antecipar qualquer esforço para impedir que ocorra.

* **Mitigação do risco**: Limitar o impacto de um risco agindo antes dele acontecer.

* **Prevenção do risco**: Evitar completamente o risco, trata-se de fazer mudanças (às vezes drásticas) em seu plano do projeto e cronograma, para evitar o problema em potencial.


|Nível de prioridade|Intervalo da matriz|Ação a ser tomada|
|:-----------------:|:-----------------:|:----------------|
|Baixo|1-5  |Aceitação do risco|
|Médio|6-14 |Mitigação do risco|
|Alto |15-25|Prevenção do risco|

<a name="controle"></a>
## 5. Controle de riscos

|Risco|Probabilidade|Impacto|Prioridade|Estratégia de controle|Responsável|
|:---:|:------------|:------|:---------|:---------------------|:----------|
|Desistência|5 - Muito alta|5 - muito alto|25 - Alto: Prevenção do risco|Continuar trabalhando no projeto com a equipe que sobrar e aumentar a produtividade|Todos|
|Falha no planejamento do projeto|2 - Baixa|4 - Alto|8 - Médio: Mitigação do risco|Planejar novamente o projeto|Todos|
|Mudanças no escopo|2 - Alta|4 - Alto|8 - Medio: Mitigação do risco|Ajustar e priorizar os documentos e funcionalidades|Todos|
|Não cumprimento do escopo|4 - Alta|2 - Baixo|8 - Médio: Mitigação do risco|Diminuir o escopo|Todos|
|Baixo domínio sobre a tecnologia|4 - Alta|5 - Muito alta|20 - Alto: Prevenção do risco|Treinamentos constantes sobre os diversos aspectos da tecnologia empregada|Todos|
|Funcionalidades com maior dificuldade que o esperado|3 - Alta|4 - Alto|12 - Médio: Mitigação do risco|Estudo prévio sobre as tecnologias mais desafiadoras relativas ao projeto|Todos|
|Não respeito aos prazos e cronogramas|5 - Muito Alta|3 - Moderado|15 - Alto: Prevenção do risco|Comprometimento constante para manter o alinhamento as atividades e datas de entrega|Todos|
|Arquitetura não estar sólida para a construção do sistema|4 - Alto|5 - Muito alta|20 - Alto: Prevenção do risco|Implementar as funcionalidades críticas primeiro para validar a arquitetura utilizada|Todos|

<a name="cronograma"></a>
## 6. Cronograma

![img](https://user-images.githubusercontent.com/14116020/27264143-038545be-544f-11e7-9aff-c84bad32f9d9.png)
