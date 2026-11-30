# Prompt: Convertir una Fabric App (React + Vite + Rayfin) en una PWA instalable

> Copia y pega el siguiente bloque en el chat del **otro proyecto** (el que quieres convertir en PWA).
> El prompt está escrito para que el agente analice primero la app y adapte la implementación a su estructura real, replicando exactamente la configuración PWA que ya aplicamos en `mi-app`.

---

Eres un ingeniero frontend experto en React, Vite, PWAs (vite-plugin-pwa / Workbox) y Fabric Apps construidas con Rayfin. Vas a convertir ESTE proyecto (una Fabric App React + Vite similar a otra que ya migré a PWA) en una **Progressive Web App instalable**, sin romper la autenticación de Microsoft Fabric ni el flujo de datos.

## Contexto de la app objetivo

- Es una **Fabric App** empaquetada con **Rayfin** (hosting estático protegido, `assetAccess: protected`, auth de Microsoft Fabric/Entra habilitada).
- El frontend es **React + Vite + TypeScript** (normalmente en `packages/frontend`), con Tailwind.
- El despliegue se hace con `rayfin up`; el build de producción usa un script tipo `build:fabric`.
- Hay un archivo generado **`public/rayfin.config.json`** que contiene la configuración del backend (apiUrl, publishableKey, workspaceId, itemId) y **NO debe ser cacheado** por el service worker.
- Las rutas `/api` y `/auth` son dinámicas (backend/BaaS) y **NO deben** caer en el navigate fallback de la SPA.

## Fase 0 — Analiza antes de tocar nada (OBLIGATORIO)

1. Localiza el paquete del frontend y su `vite.config.ts`, `package.json`, `index.html`, carpeta `public/` y el entry (`src/main.tsx` o equivalente).
2. Detecta el gestor de paquetes (pnpm/npm/yarn) por el lockfile y el nombre real del script de build de producción (`build:fabric`, `build`, etc.).
3. Identifica el idioma real del contenido de la UI (p. ej. español) y compáralo con el atributo `lang` del `index.html`.
4. Revisa si ya existe algún registro de service worker o `vite-plugin-pwa` para no duplicarlo.
5. NO asumas rutas: usa las que realmente existan en el repo. Resume lo que encontraste antes de editar.

## Fase 1 — Dependencia PWA

- Añade `vite-plugin-pwa` como **devDependency** del paquete frontend (usa el gestor detectado). Si ya está, no lo dupliques.

## Fase 2 — Logo / iconos en `public/`

- El usuario colocará el **logo de Makeable** en la carpeta `public/` del frontend.
- Genera (o deja referenciados) estos iconos en `public/`, derivados del logo:
  - `logo-195.png` (195x195) — favicon / icono pequeño
  - `logo-512.png` (512x512) — icono grande, `purpose: any`
  - `logo-512-maskable.png` (512x512) — icono `purpose: maskable` (con área de seguridad/padding para Android)
- Si solo hay un PNG grande, créalos redimensionando (sharp/imagemagick) o indícame exactamente qué archivos debo proveer y con qué tamaños. No inventes binarios: si no puedes generarlos, deja el `vite.config` y el `index.html` apuntando a esos nombres y pídeme los archivos.

## Fase 3 — Configurar `vite-plugin-pwa` en `vite.config.ts`

Agrega el plugin `VitePWA` a la lista de `plugins`, con esta configuración (adapta `name`, `short_name`, `description`, `theme_color` y `background_color` a la identidad de ESTA app):

```ts
import { VitePWA } from 'vite-plugin-pwa';

// dentro de plugins: [...]
VitePWA({
  registerType: 'autoUpdate',
  devOptions: {
    enabled: true, // permite probar la PWA en desarrollo
  },
  includeAssets: [
    'logo-195.png',
    'logo-512.png',
    'logo-512-maskable.png',
  ],
  manifest: {
    id: '/',
    name: 'NOMBRE DE LA APP',
    short_name: 'NOMBRE CORTO',
    description: 'Descripción corta de la app',
    start_url: '/',
    scope: '/',
    display: 'standalone',
    orientation: 'any',
    theme_color: '#0f172a',       // ajusta a la marca
    background_color: '#ffffff',
    icons: [
      { src: '/logo-195.png', sizes: '195x195', type: 'image/png', purpose: 'any' },
      { src: '/logo-512.png', sizes: '512x512', type: 'image/png', purpose: 'any' },
      { src: '/logo-512-maskable.png', sizes: '512x512', type: 'image/png', purpose: 'maskable' },
    ],
  },
  workbox: {
    // No cachear la config del backend generada por Rayfin
    globIgnores: ['**/rayfin.config.json'],
    // No aplicar el navigate fallback de la SPA a rutas de API/Auth
    navigateFallbackDenylist: [/^\/api(?:\/|$)/i, /^\/auth(?:\/|$)/i],
  },
}),
```

Notas importantes:
- Con `registerType: 'autoUpdate'` **no hace falta** registrar manualmente el service worker en `main.tsx`; el plugin inyecta el registro automáticamente. No agregues `useRegisterSW` ni código manual salvo que quieras un prompt de actualización personalizado.
- Mantén intactos los demás plugins (react, tailwind, rayfin-local-dev, etc.) y la sección `build`/`resolve` existente.

## Fase 4 — `index.html`

Asegura en `<head>`:

```html
<html lang="es" translate="no">   <!-- usa el idioma REAL del contenido -->
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content="Descripción de la app" />
    <meta name="theme-color" content="#0f172a" />  <!-- igual al theme_color del manifest -->
    <meta name="google" content="notranslate" />    <!-- evita el bug removeChild por traducción del navegador -->
    <link rel="icon" type="image/png" href="/logo-195.png" />
    <link rel="apple-touch-icon" href="/logo-512.png" />
    <title>Título de la app</title>
  </head>
```

Por qué `lang` correcto + `notranslate`: si la UI está en español pero `lang="en"`, el navegador ofrece traducir y muta el DOM, lo que rompe la reconciliación de React (error `"removeChild ... not a child of this node"` al interactuar con listas/combos). Ajusta `lang` al idioma real y añade `translate="no"` + `<meta name="google" content="notranslate">`.

## Fase 5 — Validación local (no desplegar)

Ejecuta, con el gestor y scripts reales del repo, en este orden y asegúrate de que pasan:

1. `typecheck`
2. `build` de producción (p. ej. `build:fabric`) y confirma en la salida que se generan `dist/sw.js` y `dist/manifest.webmanifest`.
3. Verifica que `dist/index.html` contiene el `lang` correcto y las referencias a los iconos.
4. Tests (si existen).
5. Opcional: levanta el dev server y comprueba en el navegador que:
   - El manifest se carga (DevTools → Application → Manifest) con los 3 iconos.
   - Hay un service worker registrado (Application → Service Workers).
   - La app sigue autenticando con Fabric y cargando datos igual que antes.

## Fase 6 — Entregables y resumen

- NO despliegues a Fabric salvo que te lo pida explícitamente.
- Al terminar, entrega un resumen con: archivos modificados, dependencia añadida, nombres/tamaños de iconos esperados en `public/`, y cómo instalar la PWA (icono "Instalar" en la barra del navegador).
- Advierte que, por el service worker, los usuarios con la app ya abierta pueden necesitar recargar (Ctrl+Shift+R) para recibir la versión nueva tras el despliegue.

## Restricciones

- No rompas la autenticación de Fabric ni el flujo de datos.
- No caches `rayfin.config.json`, `/api/*` ni `/auth/*`.
- No borres ni sobrescribas `public/rayfin.config.json`.
- Respeta la estructura y convenciones existentes del repo (monorepo, nombres de paquetes, scripts).
```

---

### Checklist de equivalencia con `mi-app` (referencia interna)

Para que el otro proyecto quede igual que este, el resultado debe incluir:

- [ ] `vite-plugin-pwa` en devDependencies del frontend.
- [ ] `VitePWA(...)` en `vite.config.ts` con `registerType: 'autoUpdate'` + `devOptions.enabled`.
- [ ] `includeAssets` y `manifest.icons` con `logo-195.png`, `logo-512.png`, `logo-512-maskable.png`.
- [ ] `workbox.globIgnores: ['**/rayfin.config.json']`.
- [ ] `workbox.navigateFallbackDenylist: [/^\/api(?:\/|$)/i, /^\/auth(?:\/|$)/i]`.
- [ ] `index.html` con `lang` real + `translate="no"` + `<meta name="google" content="notranslate">`, `theme-color`, `icon` y `apple-touch-icon`.
- [ ] Iconos (logo de Makeable) en `public/`.
- [ ] Build genera `dist/sw.js` y `dist/manifest.webmanifest`.
