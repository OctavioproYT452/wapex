# Whatsapp Apex

Cliente de mensajería para Android hecho con **Kotlin + Jetpack Compose**, con un motor **[Baileys](https://github.com/WhiskeySockets/Baileys) 7.3.1** que corre dentro de la app gracias a **[nodejs-mobile](https://github.com/digidem/nodejs-mobile) 24.24.0-0**.

Creado por **OctavioproYT452**.

> [!WARNING]
> Proyecto **no oficial**. No está afiliado, respaldado ni autorizado por WhatsApp ni por Meta. Usar clientes no oficiales va contra los términos de servicio de WhatsApp y **tu número puede ser suspendido**. Úsalo bajo tu propia responsabilidad, de preferencia con un número que no te importe perder.

## Funciones principales

- Chats con selección múltiple, respuesta, reenvío, destacados, mensajes fijados y respuesta automática.
- Estados: visor multimedia, reacciones, respuestas, menciones (experimental), fotos en HD y divisor de videos.
- Personalización: temas, fondos (también de video), estilos de emojis y efecto de cristal líquido.
- Dynamic Island (experimental), widget y recordatorios.
- Bloqueo de la app, copias de seguridad y registro del motor exportable.
- Verificación de compatibilidad en la primera apertura, con reparación del motor.

## Requisitos

| | |
| --- | --- |
| Para usar la app | Android 9 (API 28) o superior |
| Para compilar | [Termux](https://termux.dev) en un dispositivo arm64 (aarch64), internet y varios GB libres |

Arquitecturas del APK: `arm64-v8a`, `armeabi-v7a` y `x86_64`. No hay soporte para x86 de 32 bits. `arm64-v8a` se incluye siempre; las otras dos solo si el script logra prepararlas (dependen del paquete `ndk-multilib` de Termux).

## Compilar

Desde la carpeta del proyecto, en Termux:

```bash
bash build_apex.sh
```

El script instala las dependencias (Java, Android SDK, Gradle), descarga nodejs-mobile y Baileys, y firma el APK. El resultado queda en `dist/`.

| Opción | Efecto |
| --- | --- |
| `--beta` | Versión beta, instalable junto a la estable |
| `--arm64` | Solo arm64 (APK más ligero) |
| `--install` | Abre el instalador al terminar |

### Firma

Si no tienes clave, el script crea una en `~/.apex/`. **Guarda una copia y nunca la subas a GitHub**: sin ella no podrás actualizar la app instalada.

Para usar tu propia clave: `APEX_KEYSTORE`, `APEX_KS_PASS`, `APEX_KEY_ALIAS` y `APEX_KEY_PASS`.

## Vincular tu cuenta

Abre la app y vincúlala como dispositivo adicional, con código QR o con código de número de teléfono.

## Estructura

```
app/            App Android (interfaz y datos en Kotlin)
node/           Motor Baileys (main.js y parches)
native/         Puente JNI hacia libnode.so
emoji-styles/   Estilos de emojis descargables
build_apex.sh   Compilación completa en Termux
version.json    Aviso de actualizaciones de la app
```

## Privacidad y datos

La sesión y los chats se guardan en el dispositivo. No compartas los registros ni las copias de seguridad sin revisarlos: pueden contener datos personales.
