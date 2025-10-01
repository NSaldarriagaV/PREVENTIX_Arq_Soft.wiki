# Actividad 4 – Aplicación de Patrones de Diseño en Python

## Objetivo
Aplicar patrones de diseño de Python a una funcionalidad existente del proyecto **PREVENTIX**, documentando el proceso de decisión, los cambios realizados en la arquitectura y las mejoras obtenidas tras su implementación.

---

## Funcionalidad seleccionada
La funcionalidad escogida fue la **creación de citas médicas**.  
Antes de la refactorización, la lógica para organizar las especialidades médicas según su frecuencia de uso estaba embebida directamente dentro de la vista encargada de crear las citas. Esto generaba acoplamiento entre la capa de presentación y la lógica de negocio, dificultaba su reutilización en otros contextos y hacía más compleja la incorporación de nuevas formas de ordenamiento o recomendación.

---

## Proceso de decisión
Durante el análisis identificamos dos necesidades clave:

1. **Separar la lógica de ordenamiento/recomendación de especialidades** de la vista, para mejorar la mantenibilidad y permitir cambios futuros sin afectar la interfaz.
2. **Poder seleccionar dinámicamente la estrategia adecuada** según el contexto o tipo de usuario, sin acoplar esa decisión a la vista.

Con base en estas necesidades, se decidió aplicar una **combinación de los patrones Strategy y Factory**:

- **Strategy**: para encapsular diferentes formas de ordenar o recomendar especialidades (por ejemplo, por frecuencia, alfabéticamente, mediante modelos de machine learning, etc.) en componentes intercambiables.  
- **Factory**: para centralizar la creación de las estrategias y permitir seleccionar la adecuada sin que la vista conozca los detalles de implementación.

---

## Cambios realizados
- Se creó una **interfaz base de estrategia**, que define la forma en que deben implementarse las distintas variantes de ordenamiento de especialidades.  
- Se implementó una **estrategia basada en la frecuencia de uso** de las especialidades por parte de cada usuario, extrayendo esta lógica de la vista y llevándola a un componente independiente.  
- Se desarrolló una **fábrica de estrategias** que se encarga de retornar la estrategia apropiada de acuerdo con el tipo solicitado.  
- La vista de creación de citas fue **refactorizada para delegar la responsabilidad de ordenamiento** a la estrategia obtenida desde la fábrica, eliminando así la lógica embebida.

---

## Beneficios obtenidos

| Antes de aplicar patrones                          | Después de aplicar Strategy + Factory                               |
|----------------------------------------------------|---------------------------------------------------------------------|
| Lógica de negocio embebida directamente en la vista | Lógica modular separada en estrategias independientes               |
| Dificultad para agregar nuevas formas de ordenar   | Se pueden añadir nuevas estrategias sin modificar la vista          |
| Código acoplado y poco reutilizable               | Bajo acoplamiento y alta capacidad de extensión                     |
| Escasa testabilidad                              | Estrategias aisladas permiten pruebas unitarias sin depender de la UI |

---

## Conclusión
La aplicación combinada de los patrones **Strategy** y **Factory** permitió transformar una lógica rígida y acoplada en una arquitectura flexible, extensible y fácil de mantener.  
Ahora la funcionalidad de creación de citas puede incorporar fácilmente nuevas formas de recomendación u ordenamiento sin modificar la lógica de las vistas, mejorando significativamente la mantenibilidad del sistema y la claridad del código.
