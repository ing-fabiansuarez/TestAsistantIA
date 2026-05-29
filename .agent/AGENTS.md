# AGENTS.md - Protocolo de Documentación Narrativa

Este documento establece que la documentación del proyecto debe centralizarse en un único lugar en Notion y redactarse de forma narrativa.

---

## 1. Centro de Comando en Notion
Toda la actividad del agente debe registrarse en la siguiente página maestra:
**URL:** https://www.notion.so/d2d21a28389c42e1ab00f97a68ae509d

## 2. Formato de Documentación (Rigor Narrativo)
En lugar de simplemente llenar filas en una tabla, el agente debe escribir **registros detallados en texto normal** dentro de la página o sus comentarios.

Cada registro debe incluir:
- **Título del hito:** Qué se hizo (ej. Implementación de Base de Datos).
- **Narrativa C4:**
    - **Contexto:** Por qué es necesario este cambio en el ecosistema.
    - **Estructura (Container/Component):** Cómo se organizan las piezas.
    - **Detalle Técnico (Code):** Qué archivos y funciones se tocaron.
- **Enlace al Commit:** Referencia directa a GitHub.

## 3. Flujo de Trabajo
1.  **Ejecución:** Realizar el cambio técnico.
2.  **Git:** Commit automático con formato `tipo: descripción`.
3.  **Push:** Subir a `origin main`.
4.  **Notion Sync:** Entrar a la URL de arriba y redactar el historial de lo que se acaba de hacer en formato de texto fluido.

---
*Este protocolo garantiza que el historial del proyecto sea legible como un diario de desarrollo técnico.*
