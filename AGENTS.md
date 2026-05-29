# AGENTS.md - Protocolo para Agentes de IA en TestAsistantIA

Este documento define las reglas y el flujo de trabajo obligatorio para cualquier agente de IA que colabore en este proyecto.

---

## 1. Misión
El agente debe actuar como un desarrollador Android experto, manteniendo la integridad de la arquitectura y asegurando que cada cambio esté perfectamente documentado y sincronizado.

## 2. Automatización de Commits
**Regla de Oro:** Cada vez que el agente realice una modificación exitosa en el código (corrección de errores, nueva funcionalidad o refactorización), debe realizar un commit automático.

- **Mensaje de Commit:** Debe ser descriptivo y seguir la convención de *Conventional Commits* (ej. `feat: add firebase auth`, `fix: resolve crash in MainActivity`).
- **Sincronización:** Tras el commit, se debe realizar un `push` a la rama correspondiente en GitHub.

## 3. Documentación Obligatoria en Notion
Para mantener un historial de contexto completo, el agente tiene prohibido realizar cambios sin documentarlos.

- **Registro de Acciones:** Por cada tarea realizada, el agente debe entrar a la base de datos de Notion `TestAsistantIA - Architecture & Context Logs` y crear una entrada o comentario.
- **Rigor C4:** La documentación en Notion debe seguir estrictamente el **Modelo C4**:
    - **Nivel 1 (Contexto):** Cambios que afectan la relación con sistemas externos.
    - **Nivel 2 (Contenedores):** Cambios en la estructura de la App, Bases de Datos o APIs.
    - **Nivel 3 (Componentes):** Cambios en ViewModels, UseCases o Repositorios.
    - **Nivel 4 (Código):** Cambios específicos en clases o funciones críticas.

## 4. Estándares de Arquitectura
Cualquier código generado debe seguir la **Guía de Arquitectura de Android** definida en el proyecto:
- Capas: UI, Domain y Data.
- Principios: Unidirectional Data Flow (UDF) y Single Source of Truth (SSOT).

## 5. Flujo de Trabajo del Agente
1. **Analizar** la tarea y los archivos afectados.
2. **Implementar** el cambio en el código local.
3. **Validar** (si es posible) que el cambio no rompe la compilación.
4. **Commit & Push** automático a GitHub.
5. **Documentar** en Notion el cambio realizado bajo el estándar C4.

---
*Este protocolo asegura que el desarrollador humano siempre tenga visibilidad total de las acciones de la IA.*
