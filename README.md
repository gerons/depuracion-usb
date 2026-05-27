# Guía para depurar aplicaciones web desde Android

Guía práctica para inspeccionar y depurar páginas web, PWAs y WebViews que corren en un dispositivo Android, desde tu Mac o directamente en el teléfono.

---

## 1. Preparar el dispositivo Android

### Activar Opciones de desarrollador
1. **Ajustes → Acerca del teléfono**
2. Pulsar 7 veces sobre **Número de compilación** hasta que aparezca "Ya eres desarrollador"
3. Volver atrás y entrar a **Ajustes → Sistema → Opciones de desarrollador**

### Activar Depuración USB
Dentro de Opciones de desarrollador:
- **Depuración USB** → ON
- (Opcional) **Depuración inalámbrica** → ON (Android 11+)
- (Opcional) **Mantener la pantalla encendida** → ON, útil mientras depuras

> Al conectar por primera vez al equipo, el teléfono pedirá autorizar la huella RSA. Marca "Permitir siempre" para no repetirlo.

---

## 2. Chrome DevTools por USB (el método estándar)

1. Conecta el teléfono a tu computadora por USB.
2. Abre Chrome en el teléfono y navega a tu app.
3. En tu computadora, abre Chrome y ve a `chrome://inspect/#devices`.
4. Verás el dispositivo y debajo cada pestaña abierta. Click en **inspect**.
5. Se abre un DevTools completo con la pantalla del móvil duplicada: consola, network, sources, elements, performance, etc.

> Si el dispositivo no aparece: revoca autorizaciones USB en el teléfono y reconecta, o prueba otro cable (muchos cables son solo de carga).

---

## 3. Depuración inalámbrica (ADB sobre Wi-Fi)

Útil cuando estás probando algo que requiere mover el teléfono o usar sensores.

### Android 11+ (método nativo)
1. Instala las Platform Tools (incluye `adb`):
   - **Mac:** `brew install android-platform-tools`
   - **Windows:** `choco install adb` (Chocolatey) o `scoop install adb` (Scoop). También puedes descargar las Platform Tools manualmente desde `https://developer.android.com/tools/releases/platform-tools` y agregar la carpeta al PATH.
   - **Linux:** `sudo apt install android-tools-adb` o equivalente.
2. En el teléfono: **Opciones de desarrollador → Depuración inalámbrica → Vincular dispositivo con código**
3. Anota IP, puerto y código de emparejamiento que muestra el teléfono.
4. En tu computadora:
   ```bash
   adb pair 192.168.100.X:PUERTO
   # te pedirá el código
   adb connect 192.168.100.X:PUERTO_CONEXION
   ```
5. Una vez conectado, `chrome://inspect` lo ve igual que por USB.

> **Windows: drivers USB.** Si `adb devices` no detecta el teléfono, instala los OEM USB drivers de tu fabricante (Samsung, Xiaomi, Motorola, etc.) o los Google USB Drivers desde el SDK Manager de Android Studio. En Mac y Linux generalmente no requieres drivers extra.

### Versiones anteriores (vía USB primero)
```bash
adb tcpip 5555
adb connect 192.168.100.X:5555
# ya puedes desconectar el USB
```

---

## 4. WebViews en apps híbridas (Capacitor, Cordova, Quasar Mobile)

Si embebes tu app Quasar en una WebView de Android, también puedes inspeccionarla, pero necesitas habilitarlo en el código nativo:

```java
// En MainActivity.java o donde inicialices la WebView
if (BuildConfig.DEBUG) {
    WebView.setWebContentsDebuggingEnabled(true);
}
```

En Capacitor/Cordova esto normalmente ya viene activo en builds de debug. Las WebViews aparecen en `chrome://inspect` bajo el nombre del paquete de la app.

---

## 5. Consolas embebidas (cuando no tienes Mac a la mano)

Para inspeccionar directo en el teléfono sin DevTools remoto.

### Eruda (recomendada)
Inyecta una consola flotante con tabs de console, network, elements, resources, info.

```html
<script>
  // Cargar solo en dev o cuando lo necesites
  if (location.search.includes('debug=1')) {
    var s = document.createElement('script');
    s.src = '//cdn.jsdelivr.net/npm/eruda';
    document.body.appendChild(s);
    s.onload = function() { eruda.init(); };
  }
</script>
```

Activas con `?debug=1` en la URL. Perfecto para probar en celulares de clientes.

### vConsole (alternativa de Tencent)
Más liviana, enfocada en logs. Similar inyección por script.

### Patrón sugerido para Quasar/Vue
En `quasar.config.js` o tu `main.ts`, condiciona la carga al modo dev o a un flag:

```js
if (import.meta.env.DEV || localStorage.getItem('eruda')) {
  import('eruda').then(({ default: eruda }) => eruda.init());
}
```

Así, en producción puedes activar la consola corriendo `localStorage.setItem('eruda','1')` desde un endpoint oculto.

---

## 6. Inspección de tráfico de red

Para ver llamadas a APIs (incluyendo HTTPS) que salen del teléfono.

### Opciones de proxy
- **Proxyman** (Mac/Windows/Linux, UI moderna, freemium — antes era solo Mac, hoy ya tiene versión Windows)
- **Fiddler Classic** (clásico de Windows, gratis) / **Fiddler Everywhere** (multiplataforma, freemium)
- **Charles Proxy** (clásico, multiplataforma)
- **mitmproxy** (CLI, gratis, multiplataforma, muy potente)

### Setup general
1. Levanta el proxy en tu computadora, anota IP y puerto (ej. `192.168.100.200:8080`).
2. En el teléfono: **Wi-Fi → red actual → editar → Proxy manual** → IP y puerto.
3. Navega desde el teléfono a `http://mitm.it` (mitmproxy) o `http://chls.pro/ssl` (Charles) para descargar el CA cert.
4. Instala el certificado: **Ajustes → Seguridad → Cifrado y credenciales → Instalar certificado → CA**.

### HTTPS en apps híbridas (importante)
A partir de Android 7, las apps no confían en CAs instalados por el usuario por defecto. Para tu app de debug agrega `android/app/src/debug/res/xml/network_security_config.xml`:

```xml
<network-security-config>
  <debug-overrides>
    <trust-anchors>
      <certificates src="system" />
      <certificates src="user" />
    </trust-anchors>
  </debug-overrides>
</network-security-config>
```

Y referéncialo en `AndroidManifest.xml` con `android:networkSecurityConfig="@xml/network_security_config"`.

---

## 7. Probar tu servidor de desarrollo local desde el móvil

> Ejemplo: la máquina de desarrollo está en `192.168.100.200`. Sustituye por la IP local de tu equipo. Tienes varias opciones:

### A. Mismo Wi-Fi (lo más simple)
1. Asegúrate que Vite/Quasar escuche en todas las interfaces, no solo `localhost`:
   ```bash
   quasar dev -H 0.0.0.0
   # o en quasar.config.js: devServer.host: '0.0.0.0'
   ```
2. Desde el teléfono navega a `http://TU_IP_LOCAL:9000` (o el puerto que uses).

> **Para encontrar tu IP local:**
> - **Mac/Linux:** `ifconfig | grep "inet "` en terminal, o System Settings → Network.
> - **Windows:** `ipconfig` en CMD/PowerShell, busca **IPv4 Address** bajo tu adaptador Wi-Fi/Ethernet.
> - El teléfono y la computadora deben estar en la **misma red Wi-Fi** y que el router no tenga "AP isolation" activado.

### B. HTTPS local con mkcert
Necesario para probar PWAs, service workers, geolocalización, cámara, etc.

**Instalación:**
- **Mac:** `brew install mkcert nss`
- **Windows:** `choco install mkcert` (Chocolatey) o con Scoop:
  ```bash
  scoop bucket add extras
  scoop install mkcert
  ```
- **Linux:** sigue las instrucciones en `https://github.com/FiloSottile/mkcert` (Snap, apt, o build desde fuente).

**Uso (igual en todos los sistemas):**
```bash
mkcert -install
mkcert TU_IP_LOCAL localhost
```

Esto genera dos archivos (`.pem` y `-key.pem`) que cargas en la config del dev server. En el teléfono, instala el CA root de mkcert (`mkcert -CAROOT` te dice dónde está) y pásalo al dispositivo (por correo, USB o servidor temporal).

### C. Tailscale (tu setup actual)
Como ya tienes Tailscale, instálalo en el teléfono y accede al servicio en la MagicDNS de tu Mac. Funciona aunque estés fuera de la LAN, sin abrir puertos.

### D. ngrok / Cloudflare Tunnel
Para exponer al exterior con HTTPS automático:
```bash
ngrok http 9000
```
Útil para mostrar avances a clientes o probar webhooks contra tu dev server.

---

## 8. Auditorías móviles con Lighthouse

Desde DevTools (con la pestaña remota inspeccionada):
- Tab **Lighthouse** → modo **Mobile** → Generate report.

Te da métricas de performance, accesibilidad, PWA, SEO, simulando 4G y un CPU lento. Útil para tus dashboards Quasar antes de entregarlos.

Alternativa rápida online: `https://pagespeed.web.dev/`.

---

## 9. Firefox para Android (alternativa a Chrome)

Si necesitas probar en otro motor:
1. Usa **Firefox Nightly** o **Firefox Beta** (la estable no permite debug remoto).
2. En el móvil: ajustes → **Remote debugging via USB** → ON.
3. En Firefox de escritorio: `about:debugging` → **Setup → USB devices**.

---

## 10. Tips prácticos y troubleshooting

| Problema | Solución |
|---|---|
| `chrome://inspect` no muestra el dispositivo | Cambia cable, revoca autorizaciones USB, reinicia adb (`adb kill-server && adb start-server`) |
| La pestaña aparece pero "inspect" no abre nada | Versión de Chrome desktop más vieja que la del teléfono. Actualiza el desktop |
| WebView no aparece | Falta `setWebContentsDebuggingEnabled(true)` o no es build debug |
| Console.log no muestra objetos profundos | Usa `JSON.stringify(obj, null, 2)` o el panel Sources con breakpoints |
| Touch events no se simulan bien en DevTools desktop | Usa el modo "device" en DevTools con touch emulation, o prueba directo en el teléfono |
| El service worker queda cacheado | DevTools → Application → Service Workers → "Update on reload" + "Bypass for network" |
| Cambios de CSS no se reflejan | Disable cache (con DevTools abierto), o agrega `?v=timestamp` al asset |
| Network panel vacío | El panel solo captura desde que se abre. Recarga la página con DevTools ya abierto |

### Atajos útiles dentro del DevTools remoto

| Acción | Mac | Windows / Linux |
|---|---|---|
| Abrir DevTools | `Cmd+Opt+I` | `Ctrl+Shift+I` o `F12` |
| Command palette | `Cmd+Shift+P` | `Ctrl+Shift+P` |
| Toggle device mode | `Cmd+Shift+M` | `Ctrl+Shift+M` |
| Buscar archivo en sources | `Cmd+P` | `Ctrl+P` |
| Buscar texto en todos los recursos | `Cmd+Shift+F` | `Ctrl+Shift+F` |
| Inspeccionar elemento | `Cmd+Shift+C` | `Ctrl+Shift+C` |
| Recargar ignorando caché | `Cmd+Shift+R` | `Ctrl+Shift+R` |
| Consola en cualquier panel | `Esc` | `Esc` |

---

## Flujo recomendado para tu workflow Quasar

1. `quasar dev -H 0.0.0.0 --https` con mkcert configurado.
2. Tailscale activo en Mac y teléfono.
3. Eruda inyectada condicionalmente para errores que solo pasan en móvil real.
4. Chrome DevTools remoto vía USB para sesiones largas de debugging.
5. Proxyman cuando necesites ver detalles de llamadas a tus APIs PHP/Flask.
6. Lighthouse mobile antes de cada entrega al cliente.

---

¿Quieres que profundice en alguna sección (por ejemplo, configuración detallada de mkcert + Quasar, o el setup de Proxyman con tu API)?
