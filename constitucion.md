# Constitución de MisMotores

**Versión:** 1.0 — propuesta inicial para revisión  
**Fecha:** 28/12/2026  
**Proyecto técnico actual:** MyMotorTimeline (`antonio160484/myMotorTimeline`)

## 1. Propósito y visión

MisMotores es una aplicación web para que propietarios particulares gestionen sus vehículos y sus mantenimientos desde un único lugar. Debe ayudarles a consultar qué hicieron, cuándo lo hicieron y qué tienen pendiente, sin depender de papeles ni planillas dispersas.

El producto está concebido para una futura comercialización, pero el MVP será gratuito, sencillo y utilizable por personas reales. No se desarrollarán funciones comerciales antes de validar la necesidad. El nombre MisMotores es la identidad de trabajo aprobada; el renombrado técnico del repositorio, solución, proyecto y namespaces será una tarea independiente, no parte de esta constitución.

## 2. Alcance del MVP

### Funcionalidades objetivo
- Cuenta individual: registro, inicio y cierre de sesión seguros; acceso exclusivo a los propios datos.
- Gestión de uno o varios vehículos por cuenta: automóviles, motos, camionetas y otros tipos. No asumir que un vehículo siempre es un automóvil. Alta, listado, detalle, edición y baja conforme a una especificación.
- Datos básicos del vehículo: tipo, marca, modelo, año, patente y kilometraje actual. La patente debe normalizarse y ser única por propietario cuando corresponda; el identificador y propietario se gestionan en servidor. Revisar las reglas para vehículos sin patente antes de implementar esa variante.
- Historial de mantenimientos realizados por vehículo: tipo de mantenimiento, fecha, kilometraje de servicio, descripción opcional y costo opcional. El usuario debe poder consultar y corregir registros propios.
- Mantenimientos programados de forma manual y automática, por kilometraje, fecha o ambos, según los intervalos aplicables. El usuario podrá consultar pendientes y vencidos, registrar su realización y actualizar la programación.
- Alertas exclusivamente dentro de la aplicación en el MVP: próximos mantenimientos y vencimientos por fecha y/o kilometraje registrado.
- Interfaz responsive y accesible, con estados vacíos, errores comprensibles, formularios claros y confirmación de operaciones destructivas.

### Fuera del MVP
Talleres, empresas y flotas multiusuario, administración comercial, suscripciones, cobros, publicidad, WhatsApp, correo y push como canales de recordatorio, integraciones externas y aplicaciones móviles nativas. Podrán especificarse luego si la evidencia de uso lo justifica. No añadir infraestructura por una posibilidad futura.

### Reglas de dominio
- Los mantenimientos pertenecen a un vehículo; el vehículo pertenece al usuario autenticado. Las operaciones sobre registros hijos también comprueban la titularidad.
- Los intervalos del catálogo son sugerencias editables según vehículo (fabricante, modelo, condiciones); no son recomendaciones universales ni garantía de seguridad mecánica. No extrapolar intervalos de autos a motos u otros tipos.
- El kilometraje no puede ser negativo. Validar coherencia cronológica y kilometraje; definir en la especificación la política de correcciones, vehículos con odómetro reemplazado y registros históricos. Nunca corregir datos del usuario silenciosamente.
- La programación automática se deriva de datos reales y de intervalos definidos; evitar duplicados al recalcular o registrar un mantenimiento. No inventar fechas, kilómetros ni costos desconocidos.
- Una alerta por kilometraje solo puede basarse en un kilometraje actualizado: si el usuario no informa un valor reciente, no afirmar que conoce el odómetro real.
- Antes de desarrollar el motor de alertas, acordar umbrales de proximidad, criterio cuando coinciden fecha y kilometraje, tratamiento de intervalos nulos/cero, reprogramación, zona horaria y estados. No fijar esos valores a escondidas.
- Costos con tipo decimal, nunca float; definir moneda, presentación y reglas de importes en la especificación correspondiente. La fecha de mantenimiento debe representar la fecha elegida, sin desplazamientos inesperados de zona horaria.

## 3. Principios arquitectónicos obligatorios

### Monolito modular, evolutivo y sencillo
Conservar la solución ASP.NET Core MVC existente, agregar una capa de servicios de negocio y separar responsabilidades sin dividir prematuramente el proyecto en múltiples aplicaciones. No migrar a SPA, microservicios, Clean Architecture de múltiples proyectos, CQRS, ni agregar repositorios genéricos o un ORM alternativo sin una necesidad concreta y aprobación.

Flujo normal:

```text
Solicitud HTTP
    -> Controller (MVC, autorización, ModelState, resultado HTTP)
    -> Servicio (caso de uso, reglas de negocio, autorización sobre recursos)
    -> MyMotorDbContext / Entity Framework Core
    -> SQL Server

Respuesta -> ViewModel -> Vista Razor / HTML / CSS / JavaScript
```

- **Controllers/**: controladores delgados. Reciben peticiones, validan el contrato HTTP, obtienen la identidad desde Identity, llaman al servicio y devuelven vistas, redirecciones o errores apropiados. No concentran reglas de mantenimiento ni consultas complejas.
- **Servicios/**: nueva carpeta para los casos de uso y lógica de negocio. Separar por dominio (por ejemplo, `VehiculoService`, `MantenimientoService`); usar inyección de dependencias con alcance adecuado. Interfaces cuando faciliten contratos, sustitución o pruebas; no por ceremonia. No dependen de Razor, `IActionResult` ni de detalles HTTP.
- **Models/**: entidades y relaciones del dominio. Mantener invariantes coherentes con EF Core; no usar entidades persistentes como contrato de escritura público.
- **ViewModels/**: incorporar de forma incremental modelos específicos de formularios y presentación. Proteger contra overposting, no exponer campos internos y evitar transferir entidades completas si no son necesarias.
- **Data/**: `MyMotorDbContext`, configuración EF Core y sembrado. DbContext es la unidad de trabajo de persistencia; operaciones asíncronas cuando realizan I/O. Usar consultas proyectadas y filtros por propietario; evitar N+1 y cargas innecesarias.
- **Migrations/**: evolución versionada y revisada del esquema SQL Server. No borrar migraciones aplicadas ni datos existentes. Unificar estrategia de inicialización/migración sin mezclarlas indiscriminadamente con `EnsureCreated()`. Sembrado idempotente, incluso sin vehículos.
- **Views/** y **wwwroot/**: interfaz, recursos y comportamiento visual. No contienen reglas de dominio ni consultas a base de datos.

### Stack autorizado
| Área | Tecnología |
| --- | --- |
| Plataforma | .NET 9 / ASP.NET Core MVC (línea de base actual; revisar actualizaciones y soporte separadamente) |
| Lenguaje | C# |
| Persistencia | Entity Framework Core 9 y SQL Server |
| Identidad | ASP.NET Core Identity con el modelo Usuario |
| Interfaz | Razor (.cshtml), HTML semántico, Bootstrap 5 personalizado, CSS, JavaScript |
| Control de versiones | Git / GitHub |
| Entorno de desarrollo | Localhost; herramientas .NET CLI o IDE compatible |
| Pruebas | Pruebas unitarias e integración .NET; framework concreto a definir al crear el proyecto de pruebas |

No cambiar tecnologías, proveedores de producción o versiones principales sin justificar compatibilidad y acordar una tarea específica. Las diferencias temporales de entorno (p. ej., SQLite para una prueba aislada) no son cambios de arquitectura ni evidencian compatibilidad con SQL Server.

## 4. Diseño y experiencia de usuario

**Mobile-first es obligatorio.** Diseñar primero para pantallas pequeñas táctiles; después adaptar a tablet y escritorio. Cuidar legibilidad, jerarquía, navegación, zonas táctiles, contraste, foco visible, uso por teclado, etiquetas y validación accesible; evitar scroll horizontal accidental.

Razor es exclusivamente el motor de presentación del stack elegido. **No se aceptan las pantallas estándar del scaffolding de .NET como interfaz final.** Cada vista debe tener diseño personalizado, consistente y profesional, aprovechando Bootstrap 5 sin mostrar el aspecto predeterminado genérico. Usar layouts, vistas parciales y estilos/tokens reutilizables; eliminar elementos de plantilla y enlaces inertes. Mantener CSS y JavaScript organizados. Utilizar iconos o imágenes pertinentes y con derechos de uso.

Priorizar la experiencia: acceso rápido a mis vehículos, detalle útil, historial claro y alertas visibles. Probar en móvil y escritorio, con datos reales de prueba, estados vacíos, formularios inválidos y carga lenta. La identidad visual específica (logo, paleta, tipografía) será una decisión de diseño posterior; no adoptar una plantilla como marca sin aprobación.

## 5. Seguridad, privacidad e integridad

- Autenticar mediante ASP.NET Core Identity; exigir autorización para datos personales y mutaciones. Verificar propiedad en cada consulta y comando, no solo ocultar botones. Identificadores de URLs y formularios son entradas no confiables.
- Validar en servidor (ViewModels y reglas de dominio); validación cliente como ayuda. Proteger formularios POST contra CSRF. No mutar datos mediante GET. Usar encoding de Razor y consultas parametrizadas mediante EF.
- No exponer, versionar o registrar contraseñas, cadenas de conexión con credenciales, tokens ni datos personales. Usar configuración segura, secretos locales y variables de entorno en despliegue. HTTPS en producción.
- Revisar políticas de contraseña, sesiones, cierre de sesión y configuración de cookies antes de considerar el producto listo para producción. No mantener políticas débiles solo porque existen en la línea de base.
- La persistencia debe respetar claves foráneas, unicidad, consistencia transaccional y reglas de eliminación. Definir impactos y confirmación antes de eliminar historial o vehículos; conservar datos/productivos salvo autorización y plan de respaldo.
- Limitar los datos personales recopilados a lo necesario. Si surge una característica de privacidad, consentimiento o exportación, especificarla antes de introducirla.

## 6. Calidad y metodología

El desarrollo se realiza bajo **SDD (Spec-Driven Development)**: especificación de comportamiento y criterios de aceptación -> plan técnico -> tareas pequeñas -> implementación -> pruebas -> revisión/validación.

- Preferir cambios pequeños, legibles, verificables y coherentes con el código existente. No reescribir módulos funcionales fuera de alcance.
- Usar nombres descriptivos y consistentes; mantener español para la interfaz y el dominio conforme al repositorio, y respetar convenciones C#.
- Toda nueva regla relevante debe tener pruebas: caso normal, bordes, inválidos y aislamiento entre al menos dos usuarios. Probar persistencia y migraciones contra SQL Server cuando aplique; pruebas con otros proveedores no sustituyen esa verificación.
- Una modificación no está terminada solo porque compila: confirmar criterios de aceptación, errores, riesgos, accesibilidad y no regresión.
- Reportar pruebas ejecutadas, resultados, advertencias existentes y limitaciones de validación; nunca afirmar pruebas no realizadas.

## 7. Línea de base y prioridades

Estado observado en `main`, commit `d1dc6f24d536f7039761b1a76b79dbe66cb6d181`:
- MVC con Identity, SQL Server, EF Core; modelos Usuario, Vehiculo, TipoMantenimiento, MantenimientoRealizado y MantenimientoProgramado.
- Existe registro/login, alta, listado por usuario y detalle del vehículo en código. No equivale a una validación funcional exhaustiva.
- Edición, baja, cierre de sesión y navegación tienen implementaciones incompletas o enlaces de marcador; las vistas de detalle presentan secciones de mantenimiento sin flujos completos de alta/edición.
- No existe todavía `Servicios/` ni proyecto de pruebas en esa línea de base. Se identifican oportunidades de corregir el sembrado dependiente de Vehiculos, revisar autorización y políticas de Identity, completar funciones e incorporar tipos de vehículo y alertas.
- No asumir que una entidad o una tabla significa que su funcionalidad está terminada.

Orden propuesto (cada etapa requiere su propia spec):
1. Base técnica: nomenclatura/renombrado, servicios incrementales, seguridad, pruebas y base de datos.
2. Completar gestión de cuenta y vehículos con UI personalizada responsive.
3. Historial de mantenimientos realizados.
4. Programación manual y automática.
5. Alertas internas, pruebas integrales y preparación de entrega del MVP.

El orden es una propuesta de trabajo, ajustable por el propietario de producto sin ampliar el alcance silenciosamente.

## 8. Gobierno y cambios

Antonio es el propietario del producto y valida alcance, experiencia, decisiones arquitectónicas y cambios de impacto. `AGENTS.md` operacionaliza esta constitución. Las especificaciones de funcionalidades detallan comportamientos sin contradecirla. Ante ambigüedad material o contradicción, detener la decisión afectada, explicar alternativas e impacto y solicitar aclaración; no improvisar. Documentar enmiendas, fecha, motivo e impacto, bajo revisión del propietario. No cambiar una regla constitucional como efecto colateral de una feature.
