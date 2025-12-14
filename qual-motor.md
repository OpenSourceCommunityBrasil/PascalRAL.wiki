# Qual motor de dados escolher?
[Home](home) \> Qual motor de dados escolher?

Essa é uma pergunta comum quando temos várias opções de escolha, então para te ajudar com essa tarefa, separamos alguns benchmarks abaixo com a comparação entre os diferentes cenários e qual motor se comportou melhor em cada caso:

# Delphi
No Delphi, utilizando o gerenciador de memória nativo da IDE, nota-se que o motor Sagui é o mais performático das opções que o framework oferece no momento, porém se trocarmos o gerenciador de memória padrão da IDE, o mORMot2 passa a ser o mais performático. O Sagui, apesar de perder performance, ainda consegue um desempenho razoável, de acordo com o gráfico abaixo

![](https://docs.google.com/spreadsheets/d/e/2PACX-1vQQ-tumA_HFJdvoFoztRWFVokDwf_6UrzdFswFo5a-u0QLRFBuLMlmOoa3Hp2qiq0k1S5kE-8IjQein/pubchart?oid=386930448&amp;format=image)

# Lazarus
No Lazarus, o mORMot2 já é superior em todos os cenários com o Sagui vindo em segundo lugar como mostrado no gráfico abaixo:

![](https://docs.google.com/spreadsheets/d/e/2PACX-1vQQ-tumA_HFJdvoFoztRWFVokDwf_6UrzdFswFo5a-u0QLRFBuLMlmOoa3Hp2qiq0k1S5kE-8IjQein/pubchart?oid=66276467&format=image)