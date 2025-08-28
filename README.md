//supertf.c
#include <stdio.h>
#include <string.h>
//estrutura da carta 
typedef struct {
   char nome [30];
   int forca;
   int velocidade;
    int inteligencia;
}Carta;
int main (){
    //criando duas cartas 
    Carta carta1={"Leao", 95, 80, 60};
    Carta carta2={"Gato", 95, 70, 80};
     
    int escolha; 
    printf("===SUPER TRUNFO===\n");
    printf("Carta 1: %s (Forca: %d, velocidade: %d, inteligencia: %d)\n",carta1.nome, carta1.forca, carta1.velocidade, carta1.inteligencia);
    printf("Carta 2: %s (Forca: %d, velocidade: %d, inteligencia: %d)\n",carta2.nome, carta2.forca, carta2.velocidade, carta2.inteligencia);
   
printf("Escolha um atributo para comparar:\n");
printf("1-forca\n");
printf("2-velocidade\n");
printf("3-inteligencia\n");
printf("opcao:");
scanf("%d",&escolha);

int valor1, valor2;
switch (escolha){
    case 1:
    valor1=carta1.forca;
    valor2=carta2.forca;
    break;
    case 2:
    valor1=carta1.velocidade;
    valor2=carta2.velocidade;
    break;
    case 3:
    valor1=carta1.inteligencia;
    valor2=carta2.inteligencia;
    break;
    default:
    printf("opcao invalida!\n");
    return 0;
}

printf("\nComparando...\n");

if (valor1 > valor2) {
    printf("Carta 1 (%s) vence!\n", carta1.nome);
} else if (valor2 > valor1) {
    printf("Carta 2 (%s) vence!\n", carta2.nome);
} else {
    printf("Empate!\n");
    
    
}

return 0;
}
