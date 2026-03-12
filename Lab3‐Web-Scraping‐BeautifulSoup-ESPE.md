<html>
<body>
<!--StartFragment--><html><head></head><body><p>A continuación se presenta un <strong>laboratorio completo para el curso de OSINT</strong>, diseñado para <strong>docentes del Departamento de Ciencias de la Computación de la Universidad de las Fuerzas Armadas – ESPE</strong>, enfocado en <strong>Web Scraping con Python y BeautifulSoup para la recolección de información pública</strong> y la <strong>generación de datasets útiles para análisis de inteligencia</strong>.</p><p>Este laboratorio mantiene el mismo <strong>nivel técnico, profundidad metodológica y enfoque académico</strong> que el anterior.

Genere un PDF de nombre: Lab3-WebScraping-ApellidoNombre y súbalo a este repo como evidencia de su trabajo (actividad calificable): **Link repo:** [Lab3](https://www.dropbox.com/scl/fo/coq6ne2x1je5d6tmf3ggv/AEh9B7q5EJyj9_HOmAsxA7o?rlkey=cia2x5kozkf363bd6i2o9fxux&st=wmdzxomn&dl=0)

</p><hr><h1>Laboratorio OSINT</h1><h1>Web Scraping con BeautifulSoup</h1><h2>Caso práctico: análisis de información pública de la ESPE</h2><hr><h1>1. Contexto del laboratorio</h1><p>En los procesos modernos de <strong>Open Source Intelligence (OSINT)</strong>, gran parte de la información relevante se encuentra <strong>publicada en sitios web institucionales</strong>.</p><p>Sin embargo, esta información suele estar:</p><ul><li><p>dispersa en múltiples páginas</p></li><li><p>no estructurada</p></li><li><p>difícil de analizar manualmente</p></li></ul><p>Por esta razón, los analistas OSINT utilizan <strong>técnicas de Web Scraping</strong>, que permiten <strong>extraer automáticamente información pública desde páginas web</strong> para construir <strong>datasets analizables</strong>.</p><p>En este laboratorio se utilizará <strong>Python + BeautifulSoup</strong> para recolectar información pública disponible en el portal institucional de la <strong>Universidad de las Fuerzas Armadas – ESPE</strong>.</p><hr><h1>2. Objetivos del laboratorio</h1><p>Al finalizar este laboratorio los participantes serán capaces de:</p><ul><li><p>Comprender el concepto de <strong>Web Scraping en OSINT</strong></p></li><li><p>Analizar la <strong>estructura HTML de un sitio web</strong></p></li><li><p>Utilizar <strong>Python y BeautifulSoup</strong> para extraer información</p></li><li><p>Automatizar la <strong>recolección de datos públicos</strong></p></li><li><p>Construir <strong>datasets estructurados (CSV / JSON)</strong></p></li></ul><hr><h1>3. Conceptos fundamentales</h1><h2>3.1 Web Scraping</h2><p>El <strong>Web Scraping</strong> es una técnica que permite <strong>extraer automáticamente información desde páginas web</strong> mediante software.</p><p>Flujo típico:</p><pre><code>Página web → HTML → Parser → Extracción de datos → Dataset
</code></pre><hr><h2>3.2 HTML como fuente de datos</h2><p>Los sitios web están estructurados mediante <strong>HTML</strong>.</p><p>Ejemplo:</p><pre><code class="language-html">&lt;h2&gt;Departamento de Ciencias de la Computación&lt;/h2&gt;
&lt;p&gt;Información académica&lt;/p&gt;
&lt;a href="link"&gt;Más información&lt;/a&gt;
</code></pre><p>Un scraper identifica etiquetas como:</p><ul><li><p><code inline="">h1, h2, h3</code> → títulos</p></li><li><p><code inline="">p</code> → texto</p></li><li><p><code inline="">a</code> → enlaces</p></li><li><p><code inline="">table</code> → tablas</p></li><li><p><code inline="">div</code> → contenedores</p></li></ul><hr><h2>3.3 BeautifulSoup</h2><p>La librería <strong>BeautifulSoup</strong> permite:</p><ul><li><p>parsear HTML</p></li><li><p>navegar por la estructura del documento</p></li><li><p>localizar elementos específicos</p></li></ul><p>Ejemplo conceptual:</p><pre><code>HTML → BeautifulSoup → búsqueda de etiquetas → extracción
</code></pre><hr><h1>4. Escenario del laboratorio</h1><p>Este laboratorio puede ejecutarse en:</p><h3>Opción 1</h3><p><strong>Google Colab</strong></p><h3>Opción 2</h3><p><strong>Terminal de Kali Linux</strong></p><hr><h1>5. Preparación del entorno</h1><h2>5.1 Instalación en Kali Linux</h2><p>Actualizar sistema:</p><pre><code class="language-bash">sudo apt update
</code></pre><p>Instalar Python y pip:</p><pre><code class="language-bash">sudo apt install python3-pip
</code></pre><p>Instalar librerías necesarias:</p><pre><code class="language-bash">pip3 install requests
pip3 install beautifulsoup4
pip3 install pandas
</code></pre><hr><h2>5.2 Preparación en Google Colab</h2><p>En una celda ejecutar:</p><pre><code class="language-python">!pip install beautifulsoup4
!pip install requests
!pip install pandas
</code></pre><hr><h1>6. Exploración inicial del sitio web</h1><p>Seleccionaremos información pública del portal institucional.</p><p>Ejemplo:</p><pre><code>https://www.espe.edu.ec
</code></pre><hr><h2>6.1 Inspección del HTML</h2><p>En el navegador:</p><pre><code>Click derecho → Inspect / Inspeccionar
</code></pre><p>Esto permite identificar:</p><ul><li><p>etiquetas HTML</p></li><li><p>clases CSS</p></li><li><p>estructura del sitio</p></li></ul><hr><h1>7. Primer script de Web Scraping</h1><p>Crear archivo:</p><pre><code>scraper_espe.py
</code></pre><hr><h2>Código inicial</h2><pre><code class="language-python">import requests
from bs4 import BeautifulSoup

url = "https://www.espe.edu.ec"

response = requests.get(url)

soup = BeautifulSoup(response.text, "html.parser")

print(soup.title.text)
</code></pre><hr><h2>Resultado esperado</h2><pre><code>Universidad de las Fuerzas Armadas ESPE
</code></pre><p>Esto confirma que el parser funciona correctamente.</p><hr><h1>8. Extracción de enlaces institucionales</h1><p>Los enlaces (<code inline="">a</code>) suelen contener información relevante.</p><p>Ejecuta en Terminal de Kali y Google Colab, es posible el scraper reaccione diferente:</p><pre><code class="language-python">import requests
from bs4 import BeautifulSoup

url = "https://www.espe.edu.ec"

response = requests.get(url)

soup = BeautifulSoup(response.text, "html.parser")

links = soup.find_all("a")

for link in links:
    href = link.get("href")
    text = link.text.strip()

    if href:
        print(text, "→", href)

</code></pre><hr><h2>Resultado</h2><pre><code>Admisiones → /admisiones
Investigación → /investigacion
Noticias → /noticias
</code></pre><hr><h1>9. Filtrado de información relevante</h1><p>Para OSINT interesa extraer <strong>información específica</strong>.</p><p>Por ejemplo:</p><ul><li><p>noticias institucionales</p></li><li><p>eventos académicos</p></li><li><p>departamentos</p></li></ul><hr><h2>Extracción de titulares de noticias</h2><pre><code class="language-python">import requests
from bs4 import BeautifulSoup

url = "https://www.espe.edu.ec"

response = requests.get(url)

soup = BeautifulSoup(response.text, "html.parser")

titles = soup.find_all("h2")

for t in titles:
    print(t.text.strip())
</code></pre><hr><h1>10. Construcción de dataset</h1><p>Para análisis OSINT es necesario <strong>estructurar los datos</strong>.</p><p>Usaremos <strong>Pandas</strong>.</p><hr><h2>Script para crear dataset</h2><pre><code class="language-python">import requests
from bs4 import BeautifulSoup
import pandas as pd

url = "https://www.espe.edu.ec"

response = requests.get(url)

soup = BeautifulSoup(response.text, "html.parser")

data = []

links = soup.find_all("a")

for link in links:
    text = link.text.strip()
    href = link.get("href")

    if href:
        data.append({
            "texto": text,
            "enlace": href
        })

df = pd.DataFrame(data)

df.to_csv("dataset_espe_links.csv", index=False)

print(df.head())
</code></pre><hr><h1>11. Dataset generado</h1><p>Ejemplo:</p>
texto | enlace
-- | --
Admisiones | /admisiones
Investigación | /investigacion
Noticias | /noticias

<p>Archivo generado:</p><pre><code>dataset_espe_links.csv
</code></pre><hr><h1>12. Expansión del scraping (nivel OSINT)</h1><p>Un analista OSINT raramente se limita a una sola página.</p><p>Se puede realizar:</p><pre><code>Scraping multicapa
</code></pre><p>Ejemplo:</p><pre><code>Página principal
      ↓
Noticias
      ↓
Artículos individuales
</code></pre><hr><h2>Ejemplo conceptual</h2><pre><code class="language-python">noticias = "https://www.espe.edu.ec/noticias"
</code></pre><p>Scraping de:</p><ul><li><p>título</p></li><li><p>fecha</p></li><li><p>resumen</p></li><li><p>enlace</p></li></ul><hr><h1>13. Script OSINT más avanzado</h1><pre><code class="language-python">import requests
from bs4 import BeautifulSoup
import pandas as pd

url = "https://www.espe.edu.ec"

response = requests.get(url)

soup = BeautifulSoup(response.text, "html.parser")

data = []

for link in soup.find_all("a"):

    text = link.text.strip()
    href = link.get("href")

    if href and "espe" in href:

        data.append({
            "titulo": text,
            "url": href
        })

df = pd.DataFrame(data)

df.to_csv("espe_dataset_osint.csv", index=False)
</code></pre><hr><h1>14. Actividad práctica del laboratorio</h1><p>Cada participante debe:</p><p>1. Identificar <strong>una sección del sitio de la ESPE</strong></p><p>Ejemplos:</p><ul><li><p>investigación</p></li><li><p>noticias</p></li><li><p>eventos</p></li><li><p>departamentos</p></li></ul><hr><p>2. Analizar la estructura HTML</p><hr><p>3. Crear un script que extraiga:</p><ul><li><p>título</p></li><li><p>enlace</p></li><li><p>categoría</p></li></ul><hr><p>4. Generar dataset:</p><pre><code>dataset_espe_osint.csv
</code></pre><hr><h1>15. Análisis de los datos recolectados</h1><p>Los datasets generados pueden utilizarse para:</p><ul><li><p>análisis de tendencias</p></li><li><p>minería de información</p></li><li><p>monitoreo institucional</p></li><li><p>investigación OSINT</p></li></ul><p>Herramientas útiles:</p><ul><li><p>Python</p></li><li><p>PowerBI</p></li><li><p>Maltego</p></li><li><p>Gephi</p></li></ul><hr><h1>16. Riesgos y ética del Web Scraping</h1><p>El Web Scraping debe respetar:</p><h3>buenas prácticas</h3><p>* Solo información pública<br>* Respetar robots.txt<br>* Evitar sobrecargar servidores</p><hr><h3>riesgos potenciales</h3><ul><li><p>bloqueo de IP</p></li><li><p>problemas legales</p></li><li><p>extracción de datos sensibles</p></li></ul><hr><h1>17. Conclusión</h1><p>El <strong>Web Scraping con Python y BeautifulSoup</strong> constituye una de las habilidades fundamentales para los analistas OSINT.</p><p>Permite transformar <strong>grandes volúmenes de información pública no estructurada</strong> en <strong>datasets analizables</strong>, facilitando procesos de:</p><ul><li><p>inteligencia</p></li><li><p>análisis estratégico</p></li><li><p>monitoreo institucional</p></li><li><p>investigación académica</p></li></ul><p>En el contexto de la <strong>Universidad de las Fuerzas Armadas ESPE</strong>, estas técnicas permiten <strong>analizar información pública institucional de forma sistemática</strong>, constituyendo un primer paso hacia la <strong>automatización de la recolección de inteligencia abierta</strong>.</p><hr><p></strong>.</p></body></html><!--EndFragment-->
</body>
</html>