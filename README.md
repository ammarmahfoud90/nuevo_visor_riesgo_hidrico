# Visor de riesgo hídrico por departamento (Chaco)

Visor web del riesgo hídrico de 19 departamentos de la provincia del Chaco, en cuatro niveles: severo, alto, moderado y leve. Al abrir carga General Belgrano, que es el departamento más liviano. Los demás se eligen en el selector, y los más grandes tardan unos segundos en cargar.

**Ver el visor:** https://nuevo-visor-riesgo-hidrico.vercel.app/

Para abrir directamente otro departamento, se agrega su nombre al link, por ejemplo: https://nuevo-visor-riesgo-hidrico.vercel.app/?depto=san_lorenzo

## Autoría

Desarrollado por Ammar Mahfoud en 2025, como parte de sus tareas en la Administración Provincial del Agua (APA) del Chaco.

## Datos

- `departamentos/`: un archivo GeoJSON por departamento, con el nivel de riesgo en el campo `R_HID_1` y el nombre del departamento en `N_DPTO`.

El mapa usa Leaflet y el mapa base de OpenStreetMap.
