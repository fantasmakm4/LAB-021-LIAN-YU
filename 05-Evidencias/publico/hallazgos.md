# Hallazgos públicos — LAB-021

## Resumen verificado

- Nmap detectó `21/tcp` FTP, `22/tcp` SSH, `80/tcp` HTTP y `111/tcp` RPCbind.
- La página web condujo a `/island/`, `/island/2100/` y al recurso `green_arrow.ticket`.
- FTP anónimo fue rechazado; el acceso se obtuvo con las pistas del sitio.
- Un PNG tenía alterada la firma del archivo; la firma correcta se restauró en una copia.
- `steghide` extrajo `ss.zip` desde `aa.jpg`; `shado` contenía la clave SSH.
- Se verificó acceso como Slade y como root.
- `sudo -l` autorizaba `/usr/bin/pkexec` como root con autenticación.

## Redacción y privacidad

Este resumen no contiene contraseñas, tokens Base58, archivos extraídos ni valores de banderas. La carpeta `05-Evidencias/privado/` está excluida por `.gitignore`; no se debe quitar esa exclusión para publicar capturas o archivos sensibles.
