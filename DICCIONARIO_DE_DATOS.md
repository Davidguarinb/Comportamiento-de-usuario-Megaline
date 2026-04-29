# Diccionario de datos

En este proyecto, trabajarás con cinco tablas diferentes.



* La tabla users (datos sobre los usuarios):



1. user\_id: identificador único del usuario.
2. first\_name: nombre del usuario.
3. last\_name: apellido del usuario.
4. age: edad del usuario (en años).
5. reg\_date: fecha de suscripción (dd, mm, aa).
6. churn\_date: la fecha en la que el usuario dejó de usar el servicio (si el valor es ausente, la tarifa se estaba usando cuando fue extraída esta base de datos).
7. city: ciudad de residencia del usuario.
8. plan: nombre de la tarifa.



* La tabla calls (datos sobre las llamadas):



1. id: identificador único de la llamada.
2. call\_date: fecha de la llamada.
3. duration: duración de la llamada (en minutos).
4. user\_id: el identificador del usuario que realiza la llamada.



* La tabla messages (datos sobre los SMS):



id: identificador único del SMS.

message\_date: fecha del SMS.

user\_id: el identificador del usuario que manda el SMS.



* La tabla internet (datos sobre las sesiones web):



1. id: identificador único de la sesión.
2. mb\_used: el volumen de datos gastados durante la sesión (en megabytes).
3. session\_date: fecha de la sesión web.
4. user\_id: identificador del usuario.



* La tabla plans (datos sobre las tarifas):



1. plan\_name: nombre de la tarifa.
2. usd\_monthly\_fee: pago mensual en dólares estadounidenses.
3. minutes\_included: minutos incluidos al mes.
4. messages\_included: SMS incluidos al mes.
5. mb\_per\_month\_included: datos incluidos al mes (en megabytes).
6. usd\_per\_minute: precio por minuto tras exceder los límites del paquete (por ejemplo, si el paquete incluye 100 minutos, el operador cobrará el minuto 101).
7. usd\_per\_message: precio por SMS tras exceder los límites del paquete.
8. usd\_per\_gb: precio por gigabyte de los datos extra tras exceder los límites del paquete (1 GB = 1024 megabytes).

