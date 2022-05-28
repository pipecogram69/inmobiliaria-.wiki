| Campo| Información|
| -----| ---- |
| Autor | Felipe cortes - 28/03/2022 |
| Nombre | saldo pendiente  |
| Descripción | ventana con el fin de alamacenar y dar a observar el saldo pendiente a deber sobre el apartamento adquirido al comparar el valor del apartamento con el abono inicial esto da como resultado el saldo pendiente) |
| Datos entrada| completar ventanas anteriores con la infmormacion personal a solicitar  |
| Datos salida| saldo pendiente a deber sobre el apartamento  |
| Actor | usuario |
| Requerimiento  base  | RQ03|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![](https://i.picasion.com/pic92/525fa0f8c434901f8e75baef55a4fe8d.gif)


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "CONSULTAR"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que el numero de identificacion sea correcto|
| | 5. Validar  monto pagado del apartamento |
| | 6. Validar mondo a deber del apartamento |
| | 7. Validar valor de apartamento comprado    |
| | 8. validad informacion del apartamento  abonado  |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.4. ingresar valor de abono apartamento|
|  | 3.4. Volver a la pantalla de nombre y N.identificacion del usuario| 

 

