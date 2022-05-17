| Campo| Información|
| -----| ---- |
| Autor | Felipe cortes - 28/03/2022 |
| Nombre | venta de apartamentos  |
| Descripción | Crear una aplicación con el fin de poder vender diferentes tipos de apartamentos con diferentes valores que son 150,180,200 millones de pesos el edificio tiene 10 pisos de venta al publico se puede ver su información del apartamento  con nombre completo del comprador numero de documento valor abonado y valor apagar además de tipo de apartamento en la compra . ) |
| Datos entrada| nombre, identificación y tipo de apartamento valor de abono  |
| Datos salida| valor restante de pago tipo de apartamento a recibir  |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![](https://i.picasion.com/pic92/1f1aa682ce016f7d0a6d7cfd22e360f2.gif)


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "CONSULTAR"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que el numero de identificacion sea correcto|
| | 5. Validar  monto pagado del apartamento |
| | 6. Validar mondo a deber del apartamento |
| | 7. Validar tipo de apartamento comprado  |
| | 8. validad informacion del apartamento comprado o abonado  |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de nombre y N.identificacion del usuario 

 

