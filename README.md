# EVS Tech Frontend

Portal corporativo moderno y de alto rendimiento para **EVS Tech C.A.** (Mayorista Autorizado Lenovo en Venezuela desde 2014).

Desarrollado en **Astro 5 + Tailwind CSS + Nginx** con arquitectura estática ultra optimizada (Core Web Vitals 100/100, cero JavaScript innecesario en cliente, SEO semántico y metadatos actualizados).

## 🚀 Características Clave
- **Stack:** Astro 5, Tailwind CSS, Lucide Icons, Nginx Alpine.
- **Rendimiento:** Generación estática SSG con tiempos de respuesta sub-10ms.
- **Identidad de Marca:** Preservación integral del catálogo Lenovo (ThinkPad, ThinkCentre, ThinkSystem), servicios corporativos de importación/datacenter/garantías, portafolio de clientes y red de distribución.
- **SEO & Social:** OpenGraph HD (`/og-image.png`), Twitter Cards, Schema.org JSON-LD (`Organization`, `WholesaleStore`, `WebSite`), `sitemap-index.xml`, `robots.txt`, `llms.txt` y `llms-full.txt`.
- **Transición Segura:** Enlaces cruzados hacia la versión histórica preservada en `https://old.evstech.com.ve`.

## 📂 Estructura del Proyecto
```
├── public/
│   ├── favicon.ico, favicon-32x32.png, favicon-16x16.png
│   ├── apple-touch-icon-180x180.png, android-chrome-192x192.png
│   ├── og-image.png              # Banner OpenGraph HD corporativo
│   ├── logo.jpg                  # Logotipo oficial EVS Tech
│   ├── robots.txt, llms.txt, llms-full.txt
│   └── images/                   # Multimedia y fotografía oficial
├── src/
│   ├── components/               # Header y Footer responsivos
│   ├── data/site.ts              # Catálogos, servicios, clientes y metadatos
│   ├── layouts/Layout.astro      # Layout base HTML5 con Schema.org
│   └── pages/
│       ├── index.astro           # Portada interactiva y pilares de valor
│       ├── nosotros.astro        # Historia y mayorista Lenovo desde 2014
│       ├── productos.astro       # Catálogo detallado ThinkPad/Centre/System
│       ├── servicios.astro       # Importación, Data Center, Soporte y Garantías
│       ├── clientes.astro        # Empresas atendidas y red de distribuidores
│       └── contacto.astro        # Formulario B2B y canales de atención
├── Dockerfile                    # Multi-stage Docker build (Node 20 -> Nginx)
└── nginx.conf                    # Configuración optimizada con Gzip y Cache
```

## 🛠️ Comandos Locales
```bash
# Instalar dependencias
npm install

# Servidor de desarrollo
npm run dev

# Compilar para producción
npm run build

# Previsualizar build
npm run preview
```

## 🐳 Docker
```bash
docker build -t evstech-frontend .
docker run -p 3000:80 evstech-frontend
```


## 🔐 Gestión de Secretos y Variables de Entorno (OBLIGATORIO — Zero .env Policy)
1. **PROHIBICIÓN ESTRICTA:** Está terminantemente prohibido crear, copiar o almacenar archivos `.env`, `.env.local`, `.env.production` o similares en disco o en el repositorio.
2. **Fuente Oficial Única:** Todos los secretos se gestionan centralizadamente en Infisical (`https://secrets.grupoplustech.com`).
3. **Estructura Requerida en el Proyecto:**
   - `.infisical.json`: Contiene exclusivamente el `workspaceId` público del proyecto y `defaultEnvironment: "dev"` (seguro para versionar en Git).
   - `.env.example`: Plantilla de variables requeridas con valores en blanco (nunca valores reales ni llaves privadas).
   - `.gitignore`: Debe bloquear cualquier `*.env` y `*.env.*` con la excepción explícita `!.env.example`.
4. **Ejecución Local (Inyección en Memoria RAM):**
   - La aplicación se levanta inyectando las variables directamente al proceso en memoria:
     `infisical run -- <comando>` (ej. `infisical run -- pnpm dev` o `infisical run -- npm run dev`).
   - Autenticación inicial CLI: `infisical login --domain https://secrets.grupoplustech.com`.
5. **Nuevos Proyectos o Variables:**
   - Cargar primero la variable en Infisical (`dev` y `prod`), documentar solo el nombre vacío en `.env.example` y consultar `SECRETS_MANAGEMENT_PROTOCOL.md`.
