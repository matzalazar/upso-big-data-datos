# upso-big-data-datos

Espejo de los datos usados en un trabajo práctico de la materia *Elementos de Aprendizaje de Máquina y Big Data*, sobre el alquiler temporario en la Ciudad de Buenos Aires.

Los archivos están adjuntos al release [`v1`](../../releases/tag/v1) y se descargan con una URL directa:

```
https://github.com/matzalazar/upso-big-data-datos/releases/download/v1/<archivo>
```

## Archivos

| Archivo | Carpeta local | Tamaño | SHA-256 |
|---|---|---|---|
| `listings.csv.gz` | `inside-airbnb_caba_2026-09/` | 18,1 MB | `c8db6461c06c0de3efbdda6821d6d28c9aef7dff3c6fde64ac4fd3661e15b78a` |
| `reviews.csv.gz` | `inside-airbnb_caba_2026-09/` | 129,0 MB | `a374d506af472af4ffbeb872160c94b49923bebb3e8b4731269ccb554ac97195` |
| `neighbourhoods.geojson` | `inside-airbnb_caba_2026-09/` | 0,5 MB | `6f95c7ffeb32859175e9d699932a67a1af8710f1508116a13c08735f6e62f0d7` |
| `re_index.csv` | `argentina-register_caba_2026q2/` | 0,6 MB | `073796411c36098927c1df977f2bfee4bb9acaba2a0017e0ea374d555ad0a4a9` |
| `expensas_proxy.csv` | `argentina-register_caba_2026q2/` | 1,3 KB | `478577c976c7d2d36ae774dd1e127d878ebde0c907ed4a17a413db2f88fbf202` |

## Fuentes y licencias

- **Inside Airbnb**: relevamiento de Buenos Aires publicado con fecha 23 de septiembre de 2026 (las publicaciones se relevaron entre el 25 y el 27) (`listings.csv.gz`, `reviews.csv.gz`, `neighbourhoods.geojson`). Fuente original: https://insideairbnb.com/get-the-data/. Licencia: Creative Commons Attribution 4.0 International (CC BY 4.0).
- **The Argentina Register**: series trimestrales del mercado inmobiliario porteño hasta el segundo trimestre de 2026 (`re_index.csv`) y estimación mensual de expensas (`expensas_proxy.csv`). Las series de `re_index.csv` se elaboraron a partir de datos del IDECBA (GCBA, base Argenprop), publicados bajo CC BY 2.5 AR, según indica la columna `source` de cada fila.

Los archivos se redistribuyen sin modificaciones.
