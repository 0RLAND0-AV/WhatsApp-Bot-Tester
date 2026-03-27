# 🧪 WhatsApp Bot Tester v5

Herramienta de automatización para testear bots de WhatsApp. Abre WhatsApp Web con Playwright, envía mensajes de prueba y captura las respuestas del bot, generando un log detallado de cada sesión.

---

## ⚠️ Requisitos del sistema

| Requisito | Detalle |
|-----------|---------|
| **Sistema operativo** | Windows 10 / 11 (el script usa `msvcrt`, exclusivo de Windows) |
| **Python** | 3.9 o superior |
| **Microsoft Edge** | Instalado en `C:\Program Files (x86)\Microsoft\Edge\Application\` |
| **WhatsApp** | Cuenta activa con acceso a WhatsApp Web |

---

## 🚀 Instalación paso a paso

### 1. Clonar o descargar el proyecto

```bash
git clone https://github.com/0RLAND0-AV/WhatsApp-Bot-Tester.git
```
---

### 2. Crear el entorno virtual

```bash
python -m venv venv
```

---

### 3. Activar el entorno virtual

```bash
# Windows (CMD)
venv\Scripts\activate.bat

# Windows (PowerShell)
venv\Scripts\Activate.ps1
```

Sabrás que está activo cuando veas `(venv)` al inicio de tu terminal.

---

### 4. Instalar dependencias

```bash
pip install -r requirements.txt
```

---

### 5. Instalar los navegadores de Playwright

```bash
playwright install chromium
```

> **Nota:** Aunque el script usa Edge, Playwright necesita sus propios binarios. El script lanza Edge directamente mediante `executable_path`.

---

## ⚙️ Configuración

Antes de ejecutar, abre `bot_tester5.py` y ajusta los valores en la sección **CONFIGURACIÓN GLOBAL** (líneas 14–21):

```python
EDGE_PATH    = r"C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe"
SESSION_DIR  = "./wa_session"   # carpeta donde se guarda la sesión de WA, se crea automaticamente en el directorio donde tengas el archivo bot_tester5.py
BOT_NUMBER   = "591XXXXXXXXX"             # número del bot a testear (sin +)

# AJUSTA ESTOS PARAMETROS A TU CONVENIENCIA.
BUFFER_SECS  = 7    # segundos que espera tu buffer de n8n antes de procesar
BUFFER_EXTRA = 2    # margen adicional tras el buffer
LISTEN_SECS  = 8    # segundos escuchando respuesta después del buffer
DELAY_RAPIDO = 0.2  # delay entre msgs en tests de spam/rate (segundos)
DELAY_NORMAL = 0.3  # delay entre msgs en tests normales (segundos)
```

---

## ▶️ Ejecución

```bash
python bot_tester5.py
```

La primera vez (o si la sesión expiró), Edge abrirá WhatsApp Web y pedirá escanear el código QR. La sesión se guarda en `SESSION_DIR` para usos futuros.

---

## 🗂️ Menú de tests

```
╔══════════════════════════════════════════════╗
║        🧪 WhatsApp Bot Tester v5             ║
╠══════════════════════════════════════════════╣
║  1. Mensajes básicos  (1x1 con buffer)       ║
║  2. Rate limit  — msgs muy rápidos           ║
║  3. Mensajes repetidos                       ║
║  4. Prompts adversariales (1x1 con buffer)   ║
║  5. Caracteres raros / Unicode (1x1)         ║
║  6. Flujo conversacional (interrupciones)    ║
║  7. Test anti-spam (simula bot real)         ║
║  8. Test tiempo de respuesta                 ║
║  9. TODOS los tests seguidos                 ║
║  0. Salir                                    ║
╚══════════════════════════════════════════════╝
```

Durante cualquier test, presiona **`Q`** para detenerlo y volver al menú.

---

## 📄 Logs

Cada sesión genera (o actualiza) un archivo `bot_tester5.log` en la misma carpeta del script. Contiene timestamps, nivel de log y detalle de cada mensaje enviado y respuesta capturada.

---

## 📁 Estructura del proyecto

```
whatsapp-bot-tester/
├── bot_tester5.py          # Script principal
├── requirements.txt        # Dependencias de Python
├── README.md               # Este archivo
├── bot_tester5.log         # Generado automáticamente al ejecutar
└── wa_session_XXXXXXX/     # Generado automáticamente (sesión de WhatsApp)
```

---

## 🛑 Solución de problemas

| Problema | Solución |
|----------|----------|
| `No se pudo lanzar Edge` | Verifica que `EDGE_PATH` apunta al ejecutable correcto |
| `Timeout esperando WhatsApp Web` | Escanea el QR antes de que expire (120 segundos) |
| `No se pudo abrir el chat` | Verifica que `BOT_NUMBER` es correcto y tiene WhatsApp |
| `msvcrt` not found | Este script solo funciona en **Windows** |
| Sin respuestas capturadas | Aumenta `BUFFER_SECS` o `LISTEN_SECS` según la velocidad de tu bot |

---

## 📦 Dependencias

Ver `requirements.txt`. La única dependencia externa es:

- **`playwright`** — automatización de navegadores

---

## 📝 Notas

- La carpeta `wa_session` contiene tu sesión activa de WhatsApp. **No la compartas.**
- El script fue diseñado para testear bots conectados a **n8n** u orquestadores similares con buffer de mensajes.
