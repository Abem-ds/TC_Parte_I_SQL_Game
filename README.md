
# 🔍 SQL Murder Mystery — Team Challenge

Resolución de un caso de asesinato aplicando conceptos básicos de **SQL** y manejo de modelos de datos relacionales.

Basado en el juego original creado por **Joon Park** y **Cathy He** → [SQL Murder Mystery](https://mystery.knightlab.com/)

---

## 🕵️ El caso

> **Ciudad:** SQL City  |  **Fecha del crimen:** 15 enero 2018  |  **Tipo:** Homicidio

Un asesinato ha sacudido SQL City. Armados únicamente con una base de datos relacional y consultas SQL, seguimos la pista desde la escena del crimen hasta los testigos, pasando por registros de gimnasio, matrículas y redes sociales — hasta cerrar el caso.

---

## 🗺️ Proceso de investigación

La resolución se divide en **5 fases**:

| Fase | Descripción |
|---|---|
| 1️⃣ Escena del crimen | Recuperar el informe del homicidio en `crime_scene_report` |
| 2️⃣ Testigos | Localizar a los dos testigos usando `person` |
| 3️⃣ Declaraciones | Extraer sus pistas clave desde `interview` |
| 4️⃣ Identificar al asesino | Cruzar registros de `get_fit_now_check_in` y `drivers_license` |
| 5️⃣ La mente criminal | Interrogar al asesino y rastrear al verdadero cerebro |

---

## 🧩 Modelo de datos

| Tabla | Descripción |
|---|---|
| `crime_scene_report` | Informes oficiales de crímenes |
| `person` | Registro de habitantes de SQL City |
| `interview` | Declaraciones de testigos y sospechosos |
| `drivers_license` | Carnés de conducir (descripción física + vehículo) |
| `get_fit_now_member` | Miembros del gimnasio Get Fit Now |
| `get_fit_now_check_in` | Registros de entrada/salida al gimnasio |
| `facebook_event_checkin` | Asistencia a eventos sociales |
| `income` | Datos de ingresos por persona |

---

## 📁 Estructura del repositorio

```
📁 sql-murder-mystery/
├── 📓 SQL_Murder_Mystery.ipynb
└── 📄 README.md
```

---

## 🛠️ Tecnologías utilizadas

- Python 
- SQLite
- Jupyter Notebook
- SQL — `SELECT`, `WHERE`, `JOIN`, `LIKE`, `GROUP BY`, subconsultas

---

## 👥 Equipo T003

| Nombre | GitHub |
|---|---|
| Pablo | @pmoranmacho-hue |
| Lucía | @lucia-adreina-vetrano |
| Nil | @NilCoronado |
| Enrique | @Enrique-Algarra |
| Ana Belén | @Abem-ds |

---

## 🔗 Referencias

- [SQL Murder Mystery — Web interactiva](https://mystery.knightlab.com/)
- [Repositorio original del juego](https://github.com/NUKnightLab/sql-mysteries)

---

> *El caso está cerrado. Pero en SQL City, nada es lo que parece.* 🕵️
  
