# Guion de la demo

Volver al [README](../README.md). Duración aproximada: 3 minutos. Los textos de cada caso están en [DATOS_DE_PRUEBA.md](DATOS_DE_PRUEBA.md).

1. **Contexto (20 s):** "Los reportes de incidencias hoy llegan por WhatsApp, desordenados y duplicados. Radar Ciudadano los convierte en alertas útiles."
2. **Caso 5, nuevo y grave:** genera una alerta Crítica con tres mensajes distintos. Muestra el valor principal.
3. **Caso 1, confirmación:** el sistema reconoce que es el mismo incidente y suma el reporte en vez de duplicar la alerta.
4. **Caso 2, incidente resuelto:** detecta que ya despejaron y no alerta. Es el momento de mayor impacto.
5. **Caso 4, moderación:** groserías, placa y nombre ocultos.
6. **Análisis de zona:** "los datos valen": puntos críticos, horarios pico y recomendación para la alcaldía.
7. **Chatbot en vivo:** "¿Cuál es la vía más conflictiva?" y "¿Qué le recomendarías a la alcaldía?".
8. **Cierre:** las tres capas (Reportar → Alertar → Predecir) y el camino a producción.

**Tip:** PartyRock vuelve a ejecutar los widgets cada vez que cambia un input. Dejen "Reportes recientes" cargado desde antes y solo cambien "Reporte nuevo" durante la demo. Para ejecutar la app hay que iniciar sesión en PartyRock y pulsar **Reproducir**.
