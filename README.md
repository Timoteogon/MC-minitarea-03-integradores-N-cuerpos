# Minitarea 3: integradores simplécticos del problema de los N cuerpos

Minitarea 3 de Mecánica Celeste (2026-2), Universidad de Antioquia, profesor Jorge I. Zuluaga. Autor: Mateo Chavarria Gonzalez.

Se integra la órbita de Júpiter alrededor del Sol con tres métodos de diferencias finitas vistos en clase: Euler, Euler-Cromer y Delambre-Verlet. Se comparan las órbitas y se revisa cómo se comporta la energía total en cada uno.

## Qué hace

1. Consulta a JPL Horizons el vector de estado del Sol y de Júpiter respecto al baricentro, el 27 de agosto de 2026.
2. Calcula el periodo de Júpiter aproximando su órbita como circular, y con él fija la duración de la simulación (dos órbitas, unos 25 años, con paso de 5 días).
3. Integra el sistema Sol-Júpiter dejando que los dos cuerpos se muevan, con una función por método.
4. Grafica la órbita de Júpiter respecto al Sol y el error relativo de la energía total para cada método.
5. Prueba si reducir el paso de Euler a 1 día arregla su error.

## Resultado

| Método | Error relativo de la energía |
|---|---|
| Euler | crece sin parar, ~14 % tras dos órbitas |
| Euler-Cromer | acotado, del orden de 10⁻⁴ |
| Delambre-Verlet | acotado, del orden de 10⁻⁶ |

Con un paso de 1 día el error de Euler baja a ~3.5 %, pero sigue creciendo con el tiempo: es un problema del método y no de resolución.

## Contenido

| Archivo | Qué es |
|---|---|
| `Integradores_simplecticos_del_problema_de_los_N_cuerpos.ipynb` | Notebook de la minitarea. |
| `LICENSE` | Licencia MIT. |

## Cómo correrlo

Se escribió y corrió en Google Colab. Abre el notebook y ejecuta las celdas en orden; la primera instala `pymcel`. Necesita conexión a internet para consultar Horizons. NumPy y Matplotlib ya vienen en Colab.

## Fuentes

- **pymcel**, la librería del curso, para las constantes y la consulta a Horizons.
- **JPL Horizons** (NASA/JPL), para los vectores de estado iniciales.
- Métodos y notación de la Clase 8 del curso (prof. Zuluaga).

## Uso de IA

El código fue revisado y el profesor lo evaluó como parte del curso.

## Licencia

MIT, © 2026 Mateo C. Gonzalez. Ver [`LICENSE`](LICENSE).
