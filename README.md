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

## Avance - MiniReto 4: Libro Abierto v0.1 — el buscador

    Copias repetidas de ISBN y primeraPosicionIsbn

    Al insertar copias con el mismo ISBN y ordenar por ISBN, quedan contiguas.
    primeraPosicionIsbn ajusta fin = medio - 1 al encontrar una coincidencia para localizar la primera ocurrencia, y luego avanza hacia la derecha para contar todas las copias disponibles en las sedes.


###    Tabla de decisión de algoritmos

| Tipo de consulta | ¿Datos ordenados por ese campo? | Algoritmo elegido | Complejidad temporal | Justificación |
| :--- | :--- | :--- | :--- | :--- |
| Título exacto (titulo) | No | Búsqueda lineal con retorno temprano | $O(n)$ peor caso / $O(1)$ mejor caso | El catálogo no está ordenado por título; corta al hallar la primera coincidencia. |
| Autor (autor) | No | Búsqueda lineal exhaustiva | $O(n)$ | Un autor puede tener múltiples libros; debe revisar todo el catálogo. |
| Palabra en título (palabra) | No | Búsqueda lineal con verificación de subcadena | $O(n)$ | Requiere inspeccionar el texto del título de cada libro. |
| ISBN (isbn) | Sí (copia ordenada por ISBN) | Búsqueda binaria iterativa | $O(\log_2 n)$ | Reduce el rango a la mitad en cada paso sobre una clave ordenada única. |
| ISBN con copias (isbn-copias) | Sí (copia ordenada por ISBN) | Búsqueda binaria de primera ocurrencia + recorrido derecho | $O(\log_2 n + k)$ | Ubica el inicio del bloque de copias en tiempo logarítmico y cuenta las k copias contiguas. |

## Avance — MiniReto 4 (Libro Abierto v0.1)

    Módulo integrador src/catalogo.js que genera 10.000 libros (con soporte opcional de copias repetidas de ISBN), ordena una copia por ISBN y expone consultas por título, autor, palabra, ISBN y conteo de copias (primeraPosicionIsbn).

## Avance — MiniReto 5 (Bubble Sort)

    Implementación de porAnio y bubbleSort en src/ordenamiento.js sobre copia del arreglo ([...arreglo]), con contadores de comparaciones e intercambios y optimización de salida temprana.
    Traza de las dos primeras pasadas sobre la muestra y mediciones con 1.000 libros en estados aleatorio, ordenado e invertido.

## Avance — MiniReto 6 (Selection Sort e Insertion Sort)

    Implementación de selectionSort e insertionSort en src/ordenamiento.js con conteo de comparaciones e intercambios.
    Incorporación de casiOrdenado(n, cambios) en src/generador.js para simular catálogos ordenados con novedades recién agregadas.
    Trazas y comparativa experimental con 2.000 libros en cuatro estados (aleatorio, ordenado, invertido y casi ordenado).

## Avance — MiniReto 7 (Comparadores múltiples y estabilidad)

    Implementación de comparadores porAutor, porTitulo, porAutorYTitulo (con localeCompare y sensitivity: "base"), porPrestamosDesc y el combinador invertir(comparar) en src/ordenamiento.js.
    Verificación experimental de estabilidad entre Bubble Sort, Selection Sort e Insertion Sort, documentada con traza en bitacora.md.

## Avance — MiniReto 8 (Libro Abierto v0.2 — Laboratorio de ordenamiento)

    Módulo src/ordenamiento.js con bubbleSort (con salida temprana), selectionSort e insertionSort, comparadores (porAnio, porAutor, porTitulo, porAutorYTitulo, porPrestamosDesc) y el combinador invertir.
    Laboratorio de rendimiento en src/laboratorio.js que evalúa tamaños 500, 1.000, 2.000 y 4.000 en cuatro estados (aleatorio, ordenado, invertido, casi_ordenado), verifica el orden automáticamente y compara contra sort.


### Cómo ejecutar el laboratorio (v0.2)

node src/laboratorio.js

## Avance — MiniReto 9 (Merge Sort)

    Implementación recursiva de mezclar y mergeSort en src/ordenamiento.js sobre copia del arreglo, sin mutar la entrada y conservando estabilidad (<= 0).
    Verificación de complejidad $O(n \log n)$ frente a $n \cdot \log_2(n)$ hasta 100.000 libros y trazas documentadas en bitacora.md.

## Avance — MiniReto 10 (Quick Sort y pivote)

    Implementación de quickSort (partición de Lomuto en el lugar) y quickSortAleatorio en src/ordenamiento.js.
    Demostración del peor caso $O(n^2)$ con pivote fijo en datos ordenados frente a pivote aleatorio y tabla comparativa con Merge Sort en bitacora.md.

## Avance — MiniReto 11 (Top-K de préstamos y autocompletar)

    Implementación de topPrestados (basado en mergeSort) y topPrestadosSeleccion ($O(k \cdot n)$) en src/ordenamiento.js, comparando k = 10 y k = 5.000 sobre 10.000 libros.
    Implementación de primeraPosicionPrefijo y autocompletar ($O(\log n + k)$) en src/busqueda.js sobre el catálogo ordenado por título.

## Libro Abierto v1.0 — Producto final
Catálogo unificado de búsqueda y ordenamiento para la red de bibliotecas comunitarias del Valle de Aburrá, construido en JavaScript con algoritmos propios (búsqueda lineal, búsqueda binaria, Bubble Sort, Selection Sort, Insertion Sort, Merge Sort y Quick Sort).

### Cómo ejecutar

node src/catalogo.js
node src/laboratorio.js
node src/explorar.js