Utilizando o aplicativo <https://waffle.io/dmarczal/photo-contest> podemos administrar as user stories por meio dos issues do repositório no github. 

O aplicativo permite criar novas Issues, delega-las aos contribuidores do projeto e definir sua complexidade através de uma pontuação.

As issues do repositório representarão as User Stories e Tasks do projeto.

#User Stories e Tasks
O artigo em <http://www.mountaingoatsoftware.com/agile/user-stories> descreve User Stories como descrições sucintas de uma funcionalidade escritas seguindo o modelo: 

>"Como um [usuário/administrador/visitante/...] devo poder [fazer login/cadastrar usuário/criar postagem/...] para que [veja minhas postagens/participe de um concurso/...]"

Tasks são tarefas pequenas que compõem uma User Story. Por exemplo uma User Story como "Como um aluno eu desejo enviar uma fotografia para participar do concurso atual" poderia ser quebrada em diversas Tasks como "Criar a função de upload de arquivos", "Criar o formulário de envio de arquivos" e assim por diante. <http://www.scaledagileframework.com/tasks/>

Em <http://xp123.com/articles/invest-in-good-stories-and-smart-tasks/> o autor apresenta os acronimos INVEST e SMART para guiar a criação de boas user Stories e Tasks. 

**INVEST** quer dizer: 
* Independent -  não deve ser dependente de outras tarefas;
* Negotiable - deve ser negociável de forma que tanto o Product Owner como o Development Team possam definir detalhes, requisitos e exigências bem como fazer concessões;
* Valuable - deve ter utilidade e valor claros para o projeto;
* Estimable - ao ler o título da tarefa o desenvolvedor deve ser capaz de estimar sua dificuldade;
* Small - deve ser pequena, pra contribuir com a facilidade de estimativa e para ser nuclear -- tarefas com complexidade maior que 5 devem ser quebradas em tarefas menores;
* Testable - uma tarefa como "desenvolver o cadastro de alunos" está pronta quando é possível cadastrar alunos, da mesma maneira uma tarefa testável tem um objetivo claro e, portanto, testes simples de serem definidos.

**SMART**, por sua vez, indica:
* Specific - Específica o bastante para que todos saibam o que está envolvido na tarefa, ajuda a evitar que tarefas se "sobreponham", tentando resolver os mesmos problemas.
* Measurable - Quantificável, no sentido de se poder definir se a tarefa está pronta ou não. Assim como em T de INVEST, a tarefa deve ter objetivos claros e uma "linha de chegada" tão clara quanto.
* Achievable - Alcançável, Tasks são divisões User Stories que representam tarefas simples completáveis dentro de um Sprint.
* Relevant - 
* Time-Boxed - 
A aplicação permite ainda separar tarefas em Backlog, Ready, In Progress e Done.

#Seções Backlog, Ready, In progress e Done
A aplicação também separa as issues de acordo com seu estado:

##Backlog
O backlog do produto descreve todas as funcionalidades que ainda serão desenvolvidas e adicionadas à aplicação. Nesta área podemos colocar Epics: tarefas grandes demais, mal definidas ou mal conhecidas, representadas por alta complexidade (pontuação); tarefas que serão realizadas em Sprints futuros; e tarefas que possuem dependencias que ainda serão desenvolvidas.

##Ready
Nesta seção devem ser adicionadas as tarefas que estão prontas pra serem desenvolvidas. Esta área representa o Sprint Backlog, que descreve as funcionalidades que serão construídas no Sprint atual. O ideal é que todas as tarefas nessa seção tenham baixa complexidade.


##In Progress
Indica as tarefas que estão em desenvolvimento no momento.

##Done
Tarefas concluídas.


#Labels

Para separar as tarefas de acordo com a área do projeto aonde estão envolvidas foram criadas as etiquetas: admin, photographers, voters e public.

#Material sobre SCRUM
https://docs.google.com/presentation/d/13dCh44bW2ojygFOpIKGEX-uUN3zsI7JcMc5jQz4qXQw/edit?usp=sharing