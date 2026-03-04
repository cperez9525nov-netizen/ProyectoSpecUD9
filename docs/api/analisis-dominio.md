# ANÁLISIS DEL DÓMINIO

## 1.CREACIÓN DE TABLAS: PRINCIPAL Y SECUNDARIAS

La tabla principal será reservas. Las otras dos secundarias serán las de "Material Deportivo"
y la de "Usuarios", de las cuáles utilizaremos cierta información.

### TABLA RESERVAS

|    CAMPO     |   TIPO    |  ¿EN API?  |             MOTIVO            |
|--------------|-----------|------------|-------------------------------|
|   id         |   int     |    Sí      |Identificar cada reserva       |
|usuario_id    |  int(fk)  |    Sí      |Usuario que hace reserva       |
|tipo_deporte  |varchar(fk)|    Sí      |Deporte que se practica        |
|material_id   |  int(fk)  |    Sí      |Material que se reserva        |
|dia_reserva   |  date     |    Sí      |Día reserva del material       |
|hora_inicio   |  time     |    Sí      |Hora inicio reserva            |
|hora_fin      |  time     |    Sí      |Hora del fin de reserva        |
|cantidad      |  int      |    Sí      |Elementos que se necesitan     |
|color_mat     | ENUM(fk)  |    Sí      |Color del material/prenda      |
|precio        |  number   |    Sí      |Precio total material reservado|
|subtotal      |  number   |    Sí      |Precio por prenda/material     |
|estado        |  ENUM     |    Sí      |Pendiente/confirmado/cancelado |
|creado_en     |timestamp  |    Sí      |Cuándo se crea la reserva      |
|actualizado_en|timestamp  |    Sí      |Última modificación            |
|is_deleted    |timestamp  |    No      |Soft delete(interno)           |

Tener en cuenta:
 - La "id" de la reserva lo generará la BBDD. Es una id de sistema interno y no se utilizará para nada más.
 - El "precio" se generará sólo en el GET, y depende de la información de varios campos(material, cantidad de tiempo reservado).
 - El campo "is_deleted" no va incluido en la API por el borrado lógico o "soft delete" y por la semántica de los códigos de estado HTTP, ya que si la reserva no se encuentra disponible, la API devolverá '404' Not Found.

 ### DE LAS TABLAS "MATERIAL DEPORTIVO" Y "USUARIO"

* De la **TABLA USUARIOS** utilizaremos los siguientes parámetros:
  - id_usuario
  - fecha_nacimiento
  - sexo
  - peso
  - altura
  - correo_electronico

* De la **TABLA MATERIAL DEPORTIVO** usaremos:
  - material_id
  - talla
  - tipo_deporte
  - color
  - stock

## 2.CAMPOS DE LA ENTIDAD RESERVA QUE SE EXPONDRÁN EN LA API

De los campos nombrados en las tablas, el backend generará un archivo json con estos datos:
  - id(AUTO_INCREMENT).
  - usuario_id (int autogenerado).
  - material_id (int).
  - tipo_deporte (varchar).
  - estado (por defecto será 'pendiente').
  - creado_en, actualizado_en (timestamps automáticos).

Además:
  * Se incluirá el nombre del material, a parte del número identificativo, haciendo JOIN a la tabla material.
    - Se mostrará por ejemplo: tipo_deporte:"Jiu-jitsu".
  * También se incluirá el nombre del deporte (haciendo JOIN a la tabla material).
    - Se mostrará: nombre_material:"Rashguard".

La Base de Datos generará estos cuatro campos: id, precio, creado_en, actualizado_en.

## VALIDACIONES

Al crear o modificar reservas, se validará:

**CAMPOS OBLIGATORIOS:**
  - items(incluirá: tipo_deporte, cantidad, color, material), dia_reserva, hora_inicio, hora_fin.

**RESTRICCIÓN DE VALORES:**
  - dia_reserva >= creado_en (día actual de la reserva).
  - hora_inicio < hora_fin (la hora de inicio de la reserva no puede ser posterior al momento final de la reserva).
  - cantidad <= 5 (se limita reservar 5 materiales deportivos por persona).
  - tipo_deporte (limitado al material que se dispone y a un sólo deporte específico).

**LÓGICA ESPECÍFICA DEL DOMINIO:**
Los estados los gestionará el backend, siendo las opciones válidas:
  - Solo: 'pendiente', 'confirmada, 'cancelada'.
  - Al crear la reserva, automáticamente pasará al estado de 'pendiente'.
  
## CAPTURA DE PANTALLA 

![Captura de Swagger UI](./img/swagger-img.png)