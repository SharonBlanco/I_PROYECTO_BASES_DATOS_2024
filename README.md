# FitLife Management - Sistema de Gestión para Cadena de Gimnasios

## Descripcion general

FitLife Management es un proyecto de base de datos desarrollado para resolver un problema real: una cadena de gimnasios llamada FitLife Gym que manejaba todo su registro de clientes, membresias, clases, equipo y ventas de forma manual, lo cual generaba errores administrativos y perdidas economicas.

Este sistema reemplaza ese proceso manual con una base de datos relacional en MySQL que organiza y automatiza toda esa informacion.

---

## Que problema resuelve

Antes de este sistema, el gimnasio tenia estos problemas:

- El registro de clientes, membresias y clases se hacia a mano en todas las sedes.
- Los errores de facturacion provocaban perdidas economicas.
- No habia control centralizado del inventario de equipo ni de las ventas de productos.
- Los clientes no tenian una forma facil de consultar informacion sobre sus membresias o clases.

El sistema automatiza todas estas tareas y centraliza la informacion en una sola base de datos.

---

## Que informacion maneja el sistema

El sistema esta organizado en las siguientes tablas, cada una con una funcion especifica:

### Personas y roles

| Tabla | Que guarda |
|---|---|
| Cliente | Nombre completo, identificacion, telefono, correo electronico y membresia asociada. |
| Funcionario | Nombre completo, identificacion, telefono y puesto que ocupa. |
| PuestoFuncionario | Catalogo de puestos disponibles (gerente, entrenador, analista, etc.). |

### Gimnasios y ubicaciones

| Tabla | Que guarda |
|---|---|
| Gimnasio | Nombre, telefono, direccion exacta y la ciudad donde se ubica. |
| Ciudad | Catalogo de ciudades de Costa Rica donde hay sedes. |
| Trabaja | Relacion entre funcionarios y gimnasios (un funcionario puede trabajar en varios gimnasios). |

### Membresias y clases

| Tabla | Que guarda |
|---|---|
| Membresia | Tipo de membresia (basica, estandar, premium, VIP, corporativa, familiar), costo y estado (pendiente, activa o inactiva). |
| Clase | Nombre de la clase (yoga, pilates, spinning, zumba, etc.), capacidad maxima y entrenador asignado. |
| Inscribirse | Relacion entre clientes y clases (un cliente puede inscribirse en varias clases). |

### Productos y ventas

| Tabla | Que guarda |
|---|---|
| Producto | Nombre, descripcion y precio de articulos a la venta (botellas de agua, toallas, shakers, guantes, etc.). |
| Venta | Registro de cada transaccion: que cliente compro, que producto, cuanto pago, cuantas unidades y en que fecha. |

### Equipo

| Tabla | Que guarda |
|---|---|
| Equipo | Nombre del equipo o maquinaria, estado (disponible, en mantenimiento o fuera de servicio), fecha de adquisicion y a que gimnasio pertenece. |

---

## Como se relacionan las tablas entre si

Las tablas no estan aisladas; estan conectadas mediante relaciones que reflejan la logica del negocio:

- Cada cliente tiene exactamente una membresia, pero una misma membresia puede ser compartida por varios clientes.
- Un cliente puede inscribirse en muchas clases, y una clase puede tener muchos clientes inscritos.
- Cada clase es impartida por un funcionario con puesto de entrenador.
- Un funcionario puede trabajar en uno o varios gimnasios.
- Cada gimnasio pertenece a una ciudad.
- Cada equipo pertenece a un solo gimnasio.
- Un cliente puede comprar muchos productos a traves de las ventas.

---

## Consultas incluidas

El script SQL incluye consultas que demuestran el funcionamiento del sistema:

- Listado de clientes con su tipo de membresia y costo, ordenados por apellido.
- Detalle de ventas mostrando el nombre del cliente y el producto adquirido.
- Listado de gimnasios con su ciudad asociada.
- Conteo de clientes inscritos por clase, mostrando el entrenador y el gimnasio correspondiente.
- Inventario de equipo por gimnasio.

---

## Tecnologias utilizadas

- Motor de base de datos: MySQL
- Herramienta de administracion: DBeaver
- Servidor local: Laragon (incluye MySQL integrado)
- Modelado: Draw.io para el diagrama relacional

---

## Estructura de archivos del proyecto

```
Script-7.sql                    Script completo de creacion de la base de datos,
                                tablas, datos de ejemplo y consultas.

ProyectoBD_segundoentregable    Documento del proyecto con objetivos, justificacion,
.docx                           requerimientos y modelo relacional.

DOCInstalacionSGBD.docx         Guia paso a paso para instalar DBeaver, Laragon
                                y configurar la conexion a MySQL.

DocumentacionEvidencia.docx     Evidencia de ejecucion de las consultas SQL
                                con capturas de pantalla y explicaciones.
```

---

## Como ejecutar el proyecto

1. Instalar Laragon y verificar que el servicio de MySQL este activo.
2. Instalar DBeaver y configurar la conexion a la base de datos MySQL de Laragon.
3. Abrir el archivo Script-7.sql en DBeaver.
4. Ejecutar el script completo. Esto creara la base de datos "proyecto1", todas las tablas, insertara los datos de ejemplo y ejecutara las consultas de prueba.

---

## Datos de ejemplo incluidos

El script viene precargado con datos de prueba para verificar el funcionamiento:

- 6 tipos de membresia con distintos costos y estados.
- 30 clientes registrados con sus datos personales.
- 6 funcionarios con diferentes puestos.
- 6 gimnasios distribuidos en ciudades de Costa Rica (San Jose, Liberia, Alajuela, Heredia, Puntarenas, Limon).
- 6 clases (Yoga, Pilates, Spinning, Zumba, Entrenamiento Funcional, Aerobicos).
- 10 equipos de gimnasio con distintos estados.
- 10 productos disponibles para la venta.
- 6 transacciones de venta registradas.
- 30 inscripciones de clientes en clases.

---

## Contexto academico

Proyecto desarrollado para el curso de Bases de Datos I, Tecnologico de Costa Rica, Campus San Carlos, primer semestre 2024.
