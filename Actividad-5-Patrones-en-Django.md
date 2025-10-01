# Actividad 5 – Aplicación de Patrones de Diseño en Django

## Objetivo
Aplicar un patrón de diseño propio de Django al proyecto **PREVENTIX**, documentando el proceso de decisión, los cambios realizados en la arquitectura y las mejoras obtenidas tras su implementación.

---

## Funcionalidad seleccionada
La funcionalidad escogida fue la **gestión de citas médicas**.  
Antes de la refactorización, la validación de reglas críticas (como evitar fechas pasadas o solapamiento de citas) se encontraba dispersa en formularios y vistas, lo cual generaba duplicación de lógica, inconsistencias y mayor complejidad al mantener el sistema.

---

## Proceso de decisión
Durante el análisis se identificaron dos necesidades clave:

1. **Centralizar las reglas de negocio y validación en un solo lugar** (el modelo), para garantizar consistencia en cualquier punto de acceso (formulario, admin, API, script).  
2. **Simplificar las vistas**, dejando únicamente la orquestación de flujo, redirecciones y renderizado.

Con base en estas necesidades, se decidió aplicar el patrón **Fat Models, Thin Views**, recomendado en Django:

- **Fat Models:** el modelo `Appointment` encapsula toda la lógica crítica (validaciones, reglas de negocio, restricciones e índices).  
- **Thin Views:** las vistas quedan enfocadas en coordinar la interacción entre modelos, formularios y plantillas, sin duplicar reglas.  

---

## Cambios realizados
- En el **modelo Appointment** se implementaron:
  - `is_overlapping()` para detectar citas en conflicto.  
  - `clean()` para validar:
    - Campos obligatorios (`date`, `time`, `doctor_name`, `address`).  
    - Fechas pasadas.  
    - Solapamientos usando `is_overlapping()`.  
  - `save()` sobreescrito para llamar a `full_clean()` y garantizar validaciones en todo guardado.  
  - `UniqueConstraint` y `Index` en `Meta` para reforzar integridad en la base de datos y mejorar consultas.  

- Se creó un **QuerySet especializado** con métodos como `.upcoming()` y `.past()` para simplificar la lógica en las vistas.  

- Las **vistas** fueron refactorizadas:
  - `create_appointment` y `edit_appointment` delegan validaciones al modelo y capturan `ValidationError` para mostrar mensajes en el formulario.  
  - `appointment_list` ahora usa los métodos del QuerySet para obtener citas pasadas y próximas.  
  - `calendar_view` usa una constante de colores `SPECIALTY_COLORS` definida en un solo lugar para mantener consistencia.  

- Los **formularios** quedaron enfocados en presentación (labels, widgets, input formats), mientras que las reglas de negocio viven en el modelo.  

---

## Beneficios obtenidos

| Antes de aplicar Fat Models, Thin Views | Después de aplicar Fat Models, Thin Views |
|------------------------------------------|-------------------------------------------|
| Validaciones dispersas en formularios/vistas | Validaciones centralizadas en el modelo |
| Riesgo de inconsistencias al guardar por admin o API | Reglas aplicadas siempre vía `full_clean()` |
| Consultas repetitivas en varias vistas   | QuerySet/Manager especializado encapsula consultas |
| Formularios cargados de lógica de negocio | Formularios enfocados solo en presentación |
| Vistas extensas y difíciles de mantener  | Vistas mínimas y más testeables |

---

## Conclusión
La aplicación del patrón **Fat Models, Thin Views** permitió consolidar la lógica de negocio en el modelo, reduciendo duplicación, garantizando consistencia y aumentando la seguridad de datos mediante restricciones en la base de datos.  
Con esto, las vistas quedaron simplificadas y el sistema se volvió más claro, mantenible y testeable.  

Ahora, cualquier nuevo punto de acceso a las citas (ej. una API REST o script de administración) hereda automáticamente las mismas reglas, fortaleciendo la integridad de la aplicación **PREVENTIX**.
