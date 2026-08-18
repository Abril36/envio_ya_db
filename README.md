EnvíoYa - Sistema de Gestión de Envíos y Logística Urbana
1. Definición del Dominio del Problema
* Contexto y Problemática
En la logística de última milla, el seguimiento en tiempo real de los paquetes genera un volumen constante de eventos por segundo (actualizaciones de ubicación, cambios de estado e intentos de entrega). En un modelo relacional tradicional, consultar la trazabilidad de un paquete requiere ejecutar uniones (JOINs) complejas entre tablas de envíos, clientes y registros de seguimiento, generando cuellos de botella y degradación en la velocidad de respuesta.

* Rol de la Base de Datos NoSQL
El sistema implementa MongoDB para optimizar las operaciones de lectura del estado de los paquetes. La flexibilidad de su esquema centrado en documentos permite consolidar toda la trazabilidad de un envío dentro del mismo registro, garantizando consultas inmediatas de bajo costo computacional y alta capacidad de escalabilidad horizontal.

2. Esquema de Colecciones (JSON Mockups)
El diseño contempla dos colecciones principales: clientes y envios.

  Colección: clientes
```json
{
  "_id": {
    "$oid": "66a01f2e8f1b2c001a9b4001"
  },
  "nombre": "Sofia Rossi",
  "email": "sofia.rossi@email.com",
  "telefono": "+541198765432",
  "direccion": {
    "calle": "Av. Corrientes 1234",
    "ciudad": "CABA"
  }
}
```
  Colección: envios
```json
{
  "_id": {
    "$oid": "6a83a9d32fbe92bd85eae084"
  },
  "codigo_seguimiento": "EY-2026-101",
  "cliente_id": {
    "$oid": "66a01f2e8f1b2c001a9b4001"
  },
  "destinatario": {
    "nombre": "Carlos Gómez",
    "direccion": "Calle Falsa 123",
    "ciudad": "Córdoba"
  },
  "paquete": {
    "peso_kg": 2.5,
    "fragil": true
  },
  "estado_actual": "EN_TRANSITO",
  "historial_estados": [
    {
      "estado": "CREADO",
      "timestamp": "2026-08-16T08:00:00Z",
      "ubicacion": "Centro de Distribución Central"
    },
    {
      "estado": "EN_TRANSITO",
      "timestamp": "2026-08-17T09:15:00Z",
      "ubicacion": "Hub Regional Norte"
    }
  ]
}
```
3. Fundamentación de la Lógica No Relacional
    Documentos Anidados (Embedded Documents):

- historial_estados: Se optó por anidar el array de eventos de seguimiento directamente en el envío debido al patrón de acceso de la aplicación: el mayor porcentaje de consultas busca obtener la trazabilidad completa del paquete. Anidarlo elimina operaciones de unión (JOINs) y permite recuperar la información relevante en una única lectura (I/O).

- destinatario y paquete: Al ser datos específicos e inmutables del paquete en el momento de su despacho, no requieren ser compartidos entre múltiples documentos.

    Referencias (Referencing):
- cliente_id: Se mantiene como una referencia hacia la colección clientes. Un cliente realiza múltiples envíos a lo largo del tiempo y sus datos de contacto pueden cambiar de forma independiente a sus paquetes antiguos; mantener la referencia evita duplicaciones desmedidas e inconsistencias en la base de datos.
