# 1. Burp Suite vs ZAP — comparacion general

| Caracteristica         | Burp Suite                                                          | ZAP (Zed Attack Proxy)                                                            |
| ---------------------- | ------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Licencia               | Community (gratis, limitada) / Pro / Enterprise (pago)              | 100% gratis y open source (OWASP)                                                 |
| Scanner automatico     | Solo en Pro/Enterprise                                              | Incluido gratis (Active Scan)                                                     |
| Intruder / Fuzzer      | Intruder (Community = muy lento, rate-limited)                      | Fuzzer (sin limites de velocidad artificiales)                                    |
| Repeater               | Repeater, muy pulido, multi-tab, "Send group in parallel"           | Manual Request Editor / Requester, mas basico                                     |
| Extensiones            | BApp Store, ecosistema grande y maduro                              | Marketplace de add-ons + scripts (Zest, Python, JS)                               |
| Automatizacion / CI-CD | Limitada (Enterprise tiene API), pensado para uso manual            | Fuerte: CLI, API REST completa, Docker, integracion nativa en pipelines DevSecOps |
| Collaborator / OOB     | Burp Collaborator (servicio propio, muy maduro para blind SSRF/XXE) | OAST add-on (usa Interactsh u otro backend), mas joven                            |
| Extras                 | Decoder, Comparer, Sequencer (analisis de tokens/entropia)          | HUD (controles sobre el navegador), AJAX Spider nativo                            |

**Cuando usar cada una:**
- **Burp Suite**: trabajo manual, interactivo, de un pentester humano — Decoder y Repeater estan pulidos para iterar rapido sobre un payload complejo (varias capas de encoding, tokens, etc.). Es el estandar de facto en pentesting manual/CPTS.
- **ZAP**: cuando se necesita automatizar (pipelines CI/CD, escaneos programados, integracion con scripts), cuando no hay presupuesto para licencia, o cuando se quiere exponer el escaneo via API REST a otra herramienta.

**Razon de fondo:** Burp esta disenado y refinado para que un humano itere rapido manualmente (UI pulida, atajos, Decoder fluido). ZAP esta disenado para integrarse en flujos automatizados de DevSecOps (gratis, con API REST completa, pensado para correr sin intervencion humana en un pipeline).
# 2. Tabla de equivalencias Burp <-> ZAP

### Modulos principales

| Burp Suite | ZAP | Notas |
|---|---|---|
| Proxy / Intercept | Break | Interceptar y modificar trafico en vivo |
| HTTP history | History | Log de todas las requests/responses proxied |
| Site map | Sites | Arbol de la estructura del sitio descubierta |
| Scope | Contexts | Definir que esta "dentro" del objetivo |
| Repeater | Manual Request Editor / Requester | Reenviar y modificar una request manualmente |
| Intruder | Fuzzer | Automatizar envio de payloads sobre posiciones marcadas |
| Scanner (Pro) | Active Scan | Escaneo activo de vulnerabilidades |
| Crawler (Pro) | Spider / AJAX Spider | Descubrimiento de contenido/enlaces |
| Decoder | Encode/Decode/Hash | Codificar/decodificar/hashear cadenas |
| Comparer | Diff add-on | Comparar dos respuestas/requests |
| Sequencer (Pro) | *(sin buen equivalente nativo)* | Analisis de aleatoriedad/entropia de tokens |
| Collaborator (Pro) | OAST add-on | Deteccion de interacciones out-of-band (blind SSRF/XXE/etc.) |
| Extender / BApp Store | Marketplace / Scripts | Extensiones y scripting |
| Navegador embebido | Launch Browser / HUD | Navegar a traves del proxy con ayudas visuales |

## Funciones transversales

| Funcion | Burp | ZAP |
|---|---|---|
| Buscar y reemplazar automatico | Match & Replace | Replacer |
| Sesiones autenticadas / macros | Session handling rules + macros | Contexts -> Authentication (scripts de login, form-based, etc.) |
| Formato de guardado de proyecto | `.burp` (binario propio) | `.session` (HSQLDB) / export YAML-Zest |
| Puerto de proxy por defecto | 127.0.0.1:8080 | 127.0.0.1:8080 (configurable, puede chocar si ambos corren a la vez) |

# 3. Deteccion de strings en Base64

- **Alfabeto estandar:** `A-Z`, `a-z`, `0-9`, `+`, `/`, con padding `=` al final (0, 1 o 2 signos `=`).
- **Variante URL-safe:** usa `-` y `_` en lugar de `+` y `/` (comun en JWT y parametros de URL), normalmente sin padding.
- **Regla de longitud:** un string Base64 valido (con padding) siempre tiene longitud **multiplo de 4**.
- **Regex de deteccion:**
  ```
  ^(?:[A-Za-z0-9+/]{4})*(?:[A-Za-z0-9+/]{2}==|[A-Za-z0-9+/]{3}=)?$
  ```

## Prefijos comunes utiles (reconocimiento rapido sin decodificar)

| Prefijo Base64 | Decodifica a | Significado |
|---|---|---|
| `eyJ` | `{"` | JSON -> tipicamente un JWT |
| `YWRtaW4` | `admin` | Credencial/usuario comun |
| `PD9waHA` | `<?php` | Codigo PHP (webshell, config) |
| `TVqQ` | `MZ` + bytes | Ejecutable Windows (PE/EXE) |
| `H4sI` | — | Datos comprimidos con gzip |

## Falsos positivos a tener en cuenta
- Cadenas **hexadecimales** (solo `0-9a-f`) tambien matchean el alfabeto Base64 por casualidad.
- **Palabras cortas alfanumericas** (nombres de variables, IDs cortos) pueden matchear el patron sin ser Base64 real — conviene verificar que el resultado decodificado tenga sentido (texto imprimible, JSON valido, magic bytes conocidos) antes de asumir que es Base64.

---

# 4. Sintaxis basica de regex

| Elemento | Significado |
|---|---|
| Caracter literal | Coincide exactamente con ese caracter |
| `.` | Cualquier caracter (comodin), salvo newline por defecto |
| `^` | Ancla de inicio de linea/string |
| `$` | Ancla de fin de linea/string |
| `*` | 0 o mas repeticiones del elemento anterior |
| `+` | 1 o mas repeticiones |
| `?` | 0 o 1 repeticion (opcional) |
| `{n,m}` | Entre n y m repeticiones |
| `[abc]` | Clase de caracteres: uno de a, b o c |
| `[a-z]` | Rango de caracteres |
| `[^abc]` | Negacion: cualquier caracter que NO sea a, b o c |
| `\d` | Digito (equivalente a `[0-9]`) |
| `\w` | Caracter de palabra (letras, digitos, `_`) |
| `\s` | Espacio en blanco |
| `\|` | Alternancia (OR) |
| `(...)` | Agrupacion (y captura) |
# Desglose del ejemplo de Payload Processing de ZAP

```
^\..*$
```

- `^` — ancla al inicio de la linea.
- `\.` — un punto literal (escapado, porque `.` solo sin escapar seria "cualquier caracter").
- `.*` — cualquier cantidad de cualquier caracter despues del punto.
- `$` — ancla al final de la linea.

**Uso practico:** esta regla se usa en el Fuzzer de ZAP como "Skip if matches regex" para **omitir** payloads que generarian lineas que empiezan con un punto — por ejemplo al fuzzear nombres de archivo/extension, evita probar entradas tipo `.git`, `.htaccess`, `.env` si no son el objetivo del ataque actual (o al reves, se invierte la logica para enfocarse justo en esos archivos ocultos).

# 5. ZAP Fuzzer — funcionalidad

### Agregar una wordlist personalizada
`Attack -> Fuzz -> Payloads -> Add -> Type: File` -> seleccionar el archivo `.txt` con la wordlist deseada (ej. una de SecLists).

### Tipos de payload disponibles

| Tipo | Cuando usarlo |
|---|---|
| **File** | Wordlist propia o de SecLists ya armada en disco |
| **File Fuzzers** | Wordlists built-in que trae ZAP categorizadas (SQLi, XSS, path traversal, etc.) |
| **Strings** | Lista corta de valores fijos escritos a mano directamente en la UI |
| **Numberzz** | Rango numerico (inicio, fin, paso) — util para IDs secuenciales, rate-limit testing, etc. |
| **Regex** | Generar payloads que matcheen un patron (combinaciones dentro de una expresion) |
| **Script** | Payloads generados dinamicamente por un script (Python/JS/Zest) — para logica custom (ej. recalcular un hash en cada iteracion) |
## Payload Processing
Reglas que se aplican a cada payload **antes** de enviarlo (ej. Base64-encode, hash, prefijo/sufijo) o que filtran cuales se envian, como **"Skip if matches regex"** (ver seccion 4).

## Diferencia importante vs Burp
En ZAP, el panel del Fuzzer **no permite** editar libremente el texto de la request y marcar posiciones de fuzzing con la misma fluidez que Burp Intruder (donde se seleccionan trozos de texto y se pulsa "Add §" para marcar posiciones). El flujo de ZAP es mas rigido una vez que se entra al dialogo de Fuzz.

**Workaround:** preparar y ajustar la peticion completa **antes**, en el **Manual Request Editor**, y recien ahi enviarla al Fuzzer (botón derecho -> Attack -> Fuzz) ya con el body/headers en el estado final deseado.

## Nota personal — ejercicio de cookie en /admin.php
Ejercicio: decodificar multiples capas de encoding de una cookie, y luego fuzzear el ultimo caracter de un hash MD5 usando la wordlist `alphanum-case.txt` de SecLists, re-encodeando el payload en cada request antes de enviarlo.

Resulto **mas practico usar Burp**, porque el **Decoder** permite manipular el payload libremente capa por capa (decode -> editar -> re-encode) antes de mandarlo al Intruder, en una sola ventana fluida.

**Pendiente de verificar:** si existe en ZAP un flujo equivalente de "decode -> modify -> re-encode -> fuzz" concentrado en un solo lugar (candidato: combinar Encode/Decode/Hash + Script payload en el Fuzzer, pero no confirmado que sea igual de fluido que el Decoder de Burp).

---

# 6. ZAP HUD (Heads Up Display)

**Que es:** una capa de controles de ZAP superpuesta visualmente **encima del navegador** mientras se navega, para no tener que alternar entre el navegador y la ventana de ZAP.

**Funciones principales:**
- **Break** — activar/desactivar intercepcion de requests/responses desde el propio navegador.
- **Attack Mode** — marcar un sitio para ataque automatico mientras se navega.
- **Show/Hide** — mostrar u ocultar paneles del HUD sobre la pagina.
- **Scope** — agregar/quitar el sitio actual del scope directamente desde el HUD.
- **Spider** — lanzar el Spider sobre el sitio actual desde el propio navegador.

**Como abrirlo:** `Quick Start -> Launch Browser` (lanza un navegador controlado por ZAP con el HUD inyectado), o tambien desde el icono de **Browser** en la barra superior de ZAP.

**Limitacion clave:** el HUD **solo funciona en el navegador lanzado por ZAP** (el que ZAP controla e instrumenta); no aparece ni funciona si se usa un navegador normal apuntando manualmente al proxy 8080.

# 7. Escaneo pasivo y activo en ZAP sin HUD

Ambos escaneos se pueden realizar perfectamente desde la **interfaz Desktop normal**, sin necesidad del HUD:

- **Pasivo:** es **automatico**, corre en background sobre **todo el trafico que pasa por el proxy**, sin intervencion manual. No modifica las requests, solo analiza responses (headers de seguridad faltantes, cookies sin flags, comentarios reveladores, etc.).
- **Activo:** se lanza **manualmente** — click derecho sobre un sitio/request en el arbol `Sites` -> `Attack -> Active Scan`. Este si envia payloads maliciosos activamente contra el objetivo.

**Paso previo recomendado:** correr **Spider** o **AJAX Spider** (para sitios con mucho JavaScript) antes del Active Scan, para descubrir el maximo de contenido/endpoints posible y que el escaneo activo tenga mas superficie sobre la cual trabajar.

# 8. Renderizado de HTML en ZAP (equivalente a "Render" de Burp)

ZAP **no tiene una pestana "Render" nativa** como Burp (que muestra el HTML renderizado de una response directamente dentro de Repeater/Proxy sin salir de la herramienta).

**Opciones disponibles en ZAP:**
1. **Add-on de browser view** desde el Marketplace (renderiza dentro de la propia UI de ZAP, similar a Burp).
2. **"Open URL in Browser"** — pero esto **reenvia la peticion** al servidor (no es pasivo, puede repetir efectos secundarios como un submit).
3. **Launch Browser** — abre un navegador controlado por ZAP para navegar normalmente.
4. **Guardar la response raw y abrirla localmente** (ej. guardar el HTML de la response a un archivo `.html` y abrirlo en el navegador desde disco) — esta es la opcion que **mejor reproduce el comportamiento de Render de Burp**, porque renderiza el HTML **sin reenviar el payload/peticion** al servidor.

**Nota de precaucion:** al renderizar HTML proveniente de un objetivo hostil (incluso guardado localmente), conviene **aislar el navegador** usado para esa visualizacion (perfil separado, sin sesiones activas, idealmente en una VM o navegador sandboxeado) para evitar que JavaScript malicioso incluido en la response afecte al entorno del analista.
# 9. Extensiones de Burp (BApp Store) — catalogo revisado

| Categoria | Extensiones |
|---|---|
| Fingerprinting / versiones | Software Version Reporter, Software Vulnerability Scanner, CMS Scanner, Retire.js, Headers Analyzer, CSP Auditor |
| Ampliacion del scanner | Active Scan++, Additional Scanner Checks, Backslash Powered Scanner, Error Message Checks, Detect Dynamic JS |
| Especificas de lenguaje | Java Deserialization Scanner, J2EEScan, PHP Object Injection Check, .NET Beautifier, HTML5 Auditor |
| Cloud | AWS Security Checks, Cloud Storage Tester |
| Autenticacion / autorizacion | Autorize, CSRF Scanner, Random IP Address Header |
| Utilidades | Wsdler, JS Link Finder, JavaScript Security, C02/CO2 |

**Lista de prioridad para CPTS** (instalar primero, mayor retorno en examenes/labs):
1. **Active Scan++** — mejora significativamente la deteccion del scanner activo de Burp.
2. **Autorize** — detecta fallas de autorizacion (IDOR / broken access control) automaticamente comparando sesiones.
3. **JS Link Finder** — extrae endpoints y rutas ocultas desde archivos JavaScript.
4. **Retire.js** — detecta librerias JS con vulnerabilidades conocidas.
5. **Backslash Powered Scanner** — detecta inyecciones dificiles de encontrar con fuzzing clasico (basado en analisis de comportamiento, no en patrones fijos).

# 10. Gestion de extensiones en Burp

- Activar/desactivar una extension es simplemente un **checkbox** en `Extensions -> Installed`, en la columna **Loaded** — **no requiere reiniciar Burp**.
- Las extensiones y su estado (instaladas/cargadas) se guardan en la **configuracion global del usuario** (en Linux: `~/.BurpSuite/`), **no** dentro del archivo de proyecto (`.burp`).

**Consecuencia practica:** las extensiones **persisten entre distintos proyectos** abiertos en la misma instalacion de Burp (porque viven en la config global del usuario), pero **no viajan automaticamente** entre instalaciones distintas o VMs distintas — hay que instalarlas de nuevo en cada maquina/instalacion de Burp.
## 11. Enviar la misma peticion muchas veces (sin fuzzing de valores)

Util para probar **race conditions** y **rate limiting**.
### Burp
- **Repeater** con multiples pestanas + **"Send group (in parallel)"** — envia todas las requests del grupo lo mas simultaneamente posible.
- **Intruder** con payload type **Null payloads** (o un valor fijo repetido N veces) — para repetir la misma request N veces sin variar datos.
- **Turbo Intruder** (extension) — con la plantilla `race-single-packet-attack.py`, el estandar actual de la industria para race conditions de alta precision (ensambla todos los paquetes y los dispara en el mismo instante a nivel TCP).
### ZAP
- **Fuzzer** con payload type **Strings** o **Numberzz** repitiendo siempre el mismo valor, ajustando **"Threads per host"** para lograr concurrencia.
- **Sin equivalente nativo** tan preciso como Turbo Intruder a nivel de single-packet attack (ZAP no tiene una tecnica integrada de disparo simultaneo a nivel de paquete).
### Caso practico resuelto — /lucky.php (boton deshabilitado)
Se uso **ZAP** para capturar automaticamente el metodo POST del formulario y hacer fuzzing **sin agregar valores nuevos**, unicamente repitiendo la peticion para probar el **rate limit** del endpoint.
# 12. Bypass de campos `disabled` en formularios HTML

- Un campo con atributo **`disabled`** **no se envia** en el POST/GET del formulario (el navegador lo excluye del body).
- Esto es distinto de **`readonly`**, que **si se envia** (solo impide que el usuario lo edite desde la UI, pero el valor existente viaja en la request).

**Metodo estandar de pentest:** no es necesario habilitar el campo manipulando el DOM (aunque tambien funcionaria) — el metodo correcto es **interceptar la peticion en Burp/ZAP y agregar el parametro manualmente al body**, ya que **el servidor no sabe ni le importa de donde vino el dato** (solo ve el body del POST final).

**Por que es una vulnerabilidad:** esto expone que la validacion era **solo del lado del cliente** (el atributo `disabled` es puramente visual/HTML) cuando el **backend no revalida permisos ni el estado real** del campo antes de procesar el request.
### Caso practico resuelto — /lucky.php
Ejercicio con un boton deshabilitado en el formulario: se interceptó la peticion y se forzó/agregó el parametro correspondiente en el body para lograr el envio, obteniendo la flag.

# 13. Metasploit — `auxiliary/scanner/http/coldfusion_locale_traversal`

- Explota **CVE-2010-2861**: un **directory traversal** en el parametro **`locale`** de la consola de administracion de ColdFusion (`/CFIDE/administrator/`).
- Permite **robar `password.properties`**, archivo que contiene el **hash + salt** de la contrasena de administrador.
- El **hash robado sirve como credencial directa** (no es necesario crackearlo) para hacer **bypass de autenticacion** en la consola admin.
- Con acceso admin, es posible lograr **RCE** mediante la creacion de una **scheduled task maliciosa** desde la propia consola.
- **Versiones afectadas:** ColdFusion 8.0, 8.0.1, 9.0 y 9.0.1.
# 14. CFIDE en ColdFusion

**`/CFIDE/`** = **ColdFusion Integrated Development Environment** — el directorio raiz que contiene la interfaz de administracion y los componentes internos del servidor ColdFusion. Es el equivalente funcional de `/wp-admin/` en WordPress.
**Subrutas clave:**

| Ruta | Proposito |
|---|---|
| `/CFIDE/administrator/index.cfm` | Login de la consola de administracion |
| `/CFIDE/adminapi/` | API administrativa interna |
| `/CFIDE/wizards/` | Asistentes de configuracion |
| `/CFIDE/componentutils/` | Utilidades de componentes CF |
# Caso practico resuelto

Al ejecutar el modulo `coldfusion_locale_traversal` de Metasploit, este fallaba. Se resolvio configurando el **proxy dentro de las opciones de Metasploit** (`set PROXIES` / `set Proxies` en `msfconsole`) apuntando a Burp o ZAP, para **interceptar y repetir manualmente la request** y confirmar que el directorio efectivamente llamado era `CFIDE` dentro de `/CFIDE/administrator/...`.

**Nota del truco:** funciono igual de bien tanto con **Burp** como con **ZAP** — el detalle clave no fue la herramienta de proxy elegida, sino **configurar correctamente el proxy dentro de Metasploit** para que el trafico del modulo pasara realmente por el.

# Tecnicas combinadas aprendidas en estos ejercicios

Patron general que se repitio en los distintos casos practicos:

1. **Interceptar** la peticion con un proxy (Burp o ZAP) puesto entre el cliente (navegador o Metasploit) y el servidor.
2. **Identificar** una proteccion solo del lado del cliente (campo `disabled`, validacion en JS) o un parametro/valor manipulable (cookie con multiples capas de encoding, locale vulnerable a traversal).
3. **Modificar o fuzzear** con la herramienta mas conveniente segun el caso:
   - **ZAP** cuando el objetivo es simple (rate-limit testing, repetir una request sin variar valores, capturar y reenviar un POST rapido).
   - **Burp (Decoder + Intruder)** cuando el payload requiere **multiples capas de encoding/decoding** que hay que manipular con fluidez antes de cada envio.
