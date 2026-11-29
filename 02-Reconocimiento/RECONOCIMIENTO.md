# Reconocimiento y enumeración — LAB-021

## Objetivo

- Plataforma: TryHackMe
- Máquina: Lian Yu
- IP asignada en esta sesión: `10.64.186.136`
- Alcance: escaneo inicial de los 100 puertos TCP más comunes y enumeración manual de FTP/HTTP

## Escaneo Nmap

~~~bash
nmap --top-ports 100 -sV -sC -oN nmap-top100.txt 10.64.186.136
~~~

### Resultados

| Puerto | Estado | Servicio / versión | Lectura inicial |
|---|---|---|---|
| 21/tcp | open | FTP — `vsftpd 3.0.2` | Probar autenticación permitida; el inicio anónimo fue rechazado. |
| 22/tcp | open | SSH — `OpenSSH 6.7p1 Debian 5+deb8u8` | Servicio de acceso remoto; requiere credenciales. |
| 80/tcp | open | HTTP — Apache | Inspeccionar página, código fuente y rutas. |
| 111/tcp | open | RPCbind 2–4 | Nmap identificó además el programa RPC `status`. |

El host respondió con 0,13 s de latencia. Nmap reportó 59 puertos cerrados y 37 filtrados entre los 100 puertos TCP principales. La salida completa está en `nmap-top100.txt`.

## HTTP

La página inicial respondió `200 OK`, con título `Purgatory`. Su contenido hacía referencia a Oliver Queen, la isla Lian Yu y el personaje Arrow.

| Ruta | Resultado observado | Nota |
|---|---|---|
| `/` | `200 OK` | Página principal del laboratorio. |
| `/robots.txt` | `404 Not Found` | No se encontró un archivo robots en esa ruta. |
| `/island/` | `200 OK` | HTML con texto blanco oculto y un comentario HTML. |
| `/island/2100/` | `200 OK` | El código fuente menciona la extensión `.ticket`. |
| `/island/2100/green_arrow.ticket` | `200 OK`, 71 bytes | Contiene un token codificado; el valor se excluye de este informe. |

## Gobuster

La búsqueda en la raíz con `common.txt` devolvió archivos estándar protegidos (`403`) y `index.html`; no encontró la ruta de la isla. Al repetir en la raíz con `big.txt`, Gobuster encontró `/island/` (`301`). La búsqueda de `/island/` con `common.txt` no encontró subdirectorios personalizados. Se validó `/island/2100/` mediante una petición HTTP directa; para repetir el descubrimiento de forma automática, usa un diccionario de directorios más amplio cuando la lista pequeña no encuentre el nombre numérico.

Los registros de las dos ejecuciones relevantes se guardan en `gobuster-big.txt` y `gobuster-island-common.txt`.

## FTP

Se probó el inicio de sesión anónimo y el servidor respondió `530 Permission denied`. La pista oculta de la web y el token del archivo `.ticket` llevaron a un acceso autenticado. El directorio incluía un archivo `.other_user` y tres imágenes. Los valores de usuario y contraseña se mantienen fuera de la copia pública.

El contenido de `.other_user` hacía referencia a Slade Wilson. Las imágenes incluyeron un PNG cuya firma estaba alterada y un JPEG usado más adelante para recuperar un ZIP esteganográfico.

## Priorización

La versión de los servicios se registró como contexto, no como prueba de vulnerabilidad. El progreso se centró en las pistas web y los archivos de FTP; la escalada posterior se verificó localmente mediante la regla de `sudo` observada en la sesión SSH.
