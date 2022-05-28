| Campo| Información|
| -----| ---- |
| Autor | Felipe cortes - 28/03/2022 |
| Nombre | Consultar compra  |
| Descripción | El comprador deberá elegir entre alguno de los 3 apartamentos en venta y saber con que valor debe apartar el apartamento sera abonado y reservado al comprdor con los datos solicitados como Nombre,Identificacion,Numero de apartamento . ) |
| Datos entrada| nombre, identificación y tipo de apartamento ,valor de abono  |
| Datos salida| valor restante a pagar , cuotas de apartamento , fecha de entrega  |
| Actor | usuario |
| Requerimiento  base  | RQ02|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![](https://i.picasion.com/pic92/f0c6b0f31e8faf3ccf6194177f2ab1f0.gif)
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "CONSULTAR"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que el numero de identificación sea correcto|
| | 5. Validar  monto pagado del apartamento |
| | 6. Validar mondo a deber del apartamento |
| | 7. Validar tipo de apartamento comprado  |
| | 8. validad reserva y apartado de apartamento  |
| | 9. validad información del apartamento comprado o abonado  |
| | 10. crear comprobante de pago |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de nombre y Identificación del usuario 

 