#  Análisis de Calidad – Proyecto PREVENTIX

## Usabilidad
 **Cumple**  
- Formularios traducidos al español con `labels` y `placeholders`.  
- Flujo intuitivo para crear citas desde el calendario.  
- Confirmaciones visuales tras agendar o modificar.  

 **A mejorar**  
- Mensajes de error poco descriptivos.  
- Falta de accesibilidad (A11y): contraste, etiquetas ARIA, foco visible.  
- No hay feedback global con toasts o resúmenes de validación.  

 **Acciones concretas**  
- Implementar `crispy-forms` para estandarizar mensajes.  
- Añadir validaciones personalizadas en formularios con mensajes claros.  
- Mejorar accesibilidad en plantillas con atributos ARIA.  

 **Métricas objetivo**  
- 90% de usuarios completa una cita sin errores de validación.  
- Tiempo promedio de agendamiento < 30 segundos.  
- Cumplir WCAG 2.1 nivel AA en pantallas principales.  

---

## Compatibilidad
 **Cumple**  
- Formatos de fecha/hora alineados al contexto local (`%d/%m/%Y`).  
- Soporte básico como PWA: multi-dispositivo y offline parcial.  

 **A mejorar**  
- Textos hardcoded en español, sin internacionalización real (i18n).  
- Inconsistencias de zonas horarias entre frontend/backend.  
- No configurable el formato 12h/24h.  

 **Acciones concretas**  
- Implementar `gettext_lazy` en formularios, plantillas y vistas.  
- Guardar siempre en UTC (`USE_TZ=True`) y convertir al mostrar.  
- Añadir preferencia de usuario para formato de hora.  

 **Métricas objetivo**  
- 100% de textos cubiertos por i18n.  
- Pruebas exitosas en 3 navegadores y 2 móviles diferentes.  
- Sin errores de zona horaria en 100% de eventos del calendario.  

---

## Rendimiento
 **Cumple**  
- Base ligera con SQLite para MVP.  
- Cacheo básico con PWA para recursos estáticos.  

 **A mejorar**  
- Riesgo de N+1 queries en listados.  
- Sin índices en campos críticos (`user`, `date`).  
- Calendario carga todas las citas sin paginación.  

 **Acciones concretas**  
- Usar `select_related` y `prefetch_related`.  
- Definir índices en `Appointment(user, date)`.  
- Paginar calendario por mes/semana y devolver solo campos necesarios.  
- Integrar `whitenoise` + GZIP para estáticos.  

 **Métricas objetivo**  
- Tiempos de respuesta < 2s en consultas de citas.  
- Menos de 50 queries por vista compleja (medido con `django-debug-toolbar`).  
- Reducción del 30% en tiempo de carga de calendario.  

---

## Seguridad
 **Cumple**  
- Autenticación Django con contraseñas hasheadas.  
- Protección CSRF y XSS por defecto.  

 **A mejorar**  
- Validación de archivos médicos solo en cliente.  
- Falta de permisos a nivel de objeto en algunas vistas.  
- Modelo de recomendaciones con `pickle` puede ser vector de ataque.  

 **Acciones concretas**  
- Validar MIME/tamaño de archivos en `MedicalFileForm.clean_file()`.  
- Restringir queryset a `user=request.user` en todas las vistas.  
- Endurecer seguridad con `SESSION_COOKIE_SECURE`, `SECURE_HSTS_SECONDS`, CSP.  
- No cargar pickles externos, solo modelos propios preprocesados.  

 **Métricas objetivo**  
- 0% de archivos inválidos aceptados en pruebas.  
- 100% de vistas verificadas con `test_client` para control de acceso.  
- Cobertura de tests de seguridad ≥ 80%.  

---