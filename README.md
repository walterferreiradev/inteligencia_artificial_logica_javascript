Noções básicas sobre lógica computacional com JavaScript

A lógica computacional é a base para o desenvolvimento de programas, pois permite organizar o pensamento de forma estruturada para resolver problemas. No contexto do JavaScript, essa lógica se manifesta na criação de instruções claras que o computador pode interpretar e executar. Aprender lógica é essencial antes mesmo de dominar completamente a linguagem.

O principal objetivo do estudo da lógica computacional é desenvolver a capacidade de analisar problemas e transformá-los em soluções passo a passo. Em JavaScript, isso envolve entender como declarar variáveis, utilizar operadores e estruturar comandos de forma coerente. Dessa maneira, o estudante aprende a pensar como um programador.

Outro objetivo importante é compreender estruturas de decisão, como if e else, que permitem ao programa tomar decisões com base em condições. Além disso, as estruturas de repetição, como for e while, ajudam a automatizar tarefas repetitivas, tornando o código mais eficiente e inteligente.

A lógica computacional também inclui a organização dos dados e o uso de funções, que são blocos de código reutilizáveis. Em JavaScript, as funções permitem dividir o problema em partes menores, facilitando a manutenção e a leitura do código. Isso contribui para a construção de programas mais organizados e profissionais.
Com o avanço no estudo, o aluno passa a entender conceitos mais complexos, como eventos, manipulação de dados e até mesmo o uso de requisições assíncronas. Tudo isso depende de uma base sólida em lógica, pois sem ela o desenvolvimento se torna confuso e propenso a erros.

Portanto, estudar lógica computacional com JavaScript tem como objetivo formar um pensamento estruturado, crítico e eficiente, preparando o aluno para resolver problemas reais com tecnologia. Como disse Aristóteles: “A base de toda ciência é a lógica.”
	 	
Capítulo 1: Briefing de Tecnologia: Fundamentos e Arquitetura da Linguagem JavaScript

O JavaScript consolidou-se como a linguagem de programação de propósito geral predominante para o desenvolvimento client-side, sendo o motor fundamental da interatividade na Web 2.0. Diferente de linguagens compiladas, o JavaScript é uma linguagem de script interpretada diretamente pelo navegador, o que elimina a necessidade de processos complexos de compilação e agiliza o desenvolvimento. Caracteriza-se por ser multiparadigma — suportando programação estruturada e orientada a objetos — e possui tipagem dinâmica (Duck Typing), onde o tipo da variável é definido pelo seu valor em tempo de execução. Embora compartilhe parte do nome com o Java, as linguagens são arquiteturalmente distintas: o JavaScript é integrado ao HTML e executado localmente, enquanto o Java opera via módulos compilados (applets) externos. Sua arquitetura é baseada em uma hierarquia de objetos, começando pelo objeto global window, e sua funcionalidade é ampliada por um robusto sistema de gestão de eventos que permite interações em tempo real com o usuário.

1. Origem e Evolução Histórica
A linguagem foi criada pela Netscape Communications Corporation, originalmente sob o nome Mocha, posteriormente LiveScript, e finalmente lançada como JavaScript em 1995 (integrando a versão 2.0B3 do navegador Netscape).
Padronização: Tornou-se um padrão da ECMA (European Computer Manufacturers Association). 	A implementação da Microsoft é conhecida como JScript ou ActiveScript (ActiveX).
 	
Independência do Servidor: Os scripts são executados diretamente pelo browser, sem a necessidade de processamento no servidor, o que elimina 	atrasos ecorrentes da latência da rede.
 	
Versões: A evolução acompanhou as versões dos 	navegadores, com marcos como o JavaScript 1.2 no Netscape 4 e Internet Explorer 4. Versões modernas (como a 1.7) introduziram recursos avançados suportados por motores como o Mozilla Firefox.


2. Distinções Fundamentais: JavaScript vs. Java
É um erro comum confundir as duas tecnologias. O quadro abaixo detalha as diferenças cruciais:
Característica
		
JavaScript
Java
			Integração
		
Código integrado diretamente na página HTML.
		
			   Módulo (applet) distinto da página HTML.
		
			Execução
		
			Interpretado pelo browser no momento da execução.
		
			 Código compilado antes da sua execução.
		
Poder e Complexidade
		
Simples, para aplicações rápidas e interativas.
		
Complexo, mais poderoso e de propósito geral.
		
			Acesso a Objetos
		
Tem acesso total aos objetos do browser.
		
Não tem acesso aos objetos do browser.
		
			Segurança/Confidencialidade
		
Código visível (nulo em confidencialidade).
		
			Código compilado (inde cifra vel/seguro).
		
			Performance de Carga
		
Não atrasa o carregamento da página.
		
Pode demorar minutos para carregar.
		

3. Arquitetura e Núcleo da Linguagem
3.1 Tipagem e Dados
O JavaScript utiliza Tipagem Dinâmica, permitindo que uma variável assuma diferentes tipos durante a execução.
Tipos Numéricos: Seguem o padrão IEEE 754, aceitando inteiros, octais, hexadecimais e ponto flutuante.
 	
Booleano: Valores true (1) ou false (0).
 	
Indefinido (undefined): Variável declarada, mas sem valor associado.
 	
Nulo (null): 	Ausência deliberada de valor. Nota: null == undefined é verdadeiro, mas null === 	undefined é falso (não são idênticos).
 	
Strings: Sequências de caracteres delimitadas por aspas simples ou duplas.
 	
Arrays: Coleções de itens indexados numericamente (pares inteiro-valor), podendo conter tipos de dados heterogêneos em um mesmo vetor.


3.2 Estruturas de Controle e Operadores
A linguagem oferece um conjunto completo de operadores (aritméticos, comparação, lógicos, bit a bit e atribuição) e estruturas de controle de fluxo similares ao C/C++:
Condicionais: if...else, 	switch...case e o operador ternário ?.
 	
Laços de Repetição: while, do...while, for e for...in (específico para iterar sobre propriedades de objetos).
 	
Interrupção: break (sai 	do ciclo) e continue (pula para a próxima iteração).


4. Teoria de Objetos e Prototipagem
O JavaScript é uma linguagem baseada em objetos, operando através de uma hierarquia clara:
Objeto Janela (window): O nível mais externo.
 	
Objeto Documento (document): Contido na janela, representa a página HTML.
 	
Objetos de Formulário (form): Contidos no documento.
 	
Elementos de Interface: Botões, campos de texto, rádio e checkboxes dentro do formulário.


Propriedades e Métodos
Propriedade: É um atributo 	ou característica (ex: document.bgColor).
 	
Método: É uma função associada ao objeto (ex: document.write() ou window.alert()).
 	
Protótipos (Prototypes): Forma 	eficiente de definir propriedades e métodos compartilhados por 	todas as instâncias de um objeto, economizando memória.


5. Interatividade: Funções e Eventos
As funções são blocos de código destinados a tarefas específicas, podendo receber argumentos e retornar valores através da instrução return. Em JavaScript, funções são tratadas como dados (podem ser atribuídas a variáveis).
Gestão de Eventos
A "mágica" da interatividade ocorre pela associação de eventos a funções:
	
onClick: Acionado ao clicar em um elemento.
 	
onLoad / onUnload: Disparados ao abrir ou fechar uma página.
 	
onMouseOver/onMouseOut: Relacionados ao movimento do cursor sobre elementos.
 	
onFocus/ onBlur: Ativação ou desativação de campos de formulário.
 	
onChange: Quando o valor de um campo é modificado e perde o foco.


6. Manipulação de Formulários e Janelas
O JavaScript expande a capacidade dos formulários HTML, permitindo ler e escrever dados em tempo real.
Campos de Texto: Propriedades como value, name e defaultValue.
 	
Botões Rádio e Checkbox: 	Verificação de estado via propriedade checked.
 	
Listas de Seleção: Acesso via selectedIndex.	
Janelas de Diálogo: 	alert() (aviso), prompt() (entrada de dados) e confirm()(validação booleana).
 	
Temporizadores: setTimeout()para execução atrasada e clearTimeout()para interrupção.


7. Segurança e Limitações
Por ser executado no lado do cliente, o JavaScript possui restrições severas para proteger o usuário:
Não pode ler ou abrir arquivos diretamente da máquina do usuário.
 	
Não pode criar arquivos (exceto cookies).
 	
Não tem acesso ao hardware do cliente ou configurações do sistema.
 	
Não pode iniciar outros programas.


8. Tratamento de Erros e Mensagens
O interpretador JavaScript identifica três categorias de erros:
Erros de Carregamento: Geralmente sintaxe (chaves ou parênteses não fechados).
 	
Erros de Execução: Uso indevido de comandos ou invocação de variáveis inexistentes.
 	
Erros Lógicos: O código roda, mas o resultado é 	incorreto. Requer revisão da construção lógica ou pontos de controle com alert().


Nota Crítica: O JavaScript é case sensitive. Diferenciar Variável de variável é fundamental para evitar erros de execução. Além disso, objetos nativos (como Date, Math, Array) começam com letra maiúscula, enquanto suas propriedades e métodos costumam iniciar com minúsculas.


Capítulo 2: Guia de Introdução básica JavaScript

	Este guia foi desenvolvido para fornecer uma base sólida em lógica de programação utilizando a linguagem JavaScript, combinando conceitos teóricos com a prática necessária para o domínio da ferramenta.


1. Conceituação de Tópicos Fundamentais
Algoritmos (O Passo a Passo): É uma sequência finita, ordenada e não ambígua de instruções ou passos necessários para resolver um problema ou realizar uma tarefa específica. Podemos comparar a uma receita de bolo, onde a ordem das ações é fundamental para o sucesso do resultado.
 	
Entrada (Input): São os dados iniciais ou ingredientes necessários 		para que o processo comece.
 		
Processamento: São as ações ou transformações realizadas sobre os dados de entrada (ex: misturar, assar).
 		
Saída (Output): É o resultado final esperado após a execução dos passos (ex: o bolo pronto).
 	
Variáveis e Constantes (Armazenamento de Dados): São espaços alocados na memória do computador para guardar informações que o programa precisa utilizar.
 	
Variáveis: Espaços de memória cujo valor pode ser alterado durante a execução do programa (ex: contador = contador + 1).
 		
Constantes: Espaços de memória para valores que permanecem fixos e não podem ser alterados após definidos (ex: PI = 3.1415).
 		
Tipos de Dados: 		
Inteiro 	(int): Números sem casas decimais (ex: idade).
 			
Real (float/ponto flutuante): Números com casas decimais ( ex: preço ou nota).
 			
Caractere/String: Sequências de texto delimitadas por aspas (ex: "Nome").
 			
Booleano (boolean): Valores lógicos que representam apenas dois estados: verdadeiro (true) ou falso (false).

Estruturas de Controle (Fluxo de Execução): São comandos que determinam 	a ordem e o caminho que o computador deve seguir ao executar as 	instruções. Elas podem ser:
 	
Sequenciais: Uma ação executada após a outra.
 		
Condicionais: 	Caminhos decididos com base em uma condição (se algo for verdade, faça X; senão, faça Y).
 		
Repetição (Loops): Comandos que permitem executar um trecho de código várias vezes até que um objetivo seja alcançado.
 	
2. Breve Histórico do JavaScript e Lógica Computacional
O JavaScript foi criado pela Netscape em 1995, inicialmente com o nome Mocha, depois LiveScript, antes de se tornar o JavaScript que conhecemos hoje. É importante destacar que ele é totalmente diferente da linguagem Java. Atualmente, é a linguagem essencial para a web, permitindo adicionar interatividade e dinamismo aos sites.
Na lógica computacional com JavaScript, os conceitos são aplicados da seguinte forma:
Algoritmos: Implementados através de funções e scripts que processam dados do usuário (via formulários ou comandos como prompt) e exibem respostas (via alert 	ou modificando o HTML).
 	
Variáveis: Declaradas com var (ou let/const	em versões modernas), permitindo que o programa "lembre" informações.
 	
Exemplo: var idade = prompt("Qual sua idade?");.
 	
Estruturas de Controle: O JavaScript utiliza if/else 	para decisões e for/while 	para repetições.
 	
Exemplo: if (idade >= 18) { alert("Maior de idade"); }.
 	
3. Jornada de Aprendizado: Prática e Desafios
Estudar JavaScript exige paciência e muita prática. Não é uma jornada fácil, mas com constância é possível atingir a destreza necessária para criar sistemas complexos. Abaixo, apresentamos aulas seguidas de exercícios para você treinar e subir para o seu Github como portfólio.
3.1 Pensamento Lógico Básico
Conceito: A lógica de programação é a organização do raciocínio para resolver problemas. Imagine que você precisa ensinar um robô a fazer algo; você deve ser extremamente detalhista nos passos.
Exercícios de Lógica (Sem Código):
Atravessar a rua: 1. Olhar para a esquerda. 2. Olhar para a direita. 3. Se não vier carro, atravessar. 4. Se vier carro, esperar e voltar ao passo 1.
 	
Trocar 	uma lâmpada: 1. Desligar o interruptor. 2. Pegar a escada. 3. Subir e tirar a lâmpada queimada. 4. Colocar a nova. 5. Descer e 	ligar o interruptor.
 	
Escovar os dentes: 1. Pegar a escova e a pasta. 2. Colocar pasta na 	escova. 3. Escovar os dentes por 2 minutos. 4. Enxaguar a boca.
 	
Entrar 	em casa: 1. Pegar a chave no bolso. 2. Colocar na fechadura. 3. Girar a chave. 4. Abrir a porta e entrar.
 	
Comprar pão: 1. Pegar o dinheiro. 2. Ir à padaria. 3. Pedir o pão. 4. Pagar. 5. Voltar para casa com o troco.


Desafio do Dia a Dia: Fazer Café
Passo 1: Pegar a cafeteira e o filtro.
 	
Passo 2: Colocar o pó de café no filtro.
 	
Passo 3: Colocar água no reservatório.
 	
Passo 4: Ligar a cafeteira.
 	
Passo 5: Aguardar a água passar pelo filtro.
 	
Passo 6: Servir o café na xícara.


3.2 Variáveis e Tipos de Dados em JS
Conceito: Variáveis são como caixas etiquetadas onde você guarda brinquedos (dados) para usar depois.
Exercícios Práticos (JavaScript): (Dica: Use console.log para ver os resultados no navegador)
Crie uma variável para seu nome e outra para sua idade: var nome = "João"; var idade = 25;
 	
Soma 	de dois números: var n1 = 10; var n2 = 5; var soma = n1 + n2; // Resultado: 15.
 	
Concatenar Strings: var saudacao = "Olá, " + nome;.
 	
Verificar Booleano: var estudaJS = true;.
 	
Calculando o dobro: var num = 8; var dobro = num * 2;.


Desafios Progressivos:
Fácil: Guarde o nome da sua cidade em uma variável e exiba um alerta.
 	
Médio: Receba dois números pelo prompt e exiba a multiplicação deles.
 	
Difícil: 	Receba um nome e uma idade, e exiba a frase: "Daqui a 10 anos, [Nome] terá [Idade + 10] anos" (Lembre-se de converter a 	entrada para número).


3.3 Estruturas Condicionais (if/else)
Conceito: O if (se) testa uma condição. O else (senão) é o caminho alternativo caso a condição seja falsa.

Mini Projeto: Sistema de Notas Passo a Passo:
Receba a nota do aluno (ex: 8.0).
 	
Use if	(nota >= 7) 	para verificar aprovação.
 	
Use else if (nota >= 4) para indicar que o aluno está em exame.
 	
Use else para indicar reprovação direta.


4. Guia de Prompts para Estudo Coordenado
Para manter-se motivado e sistemático, utilize estes prompts com o seu tutor de IA:
Prompt 1 (Raciocínio): "Dê-me um problema de lógica do cotidiano e me ajude a quebrá-lo em passos de entrada, 	processamento e saída antes de eu tentar codar em JavaScript".
 	
Prompt 2 (Depuração): "Eu escrevi este código em JavaScript e ele não está funcionando como eu esperava. Você pode me ajudar a encontrar o erro de lógica e explicar por que ele aconteceu?".
 	
Prompt 3 (Desafio Prático): "Crie um pequeno projeto que envolva variáveis e condicionais em JavaScript para eu praticar, e me dê	dicas de como posso melhorar a legibilidade do meu código 	(identação e nomenclatura)".
 	
Prompt 4 (Aprofundamento): "Explique como o JavaScript lida com a 	soma de números que vêm como texto do prompt e como posso evitar o 	erro de concatenação indesejada".
 	
Prompt 5 (Feedback): "Analise este algoritmo que eu criei para 	calcular o IMC e sugira como posso usar constantes em vez de 	variáveis onde for apropriado".
Lembre-se: "Saber programar é secundário. O importante é saber criar soluções bem definidas". Bons estudos!

Considerações
Para extrair a resposta ideal e construir o guia didático apresentado anteriormente, foi necessário aplicar uma estratégia de Engenharia de Prompts baseada em refinamento iterativo, contextualização pedagógica e estruturação de dados.
Abaixo, simulo o processo de elaboração, as variações testadas e o diagnóstico de problemas durante a interação com a IA.
1. Estratégias Elaboradas
A estratégia central foi transformar a IA de um simples "gerador de código" em um tutor instrucional. Para isso, foram utilizadas:
Contextualização por Analogia: Instruir a IA a usar exemplos do cotidiano (como receitas de bolo ou troca de lâmpadas) para diminuir a carga cognitiva do aluno iniciante.
Estruturação em Camadas: Solicitar primeiro a teoria, depois o contexto histórico e, por fim, a aplicação prática.
Gamificação e Portfólio: Integrar o aprendizado com o uso do Github, incentivando a criação de um histórico de progresso visível.
2. Evolução Gradativa dos Prompts (Simulação)
Abaixo, apresento cinco níveis de prompts que mostram o caminho percorrido até o comando final:
Prompt 1 (Exploratório): "Explique lógica de programação e JavaScript para quem não sabe nada."
Resultado: Resposta muito genérica e sem estrutura de aula.
Prompt 2 (Definição de Tópicos): "Defina algoritmos, variáveis e estruturas de controle. Depois, dê exemplos em JavaScript."
Resultado: Melhorou a teoria, mas os exemplos de código eram complexos demais para um primeiro contato.
Prompt 3 (Inclusão Pedagógica): "Explique os fundamentos da programação com analogias do dia a dia. Inclua exercícios simples de lógica sem código."
Resultado: Introduziu o pensamento computacional de forma correta, mas faltou a progressão para a linguagem JavaScript.
Prompt 4 (Estrutura de Guia): "Crie um roteiro de estudo de JavaScript começando pela história da linguagem, conceitos de lógica e 5 exercícios práticos por tópico."
Resultado: Quase completo, porém faltava a coordenação sistemática de como o aluno deveria estudar sozinho após ler o guia.
Prompt 5 (Final/Apresentado): "Conceitue tópicos de lógica (Algoritmos, Variáveis, Estruturas). Faça um histórico do JS. Crie aulas didáticas com exercícios progressivos para o Github e forneça prompts de auxílio ao estudante."
3. Dificuldades e Troubleshooting (Solução de Problemas)
Durante o processo de extração da melhor resposta, surgiram os seguintes desafios técnicos e conceituais:
A "Síndrome do Impostor" da IA: Em versões iniciais, a IA tendia a dar respostas extremamente técnicas, o que poderia frustrar o aluno iniciante. Solução: Adicionou-se a instrução "como se eu fosse iniciante" e o uso obrigatório de analogias.
Confusão de Sintaxe: Algumas vezes, a IA misturava conceitos de linguagens como Python (mais simples) com JavaScript. Solução: Reforçou-se que o foco deveria ser a interatividade da web e o uso de comandos específicos como alert() e prompt() do JavaScript.
Falta de Progressividade: A IA pulava de "Olá Mundo" para "Cálculo de IMC" sem passar pela lógica condicional básica. Solução: Foi solicitado explicitamente que os desafios tivessem "dificuldade progressiva" e que a lógica fosse resolvida antes do código (Método 5Qs).
Abstração Excessiva: Definições de variáveis como "espaços de memória" são abstratas para leigos. Solução: Instruiu-se o uso da analogia de "caixas etiquetadas" para facilitar a visualização mental do armazenamento de dados.
Este processo demonstra que a qualidade da resposta depende diretamente da capacidade do usuário em decompor a necessidade educacional em instruções claras e sequenciais

Miniguia
Para facilitar o estudo pós treino realizei um miniguia que pode ajudar você com uma revisão basilar sobre o que seria cada tópico, a fim de que auxilia a mente para fixar os pontos importantes da linguagem estudada.
  root((Lógica & JS))
    Pensamento Computacional
      Algoritmos: Sequência finita e ordenada [1, 2]
      Metodo 5Qs: Entrada, Processamento, Restrições, Resultado, Passos [3, 4]
      Decomposição e Abstração [5, 6]
    Armazenamento de Dados
      Variáveis: Espaços de memória voláteis [7-9]
      Constantes: Valores fixos [9, 10]
      Tipos: Inteiro, Float, String, Booleano [10-12]
    Estruturas de Controle
      Condicionais: if, else, switch-case [13-15]
      Repetição: for, while, do-while [16, 17]
      Modularização: Funções com parâmetros e retornos [18-20]
    Ecossistema JavaScript
      Interatividade: Validação e dinamismo web [21]
      Integração HTML: Scripts internos e externos [22-24]
      DOM: Manipulação da árvore hierárquica da página [25-27]
    Desenvolvimento e Ferramentas
      Ambiente: VS Code e Navegador [28, 29]
      Depuração: Breakpoints, Watch e Console [30-32]
      Boas Praticas: Indentação e Comentários [33-35]


Referências
4 Principles of Object-Oriented Programming. Khalil Stemmler, [s.d.]. Disponível em: https://khalilstemmler.com/articles/object-oriented/programming/4-principles/..
ATTEKITA DEV. Lógica de programação, por onde começar ? (Guia RÁPIDO de estudos completo para INICIANTES). Youtube, [s.d.]..
AUGUSTO, João. Tutorial Básico JavaScript. [S.l.]: IFSC, 2018. Disponível em: https://docente.ifsc.edu.br/joao.augusto/MaterialDidatico/2018-1/Introdução%20à%20Programação/JavaScript/Tutorial%20Básico%20JavaScript.pdf..
BENDERSKY, Eli. Teaching coding with JavaScript and p5.js. Eli Bendersky's website, [s.d.].
Computational Thinking with JavaScript Specialization. Coursera, [s.d.].
Constructivism. Office of Curriculum, Assessment and Teaching Transformation - University at Buffalo, [s.d.].
Curso Javascript Completo: Aula 01 - JS Interno e Externo. [S.l.]: Programação Web, [s.d.]. Disponível em: Youtube..
DÍAZ-LAUZURICA, Belkis; MORENO-SALINAS, David. Gamified Project-Based Learning in Vocational Education and Training Computer Science Courses. Computers, v. 15, n. 2, 82, 1 fev. 2026. DOI: https://doi.org/10.3390/computers15020082..
Does problem-based learning more closely align with constructivism ... [S.l.: s.n., s.d.].
ES6 classes and JavaScript prototypes. reinteractive blog, [s.d.].
Education Resources. p5.js, [s.d.].
GRILLO, Filipe Del Nero; FORTES, Renata Pontin de Mattos. Aprendendo JavaScript. São Carlos: USP, 21 fev. 2008. Disponível em: https://repositorio.usp.br/directbitstream/4cd7f9b7-7144-40f4-bfd0-7a1d9a6bd748/nd_72.pdf..
IEPSEN, Edécio Fernando. Lógica de Programação e Algoritmos com JavaScript: uma introdução à programação de computadores com exemplos e exercícios para iniciantes. São Paulo: Novatec, 2018..
Mastering OOP: Encapsulation, Abstraction, Inheritance, and Polymorphism Explained with JavaScript Examples. DEV Community, [s.d.]..
Mastering Object-Oriented Programming in JavaScript: A Beginner's Guide to JavaScript OOP and ES6 Classes (Part 5). Dev Genius, [s.d.].
Metodologias de ensino da lógica computacional com JavaScript orientada a objetos. [S.l.: s.n., s.d.]..
OOP Principles. The Odin Project, [s.d.]..
p5.js in the classroom. CodeGuppy, [s.d.].
SOLID Design Principles Every JavaScript and TypeScript Developer Should Know. Strapi, [s.d.]..
SOUZA, Jhonatan de. Curso Lógica de Programação 2026 – Aprenda em 3 Horas (De Verdade!). [S.l.]: Dev Aprender, [s.d.]. Disponível em: Youtube..
TENG, Kayla; CHUNG, Gregory K. W. K. Measuring Children's Computational Thinking and Problem-Solving in a Block-Based Programming Game. Education Sciences, v. 15, n. 1, 51, 7 jan. 2025. DOI: https://doi.org/10.3390/educsci15010051..
Tutorials. p5.js, [s.d.].
Understanding Prototype Inheritance and ES6 Classes in JavaScript. DEV Community, [s.d.]..
Why Project-Based Learning Turned Me Into an Educational Theorist. [S.l.: s.n., s.d.].
