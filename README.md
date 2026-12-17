Mapa interactivo de **restaurantes con Estrella Michelin** y **hoteles de lujo** en España. El proyecto combina una interfaz web estática con Google Maps, datos en JSON y scripts de Python para la extracción y geocodificación de la información.

![Vista previa del mapa](Captura%20de%20pantalla%202026-01-02%20a%20las%2023.01.12.png)

---

## ✨ Características

- 🗺️ Mapa interactivo centrado en España con marcadores por categoría.
- ⭐ Filtros por estrellas Michelin: 1, 2 y 3 estrellas.
- 🏨 Visualización de hoteles de lujo y hoteles de 5 estrellas.
- 🌍 Interfaz multiidioma: **castellano (ES)**, **euskera (EU)** e **inglés (EN)**.
- 📍 Filtro por comunidad autónoma.
- 🪟 Ventanas de información con nombre, ciudad, provincia, dirección, código postal, teléfono y web.
- 🔗 Parámetro `lang` en la URL para conservar el idioma seleccionado.
- 🧭 Ajuste automático del zoom a los marcadores visibles.
- 🧩 Separación visual de marcadores cercanos en Madrid, Barcelona y San Sebastián.
- 🧹 Detección de hoteles duplicados y aviso de registros sin coordenadas.
- 📱 Diseño responsive para escritorio y dispositivos móviles.
- 🐍 Scripts de Python para generar y geocodificar los datos.

---

## 🚀 Demo

Puedes abrir el proyecto desde GitHub Pages o ejecutarlo en local:

```bash
git clone https://github.com/jsersan/michelin-stars.git
cd michelin-stars
python3 -m http.server 8000
```

Después, abre:

```text
http://localhost:8000
```

> **Importante:** no abras `index.html` haciendo doble clic. Los navegadores bloquean `fetch()` sobre archivos locales (`file://`), por lo que los JSON no se cargarán. Usa siempre un servidor HTTP local.

---

## 🔑 Configuración de Google Maps

El archivo `index.html` incluye un marcador de posición para la clave de API:

```html

```

Sustituye `APIKEY` por tu clave:

```html

```

### Pasos recomendados

1. Entra en [Google Cloud Console](https://console.cloud.google.com/).
2. Crea un proyecto o selecciona uno existente.
3. Activa **Maps JavaScript API**.
4. Genera una clave de API.
5. Restringe la clave por referrer HTTP para evitar usos no autorizados.
6. Sustituye `APIKEY` en `index.html`.

> ⚠️ No subas claves de API reales al repositorio. Para producción, considera usar variables de entorno, un proxy backend o restricciones estrictas por dominio.

---

## 🧱 Tecnologías utilizadas

| Capa | Tecnología |
|---|---|
| Interfaz | HTML5, CSS3 |
| Lógica del mapa | JavaScript (Vanilla JS) |
| Mapas | Google Maps JavaScript API |
| Datos | JSON |
| Extracción y geocodificación | Python 3 |
| Geocodificación | Nominatim / OpenStreetMap |
| Scraping y peticiones HTTP | Requests, BeautifulSoup |

No se utilizan frameworks de frontend ni sistemas de build. El proyecto funciona como sitio estático.

---

## 📁 Estructura del proyecto

```text
michelin-stars/
├── index.html                  # Página principal y carga de Google Maps
├── verificar_datos.html        # Herramienta visual de comprobación de datos
├── css/
│   └── styles.css              # Estilos de la interfaz, leyenda y ventanas
├── scripts/
│   └── app.js                  # Lógica del mapa, filtros, i18n y marcadores
├── img/                        # Recursos gráficos
├── michelin_espana.json        # Datos de restaurantes con Estrella Michelin
├── hoteles_espana.json         # Datos de hoteles de lujo
├── getStarsCompleto.py         # Generación/ejemplo del JSON de restaurantes
├── getGPS-sites.py             # Geocodificación de restaurantes con Nominatim
├── datos.txt                   # Datos auxiliares de entrada
├── Michelin.txt                # Listado auxiliar de restaurantes
└── README.md
```

---

## 🗂️ Formato de los datos

### Restaurantes

El archivo `michelin_espana.json` contiene un objeto con una propiedad `restaurantes`:

```json
{
  "guia": "España 2025",
  "total_restaurantes_con_estrella": 291,
  "restaurantes": [
    {
      "nombre": "DiverXO",
      "estrellas": 3,
      "ciudad": "Madrid",
      "provincia": "Madrid",
      "direccion": "Calle de Padre Damián, 23",
      "cp": "28036",
      "telefono": "+34 915 70 07 66",
      "web": "https://www.diverxo.com/",
      "latitud": 40.4667,
      "longitud": -3.6894,
      "novedad": "Mantiene"
    }
  ]
}
```

### Hoteles

El archivo `hoteles_espana.json` sigue una estructura equivalente:

```json
{
  "hoteles": [
    {
      "nombre": "Hotel de ejemplo",
      "estrellas": 5,
      "ciudad": "Madrid",
      "provincia": "Madrid",
      "direccion": "Calle de ejemplo, 1",
      "cp": "28001",
      "telefono": "+34 900 000 000",
      "web": "https://ejemplo.com",
      "latitud": 40.4168,
      "longitud": -3.7038
    }
  ]
}
```

### Campos utilizados por el frontend

| Campo | Tipo | Uso |
|---|---|---|
| `nombre` | string | Título del marcador y de la ventana |
| `estrellas` | number | Filtro por categoría |
| `ciudad` | string | Provincia/municipio y filtro por comunidad |
| `provincia` | string | Información adicional |
| `direccion` | string | Dirección mostrada |
| `cp` | string | Código postal |
| `telefono` | string | Teléfono de contacto |
| `web` | string | Enlace a la web oficial |
| `latitud` | number/string | Posición del marcador |
| `longitud` | number/string | Posición del marcador |
| `novedad` | string | Indica si es nuevo o mantiene la estrella |

---

## 🖥️ Uso de la interfaz

1. Selecciona una categoría en la leyenda:
   - Restaurantes: 1, 2 o 3 estrellas Michelin.
   - Hoteles: 5 estrellas.
2. Pulsa sobre un marcador para ver su información.
3. Usa el selector de comunidad autónoma para filtrar los resultados.
4. Cambia el idioma con los botones **ES | EU | EN**.
5. Comparte la URL con el parámetro de idioma, por ejemplo:

```text
https://tu-dominio.com/?lang=en
```

Valores admitidos: `es`, `eu` y `en`.

---

## 🐍 Scripts de Python

### Requisitos

- Python 3.9 o superior.
- `pip`.

Instala las dependencias:

```bash
python3 -m pip install requests beautifulsoup4
```

### `getStarsCompleto.py`

Genera un archivo JSON de restaurantes a partir de listas semilla y coordenadas predefinidas. Sirve como ejemplo de generación de datos y no debe considerarse una fuente oficial completa.

```bash
python3 getStarsCompleto.py
```

Salida esperada:

```text
michelin_espana_291_completo.json
```

> Este script utiliza datos de ejemplo y coordenadas aproximadas. Para producción, sustitúyelo por una fuente verificada y actualizada.

### `getGPS-sites.py`

Geocodifica una lista de restaurantes de una estrella mediante **Nominatim** y genera `michelin_1_estrella.json`.

```bash
python3 getGPS-sites.py
```

Características del script:

- Realiza una petición por restaurante.
- Usa la ciudad como fallback si falla la búsqueda por nombre.
- Espera 1 segundo entre peticiones para respetar la política de uso de Nominatim.
- Incluye un `User-Agent` identificativo.
- Guarda las coordenadas con seis decimales.

> Revisa la [política de uso de Nominatim](https://operations.osmfoundation.org/policies/nominatim/) antes de ejecutarlo de forma masiva.

---

## 🔄 Flujo de trabajo de los datos

```text
Fuentes / listados
        │
        ▼
getStarsCompleto.py  ──►  JSON de restaurantes
        │
        ▼
getGPS-sites.py      ──►  Geocodificación con Nominatim
        │
        ▼
michelin_espana.json / hoteles_espana.json
        │
        ▼
scripts/app.js  ──►  Google Maps + filtros + i18n
```

---

## 🧪 Verificación de datos

El archivo `verificar_datos.html` permite revisar visualmente los registros y detectar posibles problemas:

- Hoteles sin coordenadas.
- Registros duplicados.
- Ciudades no reconocidas.
- Datos incompletos.

Abre la herramienta desde el servidor local:

```text
http://localhost:8000/verificar_datos.html
```

---

## 🌐 Despliegue en GitHub Pages

1. Sube el proyecto a GitHub.
2. Entra en **Settings → Pages**.
3. Selecciona la rama `main` y la carpeta raíz `/`.
4. Guarda los cambios.
5. Accede a la URL generada por GitHub Pages.
6. Añade esa URL a las restricciones de tu clave de Google Maps.

El proyecto no necesita compilación ni backend.

---

## 🛠️ Personalización

### Añadir una comunidad autónoma

Edita los arrays `COMUNIDADES`, `KOMUNITATE_AUTONOMOK` y `AUTONOMOUS_COMMUNITIES` en `scripts/app.js`. Mantén el mismo orden en los tres para que la traducción funcione correctamente.

### Añadir una ciudad al filtro

Amplía el objeto `mapaComunidades` dentro de `extraerComunidad()` en `scripts/app.js`.

### Cambiar los colores o la leyenda

Modifica `css/styles.css`. La leyenda se genera dinámicamente desde `colocarLeyenda()` en `scripts/app.js`.

### Añadir nuevos marcadores

Incluye los nuevos registros en el JSON correspondiente y asegúrate de que `latitud` y `longitud` sean valores numéricos válidos.

---

## 🧭 Solución de problemas

| Problema | Causa probable | Solución |
|---|---|---|
| El mapa no aparece | Falta la clave de Google Maps | Sustituye `APIKEY` en `index.html` |
| Error `Failed to fetch` | Se abrió el HTML con `file://` | Usa `python3 -m http.server` |
| Los restaurantes no se muestran | JSON mal formado o ruta incorrecta | Valida el JSON y revisa la consola |
| Un marcador aparece en el lugar equivocado | Coordenadas incorrectas | Corrige `latitud` y `longitud` |
| El filtro de comunidad no encuentra resultados | Ciudad no incluida en `mapaComunidades` | Añade la ciudad al mapeo |
| Google Maps muestra `ApiNotActivatedMapError` | La API no está activada | Activa Maps JavaScript API |
| Google Maps muestra `RefererNotAllowedMapError` | Restricción de referrer | Añade el dominio en Google Cloud |

---

## ✅ Buenas prácticas

- No publiques claves de API en el repositorio.
- Valida los JSON antes de desplegar.
- Comprueba que las coordenadas estén dentro de los límites de España.
- Revisa duplicados por nombre y ciudad.
- Respeta las condiciones de uso de Google Maps y Nominatim.
- Mantén separados los datos de ejemplo y los datos de producción.

---

## 🗺️ Roadmap

- [ ] Migrar los marcadores a `AdvancedMarkerElement`.
- [ ] Añadir clustering real con `MarkerClusterer`.
- [ ] Incorporar búsqueda por nombre.
- [ ] Añadir filtros por provincia y tipo de cocina.
- [ ] Guardar favoritos en `localStorage`.
- [ ] Incluir enlaces a Google Maps y Google Routes.
- [ ] Añadir tests para la carga y validación de JSON.
- [ ] Externalizar la clave de API mediante variables de entorno.
- [ ] Añadir un archivo `LICENSE`.
- [ ] Incorporar datos actualizados de hoteles y restaurantes.

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas:

1. Haz un fork del repositorio.
2. Crea una rama:

```bash
git checkout -b feature/nueva-funcionalidad
```

3. Realiza los cambios y prueba el proyecto en local.
4. Haz commit:

```bash
git commit -m "feat: añade nueva funcionalidad"
```

5. Sube la rama:

```bash
git push origin feature/nueva-funcionalidad
```

6. Abre un Pull Request describiendo los cambios.

Para correcciones de datos, indica la fuente y adjunta el enlace o la referencia que justifique el cambio.

---

## 📄 Licencia

Este repositorio no incluye actualmente un archivo de licencia. Si deseas reutilizar el código, contacta con el autor o añade una licencia adecuada, como MIT, GPL-3.0 o Apache-2.0.

Los nombres, marcas y datos asociados a la **Guía Michelin** pertenecen a sus respectivos titulares. Este proyecto tiene fines educativos y demostrativos.

---

## 👤 Autor

**jsersan**

- GitHub: [@jsersan](https://github.com/jsersan)
- Repositorio: [jsersan/michelin-stars](https://github.com/jsersan/michelin-stars)

---

## ⭐ Apoya el proyecto

Si este proyecto te resulta útil, considera darle una estrella en GitHub. También puedes abrir una issue para reportar errores o proponer mejoras.

---

Hecho con ❤️ para los amantes de la gastronomía y los mapas.
