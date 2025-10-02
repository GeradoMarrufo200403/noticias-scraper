# Bitácora Técnica - Scraper de Noticias

## 1. Sitio elegido
- **Sitio:** BBC Mundo
- **Razón de elección:**  
  Se eligió BBC Mundo porque su estructura HTML es estable y consistente, lo que facilita la extracción de información. Además, ofrece noticias recientes de interés internacional, lo que permite obtener datos variados y relevantes para pruebas de scraping y análisis.

---

## 2. Flujo de Adquisición de Datos

El proceso de adquisición de datos se realizó en varias fases:

1. **Descubrimiento de enlaces (`discover_links`)**  
   - Se extraen enlaces de noticias desde la página principal del sitio seleccionado.  
   - Solo se consideran URLs que pertenecen al mismo dominio y se filtran enlaces repetidos o a secciones de video/audio/live.  
   - Se puede limitar la cantidad de URLs a explorar mediante el parámetro `--limit`.

2. **Extracción de artículos (`parse_article`)**  
   - Para cada enlace, se obtienen los siguientes campos:  
     - `titulo`: título de la noticia.  
     - `autor`: autor(es) de la noticia, si están disponibles.  
     - `fecha`: fecha de publicación en formato ISO 8601.  
     - `snippet`: resumen o descripción breve de la noticia.  
     - `url`: enlace completo de la noticia.  
   - Se generan IDs únicos por noticia usando un hash corto del URL.

3. **Guardado de datos (`save_jsonl`)**  
   - Todos los registros extraídos se guardan en formato **JSON Lines** en `data/raw/noticias.jsonl`.  
   - Este formato permite almacenar cada noticia como un registro independiente, facilitando futuras lecturas y análisis.

4. **Perfilado de calidad de datos (`write_profile_md`)**  
   - Se genera un informe en `reports/perfilado.md` con métricas de calidad:  
     - Número total de registros.  
     - Valores nulos por campo.  
     - Duplicados por ID y URL.  
     - Consistencia en formato de fechas y validez de URLs.

---

## 3. Construcción del Scraper

- **Lenguaje:** Python 3.10  
- **Librerías principales:**  
  - `requests` → para obtener el contenido HTML de cada página.  
  - `BeautifulSoup4` → para parsear y extraer los elementos HTML deseados.  
  - `tqdm` → para mostrar una barra de progreso durante la extracción.  
  - `dateutil.parser` → para parsear fechas en distintos formatos a ISO 8601.  
  - `validators` → para validar URLs extraídas.  

- **Lógica del scraper:**  
  1. Inicializa una sesión de requests.  
  2. Descubre enlaces de noticias en la página principal del sitio seleccionado.  
  3. Para cada URL válida, extrae metadatos y genera un registro estructurado.  
  4. Guarda todos los registros en un archivo JSON Lines y genera un informe de perfilado de calidad.  

---

## 4. Problemas encontrados

- Inicialmente, la función `extract_meta` producía el error:  
  `TypeError: Tag.find() got multiple values for argument 'name'`  
  - Se solucionó ajustando la forma en que se pasan los atributos a `soup.find()`.  
- Diferencias en la estructura HTML entre distintos sitios de noticias, lo que requiere ajustar heurísticas para título, autor y fecha.  
- Limitación de URLs a scrapear para evitar bloqueos temporales del servidor y mantener la ejecución eficiente.  

---

## 5. Entregables

1. **Código del scraper:** `src/main.py`  
2. **Registros capturados:** `data/raw/noticias.jsonl`  
3. **Data Contract (YAML):** `contracts/data_contract.yml`  
4. **Perfilado de calidad de datos:** `reports/perfilado.md`  
5. **Bitácora Técnica / documentación:** `README.md`  

---

**Instrucciones para ejecutar el scraper:**  

```bash
# Activar el ambiente conda
conda activate noticias

# Ejecutar scraper para BBC Mundo
python src/main.py --source bbc --limit 20 --output data/raw/noticias.jsonl --profile reports/perfilado.md
 
