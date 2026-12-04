# Party Fit Prado 24/7 — Sitio Web Comercial 3D de Alto Rendimiento

> **Nota de portafolio:** El código fuente de producción se mantiene en un repositorio privado para proteger los activos 3D y el trabajo comercial del cliente. Este documento resume la arquitectura, decisiones de ingeniería y métricas reales verificadas del proyecto.

Sitio web estático de conversión y experiencia 3D interactiva en tiempo real para **Party Fit Prado 24/7** (gimnasio de fuerza en La Paz, Bolivia), construido con **Astro**, **Three.js (Vanilla TypeScript)**, **GSAP + Lenis** y modelos animados horneados en **Blender**, desplegado en **Cloudflare Pages**.

- **Sitio en producción:** [`https://paola-fitness-web.mirkex-guitar.workers.dev/`](https://paola-fitness-web.mirkex-guitar.workers.dev/) *(o enlace a tu demo)*
- **Stack principal:** Astro (Static SSG) · TypeScript (`strictest`) · Three.js · GSAP ScrollTrigger · Lenis · `@gltf-transform` · Playwright · Lighthouse CI

---

## Métricas Verificadas (Lighthouse CI + Playwright)

| Métrica | Móvil (mediana de 5 corridas) | Escritorio (mediana de 5 corridas) | Objetivo |
|---|---|---|---|
| **Performance / Accessibility / Best Practices / SEO** | **100 / 100 / 100 / 100** | **100 / 100 / 100 / 100** | ≥ 95 / 100 |
| **LCP (Largest Contentful Paint)** | **1.51 s** (`1506 ms`) | **0.37 s** (`366 ms`) | ≤ 2.0 s |
| **CLS (Cumulative Layout Shift)** | **0** | **0** | ≤ 0.05 |
| **TBT (Total Blocking Time)** | **0 ms** | **0 ms** | ≤ 150 ms |
| **Transferencia inicial** | **86.24 KB** | **91.06 KB** | ≤ 2 MB |

### Presupuestos de Bundle (`gzip`)
- **JS inicial:** `3.80 KB` / `20 KB`
- **Motor 3D (carga diferida):** `160.72 KB` / `180 KB`
- **Coreografía de scroll (`GSAP + Lenis`):** `48.88 KB` / `50 KB`
- **CSS total:** `3.45 KB` / `20 KB`

---

## Arquitectura y Soluciones Técnicas

### 1. Estética derivada del logo e impacto inmediato (`LCP = 0` bloqueo 3D)
- Paleta completa (`tokens.css`) extraída de la identidad neón del cliente cumpliendo contraste **WCAG 2.2 AA** (`0` violaciones detectadas con `@axe-core/playwright` en `360×640`, `390×844` y `1440×900`).
- La pantalla inicial (`#inicio`) prioriza el logo de marca como LCP inmediato (`fetchpriority="high"`), manteniendo el motor 3D fuera del bundle inicial.

### 2. Hidratación diferida y adaptación por capacidad del dispositivo
- Web Component nativo `<scene-canvas data-hydrate="interaction">` que hidrata Three.js únicamente tras `load` + `requestIdleCallback` e interacción del usuario.
- Clasificación automática en tiers (`poster`, `low`, `mid`, `high`) evaluando WebGL2 por hardware, memoria, núcleos, conexión (`saveData`/`effectiveType`) y `prefers-reduced-motion`.
- Los dispositivos de gama baja o con `prefers-reduced-motion` reciben únicamente el póster optimizado (`0` descargas `.glb` y `0` errores sin WebGL).
- Guardián de FPS en vivo (`PerformanceGuard`) que degrada de modo continuo a renderizado bajo demanda si detecta caída sostenida de rendimiento.

### 3. Pipeline Blender → `.glb` tipado e iluminación 100 % horneada
- Conversión automática de materiales a `MeshBasicMaterial` + `NoToneMapping` (sin luces dinámicas ni sombras en tiempo real para máximo rendimiento en móvil).
- Pipeline automatizado con `@gltf-transform/core` y `@gltf-transform/cli` (limpieza de cámaras/nodos auxiliares, texturas WebP `2048 px` / `1024 px` y variantes `.low.glb` simplificadas):
  - `disco.v1.glb`: `326 KB` (`4 480 tris`) · `.low.glb`: `196 KB` (`3 360 tris`)
  - `kettlebell.v1.glb`: `259 KB` (`3 060 tris`) · `.low.glb`: `144 KB` (`2 294 tris`)
  - `balon.v1.glb`: `371 KB` (`25 344 tris`) · `.low.glb`: `262 KB` (`19 008 tris`)
- Generación de uniones tipadas en TypeScript (`src/3d/generated/*.nodes.ts`) con validación en tiempo de carga.

### 4. Coreografía Scroll (`100svh`) + Ráfaga 3D al hacer clic en cualquier punto
- **Secciones sincronizadas al scroll (`GSAP ScrollTrigger` + `Lenis`):** el recorrido (`#hero`, `01 · Fuerza`, `02 · Técnica`, `03 · Precisión`) mapea el progreso del scroll directamente sobre `THREE.AnimationMixer` y transiciones suaves de cámara que encuadran cada objeto en el lado opuesto al contenido.
- **Interacción global por clic/tap:** al hacer clic en cualquier lugar no interactivo de la pantalla (desde el intro hasta el footer), el motor desproyecta las coordenadas del puntero sobre la cámara 3D y lanza la animación de ráfaga del balón correspondiente a la altura (`Balon_Burst_Alta`, `Balon_Burst_Media` o `Balon_Burst_Baja`) mediante un pool de instancias reutilizables.
- **Renderizado en dos pasadas con un único contexto WebGL:** las escenas de scroll permanecen detrás del contenido (`z-index: 1`) y los bursts activos se componen sobre un overlay (`pointer-events: none`) sin crear un segundo `WebGLRenderer` ni bloquear enlaces, botones o formularios.
- **Limpieza estricta de memoria:** verificación automatizada de `dispose()` completo (`renderer.info.memory.geometries === 0` y `textures === 0`).

### 5. SEO Técnico y Conversión (CRO)
- Cero frameworks de UI en cliente (`Astro` estático puro).
- Datos estructurados JSON-LD (`@graph` con `Organization`, `WebSite`, `ExerciseGym`, `WebPage` y `FAQPage`) validados contra `schema-dts`.
- Botones de acción con icono de WhatsApp, barra fija móvil, formulario accesible de 3 campos con envío directo a WhatsApp y seguimiento ligero de eventos.

---

## Suite de Calidad y Despliegue
- **Playwright E2E (`19/19` pruebas en móvil, escritorio y sin WebGL):** hidratación diferida, LCP no bloqueado, CPU `4×` + red lenta (`TBT < 300 ms`), fugas de memoria WebGL, `prefers-reduced-motion`, `no-webgl`, coreografía 3D/clicks y accesibilidad WCAG 2.2 AA.
- **Despliegue:** compilación estática (`astro build`) servida desde **Cloudflare Pages** con cabeceras de caché inmutables para modelos `.glb` y assets compilados.
