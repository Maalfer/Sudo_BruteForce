# Sudo_BruteForce
**Script hecho en bash para realizar un ataque de fuerza bruta a un usuario de un sistema Linux**

Se ejecuta de la siguiente forma:

```bash
bash Linux-Su-Force.sh mario /usr/share/wordlists/rockyou.txt
```

Opciones:

| Opción | Descripción |
| --- | --- |
| `-t`, `--timeout SEGUNDOS` | Tiempo máximo por intento (por defecto: `0.5`). Bájalo (p. ej. `-t 0.1`) si quieres más velocidad, súbelo si el sistema va lento y descarta contraseñas válidas. |
| `-j`, `--jobs NUM` | Contraseñas probadas en paralelo (por defecto: `1`, secuencial). `NUM > 1` requiere bash >= 4.3. Acelera el ataque, pero aumenta el riesgo de bloqueo de cuenta (ver Advertencias). |
| `-s`, `--skip NUM` | Omitir las primeras `NUM` líneas del diccionario. Útil para reanudar un ataque interrumpido con Ctrl+C desde la última línea probada. |
| `-h`, `--help` | Muestra la ayuda. |

Códigos de salida:

- `0` — Contraseña encontrada.
- `1` — Error de uso o del entorno (argumentos inválidos, diccionario inexistente, usuario inexistente, ejecución como root...).
- `2` — Diccionario agotado sin encontrar la contraseña.
- `130` — Interrumpido por el usuario (Ctrl+C / SIGTERM / SIGHUP).
![image](https://github.com/Maalfer/Sudo_BruteForce/assets/96432001/8fb151eb-4e87-4521-9dc2-db8ba9a5e41a)

En caso de encontrarse la contraseña dentro del diccionario, se limpiará la pantalla y se mostrará dicha contraseña:

![image](https://github.com/Maalfer/Sudo_BruteForce/assets/96432001/5cd106b8-cdd3-4d96-866a-8e435ed30f50)

Comprobamos su correcto funcionamiento:

![image](https://github.com/Maalfer/Sudo_BruteForce/assets/96432001/33deb32e-54a6-4a18-9ac5-6d646f3e6e22)


Comprobamos también el correcto funcionamiento de las excepciones, donde en caso de haber un error al proporcionar los parámetros, se imprimen unas instrucciones:

![image](https://github.com/Maalfer/Sudo_BruteForce/assets/96432001/8b3e11b9-314d-45b5-8fdc-04f1e2867f95)

## Requisitos

- Linux con `su` (util-linux) y GNU coreutils (`timeout`, `tail`, `mktemp`).
- bash >= 4.3 solo si se usa `-j/--jobs` con más de 1 intento en paralelo.
- El usuario objetivo debe existir en el sistema (el script lo comprueba).
- No ejecutar como root: en ese caso `su` no pide contraseña y los resultados no serían válidos (el script lo detecta y aborta).

## Advertencias

- Usa este script únicamente en sistemas propios o con autorización explícita (laboratorios, CTF, auditorías autorizadas).
- Los intentos fallidos quedan registrados en los logs de autenticación del sistema (`/var/log/auth.log`, `journalctl`).
- Si el sistema usa `pam_faillock` o `pam_tally2`, la cuenta puede bloquearse tras N intentos fallidos y el resto del diccionario dejará de tener efecto. El modo paralelo (`-j`) acelera el ataque pero también hace llegar antes a ese límite.
- Si interrumpes el ataque (Ctrl+C), el resumen indica cuántas líneas se probaron; usa `-s/--skip` con ese número para reanudar donde lo dejaste.
