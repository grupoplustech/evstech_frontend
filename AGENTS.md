# Directrices de Desarrollo y Arquitectura — Ecosistema Grupo Plus Tech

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
