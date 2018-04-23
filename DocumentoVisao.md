# Sumário

[1. Introdução](#1-introdução)

 >[1.1 Finalidade](#11-finalidade)

 >[1.2 Escopo](#12-escopo)

 >[1.3 Definições, Acrônimos e Abreviações](#13-definições,-acrônimos-e-abreviações)

 >[1.4 Referências](#14-referências)

 >[1.5 Visão Geral do Documento](#15-visão-geral-do-documento)

[2. Posicionamento](#2-posicionamento)

 >[2.1 Oportunidade de Negócios](#21-oportunidade-de-negócios)

 >[2.2 Descrição do problema](#22-descrição-do-problema)

 >[2.3 Sentença de Posição do Produto](#23-sentença-de-posição-do-produto)

[3. Partes Envolvidas](#3-partes-envolvidas)

 >[3.1 Demografia dos Mercados](#31-demografia-dos-mercados)

 >[3.2	Resumo dos Envolvidos](#32-resumo-dos-envolvidos)

 >[3.3	Resumo dos Usuários](#33-resumo-dos-usuários)

 >[3.4 Ambiente do Usuário](#34-ambiente-do-usuário)

>[3.5 Perfis dos envolvidos](#35-perfis-dos-envolvidos)

 >[3.6 Perfis dos Usuários](#36-perfis-dos-usuários)

 >[3.7	Principais Necessidades dos Usuários ou dos Envolvidos](#37-principais-necessidades-dos-usuários-ou-dos-envolvidos)

 >[3.8	Alternativas e Concorrência](#38-alternativas-e-concorrência)

[4. Descrição da Solução](#4-descrição-da-solução)

  >[4.1	Perspectiva do Produto](#41-perspectiva-do-produto)

 >[4.2	Resumo dos Recursos](#42-resumo-dos-recursos)

  >[4.3	Suposições e Dependências](#43-suposições-e-dependências)

[5. Recursos do Produto](#5-recursos-do-produto)

[6. Restrições do Projeto](#6-requisitos-funcionais)

[7. Intervalos de Qualidade](#7-restrições)

[8. Outros Requisitos do Sistema](#8-intervalos-de-qualidade)

 >[8.1 Requisitos de Implementação](#81-requisitos-de-implementação)

 >[8.2 Requisitos de Sistema](#82-requisitos-de-sistema)

 >[8.3 Requisitos de Design](#83-requisitos-de-design)

 >[8.4 Requisitos de Portabilidade](#84-requisitos-de-portabilidade)

 >[8.5 Requisitos de Confiança](#85-requisitos-de-confiança)

 >[8.6 Requisitos de Privacidade](#85-requisitos-de-privacidade)


***

# 1. Introdução

<p align="justify"> &emsp;&emsp;O documento de visão define o escopo de alto nível e o propósito do software a ser desenvolvido. Esse visa estabelecer as expectativas e reduzir os riscos do produto protegendo o cliente e os desenvolvedores do projeto.</p>

## 1.1 Finalidade

<p align="justify"> &emsp;&emsp;O documento presente tem, por finalidade, apresentar e estabelecer uma visão ampla sobre o aplicativo da Máquina de Reciclagem de modo que deixe claro sua proposta, características e utilidade.</p>


## 1.2 Escopo

<p align="justify"> &emsp;&emsp;O App - Máquina de Reciclagem: aplicativo de gerenciamento de contas de usuários e suas bonificações. É um projeto desenvolvido por alunos (<strong>Elmar Roberto, Gabriel de Souza e Henrique Dutra</strong>) de Engenharia de <i>Software?</i>, Faculdade UnB Gama (FGA) da Universidade de Brasília (UnB).</p>

<p align="justify"> &emsp;&emsp;Esta plataforma vem para auxiliar no uso da Máquina Automática de Reciclagem, suprindo a necessidade de automatização da gerência de dados dos usuários. Os dados gerenciados são as bonificações vindas dos depósitos de garrafas, onde cada garrafa fornece uma quantia específica de crédito para descontos em estabelecimentos. É um trabalho baseado em projetos parecidos onde segue as mesmas propostas gerais, interligar tecnologicamente e financeiramente as pessoas que depositam garrafas com a máquina e seus dados gerados.</p>

<p align="justify"> &emsp;&emsp;A máquina será usada para armazenar as garrafas reciclavéis, sendo esta estabelecida em qualquer estabelecimento que tenha suporte para integração com o app. A descrição detalhada da máquina esta no repositório de relatórios.

<p align="justify"> &emsp;&emsp;O app, de forma geral, funcionará da seguinte maneira: iniciada a utilização da máquina, a mesma deverá ler um QrCode gerado pelo App, onde este servirá como reconhecimento do usuário ali presente. Após tal reconhecimento, o usuário deverá inserir as garrafas e o sistema da máquina deverá validar e contabilizar cada uma. Terminada a inserção, o app deverá ser atualizado automaticamente com os frutos das ações descritas e fornecer ao usuário os descontos acessíveis nos produtos do estabelecimento em que a máquina esta instalada.</p>

## 1.3 Definições, Acrônimos e Abreviações

* UnB - Universidade de Brasília
* FGA - Faculdade UnB Gama

## 1.4 Referências
><i>IBM Knowledge Center</i> - <b>Documento de Visão:</b> A estrutura de tópicos do documento de visão. Disponível em: <a href="https://www.ibm.com/support/knowledgecenter/pt-br/SSWMEQ_3.0.1/com.ibm.rational.rrm.help.doc/topics/r_vision_doc.htm" target="_blank">https://www.ibm.com/support/knowledgecenter/pt-br/SSWMEQ_3.0.1/com.ibm.rational.rrm.help.doc/topics/r_vision_doc.htm</a>. Acesso em: .17 mar. 2017;

>UOL - <b><i>Recicletool</i></b>. Disponível em: http://blogs.ne10.uol.com.br/mundobit/2015/08/11/maquina-de-reciclagem-da-dinheiro-a-usuario-como-recompensa/

>Estadão - <b><i>Pugedon</i></b>. Disponível em: http://economia.estadao.com.br/blogs/retratos-da-economia/embalagens-por-racao/

>Medium - <b>Retorna Machine</b>. Disponível em: https://medium.com/@spcidadegentil/m%C3%A1quina-de-reciclagem-gera-desconto-no-supermercado-1b883e714118

## 1.5 Visão Geral do documento

<p align="justify"> &emsp;&emsp;Neste documento de visão estão descritos os detalhes do planejamento e construção do <i>software</i> proposto. O documento apresentará os motivos que levaram o desenvolvimento do aplicativo que dará apoio ao projeto da Máquina de Reciclagem, apresentando a problemática, bem como quem está envolvido, desenvolvedores e usuários, e as funções do produto.</p>


# 2. Posicionamento
## 2.1 Oportunidade de Negócio

<p align="justify"> &emsp;&emsp;Pelo mundo já foram criadas algumas máquinas com a finalidade de auxílio na reciclagem, mas as formas de ganho ao usuário são diversificadas, algumas dão a oportunidade apenas de compartilhamento de seus feitos em redes sociais, outras trocam os pets por rações,  tem as que dão dinheiro e algumas fornecem descontos em estabelecimentos, sendo este projeto do último tipo citado.</p>

<p align="justify"> &emsp;&emsp;Sendo assim, o aplicativo oferecerá um serviço de facilitador no controle de bonificações ao usuário onde tal bonificação poderá ser um tipo de atrativo e <i>marketing</i> ao estabelecimento.</p>  

## 2.2 Descrição do Problema

<table class="tg">
  <tr>
    <td class="tg-s6z2">O problema de</td>
    <td class="tg-031e">Grande dispêndio de tempo para organizar tais dados de crédito de forma manual ou em um sistema único do estalecimento em que o usuário teria que se locomover até o local para verificar seus dados.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Afeta</td>
    <td class="tg-031e">A agilidade de controle dos créditos e interesse do usuário no uso da máquina</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Cujo impacto é</td>
    <td class="tg-031e">O alto custo de tempo no controle e perda de usuários por falta de comodidade.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Uma boa solução seria</td>
    <td class="tg-031e">A otimização e automoção do controle de tais créditos</td>
  </tr>
</table>

## 2.3 Sentença de Posição do Produto

<table class="tg">
  <tr>
    <td class="tg-s6z2">Para</td>
    <td class="tg-031e">Clientes do estabelecimento</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Que</td>
    <td class="tg-031e">Desejam receber créditos pelas ações de reciclagem </td>
  </tr>
  <tr>
    <td class="tg-s6z2">O App - Máquina de Reciclagem</td>
    <td class="tg-031e">É um aplicativo Android e IOS</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Que</td>
    <td class="tg-031e">Visa automatizar o controle de créditos do usuário </td>
  </tr>
  <tr>
    <td class="tg-s6z2">Diferente de</td>
    <td class="tg-031e"><i>Recicletool</i> e <i>Pugedon</i></td>
  </tr>
  <tr>
    <td class="tg-s6z2">Parecido com</td>
    <td class="tg-031e">Retorna Machine</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Nosso produto</td>
    <td class="tg-031e">Tem como objetivos atrair as pessoas à ação de reciclagem e fornecer controle automático aos seus dados de créditos de descontos em produtos.</td>
  </tr>

</table>

[Referências para os exemplos de produtos](#14-referências)

# 3. Descrições dos Envolvidos e dos Usuários

<p align="justify"> &emsp;&emsp;Os principais envolvidos neste projeto serão por parte da equipe de desenvolvimento, programadores e gestores e os orientadores da disciplina onde o produto está sendo construído.</p>

<p align="justify"> &emsp;&emsp;Já os usuários que irão interagir comercialmente, serão os clientes dos estabelecimentos e os próprios estabelecimentos.</p>

## 3.1 Demografia dos Mercados
<p align="justify"> &emsp;&emsp;Este é um produto que tem como objetivo prioritário o incetivo à nobre causa da reciclagem.

## 3.2 Resumo dos Envolvidos

| Nome 	| Descrição 	| Responsabilidades 	|
|-------------------------------------------------------	|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|------------------------------------------------------------------------------------------------------------------------------------------------	|
| Equipe de Desenvolvimento 	| Estudantes da disciplina Projeto Integrador II, ministrada na Universidade do Gama (FGA - UnB). 	| Desenvolvimento e testes do <i>Software</i>. 	|
| Equipe de Gestão de Projetos 	| Estudantes da disciplina Projeto Integrador II, ministrada na Universidade do Gama (FGA - UnB). 	| Gerenciamento do desenvolvimento do <i>software</i>, identificando problemas e indicando possíveis soluções. 	|
| Cliente 	| Professores da disciplina. 	| Esclarecer as aplicações do <i>software</i>.  	|
| Patrocinador 	| Professores da Universidade de Brasília, no campus Faculdade Gama (FGA - UnB), da disciplinas Projeto Integrador II. 	| Orientar as equipe de desenvolvimento e gestão em eventuais dúvidas. 	|

## 3.3 Resumo dos Usuários

| 	Nome	|                            	Descrição                           	|                                                 	Responsabilidades                                                	|
|:-----------:|:----------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------------------------------:|
| Clientes do estabelecimento |  Clientes que buscam descontos no estalecimento. | Ter acesso a conta individual e visualização e controle de créditos já adquiridos. |
|  Estabelecimento  | Empresa que adquirir a máquina.| Definir os descontos por cada garrafa e disponibilizar os produtos acessíveis a tal ação.|                      

## 3.4 Principais Necessidades dos Usuários e dos Envolvidos

<p align="justify"> &emsp;&emsp;Os usuários utilizarão a aplicação em seu celular com o sistema operacional <i>Android</i> ou <i>IOS</i> durante o período da matéria ministrada ou enquanto necessitarem das informações contidas no <i>software</i>.</p>

## 3.5 Perfis dos Envolvidos

### 3.5.1 Equipe de Gestão

<table class="tg">
  <tr>
    <td class="tg-s6z2">Representantes</td>
    <td class="tg-031e">Elmar Roberto Caixeta Filho, Gabriel de Souza Clímaco e Henrique Dutra.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Descriçao</td>
    <td class="tg-031e">Gerenciamento de projeto.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Tipo</td>
    <td class="tg-031e">Estudantes da matéria Projeto Integrador II ministrada na Universidade do Gama (FGA - UnB).</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Responsabilidades</td>
    <td class="tg-031e">Monitorar o desenvolvimento. Definir prazos para as atividades propostas.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Critérios de Sucesso</td>
    <td class="tg-031e">Manter os prazos estabelecidos sem atraso, e gerenciar a qualidade do <i>software</i> em desenvolvimento, finalizando o projeto no tempo estipulado.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Envolvimento</td>
    <td class="tg-031e">Alto.</td>
  </tr>
  <tr>
    <td class="tg-baqh">Problemas/Comentários</td>
    <td class="tg-yw4l">Organizar prazos e metas de acordo com o tempo disponível.</td>
  </tr>
</table>

### 3.5.2 Equipe de Desenvolvimento

<table class="tg">
  <tr>
    <td class="tg-s6z2">Representantes</td>
    <td class="tg-031e">Elmar Roberto Caixeta Filho, Gabriel de Souza Clímaco e Henrique Dutra.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Descriçao</td>
    <td class="tg-031e">Desenvolvimento do <i>Software</i>.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Tipo</td>
    <td class="tg-031e">Estudantes da matéria Projeto Integrador II ministrada na Universidade do Gama (FGA - UnB).</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Responsabilidades</td>
    <td class="tg-031e">Desenvolver, testar e implantar o <i>software</i>.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Critérios de Sucesso</td>
    <td class="tg-031e">Finalizar o desenvolvimento e realizar a entrega do aplicativo no tempo estipulado.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Envolvimento</td>
    <td class="tg-031e">Alto.</td>
  </tr>
  <tr>
    <td class="tg-baqh">Problemas/Comentários</td>
    <td class="tg-yw4l">Alta experiência dos desenvolvedores.</td>
  </tr>
</table>

### 3.5.3. Cliente 

<table class="tg">
  <tr>
    <td class="tg-s6z2">Representantes</td>
    <td class="tg-031e">Professores da disciplina.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Descrição</td>
    <td class="tg-031e">Professores da Universidade de Brasília, no campus Faculdade Gama (FGA - UnB).</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Tipo</td>
    <td class="tg-031e">Cliente especialista nos conhecimentos técnicos.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Responsabilidades</td>
    <td class="tg-031e">Validar os principais requisitos.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Critérios de Sucesso</td>
    <td class="tg-031e">A correta validação de requisitos.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Envolvimento</td>
    <td class="tg-031e">Alto.</td>
  </tr>
  <tr>
    <td class="tg-baqh">Problemas/Comentários</td>
    <td class="tg-yw4l">.</td>
  </tr>
</table>                                                                   	

### 3.5.4.  Orientadores

<table class="tg">
  <tr>
    <td class="tg-s6z2">Representantes</td>
    <td class="tg-031e">Professores da disciplina</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Descriçao</td>
    <td class="tg-031e">Professores da Universidade de Brasília, no campus Faculdade Gama (FGA - UnB), da disciplina Projeto Integrador II.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Tipo</td>
    <td class="tg-031e">Orientadores e avaliadores que darão suporte a respeito do desenvolvimento do aplicativo.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Responsabilidades</td>
    <td class="tg-031e">Avaliar a equipe e orientar em eventuais dúvidas</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Critérios de Sucesso</td>
    <td class="tg-031e">Observar o sucesso da equipe de desenvolvimento.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Envolvimento</td>
    <td class="tg-031e">Médio.</td>
  </tr>
  <tr>
    <td class="tg-baqh">Problemas/Comentários</td>
    <td class="tg-baqh">--<br></td>
  </tr>
</table>

### 3.6 Perfis dos Usuários

### 3.6.1 Estabelecimentos

<table class="tg">
  <tr>
    <td class="tg-s6z2">Representantes</td>
    <td class="tg-031e">Empresas.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Descrição</td>
    <td class="tg-031e">Empresas que instalaram a máquina e desejam fornecer os descontos.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Tipo</td>
    <td class="tg-031e">Mantenedores de conteúdo do app.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Responsabilidades</td>
    <td class="tg-031e">Controlar e disponibilizar dados sobre os descontos e características de créditos aos seus clientes.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Critérios de Sucesso</td>
    <td class="tg-031e">Manter atualizado os contéudos referentes a descontos.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Envolvimento</td>
    <td class="tg-031e">Alto.</td>
  </tr>
  <tr>
    <td class="tg-baqh">Problemas/Comentários</td>
    <td class="tg-yw4l">Não haver um time preparado para tais atualizações.</td>
  </tr>
</table>

### 3.6.2 Clientes

<table class="tg">
  <tr>
    <th class="tg-s6z2">Representantes</th>
    <th class="tg-031e">Clientes do estabelecimento.</th>
  </tr>
  <tr>
    <td class="tg-s6z2">Descrição</td>
    <td class="tg-031e">Pessoas que desejam usar a máquina e adquirir os créditos.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Tipo</td>
    <td class="tg-031e">Possuidores de contas individuais e recebedores de créditos.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Responsabilidades</td>
    <td class="tg-031e">Receber bonificações e consumir os produtos da empresa.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Critérios de Sucesso</td>
    <td class="tg-031e">Ter total controle e privacidade de seus créditos e usá-los.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Envolvimento</td>
    <td class="tg-031e">Alto.</td>
  </tr>
  <tr>
    <td class="tg-baqh">Problemas/Comentários</td>
    <td class="tg-yw4l">Não ter conexão com a internet.</td>
  </tr>
</table>

## 3.7 Principais Necessidades dos Usuários ou dos Envolvidos

| Necessidade                                  	| Prioridade 	| Preocupação                                                                                                              	| Solução Proposta                                                                                    	| Solução Atual                          	|
|----------------------------------------------	|------------	|--------------------------------------------------------------------------------------------------------------------------	|-----------------------------------------------------------------------------------------------------	|----------------------------------------	|
| Automatizar o controle de créditos. 	| Alta       	| Inacessibilidade ao aplicativo pela pessoa não possuir um <i>smartphone</i>. 	| O usuário conseguir visualizar seus créditos na própria máquina. 	| --           	|


## 3.8 Alternativas e Concorrências
### 3.8.1 <i>Recicletool</i>

<p align="justify"> &emsp;&emsp;Máquina desenvolvida para captação de resíduos sólidos, a ferramenta busca ajudar não apenas na reutilização dos materiais recicláveis, mas também às pessoas que vivem disto, como catadores e cooperativas, gerando renda para o usuário. Basta que o usuário se cadastre, através do número do seu celular, na própria máquina. Em seguida, ele deve depositar os resíduos sólidos, como garrafas PET ou latinhas de refrigerante. A máquina automaticamente vai somando o valor gerado pelo usuário</p>

### 3.8.2 <i>Pugedon</i>

<p align="justify"> &emsp;&emsp;Máquina automática que estimula a reciclagem e ao mesmo tempo ajuda a alimentar os cães e gatos de Istambul. Para cada garrafa ou lata inserida no equipamento, a máquina libera uma porção de ração.</p>

### 3.8.3 Retorna Machine
<p align="justify"> &emsp;&emsp;Máquina de reciclagem que gera desconto no supermercado. Quem deposita as embalagens vazias ganha incentivos como desconto na conta de luz e créditos no sistema de transporte público da cidade, dentre outros serviços. Além disso, se a embalagem for de desodorante, a recompensa é um cupom de 30% de desconto para a compra de novos produtos de marcas específicas.

# 4. Descrição da Solução

## 4.1 Perspectiva do Produto

<p align="justify"> &emsp;&emsp;O aplicativo tem como objetivo incentivar a reciclagem por meio de bonificações de descontos em produtos consumíveis.</p>

## 4.2 Resumo dos Recursos

| Benefício para o Cliente                	| Recursos de suporte                                                                                                                   	|
|---------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| Gerenciamento automático de créditos | O aplicativo, através das respostas de inserção de garrafas da máquina, mantém os créditos indiduais de cada cliente. |
| Monitora possíveis descontos	| Avisa ao usuário sobre descontos ao alcance. |
| Monitora a constribuição dos usuários	| Mantém visível o quanto um cliente está ajudando o meio ambiente. |

# 5. Recursos do Produto

A aplicação do App - Máquina de Reciclagem oferece as seguintes funcionalidades:

* Manter Perfil de Usuário.
* Gerênciar créditos dos usuários;
* Mostrar opções de desconto;

# 6. Requisitos Funcionais

| ID   | Descrição                     	| Prioridade |
|------|-----------------------------------|------------|
| RF01 | Cadastrar usuário             	| Alta   	| 
| RF02 | Realizar login                	| Alta   	|
| RF03 | Editar perfil                	| Média   	|
| RF04 | Gerênciar créditos                	| Alta   	|


# 7. Restrições
* Uso da Internet.

# 8. Intervalos de Qualidade

## 8.1 Requisitos de Implementação

<p align="justify"> &emsp;&emsp;Para a implementação do projeto em plataforma <i>Android</i> e <i>IOS</i> com a linguagem JavaScript e o Framework VueJS, será utilizado o modelo arquitetural de Componentes, empregando o modelo de desenvolvimento baseado em componentes com o amparo do Framework Quasar. O Rethink será o Banco de Dados.</p>

## 8.2 Requisitos de Sistema 

<p align="justify"> &emsp;&emsp;Esta aplicação deverá ser acessada através de um dispositivo <i>mobile</i> em que o sistema operacional é o <i>Android</i> ou <i>IOS</i>.</p>

## 8.3 Requisitos de Design

<p align="justify"> &emsp;&emsp;A composição deste <i>software</i> será feita de maneira a tornar sua utilização autoexplicativa e fácil, para acesso em tempo real, ou seja, atendendo todas as especificações de boas práticas referentes à experiência de usuário.</p>

## 8.4 Requisitos de Portabilidade

<p align="justify"> &emsp;&emsp;O sistema será, exclusivamente, para celulares com a plataforma <i>Android</i> e <i>IOS</i> ou superiores, sendo disponibilizado na loja online <i>Google Play</i>.</p>

## 8.5 Requisitos de Confiança

<p align="justify"> &emsp;&emsp;A aplicação obriga-se a mostrar as informações relativas ao perfil acessado.</p> 

## 8.6  Requisitos de Privacidade

<p align="justify"> &emsp;&emsp;Não haverá exposição pública de qualquer dado pessoal, exclusivo o nome do usuário.</p>

<p align="justify"> &emsp;&emsp;Todos os dados referentes as garrafas, descontos e usuários serão arquivados no banco de dados do grupo de desenvolvedores, onde será de inteira responsabilidade destes e da empresa a não divulgação.</p> 

<p align="justify"> &emsp;&emsp;As empresas terão acesso a todos os dados.</p>


