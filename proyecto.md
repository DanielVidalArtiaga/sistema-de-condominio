# Solicitud de construcción de sistema de administración de edificio.

- Un administrador de un edificio me solicito crear un sistema para llevar el orden y manejar de mejor manera la gestión administrativa del condominio (edificio).
El sistema debe registrar colaboradores, sus horarios, turnos y horas extras de los distintos roles (los cuales son: Conserjes, auxiliar de aseo, mantención, jardinero), para obtener la remuneración correspondiente. Además el sistema debe registrar, cada propietario y el pago gastos comunes de cada departamento (también si la propiedad está ocupada por un arrendatario), debe registrarse mes a mes. 
En cuanto al registro de los servicios básicos, trabajos externos y mantenimientos de ascensores, entre otros. También debe registrar detallando los trabajos, lo pagado con los datos correspondientes para la conciliación (informe). 



# 1. Concepción
Problema: Gestión manual/desordenada de colaboradores turnos y horas extras. Pagos y gastos del edificio.  
Objetivo:  
Centralizar y automatizar el control administrativo del edificio.  
Alcance inicial:  
•	Gestión de colaboradores (turnos, horas, remuneraciones)  
•	Gestión de propietarios/departamentos   
•	Control de gastos comunes (mensual)  
•	Registro de gastos (servicios, mantenciones, trabajos externos)  
•	sistema web (acceso centralizado)   

________________________________________

# 2. Indagación
•	¿Cómo se calculan exactamente las remuneraciones?   
Respuesta: Las remuneración se basan en el cumplimiento del contrato, este está realizado según el rol de los colaboradores, mayordomo, conserjes, auxiliares, mantención. Esto se realiza mediante libros de asistencia.  
Mantención y auxiliares cumplimiento de horario de lunes viernes de 8:30 a 18:30 con 1 hora de colación (todas las liquidaciones consideran 30 dias), si se requiere horas extras se le solicitaran las cuales fuera de horario son pagadas al 50% pero para días festivos al 100%.
En cuanto al rol de conserje, las horas serán solicitadas por el administrador o en su defecto por el mayordomo, si se requiere cubrir turnos de los demás conserjes.  
•	¿Cómo se calculan los gastos comunes?
Respuesta: Los gastos comunes son de un valor fijo, el cual sube anualmente según el IPC anual.

¿Quién determina trabajos externos? Mantención tiene trabajos básicos en cuanto a electricidad, plomería y carpintería, sin embargo cuando existen trabajos de mayor envergadura como problemas de matriz de agua, paneles eléctricos, alcantarillado se contrata empresa externa, esto se cotiza y se aprueba y se genera una orden de trabajo.
•	¿Qué pasa con morosos? 
Respuesta: Luego de un plazo prudente (10 días) Enfrenta severas medidas legales y administrativas. El administrador puede suspender servicios básicos como la luz, cobrar intereses moratorios, limitar el uso de espacios comunes y, con autorización del comité, publicar la lista de morosos. Además, los copropietarios morosos pierden el derecho a voto en las asambleas.  
•	¿Se necesitan reportes? ¿cuáles? 
Respuesta: Se requerirán reporte de asistencia, reporte de trabajados y mantenciones (pagadas/no pagadas), pago de gastos básicos.  

•	¿Quién registra la información? 
Respuesta: Administrador de edificio, Mayordomo.
________________________________________
# 3. Reglas de negocio
•	Cada departamento debe pagar gastos comunes mensualmente.  
•	Un departamento puede ocupado por propietario y/o arrendatario.  
•	Las horas extras deben registrarse y sumarse a la remuneración.  
•	No se puede registrar pago duplicado del mismo mes.  
•	Los gastos deben estar asociados a una categoría (mantención, servicio, etc.).  
•	Solo usuarios autorizados pueden modificar información crítica.  

________________________________________
# 4. Usuarios y permisos
Administrador:  
•	Control total del sistema.  

Mayordomo / administrativo:  
•	(opcional) registrar turnos extras / registrar asistencia / registrar trabajos.  

Contador (si aplica):  
•	Revisar/reportes financieros (ingresos/egresos) 
•	Validar pagos (conciliaciones)  

Administrador y Usuario básico (mayordomo)
________________________________________
## Excepciones
•	Pago duplicado de gastos comunes  
•	Datos incompletos al registrar gasto o colaborador   
•	Fallo en cálculo de remuneraciones  
•	Registro de horas fuera de turno  
•	Departamento sin propietario asignado  

________________________________________

# 6. Requerimientos No funcionales

**Autenticación y autorización:** acceso mediante autenticación (usuario/contraseña) con control por roles.  

**Auditoría y modificaciones:** El sistema debe mantener trazabilidad sobre los cambios realizados en la información crítica.  

**Disponibilidad:** El sistema debe encontrarse operativo durante los horarios de administración del edificio.  

**Rendimiento:** El sistema debe responder de forma eficiente ante consultas y registros administrativos.    

**Usabilidad en transacciones:** El sistema debe poseer una interfaz simple e intuitiva para facilitar el registro y consulta de información.    
 
**Manejo de errores:** El sistema debe gestionar errores de forma controlada y comprensible para el usuario.  

**Restricción de usabilidad:** El sistema debe limitar funcionalidades según el tipo de usuario autenticado.  

**Persistencia:** los datos deben almacenarse en base de datos relacional.  

**Respaldo:** copias de seguridad periódicas de la información.  


## RNF1 — Autenticación y autorización

El sistema debe garantizar que únicamente usuarios autorizados puedan acceder a la plataforma mediante autenticación segura.

Características:
Acceso mediante usuario y contraseña.
Contraseñas almacenadas de forma cifrada.
Control de acceso por roles:
Administrador
Mayordomo
Contador (opcional)
Cierre de sesión seguro.
Restricción de acceso a módulos según permisos.  

**Objetivo:** Proteger la información sensible del edificio y evitar accesos no autorizados.

## RNF2 — Auditoría y modificaciones

El sistema debe mantener trazabilidad sobre los cambios realizados en la información crítica.

Características:
Registro de:
usuario que realizó el cambio
fecha y hora
información modificada
Historial de modificaciones en:
pagos
gastos
colaboradores
departamentos
Solo usuarios autorizados podrán modificar registros críticos.
El sistema debe permitir identificar cambios incorrectos o manipulaciones.  

**Objetivo:** Garantizar control administrativo, transparencia y seguimiento de operaciones.

## RNF3 — Disponibilidad

El sistema debe encontrarse operativo durante los horarios de administración del edificio.

Características:
Disponibilidad mínima esperada:
lunes a viernes
horario laboral
Capacidad de recuperación ante fallos menores.
Respaldo periódico de la base de datos.
Acceso desde red local o internet según configuración del administrador.  

**Objetivo:** Permitir continuidad operativa y acceso constante a la información administrativa.

## RNF4 — Rendimiento

El sistema debe responder de forma eficiente ante consultas y registros administrativos.

Características:
Tiempo de respuesta inferior a 3 segundos en operaciones comunes.
Optimización de consultas a base de datos.
Capacidad de manejar múltiples registros:
colaboradores
pagos
gastos
reportes
Generación de reportes en tiempos razonables.  

**Objetivo:** Evitar lentitud en procesos administrativos y mejorar la productividad.

## RNF5 — Usabilidad en transacciones

El sistema debe poseer una interfaz simple e intuitiva para facilitar el registro y consulta de información.

Características:
Formularios claros y organizados.
Validación visual de errores.
Navegación simple entre módulos.
Confirmación de operaciones importantes:
pagos
eliminación
modificaciones
Diseño orientado a usuarios sin conocimientos técnicos avanzados.  

**Objetivo:** Reducir errores operacionales y facilitar el aprendizaje del sistema.

## RNF6 — Manejo de errores

El sistema debe gestionar errores de forma controlada y comprensible para el usuario.

Características:
Mensajes claros ante errores:
pagos duplicados
datos incompletos
acceso denegado
fallas de conexión
Validación de datos antes de guardar información.
Prevención de caídas del sistema por errores de usuario.
Registro interno de errores críticos para soporte técnico.  

**Objetivo:** Mantener estabilidad del sistema y mejorar la experiencia del usuario.

## RNF7 — Restricción de usabilidad

El sistema debe limitar funcionalidades según el tipo de usuario autenticado.

Características:
El administrador tendrá acceso completo.
El mayordomo tendrá acceso limitado:
registrar asistencia
consultar información
Usuarios sin permisos no podrán:
eliminar registros críticos
modificar pagos
acceder a reportes financieros
Restricción de acceso directo mediante URL.  

**Objetivo:** Mantener seguridad, integridad y control de las operaciones administrativas.  

________________________________________
# 7. QFD aplicado al proyecto
**Necesidades del cliente (lo que indico el administrador)**  
•	Control de colaboradores y remuneraciones   
•	Control de gastos comunes   
•	Registro de gastos del edificio   
•	Orden administrativo   
•	Reportes claros  

**Funcionalidades derivadas**
•	Registrar colaboradores 
•	Registrar turnos y horas extras 
•	Calcular remuneraciones 
•	Registrar pagos de gastos comunes 
•	Detectar morosos 
•	Registrar gastos (mantención, servicios) 
•	Generar reportes


**Priorización con MoSCoW**

**MUST** (obligatorio — sin esto no sirve)
•	Registrar colaboradores 
•	Registrar turnos y horas extras 
•	Calcular remuneraciones 
•	Registrar pagos de gastos comunes 
•	Evitar pagos duplicados 
•	Registrar gastos del edificio 

**SHOULD** (importante pero no crítico)
•	Detectar morosos 
•	Generar reportes básicos 
•	Asociar arrendatario/propietario 
•	Categorizar gastos 

**COULD** (mejora, si hay tiempo)
•	Reportes avanzados (gráficos, históricos) 
•	Gestión de usuarios más compleja (contador, etc.) 
•	Historial detallado de cambios 

**WON’T** (por ahora no)
•	App móvil 
•	Integración con bancos 
•	Automatización de pagos

________________________________________

# 8. Criterios de aceptación 
**✔ Gestión de colaboradores**  

**Given** no existe el colaborador en el sistema  
**When** el administrador registra un nuevo colaborador con su rol  
**Then** el sistema guarda correctamente el colaborador  
  
**Given** existe un colaborador registrado  
**When** el administrador ingresa turnos y horas extras  
**Then** el sistema almacena correctamente la información  

**Given** existen horas trabajadas y horas extras registradas  
**When** se calcula la remuneración  
**Then** el sistema entrega el monto total según reglas definidas  

________________________________________
**✔ Gestión de gastos comunes**
**Given** existe un departamento registrado  
**When** el administrador registra el pago mensual  
**Then** el sistema guarda el pago correctamente  
  
**Given** existe un pago registrado para un departamento en un mes  
**When** se intenta registrar un nuevo pago del mismo mes  
**Then** el sistema rechaza el registro duplicado  

**Given** han pasado más de 10 días sin registrar pago  
**When** se consulta el estado del departamento  
**Then** el sistema lo marca como moroso  
________________________________________
**✔ Gestión de departamentos**  
**Given** no existe un departamento registrado  
**When** el administrador registra un departamento con propietario y/o arrendatario  
**Then** el sistema guarda la información correctamente  
 
**Given** existe un departamento registrado  
**When** se consulta su información  
**Then** el sistema muestra el responsable asociado   
________________________________________
**✔ Gestión de gastos**    
**Given** el administrador ingresa un gasto con categoría y monto  
**When** guarda el registro  
**Then** el sistema almacena el gasto correctamente  

**Given** existe un gasto registrado  
**When** se consulta su información  
**Then** el sistema muestra el detalle incluyendo fecha y documento asociado  

**Given** existen múltiples gastos registrados  
**When** el usuario consulta el historial  
**Then** el sistema muestra el listado completo de gastos  
________________________________________
**✔ Reportes**   
**Given** existen pagos registrados en el sistema  
**When** el usuario solicita reporte mensual de gastos comunes  
**Then** el sistema genera el informe correspondiente  
 
**Given** existen departamentos con deuda  
**When** el usuario solicita listado de morosos  
**Then** el sistema muestra los departamentos pendientes de pago  
 
**Given** existen registros de colaboradores y remuneraciones  
**When** el usuario solicita reporte de remuneraciones  
**Then** el sistema genera el informe correspondiente  
 
**Given** existen registros de trabajos y mantenciones  
**When** el usuario solicita reporte de trabajos  
**Then** el sistema genera el informe correspondiente  

________________________________________


# Actores de Caso de uso
**Administrador**  

**Mayordomo (usuario básico)**  

**Caso de uso**  

Caso de uso: Registrar pago de gasto común  (via correo o comprobante de pago)

•	**Actor: Administrador**   
•	Descripción: Permite registrar el pago mensual de un departamento   
•	Precondición: El departamento debe estar asociado a un propietario.   
•	Flujo principal:   
1.	El administrador selecciona el departamento   
2.	Ingresa el mes y monto   
3.	El sistema valida que no exista pago previo del mes en curso  
4.	El sistema registra el pago   


•	**Pos condición: Pago almacenado correctamente**

**Actor: Administrador (control total)**
Casos de uso  
•	Registrar colaborador   
•	Modificar colaborador   
•	Registrar turnos   
•	Registrar horas extras   
•	Calcular remuneración   
•	Registrar departamento   
•	Asignar propietario   
•	Asignar arrendatario   
•	Consultar departamento   
•	Registrar pago de gasto común   
•	Validar pago (evitar duplicado)   
•	Consultar estado de pago   
•	Identificar morosos   
•	Registrar gasto   
•	Consultar gasto   
•	Ver historial de gastos   
•	Generar reporte de gastos comunes   
•	Generar reporte de morosos   
•	Generar reporte de remuneraciones   
•	Generar reporte de trabajos  


**Actor: Mayordomo (usuario limitado)**
 Casos de uso  
•	Registrar asistencia / turnos   
•	Registrar horas extras   
•	Consultar turnos   
•	Consultar colaboradores   
•	Consultar gastos   
•	Consultar estado de pagos  

### imagen casos de uso
![caso de uso](C:\Users\USUARIO\Desktop\USS\2026\ingenieria en software\edinetv\casosdeuso.png)
![alt text](casosdeuso.png)

# Clases principales
\**👤 Colaborador**  
\•	id   
\•	nombre   
\•	rut   
\•	rol (conserje, aseo, mantención, jardinero)   
\•	sueldoBase   

** Turno**  
•	id   
•	fecha   
•	hora Inicio   
•	hora Fin  

** HoraExtra**  
•	id   
•	fecha   
•	cantidadHoras   
•	tipo (50% / 100%)  

**Departamento**  
•	id   
•	numero   
•	estado (ocupado / disponible)  

**👤 Propietario / 👤 Arrendatario**  
•	id   
•	nombre   
•	rut   
•	contacto   


**Pago**  
•	id   
•	mes   
•	año   
•	monto   
•	estado (pagado / pendiente)   

**Gasto**  
•	id   
•	tipo (servicio, mantención, etc.)   
•	descripcion   
•	monto   
•	fecha   
•	documento (boleta/factura)  

# Diagrama de Actividad
```mermaid
flowchart TD
A[Inicio] --> B[Registrar datos]
B --> C{Tipo de registro}

C -->|Colaborador| D[Ingresar datos colaborador]
C -->|Pago| E[Registrar pago gasto común]
C -->|Gasto| F[Registrar gasto]

D --> G[Guardar información]
E --> H{Pago duplicado?}
H -->|Sí| I[Rechazar registro]
H -->|No| G
F --> G

G --> J[Actualizar sistema]
J --> K[Fin]
```

# Diagrama de Estado
```mermaid
stateDiagram-v2
[*] --> Disponible
Disponible --> Ocupado : Se asigna propietario
Ocupado --> Moroso : No paga en 10 días
Moroso --> Ocupado : Regulariza pago
Ocupado --> Disponible : Se desocupa
```

# Diagrama de Secuencia
```mermaid
sequenceDiagram
actor Administrador
participant Sistema
participant BD

Administrador->>Sistema: Ingresar pago
Sistema->>BD: Validar pago existente
BD-->>Sistema: Resultado

alt Pago duplicado
    Sistema-->>Administrador: Error
else Pago válido
    Sistema->>BD: Guardar pago
    BD-->>Sistema: OK
    Sistema-->>Administrador: Confirmación
end
```

# Diagrama de Clases
```mermaid
classDiagram

class Colaborador {
  id
  nombre
  rut
  rol
  sueldoBase
}

class Turno {
  id
  fecha
  horaInicio
  horaFin
}

class HoraExtra {
  id
  cantidadHoras
  tipo
}

class Departamento {
  id
  numero
  estado
}

class Persona {
  id
  nombre
  rut
}

class Pago {
  id
  mes
  monto
  estado
}

class Gasto {
  id
  tipo
  monto
  fecha
}

Colaborador --> Turno
Colaborador --> HoraExtra
Departamento --> Persona
Departamento --> Pago
Gasto --> Departamento
```

# Diagrama de Objetos
## Gestion de pago gasto comun
**Este diagrama representa el pago gasto comun de un departamento
```mermaid
classDiagram

class colab1 {
  nombre: Juan Perez
  rol: Conserje
}

class depto1 {
  numero: 101
  estado: Ocupado
}

class pago1 {
  mes: Marzo
  monto: 50000
}

colab1 --> depto1
depto1 --> pago1
```
## Gestion de colaboradores
**Este diagrama representa la gestion de turnos y horas extras
```mermaid
classDiagram

class colab1 {
  nombre: Maria Lopez
  rol: Auxiliar
}

class turno1 {
  fecha: 01-03-2026
  hora: 08:30
}

class horaExtra1 {
  horas: 2
  tipo: 50%
}

colab1 --> Turno
colab1 --> HoraExtra
```
## Registro de gastos
**Este diagrama representa un gasto en mantencion.

```mermaid
classDiagram

class Gasto1 {
  tipo: Mantencion
  monto: 120000
}

class depto1 {
  numero: 101
}

depto1 --> gasto1: Gasto
```


# Diagrama de flujo
```mermaid
flowchart TD
A[Inicio] --> B[Ingresar solicitud]
B --> C{Tipo}

C -->|Pago| D[Validar pago]
D --> E{Duplicado?}
E -->|Sí| F[Error]
E -->|No| G[Guardar]

C -->|Colaborador| H[Registrar datos]
H --> G

C -->|Gasto| I[Registrar gasto]
I --> G

G --> J[Confirmación]
J --> K[Fin]
```


# Diseño del Sistema

## Estilo Arquitectónico

Para el desarrollo del sistema se seleccionó una arquitectura monolítica basada en el patrón MVC (Modelo - Vista - Controlador), implementada mediante el framework Django.

### Justificación de la arquitectura seleccionada

La arquitectura MVC fue seleccionada debido a que permite separar claramente:

- La lógica de negocio
- La interfaz de usuario
- El acceso a datos

Esto facilita:
- mantenimiento del sistema
- escalabilidad futura
- organización del código
- reutilización de componentes

Además, el enfoque monolítico resulta adecuado para sistemas administrativos de tamaño mediano, ya que simplifica el despliegue, desarrollo y administración del sistema.

### Relación con los requerimientos no funcionales

La arquitectura seleccionada permite cumplir:

- Seguridad mediante autenticación y roles
- Control de acceso
- Mantenibilidad
- Rendimiento adecuado
- Facilidad de administración
- Integración centralizada con PostgreSQL

---

## Infraestructura del Sistema

El sistema será implementado como una aplicación web centralizada.

### Componentes principales

- Cliente web mediante navegador.
- Servidor de aplicaciones Django.
- Base de datos PostgreSQL.
- Servidor Windows Server para despliegue inicial.

### Componentes de soporte

- Nginx como servidor web y balanceador de peticiones.
- Gunicorn como servidor de aplicaciones para Django.
- PostgreSQL como sistema gestor de base de datos relacional.

---

## Capas del Sistema

El sistema seguirá una separación lógica por capas para mantener organización y mantenibilidad del código.

| Capa | Función |
|---|---|
| Views | Recepción de solicitudes y controladores |
| Services | Lógica de negocio |
| Models | Acceso y representación de datos |
| Templates | Interfaz visual del sistema |

---

## Diagrama de Arquitectura de Alto Nivel

```mermaid
graph TD

A[Usuario Administrador / Mayordomo] --> B[Navegador Web]

B --> C[Aplicación Django MVC]

C --> D[Controladores / Views]
C --> E[Modelos]
C --> F[Templates HTML]

E --> G[(PostgreSQL)]

H[Servidor Windows Server] --> C
```


## Mejora.
 Reportes  
 •	Informe de ingresos extras (arriendo de estacionamientos, centro de eventos).  
 •	Sección de reclamos y denuncias.  
 •	Ficha de la documentación por colaborador (Ficha de documentos asociados).  
 •	Resumen de gastos del edificio  
 


## Conclusión.
Se utilizó QFD para identificar las necesidades del cliente y transformarlas en funcionalidades del sistema. Posteriormente, se aplicó el método MoSCoW para priorizar dichas funcionalidades, clasificándolas en obligatorias (Must), importantes (Should), deseables (Could) y fuera de alcance (Won’t), permitiendo enfocar el desarrollo en los elementos críticos del sistema.
