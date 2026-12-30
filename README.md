# AI Harness Configurations

Harness local para [Pi](https://pi.dev/) que añade contexto de proyecto, memoria por directorio y planificación de cambios. La implementación actual combina extensiones de Pi en TypeScript con un módulo de proyecto en Python. Este repositorio documenta su arquitectura.

## Arquitectura

```mermaid
flowchart TD
    A["Pi CLI"] --> B["Extensión del harness"]
    B --> C["Contexto del proyecto y selección de skills"]
    C --> D["Instrucciones locales y memoria SQLite"]
    B --> E["Modelo local"]
    B --> F["Planificación"]
    F --> E
    F --> G["Revisión y confirmación"]
    G --> H["Ejecución por etapas en el proyecto"]
```

| Componente | Función en la implementación local |
| --- | --- |
| `core/agent.ts` | Registra la integración con Pi y conecta contexto, skills, compactación y proveedores. |
| `core/contexto.ts`, `core/intencion.ts`, `core/compaction.ts` | Preparan contexto acotado del proyecto, seleccionan instrucciones según la intención y condensan el historial cuando corresponde. |
| `core/proyecto.py`, `main.py` | Detectan la raíz del proyecto y gestionan consultas y notas locales mediante SQLite. |
| `providers/mlx.ts`, `core/bonsai.ts` | Conectan rutas locales de inferencia. BitNet 2B es el modelo inicial de la instalación actual y Bonsai 8B tiene una ruta propia de planificación. |
| `core/plan.ts`, `core/ejecutar.ts`, `core/pasos.ts` | Generan y revisan propuestas, permiten guardar un plan como `plan.md` y coordinan su ejecución por etapas cuando se confirma la aplicación. |
| `monitor/` | Reúne herramientas independientes de observación y evaluación local. |

## Ejemplo de flujo

Desde Pi, el usuario solicita un plan para un cambio. El harness reúne instrucciones y extractos del proyecto, pide una propuesta al modelo local y la muestra para revisión. El usuario puede revisarla o guardarla como `plan.md`. La aplicación del plan se solicita aparte.

## Estado

La implementación descrita se ejecuta en una instalación local de Pi. Este repositorio contiene por ahora la documentación de arquitectura.
