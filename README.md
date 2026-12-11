# Libro Abierto — Catálogo v0.1

Motor de búsqueda para el catálogo unificado de cinco bibliotecas comunitarias del Valle de Aburrá (10.000 libros de prueba), desarrollado en JavaScript como parte de Algoritmia 2 (Semana 3 · Día 1).

## Estructura del proyecto

libro-abierto-catalogo/
├── src/
│   ├── busqueda.js
│   ├── explorar.js
│   ├── generador.js
│   └── muestra.js
├── bitacora.md
└── README.md

## Avance — MiniReto 2 (Búsqueda lineal)

    Implementación de buscarPorTitulo, buscarPorAutor y buscarPorPalabra en src/busqueda.js usando ciclos for y normalización de texto (sin usar .find(), .filter(), .indexOf() ni .includes() sobre arreglos).
    Pruebas de comparaciones y traza de "Delirio" integradas en src/explorar.js.

## Avance — MiniReto 3 (Búsqueda binaria)

    Ordenamiento por ISBN mediante ordenarPorIsbn usando localeCompare.
    Implementación de búsqueda binaria iterativa (buscarPorIsbn) y recursiva (buscarPorIsbnRecursivo) en src/busqueda.js.
    Pruebas de trazas, comparación lineal vs. binaria (1.000, 10.000 y 1.000.000 elementos) y demostración de fallo en datos sin ordenar en src/explorar.js.