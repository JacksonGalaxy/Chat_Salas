# Chat por salas (TCP + TLS)

Sistema de mensajería por línea de comandos con servidor concurrente, salas, registro/login con hash y salt, y canal cifrado con TLS.
Python 3.8+ sin dependencias externas. Para generar certificados se necesita `openssl`.

## Contenido

```
ChatSalas/
├── server.py        Servidor concurrente
├── client.py        Cliente de consola
├── protocol.py      Formato de mensajes y códigos de error
├── security.py      Validación, hash con salt, control de intentos
├── gen_cert.py      Genera el certificado con openssl
├── certs/           server.crt (se copia a los clientes) y server.key (solo en el servidor)
└── data/users.json  Cuentas (usuario, salt, hash)
```

## 1. Instalación en Ubuntu (en cada PC)

```bash
sudo apt update
sudo apt install -y python3 openssl unzip
```

## 2. PC del servidor

```bash
unzip ChatSalas.zip
cd ChatSalas

# Ver la IP de esta PC
hostname -I

# Regenerar el certificado incluyendo esa IP
python3 gen_cert.py --ip <IP_SERVIDOR> --force

# Abrir el puerto (solo si el firewall está activo)
sudo ufw allow 5000/tcp

# Iniciar el servidor (con TLS)
python3 server.py
```

Para comprobar que el certificado incluye la IP:

```bash
openssl x509 -in certs/server.crt -noout -ext subjectAltName
```

## 3. PCs cliente

Copiar desde el servidor, conservando la carpeta `certs/`:

```
client.py
protocol.py
certs/server.crt
```

> Si se vuelve a generar el certificado, hay que copiar de nuevo `server.crt` a todos los clientes.
> **Nunca** copies `server.key` a los clientes.

```bash
python3 client.py <IP_SERVIDOR>
```

Opciones: `--port N` (por defecto 5000), `--no-tls`, `--cert RUTA`.

## 4. Prueba rápida en una sola PC

Abre 4 terminales dentro de `ChatSalas/`:

```bash
# Terminal 1
python3 server.py

# Terminales 2, 3 y 4 (se conectan a 127.0.0.1 por defecto)
python3 client.py
```

## 5. Comandos del cliente

| Comando | Qué hace |
|---|---|
| `/register usuario` | Crea una cuenta (la contraseña se pide aparte, sin mostrarse) |
| `/login usuario` | Inicia sesión |
| `/create sala` | Crea una sala |
| `/join sala` | Entra a una sala |
| `/leave` | Sale de la sala |
| `/rooms` | Lista las salas |
| `/users` | Lista los usuarios de la sala actual |
| `/help` | Muestra la ayuda |
| `/quit` | Cierra la sesión |
| texto libre | Se envía a todos los de tu sala |

Ejemplo:

```
/register ana
/login ana
/create lab1
/join lab1
hola a todos
```

## 6. Versión sin cifrar (capturas de Wireshark)

Solo para demostrar qué se ve en la red sin TLS. Usuarios, contraseñas y mensajes viajan en texto plano.

```bash
python3 server.py --no-tls
python3 client.py <IP_SERVIDOR> --no-tls
```

Servidor y clientes deben usar el **mismo modo**.

## 7. Wireshark en Ubuntu

```bash
sudo apt install -y wireshark
sudo usermod -aG wireshark $USER    # responde "Sí" al instalar; luego cierra sesión y vuelve a entrar
wireshark
```

- Servidor y cliente en la misma PC: capturar en la interfaz `lo`.
- PCs distintas: capturar en la interfaz de red (`ip -br a` para verla).
- Filtro de visualización: `tcp.port == 5000`
- Conversación completa: clic derecho en un paquete → **Follow → TCP Stream**.

Útiles según la captura:

| Qué mostrar | Filtro |
|---|---|
| Contraseña en texto plano (sin cifrar) | `tcp contains "password"` |
| Mensajes en texto plano (sin cifrar) | `tcp contains "MSG"` |
| Saludo TLS (cifrado) | `tls.handshake` |
| Datos cifrados (cifrado) | `tls.record.content_type == 23` |

Alternativa por terminal (el archivo se abre después en Wireshark):

```bash
sudo tcpdump -i any -w captura.pcap tcp port 5000
```

## 8. Solución de problemas

| Síntoma | Causa y solución |
|---|---|
| `IP address mismatch, certificate is not valid for ...` | El certificado no incluye esa IP. En el servidor: `python3 gen_cert.py --ip <IP_SERVIDOR> --force` y copiar el nuevo `server.crt` a los clientes |
| `El servidor no está disponible` | El servidor no está corriendo, la IP es incorrecta o el firewall bloquea: `sudo ufw allow 5000/tcp` |
| `WRONG_VERSION_NUMBER` | Servidor y cliente están en modos distintos (uno con `--no-tls` y el otro no) |
| `No se encontró el certificado o la llave` | Falta `certs/`; ejecuta `python3 gen_cert.py` |
| `Address already in use` | El puerto está ocupado: `ss -ltnp \| grep 5000`, o usa otro con `--port 5001` en ambos |
| `[ERROR 121]` | Demasiados intentos fallidos; espera 60 segundos |
| `[ERROR 126]` | Demasiados registros desde esa IP; espera unos minutos |
| `openssl: command not found` | `sudo apt install -y openssl` |

## 9. Protocolo

Un objeto JSON UTF-8 por línea (`\n`), siempre con el campo `type`.
Errores: `{"type":"ERROR","code":100,"message":"..."}`.
El servidor agrega el `username` a cada mensaje de chat; el cliente nunca lo envía.

| Comando | `type` | Estado requerido |
|---|---|---|
| `/register` | `REGISTER` | CONECTADO |
| `/login` | `LOGIN` | CONECTADO |
| `/create` | `CREATE` | AUTENTICADO / EN_SALA |
| `/join` | `JOIN` | AUTENTICADO / EN_SALA |
| `/leave` | `LEAVE` | EN_SALA |
| `/rooms` | `LIST` | AUTENTICADO / EN_SALA |
| `/users` | `USERS` | EN_SALA |
| texto libre | `MSG` | EN_SALA |
| `/quit` | `QUIT` | cualquiera |

Servidor → cliente: `WELCOME`, `REGISTER_SUCCESS`, `LOGIN_SUCCESS`, `ROOM_CREATED`, `JOIN_SUCCESS`, `LEAVE_SUCCESS`, `ROOM_LIST`, `USER_LIST`, `MESSAGE`, `SYSTEM`, `QUIT`, `ERROR`.

### Códigos de error

| Código | Significado |
|---|---|
| 100 | Comando desconocido |
| 101 | Formato de mensaje inválido |
| 102 | Datos inválidos |
| 110 | Debes iniciar sesión |
| 111 | Ya has iniciado sesión |
| 120 | Usuario o contraseña incorrectos |
| 121 | Demasiados intentos (bloqueo temporal) |
| 122 | El usuario ya tiene una sesión activa |
| 123 | El usuario ya existe |
| 124 | Nombre de usuario inválido |
| 125 | Contraseña inválida |
| 126 | Demasiados registros desde la IP |
| 127 | Máximo de usuarios registrados |
| 130 | Nombre de sala inválido |
| 131 | La sala ya existe |
| 132 | La sala no existe |
| 133 | No perteneces a ninguna sala |
| 134 | Debes unirte a una sala para enviar mensajes |
| 135 | Máximo de salas alcanzado |
| 136 | Ya estás en esa sala |
| 140 | Mensaje inválido (vacío, > 500 caracteres o con caracteres de control) |
| 141 | Mensajes enviados demasiado rápido |
| 199 | Error interno del servidor |

## 10. Parámetros de seguridad

| Parámetro | Valor |
|---|---|
| Hash de contraseña | PBKDF2-HMAC-SHA256, 600 000 iteraciones, salt aleatorio de 16 bytes por usuario |
| Intentos fallidos | 5 por (IP, usuario) → bloqueo de 60 s; 20 por IP en total |
| Registros | 10 por IP cada 10 min; máx. 500 usuarios |
| Usuario | 3–20 caracteres `[A-Za-z0-9_]`, único sin distinguir mayúsculas |
| Contraseña | 8–128 caracteres imprimibles |
| Mensaje | 1–500 caracteres, sin caracteres de control |
| Velocidad | 5 mensajes/s sostenidos, ráfaga de 10 |
| Tiempos | Saludo TLS 10 s; inactividad 30 min |
| TLS | TLS 1.2 mínimo; el cliente verifica certificado y dirección (SAN) |
| Límites | 100 conexiones, 50 salas |
