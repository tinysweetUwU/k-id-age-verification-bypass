# k-ID Age Verification Bypass

[![Support](https://img.shields.io/discord/1557983883704795217?style=for-the-badge&logo=discord&logoColor=white&label=Support&color=5865F2)](https://discord.gg/wkwsthag5D)
[![Status](https://img.shields.io/badge/Status-Working-success?style=for-the-badge)](https://discord.gg/wkwsthag5D)

> Bot de Discord que completa automáticamente la **k-ID Age Verification**.

**Idiomas:** [English](README.md) · [Tiếng Việt](README.vi.md) · [中文](README.zh.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Español](README.es.md)

<a href="https://ko-fi.com/tinysweet"><img src="https://storage.ko-fi.com/cdn/kofi2.png?v=3" width="145" alt="Support me on Ko-fi"></a>

---

### Inicio rápido

1. Únete al servidor de soporte → [https://discord.gg/wkwsthag5D](https://discord.gg/wkwsthag5D)
2. Obtén una key (cómprala o gana en sorteo)
3. Genera un enlace de verificación con el script
4. Ve al canal de comandos y ejecuta los comandos
5. El bot responde **Success** → revisa tu cuenta

### Contacto & Key

- Contacto: **`tinysweet._.`**
- Comprar key: únete al servidor y envía DM a `tinysweet._.`
- Key gratis: participa en los sorteos del servidor

**Servidor de soporte:** [https://discord.gg/wkwsthag5D](https://discord.gg/wkwsthag5D)  
**Canal de comandos:** [Haz clic aquí](https://discord.com/channels/1557983883704795217/1558457990259155034)

### Planes disponibles

| Plan         | Detalles                     |
|--------------|------------------------------|
| `trial`      | 24 horas (con límite de tiempo) |
| `1 day`      | 1 día                        |
| `7 day`      | 7 días                       |
| `30 day`     | 30 días                      |
| `lifetime`   | Permanente, sin caducidad    |

> Consulta todos los planes y detalles en el sitio web: [https://tizenteam.xyz](https://tizenteam.xyz)

> Actualmente soporta **Credit Card**, **AgeKey** e **ID Scan**.  
> Para **ID Scan**, selecciona **Vietnamese (`vi`)** en **Locale** antes de generar el enlace.  
> Para **Credit Card** y **AgeKey**, deja **Locale** en **Default (no override)**.  
> Otros métodos devolverán `Unsupported method`.

### Requisitos

- Discord Web: [discord.com/app](https://discord.com/app)
- Navegador Chromium (Chrome / Edge / Brave) — Firefox también funciona
- Consola (F12)

### Uso

**Paso 1 – Generar el enlace**

1. Abre Discord en el navegador e inicia sesión con la cuenta que quieres verificar
2. Pulsa **F12** → abre la pestaña **Console**
3. Escribe `allow pasting` y pulsa Enter
4. Pega el **script completo** (ver [English README](README.md) al final) y pulsa Enter
5. Haz clic en el icono flotante → abre el panel
6. Selecciona el método de verificación:
   - **ID Scan**:establece **Locale** a **Vietnamese (`vi`)** antes de generar el enlace
   - **Credit Card** / **AgeKey**: deja **Locale** en **Default (no override)**
7. Haz clic en **Generate verification link**
8. El enlace se copia automáticamente. Si no, haz clic en **Copy**

![Generate verification link](panel%20generate%20link.png)

**Paso 2 – Canjear tu key** *(salta si ya la canjeaste)*

Ve al canal de comandos:  
👉 [https://discord.com/channels/1557983883704795217/1558457990259155034](https://discord.com/channels/1557983883704795217/1558457990259155034)

> Si ya tienes una key y ya ejecutaste `/redeem`, salta este paso.

Ejecuta el comando:

```
/redeem key:tu-key-aqui
```

> Reemplaza `tu-key-aqui` por la key real que recibiste.

![Redeem key](redeem%20key.png)

**Paso 3 – Verificar el enlace**

En el mismo canal, ejecuta:

```
/verify link:https://family.k-id.com/verify?token=...
```

![Verify link](verify%20link.png)

**Paso 4 – Éxito**

El bot responderá con un mensaje de éxito:

![Success](success.png)

### Guía en vídeo

[![Guía completa en vídeo paso a paso](https://img.youtube.com/vi/c6zHyAJZEvM/maxresdefault.jpg)](https://www.youtube.com/watch?v=c6zHyAJZEvM)

> Ver la guía completa paso a paso: [https://www.youtube.com/watch?v=c6zHyAJZEvM](https://www.youtube.com/watch?v=c6zHyAJZEvM)

### Métodos de verificación

| Method ID | Título       | Vendor | Proveedor        | Soporte del bot |
|-----------|--------------|--------|------------------|-----------------|
| 5         | Credit Card  | 1      | Provided by k-ID | Sí (locale predeterminado) |
| 3         | Video Selfie | 1      | Provided by k-ID | No |
| 1         | ID Scan      | 1      | Provided by k-ID | Sí (elegir **Vietnamese (`vi`)** antes de generar) |
| 10        | AgeKey       | 1      | Provided by k-ID | Sí (locale predeterminado) |

Planes y detalles: [https://tizenteam.xyz](https://tizenteam.xyz)

### Solución de problemas

| Problema                             | Solución                                                                |
|--------------------------------------|-------------------------------------------------------------------------|
| Verification module unavailable      | Recarga la página y vuelve a ejecutar el script                         |
| Request timed out after 20 seconds   | La API de Discord está lenta o bloqueada. Revisa la pestaña Network     |
| Pegar bloqueado en la consola        | Escribe `allow pasting` primero                                         |
| El icono no aparece                  | El script puede haber fallado. Revisa la consola                        |
| El enlace se abre pero falla la verificación | El enlace está vinculado a la sesión. Genéralo desde la misma cuenta |
| El bot dice "No active key"          | Ejecuta `/redeem` primero, o pide una key a `tinysweet._.`              |
| El bot dice "Link expired"           | Genera un enlace nuevo y vuelve a hacer `/verify`                       |

> El script completo está al final del [English README](README.md).

### Aviso legal

Este proyecto es una herramienta comunitaria independiente y **no está afiliado, respaldado ni vinculado a Discord, k-ID, Stripe, Veratad ni a ningún otro proveedor**. Todos los nombres, logotipos y marcas pertenecen a sus respectivos titulares.

El contenido se proporciona **tal cual**, sin garantía de ningún tipo. El usuario es responsable de cumplir los términos y normas de los servicios que utilice.

### Aviso DMCA y solicitud de retirada

El aviso legal declara titularidad y falta de afiliación. **No es un aviso DMCA**. Según 17 U.S.C. § 512(c)(3), el titular de derechos o su representante autorizado envía una notificación escrita para solicitar la retirada de material presuntamente infractor.

Para enviar una solicitud de retirada sobre este repositorio, contacta con **`tinysweet._.`** en Discord e incluye:

- Tu firma o firma electrónica
- Identificación de la obra protegida
- La ruta exacta del archivo o contenido en este repositorio
- Tus datos de contacto
- Declaración de buena fe de que el uso no está autorizado
- Declaración de que la información es exacta y de que tienes autorización para actuar en nombre del titular

Las solicitudes válidas se revisarán y atenderán con prontitud.

```
