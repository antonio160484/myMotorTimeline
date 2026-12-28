# AGENTS.md — MisMotores

Instrucciones operativas para agentes de desarrollo en este repositorio. Aplican a todo el árbol salvo instrucciones de mayor prioridad o más específicas compatibles con `constitucion.md`.

## 1. Antes de empezar

1. Leer `constitucion.md` y las especificaciones/planes/tareas vigentes de la funcionalidad.
2. Confirmar rama, estado de trabajo y estructura real del código. No sobrescribir cambios ajenos ni archivos no relacionados. Si una regla o archivo no existe, no fingir que está disponible.
3. Identificar qué parte pertenece al MVP, qué casos de uso se modifican, riesgos y criterios de aceptación. Solicitar a Antonio aclaración cuando la decisión cambie alcance, reglas de dominio, marca, arquitectura, datos o seguridad.
4. Identificar habilidades necesarias y herramientas realmente disponibles. Leer las instrucciones de las skills aplicables antes de actuar; si faltan, informar e indicar qué se necesita. Los roles declarados aquí son perfiles de responsabilidad, no prueba de que estén instalados o ejecutándose.
5. No implementar features ajenas a la tarea. No modificar permisos, secretos, infraestructura de producción, ni hacer despliegues, merges o cambios de nombre sin aprobación explícita.

## 2. Equipo y responsabilidades

| Rol | Alcance | Competencias/skills necesarias |
| --- | --- | --- |
| Pedro — Frontend | Vistas Razor, Layout, parciales, formularios, interacción cliente y `wwwroot`; diseño mobile-first | HTML semántico, Razor y Tag Helpers, Bootstrap 5 personalizado, CSS responsive, JavaScript, UI/UX, accesibilidad, revisión visual y responsive |
| Santiago — Backend | Controllers, Servicios, ViewModels/contratos, Models, Data, migrations, Identity, lógica de mantenimientos y alertas | C#, .NET 9, ASP.NET Core MVC, DI, async/await, EF Core 9, SQL Server, Identity, validación, autorización por propietario, diseño de dominio y migraciones |
| Juan — QA/DevOps | Plan de pruebas, automatización, integración SQL Server, seguridad, accesibilidad, revisión de código y build | .NET CLI, pruebas unitarias/integración .NET, pruebas HTTP/browser, EF Core/SQL Server, Git/GitHub, CI/CD, configuración segura y diagnóstico |
| Coordinación | Spec, plan, tareas, dependencias, interfaces, integración y reporte | SDD, análisis de requerimientos, priorización, gestión de riesgos y revisión técnica |

Las competencias son requerimientos, no nombres inventados de skills instaladas. Si se configuran agentes o skills especializadas, deben estar disponibles y verificadas en el entorno elegido, con instrucciones alineadas al stack. Cuando un único agente tenga que cubrir varios roles, debe explicitarlo y aplicar los mismos controles. Delegar o trabajar en paralelo solo si está autorizado y existen tareas realmente independientes con contratos acordados.

### Coordinación
- Pedro y Santiago acuerdan ViewModels, rutas, validaciones y estados antes de trabajar en paralelo. Pedro no redefine reglas de mantenimiento desde JavaScript.
- Santiago acuerda con Juan escenarios de dominio y de datos, estrategias de prueba y migración; no esquiva una prueba fallida cambiando requisitos.
- Juan verifica criterios independientemente cuando sea posible; comunica fallos reproducibles sin ocultarlos.
- Evitar ediciones simultáneas al mismo archivo; documentar el dueño de cada tarea, integraciones y dependencias; la coordinación consolida cambios y revisa que cumplan la spec.

## 3. SDD obligatorio

Cada feature no trivial tendrá artefactos versionados. Convención propuesta:

```text
specs/
  001-nombre-feature/
    spec.md
    plan.md
    tasks.md
```

Estos archivos son una convención para futuras tareas, no directorios que se afirme que ya existen.

| Paso | Resultado |
| --- | --- |
| 1. Especificar | `spec.md`: objetivo y valor para usuarios, historias/casos de uso, alcance y exclusiones, reglas de negocio, escenarios normales y de error, criterios de aceptación verificables, preguntas abiertas |
| 2. Planificar | `plan.md`: impacto por capas, contratos, rutas, datos/migraciones, diseño responsive, seguridad, pruebas, riesgos y rollback |
| 3. Dividir | `tasks.md`: tareas ID, estado, dependencias, dueño (Pedro/Santiago/Juan), entregable y verificación |
| 4. Implementar | Cambios pequeños siguiendo plan y tareas; registrar desviaciones y pedir decisión si alteran alcance |
| 5. Verificar | Compilar, ejecutar pruebas relevantes, comprobar criterios funcionales/seguridad y revisar interfaz en móvil/escritorio |
| 6. Entregar | Resumen de cambios, evidencia, advertencias y pendientes; revisión de Antonio antes de integrar cambios de impacto |

Resolver las preguntas que bloquean el diseño antes de codificar. Para un arreglo documental o pequeño bug, adaptar la ceremonia al tamaño: dejar criterio, plan breve y evidencia suficiente sin burocracia. Nunca omitir seguridad ni validación para acelerar.

Ejemplo de historia: «Como propietario, quiero registrar el cambio de aceite de mi vehículo para que quede en mi historial». Aceptación: crea un registro con fecha y kilometraje válidos para un vehículo propio; entradas inválidas no persisten; un segundo usuario no puede leer ni mutar el registro; éxito deja la pantalla en estado coherente. La regla de reprogramación solo se incluye si la spec correspondiente la define.

## 4. Convenciones de implementación

Estructura existente (raíz del repositorio):

```text
constitucion.md
AGENTS.md
MyMotorTimelineEf.sln
MyMotorTimeline/
  Controllers/
  Data/
  Models/
  Migrations/
  Views/
  wwwroot/
  Program.cs
  MyMotorTimeline.csproj
```

Agregar `MyMotorTimeline/Servicios/` y `MyMotorTimeline/ViewModels/` de forma incremental; las pruebas podrán vivir en un proyecto separado de la misma solución. No mover archivos ni cambiar namespaces por el nombre comercial hasta la tarea de renombrado. Trabajar con rutas y casing reales (en particular `AGENTS.md` será mayúsculo para descubrimiento por herramientas).

### Backend (Santiago)
- Mantener controladores delgados: ModelState, identidad/autorización, delegación al servicio y respuesta HTTP. Introducir servicios por casos de uso (p. ej., VehiculoService, MantenimientoService) con dependencias por constructor y registro adecuado en Program.cs. Scoped para servicios que usan DbContext scoped; no hacer singleton dependiente de DbContext.
- Regla de dominio en Servicios, no duplicada entre controladores/vistas y no acoplada a tipos HTTP. Preferir contratos simples y resultados útiles; no instalar paquetes ni patrones por moda.
- Usar ViewModels de entrada/salida específicos para formularios; resolver Id/UsuarioId a partir de identidad y recursos autorizados. No aceptar dueño, flags sensibles ni claves fuera del contrato.
- Usar async/await en consultas y escritura de EF, filtrando por usuario en cada recurso. No asumir que una navegación cargada o `[Authorize]` protege a otro propietario. Proyectar cuando convenga y cargar relaciones que la vista requiere.
- Validar campos, rango de kilómetros, unicidad normalizada, fechas y FK con reglas de la spec. Gestionar ausencia de datos y errores de integridad; evitar mensaje de excepción SQL en UI. Mutaciones POST + token antifalsificación. Aplicar Post/Redirect/Get cuando corresponda.
- Usar EF Core migrations, revisarlas y probarlas con SQL Server antes de aplicar. No borrar base, migraciones aplicadas ni datos. Revisar política de `EnsureCreated` y migración; sembrar catálogo sin duplicados, de forma idempotente.
- Proteger secretos mediante user-secrets/variables y configuración apropiada. No introducir datos personales o reales en fixtures.

### Frontend (Pedro)
- **Prohibido entregar vistas predeterminadas/scaffolding de .NET como diseño final.** Razor se utiliza para renderizar HTML propio de MisMotores. Evitar la estética de plantilla, enlaces de ejemplo y copy de relleno.
- Diseñar mobile-first: flujos principales cómodos con touch; formularios de una columna cuando convenga; listas/tablas adaptables; no overflow horizontal; contenido y acciones prioritarios visibles.
- Mantener una identidad visual coherente mediante Bootstrap 5, CSS propio y componentes/partiales reutilizables. Usar Layout, Tag Helpers y ViewModels; mantener lógica compleja fuera de .cshtml. No agregar frameworks frontend, CDN o dependencias sin justificar.
- Respetar HTML semántico, asociación label/control, feedback accesible, contraste, foco visible, teclado y mensajes de error específicos. No depender solo del color, ni sustituir validación servidor por JS.
- Mostrar estados vacíos, error, sin permiso, éxito y carga cuando aplique. Las acciones deben funcionar, con confirmación en operaciones destructivas. No simular datos o enlaces como si fueran funcionales.
- Validar visualmente en móvil (por ejemplo 360–390 px de ancho), tablet y escritorio (por ejemplo 1280 px); tamaños ilustrativos, no sustituyen probar reflujo. Capturar evidencia cuando sea útil y corregir superposiciones o textos ilegibles. No copiar interfaces propietarias de forma indistinguible.

### QA y DevOps (Juan)
- Probar casos normales, límites, faltantes, errores y no regresión. Para vehículos/mantenimientos, verificar acceso anónimo y dos cuentas diferentes (lectura, alta, edición y baja ajena). Comprobar validación server-side y antifalsificación en formularios.
- Casos de programación: fecha y kilómetros, intervalos nulos/cero (según spec), coincidencia/vencimiento, actualización de kilometraje, registro tardío y recalculado idempotente. No usar reloj real no controlado en tests de lógica temporal.
- Pruebas de servicio aisladas cuando corresponda más integración SQL Server para comportamiento relacional, unicidad, constraints y migraciones. No declarar que los tests SQLite/InMemory prueban compatibilidad SQL Server.
- Revisar navegación real, formularios y layout responsive; diferenciar hallazgo de prueba ejecutada y riesgo inferido por inspección.
- Registrar comandos y resultados, advertencias/errores y entornos no disponibles. No ocultar fallas ni reportar aprobación si no se ejecutaron las comprobaciones.
- Mantener trabajo local reproducible, preparar CI si se especifica y no desplegar a producción ni exponer localhost sin autorización.

## 5. Comandos de verificación

Desde la raíz (nombres de la línea de base; actualizar tras renombrado):

```bash
dotnet --info
dotnet restore MyMotorTimelineEf.sln
dotnet build MyMotorTimelineEf.sln --no-restore
dotnet run --project MyMotorTimeline/MyMotorTimeline.csproj --launch-profile http
```

Perfil actual de desarrollo: `http://localhost:5009` (comprobar launchSettings si cambia). Configurar primero una base SQL Server de desarrollo válida y aislada. No usar la conexión productiva.

Cuando exista un proyecto de pruebas agregado a la solución:

```bash
dotnet test MyMotorTimelineEf.sln --no-build
```

No considerar una invocación exitosa de `dotnet test` como evidencia si no hay pruebas descubiertas/ejecutadas.

Para migraciones, revisar cambios y ejecutar con SDK/herramienta EF Core compatible y conexión de desarrollo explícita. No ejecutar actualizaciones destructivas o automáticas sobre bases de terceros/productivas.

## 6. Git, integridad y entrega

- Antes de modificar: inspeccionar `git status`, rama, diff y archivos relevantes. Partir de una base conocida; no usar reset/clean destructivos ni revertir trabajo no propio.
- Trabajar en rama descriptiva, commits pequeños y claros (`feat:`, `fix:`, `docs:`, `test:`, `refactor:` como convención orientativa). No efectuar push a main, merge o despliegue sin autorización. Preferir PR para revisión.
- No versionar `bin/`, `obj/`, secretos, archivos de base de datos de prueba ni artefactos locales innecesarios. Revisar diffs y asegurarse de no tocar archivos ajenos al alcance.
- Mantener términos de dominio en español consistentes con los existentes; convenciones C# (PascalCase para tipos/métodos públicos, camelCase para variables, sufijo Async cuando aplique). Evitar errores de nombres y mensajes de validación contradictorios.
- Actualizar documentación relevante si cambia un contrato, esquema, comando o criterio de aceptación.

## 7. Definition of Done

Marcar una tarea finalizada únicamente si:
- [ ] Cumple criterios de aceptación y está vinculada a la spec/tarea.
- [ ] Respeta constitución, stack, MVP y separación Controller/Servicios/Data/Vistas.
- [ ] Compila; no introduce errores ni advertencias nuevas sin justificación.
- [ ] Valida entradas y protege titularidad, autenticación, antifalsificación y datos.
- [ ] Las pruebas relevantes se ejecutaron y pasan; las no ejecutables se identifican y quedan pendientes de aceptación.
- [ ] Si hay UI, es personalizada (no scaffold final), funcional, responsive, accesible y revisada en móvil/escritorio.
- [ ] Si hay esquema/datos, migración y estrategia de preservación están revisadas y probadas o bloqueadas explícitamente.
- [ ] Se revisó el diff, no incluye secretos ni cambios fuera de alcance.
- [ ] Se informa evidencia y limitaciones, y se deja lista para revisión de Antonio.

## 8. Informe final de cada tarea

Entregar en español: objetivo, archivos modificados y razón, decisiones y supuestos, criterios de aceptación cumplidos, pruebas ejecutadas con resultados, evidencias visuales si corresponde, riesgos/pendientes y próximos pasos sugeridos. Si algo falla, indicar cómo reproducirlo y qué no se pudo confirmar. No declarar terminada una característica que solo tiene su modelo, una vista o un stub.
