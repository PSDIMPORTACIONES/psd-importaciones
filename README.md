# PSD Importaciones - Plataforma E-Commerce

Sitio web oficial de comercio electrónico, seguridad electrónica y tecnología para la empresa **PSD Importaciones** (Ibarra, Ecuador).

---

## 🚀 Despliegue Inmediato en Vercel

Este proyecto está construido con **HTML5 semántico, Tailwind CSS y JavaScript Vanilla puro**, lo que permite desplegarlo de manera instantánea en Vercel sin necesidad de pasos de compilación (`build steps`).

### Opción 1: Mediante la CLI de Vercel
1. Abre tu terminal en la carpeta del proyecto:
   ```bash
   cd "C:\Users\ASUS Soporte MG\.gemini\antigravity\scratch\psd-importaciones"
   ```
2. Ejecuta el comando de despliegue:
   ```bash
   npx vercel
   ```
3. Sigue las instrucciones interactivas (presiona `Enter` para aceptar las opciones por defecto).

### Opción 2: Desde el Dashboard de Vercel / GitHub
1. Sube esta carpeta a un repositorio de GitHub / GitLab.
2. Ingresa a [vercel.com](https://vercel.com) e importa el repositorio.
3. Vercel detectará automáticamente que es un proyecto estático (`Other / Static Site`).
4. Haz clic en **Deploy**.

---

## ⚙️ Configuraciones Rápidas

### 1. Número de WhatsApp para Pedidos y Cotizaciones
Para actualizar el número de recepción de pedidos por WhatsApp, abre `index.html` y modifica la constante en la línea ~530:
```javascript
const phoneNumber = "593994686658"; // Número oficial de PSD Importaciones (0994686658 en formato internacional)
```

### 2. Integración Oficial de HubSpot & Metricool
El sitio ya incluye los scripts de analítica y formularios antes del cierre de `</head>`:
- **HubSpot (Seguimiento y Formularios):**
```html
<script type="text/javascript" id="hs-script-loader" async defer src="//js.hs-scripts.com/52374618.js"></script>
<script src="https://js.hsforms.net/forms/embed/52374618.js" defer></script>
```

- **Metricool (Tracker Web):**
```html
<script>function loadScript(a){var b=document.getElementsByTagName("head")[0],c=document.createElement("script");c.type="text/javascript",c.src="https://tracker.metricool.com/resources/be.js",c.onreadystatechange=a,c.onload=a,b.appendChild(c)}loadScript(function(){beTracker.t({hash:"PEGAR_AQUI_TU_HASH_METRICOOL"})});</script>
```
> *(Para completar la vinculación, reemplaza `PEGAR_AQUI_TU_HASH_METRICOOL` en la línea 95 de `index.html` con el hash alfanumérico que te muestra Metricool en la configuración de tu web).*

Y en la sección de cotización, el contenedor del formulario responsive:
```html
<div class="hs-form-frame" data-region="na1" data-form-id="a9982fb1-8fc4-446c-bec7-299370742bd2" data-portal-id="52374618"></div>
```

---

## 🎨 Paleta de Colores Institucional (Acorde al Logo PSD Importaciones)
- **Azul Marino Oscuro Corporativo:** `#0B132B` / `#1B2A6B` (Base en Top Bar, Footer, Botones y Tipografía)
- **Rojo Institucional:** `#C8102E` (Acento de marca en bordes de Header/Footer, badges, CTAs y hover)
- **Blanco Puro:** `#FFFFFF` (Fondo del Header, tarjetas de producto y contenedor de logotipo)
- **Fondo General Minimalista:** `#F8FAFC`
