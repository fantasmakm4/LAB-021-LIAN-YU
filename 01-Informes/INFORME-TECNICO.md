# Informe técnico — LAB-021 Lian Yu

## Ficha

- Plataforma: TryHackMe
- Máquina: Lian Yu / Lian_Yu
- Dificultad: Fácil
- IP de la sesión: `10.64.186.136` (asignación dinámica)
- Fecha de práctica: 28–29 de noviembre de 2026
- Resultado: acceso SSH como Slade y acceso root confirmados
- Alcance: máquina de laboratorio asignada en TryHackMe

## Resumen ejecutivo

El reconocimiento identificó FTP, SSH, HTTP y RPCbind. La enumeración de la web reveló `/island/`; la inspección del HTML mostró una palabra oculta y comentarios que guiaban hacia `/island/2100/` y un archivo con extensión `.ticket`. El contenido del archivo era un token codificado en Base58. Al decodificarlo se recuperaron las credenciales FTP, cuyos valores se excluyen de la versión pública.

En FTP se encontraron varias imágenes y un archivo de texto sobre Slade Wilson. Una de las imágenes tenía dañada la firma PNG. Se conservó el original, se corrigió una copia y se observó en ella una pista de esteganografía. `steghide` extrajo `ss.zip` desde `aa.jpg`; en `shado` estaba la contraseña SSH. La sesión como Slade permitió leer la bandera de usuario y encontrar `.Important`.

La escalada final utilizó la regla mostrada por `sudo -l`: Slade podía ejecutar `/usr/bin/pkexec` como root introduciendo su contraseña. `sudo /usr/bin/pkexec /bin/bash` abrió una shell root. `whoami`, `id` y la lectura de `/root/root.txt` confirmaron el resultado.

## Reconocimiento

El escaneo realizado fue:

~~~bash
nmap --top-ports 100 -sV -sC -oN nmap-top100.txt 10.64.186.136
~~~

El host respondió. En los 100 puertos TCP principales se observaron cuatro abiertos, 59 cerrados y 37 filtrados:

| Puerto | Servicio detectado | Observación |
|---|---|---|
| 21/tcp | FTP, `vsftpd 3.0.2` | El acceso anónimo fue rechazado. |
| 22/tcp | SSH, `OpenSSH 6.7p1 Debian 5+deb8u8` | Servicio usado para el acceso inicial al sistema. |
| 80/tcp | HTTP, Apache | Título web: “Purgatory”. |
| 111/tcp | `rpcbind` 2–4 | Nmap consultó los programas RPC registrados. |

Las versiones antiguas observadas no bastan por sí solas para afirmar que se explotó un CVE. La ruta documentada se basó en pistas web, archivos expuestos y una regla de `sudo`.

## Enumeración web

- `/` respondió `200 OK`; la página describía Lian Yu y la historia de Oliver Queen.
- `/robots.txt` respondió `404 Not Found`.
- Gobuster en la raíz encontró `/island/` con redirección `301`.
- `/island/` respondió `200 OK`; el HTML contenía una palabra en texto blanco, además del comentario `go!go!go!`.
- El escaneo de `/island/` con `common.txt` no encontró subrutas adicionales. La petición a `/island/2100/` se validó luego directamente y respondió `200 OK`.
- El código fuente de `/island/2100/` señaló la extensión `.ticket`.
- `/island/2100/green_arrow.ticket` respondió `200 OK` y entregó un token Base58.

La lista pequeña no incluía la ruta numérica. Al repetir el laboratorio, conviene ampliar el diccionario si `common.txt` no revela el siguiente nivel. Los registros de las búsquedas que sí se ejecutaron están en `02-Reconocimiento/`.

## Acceso a FTP

El primer intento con `anonymous` devolvió `530 Permission denied`. La palabra oculta de la web permitió identificar el usuario FTP; el token Base58 del archivo `.ticket` proporcionó la contraseña. Los valores de acceso no se conservan en la documentación pública.

El directorio FTP contenía `.other_user`, `.bash_history` y tres imágenes: `Leave_me_alone.png`, `Queen's_Gambit.png` y `aa.jpg`. La lectura de `.other_user` mencionaba repetidamente a Slade Wilson, lo que dio el nombre de usuario que se utilizó después por SSH.

## Reparación de PNG y esteganografía

`file Leave_me_alone.png` devolvió `data` porque la firma inicial no coincidía con la de un PNG. `xxd` mostró los primeros bytes alterados. Se creó una copia y se restauró únicamente la cabecera estándar `89 50 4e 47 0d 0a 1a 0a`; el original se dejó intacto. La copia volvió a identificarse como PNG de 845 × 475 píxeles.

Al abrir la imagen se obtuvo una pista de contraseña. Esa pista se usó con `steghide` sobre `aa.jpg`, que contenía `ss.zip`. El ZIP incluyó `passwd.txt` y `shado`; el segundo archivo contenía la credencial SSH. Las frases de paso y las credenciales se omiten aquí.

## Acceso SSH y bandera de usuario

La contraseña de `shado` permitió conectarse por SSH como `slade`. `id` confirmó `uid=1000(slade)`. El archivo `user.txt` se encontraba en el directorio personal (`~/user.txt`); el intento inicial con `/usr/user.txt` falló porque apuntaba a otra ruta.

El archivo oculto `~/.Important` indicaba que se buscaban privilegios root y contenía la pista `Secret_Mission`. La comprobación siguiente fue `sudo -l`.

## Escalada a root

`sudo -l` mostró que Slade podía ejecutar `/usr/bin/pkexec` como root con autenticación por contraseña. La etiqueta `PASSWD` no indica `NOPASSWD`; significa que sudo solicita autenticar al usuario. La secuencia efectiva fue:

~~~bash
sudo /usr/bin/pkexec /bin/bash
whoami
id
~~~

`whoami` respondió `root` e `id` confirmó `uid=0(root)`. La bandera final se leyó en `/root/root.txt`. Sus valores no se publican en este informe.

Esta ruta no aprovechó una vulnerabilidad de Polkit: la configuración local de `sudo` autorizaba la ejecución de `pkexec` como root.

## Hallazgos y recomendaciones

| Hallazgo | Riesgo | Recomendación |
|---|---|---|
| Pistas y un token de acceso publicados en contenido web | Facilita descubrir credenciales y acceder a FTP. | Retirar secretos de páginas, comentarios y archivos descargables; rotar las credenciales expuestas. |
| FTP con archivos del usuario disponibles tras autenticación débil por pistas | Expone imágenes y documentos útiles para continuar el ataque. | Deshabilitar FTP si no se necesita, limitar usuarios y permisos y preferir SFTP. |
| Imagen con firma de archivo alterada y datos esteganográficos en otra imagen | Facilita ocultar y transportar información sensible. | Validar archivos entrantes, analizar contenido y no usar imágenes como almacén de secretos. |
| Regla de `sudo` permite a Slade lanzar `pkexec` como root | Permite obtener una shell de administrador a quien controle la cuenta. | Eliminar la regla o reducirla a operaciones concretas que no permitan ejecutar comandos arbitrarios. |

## Evidencias

Los registros de reconocimiento, hallazgos públicos y portada se conservan en las carpetas correspondientes. Las banderas, contraseñas, tokens y archivos extraídos deben guardarse solo en `05-Evidencias/privado/`, carpeta excluida de Git.
