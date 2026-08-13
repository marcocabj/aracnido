
#include <stdio.h>
#include <math.h>
/*

Escribe un programa que lea 10 números por teclado, los almacene en un array y muestre el promedio, el mayor y el menor.


*/








int main()
{
	int A[10],suma=0;
	int mayor,menor;

	float prom=0;

	printf("Ingrese 10 numeros:\n");
	for (int i=0; i<10; i++) {
		printf("Ingrese el %dº numero:\t",i+1);
		scanf("%d",&A[i]);
	}
	printf("Los numeros ingresados son:\n");
	for (int i=0; i<10; i++) {
		printf("El %dº numero es:\t%d\n",i+1,A[i]);

	}
	mayor=A[0];
	menor=A[0];
	for (int i=0; i<10; i++) {

		suma=suma+A[i];
		if (A[i]>mayor) {
			mayor=A[i];
		}
		if (A[i]<menor) {
			menor=A[i];
		}

	}
	prom =(float)suma/10;
	printf("El promedio es:\t%.2f\n",prom);


	printf("El numero mayor ingresado es:\t%d\n",mayor);
	printf("El numero menor ingresado es:\t%d\n",menor);






	return 0;
}