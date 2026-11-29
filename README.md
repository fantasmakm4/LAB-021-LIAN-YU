![Infografía LAB-021 Lian Yu: FANTASMA, TryHackMe/eJPT, reconocimiento, enumeración web, FTP, esteganografía, SSH y escalada a root](04-Imagenes/LAB-021-LIAN-YU.png)

# LAB-021 — TryHackMe: Lian Yu

**Notas técnicas FANTASMA para eJPT**  
**Dificultad:** Fácil · **Sistema:** Linux · **Objetivo:** `10.64.186.136` · **Estado:** completado

Lian Yu es un laboratorio de práctica que combina reconocimiento de servicios, búsqueda de rutas web, codificación Base58, FTP, reparación de una cabecera PNG, esteganografía, acceso SSH y escalada local a root. La ruta completa se construyó enlazando pistas repartidas entre la página web, los archivos transferidos por FTP y el sistema Linux.

> Actividad realizada exclusivamente contra la máquina asignada en TryHackMe. Esta documentación pública explica el método, pero omite contraseñas, tokens de acceso y valores de las banderas.

## Objetivo de aprendizaje

Practicar una cadena de pentest de principio a fin y aprender a separar cada capa de un hallazgo: un directorio no es una credencial, Base58 es una codificación, una imagen puede requerir reparación antes de analizarse y una regla explícita de `sudo` puede ofrecer una vía de escalada sin explotar un CVE.

## Ficha del laboratorio

| Campo | Detalle |
|---|---|
| Plataforma | TryHackMe |
| Máquina | Lian Yu / Lian_Yu |
| Laboratorio | LAB-021 |
| Dificultad | Fácil |
| IP usada en la sesión | `10.64.186.136` — IP dinámica del laboratorio |
| Servicios abiertos observados | FTP/21, SSH/22, HTTP/80 y RPCbind/111 |
| Resultado | Acceso de usuario y root verificados |

## Cadena de resolución

**Nmap → Gobuster y revisión HTML → `/island/2100/` → archivo `.ticket` → token Base58 → FTP → imagen PNG reparada → esteganografía en `aa.jpg` → `ss.zip` → SSH como Slade → regla `sudo` para `pkexec` → root**

## Recorrido técnico

| Fase | Hallazgo | Qué demuestra |
|---|---|---|
| Reconocimiento | Nmap detectó FTP (`vsftpd 3.0.2`), SSH (`OpenSSH 6.7p1`), HTTP (Apache) y RPCbind. | El escaneo de puertos establece qué servicios merece la pena enumerar. Las versiones por sí solas no prueban que un servicio sea vulnerable. |
| Enumeración web | La página inicial se titulaba “Purgatory”. Gobuster encontró `/island/`; su HTML fuente contenía texto oculto y una pista. En `/island/2100/` apareció la referencia a la extensión `.ticket`. | La vista de código fuente y los comentarios HTML pueden aportar pistas que no se distinguen en la página renderizada. |
| Token y FTP | `green_arrow.ticket` devolvió un token Base58. Su decodificación permitió autenticar en FTP; el acceso anónimo había sido rechazado. | Base58 representa datos con otro alfabeto; no es cifrado. La contraseña no se publica en este repositorio. |
| Imágenes y esteganografía | `Leave_me_alone.png` tenía alterada la firma del formato. Tras repararla en una copia, la imagen mostró una pista. `steghide` extrajo `ss.zip` desde `aa.jpg`; el archivo `shado` proporcionó la clave SSH. | Primero se verifica el formato real del archivo; después se aplica la herramienta adecuada al formato y a la pista obtenida. |
| Acceso SSH | La pista de `.other_user` identificó a Slade. La sesión SSH permitió leer `user.txt` y `.Important`. | Los archivos del usuario y los permisos locales aportan contexto para la escalada. |
| Escalada a root | `sudo -l` permitió ejecutar `/usr/bin/pkexec` como root con autenticación. La shell resultante confirmó `uid=0(root)`. | La ruta usada fue una regla de `sudo` explícita; no se explotó una vulnerabilidad de Polkit. |

### Hallazgos clave

- **Web:** la primera búsqueda con `common.txt` en `/island/` no halló subrutas. La ruta `/island/2100/` se confirmó después con una petición HTTP directa. Para repetir el descubrimiento desde cero, usa un diccionario de directorios más amplio cuando el pequeño no encuentre el nombre numérico.
- **FTP:** el intento anónimo devolvió `530 Permission denied`. La pista web y el token `.ticket` permitieron el acceso autenticado. Se descargaron `.other_user`, `Leave_me_alone.png`, `Queen's_Gambit.png` y `aa.jpg`.
- **Firma PNG:** la cabecera original empezaba por `58 45 6f ae 0a 0d 1a 0a`; la firma PNG correcta es `89 50 4e 47 0d 0a 1a 0a`. La corrección se aplicó a una copia, preservando el archivo original.
- **Steghide:** el JPEG `aa.jpg` contenía un ZIP. Dentro estaban `passwd.txt` y `shado`; el segundo archivo guardaba la contraseña SSH, cuyo valor se mantiene privado.
- **Sudo:** `PASSWD: /usr/bin/pkexec` significa que la regla requería la contraseña del usuario al usar `sudo`; no era una regla `NOPASSWD`.

## Verificación de resultados

Se verificó el archivo de usuario en el directorio personal de Slade y el archivo root en `/root/root.txt`. Los valores de las dos banderas y las contraseñas se omiten intencionalmente. Las respuestas de la sala incluyen `2100`, `green_arrow.ticket` y `shado` como nombres de ruta/archivo.

## Recomendaciones defensivas

1. Deshabilitar el acceso FTP anónimo cuando no sea necesario y retirar archivos sensibles del directorio transferible.
2. Evitar publicar tokens o credenciales en comentarios HTML, archivos descargables e imágenes.
3. Validar el tipo y la integridad de archivos recibidos; una extensión no garantiza el formato.
4. Mantener secretos fuera de archivos de usuario y de historiales de comandos.
5. Revisar las reglas de `sudo` y limitar cuidadosamente herramientas autorizadas para ejecutar como root, incluido `pkexec`.
6. Aplicar mínimo privilegio y registrar los accesos a servicios y cuentas locales.

## Contenido del repositorio

- [Informe técnico](01-Informes/INFORME-TECNICO.md)
- [Reconocimiento y enumeración](02-Reconocimiento/RECONOCIMIENTO.md)
- [Registro Nmap](02-Reconocimiento/nmap-top100.txt)
- [Salida Gobuster de la raíz](02-Reconocimiento/gobuster-big.txt)
- [Cadena de acceso y escalada](03-Explotacion/EXPLOTACION-Y-ESCALADA.md)
- [Comandos explicados](06-Comandos/COMANDOS.md)
- [Hallazgos públicos](05-Evidencias/publico/hallazgos.md)
- [Portada del laboratorio](04-Imagenes/LAB-021-LIAN-YU.png)

## Publicación responsable

El repositorio contiene notas sanitizadas. No incluye valores de credenciales, el token Base58, banderas, imágenes originales descargadas del objetivo ni los archivos extraídos del ZIP. La carpeta `05-Evidencias/privado/` queda excluida mediante `.gitignore` para conservar allí evidencias personales fuera de GitHub.
