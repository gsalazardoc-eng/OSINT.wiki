A continuación se presenta un **laboratorio práctico de OSINT (45 minutos)** diseñado para docentes del Departamento de Ciencias de la Computación, enfocado únicamente en **Google Dorks avanzados, Shodan y análisis de correos institucionales**, utilizando como caso de estudio a la **Universidad de las Fuerzas Armadas ESPE**.

El laboratorio se plantea desde un enfoque **educativo y de análisis de exposición digital**, no de explotación.

Genere un PDF de nombre: Lab1-Dorks-ApellidoNombre y súbalo a este repo como evidencia de su trabajo (actividad calificable):
**Link repo:** [Lab1](https://www.dropbox.com/scl/fo/11qod7sm5w5gzmsn48kvt/AImfIELoyrBbCyCc9KEMtqg?rlkey=soud90x9cgkcp98azi3i5o0rw&st=6yekh24v&dl=0) 
                [Lab1-Lec](https://www.dropbox.com/scl/fo/11qod7sm5w5gzmsn48kvt/AImfIELoyrBbCyCc9KEMtqg?rlkey=yfwwksiqtaidylwfe77wfy6ev&st=6yekh24v&dl=0)


---

# Laboratorio OSINT (45 minutos)

## Radiografía OSINT de una universidad

### Caso: Universidad de las Fuerzas Armadas ESPE

## 1. Objetivo del laboratorio

Aplicar técnicas de **recolección de información en fuentes abiertas** para identificar información pública relacionada con una institución académica, incluyendo:

* Documentos institucionales
* Servicios visibles en Internet
* Correos institucionales expuestos
* Infraestructura digital pública

---

# 2. Duración

| Fase   | Actividad                                 | Tiempo |
| ------ | ----------------------------------------- | ------ |
| Fase 1 | Google Dorks avanzados                    | 20 min |
| Fase 2 | Reconocimiento con Shodan                 | 15 min |
| Fase 3 | Identificación de correos institucionales | 10 min |

---

# FASE 1 — Google Dorks avanzados (20 minutos)

El objetivo es identificar **información pública indexada en buscadores**.

### 1. Identificación del dominio institucional

Buscar:

```
site:espe.edu.ec
```

Preguntas:

* ¿Cuántos resultados aparecen?
* ¿Qué tipo de contenido predomina?

---

# 2. Identificación de documentos académicos

Buscar documentos institucionales:

```
site:espe.edu.ec filetype:pdf
```

Refinar búsqueda:

```
site:espe.edu.ec filetype:pdf trabajo de integración curricular
```

```
site:espe.edu.ec filetype:pdf investigación
```

```
site:espe.edu.ec filetype:pdf departamento de ciencias de la computación
```


Objetivo:

Identificar:

* Trabajos de integración curricular
* Información departamental
* Reglamentos
* Proyectos

---

# 3. Búsqueda de presentaciones académicas

```
site:espe.edu.ec filetype:ppt
```

```
site:espe.edu.ec filetype:pptx
```

Preguntas:

* ¿Qué tipo de presentaciones aparecen?
* ¿Se identifican docentes o grupos de investigación?
* ¿Cómo se buscaría documentos de extensión doc, docx y xls? Indique los documentos más relevantes que haya encontrado

---

# 4. Búsqueda de información institucional sensible (evaluación de exposición)

Buscar:

```
site:espe.edu.ec intitle:"index of"
```

```
site:espe.edu.ec intitle:"index of" "backup"
```

```
site:espe.edu.ec intitle:login
```

```
site:espe.edu.ec inurl:admin
```

Objetivo:

Identificar si existen:

* Paneles administrativos
* Directorios abiertos
* Sistemas institucionales visibles
* Responda: ¿Hubo algún directorio público sin protección?

---

# 5. Búsqueda de correos institucionales

```
site:espe.edu.ec "@espe.edu.ec"
```

También:

```
"@espe.edu.ec" -site:espe.edu.ec
```

Esto permite encontrar correos institucionales **mencionados en otros sitios web**.

---

# FASE 2 — Reconocimiento de infraestructura con Shodan (15 minutos)

Shodan permite identificar **dispositivos conectados a Internet y servicios expuestos**.

Acceder a:

[https://www.shodan.io/](https://www.shodan.io)

Crear cuenta Shodan académica (usar correo terminado .edu.ec)

En Buscar (search) poner:

```
espe.edu.ec
```

---

### Análisis de resultados

Identificar:

* Direcciones IP asociadas
* Puertos abiertos
* Tecnologías utilizadas
* Servidores web

Preguntas:

* ¿Qué servicios aparecen?
* ¿Hay servidores web visibles?
* ¿Qué software utilizan?

---

### Búsqueda por organización

```
org:"Universidad de las Fuerzas Armadas"
```

---

### Búsqueda por país

```
hostname:espe.edu.ec country:EC
```

### Shodan es un motor de búsqueda muy intrusivo, por ejemplo, puede ver cámaras IP sin seguridad (pruébelo solo por motivos de ciberseguridad)

```
title:"IP Camera"
```

```
port:554 has_screenshot:true
```

```
product:"GoAhead-Webs"
```

Objetivo:

Comprender cómo **una institución puede ser visible desde Internet**.

---

# FASE 3 — Análisis de correos institucionales (10 minutos)

Objetivo: identificar el **formato de correos institucionales**.

Buscar en Google:

```
"@espe.edu.ec"
```

Identificar patrones:

Ejemplos comunes en universidades:

```
nombre.apellido@espe.edu.ec
```

```
inicialapellido@espe.edu.ec
```

---

### Verificar perfiles académicos

Buscar:

```
site:linkedin.com "@espe.edu.ec"
```

```
site:github.com universidad de las fuerzas armadas ESPE
```

o

```
"Universidad de las Fuerzas Armadas ESPE" email
```

Objetivo:

Identificar:

* Docentes
* Investigadores
* Áreas académicas

---

# 4. Análisis final

Responder:

### Pregunta 1

¿Qué tipo de información institucional es visible públicamente?

---

### Pregunta 2

¿Qué valor tiene esta información para:

* investigadores
* estudiantes
* analistas OSINT?

---

### Pregunta 3

¿Qué implicaciones puede tener para la **ciberseguridad institucional**?

---

# 5. Conclusión

Este ejercicio demuestra que utilizando **herramientas OSINT accesibles y gratuitas** es posible identificar rápidamente:

* documentos académicos
* sistemas visibles
* infraestructura digital
* correos institucionales
* presencia digital institucional

Esto evidencia la importancia de:

* gestión de la información pública
* políticas de seguridad institucional
* conciencia sobre exposición digital.

---
