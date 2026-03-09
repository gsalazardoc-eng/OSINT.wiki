A continuación se presenta un **laboratorio práctico de acceso a la DarkWeb y DeepWeb** diseñado para docentes del Departamento de Ciencias de la Computación.

El laboratorio tiene un enfoque **académico, técnico y controlado**, orientado a **comprender cómo los analistas OSINT acceden a fuentes no indexadas en la Deep Web y a servicios .onion en la Dark Web**.
El ejercicio **no busca explorar contenido ilegal**, sino **entender la arquitectura, herramientas y metodología de investigación OSINT en redes anónimas**.

Genere un PDF de nombre: Lab2-DeepWeb-ApellidoNombre y súbalo a este repo como evidencia de su trabajo (actividad calificable):
**Link repo:** [Lab2](https://www.dropbox.com/scl/fo/79vfjw6yh9mq2o0yogia0/ABY4jnM7ydhB6RQPqnMm-bA?rlkey=b7bkvipye31bs9gf9g2r6xh39&st=wellmb3n&dl=0)


---

# Laboratorio DeepWeb/DarkWeb (60-90 minutos)
## 1. Objetivo del laboratorio

Al finalizar este laboratorio los participantes serán capaces de:

* Comprender la diferencia entre **Surface Web, Deep Web y Dark Web**
* Identificar **fuentes OSINT disponibles en redes anónimas**
* Utilizar **herramientas automatizadas de descubrimiento de servicios .onion**
* Navegar de forma segura en la **red Tor mediante Whonix**
* Comprender **riesgos de OPSEC al investigar en la Dark Web**


---

# 2. Duración

| Fase   | Actividad                                 | Tiempo |
| ------ | ----------------------------------------- | ------ |
| Fase 1 | Comprobación de instalación Herramientas  | 5 min |
| Fase 2 | DarkDump                                  | 35 min |
| Fase 3 | DarkWeb con Ahmia                         | 45 min |

---

# 2. Conceptos previos

### Surface Web

Parte de Internet indexada por motores de búsqueda tradicionales como Google o Bing.

### Deep Web

Contenido **no indexado por buscadores**, pero accesible mediante autenticación o enlaces directos.

Ejemplos:

* Bases de datos académicas
* Sistemas institucionales
* Intranets
* Repositorios privados

### Dark Web

Subconjunto de la Deep Web accesible mediante **redes de anonimización** como:

* Tor
* I2P
* Freenet

En Tor, los servicios se identifican mediante dominios:

```
.onion
```

---

# 3. Escenario del laboratorio

Se utilizará un entorno virtual completamente aislado.

Arquitectura:

```
Host (Windows/Linux/Mac)
│
├── VirtualBox
│
├── Kali Linux VM
│      └── OSINT Automation (DarkDump)
│
└── Whonix VM
       ├── Whonix Gateway
       └── Whonix Workstation
              └── Navegación Tor + Ahmia
```

Flujo del laboratorio:

```
1. Descubrimiento automático de sitios .onion
   ↓
2. Recolección de direcciones onion con DarkDump
   ↓
3. Navegación segura con Whonix
   ↓
4. Búsqueda OSINT con Ahmia
```

---

# 4. Preparación del entorno

## 4.1 Instalación de VirtualBox

Descargar:

[VirtualBox](https://www.virtualbox.org/wiki/Downloads)

Instalar también:

```
VirtualBox Extension Pack
```

---

## 4.2 Crear máquina virtual Kali Linux

Descargar Kali (Virtual Machine - VirtualBox):

[https://www.kali.org/get-kali/](https://www.kali.org/get-kali/)

Configuración recomendada:

```
RAM: 4 GB
CPU: 2
Disco: 40 GB
Red: NAT
```

Iniciar Kali y actualizar (sugerido):

```
sudo apt update
sudo apt upgrade -y
```

---

## 4.3 Crear máquinas virtuales Whonix

Descargar Whonix:

[https://www.whonix.org/wiki/VirtualBox](https://www.whonix.org/wiki/VirtualBox)

Importar las dos VMs:

```
Whonix-Gateway
Whonix-Workstation
```

Orden de arranque:

```
1 Whonix-Gateway
2 Whonix-Workstation
```

Arquitectura de anonimización:

```
Workstation → Gateway → Tor Network
```

Esto evita filtración de IP real.

---

# 5. Parte 1 — Descubrimiento de servicios .onion con DarkDump

## 5.1 Clonar DarkDump en Kali Linux

Instalar la herramienta de entornos virtuales si no la tiene: 
```
sudo apt install python3-venv -y
```

```
cd ~
git clone https://github.com/josh0xA/darkdump.git
```

Entrar al directorio:

```
cd darkdump
```

Crear el entorno virtual (venv) y activarlo

```
python3 -m venv venv
```

```
source venv/bin/activate
```

---

## 5.2 Instalar dependencias

Instalar requerimientos:

```
pip install -r requirements.txt
```

---

## 5.3 Ejecutar DarkDump

Ejecutar:

```
python3 darkdump.py
```

Aparecerá el menú:

```
1 - Search the darkweb
2 - Search and save results
3 - Exit
```

Seleccionar:

```
1
```

Ejemplo de búsqueda:

```
bitcoin
```

---

## 5.4 Resultado esperado

El programa devuelve servicios onion relacionados.

Ejemplo:

```
Result 1:
Title: Bitcoin Market
URL: http://xxxxxxxxxxxx.onion

Result 2:
Title: Cryptocurrency Forum
URL: http://xxxxxxxxxxxx.onion
```

Guardar algunos dominios `.onion`.


Cómo salir y volver a entrar:
* Para salir: Simplemente se escribe deactivate.
* Para volver a usarlo: Siempre se debe entrar a la carpeta y ejecutar, antes de lanzar el script.
source venv/bin/activate

---

# 6. Parte 2 — Navegación segura con Whonix

**Nunca acceder a .onion desde el navegador normal.**

---

## 6.1 Iniciar Whonix

Encender:

```
Whonix Gateway
```

Luego:

```
Whonix Workstation
```

---

## 6.2 Verificar conexión Tor

En Workstation abrir:

```
Tor Browser
```

Debería aparecer:

```
Connected to Tor
```

---

# 7. Parte 3 — Uso del buscador Ahmia

Ahmia es un motor de búsqueda especializado en servicios Tor.

Abrir en Tor Browser:

```
https://ahmia.fi
```

---

## 7.1 Realizar búsqueda OSINT

Ejemplos de búsqueda:

```
cybersecurity
cryptography
privacy
whistleblower
```

Ahmia filtra contenido ilegal y prioriza recursos académicos.

---

## 7.2 Identificar sitios .onion

Los resultados mostrarán:

```
xxxxxxxxxxxx.onion
```

Copiar uno.

Abrir en el navegador Tor.

---

# 8. Actividad práctica OSINT

Cada participante debe:

1. Buscar un tema en **DarkDump**

Ejemplo:

```
cybersecurity
```

2. Identificar **3 servicios onion**

3. Abrirlos mediante **Whonix + Tor Browser**

4. Analizar:

* Tipo de sitio
* Idioma
* Propósito
* Tipo de información
* Incluir impresiones de pantalla

---

# 9. Registro de evidencias

Completar la siguiente tabla.

| Sitio onion | Categoría   | Tipo de información | Riesgo |
| ----------- | ----------- | ------------------- | ------ |
| onion1      | foro        | discusión hacking   | medio  |
| onion2      | blog        | privacidad digital  | bajo   |
| onion3      | repositorio | filtraciones        | alto   |

---

# 10. Discusión académica

Reflexionar:

1. ¿Qué tipo de información aparece con mayor frecuencia?

2. ¿Existen fuentes útiles para **OSINT estratégico**?

3. ¿Qué riesgos operacionales existen al investigar en la Dark Web?

---

# 11. Riesgos y OPSEC

Durante investigaciones OSINT en Dark Web se deben considerar:

### Riesgos técnicos

* Malware
* Exploits del navegador
* Descargas maliciosas

### Riesgos operacionales

* Exposición de identidad
* Correlación de tráfico
* Fingerprinting

### Buenas prácticas

* Usar máquinas virtuales
* No descargar archivos
* No iniciar sesión con cuentas reales
* Usar Tor Browser actualizado

---

# 12. Resultados esperados

Al finalizar el laboratorio los docentes deberán comprender:

* cómo **descubrir servicios onion automáticamente**
* cómo **acceder a redes anónimas de forma segura**
* cómo **identificar fuentes útiles para OSINT**

---

# 13. Conclusión

La Deep Web y la Dark Web constituyen **espacios informacionales relevantes para la inteligencia moderna**.

Aunque frecuentemente se asocian con actividades ilícitas, también contienen:

* foros especializados
* filtraciones de interés público
* repositorios de investigación
* comunidades técnicas

Para los analistas OSINT, comprender estas redes permite **ampliar el espectro de recolección de información más allá de la web indexada**.

---

