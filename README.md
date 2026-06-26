# PulseChatAiv2
Chatbot de Telegram para creadores de Fanvue con avatares IA. Sistema de ventas automatizado con detección de intención de compra, escalación de contenido y CTA inteligente. Escalable de $0 a $10k/mes. Stack: Python, Groq API, ChromaDB. Versión económica y mejorada de PulseChatAI.

# PulseChatAiv2

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Telegram](https://img.shields.io/badge/Telegram-2CA5E0?logo=telegram&logoColor=white)](https://telegram.org)

Chatbot de Telegram inteligente para creadores de contenido en Fanvue. 
Diseñado específicamente para avatares IA, con sistema de ventas automatizado 
y escalación de contenido progresiva.

**Versión mejorada de PulseChatAI**: Más económica, más simple, enfocada en conversión.

---

## 🎯 ¿Para quién es esto?

- Creadores de Fanvue con avatares IA
- Agencias de modelos virtuales
- Cualquiera que quiera automatizar ventas de contenido adulto
- Quienes buscan escalar de $0 a $10k/mes sin contratar equipo

---

## ✨ Características

### Core
- 🤖 **Conversación IA** vía Groq API (Llama 3.1/Mixtral) - $0.0001 por mensaje
- 🧠 **Memoria RAG** con ChromaDB - recuerda conversaciones y preferencias
- 🎯 **Detección de intención** - identifica cuándo el usuario quiere comprar
- 🌡️ **Lead scoring** - clasifica usuarios en frío/tibio/caliente
- 💰 **CTA inteligente** - sabe exactamente cuándo ofrecer tu Fanvue

### Monetización
- 📸 **Escalación de fotos** - 4 niveles: casual → flirty → spicy → Fanvue
- 🎙️ **Voice notes** (opcional) - integración con ElevenLabs
- 🖼️ **Generación de imágenes** - Stable Diffusion API para contenido único
- 📊 **Precios dinámicos** - ajusta precios según temperatura del lead
- 🔄 **Re-engagement** - recupera usuarios inactivos automáticamente

### Optimizaciones v2
- ⚡ **Más rápido** - Groq en vez de RunPod (sin cold start)
- 💸 **Más barato** - ~$10-30/mes vs $200-500/mes
- 🔧 **Más simple** - menos dependencias, setup en 15 minutos
- 📈 **Analytics** - tracking de conversiones y métricas

---

## 🏗️ Arquitectura
Usuario (Telegram)
↓
Telethon Client
↓
Bot Engine (Python)
├── Intent Classifier (Groq)
├── Memory Manager (ChromaDB)
├── CTA Engine (Lógica de negocio)
└── Response Generator (Groq)
↓
Fanvue (Link de conversión)

---

## 📋 Requisitos

### Software
- Python 3.10+
- Cuenta de Telegram
- Cuenta en Groq (gratis $5 de crédito inicial)
- (Opcional) Cuenta OpenAI para embeddings
- (Opcional) Cuenta Replicate/SD para imágenes

### Hardware
- PC local o VPS básico ($5/mes suficiente)
- 2GB RAM mínimo
- Conexión estable a internet

---

## 🚀 Instalación Paso a Paso

### Paso 1: Clonar el repositorio

```bash
git clone https://github.com/TU_USUARIO/PulseChatAiv2.git
cd PulseChatAiv2
Paso 2: Crear entorno virtual
bash
# Windows
python -m venv venv
venv\Scripts\activate

# Linux/Mac
python3 -m venv venv
source venv/bin/activate
Paso 3: Instalar dependencias
bash
pip install -r requirements.txt
Paso 4: Configurar variables de entorno
Copia el archivo de ejemplo:

bash
cp .env.example .env
Edita .env con tus credenciales:

env
# === OBLIGATORIO ===

# Groq API (https://console.groq.com)
GROQ_API_KEY=gsk_tu_api_key_aqui

# Telegram (https://my.telegram.org)
TELEGRAM_API_ID=tu_api_id_numerico
TELEGRAM_API_HASH=tu_api_hash
TELEGRAM_PHONE_NUMBER=+549123456789

# Tu Fanvue
FANVUE_LINK=https://www.fanvue.com/tu-usuario
FANVUE_USERNAME=tu-usuario

# === OPCIONAL ===

# OpenAI (para embeddings de memoria)
OPENAI_API_KEY=sk-tu_key_aqui

# Replicate/Stable Diffusion (para generar imágenes)
REPLICATE_API_TOKEN=r8_tu_token_aqui

# ElevenLabs (para voice notes)
ELEVENLABS_API_KEY=sk_tu_key_aqui
ELEVENLABS_VOICE_ID=tu_voice_id

# Configuración del bot
ENVIRONMENT=development
LOG_LEVEL=INFO

Paso 5: Configurar tu Avatar
Edita config/avatar_config.py:

python
AVATAR_CONFIG = {
    "name": "TuNombre",
    "age": 22,
    "location": "Miami, FL",
    "bio": """
    Soy [Nombre], una chica de 22 años que ama la playa y la vida nocturna.
    Me encanta conectar con personas interesantes y compartir momentos especiales.
    """,
    
    "personality": {
        "traits": ["coqueta", "divertida", "misteriosa"],
        "tone": "casual",
        "emoji_usage": "moderate",
        "language": "es"  # o "en"
    },
    
    "content_strategy": {
        "min_messages_before_cta": 5,
        "max_photos_free": 3,
        "ppv_prices": {
            "photo": 5,
            "video": 15,
            "custom": 50
        }
    },
    
    "fanvue": {
        "link": "https://www.fanvue.com/tu-usuario",
        "is_free": False,
        "price": "$9.99/month"
    }
}
Paso 6: Preparar fotos
Crea la estructura de carpetas:

bash
mkdir -p photos/{casual,flirty,morning,night,spicy}
Coloca tus fotos:

photos/casual/ - Selfies normales (3-5 fotos)
photos/flirty/ - Poses coquetas (3-5 fotos)
photos/morning/ - Fotos "recién levantada" (2-3 fotos)
photos/night/ - Salida nocturna (2-3 fotos)
photos/spicy/ - Contenido hot (2-3 fotos, último nivel antes de Fanvue)
Paso 7: Ejecutar por primera vez
bash
python main.py
En la primera ejecución:

Te pedirá el código de verificación de Telegram (llega a tu app)
Creará las tablas de base de datos
Cargará la memoria RAG
🎮 Uso
Comandos disponibles
Una vez corriendo, el bot responde automáticamente a todos los mensajes privados de tu Telegram.

Comandos de administrador (enviados por ti):

/stats - Ver estadísticas de conversaciones
/broadcast [mensaje] - Enviar mensaje masivo
/setprice [tipo] [precio] - Cambiar precios dinámicamente
/testcta [user_id] - Forzar CTA para testing
Flujo de conversación típico
Usuario: "Hola hermosa"
Bot: "¡Hola! 😊 ¿Cómo estás? Me encanta que me escribas"

[5-10 mensajes de conversación...]

Bot detecta intención de compra
Bot: "Tengo fotos exclusivas que no subo a redes... ¿Te interesa? 🔥"
[Envía foto de nivel flirty]

Usuario: "Muéstrame más"
Bot: "Esto y mucho más está en mi Fanvue bebé 💕"
[Envía link con CTA]

Usuario: "Quiero algo personalizado"
Bot: "Puedo hacer un video especial para ti... son $50 💋"
[Genera video con IA o notifica al admin]
