# space_app_orbit

Planificación de rutas **Contact Graph Routing (CGR)** para constelaciones de satélites LEO: un motor en C y
dos demos web en 3D con CesiumJS.

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CesiumJS](https://img.shields.io/badge/CesiumJS-6CADDF?style=for-the-badge&logo=cesium&logoColor=white)

## Descripción

En órbita baja (LEO) los enlaces entre satélites y estaciones solo existen durante ventanas de contacto cortas.
CGR modela la red como un grafo temporal de contactos y busca la ruta que respeta esas ventanas y llega antes
(mínima ETA). Este repositorio, desarrollado durante un hackathon, contiene:

- **`ra/`**: implementación en C del CGR (Dijkstra temporal, K rutas alternativas estilo Yen) con dos
  heurísticas ligeras: consumo de capacidad de los contactos usados y penalización EWMA por enlace.
- **`index.html`**: demo 3D de una constelación con enlaces entre satélites (ISL), cálculo de ruta CGR y
  métricas en tiempo real.
- **`demov3/index.html`**: versión ampliada que compara Dijkstra clásico, CGR clásico, CGR con consumo + EWMA
  y un modo experimental, con rutas alternativas K-Yen y ventanas de contacto planificadas.

## Características

**Motor CGR (C)**
- Grafo temporal de contactos con ventana `[t_start, t_end)`, retardo OWLT, tasa, tiempo de *setup* y
  capacidad residual.
- Ruta de mínima ETA entre un nodo origen y uno destino, más K alternativas.
- Aprendizaje ligero opcional en varios ciclos: `--consume` y `--learn-ewma --alpha A --lambda L`.
- Descarga del plan de contactos desde un dataset SODA de data.nasa.gov con libcurl (proveedor seleccionable
  con una macro en `include/nasa_api.h`).
- Ficheros CSV de ejemplo en `ra/data/`.

**Demos web (CesiumJS)**
- Constelación configurable (número de satélites, altitud, velocidad de simulación).
- Enlaces ISL dibujados sobre el globo y ruta calculada resaltada.
- Paneles de métricas, contactos previstos y estado de la red DTN.
- Comparativa de algoritmos en `demov3`.

## Estructura del proyecto

```
.
├── index.html          # Demo CGR + ISL (CesiumJS)
├── demov3/index.html   # Demo "CGR Enhanced" con comparativa de algoritmos
└── ra/                 # Motor CGR en C
    ├── Makefile
    ├── README.md       # Explicación detallada del algoritmo y de los flags
    ├── data/           # contacts.csv, contacts_realistic.csv, nodes.csv
    ├── include/        # cgr.h, contact.h, csv.h, heap.h, leo_metrics.h, nasa_api.h
    └── src/            # api_main.c, cgr.c, csv.c, heap.c, leo_metrics.c, nasa_api.c, main.c, cgr_live.c
```

## Compilación y uso del motor CGR

Requiere un compilador de C17 y la biblioteca de desarrollo de libcurl (por ejemplo `libcurl4-openssl-dev`).

```sh
cd ra
make            # genera ./cgr_api
make debug      # build con AddressSanitizer y UBSan
make fclean     # limpia objetos y binario
```

Ejemplo con el dataset SODA (sustituye el identificador y el token por los tuyos):

```sh
./cgr_api --dataset abcd-1234 --app-token TU_TOKEN \
  --src 100 --dst 200 --t0 0 --bytes 5e7 --k 3 --cycles 1

# Varios ciclos con aprendizaje ligero
./cgr_api --dataset abcd-1234 --app-token TU_TOKEN \
  --src 100 --dst 200 --t0 0 --bytes 5e7 --k 3 \
  --cycles 30 --tick 10 --consume --learn-ewma --alpha 0.2 --lambda 1.0
```

`src/main.c` (lectura de un CSV local con `--contacts`) y `src/cgr_live.c` son puntos de entrada alternativos
que no compila el Makefile. Consulta [`ra/README.md`](ra/README.md) para el detalle del algoritmo.

## Demos web

Son páginas estáticas que cargan CesiumJS 1.95 desde su CDN. Basta con abrir `index.html` o `demov3/index.html`
en el navegador, o servir la carpeta:

```sh
python3 -m http.server 8000
# http://localhost:8000/ y http://localhost:8000/demov3/
```

## Autor

Ariel Arcos — [@0xARCOS](https://github.com/0xARCOS)
