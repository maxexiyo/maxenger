# Maxenger

Chat web independiente con amigos, fiestas (servidores), llamadas, bots y mucha personalización. Hecho por una sola persona, por diversion y gusto. 

> Proyecto personal en desarrollo. Puede cambiar, tener errores o cortes si lo pruebas no esperes a que sea perfecto o funcione completamente bien :v.

---

## ¿Qué es?

Maxenger es una app de mensajería para el navegador (y se puede instalar como app desde el navegador, en celular o PC). Está pensada para platicar con tu gente, armar tus propios espacios y conectar bots (aun en desarrollo).

## Funciones

- **Mensajes directos** y **amistades** (solicitudes, bloqueos``).
- **Fiestas** (servidores) con canales, roles, invitaciones y menciones.
- **Llamadas** de voz y video (WebRTC, con soporte para STUN/TURN).
- **Archivos e imágenes** con compresión automática.
- **GIFs** (búsqueda con Klipy), **emojis y stickers personalizados**.
- **Vistas previas de enlaces**.
- **Perfiles** con avatar, banner, biografía, estado personalizado y etiquetas.
- **Actividad en el perfil:** lo que escuchas y lo que juegas (ver [Presencia](#presencia)).
- **Notificaciones push** y **PWA** instalable.
- **Bots:** crea tu bot, usa su token con la API o con webhooks. Esto aun en desarrollo
- **Temas** y personalización de la interfaz.

## Presencia

Maxenger puede mostrar en tu perfil lo que estás haciendo:

- **Escuchando:** con tu usuario de Last.fm, o vincula con el bot maxia tu cuenta de discord con maxenger para mostrar la música que se muestra en tu actividad de Discord (no afiliado a discord).
- **Jugando:** el juego que tengas abierto, con el tiempo que llevas.
- Para la parte de Discord, vincula tu cuenta de maxenger en **Ajustes → Conexiones → Discord**. Está apagado por defecto y lo controlas tú.


## Estructura

```
backend/
  src/
    server.js        arranque del servidor
    routes/          rutas de la API (/api/v1) y de bots (/api/bot/v1)
    services/        lógica de cada función
    config/db.js     conexión a la base de datos
    realtime.js      eventos en tiempo real (Socket.IO)
frontend/
  app.html           la app
  login.html         inicio de sesión y registro
  terminos.html      términos de uso
  privacidad.html    política de privacidad
  js/ css/           código y estilos
```





> posiblemente en el futuro libere el codigo en el repo


## Bots

Cada bot tiene un token que se crea en la página de bots. La API de bots vive en `/api/bot/v1` y también se pueden recibir eventos por webhook o en tiempo real.

## Privacidad y términos
los añadi por si acaso 
- [Términos de uso](https://maxenger.dpdns.org/terminos.html)
- [Política de privacidad](https://maxenger.dpdns.org/privacidad.html)

## Contacto

- Mensaje directo a **maxexiyo** en Maxenger
- Correo: maxexiyo5@gmail.com
- Discord: https://discord.gg/wPcxUTBtp
