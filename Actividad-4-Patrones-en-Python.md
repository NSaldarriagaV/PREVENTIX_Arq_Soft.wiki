# Actividad 4 – Aplicación de Patrones de Diseño en Django

## Objetivo
Aplicar patrones de diseño de Python a una funcionalidad existente del proyecto **PREVENTIX**, documentando el proceso de decisión, los cambios realizados en la arquitectura y las mejoras obtenidas tras su implementación.

---

## Funcionalidad Seleccionada
La funcionalidad escogida fue la **creación de citas médicas**.

Antes de la refactorización, la lógica para organizar las especialidades médicas según su frecuencia de uso estaba **embebida directamente dentro de la vista** encargada de crear las citas.  
Esto generaba:
- Acoplamiento entre la capa de presentación y la lógica de negocio.  
- Dificultad para reutilizar la lógica en otros contextos.  
- Complejidad al incorporar nuevas formas de ordenamiento o recomendación.

---

## Contexto Antes del Cambio
Originalmente, la lógica para ordenar las especialidades (priorizando las más frecuentes para el usuario autenticado) estaba implementada **directamente dentro de la vista `create_appointment`**, en el archivo `views.py`.  
Esto provocaba:
- Código más difícil de mantener y extender.  
- Alta dependencia entre la vista y la lógica de negocio.  
- Dificultad para agregar nuevos comportamientos de ordenamiento sin modificar directamente la vista.

---

## Patrón de Diseño Seleccionado

### 1. Strategy Pattern
Permite definir diferentes **estrategias de ordenamiento** de especialidades (por frecuencia, alfabéticamente, por prioridad médica, etc.) sin alterar la vista.  
- Se definió una interfaz `ISpecialtyOrderStrategy` que establece el contrato de ordenamiento.  
- Se implementó una estrategia por defecto `DefaultSpecialtyOrderStrategy`, que ordena primero por frecuencia de uso del usuario y luego por el orden original del catálogo.

### 2. Factory Pattern
La lógica de selección de estrategia se centralizó en un **Factory (`build_specialty_strategy`)**, que permite:
- Devolver la estrategia correspondiente (por ahora, siempre la por defecto).  
- Facilitar que en el futuro se puedan seleccionar estrategias dinámicamente (por configuración, tipo de usuario, etc.) sin modificar el resto del código.

---

## Proceso de Decisión

Durante el análisis identificamos dos necesidades clave:

1. **Separar la lógica de ordenamiento/recomendación** de especialidades de la vista, para mejorar la mantenibilidad y permitir cambios futuros sin afectar la interfaz.  
2. **Seleccionar dinámicamente la estrategia adecuada** según el contexto o tipo de usuario, sin acoplar esa decisión a la vista.

Con base en estas necesidades, se decidió aplicar una **combinación de los patrones Strategy y Factory**:

- **Strategy**: para encapsular diferentes formas de ordenar o recomendar especialidades (por ejemplo, por frecuencia, alfabéticamente, mediante modelos de machine learning, etc.) en componentes intercambiables.  
- **Factory**: para centralizar la creación de las estrategias y permitir seleccionar la adecuada sin que la vista conozca los detalles de implementación.

---

## Cambios Realizados

### Modificaciones en la Lógica de Negocio y Presentación

#### Vista `create_appointment`
- Se eliminó la lógica inline de ordenamiento de especialidades.
- Se delegó la responsabilidad a un helper que selecciona y aplica la estrategia adecuada, utilizando el patrón Factory.  
- La vista quedó enfocada únicamente en el manejo de formularios y respuestas HTTP, logrando una **separación clara de responsabilidades**.

#### Modelo `Appointment`
- Se unificaron las dos funciones `clean()` existentes, consolidando todas las validaciones en un único método para evitar sobreescrituras y mejorar la mantenibilidad.

#### Lógica de Ordenamiento
- Se creó una **interfaz base de estrategia** que define cómo deben implementarse las distintas variantes de ordenamiento.  
- Se implementó una **estrategia por defecto basada en la frecuencia** de uso de las especialidades por usuario, extrayendo esta lógica de la vista y llevándola a un componente independiente.  
- Se desarrolló una **fábrica de estrategias** que devuelve la estrategia adecuada sin que la vista conozca los detalles de implementación.

---

## Beneficios Obtenidos

| Antes de aplicar patrones                                   | Después de aplicar Strategy + Factory                              |
|------------------------------------------------------------|--------------------------------------------------------------------|
| Lógica de negocio embebida directamente en la vista         | Lógica modular separada en estrategias independientes              |
| Dificultad para agregar nuevas formas de ordenar           | Se pueden añadir nuevas estrategias sin modificar la vista         |
| Código acoplado y poco reutilizable                         | Bajo acoplamiento y alta capacidad de extensión                     |
| Escasa testabilidad                                        | Estrategias aisladas permiten pruebas unitarias sin depender de la UI |

---

## Conclusión
La aplicación combinada de los patrones **Strategy** y **Factory** permitió transformar una lógica rígida y acoplada en una arquitectura **flexible, extensible y fácil de mantener**.  
Ahora, la funcionalidad de creación de citas puede incorporar fácilmente **nuevas formas de recomendación u ordenamiento** sin modificar la lógica de las vistas, mejorando significativamente la **mantenibilidad del sistema** y la **claridad del código**.


