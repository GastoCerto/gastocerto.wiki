# Sumário

> TG1 - Cenário de negócio, concepção do sistema e modelo de caso de uso

[1. 1. Introdução](#introducao)

[1. 2. Oportunidade percebida](#oportunidade-percebida)

[1. 3. Justificativa](#justificativa)

[1. 4. Descrição do Produto](#descricao-do-produto)

[1. 5. Clientes, Usuários e Demais Envolvidos](#clientes)

[1. 6. Critérios de Qualidade](#criterios)

[1. 7. Diagrama de Caso de Uso](#diagrama)

[1. 8. Especificação dos Casos de Uso](#especificacao-casos-de-uso)

[1. 9. Resumo dos Casos de Uso](#casos-de-uso-resumo)

<br/>

>  TG2 - Modelagem de negócio e prototipação

[2. 1.  Diagrama de Classe](#diagrama-classe)

[2. 2.  Modelagem de Domínio](#padroes-analise)

[2. 2. 1. Padrões de Análise na Modelagem](#padroes-analise)

[2. 2. 2. Análise das Classes e Atributos](#analise-classes)

[2. 2. 3. Análise dos Relacionamentos](#analise-relacionamentos)
 
[2. 3. Prototipação](#prototipo)

<br/>

>  TG3 - Levantamento e especificação de requisitos

[3. 1. Requisitos e Regras de Negócio](#tg3-introducao)

[3. 2. Requisitos Funcionais](#funcionais)

[3. 3. Requisitos Não Funcionais](#nao-funcionais)

[3. 4. Regras de Negócio](#regras-de-negocio)

<br/>

> TG4 - Modelos de interação com aplicação de padrões GRASP

[4. 1. Diagrama de Sequência](#tg4-diagrama)

[4. 2.  Padrões GRASP utilizados no Diagrama: Descrição e Motivos da Utilização](#padroes-grasp)

[4. 2. 1. Criador](#criador)

[4. 2. 2. Especialista na Informação](#especialista-informacao)

[4. 2. 3. Acoplamento Baixo](#acoplamento-baixo)

[4. 2. 4. Controlador](#controlador)

[4. 2. 5. Coesão Alta](#coesao-alta)

[4. 2. 6. Fabricação](#fabricacao)

[4. 2. 7. Indireção](#indirecao)

<br/>

> TG5 - Modularização: Diagrama de componentes

[5. 1. Diagrama de componentes](#diagrama-comp)

[5. 2. Descrição do Diagrama](#diagrama-desc)

<br/> 

> TG6 - Descrição da arquitetura do sistema

[6. 1. Diagrama de Pacotes](#diagrama-pct)

[6. 2. Descrição do Diagrama](#diagrama-descc)

<br/> 

[Referências](#referencias)

<h1 id="introducao"> 1. 1. Introdução </h1>
O presente documento apresentará uma visão geral do desenvolvimento do GastoCerto, um software que tem o objetivo de facilitar o controle de finanças e gastos pessoais, disponibilizando funcionalidades que permitem o gerenciamento da renda através do registro de despezas, criação de orçamentos personalizados e relatórios completos, proporcionando uma visão clara e precisa da situação financeira do usuário, a fim de guiá-lo na construção de sua liberdade econômica.

<h1 id="oportunidade-percebida"> 1. 2. Oportunidade percebida </h1>
Sabe-se que a responsabilidade financeira é uma vertente que requer atenção e deve ser introduzida em todas classes e grupos sociais. Entretanto, infelizmente esse cenário não é uma realidade predominante no país: uma pesquisa recente do Datafolha revela que 67% dos trabalhadores brasileiros não possuem reserva financeira, o que limita suas opções em possíveis situações emergenciais, e por sua vez, os mantém desprotegidos diante de adversidades econômicas. 
<br/>
<br/>
Diante disso, foi possível mapear diversos hábitos que corroboram com o atual cenário, dentre eles: ausência de planejamento e descontrole financeiro, dificuldade de gerenciamento e consumismo. Dessa maneira, consideramos o desenvolvimento de um sistema gerenciador de finanças como contribuidor para a mitigação da problemática do descontrole financeiro no Brasil. 

<h1 id="justificativa"> 1. 3. Justificativa </h1>
Ao considerar os fatores préviamente mencionados, torna-se notório que a raíz do problema trata-se, principalmente da ausência de educação financeira nas escolas, um hábito alimentado por gerações, como mostra a pesquisa do Instituto XP e da Nova Escola: somente 23% dos professores introduzem educação financeira no contexto das aulas. Portanto, o sistema tem o objetivo de auxiliar no desenvolvimento de responsabilidade financeira e olhar estratégico, mapeamento de gastos e percepção crítica de todos os setores com gastos disponibilizados pelo usuário através dos seguintes pontos: 

•	Centralização de todas as transações, reunindo-as em uma plataforma que pode ser visualizada de forma clara e completa com as finanças;

•	Auxílio na identificação de oportunidades de economia e estratégias coerentes com dados precisos e atualizados diante do montante disponibilizado;

•	Criação de orçamentos e acompanhamento de metas financeiras;

•	Oferecer informações e recursos extras de forma simples e didática sobre decisões vantajosas financeiramente.

<h1 id="descricao-do-produto"> 1. 4. Descrição do Produto </h1>
O software proposto será uma aplicação web com disponibilidade _mobile_ e _desktop_ para controle de despesas pessoais, sendo necessário, em primeiro momento, a realização de um cadastro para utilizar quaisquer recursos disponibilizados. Em sequência, as seguintes funcionalidades serão permitidas:

•	Cadastro manual das despesas do indivíduo.

•	Criação de categorias definidas pelo usuário, como alimentação, transporte, luz, entre outras.

•	Definição de limite de gastos por categoria e monitoramento do desempenho financeiro.

•	Geração de gráficos e relatórios detalhados para a visualização dos principais gastos e oportunidades de economia.

•	Estabelecimento de metas financeiras e o acompanhamento do progresso do usuário.

•	Compartilhamento de conteúdos extras, por exemplo: apresentação de novas formas de investimento.

<h1 id="clientes"> 1. 5. Clientes, Usuários e Demais Envolvidos </h1>

•	Clientes: Bancos de investimento, patrocinadores e clientes finais (usuário).

•	Usuários: Gama de indivíduos que deseja obter controle financeiro ou organizar despesas. 

•	Demais Envolvidos: Desenvolvedores, designers, testadores, equipe de marketing e suporte técnico serão _stakeholders_ no processo de desenvolvimento e manutenção do _software_.

<h1 id="criterios"> 1. 6. Critérios de Qualidade </h1>
O desenvolvimento do software será guiado pelos seguintes critérios de qualidade:
•	Interface intuítiva, clara e organizada para facilitar o uso por diferentes perfis de usuários.

•	Proteção das informações financeiras dos usuários através de medidas de segurança robustas.

•	Cálculos e relatórios gerados pelo software devem ser exatos e confiáveis.

•	O software deve ser rápido e responsivo, mesmo ao lidar com grandes volumes de dados.

•	A plataforma deve ser capaz de suportar um número crescente de usuários e transações sem comprometer a performance.

<h1 id="diagrama"> 1. 7. Diagrama de Caso de Uso </h1> 

<img src="https://github.com/user-attachments/assets/dae2317d-7d1c-4c33-ace5-f3015a7f90f7" width="600" heigth="500"/>


<h1 id="especificacao-casos-de-uso"> 1. 8. Especificação dos Caso de Uso:</h1> 

![image](https://github.com/user-attachments/assets/6fd0a970-16eb-4ba4-8b73-aee2b91b1320)

![image](https://github.com/user-attachments/assets/5e8d3835-82ff-4bf0-863f-10e32a60fd39)

![image](https://github.com/user-attachments/assets/8f10c59f-f51e-459c-8e3a-33293daddb55)

![image](https://github.com/user-attachments/assets/4aeae071-163b-44ac-a646-58b77de017f5)

<h1 id="casos-de-uso-resumo"> 1. 9. Resumo dos Casos de Uso:</h1> 

* Realizar Cadastro: Processo em que um usuário deverá cadastrar suas credenciais para acessar o sistema e realizar todas as ações disponíveis neste.

* Realizar Login: Para realizar o login, o indíviduo deve inserir seu nome de usuário e senha para autenticar-se. O sistema verifica as credenciais fornecidas e, se forem corretas, concede acesso ao usuário. Caso contrário, exibe uma mensagem de erro e permite que o usuário tente novamente.

* Criar Categorias: O recurso permite definir e organizar suas despesas de maneira estruturada e organizada. O usuário pode criar categorias personalizadas, como "Alimentação", "Transporte" ou "Lazer", e atribuir as despesas correspondentes a cada um destes tópicos por períodos pré-determinados, semanalmente ou mensalmente, por exemplo.

* Cadastrar Despesas: Esse caso de uso permite que o usuário resgistre novas despesas no sistema. Este deve fornecer detalhes da despesa, como o valor gasto, a data em que a despesa foi realizada e a categoria à qual ela pertence. Após o preenchimento desses dados, o sistema a salva e a inclui nas análises financeiras do usuário. 

* Receber Gráficos e Relatórios: O sistema oferece a funcionalidade de gerar e fornecer relatórios detalhados sobre as despesas e outras métricas financeiras. O usuário pode solicitar relatórios periódicos, como mensal ou anual, ou personalizar os relatórios com base em critérios específicos. O sistema também oferece gráficos que representam visualmente as despesas e outras informações financeiras. Esses gráficos podem incluir gráficos de barras, setores ou linhas, e ajudam o usuário a visualizar e compreender suas finanças de forma intuítiva.

* Receber Estratégias: A funcionalidade de receber estratégias oferece recomendações personalizadas para ajudar o usuário a gerenciar suas finanças. Baseadas em dados sobre os hábitos de gasto e objetivos financeiros do usuário, essas estratégias podem incluir dicas de economia, sugestões para redução de gastos e planos para alcançar metas financeiras. 

* Receber Conteúdo Extra: O sistema fornece acesso a conteúdo extra, como artigos, tutoriais e guias, que são projetados para educar e informar o usuário sobre gestão financeira. Esse conteúdo pode incluir dicas sobre orçamento, investimentos e economia, oferecendo ao usuário informações adicionais que podem ser úteis para aprimorar seu conhecimento financeiro e suas habilidades de gestão. 

<h1 id="diagrama-classe"> 2. 1. Diagrama de Classe </h1>

<img src= "https://github.com/user-attachments/assets/73b08115-2b70-4793-82f5-fc3df9defcee" width="900" heigth="700" />

<h1 id="introducao"> 2. 2. Modelagem de Domínio </h1>
Esta passagem tem como objetivo analisar o diagrama de classe através da aplicação de padrões de análise, o estudo busca desvendar a estrutura interna do sistema, identificando suas principais componentes (classes), suas características (atributos) e como elas se relacionam entre si. A análise também explora os fundamentos teóricos da modelagem e demonstrará como os casos de uso, que representam as interações do usuário com o sistema, influenciaram a definição das classes e seus relacionamentos.

<h2 id="padroes-analise"> 2. 2. 1. Padrões de Análise na Modelagem </h2>

Para criar o modelo de domínio, utilizamos três principais padrões de análise:

1.	Listas de Categorias: Usamos listas de categorias para organizar os conceitos em uma estrutura hierárquica, facilitando a identificação das classes principais. No diagrama, as classes Usuario, Despesa e Categoria foram definidas como categorias principais no contexto de gerenciamento de despesas. A classe GraficoRelatorio surgiu como uma categoria para representar visualmente os dados.

2.	Análise de Frases Nominais: Analisamos frases nominais retiradas dos casos de uso e requisitos para identificar os substantivos que poderiam representar classes. Por exemplo, termos como "cadastrar uma despesa", "criar uma categoria" e "gerar um relatório" ajudaram a definir as classes Despesa, Categoria e GraficoRelatorio. O diagrama reflete essas análises, com as classes representando os elementos descritos nas frases dos casos de uso.

3.	Reuso ou Modificação de Modelos Existentes: Adaptamos modelos de sistemas de contabilidade ou gestão financeira para o contexto específico do gerenciamento de despesas pessoais. Esse reuso não só acelerou o processo de modelagem, mas também assegurou que o diagrama estivesse alinhado com boas práticas estabelecidas.

<h2 id="analise-classes"> 2. 2. 2. Análise das Classes e Atributos </h2>

•	 Usuário: A classe Usuario é fundamental para a interação com o sistema. Com atributos e métodos voltados para a identificação e autenticação, como realizarCadastro e realizarLogin, ela permite que o usuário se registre e acesse o sistema. Além disso, métodos como criarCategoria e cadastrarDespesa refletem o papel ativo do usuário na gestão de suas finanças.

•	 Despesa: A classe Despesa lida com transações financeiras, incorporando atributos como valor, data e descrição. Incluímos métodos para atualizar e remover despesas, proporcionando flexibilidade na gestão das informações financeiras.

•	 Categoria: A classe Categoria organiza despesas em grupos, facilitando a análise financeira. Métodos para atualizar e remover categorias garantem que o sistema possa ser ajustado conforme as necessidades do usuário.

•	 GraficoRelatorio: A classe GraficoRelatorio é responsável pela criação de visualizações gráficas das despesas. Com uma variedade de atributos e métodos, ela permite a geração de diferentes tipos de gráficos e relatórios, tornando a análise dos dados mais intuitiva.

•	 ConteudoExtra: A classe ConteudoExtra permite adicionar informações complementares aos gráficos e relatórios, como notas ou observações, ampliando a funcionalidade dos relatórios gerados.

•	 Estratégia: A classe Estrategia sugere a aplicação de diferentes algoritmos para gerar gráficos e relatórios, oferecendo uma personalização avançada do sistema conforme as necessidades do usuário.

<h2 id="analise-relacionamentos"> 2. 2. 3. Análise dos Relacionamentos </h2>

Os relacionamentos entre as classes refletem a dinâmica do sistema:

•	Usuario-Despesa: Um usuário pode cadastrar várias despesas, estabelecendo uma relação de um-para-muitos.

•	Usuario-Categoria: Um usuário pode criar várias categorias, também com uma relação de um-para-muitos.

•	Despesa-Categoria: Cada despesa pertence a uma única categoria, criando uma relação de muitos-para-um.

•	Usuario-GraficoRelatorio: Um usuário pode receber vários gráficos e relatórios, indicando uma relação de um-para-muitos.

•	Usuario-Estratégia: Um usuário pode receber várias estratégias, o que configura uma relação de um-para-muitos.

<h1 id="prototipo"> 2. 3. Prototipação</h1>

• Tela Inicial: Tem o objetivo de direcionar o usuário para a realização de login ou cadastro, contendo dois botões principais para possibilitar o direcionamento. 

<img src="https://github.com/user-attachments/assets/6628b75b-10ee-45d6-b0d9-b932db1e9a85" width="300" heigth="400"/> 


• Tela de Cadastro: Tem o objetivo de recolher as credenciais do usuário por meio da inserção de seus dados para que este tenha acesso ao sistema.

<img src="https://github.com/user-attachments/assets/2df9a4be-d5cc-4a3b-9c0f-a80838dd8416" width="300" heigth="400"/> 

• Tela de Login: Tem o objetivo de validar o cadastro do usuário por meio da inserção do usuário e senha. Caso não sejam credenciais válidas, o usuário pode voltar para a Tela Inicial ou tentar recuperar sua senha através do botão "Recuperar senha". 

<img src="https://github.com/user-attachments/assets/23e629ad-03bd-45a7-bd31-6cb27c18667b" width="300" heigth="400"/>

• Tela Home: O usuário tem uma visão de quanto há em saldo e o quanto economizou até o momento. Além disso, pode visualizar o gráfico de despesas e navegar para as principais features, como: Cadastrar despesas, Estratégias, Relatórios e Visualizar despesas.

**Elementos Principais:**

●	Saldo do Usuário: Mostra o saldo financeiro atual do usuário.

●	Valor Economizado: Apresenta o valor total economizado pelo usuário até o momento.

●	Ícone de Notificação: Sugere a existência de um sistema de notificações, para alertar sobre gastos excessivos.

●	Ícones de Funcionalidades: Representam as principais ações que o usuário pode realizar no aplicativo:

●       Cadastrar Despesas: Acesso à tela para registrar novas despesas.

●       Estratégias: Provavelmente oferece dicas, ferramentas ou planos para ajudar o usuário a alcançar seus objetivos financeiros.

●       Relatórios: Permite visualizar gráficos e relatórios sobre as finanças do usuário.

●       Visualizar Despesas: Possibilita uma visão mais detalhada das despesas registradas.

●	Gráfico de Despesas: Apresenta um gráfico visualizando a distribuição das despesas por categoria.

●	Categoria das Despesas: Lista das categorias de gastos criadas pelo usuário.


<img src="https://github.com/user-attachments/assets/d3670b25-72ad-42c2-b322-fbf8dc20f5e8" width="300" heigth="400"/>

• Criar Categoria: Criação de uma categoria para setorizar economias. 

**Elementos Principais:**

●	Botão Voltar: Permite retornar à tela anterior.

●	Título: Indica claramente a função da tela.

●	Campo de Texto: Onde o usuário digita o nome da nova categoria.

●	Botão Adicionar: Confirma a criação da nova categoria.

<img src="https://github.com/user-attachments/assets/776cb7d4-3239-4175-87cf-87651241440d" width="300" heigth="400"/>

• Visualizar Categorias: Visualização das categorias criadas e a quantia de dinheiro direcianada a ela, o usuário também pode excluí-las se desejar. 

**Elementos Principais:**

* Visualização da quantia atribuida a cada categoria. 

* Botão de remover: permite que o usuário se desfaça de categorias que não fazem mais sentido ter.

<img src="https://github.com/user-attachments/assets/f59a8563-9f48-417a-9385-58f3abd9381f" width="300" heigth="400"/>

• Cadastro de Despesas: Registro de despesas e visualização de quanto há em cada categoria através de um gráfico. 

**Elementos Principais:**

*	Bem-vindo (Usuário): Personaliza a experiência do usuário e exibe o saldo atual.

*	Campo de Categoria: Permite classificar as despesas (alimentação, transporte, etc.) para facilitar a análise.

*	Campo de Data: Indica quando a despesa ocorreu para acompanhar o histórico de gastos.

*	Campo de Valor: Define o valor monetário da despesa

*	Campo de Descrição: Permite adicionar detalhes sobre a despesa para melhor identificação

*	Botão de Adição (+): Facilita o registro de novas despesas.

*	Gráfico de Despesas: Visualiza a distribuição das despesas por categoria, permitindo identificar os maiores gastos.

*	Categoria das Despesas: Lista as categorias utilizadas para facilitar a filtragem.

<img src="https://github.com/user-attachments/assets/0d0348b6-2c49-42c3-b70d-06b0f7259f56" width="300" heigth="400"/>

● Tela de relatórios: Objetivo de visualizar as segmentações de cada categoria com base no período e economias geradas até o momento, possibilitando que o usuário exporte os gráficos em pdf ou no formato desejado. 

**Elementos Principais:**

*	Sumário: Apresenta um resumo geral das finanças, como o saldo total e talvez indicadores de desempenho.

*	Gráficos: Visualizam dados financeiros de forma clara e concisa, como o histórico de gastos por mês ou a distribuição das despesas por categoria em um determinado período.

*	Filtros de Período: Permitem personalizar os relatórios, analisando dados de períodos específicos (dia, semana, mês, ano).

<img src="https://github.com/user-attachments/assets/413a798f-aace-4ae3-afff-3e825bb4da69" width="300" heigth="400"/>

● Tela de Estratégias: Tem o objetivo de incentivar o usuário a economizar e investir seu dinheiro com base em conteúdos informativos e vídeos. 

**Elementos Principais:**

-	Dicas de Economia: Sugestões práticas para reduzir gastos e aumentar a poupança.

-	Metas Financeiras: Permite ao usuário definir e acompanhar metas, como economizar para uma viagem ou comprar um carro.

-	Conteúdo Extra: Materiais adicionais, como artigos e vídeos, para aprofundar o conhecimento sobre finanças pessoais.

-	Artigos e Vídeos: Acesso a conteúdos educacionais sobre diversos temas financeiros.

<img src="https://github.com/user-attachments/assets/41aaeaa3-117f-49dc-be44-32def4545506" width="300" heigth="400"/>


<h2> Visão geral: </h2>

![GastoCerto (1)](https://github.com/user-attachments/assets/7293f989-35e7-4374-8fb1-74d78ad6cbc2)

[CLique para acessar no Figma](https://www.figma.com/design/IQNBWrYU5nb5FZN5LUPm1L/GastoCerto?node-id=0-1&t=crhTuhGNe9JaIUIC-1 ) 

<h1 id="tg3-introducao"> 3. 1. Requisitos e Regras de Negócio </h1>
Este documento inclui requisitos funcionais, não funcionais e regras de negócio, com o propósito de assegurar que os requisitos e regras escolhidos para esse sistema atendam aos objetivos de oferecer uma solução eficiente para o gerenciamento e controle financeiro dos usuários.

<h1 id="funcionais"> 3. 2. Requisitos funcionais  </h1>
Os requisitos funcionais são todos as necessidades e problemas que precisam ser atendidos e resolvidos através das ações que o sistema deverá realizar: 

**1. Realizar Cadastro**

* O sistema deve permitir que o usuário crie uma conta inserindo nome, e-mail e senha;

* O sistema deve validar as informações antes de concluir o cadastro;

* O usuário deve receber uma confirmação por e-mail após o cadastro

**2. Realizar Login**

* O sistema deve permitir que o usuário faça login inserindo suas credenciais (nome de usuário e senha);

* O sistema deve verificar as credenciais e autenticar o usuário;

* Se as credenciais estiverem incorretas, o sistema deve exibir uma mensagem de erro e permitir que o usuário tente novamente.

**3. Cadastrar Despesas**

* O sistema deve permitir que o usuário registre despesas, incluindo detalhes como valor, data e categoria;

* Editar e excluir despesas cadastradas;

* As despesas devem ser salvas no banco de dados por diferentes períodos (mensal, anual, customizado) e refletidas nas análises financeiras.

**4. Criar Categorias**

* O sistema deve permitir que o usuário crie categorias personalizadas para organizar suas despesas;

* O usuário pode definir um limite de gastos para cada categoria criada.

**5. Receber Gráficos e Relatórios**

*  O sistema deve gerar relatórios financeiros detalhados e gráficos (barras, setores, linhas) com base nas despesas do usuário;

* O usuário deve ter a possibilidade de personalizar e filtrar os relatórios de acordo com critérios específicos (mensal, anual, por categoria, tipo de gráfico, etc).

**6. Receber Estratégias**

* O sistema deve fornecer recomendações personalizadas para ajudar o usuário a gerenciar suas finanças, baseadas nos hábitos de gasto e objetivos financeiros, assim identificando desvios.

**7. Receber conteúdo Extra**

* O sistema deve disponibilizar artigos, tutoriais e guias educativos sobre gestão financeira, investimentos e economia;

* Enviar lembretes para pagamentos recorrentes, metas financeiras e limites de gastos;

* Notificar o usuário sobre mudanças importantes nas finanças.

<h1 id="nao-funcionais"> 3. 3. Requisitos Não Funcionais  </h1>
Os requisitos não funcionais descrevem como o sistema deve operar - características essenciais para sua qualidade e operação, mas que não são funcionalidades diretas:

**1. Segurança**

* Toda utilização do sistema requer autenticação do usuário

* Ao trocar de dispositivo, os usuários devem inserir um código gerado por um token para comprovar sua autenticidade; 

* Para usuários com permissões administrativas, o sistema deve exigir autenticação de duplo fator (2FA);

* Garantir a conformidade com as leis de proteção de dados, como LGPD (Lei Geral de Proteção de Dados).

**2. Usabilidade**

* Design responsivo aplicado a diferentes dispositivos (computadores, tablets, smartphones);

* A interface deve ser intuitiva, com comandos claros, concisos e legíveis a uma distância de um metro, evitando termos técnicos complexos para facilitar a compreensão do usuário;

* Alertas e sinais críticos devem ser informados por sons e/ou sinais visuais.

* Gráficos devem suportar diferentes estilos e modelos para melhor compreensão do usuário. 

**3. Confiabilidade**

* O sistema deve ser capaz de se recuperar de falhas e continuar a operar normalmente (por exemplo, armazenando dados localmente e prosseguindo);

* Implementar tolerância a falhas para garantir a continuidade do serviço, mesmo em caso de problemas no servidor ou na rede

**4. Desempenho**

* O sistema deve ser rápido e responsivo, processando a maioria das ações em menos de dois segundo em 95% do tempo;

* A autorização de operações críticas (como login) deve ser realizada em menos de um minuto em 90% das vezes;

* Resiliência a picos de demanda para atender a muitos usuários simultâneos sem degradação de performance. 

**5. Manutenibilidade**

* O sistema deve lançar versões semestrais com upgrades feitos com base nos feedbacks dos usuários até o momento;

* Deve haver um suporte técnico para monitorar possíveis falhas em produção.

<h1 id="tg3-regras-de-negocio"> 3. 4. Regras de Negócio </h1>

![image](https://github.com/user-attachments/assets/da04131f-2c0f-45c9-b300-a17fd204ba51)

<h1 id="tg4-diagrama"> 4. 1. Diagrama de Sequência </h1>

![image](https://github.com/user-attachments/assets/bdd18710-e451-46a1-928e-d71b91691872)

<h1 id="padroes-grasp"> 4. 2. Padrões GRASP utilizados no Diagrama: Descrição e Motivos da Utilização </h1>

_General responsibility assignment software patterns_ - GRASP, consiste em diretrizes para atribuir responsabilidade a classes e objetos em projeto orientado a objetos à medida que este evolui. Os padrões GRASP respondem a algum problema e são um apoio para aplicar o racícinio de projeto de uma maneira metódica, racional e explicável - são aplicados enquanto os diagramas de interação UML são feitos e também na etapa de codificação.

<h2 id="criador"> 4. 2. 1. Criador </h2>

No diagrama, a responsabilidade de criação de uma nova instância de Despesa é atribuída ao controlador CadastroDespesa, na mensagem 7(<<create>>). O CadastroDespesa instancia Despesa após receber a validação dos dados. 
<br>
<br>
Motivo de Utilização: O padrão Criador sugere que a responsabilidade de criação de um objeto seja atribuída a uma classe que possua uma relação estreita com ele. Neste caso, CadastroDespesa é o responsável pelo fluxo de cadastro e, portanto, está bem posicionado para criar a Despesa após a validação dos dados, garantindo que o objeto Despesa seja criado apenas quando os dados forem válidos para preservar a consistência do sistema.

<h2 id="especialista-informacao"> 4. 2. 2. Especialista na Informação </h2>

ValidaDespesa e BancoDados são exemplos de Especialistas na Informação. ValidaDespesa tem o conhecimento necessário para validar os dados (mensagens 5 e 6), enquanto BancoDados é responsável por salvar a Despesa e confirmar o armazenamento (mensagens 8 e 9). 
<br>
<br>
Motivo de Utilização: Segundo o padrão Especialista, a responsabilidade é dada à classe que possui a informação necessária para realizar a tarefa. ValidaDespesa contém a lógica de validação, enquanto BancoDados possui a lógica de persistência de dados. Isso promove clareza e eficiência, pois cada classe lida apenas com informações que conhece.

<h2 id="acoplamento-baixo"> 4. 2. 3. Acoplamento Baixo </h2>
As classes estão organizadas de forma que cada uma depende apenas do necessário. TelaDespesa interage com CadastroDespesa para iniciar o processo, enquanto o CadastroDespesa coordena as interações entre ValidaDespesa, Despesa e BancoDados. 
<br>
<br>
Motivo de Utilização: Baixo acoplamento significa que as classes têm dependências mínimas entre si, o que facilita a manutenção e modificação do sistema. Cada classe possui um papel específico e não depende diretamente da implementação interna das outras, o que torna o sistema mais modular e fácil de manter.

<h2 id="controlador"> 4. 2. 4. Controlador </h2>
CadastroDespesa é o controlador do caso de uso de cadastro de despesas. Ele coordena a comunicação entre TelaDespesa, ValidaDespesa, Despesa e BancoDados.
<br>
<br>
Motivo de Utilização: O padrão Controlador recomenda que a responsabilidade de gerenciar o fluxo de uma funcionalidade seja atribuída a uma única classe controladora. CadastroDespesa age como um mediador entre a interface e o back-end, centralizando a lógica do caso de uso, tornando mais simples o gerenciamento do processo para permitir que a TelaDespesa e BancoDados realizem somente suas respectivas responsabilidades sem precisar conhecer o processo por completo.

<h2 id="coesao-alta"> 4. 2. 5. Coesão Alta </h2>

Cada classe no diagrama possui uma responsabilidade clara e específica. TelaDespesa exibe o formulário, ValidaDespesa valida os dados, Despesa representa o objeto a ser salvo e BancoDados lida com o armazenamento. 
<br>
<br>
Motivo de Utilização: Alta coesão significa que uma classe realiza um conjunto de tarefas altamente relacionadas. Isso torna cada classe mais fácil de entender e manter, pois não há responsabilidades dispersas ou não relacionadas

<h2 id="fabricacao"> 4. 2. 6. Fabricação </h2>

ValidaDespesa e BancoDados são exemplos de classes que podem ser consideradas fabricações, pois não representam diretamente conceitos do domínio de negócio, mas encapsulam funcionalidades auxiliares, como validação e armazenamento. 
<br>
<br>
Motivo de Utilização: O padrão Fabricação permite criar classes artificiais que encapsulam funcionalidades de apoio ao sistema. ValidaDespesa e BancoDados ajudam a separar as responsabilidades específicas e deixam o domínio mais limpo, ao mesmo tempo que mantêm o acoplamento baixo e a coesão alta.

<h2 id="indirecao"> 4. 2. 7. Indireção </h2>

CadastroDespesa atua como uma camada de indireção entre TelaDespesa, ValidaDespesa, Despesa e BancoDados. 
<br>
<br>
Motivo de Utilização: O padrão Indireção sugere introduzir uma classe para mediar a comunicação entre outras classes, reduzindo o acoplamento entre elas. CadastroDespesa facilita a troca de implementações das classes envolvidas, como ValidaDespesa e BancoDados, tornando o sistema mais flexível e modularizado, pois, caso alguma mudança seja necessária no futuro, ele seja mais adaptável sem muitos impactos.


<h1 id="diagrama-comp"> 5. 1. Diagrama de Componentes </h1>

![image](https://github.com/user-attachments/assets/5533bd16-584d-4d84-9a05-cf2e03972157)


<h1 id="diagrama-desc"> 5. 2. Descrição do Diagrama </h1>

* SGBD e Autenticador:

 O Autenticador tem a missão de garantir acesso apenas aos usuários que possuem conta cadastrada através de uma verificação no banco de dados, além da segurança e a privacidade dos dados. Sua conexão com todos os outros componentes é essencial para proteger o sistema contra acessos não autorizados. Ao controlar quem pode acessar as informações financeiras, o Autenticador assegura que apenas os usuários legítimos possam visualizar e modificar seus dados, promovendo a integridade do sistema e a confiança dos usuários.

* SGDB e GerenciadorDespesas:

 O SGDB é essencial para o GerenciadorDespesas, pois armazena de forma segura e eficiente todas as informações relacionadas às despesas dos usuários. A interação entre esses dois componentes permite que o GerenciadorDespesas acesse, atualize e consulte os dados financeiros de maneira rápida e precisa. O SGDB, portanto, não apenas guarda os dados, mas facilita o gerenciamento das despesas, garantindo que o sistema funcione de forma integrada e otimizada.

* SGDB e GeradorRelatorios:

 O SGDB é essencial para o funcionamento do GeradorRelatorios, pois armazena todas as informações necessárias para a criação dos relatórios, como dados de despesas e categorias. A interação entre o SGDB e o GeradorRelatorios permite que os dados sejam acessados de forma eficiente, garantindo que os relatórios gerados sejam precisos e atualizados. Assim, o SGDB não apenas armazena os dados, mas também facilita a consulta e manipulação dessas informações, assegurando uma análise financeira detalhada e confiável para o usuário.

* GerenciadorDespesas e GerenciamentoCategoria:

A conexão entre esses dois componentes é fundamental para que o sistema organize de forma estruturada as despesas do usuário. Ao permitir que as despesas sejam associadas a categorias específicas, o Gerenciamento de Categorias fornece a base para uma análise detalhada e contextualizada dos gastos. Essa classificação é essencial para que o Gerenciador de Despesas registre de maneira clara e segmentada as transações, o que, por sua vez, facilita a criação de relatórios e a formulação de estratégias financeiras adequadas ao perfil do usuário.

* GerenciadorDespesas e GeradorEstratégias: 

A interação entre o Gerador de Estratégias e o Gerenciador de Despesas é vital para que o sistema ofereça recomendações financeiras personalizadas. O Gerador de Estratégias analisa os padrões de gastos registrados e, com base nesse histórico, sugere formas de otimizar o orçamento. Por exemplo, ao identificar uma categoria de despesas excessivas, como alimentação fora de casa, o sistema pode sugerir alternativas, como preparar mais refeições em casa. Esse feedback personalizado é um dos principais benefícios do sistema, ajudando o usuário a tomar decisões financeiras mais conscientes.

* GeradorEstratégias e GeradorConteudoExtra:

A conexão entre o GeradorEstratégias e o GeradorConteudoExtra permite que o sistema forneça recomendações financeiras personalizadas junto a conteúdos educativos complementares. O GeradorEstratégias analisa os dados de despesas e cria sugestões para otimizar o orçamento do usuário, enquanto o GeradorConteudoExtra oferece artigos e dicas que aprofundam essas recomendações, ajudando o usuário a implementar as mudanças sugeridas. Juntos, esses componentes não só orientam o usuário em suas finanças, mas também oferecem suporte educacional, criando uma experiência de aprendizado e melhoria contínua.

* GeradorRelatorios e GeradorDashboard:

A conexão entre o GeradorRelatorios e o GeradorDashboard é fundamental para transformar dados financeiros em informações visuais e acessíveis. O GeradorRelatorios fornece os dados analíticos detalhados sobre os gastos do usuário, enquanto o GeradorDashboard utiliza esses relatórios para apresentar uma visão geral de fácil compreensão, como gráficos e indicadores. Essa interação assegura que as informações sejam não apenas organizadas, mas também exibidas de maneira clara e interativa, facilitando a análise e a tomada de decisões financeiras pelo usuário.


<h1 id="#diagrama-pct"> 6. 1. Diagrama de Pacotes </h1>
![imagem](https://github.com/user-attachments/assets/602e4039-29b4-4249-b82a-a5cc77f4f019)

<h1 id="#diagrama-descc">6. 2. Descrição do Diagrama</h1>
 Foi utilizada a arquitetura em camadas para estruturar os pacotes e organizar a lógica do sistema. Essa abordagem divide a aplicação em diferentes níveis de responsabilidade, garantindo maior modularidade, facilidade de manutenção e escalabilidade do sistema. Abaixo, descrevemos as camadas e seus respectivos pacotes:

* Apresentação: 

Responsável pela interface com o usuário, esta camada inclui pacotes como TelaCadastrarDespesa, TelaRelatorios e TelaDashboard. Esses elementos fornecem a interação visual e funcionalidade de entrada e saída, permitindo que os usuários acessem as funcionalidades do sistema.

* Aplicação: 

Esta camada é onde reside a lógica principal do sistema, incluindo os controladores. Os pacotes ControladorDespesa e ControladorRelatorios gerenciam as ações dos usuários e intermediam a comunicação entre a interface e os objetos de negócio.

* Objetos de Negócio: 

Nesta camada estão os pacotes que modelam as regras de negócio e conceitos centrais, como Categoria, Relatorio e Despesa. Esses elementos encapsulam as regras e dados relacionados às operações financeiras, promovendo a consistência das transações.

* Persistência: 

A camada de persistência cuida da comunicação com o banco de dados, abstraindo as operações de leitura e escrita. Os pacotes DAODespesa e DAOCategoria realizam as interações com os dados, garantindo integridade e eficiência.

* Dados: 

A camada mais baixa é dedicada ao armazenamento físico dos dados. Pacotes como DBDespesa e DBCategoria representam as tabelas do banco de dados, organizando e preservando as informações essenciais do sistema.


<h1 id="referencias"> Referências </h1>
DATAFOLHA: 67% dos brasileiros não fazem reserva financeira. **F. de São Paulo**, São Paulo, 11 de dez. de 2023. Disponível em: <https://icleconomia.com.br/67-dos-brasileiros-nao-fazem-reserva-financeira/ >. Acesso em: 31 de ago. de 2024.

<br/> 

MAIORIA dos professores sente falta de formação em educação financeira. **Valor Investe**, São Paulo, 6 de jun. de 2023. Disponível em: <https://valorinveste.globo.com/educacao-financeira/noticia/2023/06/06/maioria-dos-professores-sente-falta-de-formacao-em-educacao-financeira.ghtml>. Acesso em: 31 de ago. de 2024. 