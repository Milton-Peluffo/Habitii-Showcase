<p align="center">
  <img src="assets/banner/banner.png" alt="Habitii, tracker de hábitos para Android" width="100%">
</p>

<p align="center">
  <a href="README.md">English</a> · <b>Español</b>
</p>

<p align="center">
  <img alt="Plataforma" src="https://img.shields.io/badge/plataforma-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white">
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white">
  <img alt="Local first" src="https://img.shields.io/badge/local--first-100%25%20offline-4cc46a?style=for-the-badge">
</p>

<h1 align="center">Habitii</h1>
<p align="center"><b>Pequeños pasos, cada día.</b><br>Un tracker de hábitos que vive por completo solo en tu teléfono.</p>

<p align="center">
  <img src="assets/hero.png" alt="Pantallas de Habitii" width="85%">
</p>

> **Sobre este repositorio.** Este repositorio es una vitrina: capturas, un recorrido por las funciones y una mirada general a cómo está construida la app.

---

## ¿Qué es Habitii?

Habitii te ayuda a construir rutinas que se mantienen. Marca tu día con un toque y luego aleja la vista para ver cómo crece tu constancia durante semanas, meses y todo un año.

No tiene cuentas, ni backend, ni rastreo. Todo se guarda en el dispositivo, así que abre al instante y funciona en cualquier lugar, incluso sin conexión.

## Capturas

<table align="center"><tr>
<td align="center" width="25%"><img src="assets/screenshots/home.png" width="220" alt="Hábitos diarios"><br><sub><b>Hábitos diarios</b></sub></td>
<td align="center" width="25%"><img src="assets/screenshots/create.png" width="220" alt="Nuevo hábito"><br><sub><b>Nuevo hábito</b></sub></td>
<td align="center" width="25%"><img src="assets/screenshots/weekly.png" width="220" alt="Resumen semanal"><br><sub><b>Resumen semanal</b></sub></td>
<td align="center" width="25%"><img src="assets/screenshots/yearly.png" width="220" alt="Mapa de calor anual"><br><sub><b>Mapa de calor anual</b></sub></td>
</tr></table>

<table align="center"><tr>
<td align="center" width="25%"><img src="assets/screenshots/reminders.png" width="220" alt="Recordatorios"><br><sub><b>Recordatorios</b></sub></td>
<td align="center" width="25%"><img src="assets/screenshots/categories.png" width="220" alt="Categorías"><br><sub><b>Categorías</b></sub></td>
<td align="center" width="25%"><img src="assets/screenshots/accent.png" width="220" alt="Colores de acento"><br><sub><b>Colores de acento</b></sub></td>
<td align="center" width="25%"><img src="assets/screenshots/preferences.png" width="220" alt="Preferencias"><br><sub><b>Preferencias</b></sub></td>
</tr></table>


## Funciones

| | |
|---|---|
| **Check diario** | Calendario semanal y una lista limpia. Completa un hábito con un solo toque, o varios. |
| **Rachas** | Racha actual y mejor racha de cada hábito, para ver lo que estás construyendo. |
| **Estadísticas** | Vistas de resumen, semanal, mensual y anual con porcentaje de cumplimiento, esfuerzo extra y tiempo total. |
| **Mapa de calor** | Un mapa de 12 meses que muestra cada día que cumpliste. |
| **Hábitos a tu medida** | Elige nombre, descripción, ícono y color, los días de la semana y el tiempo estimado que te tomaria completar ese habito y así ver tus horas invertidas en este. |
| **Recordatorios** | Notificaciones locales a la hora que elijas. |
| **Categorías** | Organiza tus hábitos con categorías personalizadas.|
| **Personalización** | Tema oscuro, claro o del sistema, y elije cualquier color de acento para toda la interfaz. |
| **Diseño flexible** | Vista de lista o de mapa de calor, orden de habitos personalizado y el primer día de la semana que prefieras. |
| **Papelera y archivo** | Los hábitos eliminados pasan primero por la papelera, y los terminados se pueden archivar. |
| **Tus datos, portables** | Exporta e importa todo en JSON para pasar de un dispositivo a otro. |
| **Bienvenida** | Un recorrido corto para dejar todo listo en segundos. |

## Cómo funciona

Habitii sigue **Clean Architecture** con tres capas. La interfaz nunca habla directamente con la base de datos: observa flujos de datos y cada cambio sube de vuelta por sí solo.

<p align="center">
  <img src="assets/diagrams/architecture.svg" alt="Diagrama de arquitectura de Habitii" width="100%">
</p>

- **Presentación.** Pantallas en Jetpack Compose con MVVM. Cada ViewModel expone un `StateFlow` que la interfaz dibuja.
- **Dominio.** Kotlin puro: los modelos, los contratos de los repositorios y los casos de uso con las reglas de negocio, como contar el progreso o calcular una racha.
- **Datos.** Repositorios sobre una base de datos Room (SQLite) y Preferences DataStore. Los recordatorios se programan con `AlarmManager` de Android.
- **Inyección de dependencias.** Dagger Hilt conecta todas las capas.

### Qué pasa cuando marcas un hábito

<p align="center">
  <img src="assets/diagrams/habit-completion-flow.svg" alt="Flujo al completar un hábito" width="100%">
</p>

La escritura es una única transacción en la base de datos, así que el registro del hábito, su tiempo y su racha siempre se guardan juntos. Como la interfaz observa la base de datos, la lista se actualiza sola apenas termina la transacción.

## Tecnologías

| Área | Herramientas |
|---|---|
| Lenguaje | Kotlin |
| Interfaz | Jetpack Compose, Material 3, Navigation Compose con rutas type-safe |
| Arquitectura | Clean Architecture, MVVM |
| Asincronía | Kotlin Coroutines, Flow, StateFlow |
| Inyección de dependencias | Dagger Hilt |
| Almacenamiento | Room, Preferences DataStore |
| Notificaciones | AlarmManager, BroadcastReceivers |

## Diseño

Una interfaz oscura, con un color de acento por hábito. Gráficos propios, un selector de color y un flujo UX que mantienen cada pantalla ligera y rápida de usar.

## Estado

Habitii está en desarrollo activo y todo está sujeto a cambios, proximamente el MVP estará disponible en PlayStore.

---

<p align="center"><sub>Habitii · Tracker de hábitos para Android · By Tomil Labs</sub></p>
