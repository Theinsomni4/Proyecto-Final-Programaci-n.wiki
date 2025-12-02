
Sistema de Gestión de Soporte Técnico – TechClassUC
________________________________________
1. INTRODUCCIÓN
El presente manual describe el uso del Sistema de Gestión de Soporte Técnico desarrollado para la empresa TechClassUC.
El objetivo del sistema es organizar la atención de clientes que solicitan soporte técnico, mantenimiento o presentan reclamos, utilizando estructuras de datos que permiten un control eficaz del flujo de atención.
________________________________________
2. OBJETIVO DEL SISTEMA
Permitir al usuario:
•	Registrar nuevos clientes.
•	Atenderlos en orden de llegada.
•	Guardar soluciones aplicadas.
•	Cerrar servicios.
•	Consultar historial.
•	Revisar las acciones realizadas durante la jornada.
________________________________________
3. DESCRIPCIÓN GENERAL DE LA INTERFAZ
El sistema contiene las siguientes áreas y controles:
3.1 Campos de Entrada
•	Nombre: Permite ingresar el nombre del cliente.
•	Descripción: Describe el problema del cliente.
•	ID Atención: Permite identificar al cliente activo en atención.
•	ID Eliminar: Se utiliza para eliminar un cliente de recepción.
•	Solución: Campo donde se escribe la solución aplicada.
3.2 Listas desplegables
•	Tipo de Solicitud: Define la razón del servicio:
o	SOPORTE
o	MANTENIMIENTO
o	RECLAMO
•	Prioridad:
o	NORMAL
o	URGENTE
3.3 Áreas de texto
•	Recepción: Muestra clientes en espera.
•	Atención: Muestra cliente activo.
•	Cierre: Contiene clientes finalizados.
•	Historial: Registro de clientes atendidos.
•	Registro: Lista de acciones realizadas en el sistema.
3.4 Botones
•	Agregar Cliente
•	Eliminar Cliente
•	Atender
•	Guardar Solución
•	Cerrar Atención
________________________________________
4. FLUJO DE FUNCIONAMIENTO
________________________________________
4.1 Agregar cliente
1.	Escriba el nombre.
2.	Escriba la descripción del problema.
3.	Seleccione el tipo de solicitud.
4.	Seleccione la prioridad.
5.	Presione Agregar Cliente.
 El cliente quedará registrado en la lista de Recepción.
________________________________________
4.2 Eliminar cliente de recepción
1.	Escriba el ID del cliente.
2.	Presione Eliminar Cliente.
 El sistema elimina al cliente si existe.
________________________________________
4.3 Atender cliente
1.	Pulse el botón Atender.
 El primer cliente en recepción pasa a la cola de atención.
________________________________________
4.4 Guardar solución
1.	Escriba el ID del cliente en atención.
2.	Escriba la solución.
3.	Presione Guardar Solución.
 La solución queda asignada al cliente.
________________________________________
4.5 Cerrar atención
1.	Presione el botón Cerrar.
 Si el cliente tiene solución registrada, se mueve a cierre e historial.
 Si no tiene solución, el sistema muestra un error.
________________________________________
5. VALIDACIONES DEL SISTEMA
•	No permite cerrar sin solución.
•	No permite guardar solución sin seleccionar cliente.
•	Valida ID.
•	No permite campos vacíos.
•	Controla flujo correcto entre colas.
________________________________________

6. REGISTRO Y CONTROL
Cada acción realizada queda guardada en el área Registro, incluyendo:
•	Agregar cliente
•	Eliminar cliente
•	Atender
•	Guardar solución
•	Cerrar atención
________________________________________
7. CONCLUSIÓN
Este sistema permite simular la gestión de soporte técnico de forma eficiente, práctica y segura, utilizando estructuras de datos dinámicas y control lógico por etapas.
