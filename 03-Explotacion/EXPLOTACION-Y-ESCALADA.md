# Acceso y escalada — LAB-021 Lian Yu

## Ruta resumida

**Pista HTML → token Base58 → FTP autenticado → análisis de imágenes → SSH como Slade → regla `sudo` para `pkexec` → root**

## 1. Del directorio web al token

Gobuster en la raíz encontró `/island/`. La página mostró una palabra oculta con texto blanco sobre fondo blanco y un comentario HTML. La enumeración con `common.txt` dentro de `/island/` no encontró la ruta numérica; se validó directamente `/island/2100/`. Su HTML fuente indicaba que el recurso buscado terminaba en `.ticket`.

`/island/2100/green_arrow.ticket` devolvió un token Base58. Base58 no cifra el contenido: lo representa con otro alfabeto. Decodificarlo permitió recuperar el acceso FTP. El token y la contraseña resultante se excluyen del repositorio público.

## 2. FTP y selección de archivos

El intento con FTP anónimo fue rechazado. El acceso autenticado permitió listar el directorio y descargar los elementos relevantes:

- `.other_user`: biografía de Slade Wilson, pista del nombre de cuenta SSH.
- `Leave_me_alone.png`: PNG con una firma de archivo alterada.
- `Queen's_Gambit.png`: imagen válida que se conservó para análisis.
- `aa.jpg`: JPEG que contenía datos esteganográficos.

Las imágenes originales, el archivo de texto completo y las credenciales no se incluyen en el repositorio público.

## 3. Reparar la firma PNG

`file Leave_me_alone.png` lo clasificó como `data`. El volcado hexadecimal mostró una firma no estándar:

~~~text
Bytes observados: 58 45 6f ae 0a 0d 1a 0a
Firma PNG:       89 50 4e 47 0d 0a 1a 0a
~~~

Se creó una copia y se reemplazaron únicamente los ocho bytes de firma. Tras el cambio, `file` reconoció el resultado como PNG de 845 × 475. La imagen mostraba una pista que se usó como frase de paso; el valor se mantiene fuera de la publicación.

## 4. Recuperar el archivo oculto

Con la pista visual se ejecutó `steghide` sobre `aa.jpg`. La extracción generó `ss.zip`, que contenía `passwd.txt` y `shado`. El segundo archivo guardaba la contraseña de SSH; no se publica su contenido.

La secuencia de análisis fue: identificar el tipo de imagen, revisar la cabecera, reparar una copia, abrirla y luego aplicar la herramienta de esteganografía a un JPEG compatible.

## 5. SSH como Slade

La biografía de `.other_user` señaló a Slade y `shado` aportó la credencial. La conexión SSH confirmó `uid=1000(slade)`. La bandera de usuario estaba en `~/user.txt`; el primer intento con `/usr/user.txt` falló porque esa ruta no existe.

El archivo oculto `~/.Important` mencionaba la búsqueda de privilegios root y la pista `Secret_Mission`. Se consultó la configuración de `sudo`:

~~~text
(root) PASSWD: /usr/bin/pkexec
~~~

## 6. Escalada a root

La regla autorizaba a Slade a invocar `pkexec` como root con su contraseña. La etiqueta `PASSWD` indica que se solicita autenticación; no significa que sea una regla `NOPASSWD`.

~~~bash
sudo /usr/bin/pkexec /bin/bash
whoami
id
~~~

La shell confirmó `root` y `uid=0(root)`. La bandera final se encontró en `/root/root.txt`; su valor no se publica. No se explotó un CVE de Polkit: la causa fue la autorización explícita de `pkexec` en `sudoers`.

## Lecciones técnicas

- Un comentario HTML o texto con el mismo color del fondo puede revelar una pista.
- Una respuesta HTTP `200` en una ruta no implica que Gobuster haya descubierto esa ruta; documenta qué encontró cada herramienta.
- Base58 es codificación reversible, no cifrado.
- Las firmas mágicas ayudan a reconocer archivos cuyo contenido no coincide con la extensión.
- `steghide` requiere un formato compatible y una frase de paso correcta.
- Las reglas de `sudo` deben revisarse por el programa y por los argumentos que permiten ejecutar.
