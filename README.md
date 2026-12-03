<div align="center">

# 📊 LockReminder Dashboard

**Panel web para visualizar las lecturas de LockReminder.**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express%205-000000?style=flat-square&logo=express&logoColor=white)
![EJS](https://img.shields.io/badge/EJS-B4CA65?style=flat-square&logo=ejs&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white)

</div>

Dashboard construido con **Express**, **EJS** y **AdminLTE** que consume la API de [LockReminder](https://github.com/elias12vr/LockReminder) y muestra las lecturas del sensor ESP32 en tarjetas, tablas y gráficos.

## ✨ Características

- Tarjetas con el total de registros y el conteo por categoría (`Lejos`, `Intermedio`, `Cerca`).
- Tabla con distancia, nombre y fecha, ordenable por columnas.
- Buscador por nombre o fecha.
- Filtros por categoría desde la barra lateral.
- Paginación de 10 registros por página.
- Gráfico de dona con la distribución de distancias.
- Gráficos de tendencia por categoría.
- Actualización automática cada **60 segundos**.
- Botón para alternar el tema de la barra superior y el menú lateral.
- Animaciones de entrada con Anime.js.

## 🧱 Stack

- **Express 5** + **EJS**
- **AdminLTE 3** y **Bootstrap** para la interfaz
- **Chart.js** para las gráficas
- **Axios** para consultar la API
- **Anime.js** para las animaciones

## ⚙️ Configuración

El panel consulta la API desde `public/js/dashboard.js`:

```js
const response = await axios.get('https://lockreminder.onrender.com/ver');
```

Cambia esa URL por la de tu instancia de LockReminder. La API debe permitir CORS (la versión incluida en el repositorio ya lo hace).

Se espera un array de registros con este formato:

```json
[
  {
    "id": "abc123",
    "distancia": "Cerca",
    "nombre": "ESP32-01",
    "fecha": "2026-12-02T20:00:00Z"
  }
]
```

Las categorías deben llamarse exactamente `Lejos`, `Intermedio` y `Cerca` para que los filtros y las gráficas funcionen.

## 🚀 Instalación

```bash
git clone https://github.com/elias12vr/LockReminder_Dashboard.git
cd LockReminder_Dashboard
npm install
node server.js
```

Abre `http://localhost:3000`. El puerto se puede cambiar con la variable de entorno `PORT`.

## 📁 Estructura

```text
.
├── public/
│   ├── css/styles.css
│   └── js/dashboard.js
├── views/
│   └── index.ejs
├── package.json
└── server.js
```

## 📝 Notas

- No hay paso de compilación: AdminLTE, Chart.js, Axios y Anime.js se cargan desde CDN.
- Si la API está en un servicio gratuito que se suspende por inactividad, la primera carga puede tardar o mostrar un error; pulsa **Refrescar**.
- El panel solo lee datos: las altas se hacen desde la API o desde el dispositivo.

---

<div align="center">
  <sub>Hecho por <a href="https://github.com/elias12vr">elias12vr</a></sub>
</div>
