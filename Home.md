![](images/logo_big.png)

O objetivo do ETL4LOD é fornecer uma framework amigável ao usuário que permita a manutenção da etapa de publicação do ciclo de vida de dados do tipo LOD.

A figura 1 apresenta as principais etapas envolvidas nesse ciclo de vida:

![Ciclo de publicação LOD](images/lodcycle.png)

Para garantir uma interface que seja amigável ao usuário e tirar proveito de funcionalidades já existentes, o ETL4LOD foi criado como uma extensão ao Pentaho Data Integration, também conhecido como Kettle.

Uma extensão do Kettle é um conjunto de plugins, ou steps, desenvolvidos em Java que são integrados a ferramenta e podem ser usados em conjunto com os outros steps já existentes. Portanto, o ELT4LOD é um conjunto de plugins voltados especificamente para o trabalho com Linked Data.

A mecânica drag&drop contida no Kettle garante uma ótima usabilidade para o usuário final, que precisa apenas selecionar entre uma lista de opções que se aplicam ao processo sendo criado, e arrastá-la para a área de trabalho do Kettle para uso. Já a existência de steps feitos especificamente para processos de ETL no Kettle permite que o processo de publicação do ciclo de vida de dados ligados seja feito todo dentro do Kettle.

Em sua versão inicial, o ETL4LOD foi criado para trabalhar com a versão 4.4.0 do Kettle. O objetivo deste trabalho é dualmente atualizar o ETL4LOD e suas dependências para trabalhar na versão mais recente do Kettle, e melhorar a usabilidade e funcionalidades já existentes na ferramenta.

Mais informações sobre o que foi atualizado podem ser encontradas em [changelog](changelog).

# Ciclo de Vida de LOD

O ciclo de vida para publicação de dados do tipo LOD na web é dividido em três etapas: pré-processamento, triplificação e ligação. Os steps criados para o ETL4LOD+ se encaixam em sua maioria na etapa de triplificação, enquanto que os steps já existentes no Kettle são usados na etapa de pré-processamento.

## Pré-processamento

A etapa de pré-processamento é a que envolve o trabalho sobre um dado bruto, geralmente um arquivo csv, texto ou excel, visando tirar as inconsistências desses dados e prepará-los para o processo de triplificação.

O pré-processamento de dados no Kettle pode ser subdivido em duas etapas: entrada de dados e trabalho sobre os dados, que no kettle é traduzido em um conjunto de pastas: Input, Output, Transform, Flow, Scripting, Lookup e Joins. Essas pastas podem ser consideradas as mais importantes para todo o processo de limpeza de dados feitos no Kettle, envolvendo ou não a triplificação de dados. 

## Input: Entrada de dados

A entrada de dados envolve steps que sejam usados para carregar os dados necessários para o Kettle, estejam eles em arquivos de texto, xml, csv ou em um banco de dados. Os steps mais usados para o trabalho com dados interligados são:

| Step | Descrição |
| :---: | :--- |
| ![](images/text_input_step.png) | Leitura de arquivos de quaisquer arquivos de texto |
| ![](images/csv_input_step.png) | Leitura de arquivos de texto separados por vírgula |
| ![](images/table_input_step.png) | Leitura de uma tabela num banco de dados |
| ![](images/excel_input_step.png) | Leitura de um arquivo xls ou xlst |
| ![](images/json_input_step.png) | Leitura de um arquivo json ou json-ld |
| ![](images/xml_input_step.png) | Leitura de arquivos xml, incluindo owl ou rdf |

Os steps de entrada de dados geralmente possuem um step correspondente para a saída de dados, na pasta Output, que permite salvar os dados naquele formato. Como o processo de triplificação geralmente envolve salvar os dados num endpoint sparql ou em rdf não falaremos sobre todos esses steps de saída.

### Transform

Nesta categoria se encontram os steps que servem para modificar as entradas em um fluxo já existente do Kettle. Abaixo seguem alguns dos steps mais usados desta categoria:

| Step | Descrição |
| :---: | :--- |
| <img src="images/calculator_icon.png" width="250" height="60"> | Permite que operações númericas sejam feitas entre duas colunas do fluxo, como a soma entre a coluna A e a coluna B (A+B). |
| ![Replace in String](images/replace_icon.png) | Permite substituir uma string (ou substring) numa coluna A com um valor de outro campo ou um valor fixo dado um [regex do kettle](https://wiki.pentaho.com/display/EAI/Regex+Evaluation). Esse step é útil para remover, por exemplo, tudo o que não é caracter A-Za-z de uma String. |
| ![Select Values](images/select_icon.png) | Permite renomear colunas, adicionar metadados a colunas, ou remover colunas do fluxo. |
| ![Sort Rows](images/sort_icon.png) | Ordena todo o fluxo por uma coluna |
| ![Split Fields](images/split_icon.png) | Quebra uma coluna em N outras colunas dado um delimitador. Pode ser usado, por exemplo, para separar 20/10/2018 em 20 10 2018 quando quebrados pelo delimitador / |
| ![String Operations](images/operations_icon.png) | Permite aplicar operações como converter para lowercase em Strings |
| ![Strings Cut](images/cut_icon.png) | Permite extrair uma substring de uma string no fluxo | 

### Flow

Nesta categoria estão as condicionais do Kettle. Elas servem para separar ou para o fluxo dependendo de alguma condição específica. 

| Step | Descrição |
| :---: | :--- |
| ![Abort](images/abort_icon.png) | Força uma transformação a terminar quando chega nesse step. É útil para parar uma transformação caso uma condição seja verdadeira. |
| ![Dummy](images/dummy_icon.png) | Não faz nada. É bom para testes de preview ou para juntar fluxos diferentes. |
| ![Filter Rows](images/filter_icon.png)  | É o if-then-else do Kettle |
| ![Switch / Case](images/switch_icon.png)| É o switch case do Kettle |

### Scripting

Nesta categoria estão os steps que permitem a execução de um script em alguma linguagem aceita pela Kettle, como SQL ou javascript. 

 Step | Descrição |
| :---: | :--- |
| ![Formula](images/formula_icon.png) | É usado para criar fórmulas com Strings ou números. É útil para adicionar "<>" as URI do fluxo. |
| ![Modified Java Script Value](images/javascript_icon.png) | É um step que só deve ser usado como último recurso por ser lento. Permite executar um script javascript nas colunas do fluxo. |

### Lookup

Nesta categoria encontram-se os steps para busca de dados em bancos, fluxos ou páginas da web.

| Step | Descrição |
| :---: | :--- |
| ![Database Lookup](images/lookup_icon.png) | Faz um select em uma tabela do banco de dados e retorna as colunas selecionadas para o fluxo |

### Joins

Nesta categoria estão os steps para unir dois fluxos de entrada em um de saída.

| Step | Descrição |
| :---: | :--- |
| ![Merge Join](images/merge_icon.png) | Faz literalmente um join (LEFT, FULL, RIGHT) entre duas tabelas ou fluxos do Kettle |


## LinkedDataBR: Triplificação

Nesta categoria estão todos os plugins criados para o ETL4LOD+ que servem para criação de dados conectados.

| Plugin | Manual | Descrição |
| :---: | :---: | :--- |
| ![](images/annotator_icon.png) | [link](annotator) | Anota uma tripla com termos de vocabulários e ontologias |
| ![](images/datacube_icon.png) | [link](data-cube) | Permite trabalhar com o vocabulário DataCube |
| ![](images/dpm_icon.png) | [link](data-property-mapping) | Mapeia triplas RDF, onde o objeto é um valor literal |
| ![Graph Semantic Level Marker](images/semantic_marker_icon.png) | [link](graph-semantic-level-marker) | Analisa um Grafo RDF de entrada e anota suas triplas com um nível semântico |
| ![Graph Sparql Endpoint](images/graph_sparql_icon.png) | [link](graph-sparql-endpoint) | Executa queries do tipo CONSTRUCT ou DESCRIBE num Endpoint SPARQL e retorna um grafo RDF |
| ![Graph Triplify](images/graph_triplify_icon.png) | [link](graph-triplify) | Converte um grafo RDF em triplas no formato N-Triples |
| ![](images/link_icon.png) | [link](Link-Discovery-Tool) | Faz a ligação de arquivos e sparql endpoints usando o silk |
| ![](images/ng_icon.png) | [link](ntriples-generator) | Converte sentenças RDF em NTriple |
| ![](images/opm_icon.png) | [link](object-property-mapping) | Mapeia triplas RDF, onde o objeto de saída é uma URI |
| ![](images/suo_icon.png) | [link](sparql-update-output) | Carrega triplas RDF em um banco de triplas como o Vituoso |
| ![](images/se_icon.png) | [link](sparql-endpoint) | Extrai dados de um SPARQL Endpoint |
| ![](images/srq_icon.png) | [link](sparql-run-query) | Executa uma query SPARQL |
| ![](images/owlinput_icon.png) | [link](owl-input) | Gerencia e busca ontologias e vocabulários |
| ![](images/turtlegenerator_icon.png) | [link](turtle-generator) | Converte arquivos .csv para .ttl |

## Boas Práticas do Kettle

Na criação de fluxos no Kettle, algumas boas práticas podem ser adotadas:

1) **Sempre nomeie os steps utilizados no seu fluxo.** Cada step no Kettle é como uma variável num código, e um código legível precisa ter suas variáveis bem nomeadas. Portanto, é importante sempre dar um nome semântico aos steps utilizados.

![Do it, dont do it](images/yes_no_naming.png)

2) **Fluxos devem preferencialmente ir de cima para baixo.** É uma boa prática do kettle que todas as setas do seu fluxo sempre apontem para baixo. Dessa forma, a leitura do .ktr fica mais fluída e fica mais simples saber de onde o fluxo vem e para onde o fluxo vai.

![Do it, dont do it](images/yes_no_structuring.png)

3) **Quando necessário, use a caixa de comentários do Kettle para explicar o seu fluxo.** Alguns fluxos ficam inevitavelmente complexos. Por esse motivo, o Kettle permite que notas sejam adicionadas ao seu fluxo (só clicar com o botão direito no ktr). Essas notas podem ser usadas para explicar um pedaço complexo do seu fluxo ou organizar melhor o fluxo.

![Do it, dont do it](images/yes_no_commenting.png)

4) **Use variáveis do Kettle.** O Kettle permite a adição de variáveis de ambiente que devem ser usadas quando o seu fluxo possuir algum input/output específico da sua máquina ou execução. Se um fluxo possui uma entrada de dados, não se deve colocar, por exemplo, o caminho /dados/rdf/ontologia.owl no step. Esse tipo de dado que precisa ser substituído dependendo de onde o ktr é executado deveria ficar em uma variável ${OWLINPUT}. Dessa forma quando outra pessoa tiver de executar o seu fluxo não será necessário alterar nenhum step, somente as variáveis do ambiente. 

![Do it, dont do it](images/yes_no_variables.png)

5) **Use a opção de alinhar e distribuir do Kettle.** O Kettle possui a opção no botão direito do mouse de alinhar/distribuir os steps selecionados. Essa função é boa para ordenar os steps para que eles sempre fiquem na mesma posição e com a mesma quantidade de espaço entre eles. 

![Do it, dont do it](images/yes_no_alignment.png)

