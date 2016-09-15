import java.util.*;
public class list4 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub

		//Declarar Scanner

		Scanner leia = new Scanner(System.in);

		//Variáveis


		int idade,
		menorIdade = 121,
		maiorIdade = -1;
		String Resultado;
		int tempo;
		 int contador = 1,
		 junior = 0,
		 adulto = 0,
		 medTempo = 0;
		int somaTempo = 0;
		
		

		//syso


		//processamento

		do {	

			do {
                 //aparecer aluno e o numero dele
				System.out.println("Aluno " + contador);
				//pedir idade
				System.out.println("Digite sua idade: ");
				idade = leia.nextInt();
               //se escrever idade errado:
				if (idade < 0 || idade > 120) {
					System.out.println("Idade Incorreta. Digite novamente:");
				} 

			} while (idade < 0 || idade > 120);
			//condições para idade
			if (idade < 16 ) {

				System.out.println("Categoria: Júnior");
				junior = junior + contador;


			} else if (idade < 65) {
				System.out.println("Categoria: Adulto");
				
				adulto = adulto + contador;
                
				
				do {
					System.out.println("Tempo de treinamento na academia (em anos): ");
					tempo = leia.nextInt();
				
				} while (tempo < 0); //&& tempo == int(tempo)
				
				//pegar o tempo e somar com a variavel.. assim vc está contando os tempos
				somaTempo = tempo + somaTempo;
				
				//a média é a soma dos tempos dividido por quantos tempos foram digitados
				medTempo = somaTempo / adulto;
						

			} else {
				System.out.println("Categoria: Melhor idade");
			}
			
			if (idade < menorIdade) {
				menorIdade = idade;
				
			}
			if (idade > maiorIdade) {
				maiorIdade = idade;
			}

			contador ++;
		} while (contador < 4);
		
		
		
          System.out.println("Menor idade: " + menorIdade);
          System.out.println("Maior idade: " + maiorIdade);
		leia.close();
	}


}

