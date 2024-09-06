## Sumário

[1. Introdução](#introducao)

[2. Oportunidade percebida](#oportunidade-percebida)

[3. Justificativa](#justificativa)

[4. Descrição do Produto](#descricao-do-produto)

[5. Clientes, Usuários e Demais Envolvidos](#clientes)

[6. Critérios de Qualidade](#criterios)

[7. Diagrama de Caso de Uso](#diagrama)

[8. Especificação dos Casos de Uso](#especificacao-casos-de-uso)

[9. Resumo dos Casos de Uso](#casos-de-uso-resumo)

[10. Referências](#referencias)

<h1 id="introducao"> 1. Introdução </h1>
O presente documento apresentará uma visão geral do desenvolvimento do GastoCerto, um software que tem o objetivo de facilitar o controle de finanças e gastos pessoais, disponibilizando funcionalidades que permitem o gerenciamento da renda através do registro de despezas, criação de orçamentos personalizados e relatórios completos, proporcionando uma visão clara e precisa da situação financeira do usuário, a fim de guiá-lo na construção de sua liberdade econômica.

<h1 id="oportunidade-percebida"> 2. Oportunidade percebida </h1>
Sabe-se que a responsabilidade financeira é uma vertente que requer atenção e deve ser introduzida em todas classes e grupos sociais. Entretanto, infelizmente esse cenário não é uma realidade predominante no país: uma pesquisa recente do Datafolha revela que 67% dos trabalhadores brasileiros não possuem reserva financeira, o que limita suas opções em possíveis situações emergenciais, e por sua vez, os mantém desprotegidos diante de adversidades econômicas. 
<br/>
<br/>
Diante disso, foi possível mapear diversos hábitos que corroboram com o atual cenário, dentre eles: ausência de planejamento e descontrole financeiro, dificuldade de gerenciamento e consumismo. Dessa maneira, consideramos o desenvolvimento de um sistema gerenciador de finanças como contribuidor para a mitigação da problemática do descontrole financeiro no Brasil. 

<h1 id="justificativa"> 3. Justificativa </h1>
Ao considerar os fatores préviamente mencionados, torna-se notório que a raíz do problema trata-se, principalmente da ausência de educação financeira nas escolas, um hábito alimentado por gerações, como mostra a pesquisa do Instituto XP e da Nova Escola: somente 23% dos professores introduzem educação financeira no contexto das aulas. Portanto, o sistema tem o objetivo de auxiliar no desenvolvimento de responsabilidade financeira e olhar estratégico, mapeamento de gastos e percepção crítica de todos os setores com gastos disponibilizados pelo usuário através dos seguintes pontos: 

•	Centralização de todas as transações, reunindo-as em uma plataforma que pode ser visualizada de forma clara e completa com as finanças;

•	Auxílio na identificação de oportunidades de economia e estratégias coerentes com dados precisos e atualizados diante do montante disponibilizado;

•	Criação de orçamentos e acompanhamento de metas financeiras;

•	Oferecer informações e recursos extras de forma simples e didática sobre decisões vantajosas financeiramente.

<h1 id="descricao-do-produto"> 4. Descrição do Produto </h1>
O software proposto será uma aplicação web com disponibilidade _mobile_ e _desktop_ para controle de despesas pessoais, sendo necessário, em primeiro momento, a realização de um cadastro para utilizar quaisquer recursos disponibilizados. Em sequência, as seguintes funcionalidades serão permitidas:

•	Cadastro manual das despesas do indivíduo.

•	Criação de categorias definidas pelo usuário, como alimentação, transporte, luz, entre outras.

•	Definição de limite de gastos por categoria e monitoramento do desempenho financeiro.

•	Geração de gráficos e relatórios detalhados para a visualização dos principais gastos e oportunidades de economia.

•	Estabelecimento de metas financeiras e o acompanhamento do progresso do usuário.

•	Compartilhamento de conteúdos extras, por exemplo: apresentação de novas formas de investimento.

<h1 id="clientes"> 5. Clientes, Usuários e Demais Envolvidos </h1>

•	Clientes: Bancos de investimento, patrocinadores e clientes finais (usuário).

•	Usuários: Gama de indivíduos que deseja obter controle financeiro ou organizar despesas. 

•	Demais Envolvidos: Desenvolvedores, designers, testadores, equipe de marketing e suporte técnico serão _stakeholders_ no processo de desenvolvimento e manutenção do _software_.

<h1 id="criterios"> 6. Critérios de Qualidade </h1>
O desenvolvimento do software será guiado pelos seguintes critérios de qualidade:
•	Interface intuítiva, clara e organizada para facilitar o uso por diferentes perfis de usuários.

•	Proteção das informações financeiras dos usuários através de medidas de segurança robustas.

•	Cálculos e relatórios gerados pelo software devem ser exatos e confiáveis.

•	O software deve ser rápido e responsivo, mesmo ao lidar com grandes volumes de dados.

•	A plataforma deve ser capaz de suportar um número crescente de usuários e transações sem comprometer a performance.

<h1 id="diagrama"> 7. Diagrama de Caso de Uso </h1> 

<img src="https://github.com/user-attachments/assets/dae2317d-7d1c-4c33-ace5-f3015a7f90f7" width="600" heigth="500"/>


<h3 id="especificacao-casos-de-uso"> 8. Especificação dos Caso de Uso:</h3> 

![image](https://github.com/user-attachments/assets/6fd0a970-16eb-4ba4-8b73-aee2b91b1320)

![image](https://github.com/user-attachments/assets/5e8d3835-82ff-4bf0-863f-10e32a60fd39)

![image](https://github.com/user-attachments/assets/8f10c59f-f51e-459c-8e3a-33293daddb55)

![image](https://github.com/user-attachments/assets/4aeae071-163b-44ac-a646-58b77de017f5)

<h3 id="casos-de-uso-resumo"> 9. Resumo dos Casos de Uso:</h3> 

* Realizar Cadastro: Processo em que um usuário deverá cadastrar suas credenciais para acessar o sistema e realizar todas as ações disponíveis neste.

* Realizar Login: Para realizar o login, o indíviduo deve inserir seu nome de usuário e senha para autenticar-se. O sistema verifica as credenciais fornecidas e, se forem corretas, concede acesso ao usuário. Caso contrário, exibe uma mensagem de erro e permite que o usuário tente novamente.

* Criar Categorias: O recurso permite definir e organizar suas despesas de maneira estruturada e organizada. O usuário pode criar categorias personalizadas, como "Alimentação", "Transporte" ou "Lazer", e atribuir as despesas correspondentes a cada um destes tópicos por períodos pré-determinados, semanalmente ou mensalmente, por exemplo.

* Cadastrar Despesas: Esse caso de uso permite que o usuário resgistre novas despesas no sistema. Este deve fornecer detalhes da despesa, como o valor gasto, a data em que a despesa foi realizada e a categoria à qual ela pertence. Após o preenchimento desses dados, o sistema a salva e a inclui nas análises financeiras do usuário. 

* Receber Gráficos e Relatórios: O sistema oferece a funcionalidade de gerar e fornecer relatórios detalhados sobre as despesas e outras métricas financeiras. O usuário pode solicitar relatórios periódicos, como mensal ou anual, ou personalizar os relatórios com base em critérios específicos. O sistema também oferece gráficos que representam visualmente as despesas e outras informações financeiras. Esses gráficos podem incluir gráficos de barras, setores ou linhas, e ajudam o usuário a visualizar e compreender suas finanças de forma intuítiva.

* Receber Estratégias: A funcionalidade de receber estratégias oferece recomendações personalizadas para ajudar o usuário a gerenciar suas finanças. Baseadas em dados sobre os hábitos de gasto e objetivos financeiros do usuário, essas estratégias podem incluir dicas de economia, sugestões para redução de gastos e planos para alcançar metas financeiras. 

* Receber Conteúdo Extra: O sistema fornece acesso a conteúdo extra, como artigos, tutoriais e guias, que são projetados para educar e informar o usuário sobre gestão financeira. Esse conteúdo pode incluir dicas sobre orçamento, investimentos e economia, oferecendo ao usuário informações adicionais que podem ser úteis para aprimorar seu conhecimento financeiro e suas habilidades de gestão. 


<h1 id="referencias"> 10. Referências </h1>

DATAFOLHA: 67% dos brasileiros não fazem reserva financeira. **F. de São Paulo**, São Paulo, 11 de dez. de 2023. Disponível em: <https://icleconomia.com.br/67-dos-brasileiros-nao-fazem-reserva-financeira/>. Acesso em: 31 de ago. de 2024.

MAIORIA dos professores sente falta de formação em educação financeira. **Valor Investe**, São Paulo, 6 de jun. de 2023. Disponível em: <https://valorinveste.globo.com/educacao-financeira/noticia/2023/06/06/maioria-dos-professores-sente-falta-de-formacao-em-educacao-financeira.ghtml>. Acesso em: 31 de ago. de 2024. 


