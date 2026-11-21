# Guía editorial — Enlaces para Desarrolladores

## Propósito
Publicar contenido técnico de alta calidad que ayude a desarrolladores a entender, comparar, elegir y probar herramientas. La utilidad para el lector va antes que la frecuencia de publicación y las palabras clave.

## Voz y perspectiva
- Escribir en **primera persona**, con tono de desarrollador curioso que investiga y comparte hallazgos.
- Hablar con naturalidad: directo, específico, cercano y sin grandilocuencia.
- Empezar con una pregunta, dificultad o decisión concreta; evitar introducciones genéricas.
- Mostrar razonamiento y criterios, no solo enumerar herramientas.
- Usar español claro; mantener los nombres técnicos y términos de búsqueda cuando aporten precisión.
- No atribuir experiencias reales al autor si no están documentadas. **Nunca inventar pruebas, instalaciones, métricas, resultados ni anécdotas.**
- Distinguir claramente entre «lo probé» (con evidencia), «revisé su documentación» y «mi interpretación es».
- Si el artículo se genera con ayuda de IA, la primera persona expresa la voz editorial, no una experiencia ficticia del modelo.

## Formatos principales
### Tutorial o solución específica
1. Problema y resultado esperado.
2. Requisitos y contexto de versiones.
3. Pasos reproducibles, código y resultado.
4. Errores comunes y limitaciones.
5. Alternativas y enlaces relevantes del catálogo.
6. Prompt opcional para adaptar el tutorial a otro proyecto.

### Comparativa
1. Para qué decisión sirve la comparativa.
2. Criterios explícitos (por ejemplo: licencia, privacidad, hosting, precio, integraciones, mantenimiento).
3. **Tabla** con datos verificados y fecha de comprobación cuando corresponda.
4. Ventajas y limitaciones por opción; no forzar un ganador absoluto.
5. Recomendación condicionada al caso de uso.
6. Prompt copiable para comparar las opciones en el contexto del lector.

### Lista curada
1. Problema o necesidad común.
2. Criterios de selección y exclusión.
3. Tabla-resumen (recurso, para qué sirve, ventaja, limitación, enlace).
4. Comentario propio de cada recurso: por qué está aquí y cuándo lo elegiría.
5. Enlaces directos a recursos del catálogo.
6. Prompt para explorar, comparar o aplicar la lista.

## Bloques de prompts
Cada prompt debe:
- Tener un objetivo claro y una etiqueta «Copiar prompt» en la interfaz si existe soporte.
- Ser autocontenido y editable; incluir marcadores como [MI STACK], [OBJETIVO] o [RESTRICCIONES].
- Pedir a la IA que contraste documentación, indique incertidumbres y no invente compatibilidad ni licencias.
- Evitar solicitar secretos, credenciales o información sensible.
- Incluir una nota breve de que las respuestas de la IA requieren verificación.

Ejemplo:

```text
Actúa como un desarrollador que me ayuda a elegir herramientas para [OBJETIVO].
Mi stack: [MI STACK].
Mis restricciones: [PRESUPUESTO, LICENCIA, PRIVACIDAD, HOSTING].
Compara estas opciones: [HERRAMIENTAS Y ENLACES].
Entrega una tabla con ventajas, limitaciones, compatibilidad y casos de uso.
Distingue lo verificado de lo que necesita comprobación y enlaza documentación oficial.
Termina con una recomendación condicionada a mis restricciones.
```

## Evidencia y calidad antes de publicar
- Verificar enlaces y documentación primaria.
- Indicar versiones y fecha cuando los datos puedan cambiar.
- Si se afirma que una herramienta fue probada, conservar comandos, capturas, entorno o resultados reproducibles.
- Separar hechos de opiniones; incluir inconvenientes reales.
- Revisar legibilidad móvil de tablas y bloques de código.
- Añadir título descriptivo, descripción útil, encabezados claros, enlaces internos pertinentes y canonical correcto.
- No publicar páginas casi idénticas ni contenido masivo para cubrir palabras clave.
- No establecer una frecuencia obligatoria: **publicar menos, pero mejor**.

## Ejemplo de apertura
«Quería resolver una tarea sencilla: trabajar con PDFs sin enviar archivos a un servidor. Revisé varias opciones y descubrí que la diferencia importante no era cuántos botones tenían, sino dónde se procesaban los documentos. En esta guía comparo lo que pude verificar y explico en qué casos elegiría cada una.»

Esta apertura **no** afirma que se instalaron o probaron herramientas; solo expresa una investigación documental.
