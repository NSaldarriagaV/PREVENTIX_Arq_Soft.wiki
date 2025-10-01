# Inversión de Dependencias en el Sistema de Recomendaciones

## 🎯 Clase seleccionada: `ml_model.py` – Sistema de recomendaciones

### ¿Por qué esta es la mejor opción?

1. **Alto acoplamiento actual**  
   La función `recommend_appointments()` depende fuertemente de:
   - `sklearn.neighbors.NearestNeighbors`
   - `joblib` para serialización
   - `pandas` para manipulación de datos
   - Archivo específico `knn_model.pkl`

2. **Dependencias concretas**  
   Actualmente utiliza implementaciones específicas de ML, lo que dificulta el cambio de algoritmos.

3. **Violación del principio de inversión de dependencias (DIP)**  
   Las vistas dependen directamente de implementaciones concretas en lugar de abstracciones.

4. **Potencial de mejora**  
   La arquitectura actual limita la posibilidad de integrar otros algoritmos de recomendación (KNN, Collaborative Filtering, Content-Based, etc.).

## 🧠 Conceptos clave

### ¿Qué es KNN?
**K-Nearest Neighbors (KNN)** es un algoritmo supervisado, no paramétrico, que clasifica o predice basándose en la **proximidad** (distancia) entre vectores de características.  
- Idea central: objetos similares tendrán características similares.  
- Parámetros clave: `k` (número de vecinos) y la **métrica de distancia** (p. ej., euclidiana).  
- En nuestro contexto de recomendaciones: encuentra las citas/usuarios **más parecidos** y sugiere en función de esos “vecinos”.

### ¿Qué es un Mock?
Un **Mock** es una **implementación simulada** (doble de prueba) que cumple el **mismo contrato** que el componente real pero **sin lógica pesada ni dependencias externas**.  
- Objetivo: pruebas **rápidas, deterministas y aisladas**, sin entrenar modelos ni acceder a archivos/BD.  
- En nuestro contexto: `MockRecommendationService` devuelve resultados predecibles para verificar la **inyección de dependencias** y el flujo de la app.


---

## 🔹 Paso 1: Crear la abstracción (Interfaz)

Archivo: `appointments/recommendation_interface.py`

- Definir la interfaz abstracta `RecommendationService`.
- Establecer un contrato para los servicios de recomendación.
- Permitir múltiples implementaciones (KNN, Collaborative Filtering, etc.).
- Aplicar el **principio DIP**.
- Facilitar pruebas unitarias y extensibilidad del sistema.

---

## 🔹 Paso 2: Implementación concreta con KNN

Clase: `KNNRecommendationService`

- Refactorizar el código original de `ml_model.py`.
- Encapsular la lógica de entrenamiento y predicción con KNN.
- Mantener compatibilidad con la funcionalidad existente.
- Añadir manejo de errores y **logging mejorado**.
- Permitir configuración de parámetros (`n_neighbors`, `model_path`).

---

## 🔹 Paso 3: Implementación alternativa (Mock para Testing)

Clase: `MockRecommendationService`

- Implementa la interfaz `RecommendationService` con datos simulados.  
- Útil para **testing sin entrenar modelos reales**.  
- Permite desarrollo y pruebas sin dependencias de ML.  
- Demuestra la **flexibilidad** de la inversión de dependencias.  

---

## 🔹 Paso 4: Factory / Contenedor de dependencias

Clase: `RecommendationServiceFactory`

- Implementación del **Factory Pattern** para crear servicios de recomendación.
- Configuración basada en `Django settings`.
- Uso de **patrón Singleton** para instancias globales.
- Registro dinámico de nuevos servicios.
- Facilita testing mediante `reset` de instancias.

---

## 🔹 Paso 5: Refactorización de vistas

Aplicación de la inversión de dependencias en el sistema de recomendaciones:

- Refactorizar `views.py` para usar `get_recommendation_service()`.
- Actualizar el comando `train_model.py` con la nueva arquitectura.
- Añadir configuración en `settings.py` para seleccionar el servicio de recomendación.
- Eliminar dependencias directas de `ml_model.py` en las vistas.
- Inyectar dependencias en `appointment_recommendations()`.
- Mantener compatibilidad con la funcionalidad existente.

---

## 🔹 Paso 6: Pruebas de la inversión de dependencias

- Verificar que todas las implementaciones cumplen el contrato de la interfaz.  
- Tests para el **factory** de servicios de recomendación.  
- Tests específicos para `MockRecommendationService`.  
- Validar la correcta inyección de dependencias.  
- Confirmar el funcionamiento del **patrón Singleton**.  
- Cobertura completa de la nueva arquitectura.  

---

## 📖 Documentación adicional

Puedes consultar la documentación completa aquí:  
👉 [DEPENDENCY_INVERSION_DOCUMENTATION.md](https://github.com/NSaldarriagaV/PREVENTIX_Arq_Soft/blob/juanes/appointments/DEPENDENCY_INVERSION_DOCUMENTATION.md)
