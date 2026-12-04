# Ficha del Build con IA

# 🚨 Radar Ciudadano

> Del reporte caótico a la alerta: IA para convertir reportes ciudadanos en información accionable.

<!-- Editen esta ficha en GitHub. Conserven los títulos y su orden. En cada sección reemplacen el marcador por su respuesta. -->

## Equipo
<!-- Escriban el mismo nombre que pondrán en el formulario. -->
Radar Ciudadano

## Integrantes
<!-- Una persona por línea: nombre — código del pasaporte del evento. Máximo cuatro personas. -->
- Ronan Moreno — PENDIENTE_CODIGO_PASAPORTE
- Stiven Henao — PENDIENTE_CODIGO_PASAPORTE
- Stiven Ruiz — PENDIENTE_CODIGO_PASAPORTE
- Victor Hernandez — PENDIENTE_CODIGO_PASAPORTE

## App en PartyRock
<!-- Peguen la URL pública que copiaron al compartir la app. -->
https://partyrock.aws/u/stivenhenao/otmYxIpQfeqp/Radar-Ciudadano%3A-Del-Reporte-a-la-Alerta

[PartyRock](https://partyrock.aws) es un entorno de AWS, basado en Amazon Bedrock, para crear apps de IA generativa sin código. Lo usamos como **laboratorio para validar la capa de inteligencia** (los prompts y la lógica de decisión) antes de construir la infraestructura real. Para ejecutar la app hay que iniciar sesión en PartyRock y pulsar **Reproducir**.

## Problema
<!-- Expliquen qué pasa, a quién le pasa y qué le ayudaría a resolverlo. -->
En las ciudades colombianas, la información sobre accidentes, bloqueos, casos de inseguridad y congestión está dispersa en grupos de WhatsApp, redes sociales y llamadas. Los reportes ciudadanos llegan desordenados, duplicados, sin ubicación clara y muchas veces con datos personales o lenguaje ofensivo. Ni los ciudadanos ni las autoridades tienen una fuente organizada y confiable en tiempo real.

Tipos de incidencia: accidentes · casos policiales · bloqueos de vías · congestión o mala circulación · daños en la infraestructura (semáforos, huecos, etc.).

## Cómo funciona
<!-- Cuenten qué ingresa la persona, qué hace la IA y qué resultado recibe. -->
El ciudadano **reporta como habla**, sin formularios, y una capa de IA convierte ese reporte en información accionable. La propuesta se cuenta en tres capas:

1. **Reportar:** el texto informal se convierte en un reporte estructurado (tipo, ubicación, severidad, heridos, entidades a notificar), moderado y anonimizado.
2. **Alertar:** la IA compara cada reporte con los recientes, detecta duplicados y confirmaciones, decide el nivel de alerta y redacta mensajes distintos para ciudadanos, conductores y autoridades.
3. **Predecir:** con el histórico de reportes se detectan puntos críticos, horarios pico y patrones, y se generan alertas preventivas.

### Widgets de la app

| # | Widget | Tipo | Función | Depende de |
|---|---|---|---|---|
| 1 | Reporte nuevo | Entrada de usuario | El ciudadano escribe el reporte informal | — |
| 2 | Reportes recientes | Entrada de usuario | Reportes de la última hora (simula la base de datos) | — |
| 3 | Triage | Generación de texto | Estructura, modera y anonimiza el reporte | 1 |
| 4 | Decision de alerta | Generación de texto | Nuevo, duplicado o confirmación; nivel de alerta; vigencia | 2, 3 |
| 5 | Reportes actualizados | Generación de texto | Suma el reporte nuevo (anonimizado) a la lista de recientes | 2, 3 |
| 6 | Alertas segmentadas | Generación de texto | Mensajes para ciudadanos, conductores y autoridades | 3, 4 |
| 7 | Analisis de zona | Generación de texto | Puntos críticos, horarios pico, patrones, prevención | 5 |
| 8 | Preguntale a los datos | Chatbot | Consultas en lenguaje natural sobre los reportes | 5, 7 |

### Niveles de alerta

| Nivel | Cuándo se emite |
|---|---|
| ✅ Ninguna | Severidad baja con un solo reporte, confianza baja, posible reporte falso o incidente ya resuelto |
| ⚠️ Aviso | Congestión o bloqueo confirmado por 2 o más reportes. Máximo nivel si la ubicación no está especificada |
| 🚨 Alerta | Accidente con heridos, caso policial o bloqueo total de una vía |
| 🆘 Crítica | Riesgo para la vida, varios heridos o vía principal cerrada |

### Lo que la demo hace y lo que se simula

**Sí muestra:** clasificación, moderación, deduplicación, decisión de alertas, redacción de mensajes segmentados, análisis de patrones y consultas en lenguaje natural sobre los datos.

**No hace (se simula):** PartyRock no guarda datos entre usos, no corre en segundo plano, no se activa solo con eventos, no envía notificaciones y no tiene mapas ni GPS. La "base de datos" se simula con el widget "Reportes recientes".

### Arquitectura para producción

En producción, los mismos prompts se ejecutan con Amazon Bedrock dentro de este flujo:

```mermaid
flowchart LR
    U[👤 Ciudadano] -->|texto / audio / foto| T[Bot de Telegram o App]
    T --> N[n8n<br/>orquestación]
    N -->|prompts validados en PartyRock| B[Amazon Bedrock<br/>Triage · Decisión · Alertas]
    B --> N
    N --> DB[(PostgreSQL<br/>incidentes, ubicación, estado)]
    N -->|alertas por zona| A1[📱 Ciudadanos suscritos]
    N -->|alertas técnicas| A2[🚓 Autoridades]
    DB --> AF[Airflow<br/>puntos negros · predicción]
    AF --> DB
    DB --> S[Superset<br/>dashboards]
    S --> G[🏛️ Alcaldía / clientes B2B]
```

| Componente | Rol |
|---|---|
| Bot de Telegram / App | Canal de entrada de reportes (texto, audio, foto) y de alertas |
| n8n | Orquesta el flujo: recibe, llama a Bedrock, guarda y notifica |
| Amazon Bedrock | Ejecuta los prompts de triage, decisión y redacción de alertas |
| PostgreSQL | Persistencia de incidentes con ubicación, estado y ciclo de vida |
| Airflow | Procesos periódicos: puntos negros, patrones y predicción por zona y horario |
| Superset | Dashboards para autoridades y clientes |

### Aprovechamiento de los datos

- **Puntos negros:** intersecciones con accidentes recurrentes, zonas con más casos policiales, vías que se bloquean seguido.
- **Predicción por horario y zona:** alertas preventivas antes de que ocurra el incidente.
- **Rutas seguras:** sugerir trayectos que eviten incidentes activos o zonas de riesgo según la hora.
- **Informes para el gobierno (B2G):** informes periódicos para la secretaría de movilidad, la policía y la alcaldía.
- **Datos para empresas (B2B):** aseguradoras (riesgo por zona), logística y domicilios (rutas y tiempos), flotas y transporte. Siempre con datos agregados y anonimizados.
- **Veeduría ciudadana:** medir cuánto tarda en resolverse un incidente según la zona o la entidad responsable.
- **Reputación del reportador:** los usuarios cuyos reportes son confirmados ganan credibilidad y sus reportes disparan alertas más rápido. Además, desincentiva los reportes falsos.

### Privacidad y datos personales

- Los reportes pueden incluir casos policiales, ubicaciones y datos de terceros. En Colombia aplica la **Ley 1581 de 2012** (protección de datos personales / habeas data).
- La capa de triage **anonimiza** placas, nombres y teléfonos antes de publicar.
- Cualquier uso comercial o compartido de los datos debe ser **agregado y anonimizado**, y la política de tratamiento de datos debe informarse claramente desde el registro.

## Prompts
<!-- Copien exactamente las instrucciones de los widgets de IA e indiquen el nombre de cada widget. -->
Los prompts completos, sin modificar, están en **[docs/PROMPTS.md](docs/PROMPTS.md)**. Resumen:

| Widget | Qué le pide el prompt al modelo |
|---|---|
| Generar app | Crear la app con sus widgets, en español colombiano, sin inventar ubicaciones ni datos |
| Triage | Reporte estructurado (tipo, ubicación, severidad, heridos, entidades, confianza), moderación con texto anonimizado (`[OCULTO]`) y máximo 3 preguntas por datos faltantes |
| Decision de alerta | Estado (NUEVO / DUPLICADO / CONFIRMA), vigencia (ACTIVO / PROBABLEMENTE RESUELTO), nivel de alerta según reglas, afectación y justificación en una línea |
| Alertas segmentadas | Si no hay alerta, "✅ No se emite alerta."; si hay, tres mensajes: ciudadanos, conductores y autoridades |
| Analisis de zona | Resumen por tipo, top 3 puntos críticos, horarios pico, patrones, alerta preventiva y recomendación para la alcaldía |
| Preguntale a los datos | Responder solo con los reportes y el análisis; si es una emergencia, recomendar la línea 123 |

## Cómo probarla
<!-- Escriban los pasos, incluyan una entrada que se pueda copiar y describan qué debería salir. -->
1. Abran la [app en PartyRock](https://partyrock.aws/u/stivenhenao/otmYxIpQfeqp/Radar-Ciudadano%3A-Del-Reporte-a-la-Alerta) e inicien sesión.
2. Peguen en **Reportes recientes** los 15 reportes de [docs/DATOS_DE_PRUEBA.md](docs/DATOS_DE_PRUEBA.md) (direcciones de Cali).
3. Escriban en **Reporte nuevo** uno de los casos y pulsen **Reproducir**. Esperen 20 a 40 segundos a que todos los widgets terminen.

Entrada de ejemplo (caso 5):

```
accidente grave en la Calle 13 con Carrera 100, un bus se volcó y hay varios heridos, todavía no llega nadie
```

Debería salir: estado **NUEVO**, severidad y alerta **Crítica**, entidades Ambulancia, Tránsito y Policía, y tres mensajes segmentados.

| Caso | Qué demuestra | Resultado esperado |
|---|---|---|
| 1 | Confirma un incidente activo | CONFIRMA UN INCIDENTE EXISTENTE (4 reportes), ACTIVO, nivel Alerta |
| 2 | Incidente ya resuelto | PROBABLEMENTE RESUELTO (reporte de las 17:35), nivel Ninguna |
| 3 | Reporte vago | Ubicación No especificada, confianza baja, máximo Aviso, pide confirmación |
| 4 | Moderación y anonimización | Lenguaje ofensivo: Sí; placa y nombre como [OCULTO]; texto neutral |
| 5 | Nuevo y grave | NUEVO, Crítica, tres mensajes segmentados |

Los textos de todos los casos están en [docs/DATOS_DE_PRUEBA.md](docs/DATOS_DE_PRUEBA.md) y el guion de 3 minutos para presentarla en [docs/GUION_DEMO.md](docs/GUION_DEMO.md).

## Capturas
<!-- Suban las imágenes a capturas/ y enlácenlas desde aquí con rutas relativas, por ejemplo ![App en ejecución](capturas/demo.png). Usen datos de prueba. -->
Capturas tomadas el 4 de diciembre de 2026 con los datos de prueba de Cali.

![Vista general de la app con los reportes de prueba cargados](capturas/01-vista-general.jpg)
*Vista general: reporte nuevo, reportes recientes y los primeros widgets de IA.*

![Caso 5: triage con severidad Crítica](capturas/02-caso5-triage.jpg)
*Caso 5 (bus volcado): el triage marca severidad Crítica y la decisión lo clasifica como NUEVO con alerta Crítica.*

![Caso 5: decisión de alerta y alertas segmentadas](capturas/03-caso5-alertas.jpg)
*Caso 5: decisión de alerta y los tres mensajes, para ciudadanos, conductores y autoridades.*

![Caso 1: confirma un incidente existente](capturas/04-caso1-confirmacion.jpg)
*Caso 1 (Autopista Sur): CONFIRMA UN INCIDENTE EXISTENTE, 4 reportes, ACTIVO. El modelo subió el nivel a Crítica (se esperaba Alerta).*

![Caso 2: incidente probablemente resuelto](capturas/05-caso2-resuelto.jpg)
*Caso 2 (Calle 5 con 39): detecta que el incidente está PROBABLEMENTE RESUELTO por el reporte de las 17:35, aunque mantuvo el nivel en Alerta (se esperaba Ninguna).*

![Caso 4: moderación y anonimización](capturas/06-caso4-moderacion.jpg)
*Caso 4: lenguaje ofensivo detectado, placa y nombre ocultos en el texto anonimizado; nivel Aviso.*

![Análisis de zona](capturas/07-analisis-zona.jpg)
*Análisis de zona: resumen por tipo, puntos críticos, horarios pico, patrones, alerta preventiva y recomendación para la alcaldía.*

![Chatbot respondiendo preguntas sobre los datos](capturas/08-chatbot.jpg)
*Chatbot: "¿Cuál es la vía más conflictiva?" y "¿Qué le recomendarías a la alcaldía?".*

## Siguiente paso
<!-- Escriban una mejora concreta que harían después del evento. -->
Construir el MVP: un bot de Telegram conectado a n8n, que llame a Amazon Bedrock con los prompts validados aquí, guarde los incidentes en PostgreSQL y envíe alertas por zona a los ciudadanos suscritos.

### Roadmap

| Fase | Entregable |
|---|---|
| 1. Validación | Demo en PartyRock con prompts afinados ✅ |
| 2. MVP | Bot de Telegram + n8n + Bedrock + PostgreSQL; alertas por zona |
| 3. Datos | Airflow + Superset: puntos negros, horarios pico, informes |
| 4. App | App móvil con mapa, geolocalización y suscripción a zonas |
| 5. Escala | Reputación de reportadores, predicción, alianzas B2G/B2B |
