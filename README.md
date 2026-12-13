# RepositorioCodigo — David Vicente Hernández

Scripts y pipelines de análisis de datos aplicados al fútbol. Desarrollados durante el Máster en Big Data e Inteligencia Artificial Aplicado al Deporte (Unisport Management School) y el curso Objetivo Analista de Datos 360.

## Tecnologías

Python · Streamlit · Docker · Power BI · pandas · matplotlib · seaborn · mplsoccer · statsbombpy · scikit-learn · Playwright · NumPy · SciPy · PostgreSQL (Neon) · SQLAlchemy

---

## Proyectos

### Match Report — Pipeline Completo

19 scripts que generan un informe de partido completo a partir de datos de WhoScored: scraping, cálculo de xT, redes de pases, mapa de tiros, bloque defensivo, momentum, rendimiento de portero y estadísticas individuales.

| | |
|---|---|
| ![Red de pases](assets/match_report_pass_network.png) | ![Mapa xT](assets/match_report_xT_pass_map.png) |
| ![Mapa de tiros](assets/match_report_mapa_tiros.png) | ![Momentum xT](assets/match_report_momentum.png) |

---

### Match Report Ofensivo

9 scripts especializados en la fase ofensiva: secuencias de posesión larga, switches de flanco, zonas de recepción, dominio posicional y conexiones entre jugadores.

| | |
|---|---|
| ![Top 3 conexiones](assets/ofensivo_top3_conexiones.png) | ![Secuencia de gol](assets/ofensivo_secuencia_gol.png) |

---

### Match Report Defensivo

9 scripts para el análisis defensivo: zonas de pérdida y recuperación, transiciones defensivas, duelos, red defensiva y ocasiones concedidas.

| | |
|---|---|
| ![Red defensiva](assets/defensivo_red_defensiva.png) | ![Mapa de duelos](assets/defensivo_mapa_duelos.png) |

---

### Informe Alta Participación Real Betis

Pipeline completo de datos de jugadores: limpieza, exploración, contextualización por minutos jugados y modelo ML de predicción de participación. Dashboard interactivo en Power BI.

| | |
|---|---|
| <a href="https://app.powerbi.com/view?r=eyJrIjoiZDMyZDc1NWItYjkxMC00OTViLWFlYjYtZDk1YThlNGY2MDkxIiwidCI6IjMxNTI1NWE3LTk2NDMtNDYyYy04MGRkLTRjODk1NTgwZDg0NSIsImMiOjh9" target="_blank"><img src="assets/powerbi_jugadores_1.png" alt="Dashboard jugadores 1"></a> | <a href="https://app.powerbi.com/view?r=eyJrIjoiZDMyZDc1NWItYjkxMC00OTViLWFlYjYtZDk1YThlNGY2MDkxIiwidCI6IjMxNTI1NWE3LTk2NDMtNDYyYy04MGRkLTRjODk1NTgwZDg0NSIsImMiOjh9" target="_blank"><img src="assets/powerbi_jugadores_2.png" alt="Dashboard jugadores 2"></a> |

> 🔗 <a href="https://app.powerbi.com/view?r=eyJrIjoiZDMyZDc1NWItYjkxMC00OTViLWFlYjYtZDk1YThlNGY2MDkxIiwidCI6IjMxNTI1NWE3LTk2NDMtNDYyYy04MGRkLTRjODk1NTgwZDg0NSIsImMiOjh9" target="_blank">Ver informe completo</a>

---

### Informe Defensas Sub-23 Eurocopa 2024

Pipeline con datos open-data de StatsBomb: generación de métricas, filtro sub-23, enriquecimiento con edad via API y análisis estadístico descriptivo. Dashboard interactivo en Power BI.

| | |
|---|---|
| <a href="https://app.powerbi.com/view?r=eyJrIjoiY2MzYjQyNDUtZDQ0Zi00YmRhLTllODctOWQwZDU4MjFiM2RjIiwidCI6IjMxNTI1NWE3LTk2NDMtNDYyYy04MGRkLTRjODk1NTgwZDg0NSIsImMiOjh9" target="_blank"><img src="assets/powerbi_defensas_1.png" alt="Dashboard defensas 1"></a> | <a href="https://app.powerbi.com/view?r=eyJrIjoiY2MzYjQyNDUtZDQ0Zi00YmRhLTllODctOWQwZDU4MjFiM2RjIiwidCI6IjMxNTI1NWE3LTk2NDMtNDYyYy04MGRkLTRjODk1NTgwZDg0NSIsImMiOjh9" target="_blank"><img src="assets/powerbi_defensas_2.png" alt="Dashboard defensas 2"></a> |

> 🔗 <a href="https://app.powerbi.com/view?r=eyJrIjoiY2MzYjQyNDUtZDQ0Zi00YmRhLTllODctOWQwZDU4MjFiM2RjIiwidCI6IjMxNTI1NWE3LTk2NDMtNDYyYy04MGRkLTRjODk1NTgwZDg0NSIsImMiOjh9" target="_blank">Ver informe completo</a>

---

### Scouting Dashboard Segunda División

Análisis de la posición de extremo en Segunda División española: extracción de métricas vía Sofascore API y pipeline de tres scripts (limpieza, contextualización y filtrado por muestra, clasificación por perfiles). Cada extremo recibe tres notas de 0 a 100 —regateador, finalizador y creador— construidas como índices de percentiles con pesos declarados que suman 100, más un sello de seguridad en el pase. Dashboard Streamlit con radares de seis ejes por perfil, comparativa entre jugadores y explicación en pantalla de cómo se calcula cada nota. **Cierra en un apartado de recomendaciones**: ocho extremos con su informe, cuatro elegidos por nivel y cuatro por estar infravalorados respecto a lo que rinden. Desplegado en Streamlit Community Cloud.

| | |
|---|---|
| ![Resumen general por perfil](assets/scouting_2026_08_resumen.png) | ![Análisis individual: radar por perfil, nota y sello](assets/scouting_2026_08_individual.png) |
| ![Comparativa entre jugadores](assets/scouting_2026_08_comparativa.png) | ![Estadísticas del jugador: valor bruto y por 90](assets/scouting_2026_08_estadisticas.png) |
| ![Recomendaciones: los mejores de la categoría y las oportunidades](assets/scouting_2026_08_recomendaciones.png) | ![Informe del jugador en modal](assets/scouting_2026_08_informe.png) |

> 🔗 <a href="https://davidvh-scouting.streamlit.app" target="_blank">Ver dashboard en vivo</a> · <a href="https://github.com/daviher079/scouting-dashboard-extremos" target="_blank">Código en su repositorio</a>

---

### Análisis de Rival Euro 2024

App de Streamlit para preparar un partido contra una selección de la Euro 2024. Los eventos de StatsBomb pasan por un pipeline que calcula las métricas de cada jugador y se sirven desde una base de datos PostgreSQL en la nube (Neon). Tres secciones: **Rival** (por dónde ataca en el último tercio, desde dónde tira y dónde presiona y recupera), **Scout** (cinco preguntas sobre sus jugadores, con el valor por 90 y el percentil contra los titulares de toda la Euro) y **Presión** (cuánto cae su acierto en el pase cuando le aprietan y en qué zonas pierde el balón). Desplegada en Streamlit Community Cloud.

| | |
|---|---|
| ![Rival: último tercio, mapa de tiros y presión](assets/euro2024_rival.png) | ![Scout: ¿quién nos puede hacer gol?](assets/euro2024_scout.png) |
| ![Presión: pases con y sin presión y zonas de pérdida](assets/euro2024_presion.png) | |

> 🔗 <a href="https://euro2024-estudio-rival.streamlit.app/" target="_blank">Ver app en vivo</a> · <a href="https://github.com/daviher079/euro2024-analisis-rival" target="_blank">Código en su repositorio</a>

---

### Gestión de un Club de Fútbol Base (Power BI)

Espacio privado de gestión para un club de base con dos equipos (juvenil y senior) y 47 jugadores. Cinco tablas en Google Sheets conectadas a Power BI en un modelo en estrella, 12 medidas DAX y cuatro páginas: **Inicio**, **Finanzas** (recaudado, pendiente de cobro y cuota por minuto jugado), **Deportiva** (filtro por equipo y jugador, contribución goleadora y botón de marcadores tabla ↔ dispersión) y **Lesiones** (mapa del cuerpo con Synoptic Panel). Actualización programada desde Google Sheets. **La imagen es la del San Lorenzo; los jugadores y todos los datos son inventados.**

| | |
|---|---|
| <a href="https://app.powerbi.com/view?r=eyJrIjoiZTg0YjFhYjUtNmE5OC00ZmQ4LTk4ZGEtZmNmYzU1OGYxM2JjIiwidCI6IjMxNTI1NWE3LTk2NDMtNDYyYy04MGRkLTRjODk1NTgwZDg0NSIsImMiOjh9" target="_blank"><img src="assets/powerbi_club_inicio.png" alt="Inicio"></a> | <a href="https://app.powerbi.com/view?r=eyJrIjoiZTg0YjFhYjUtNmE5OC00ZmQ4LTk4ZGEtZmNmYzU1OGYxM2JjIiwidCI6IjMxNTI1NWE3LTk2NDMtNDYyYy04MGRkLTRjODk1NTgwZDg0NSIsImMiOjh9" target="_blank"><img src="assets/powerbi_club_finanzas.png" alt="Finanzas"></a> |
| <a href="https://app.powerbi.com/view?r=eyJrIjoiZTg0YjFhYjUtNmE5OC00ZmQ4LTk4ZGEtZmNmYzU1OGYxM2JjIiwidCI6IjMxNTI1NWE3LTk2NDMtNDYyYy04MGRkLTRjODk1NTgwZDg0NSIsImMiOjh9" target="_blank"><img src="assets/powerbi_club_deportiva.png" alt="Deportiva"></a> | <a href="https://app.powerbi.com/view?r=eyJrIjoiZTg0YjFhYjUtNmE5OC00ZmQ4LTk4ZGEtZmNmYzU1OGYxM2JjIiwidCI6IjMxNTI1NWE3LTk2NDMtNDYyYy04MGRkLTRjODk1NTgwZDg0NSIsImMiOjh9" target="_blank"><img src="assets/powerbi_club_lesiones.png" alt="Lesiones"></a> |

> 🔗 <a href="https://app.powerbi.com/view?r=eyJrIjoiZTg0YjFhYjUtNmE5OC00ZmQ4LTk4ZGEtZmNmYzU1OGYxM2JjIiwidCI6IjMxNTI1NWE3LTk2NDMtNDYyYy04MGRkLTRjODk1NTgwZDg0NSIsImMiOjh9" target="_blank">Ver informe completo</a>

---

## Fuentes de datos

StatsBomb Open Data · WhoScored · Sofascore API · Understat · FBref · football-data.org API
