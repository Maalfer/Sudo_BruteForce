# Sudo_BruteForce

**Sudo_BruteForce** es una colección de scripts diseñados para realizar ataques de fuerza bruta sobre el comando `sudo` en sistemas Linux. Cada script está implementado en un lenguaje de programación diferente, ofreciendo diversas opciones según las preferencias y necesidades del usuario.

![image](howitworks.gif)


## Scripts Disponibles

- **Bash**: `Linux-Su-Force.sh`
- **Python**: `Linux-Su-Force.py`
- **C**: `Linux-Su-Force.c` -> Compiled [subru](https://github.com/j0rd1s3rr4n0/Sudo_BruteForce/releases/download/v1.0.0/subru)
- **Go**: `Linux-Su-Force.go`

## Requisitos Previos

- **Sistema Operativo**: Linux
- **Dependencias**: Varían según el script y el lenguaje utilizado.

## Uso General

Cada script puede ejecutarse desde la línea de comandos. A continuación, se detallan las instrucciones específicas para cada uno.

### Script en Bash: `Linux-Su-Force.sh`

**Descripción**: Este script realiza un ataque de fuerza bruta utilizando una lista de contraseñas para intentar acceder como superusuario (`su`).

**Requisitos**:
- Bash shell

**Uso**:
```bash
bash Linux-Su-Force.sh [usuario] [ruta_al_diccionario]
```

**Ejemplo**:
```bash
bash Linux-Su-Force.sh james /usr/share/wordlists/rockyou.txt
```

**Nota**: En caso de encontrar la contraseña correcta, el script limpiará la pantalla y mostrará la contraseña encontrada.

### Script en Python: `Linux-Su-Force.py`

**Descripción**: Este script en Python intenta realizar un ataque de fuerza bruta sobre `sudo` utilizando una lista de contraseñas proporcionada.

**Requisitos**:
- Python 3.x

**Uso**:
```bash
python3 Linux-Su-Force.py [ruta_al_diccionario]
```

**Ejemplo**:
```bash
python3 Linux-Su-Force.py passwords.txt
```

**Nota**: Asegúrate de tener el archivo de diccionario (por ejemplo, `rockyou.txt`) en la misma carpeta que el script o proporciona la ruta completa.

### Script en C: `Linux-Su-Force.c`

**Descripción**: Este programa en C realiza un ataque de fuerza bruta sobre `sudo` probando contraseñas desde un archivo de diccionario.

**Requisitos**:
- Compilador GCC

**Compilación**:
```bash
gcc -o subru Linux-Su-Force.c
```

**Uso**:
```bash
./subru [usuario] [ruta_al_diccionario]
```

**Ejemplo**:
```bash
./subru james /usr/share/wordlists/rockyou.txt
```


### Script en Go: `Linux-Su-Force.go`

**Descripción**: Este script en Go intenta realizar un ataque de fuerza bruta sobre `sudo` utilizando un archivo de contraseñas.

**Requisitos**:
- Go instalado en el sistema

**Compilación**:
```bash
go build Linux-Su-Force.go
```

**Uso**:
```bash
./Linux-Su-Force [usuario] [ruta_al_diccionario]
```

**Ejemplo**:
```bash
./Linux-Su-Force james /usr/share/wordlists/rockyou.txt
```

## Advertencia
Estos scripts están destinados únicamente para fines educativos y de auditoría en entornos controlados. El uso no autorizado de estas herramientas en sistemas ajenos es ilegal y está penado por la ley.

## Licencia
Este proyecto se distribuye bajo la licencia MIT. Consulta el archivo `LICENSE` para más detalles.
