# TINO — app móvil (Flutter)

**¡Con TINO, le atino!** Quinielas de fútbol entre amigos con estadísticas calculadas con IA.
Se juega por puntos: sin dinero y sin apuestas. MVP del plan de negocio de SIX SEVEN
(Informática Empresarial, UPIICSA-IPN, 8NV80).

## Qué incluye (MVP de la sección 9, etapa 3 del plan)

| Idea del plan | En la app |
|---|---|
| 1. Liga privada con enlace por WhatsApp | Crear liga, código de invitación, botón "Invitar por WhatsApp" |
| 2. Tarjeta de probabilidades por partido | 1X2 gratis; xG, ambos anotan, +2.5, córners, tarjetas, posesión, tiros a puerta y marcadores más probables en Premium |
| 3. Ranking automático | Tabla general y de la última jornada (puntos, exactos, aciertos) |
| 4. Resumen semanal "TINO te lo dijo" | Pestaña propia: tú vs. TINO, sorpresa de la semana, ganadores por liga |
| 5. Aviso antes del cierre | Banner con pronósticos pendientes y tiempo para el cierre |
| 6. Explicación en una frase sencilla | "Lo que dice TINO" en cada partido |
| 7. Enfrentamientos directos | Sección en el detalle del partido |
| 8. Comparar mi pronóstico con el modelo | En la hoja de pronóstico, con botón "Usar el de TINO" |
| 9. Prueba gratuita de 14 días | Por grupo, desde la liga o desde la pantalla Premium |
| 10. Reglas configurables | Exacto, resultado y bono por diferencia (solo el organizador) |

También: plan Premium de $59/mes por grupo, plan Empresas ($990 + IVA), registro solo para mayores
de 18 años y mensajes de "juego limpio" en toda la app. Ligas: Liga MX y Premier League.

## Cómo correrla

Necesitas Flutter 3.27 o más reciente.

```bash
cd tino
flutter create --project-name tino --org mx.tino --platforms android,ios .
flutter pub get
flutter test
flutter run
```

`flutter create .` solo genera las carpetas `android/` e `ios/`; no toca `lib/`.

## Arquitectura

```
lib/
  main.dart                 arranque, Provider y tema
  theme.dart                colores de marca (verde cancha, azul marino, amarillo)
  models/models.dart        Team, Fixture, Prediction, League, ScoringRules...
  engine/probability_engine.dart   motor de probabilidades
  data/sports_repository.dart      interfaz de datos + calendario demo
  data/teams.dart           equipos y fuerzas iniciales
  state/app_state.dart      estado, persistencia, ligas, ranking, resumen
  screens/                  pantallas
  widgets/common.dart       componentes visuales
```

### Motor de probabilidades

Modelo de Poisson bivariado con corrección de Dixon y Coles: con la fuerza ofensiva y defensiva
de cada equipo, la ventaja de local y la forma reciente estima los goles esperados y la
probabilidad de cada marcador (0-0 a 7-7). De esa matriz salen 1X2, ambos anotan, más/menos
de 2.5, el marcador más probable y el pronóstico de TINO. Para pasar a un modelo entrenado
(regresión o gradient boosting con la base histórica) solo se cambian las fuerzas que recibe
`forecast()`; las pantallas no cambian.

## Qué falta para producción

1. **Datos reales.** Implementar `SportsRepository` con la API de datos deportivos del plan
   (p. ej. API-Football): calendario, resultados, córners, tarjetas e historial. Hoy
   `DemoSportsRepository` genera un calendario realista alrededor de la fecha actual
   (Premier por la mañana, Liga MX desde la tarde) y simula resultados con el mismo motor.
2. **Backend para ligas compartidas.** Hoy todo se guarda en el teléfono y los demás integrantes
   son de demostración. Para que los amigos realmente se unan con el código hace falta un
   servidor (Firebase o un servicio Spring Boot) con usuarios, ligas y pronósticos.
3. **Cobros.** `AppState.subscribe()` es donde se conecta `in_app_purchase` (App Store y Google
   Play). La versión actual no cobra nada.
4. **Notificaciones push** antes del cierre de cada jornada (Firebase Cloud Messaging).
5. **Enlace profundo** `https://tino.app/unirse/CODIGO` para abrir la app directo en la liga.
