GRUPO: Avatar o caminho das aguas.

Nosso grupo é focado em soluvionar o problema de despejo de águas contaminadas em sistemas hídricos, fazendo com que o ecossistema daquele local seja danificado e em alguns lugares o dano é muito grande e irreversivel. Sendo esse problema citado na  ODS(Objetivos de Desenvolvimetno Sustentavel) de número 6 que tem como foco agua potavel e saneamento, paragrafo 3 que diz como meta melhorar a qualidade da agua e reduzir a poluição, eliminando despejo e minimizando a liberação de produtos quimicos e materias perigosos.
Para que possamos solucionar esse problema, tivemos que inicialmente pensar em uma maneira de sempre verificar a água que está sendo despejada, sendo assim pensamos em fazer a utilização de 3 sensores distintos, sendo eles:
•	sensor de PH com 4 bits de saida que varia entre 0 a 14, dado esses valores de maneira digital. Este sensor irá verificar constantemente a água que irá sair para que ela fique dentro do PH adequando para despejo, tendo em vista que rios e lagos ficam com valores entre 5 e 9, em nosso projeto deixamos como uma faixa de 6 a 9 pensando em manter a água mais próxima de neutra. Sendo assim esse sensor ira seguir a seguinte tabela verdade:

![sensor ph](https://github.com/ngscosta/caminho-das-aguas/assets/69377762/1018e4b3-9f19-4470-9863-2a55e3fc2472)

	Onde a esquação da soma de produtos será: X=(BCD’)+(B’C’D).
•	Sensor de condutividade eletrica de 4 bits de saida, onde ele varia entre 0 a 15, e o sensor será calibrado para que o limite dele seja 4 em binario, onde sera equivalente a 100 µS/cm, pois qualquer valor acima deste é considera como água contaminada, e irá causar problemas no ecosistema em que ela ser despejada, podendo ser um indicativo de presença de contaminantes perigosos como metais pesados ou altas quantidas de sais diluídos na água.

![sensor condutividade](https://github.com/ngscosta/caminho-das-aguas/assets/69377762/4e804dd9-9f18-4c6c-9049-16a482d610f2)

Onde a equação da soma de produtos será: X=B+A.
•	Sensor de presença de solidos indesejados, no caso sera um sensor ultrassônico de distância, que irá verificar caso alguma coisa passa por ele e assim mandando um sinal high de que há um solido indesejado na água que sera despejada.

Esses sensores serão posicionados alguns metros antes de sairem das estações de tratamento para que possam verificar constantemente a qualidade da água que será despejada. Porém só verificar não é o suficiente, sendo necessário que essa água volte para o tratamento, e pensando nisso, nosso projeto envolve a presença de uma comporta que irá funcionar de maneira a permitir ou não que a água seja despejada, e o acionamento dessa comporta será feito por meio de uma mini ULA que irá ficar verificando a qualidade da água utilizando os sensores.

Sobre o mini ULA utilizado:
Ele terá 2 portas de entrada para seleção de operação: S0 e S1. Onde as suas posições (altas ou baixas) acionam mecanismos lógico-aritméticos diferentes, representado na tabela abaixo:

Dessa forma, podemos relacionar dados de nosso projeto de forma com que podemos obter resultados expressivos e uteis. Para isso as equações deverão ser utilizadas da seguinte forma:
1-	Soma: Ao somar os valores binários de nossos dois sensores de PH e condutividade elétrica, obtemos um resultado onde esse valor irá indicar a carga total de poluentes da água.

2-	Subtração: Ao subtrair os valores binários dos sensores de PH e condutividade, podemos obter um valor que indica a diferença entre a acidez e a condutividade da água. Nesse caso, podemos interpretar que um valor positivo indica que a acidez é maior que a condutividade, enquanto um valor negativo indica o contrário.


3-	AND: Essa operação destaca os bits em que ambos os sensores têm valor 1, indicando a presença simultânea de determinação características.

4-	OR: Essa operação destaca os bits em que pelo menos um dos sensores tem valor 1, indicando a presença de determinadas características em qualquer um dos sensores.

E para deixar um pouco mais claro o funcionamento dela, segue alguns exemplos de utilização dela para monitorar as águas.
A soma pode ser utilizada para representar a urgência da realização do tratamento da água antes de ser despejada. Um valor alto significa que a água está com bastante poluentes e, portanto, precisa ser tratada de uma maneira prioritária.
	A subtração pode ser utilizada para indicar qual seria o problema que mais está afetando a água naquele momento. Se o valor for positivo, a acidez é maior que a condutividade, portanto, movendo recursos para tratar a acidez primeiro. Se o valor for negativo, move-se recursos para tratar poluentes que contribuem com a condutividade.
	O "AND" pode identificar se ambos os sensores possuem valores simultâneos, ou seja, os dois sensores indicam que há problema na água. Se o resultado da operação for 0000, significa que apenas um sensor (ou nenhum) está presente e operativo, ou seja, apenas o pH está indicando anomalia, porém nenhum problema com a condutividade, e vice-versa.
	O "OR" pode identificar se pelo menos um dos sensores possui algum tipo de valor. Isso indica que pelo menos um (ou ambos) estão ativos e indicam anomalias na água de alguma forma.

Agora sobre como será
posicionado os sensores e a comporta, temos a seguinte imagem para exemplificar: 
![projeto](https://github.com/ngscosta/caminho-das-aguas/assets/69377762/aebb4d08-11cf-457e-977e-0d3142d7a7ef)

 
Baseado nesse posicionamento, caso algum dos sensores identifiquem que a água não está própria para o despejo, será acionado uma comporta que irá fechar a saída da agua e fará com que ela retorne para a estação de tratamento, e com base na ula o operador da estação poderá direcionar essa agua baseada nos dados que ela oferecerá e assim fazendo um tratamento especifico para que a agua possa ser retornada aos sistemas hídricos naturais sem que haja risco de contaminação.

Referência bibliográfica:
RECURSOS HÍDRICOS, MONITORAMENTO DE VARIÁVEIS LIMNOLÓGICAS EM UMA SEÇÃO TRANSVERSAL DO RIO CATOLÉ GRANDE, ITAPETINGA, BAHIA. Conferencias UNB (Universidade de Brasília). Disponível em: https://conferencias.unb.br/index.php/ENEEAmb/ENEEAmb2016/paper/view/5094/1185. Acesso em: 06 de julho de 2023.

PH. Water Rangers. Disponível em: https://www.waterrangers.ca/testkits/tests/ph/. Acesso em: 06 de julho de 2023.
