# Investigando el Artilecto

Código fuente del blog "Investigando el Artilecto", por Alvaro Barbero Jiménez.

## Licencia

Como regla general todos los contenidos de este repositorio se acogen a la licencia [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), exceptuando aquellos contenidos para los que se indique una licencia diferente.

![](https://creativecommons.org/wp-content/themes/vocabulary-theme/vocabulary/svg/cc/license_badges/big/by_nc_sa.svg)

Puedes utilizar el código fuente o los artículos, siempre sin fines comerciales, con referencia a este blog, y manteniendo condiciones similares en tus materiales derivados.

## Funcionamiento del repositorio

### Vista previa local

```sh
quarto preview --no-browser --host 127.0.0.1 --port 4242 --profile dev
```

### Generación de páginas HTML

```sh
./quarto render
```

El sitio se genera en `_site/index.html`.

### Edición

Cada entrada está en `p/<slug>/index.qmd` y tiene su propia carpeta `media/`.

La portada se genera desde `index.qmd` y la sección «Acerca de» se edita en `about/index.qmd`. La configuración está en `_quarto.yml` y el diseño en `styles.css`.
