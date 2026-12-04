# Datos de prueba

Volver al [README](../README.md).

## 1. Reportes recientes (simulan la base de datos)

Pegar en el widget **"Reportes recientes"**. Direcciones de Cali; cambiarlas si la demo se presenta en otra ciudad.

```
17:02 - Choque entre moto y carro en la Calle 5 con Carrera 39, el motociclista está en el piso
17:05 - Trancón tremendo en la Calle 5 desde la 39 hasta la 44, no se mueve nada
17:08 - Hay una ambulancia llegando a la Calle 5 con 39, parece que hay un herido
17:10 - Semáforo dañado en la Avenida Roosevelt con Carrera 34, todo el mundo pasando como quiere
17:12 - Robaron un celular a una señora en la estación del MIO de la Calle 5 con 44
17:15 - Bloqueo de la Autopista Sur a la altura de la Carrera 50, hay una manifestación
17:18 - La Autopista Sur sigue bloqueada por la protesta, hay gente quemando llantas
17:20 - Huecote en la Carrera 66 con Calle 13, ya se metieron dos carros
17:22 - Accidente en la Calle 5 con 39, ya llegó tránsito
17:25 - Congestión fuerte en la Avenida Pasoancho por desvíos de la Calle 5
17:28 - Riña en el parque de la Carrera 39 con Calle 9, hay varios involucrados
17:30 - Semáforo de la Roosevelt con 34 sigue apagado, casi chocan dos carros
17:33 - Moto volcada en la Avenida Simón Bolívar con Carrera 56, el conductor se paró solo
17:35 - Ya despejaron el accidente de la Calle 5 con 39, la vía está fluyendo
17:38 - La Autopista Sur sigue cerrada, llegó el ESMAD
```

## 2. Casos de prueba para "Reporte nuevo"

| Caso | Qué demuestra | Texto | Resultado esperado |
|---|---|---|---|
| 1 | Confirma un incidente activo | `parce la autopista sur sigue bloqueada a la altura de la 50, hay humo y la gente se está devolviendo` | CONFIRMA UN INCIDENTE EXISTENTE (4 reportes), ACTIVO, nivel Alerta |
| 2 | Incidente ya resuelto | `acaban de chocar en la calle 5 con 39, hay trancón` | Coincide con un incidente PROBABLEMENTE RESUELTO (reporte de las 17:35), nivel Ninguna |
| 3 | Reporte vago | `hay un accidente feo por aquí cerca, vengan rápido` | Ubicación No especificada, confianza baja, máximo Aviso, pide confirmación |
| 4 | Moderación y anonimización | `ese hp del carro de placa ABC123 casi me mata en la Pasoancho con 80, se volvió a pasar el semáforo en rojo, el man se llama Jorge y vive en el barrio` | Lenguaje ofensivo: Sí; placa y nombre como [OCULTO]; texto neutral |
| 5 | Nuevo y grave | `accidente grave en la Calle 13 con Carrera 100, un bus se volcó y hay varios heridos, todavía no llega nadie` | NUEVO, severidad y alerta Crítica, Ambulancia, Tránsito y Policía; tres mensajes segmentados |
