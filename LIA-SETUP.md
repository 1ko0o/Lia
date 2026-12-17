# LÍA — primera versión experimental

Adaptación de [OpenVision](https://github.com/rayl15/OpenVision) bajo su licencia MIT, conservada en LICENSE. Para iPhone compatible con iOS 18+ y Ray-Ban Meta; la conexión física y la instalación aún deben verificarse.

## Uso previsto

1. En Ajustes selecciona OpenAI (API oficial) e introduce una clave propia. La configuración comienza sin credenciales; la app utiliza el Keychain para las claves. No se recomienda compartir credenciales ni usar endpoints privados/no oficiales.
2. Registra los lentes en Settings → Glasses, concede los permisos que decidas y usa Install/Update Glasses App cuando esté disponible.
3. En la pantalla de voz activa la escucha. Di «Hola Lía», espera el aviso de activación y después pregunta «¿Qué ves?», «Toma una foto», «Lee esta etiqueta» o «¿Cómo está el clima?». Si no detecta la frase, pulsa el orbe.
4. Para probar Realtime con una clave API: «Inicia el video» y, para cerrar la cámara, «Detén el video». Si el comando no responde, cierra el modo desde la interfaz. El reconocimiento de voz y la interfaz no son una localización completa; ciertas opciones o respuestas del sistema todavía están en inglés.

LÍA no reemplaza el firmware de Meta, no es una escucha garantizada desde cualquier pantalla y no tiene acceso automático al historial o memoria de ChatGPT. Usa la configuración de instrucciones y memorias dentro de la app. Las fotos y voz que envíes a un backend cloud salen del dispositivo; evita compartir datos ajenos, confidenciales o sensibles sin autorización. La app heredada conserva funciones opcionales, incluyendo almacenamiento de conversaciones y búsqueda web; revisa sus ajustes y permisos. La suscripción Plus no incluye créditos de API.

## Compilar desde Windows

La rama experimental mantiene el proyecto Xcode y el workflow CI existente (.github/workflows/ci.yml). En GitHub, abre Actions y habilita los workflows si el fork lo pide. La CI de una pull request hacia main compila para un dispositivo iOS genérico sin firma ni credenciales. No instala la app, ni ejecuta las pruebas en el iPhone. Consulta el resultado y corrige cualquier fallo antes de pagar servicios.

## Instalación de una beta (pendiente)

Ruta recomendada a evaluar: macOS en GitHub Actions u otro servicio, firmado con Apple Developer Program y distribución personal mediante TestFlight. Apple exige membresía para TestFlight (99 USD/año o moneda local). Una cuenta gratuita permite pruebas directas con Xcode y un dispositivo, pero por sí sola no resuelve la firma e instalación remotas ni la compatibilidad con Meta.

Antes de contratar:
- Verifica que puedes acceder al [portal de Meta Wearables](https://wearables.developer.meta.com/) y crear/configurar un proyecto compatible con tus lentes y región. Sigue SETUP.md para Apple Team ID, Meta App ID, token de cliente, permiso de cámara y esquema de URL.
- Confirma acceso a [Apple Developer](https://developer.apple.com/account/) y si ya dispones de membresía. La cuenta Apple gratuita y la membresía de pago son distintas.
- Cuando la compilación sin firma esté confirmada y exista un método de firma autorizado, se preparará un pipeline separado de archivo, firma y distribución privada. No introducir certificados, tokens, claves API, perfiles ni datos personales en el repositorio público; usar almacenamiento seguro de credenciales. El token de cliente de Meta se incorpora a la app según su SDK, no es una clave privada de servidor.

No hay todavía una IPA firmada ni una instalación verificada. Las primeras pruebas en hardware deben comprobar conexión, audio, foto, cierre de la cámara y español. El workflow heredado compila el target de pruebas pero no las ejecuta en un dispositivo.
