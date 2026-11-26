# Informe final de auditoría y plan de acción

**Asignatura:** Auditoría de Sistemas (ET0114)  
**Docente:** Juan Duque  
**Integrante:** Carlos Andrés Alomía Palacios  
**Organización analizada:** Rockstar Games  
**Riesgo priorizado:** Riesgo 2 — Filtración de material de desarrollo

> **IMPORTANTE: EJERCICIO ACADÉMICO SIMULADO.** No se tuvo acceso a los sistemas, políticas, cuentas ni registros internos de Rockstar Games. Los usuarios, permisos, documentos y resultados de la prueba incluidos en este informe son ficticios y se utilizan únicamente para demostrar cómo se documentaría una prueba de auditoría. No representan hallazgos reales de Rockstar Games.

## 1. Identificación y resumen ejecutivo

Este informe da continuidad a la matriz de riesgos y al plan de auditoría desarrollados en los talleres anteriores. Se mantiene el caso de Rockstar Games y el riesgo 2, relacionado con la posible filtración de código, diseños, videos de prueba y versiones preliminares de videojuegos.

En la matriz, el riesgo obtuvo una valoración académica de **20/25 (crítico)**. El plan de auditoría propuso revisar si los accesos a repositorios y espacios de almacenamiento confidenciales están definidos, asignados según las funciones de los usuarios y supervisados mediante registros de actividad.

Como no fue posible acceder a evidencia interna de la empresa, se presenta una prueba simulada de correspondencia entre función y permisos. La prueba ficticia incluye una excepción ilustrativa y un plan de acción propuesto. No permite concluir que los controles reales de Rockstar sean deficientes ni calcular un porcentaje de incumplimiento de la empresa.

Documentos de continuidad:
- [Matriz de riesgos del Taller 2](Taller-2-Matriz-de-Riesgos.md)
- [Plan de auditoría del riesgo 2](Plan-de-Auditoria-Riesgo-2.md)

## 2. Objetivo, alcance y criterio

### Objetivo

Demostrar cómo se comprobaría si los permisos de acceso a información confidencial de desarrollo están asignados de acuerdo con la función y necesidad de cada usuario.

### Alcance de la prueba

- **Control:** asignación y restricción de permisos en repositorios de desarrollo.
- **Elemento revisado:** correspondencia entre función del usuario, permiso esperado y permiso observado.
- **Periodo del plan original:** 1 de mayo al 31 de octubre de 2026.
- **Prueba de este informe:** ejemplo simulado sin datos reales ni periodo operativo comprobado.
- **Exclusiones:** no se revisó código real, infraestructura, cuentas reales, registros internos ni controles de Rockstar.

### Criterio

Para esta demostración se utiliza el principio de que cada cuenta debe tener permisos autorizados y necesarios para su función o proyecto. Este criterio se relaciona con ISO/IEC 27001:2022, controles del Anexo A 5.15 (control de acceso), 5.18 (derechos de acceso) y 8.3 (restricción de acceso a la información).

La política interna de Rockstar no fue proporcionada. Por tanto, la regla específica usada en la tabla es un **criterio de auditoría propuesto para el ejercicio**, no una política oficial de la empresa.

## 3. Metodología y documentación de la prueba

### Prueba simulada T-01: revisión de permisos por función

- **Responsable del control:** responsable ficticio de administración de repositorios.
- **Criterio/fuente:** regla académica propuesta de acceso autorizado y mínimo privilegio; referencia relacionada ISO/IEC 27001:2022, Anexo A 5.15, 5.18 y 8.3.
- **Población:** cinco cuentas ficticias creadas para la demostración.
- **Periodo de población:** no aplica; no corresponde a cuentas ni movimientos reales de Rockstar.
- **Muestra:** cinco cuentas ficticias, seleccionadas intencionalmente para representar distintos roles. No es una muestra estadística.
- **Pasos:** identificar la función de cada cuenta; definir el acceso esperado para la función; comparar el acceso esperado con el permiso ficticio observado; registrar cualquier diferencia.
- **Condición de excepción:** permiso ficticio que excede el acceso necesario para la función indicada, sin una justificación o aprobación presentada en el escenario.
- **Limitación:** no se verificaron solicitudes, aprobaciones, configuraciones reales, logs ni políticas de la empresa.

### Resultados simulados

| Cuenta ficticia | Función representada | Permiso esperado (escenario) | Permiso observado (escenario) | Resultado |
|---|---|---|---|---|
| Usuario A | Desarrollador | Acceso al proyecto asignado | Acceso al proyecto asignado | Coincide |
| Usuario B | Diseñador | Acceso a recursos de diseño | Acceso a recursos de diseño | Coincide |
| Usuario C | Desarrollador | Acceso al proyecto asignado | Acceso a varios proyectos | **Excepción simulada** |
| Usuario D | Administrador de repositorios | Acceso administrativo autorizado | Acceso administrativo | Coincide |
| Usuario E | Tester | Acceso a builds de prueba | Acceso a builds de prueba | Coincide |

**Resultado de la prueba simulada:** se identificó una diferencia en la cuenta ficticia Usuario C: el permiso observado en el escenario es más amplio que el permiso esperado para su función. La causa no puede determinarse con esta prueba y se registra como pendiente de validación.

El resultado significa únicamente que **1 de las 5 cuentas ficticias del ejemplo** presenta una excepción. No representa un porcentaje de cuentas de Rockstar Games ni permite extrapolar a su población real.

### Evidencia ilustrativa

La evidencia que se habría anexado en una auditoría real sería:
1. Listado de cuentas y roles autorizado por el responsable.
2. Matriz oficial de permisos por función y proyecto.
3. Solicitud y aprobación del acceso de cada cuenta seleccionada.
4. Captura o exportación de la configuración de permisos en el repositorio.
5. Registro de revisión y seguimiento de la excepción.

En este documento no se adjuntan esas evidencias reales. La tabla de resultados es la única evidencia demostrativa y está marcada como simulada.

## 4. Hallazgo simulado

### H-01. Permiso más amplio que el esperado para una cuenta ficticia

- **Criterio:** para el ejercicio, los permisos deben estar autorizados y limitarse a la función y necesidad del usuario. Referencia relacionada: ISO/IEC 27001:2022, Anexo A 5.15, 5.18 y 8.3.
- **Condición:** en el escenario ficticio, Usuario C, representado como desarrollador, tiene acceso a varios proyectos, aunque el permiso esperado se limita al proyecto asignado.
- **Causa:** no determinada. La prueba simulada no incluye información suficiente para establecer por qué se habría asignado ese permiso.
- **Efecto o riesgo:** si una cuenta real tuviera permisos innecesarios, podría acceder a información de desarrollo que no requiere para su trabajo. Esto aumentaría la exposición ante un uso indebido o una cuenta comprometida.
- **Recomendación:** revisar el permiso con el responsable del proyecto; confirmar si existe una necesidad autorizada; retirar el acceso excedente si no está justificado; documentar la aprobación y realizar una nueva comprobación.
- **Estado:** hallazgo únicamente ilustrativo; no confirmado en Rockstar Games.

No se identifican otros hallazgos porque el ejemplo solo muestra una prueba y no contiene evidencia real de otros controles.

## 5. Conclusión y limitaciones

La prueba simulada demuestra cómo documentar la comparación entre función y permisos, registrar una excepción y relacionarla con un criterio de auditoría. En el escenario ficticio, una de cinco cuentas presenta un permiso más amplio que el esperado.

**No es posible concluir si Rockstar Games cumple o incumple sus controles de acceso**, porque no se revisaron cuentas, configuraciones, políticas ni registros reales. Tampoco se puede afirmar que el hallazgo H-01 exista en la empresa. Para emitir una conclusión real sería necesario obtener evidencia autorizada, validar la función de cada usuario, revisar las aprobaciones y comprobar la configuración directamente.

El riesgo 2 continúa siendo prioritario dentro del ejercicio por su valoración en la matriz y por el antecedente público de acceso no autorizado a material de desarrollo en 2022. Esta priorización no equivale a una conclusión sobre la eficacia actual de los controles de Rockstar.

## 6. Plan de acción propuesto

El siguiente plan responde al hallazgo **simulado H-01**. Las acciones, responsables y fechas son propuestas académicas y no compromisos asumidos por Rockstar.

| Hallazgo / acción | Responsable propuesto | Prioridad | Plazo propuesto | Evidencia de cierre |
|---|---|---|---|---|
| H-01. Revisar si el acceso amplio de la cuenta representada como Usuario C está justificado por su función y proyecto. | Responsable de administración de repositorios y líder del proyecto | Alta | Dentro de 5 días hábiles desde la validación | Revisión documentada y aprobación del responsable |
| H-01. Retirar permisos excedentes si no existe una necesidad aprobada. | Administrador de repositorios | Alta | Dentro de 10 días hábiles desde la validación | Exportación o captura de permisos actualizados y registro del cambio |
| H-01. Actualizar la matriz de roles y permisos para reflejar las necesidades autorizadas. | Responsable de gestión de accesos | Alta | Dentro de 15 días hábiles | Matriz revisada y aprobada |
| H-01. Repetir la prueba para confirmar que el acceso corresponde al permiso autorizado. | Auditor / responsable independiente de revisión | Alta | Dentro de 20 días hábiles | Hoja de retest con criterio, evidencia y resultado |
| Prevención. Establecer una revisión periódica de permisos por proyecto y función. | Responsable de seguridad de la información y líderes de proyecto | Media | Dentro de 30 días hábiles | Procedimiento de revisión, responsables y evidencia de primera revisión |

### Seguimiento y cierre

El hallazgo se consideraría cerrado únicamente cuando:
- el responsable confirme la necesidad del permiso;
- cualquier acceso no justificado haya sido retirado;
- la matriz de roles y permisos esté actualizada;
- una nueva prueba confirme que el permiso observado coincide con el autorizado.

Si la evidencia no se entrega o la causa no se identifica, el hallazgo debe permanecer abierto o pendiente, indicando la limitación.

## 7. Anexos y referencias

- [Taller 2 — Matriz de riesgos](Taller-2-Matriz-de-Riesgos.md)
- [Plan de auditoría — Riesgo 2](Plan-de-Auditoria-Riesgo-2.md)
- [ISO — ISO/IEC 27001:2022](https://www.iso.org/standard/27001)
- [SEC — Presentación de Take-Two Interactive con información sobre el incidente de septiembre de 2022](https://www.sec.gov/Archives/edgar/data/946581/000162828025026694/ttwo-20250331.htm)

---

**Declaración de integridad académica:** los usuarios, permisos y resultados de T-01 y H-01 son ficticios. No se usaron datos internos de Rockstar Games ni se afirma que la prueba haya sido ejecutada en sus sistemas.
