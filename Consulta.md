__Programación Funcional y Reactiva Trabajo de consulta Higher Order Functions__


METODO DE INTEGRACION SIMPSOM 1/3

Regla de Simpson

Método de integración para calcular integrales definidas donde se conectan grupos sucesivos de puntos sobre la curva mediante parábolas.

![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/630fd804-c91e-4d19-956d-15f4007ba43f)


![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/47a85d90-1f4b-4b99-ade6-7590d5fc30d2)

METODO DE SIMPSON 1/3

![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/ac74cc49-8465-4a91-a4cf-698602228349)

![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/69dceeca-37d5-483e-b88d-66d4ea310510)


__PREGUNTA 1__
1. Crear una función con nombre (integración) que use el método de Simpson para
calcular el valor aproximado de cualquier función. Se recomienda analizar lo
siguiente:
* El tipo de dato que devolverá la función integración:

El tipo de dato que devuelve la función (integración) es double.

* ¿Cuáles son los parámetros que recibe la función?

la función va a recibir 3 parámetros: 

    - función f(x): Una función que representa la función a integrar. 

    - valor a: El límite inferior del intervalo de integración.

    - valor b: El límite superior del intervalo de integración.

![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/07bf1558-7dd2-4d5c-a9f4-483211503bb4)

__PREGUNTA 2__

Aproxima el valor de las siguientes integrales definidas usando la función
integración creada en el paso 1.

__integral 1__

![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/369b85ff-92c8-4123-9e4a-1c58ecb930f8)



![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/632b8715-3971-4213-820a-e6c645b34d80)

*  crear la funcion f(x): 


![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/04f4301e-98a0-41d0-82d3-86ed6a523102)

* creamos una variable donde podamos almacenar el resultado de la funcion integracion donde mandamos los 3 parametros

 la salida  7.333333333333333

__PREGUNTA 3__

Calcula el error que se presenta en cada aproximación. El error es igual al valor
absoluto de la resta entre el valor esperado y el valor obtenido, así:

![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/8207b254-1d49-4e72-a239-4aebc4f9be52)

Para calcular el error, debes elaborar una función que haga el cálculo respectivo.

![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/233f18ca-c1bd-42eb-8612-435937a772bc)

* creamos una funcion llamada calcularError que es de tipo Double 
* la funcion recibe dos parametros son de tipo Double
* utilizando la función math.abs, que devuelve el valor absoluto de un número.
* Calcula la diferencia entre el valor esperado y el valor obtenido.

PARA PODER LLAMAR A LA FUNCION REALIZAMOS:

![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/d4a5f079-fe04-41e9-8c37-7b0400a3ffc5)

*Creamos una variable de tipo Double con el resultado de la integración que calculamos anteriormente

![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/3f062739-21e0-4bc4-9c94-4270b01a7780)

*Creamos una variable donde es igual al resultado de la función calcularError
salida 0.0033333333333329662 


__SIGUIENTES INTEGRALES__

__Integral 2__

![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/3aa7c6d9-acc7-41fd-b10f-c6be917f604f)

Código

![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/e8da6336-b86e-4fba-8668-c3b924b40725)


__Integral 3__

![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/fa28256c-1944-4192-a7b0-cdbd2adf6827)

Código

![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/f7dae4a8-ac3c-493c-8cdf-c1d549e2aa3b)

__Integral 4__

![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/e50bfa45-aedc-4a4f-a7a1-1d8ecb84b27b)

Código

![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/477fbcd3-833d-460f-813f-acec6c54c7de)

__Integral 5__

![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/01ebb449-888b-46a1-a4c6-037392cfb231)

Código 

![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/e6cebb6e-7d35-4535-b94d-a5b2a9b852d4)

__Integral 6__

![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/e54504c8-a91c-46c9-8274-e5780b290bc1)

Código

![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/0023b922-db6f-415d-8ce4-53acdcbe5e1b)


__Integral 7__

![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/608b7805-b0b8-4da6-8bf8-a586ea605ed5)

Código

![image](https://github.com/alexsan11/ConsultaProgramacion/assets/115738993/86d9cccd-8f26-49ff-a488-9ee5cd0318b6)
