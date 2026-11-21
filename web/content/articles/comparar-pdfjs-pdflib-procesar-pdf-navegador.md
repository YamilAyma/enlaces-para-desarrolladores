---
title: "PDF.js o pdf-lib: cuál usar para trabajar con PDF en el navegador"
copy: "Comparo PDF.js y pdf-lib según su propósito, operaciones habituales y límites, con ejemplos y un prompt listo para probar."
category: "PDF y JavaScript"
date: "2026-11-21"
published: false
imageAlt: "Comparativa de bibliotecas JavaScript para archivos PDF"
---

Cuando busco una biblioteca para trabajar con archivos PDF en el navegador, la primera pregunta no es cuál tiene más funciones. Es qué quiero hacer con el archivo: mostrarlo o modificarlo. Esa diferencia separa bastante bien los casos de uso de PDF.js y pdf-lib.

## Qué resuelve cada biblioteca

[PDF.js](https://mozilla.github.io/pdf.js/) es un proyecto de Mozilla orientado a interpretar y representar documentos PDF. Su caso de uso típico es construir un visor. [pdf-lib](https://pdf-lib.js.org/) permite crear y modificar documentos PDF desde JavaScript; resulta más apropiada para formularios, combinación de páginas y generación de archivos.

| Criterio | PDF.js | pdf-lib |
| --- | --- | --- |
| Objetivo principal | Visualizar e interpretar PDF | Crear y modificar PDF |
| Mostrar páginas en pantalla | Sí, mediante renderizado | No es su objetivo principal |
| Crear un documento nuevo | No es su función principal | Sí |
| Modificar un PDF existente | Capacidades limitadas, según la operación | Sí, para operaciones soportadas |
| Entorno | Navegador y otros entornos JavaScript compatibles | Navegador y Node.js |
| Referencia | [Documentación](https://mozilla.github.io/pdf.js/) | [Documentación](https://pdf-lib.js.org/) |

La tabla compara el propósito documentado de ambos proyectos; no representa una prueba de rendimiento.

## Si necesito un visor

Elegiría PDF.js como punto de partida. Me permite representar páginas en un canvas y construir controles de navegación alrededor. La experiencia completa —búsqueda, accesibilidad, zoom o anotaciones— depende de qué partes del visor implemente o reutilice.

## Si necesito modificar documentos

Para crear PDFs, combinar páginas o rellenar campos, empezaría por revisar pdf-lib. No asumiría que puede realizar cualquier edición posible en Acrobat: conviene comprobar la operación concreta y los límites documentados antes de comprometer una arquitectura.

## ¿El archivo permanece en el dispositivo?

Que una biblioteca pueda ejecutarse en el navegador no garantiza por sí solo que la aplicación conserve la privacidad. Si la web envía el archivo a una API, deja de ser procesamiento exclusivamente local. Para comprobarlo, inspeccionaría la pestaña Network del navegador mientras cargo y proceso un PDF de prueba que no contenga datos sensibles.

## Pruébalo con tu IA

```prompt
Diseña una aplicación pequeña en JavaScript que permita seleccionar un archivo PDF local, previsualizar sus páginas con PDF.js y generar una copia con una página en blanco añadida mediante pdf-lib. Propón una estructura mínima de archivos, el código necesario y las dependencias. No uses un backend ni subas el PDF a un servidor. Explica cómo comprobar en las herramientas de desarrollo del navegador que el archivo no se envía por la red. Si alguna API cambia entre versiones, indica cómo verificarlo en la documentación oficial.
```

## Preguntas frecuentes

### ¿PDF.js y pdf-lib son alternativas directas?

No exactamente. Se solapan en el formato de archivo que manejan, pero tienen objetivos diferentes. Incluso pueden convivir en una misma aplicación.

### ¿Puedo procesar un PDF sin servidor?

Sí, para las operaciones que admiten estas bibliotecas. Debo asegurarme de que el código de la aplicación no envíe el documento a servicios externos.

### ¿Cuál usaría para un editor completo?

Primero definiría qué significa «editar»: añadir páginas, rellenar formularios, mover elementos o editar texto existente son problemas distintos. La elección depende de esas operaciones.

## Referencias

- [PDF.js — Mozilla](https://mozilla.github.io/pdf.js/)
- [pdf-lib — Documentación](https://pdf-lib.js.org/)
