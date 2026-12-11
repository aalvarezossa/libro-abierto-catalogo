# Bitácora — Libro Abierto (Semana 3 · Día 1)

## MiniReto 1: Estantería digital — modelo de datos y generador

### 1. Por qué el ISBN se guarda como texto (string) y no como número (number)

    Los ISBN de 13 dígitos (como "9789584295125") son identificadores, no cantidades sobre las que se sumen o promedien valores.
    En JavaScript, Number.MAX_SAFE_INTEGER es 9007199254740991 (16 dígitos), pero guardar códigos como números puede provocar pérdida de precisión en enteros grandes, eliminación accidental de ceros a la izquierda en otros códigos o confusión semántica al operar matemáticamente.
    Como cadena de texto (string), se preserva intacta la secuencia de dígitos y se puede comparar lexicográficamente o con localeCompare.


### 2. Verificación de unicidad de ISBN (n = 10.000)


#### 2.1 Consultas que hará la red de bibliotecas

    Por título: (Indica si devuelve uno o varios libros y por qué.)
    Por autor: (Indica si devuelve uno o varios libros y por qué.)
    Por ISBN: (Indica si devuelve uno o varios libros y por qué.)

    #### Evidencia de ejecución (n = 10.000)

    Total de libros generados: 10000
    Rango de años: 1900 a 2026
    Total de préstamos en la muestra generada: 2486683
    Comprobación de unicidad: se registró cada ISBN en un Set (isbnsVistos) y se verificó isbnsVistos.has(isbn) antes de agregar el libro al catálogo, evitando duplicados entre los 10.000 registros.


#### 2.2 Consultas previstas para la red de bibliotecas

    Por título: puede devolver uno o varios libros (o null si no existe); en esta primera versión buscarPorTitulo retorna el primer libro coincidente con el título exacto normalizado.
    Por autor: devuelve varios libros (todos los títulos asociados al autor buscado, o un arreglo vacío si no hay coincidencias).
    Por ISBN: identifica un ejemplar o edición específica; devuelve uno en catálogos sin duplicados, aunque en el MiniReto 4 se contemplan copias repetidas en distintas sedes.

## MiniReto 2: Buscar sin orden — búsqueda lineal

### 1. Por qué buscarPorAutor recorre el catálogo completo

    Un mismo autor puede tener varios libros registrados en distintas posiciones del arreglo.
    Si nos detuviéramos en la primera coincidencia, perderíamos el resto de obras del autor. Por eso buscarPorAutor evalúa todos los elementos (n comparaciones).


### 2. Cuándo la búsqueda lineal es la única opción posible

    Cuando el arreglo no está ordenado por el campo consultado (como título, autor o palabra clave) y no se va a ordenar previamente.
    Cuando se buscan coincidencias parciales (como buscarPorPalabra, que revisa si el título contiene una subcadena) o múltiples resultados dispersos en la estructura.


### 3. Traza de "Delirio" en la muestra de 8 libros

| Paso | Índice (i) | Título evaluado | Coincide con "delirio" | Comparaciones acumuladas |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 0 | Cien años de soledad | No | 1 |
| 2 | 1 | La vorágine | No | 2 |
| 3 | 2 | El olvido que seremos | No | 3 |
| 4 | 3 | Delirio | Sí (retorna y corta el ciclo) | 4 |

### 4. Comparaciones de buscarPorTitulo (mejor, medio, peor caso y Big O)

| Tamaño (n) | Primero — Mejor caso $O(1)$ | Medio — Caso intermedio | Último — Peor caso $O(n)$ | No existe — Peor caso $O(n)$ |
| :--- | :--- | :--- | :--- | :--- |
| 100 | 1 | 12 | 3 | 100 |
| 1.000 | 1 | 193 | 71 | 1.000 |
| 10.000 | 1 | 161 | 58 | 10.000 |

    Mejor caso $O(1)$: el libro está en el índice 0; toma 1 comparación sin importar el tamaño del catálogo.
    Caso promedio: cuando el libro existe y su posición es uniforme, suele requerir alrededor de $n / 2$ comparaciones (crece linealmente, $O(n)$).
    Peor caso $O(n)$: el libro está al final o no existe, por lo que se revisan los n elementos.

## MiniReto 3: Buscar en orden — búsqueda binaria

### 1. Traza sobre la muestra de 8 libros ordenada por ISBN

Arreglo ordenado por ISBN (`0` a `7`):
- `0`: `9789584264879` (*Rosario Tijeras*)
- `1`: `9789584270344` (*El olvido que seremos*)
- `2`: `9789584276049` (*La casa de las dos palmas*)
- `3`: `9789584295125` (*Cien años de soledad*)
- `4`: `9789587047462` (*Delirio*)
- `5`: `9789587434477` (*Satanás*)
- `6`: `9789588886121` (*La vorágine*)
- `7`: `9789588948485` (*Los ejércitos*)

#### Caso A: ISBN existente (`9789584270344` — *"El olvido que seremos"*)

| Paso | `inicio` | `fin` | `medio` | ISBN en `medio` | Comparación con `9789584270344` | Siguiente acción |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `0` | `7` | `3` | `9789584295125` | `actual > objetivo` | `fin = medio - 1` (`fin = 2`) |
| 2 | `0` | `2` | `1` | `9789584270344` | `actual === objetivo` | Encontrado en índice `1` (2 comparaciones; igual en iterativa y recursiva) |

#### Caso B: ISBN inexistente (`9789999999999`)

| Paso | `inicio` | `fin` | `medio` | ISBN en `medio` | Comparación con `9789999999999` | Siguiente acción |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `0` | `7` | `3` | `9789584295125` | `actual < objetivo` | `inicio = medio + 1` (`inicio = 4`) |
| 2 | `4` | `7` | `5` | `9789587434477` | `actual < objetivo` | `inicio = medio + 1` (`inicio = 6`) |
| 3 | `6` | `7` | `6` | `9789588886121` | `actual < objetivo` | `inicio = medio + 1` (`inicio = 7`) |
| 4 | `7` | `7` | `7` | `9789588948485` | `actual < objetivo` | `inicio = medio + 1` (`inicio = 8`) → `inicio > fin`, retorna `null` (4 comparaciones) |

### 2. Comparación búsqueda lineal vs. búsqueda binaria (`Math.log2`)

| Tamaño (`n`) | Comparaciones lineal (corrida) | Comparaciones binaria (corrida) | `Math.log2(n)` | Máximo teórico de pasos |
| :--- | :--- | :--- | :--- | :--- |
| `1.000` | `579` | `10` | `9.97` | `10` |
| `10.000` | `579` | `14` | `13.29` | `14` |
| `1.000.000` | `269014` | `20` | `19.93` | `20` |

- Con `1.000.000` de elementos, la búsqueda binaria realizó **20 comparaciones** (nunca supera 20), mientras que la búsqueda lineal requirió `269014` en la prueba y puede llegar a `1.000.000` en el peor caso $O(n)$.
- Tanto la versión iterativa como la recursiva obtuvieron los mismos resultados y conteos en las pruebas.

### 3. Demostración de qué pasa en un catálogo sin ordenar

- Al ejecutar búsqueda binaria sobre `muestraLibros` **sin ordenar** buscando `9789587434477` (que sí existe en la muestra), el algoritmo devolvió `{ libro: null, comparaciones: 3 }`.
- Esto ocurre porque la búsqueda binaria decide descartar la mitad izquierda o derecha asumiendo orden ascendente; al no estar ordenado el arreglo, puede descartar el segmento donde realmente está el ISBN y reportar que no existe.