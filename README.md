# Mapa Mundial de Producción Científica con Folium

Este repositorio contiene una solución para visualizar la producción científica por país a partir de datos de **Scopus**. A través de un pipeline de procesamiento de datos, se extraen las afiliaciones de los artículos científicos, se identifican los países correspondientes y se genera un **mapa mundial interactivo** usando la librería [Folium](https://python-visualization.github.io/folium/).

## ¿Qué hace este proyecto?

1. **Carga datos** desde el dataset público `scopus-papers.csv` alojado en GitHub.
2. **Extrae los países** a partir de la columna `Affiliations` de cada artículo.
3. **Limpia y normaliza** los nombres de los países (por ejemplo, "United States" → "United States of America").
4. **Cuenta la frecuencia** con la que aparece cada país en las afiliaciones.
5. **Genera un mapa choropleth interactivo** (`files/map.html`) coloreado según la producción científica de cada país.
6. **Exporta los resultados** a `files/countries.csv` con el conteo por país.

## Archivos principales

| Archivo | Descripción |
|---|---|
| `homework/country_scientific_production.py` | Código principal con todo el pipeline de datos |
| `files/countries.csv` | CSV generado con el conteo de publicaciones por país |
| `files/map.html` | Mapa mundial interactivo generado con Folium |
| `tests/test_homework.py` | Pruebas automáticas de validación |

---

# Configuración en MacOS y Linux

Ejecute los siguientes comandos en el terminal:

```bash
python3 -m venv .venv
source .venv/bin/activate
source setup.sh
```

# Configuración en Windows

Ejecute los siguientes comandos en el terminal:

```bash
python3 -m venv .venv
.venv\Scripts\activate
setup
```

# Ejecución de pruebas

Ejecute el siguiente comando en el terminal:

```bash
pytest
```
