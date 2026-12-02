# BUSVIADUCT

Plataforma personal para registrar, visualizar y analizar viajes en autobús. Proyecto independiente inspirado en la idea de llevar un historial de viajes, con una interfaz propia.

## Funcionalidades actuales

- Dashboard con kilómetros, viajes, tiempo a bordo y operadores.
- Registro manual de viajes y vehículos.
- Historial con búsqueda y eliminación de trayectos.
- Mapa personal con Leaflet y OpenStreetMap.
- Estadísticas por operador y destino.
- Resumen anual tipo BUS WRAPPED.
- Importación experimental de archivos GTFS estáticos (.zip).
- Copia de seguridad e importación/exportación JSON.
- Guardado local en el navegador mediante `localStorage`.

## Cómo probarlo

Abre `index.html` en un navegador moderno. Se necesita conexión a internet para cargar Leaflet, JSZip, las fuentes y los mapas.

### Publicarlo con GitHub Pages

1. Entra en **Settings → Pages**.
2. En **Build and deployment**, selecciona **Deploy from a branch**.
3. Elige la rama `main` y la carpeta `/(root)`.
4. Guarda los cambios y espera a que GitHub publique la web.

## Catálogo oficial

El [Punto de Acceso Nacional (NAP)](https://nap.transportes.gob.es/ConjuntoDato/List) publica el catálogo de datos de transporte de España. Algunos conjuntos requieren iniciar sesión para descargar el ZIP aunque su licencia indique uso gratuito. BUSVIADUCT no almacena credenciales: descarga los archivos desde el NAP y cárgalos desde la sección «Catálogo GTFS».

## Tecnologías

- HTML, CSS y JavaScript sin framework.
- [Leaflet](https://leafletjs.com/) y teselas de [OpenStreetMap](https://www.openstreetmap.org/).
- [JSZip](https://stuk.github.io/jszip/) para leer archivos GTFS ZIP.

## Limitaciones de esta primera versión

- Los viajes se registran manualmente; GTFS no demuestra que hayas realizado un trayecto.
- El importador GTFS solo muestra un recuento básico de rutas, paradas y expediciones.
- El mapa une las coordenadas de origen y destino con una línea recta; todavía no representa el recorrido real por carretera ni procesa `shapes.txt`.
- Los datos se guardan en el navegador y no se sincronizan entre dispositivos.
- No hay cuentas de usuario ni backend.

## Próximas mejoras previstas

- Procesamiento completo de GTFS y geometrías `shapes.txt`.
- Catálogo de operadores y servicios.
- Detección asistida de trayectos y edición de viajes.
- Estadísticas ampliadas, filtros y mapas de mayor precisión.
- Sincronización segura de datos.

## Licencia

MIT. BUSVIADUCT es un proyecto personal independiente y no está afiliado a Viaduct ni a operadores de transporte.
