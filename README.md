# 🖨️ Rediseño de Home — Plataforma B2B de Gestión de Impresión Industrial

> **Case study de Product Management** · Ejercicio práctico en equipo · The Hero Camp DPM61 · Mayo 2026

---

## Contexto

Una plataforma digital B2B usada por empresas de impresión industrial para gestionar sus operaciones: estado de máquinas, trabajos en curso, producción, calidad y suministros.

La plataforma conecta distintos perfiles dentro de una misma organización y da acceso a un ecosistema de aplicaciones de software especializadas.

**El reto:** transformar la Home —el punto de entrada más visitado— en una experiencia que guíe al usuario, muestre valor desde el primer momento y contribuya al crecimiento del negocio.

---

## El problema de negocio

Los clientes adquieren el software junto con el hardware, pero muchos **no perciben su valor** con el tiempo. El equipo de ventas no siempre transmite bien esa propuesta de valor, y una parte de los clientes no renueva la suscripción al finalizar el año.

La Home era el lugar con más potencial para cambiar esa percepción — y estaba desaprovechado.

---

## Fase 1 · Exploración de usuarios

Identificamos cuatro perfiles principales y sus necesidades al entrar a la Home:

| Perfil | Necesidad principal | Frustración |
|---|---|---|
| **Press Operator** | Estado de máquinas, alertas, trabajos del turno | Menos info que la pantalla de la propia máquina |
| **Production Manager** | KPIs del día, incidencias, planificación | Tarda más de 1 minuto en encontrar lo relevante |
| **Business Owner / PSP** | Visión global del negocio, ROI del software | No entiende qué valor le aporta cada producto |
| **IT / Admin** | Usuarios, permisos, salud del sistema | Experiencia fragmentada entre secciones |

### Assumptions registradas

- Los usuarios entran a la Home como paso al menú, no como destino en sí
- No saben qué funcionalidades premium tienen contratadas
- El usuario principal es el Manager, no el Operario
- La mayoría quiere ver el estado actual, no un dashboard de métricas históricas
- La dificultad está dentro del menú: el usuario no encuentra lo que busca

![Fase 1 — Exploración de usuarios](fase-1/fase-1-exploracion.png)

<a href="https://marusheena.github.io/case-study-b2b-printing/fase-1/01-user-matrix.html" target="_blank">Ver artefacto interactivo →</a>

---

## Fase 2 · Análisis y priorización de problemas

Listamos los problemas, los respaldamos con datos y los priorizamos por **impacto** y **frecuencia**.

| Problema | Dato que lo respalda |
|---|---|
| **P1** Bajo uso del contenido central | 57% se va, solo 21% vuelve a la Home |
| **P2** El usuario se pierde | Tiempo hasta primera acción > 1 minuto |
| **P3** Churn de software | Al no encontrar valor, el usuario no renueva |
| **P4** Sobrecarga cognitiva | Los usuarios son incapaces de tomar decisiones por bloqueo |
| **P5** Desconocimiento de productos disponibles | El usuario no sabe que hay más funcionalidades |

**🎯 Prioridad 1 — P2 + P4**
Sobrecarga cognitiva y tiempo hasta primera acción. Son el **prerrequisito**: si no se resuelven, nada más funciona.

### Problem statement

> *"Los usuarios no saben qué hacer cuando entran a la Home porque la información es excesiva y no se adapta a su contexto, lo que provoca abandono, baja adopción y pérdida de oportunidades de renovación y crecimiento."*

![Fase 2 — Análisis y priorización](fase-2/fase-2-analisis.png)

<a href="https://marusheena.github.io/case-study-b2b-printing/fase-2/02-problem-matrix.html" target="_blank">Ver artefacto interactivo →</a>

---

## Fase 3 · Ideación y solución

Generamos ideas desde tres ángulos:

**Información** — qué se muestra
- Estado de máquinas en tiempo real
- Jobs pendientes y alertas activas
- KPIs del día: productividad y volumen vs objetivo
- Banner contextual según momento del cliente

**Estructura** — cómo se organiza
- 3 bloques claros: Alertas · Mi negocio hoy · Descubre más
- Jerarquía visual: lo urgente arriba, lo informativo abajo
- Widgets editables tipo iOS/Android

**Inteligencia** — IA, reglas, personalización
- Layout diferente por perfil (operario vs manager vs dueño)
- Sugerencias basadas en uso real y perfil (behavioral design)
- IA que detecta cuellos de botella y propone acción

### Solución seleccionada

> *"Transformar la Home de un menú estático y poco intuitivo a un centro de control dinámico, funcional, productivo y personalizado adaptado a cada rol/cliente."*

**Ideas priorizadas:**
- ✅ Personalización por rol y cliente (layout precargado automáticamente)
- ✅ Accesos directos inteligentes "tus 3 más usados"
- ✅ Bloque de cross-selling contextual con lógica behavioral
- 🔜 IA que detecta cuellos de botella (fase 2)

![Fase 3 — Ideación y solución](fase-3/fase-3-ideacion.png)

<a href="https://marusheena.github.io/case-study-b2b-printing/fase-3/03-value-proposition.html" target="_blank">Ver artefacto interactivo →</a>

---

## Fase 4 · Prototipo y MVP

### Hipótesis

> *"Creemos que si rediseñamos la Home con un layout automático por rol, accesos directos inteligentes basados en uso previo y widgets personalizables, los usuarios (Production Managers y Press Operators) podrán encontrar lo que necesitan desde el primer vistazo y llegar a su tarea principal en menos de 30 segundos, lo que resultará en una reducción del tiempo de conversión (actualmente >1 min), una caída del bucle de retorno a la Home (actualmente 27.1%) y una mayor percepción de valor del software — reduciendo el riesgo de churn."*

### MVP Scope

**✅ In scope**
- Personalización "precargada" por rol (sin configuración manual)
- Widget de estado operativo: máquinas, alertas activas, trabajos en curso
- Widget IA estático para medir interés del usuario
- Accesos directos a las 3 apps/secciones más usadas
- Bloque de cross-selling contextual

**❌ Out of scope**
- Personalización editable por el usuario (fase 2)
- Funcionalidad IA real (fase 2)
- Drag & drop complejo
- Más de 2-3 perfiles en esta versión

### Encaje de IA

| Ahora (MVP) | Más adelante |
|---|---|
| Layout inicial sugerido automáticamente según rol | IA que aprende del comportamiento y reordena widgets |
| Widget estático que simula sugerencia de IA | Detección de anomalías en tiempo real |
| Recomendaciones basadas en perfil (behavioral) | Personalización por momento del ciclo de vida |

### Prototipo — vista Production Manager

La Home rediseñada incluye:
1. **Estado operativo** — máquinas activas/con alerta/caídas visible nada más entrar
2. **Acceso rápido** — las 3 apps más usadas sin necesidad de navegar
3. **KPIs del día** — productividad y volumen vs meta diaria
4. **Recomendación IA** — alerta contextual sobre rendimiento de máquina
5. **Bloque de cross-selling** — sugerencia de producto relevante, no intrusiva

![Fase 4 — Prototipo y MVP](fase-4/fase-4-prototipo.png)

<a href="https://marusheena.github.io/case-study-b2b-printing/fase-4/04-mvp-hypothesis.html" target="_blank">Ver artefacto interactivo →</a>

---

## Métricas de éxito

| KPI | Métrica | Objetivo |
|---|---|---|
| **KPI 1** | Tiempo hasta primera acción en la Home | Bajar de >1 min a <30 segundos |
| **KPI 2** | % usuarios que vuelven a la Home | Subir desde el 21% actual |
| **KPI 3** | Click-through del bloque de cross-selling | Medir si el mensaje resuena — leading indicator |

> KPI 1 y 2 son **leading indicators**: se ven rápido y confirman si la dirección es correcta.
> El churn y las nuevas suscripciones son **lagging indicators**: tardan más pero son el objetivo final de negocio.

---

## Gestión de stakeholders

**La tensión real del proyecto:**
- IT estima 9 meses de desarrollo y tiene escepticismo histórico ("ya lo intentamos y no funcionó")
- Management quiere resultados en 4 meses y lo considera alta prioridad
- Hasta ahora no hay baseline de métricas de comportamiento

**Cómo lo resolveríamos:**

1. **No defender el scope completo** — proponer un experimento acotado: solo el bloque de accesos directos y estado operativo. Estimación realista de 6-8 semanas.

2. **Usar datos para romper el escepticismo** — demostrar que esta vez hay baseline (heatmap, funnel, encuesta de satisfacción 3.8/5). Antes no había datos; ahora sí.

3. **Alinear a Management con un hito de 4 meses realista** — no el MVP completo, sino un piloto con métricas recogidas y decisión informada sobre si escalar.

4. **Establecer métricas desde el día 1** — instrumentar antes de lanzar cualquier cambio para romper el patrón de "nunca sabemos si funcionó".

---

## Aprendizajes

- **P5 (desconocimiento de productos) es un lagging indicator**, no un problema a atacar directamente. Se resuelve solo cuando P1-P4 están resueltos.
- **La personalización editable sin preset vacía la experiencia** — el usuario necesita un punto de partida con sentido, no una pantalla en blanco.
- **El cross-selling funciona cuando muestra valor, no cuando vende** — la propuesta tiene que ser "esto te ayuda a producir más", no "esto cuesta X".
- En empresas grandes, **la gestión de stakeholders es tan importante como el producto** — IT y Management tienen incentivos distintos y hay que hablarles diferente.

---

## Sobre este ejercicio

Ejercicio práctico en equipo realizado durante el curso de **Product Management en The Hero Camp (DPM61)**, en el contexto de una sesión con profesionales de producto de una empresa tecnológica internacional del sector industrial.

**Proceso completo aplicado:** Discovery → Análisis → Ideación → Prototipo → Métricas → Stakeholder management

**Herramientas utilizadas:** Miro · IA generativa para prototipado

---

*Portfolio: [maruxamoreira.com](https://maruxamoreira.com)*
