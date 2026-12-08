# Sesión 3 · El mundo en una tabla

> [!IMPORTANT]
> **¿Queréis el libro de Miller y Blair (2022) en el que se basan los apuntes, o hacer el TFM conmigo? Escribidme un correo a [andresgonzalez.rodriguez@usc.es](mailto:andresgonzalez.rodriguez@usc.es).**

Un repaso del modelo con una receta de cocina, la paradoja de Leontief con la tabla completa del INE y el modelo multirregional con la tabla FIGARO de Eurostat. Las aplicaciones son la huella de carbono de España, dónde se queda el valor de la inversión de EE. UU. en electrónica y la exposición de cada país a un corte del comercio con China.

## Archivos

- [`presentacion_sesion3.html`](presentacion_sesion3.html): presentación de la sesión (41 diapositivas). Descargadla y abridla en el navegador. Se pasa con las flechas del teclado y muchas diapositivas avanzan por pasos.
- [`apuntes_sesion3.pdf`](apuntes_sesion3.pdf): apuntes de la sesión, a partir de Miller y Blair (2022), capítulos 3, 6, 7, 10 y 13. El repaso en una receta, la paradoja de Leontief, la tabla y el modelo multirregional, desbordamientos y retroalimentación, por qué todo se calcula con la misma inversa, el modelo de Chenery y Moses, multiplicadores multirregionales, valor añadido, la huella de carbono paso a paso y extracción hipotética, con un ejemplo de juguete de dos sectores y tres países.
- [`enunciados_sesion3.pdf`](enunciados_sesion3.pdf): enunciados de los tres ejercicios.
- [`soluciones_sesion3.pdf`](soluciones_sesion3.pdf): soluciones explicadas paso a paso, con los resultados y las respuestas a los «para pensar».

### Ejercicios en Excel

| Ejercicio | Para hacer | Resuelto |
|---|---|---|
| 1. La paradoja de Leontief con la tabla del INE de 2022 (64 productos) | [`paradoja_leontief.xlsx`](paradoja_leontief.xlsx) | [`paradoja_leontief_resuelto.xlsx`](paradoja_leontief_resuelto.xlsx) |
| 2. La huella de carbono de España, FIGARO 2022 con 6 regiones × 5 sectores | [`huella_espana_6x5.xlsx`](huella_espana_6x5.xlsx) | [`huella_espana_6x5_resuelto.xlsx`](huella_espana_6x5_resuelto.xlsx) |
| 3. La inversión de EE. UU. en electrónica, FIGARO 2022 con 5 regiones × 5 sectores | [`ia_eeuu_5x5.xlsx`](ia_eeuu_5x5.xlsx) | [`ia_eeuu_5x5_resuelto.xlsx`](ia_eeuu_5x5_resuelto.xlsx) |

Los archivos para hacer traen el enunciado, los datos y las hojas preparadas, con las celdas de cálculo vacías y en amarillo. Los resueltos tienen todas las fórmulas. La matriz I − A se calcula con `M.UNIDAD(n)` menos A, la inversa con `MINVERSA` y los productos con `MMULT`.

### `huella_espana.jl`

Script de Julia que reproduce la cifra oficial de Eurostat de la huella de carbono de la demanda final española en 2022, por país emisor, con la tabla FIGARO completa (50 regiones × 64 ramas = 3.200 sectores), sin agregar.

1. Lee la tabla FIGARO y monta Z (consumos intermedios), la demanda final y la producción x.
2. Calcula A = Z / x, la inversa de Leontief L = (I − A)⁻¹ y la producción q = L f que necesita la demanda final española f.
3. Calcula las emisiones por euro producido de cada país y rama, c = E / x.
4. Suma h = c · q por país emisor y lo compara con la cifra oficial.

La réplica sale a −0,02 % de la cifra oficial (341.541 frente a 341.611 miles de toneladas de CO₂ equivalente).

**Cómo ejecutarlo**

```julia
using Pkg; Pkg.add(["CSV", "DataFrames"])   # solo la primera vez
```

```
julia huella_espana.jl
```

La primera vez descarga los datos en la carpeta `datos/`, junto al script (unos 50 MB). Después tarda unos segundos.

## Fuentes

- INE, Contabilidad Nacional Anual de España, Tablas Input-Output 2022: <https://ine.es/daco/daco42/cne24/cne_tio_22.xlsx>
- Eurostat, FIGARO, edición 2026, tablas industria por industria (CIRCABC).
- Eurostat, Greenhouse gas emission footprints (`env_ac_ghgfp`).
- Miller, R. E. y Blair, P. D. (2022). *Input-Output Analysis. Foundations and Extensions*, 3.ª ed. Cambridge University Press.
- Chen, W., Los, B., McCann, P., Ortega-Argilés, R., Thissen, M. y van Oort, F. (2018). «The continental divide? Economic exposure to Brexit in regions and countries on both sides of The Channel». *Papers in Regional Science*, 97(1), 25-54.
