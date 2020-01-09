Aqui tentarei explicar um problema sutil que ocorre devido ao comportamento do getchar, que passou despercebido por mim quando eu estava estudando.

Estudo de caso do seguinte código: 

`#include <stdio.h>`

`int main(void) {`
  `int a, b, c;`

  `a =0;`
  `b =0;`
  `c =0;`

  `int linhas=0;//`

  `char nota;`
  `printf("Digite as notas: ");`
  
  `while((nota=getchar()) != EOF){`
    `if(nota == '\n'){//`
      `++linhas;`
      `printf("%d",linhas);`
    `}`
    `switch(nota){`

      `case 'A':`
      `case 'a':`
	  
		`++a;`
		`break;`

      `case 'B': `
      `case 'b':`
	  
		  `++b;`
		  `break;`

      `case 'C':`
      `case 'c': ++c; break;`

      `//caso nota seja \n(tecla enter) \t(tab) ou ' '`
      `case '\n':`
      `case '\t':`
      `case ' ': break;`

      `//caso seja qlqr outra tecla`
      `default: printf("Digite uma nota valida\n"); break;`
    `}`
    `printf("%c",nota);`
  
  `}`

  `printf("Notas A: %d\nNotas B: %d\nNotas C: %d\n",a,b,c);`
  `return 0;`
`}`


Sera analisado nesse código o comportamento do bloco while e switch, e a função getchar.

Esse programa simples em C captura as notas digitadas, avalia se o que esta armazenado na variável nota é um caractere EOF,
caso seja falsa a condição, ele prossegue com o bloco de comando seguido de uma estrutura de condição múltipla chamada switch.

Partindo para a analise:

Dentro do argumento do while temos uma expressão de comparação:
	
	while((nota = getchar()) != EOF) 
	
A variável 'nota' esta sendo inicializada através da função getchar(), essa função lê apenas o primeiro caractere do buffer de entrada,
o buffer de entrada é o espaço na memoria que ficam os dados de entradas fornecido por um dispositivo de entrada padrão(stdin)
que nesse caso é o teclado, o conteudo pode ser visto na tela do terminal. A inicialização da variável fica contida dentro de
parenteses, caso contrario você recebera o seguinte aviso do compilador "warning: using the result of an assignment as condition
without parentheses [-Wparentheses]".
  
A variável, apos alimentada, sera comparada a constante inteira simbólica EOF que cujo valor é -1.
	
Seguindo... o bloco if avalia se o valor de 'nota' é um carácter de nova linha '\n'.
	
	Caracteres de nova linha são inseridos automaticamente no buffer de entrada pela tecla ENTER.
		
Caso positivo, sera pre-incrementada a variável linhas, que contara a quantidade de \n inserida, e exibido o valor atual.
	
por que usar esse if?
	sera necessário para entendermos o funcionamento do getchar
		
quando digitamos a letra A por exemplo, ela é atribuida a 'nota', e avaliada, apos isso, a variavel 'nota' é usada no switch,
que avaliara o seu valor, e se de acordo com um dos 'case's sera executado o comando de incrementação, e um break, o break interrompe
o bloco de comando do switch e vai ate o fim do bloco while, caso nao utilizemos o break, sera executado todos os demais comandos
das linhas abaixo. se ficou curioso pode tentar executar sem o break!
	
	O seguinte trecho:
	
	
		`case '\n':`
		`case '\t':`
		`case ' ': break;`

		
Ignora os caracteres \n \t e ' ' que seria o espaço, mas porque explicitar isso?
O getchar lê apenas o 1º valor do buff de entrada, então, quando digitamos um caractere e damos enter, no buffer de entrada é armazenado
o caractere digitado por nos, e o '\n'(ENTER), esse valor permanece no buffer mesmo quando o primeiro caractere é processado,
e na próxima execução do while ele é armazenado na variável 'notas' pela função getchar, em quanto houver dados no buffer getchar estará
lendo ele, como o buffer não foi apagado apos a primeira iteração do while, o caractere de nova linha é processado, por isso explicitamos
o case \n, para que esse caractere seja ignorado e seja executada a próxima iteração.
Só é pedido para entrar um novo caractere depois que o buffer de entrada é esvaziado.
	
o bloco if conta quantas vezes o '\n' é inserido, simplesmente para ilustrar oque foi dito acima, quando digitamos 'b' por exemplo,
ele é processado pelos blocos, e na proxima iteração o caractere '\n' é processado, quando chega na 3º iteração, é pedido pra entrar
um novo caractere.
	
"""

	digite um caractere:

	digitando A, pressionando ENTER

	buffer> |A|\n|

	processando A

	incrementando variável 'a' "bloco case 'a'"

	próxima iteração do while

	buffer |\n|

	processando '\n'

	executando o if

	incrementando variável 'linhas'

	executando comando do bloco 'case '\n':'

	próxima iteração do while

	buffer ||

	digite outro caractere

	...
"""