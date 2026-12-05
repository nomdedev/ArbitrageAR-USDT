# ArbitrageAR-USDT - Configuration for Claude Code

## Código primero
**Code explains what is happening. Docs explain why.** Docs = ADRs y glossary.
El código (fuentes, tests, config, CI) es la fuente de verdad. Los docs, ADR y glossary son complementarios y pueden estar desactualizados: si no coinciden con el código, seguí el código, anotá la diferencia en una línea y no frenes el trabajo. Un error se diagnostica corriendo algo que lo reproduzca, no leyendo docs. Al dueño, respondé en 2-3 renglones: qué ves y qué vas a hacer; si hace falta más, grill-me de a una pregunta.

## Vault de Obsidian (cerebro del proyecto)

Este proyecto usa un vault de Obsidian en `obsidian/` como memoria extendida.
**Notas de apoyo (consultarlas si hacen falta, sin frenar el trabajo):**
1. `obsidian/00-README.md`
2. `obsidian/01-Agentes/Reglas para agentes.md`
3. `obsidian/02-Estandares/Stack tecnologico.md` y `obsidian/02-Estandares/Convenciones de codigo.md`

El vault contiene el detalle de arquitectura, analisis, testing y deployments.
Estas notas son complementarias: si no coinciden con el código, manda el código.

## Project Overview

**ArbitrageAR-USDT** es una extensión de navegador Chromium (Chrome/Edge/Brave) basada en Manifest V3 que detecta oportunidades de arbitraje entre el Dólar Oficial argentino y USDT en exchanges locales de criptomonedas.

### Ruta de Arbitraje
```
ARS → USD (Banco oficial) → USDT → ARS (Exchange)
```

---

## Project Structure

```
ArbitrageAR-USDT/
├── manifest.json              # Configuración Manifest V3
├── package.json               # Dependencias npm
├── src/
│   ├── background/           # Service Worker
│   │   ├── main-simple.js    # Background principal
│   │   ├── apiClient.js      # Cliente de APIs
│   │   ├── arbitrageCalculator.js  # Motor de cálculo
│   │   └── cacheManager.js   # Cache de datos
│   ├── modules/              # Módulos especializados
│   │   ├── filterManager.js  # Gestor de filtros
│   │   ├── modalManager.js   # Gestor de modales
│   │   ├── notificationManager.js # Sistema de alertas
│   │   ├── routeManager.js   # Gestor de rutas
│   │   └── simulator.js      # Calculadora
│   ├── ui/                   # Interfaz de usuario
│   │   ├── popup.js          # Controlador principal
│   │   ├── routeRenderer.js  # Renderizador de rutas
│   │   └── filterController.js # Control de filtros
│   ├── ui-components/        # Componentes reutilizables
│   ├── utils/                # Utilidades
│   │   ├── stateManager.js   # Estado global
│   │   ├── formatters.js     # Formateo de datos
│   │   └── logger.js         # Sistema de logs
│   ├── popup.html            # UI principal
│   ├── popup.css             # Estilos popup
│   ├── options.html          # UI de configuración
│   └── options.js            # Lógica de opciones
├── tests/                    # Tests (Jest + Playwright)
├── docs/                     # Documentación completa
├── icons/                    # Iconos de la extensión
└── scripts/                  # Scripts de build
```

---

## Key Technical Details

### APIs Externas
- **DolarAPI**: `https://dolarapi.com/v1/dolares/oficial` - Dólar oficial
- **CriptoYa USDT/ARS**: `https://criptoya.com/api/usdt/ars/1` - Precios USDT
- **CriptoYa Banks**: `https://criptoya.com/api/bancostodos` - Bancos argentinos

### Patrón de Comunicación
```javascript
// Popup → Background
chrome.runtime.sendMessage({ action: 'getData' }, (response) => { ... });

// Background escucha
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  if (message.action === 'getData') {
    sendResponse(currentData);
  }
});
```

### Sistema de Estado
- **StateManager**: Gestión centralizada de estado
- **Chrome Storage API**: Persistencia de configuración
- **Cache Manager**: Cache de datos con TTL

### Patrones de Diseño Usados
1. **Module Pattern**: Módulos encapsulados (IIFE)
2. **Observer Pattern**: Eventos y listeners
3. **Factory Pattern**: Creación de componentes UI
4. **Strategy Pattern**: Algoritmos de cálculo intercambiables

---

## Development Guidelines

### Commits
- Usar **ESPAÑOL** para todos los mensajes
- Formato: `tipo: descripción breve`
- Tipos: `feat`, `fix`, `refactor`, `test`, `docs`, `style`, `chore`
- Ejemplo: `fix: corregir cálculo de fees en arbitrageCalculator`

### Testing
- **Jest** para tests unitarios: `npm run test`
- **Playwright** para tests E2E: `npm run test:e2e`
- Coverage: `npm run test:coverage`

### Linting & Formatting
- ESLint: `npm run lint`
- Prettier: `npm run format`
- Validación completa: `npm run validate`

---

## Extension Architecture

### Service Worker (main-simple.js)
- Obtiene datos de APIs externas
- Calcula rutas de arbitraje
- Gestiona cache en memoria
- Responde a mensajes del popup
- Ejecuta actualizaciones automáticas (alarms)

### Popup (popup.js)
- Renderiza UI de rutas
- Aplica filtros del usuario
- Muestra detalles en modales
- Gestiona simulaciones
- Maneja interacciones

### Options (options.js)
- Configuración persistente
- Validación de inputs
- Sincronización con popup

---

## Common Commands

### Build & Package
```bash
npm run build          # Build desarrollo
npm run build:prod     # Build producción
npm run package        # Crear ZIP para Chrome Store
```

### Development
```bash
npm run lint:fix       # Corregir errores de linting
npm run format         # Formatear código
npm run validate       # Validación completa
```

### Testing
```bash
npm run test           # Tests unitarios
npm run test:watch     # Tests en modo watch
npm run test:e2e       # Tests E2E
```

---

## Security Considerations

### CSP (Content Security Policy)
```json
{
  "extension_pages": "script-src 'self' 'wasm-unsafe-eval'; object-src 'self';"
}
```

### Permisos mínimos
- `storage`: Persistencia de datos
- `alarms`: Actualizaciones automáticas
- `notifications`: Alertas de oportunidades
- `activeTab`: Interacción con tabs activos

### Host Permissions
- Solo dominios de APIs: `dolarapi.com`, `criptoya.com`, `dolarito.ar`

---

## Important Files

### Core Files to Know
| File | Purpose |
|------|---------|
| `src/background/main-simple.js` | Service Worker principal |
| `src/background/arbitrageCalculator.js` | Motor de cálculo |
| `src/background/apiClient.js` | Cliente de APIs |
| `src/popup.js` | UI principal |
| `src/modules/filterManager.js` | Sistema de filtros |
| `src/utils/stateManager.js` | Estado global |
| `manifest.json` | Configuración extensión |

### Documentation
| File | Content |
|------|---------|
| `docs/ARQUITECTURA_PROYECTO.md` | Arquitectura general |
| `docs/ARQUITECTURA_TECNICA.md` | Detalles técnicos |
| `docs/COMO_FUNCIONA_TODO.md` | Flujo completo |
| `docs/BUENAS_PRACTICAS_Y_PATRONES.md` | Patrones de diseño |
| `docs/SEGURIDAD_Y_VULNERABILIDADES.md` | Seguridad |
| `docs/TESTING_INSTRUCTIONS.md` | Testing |
| `GLOSSARY.md` | Glosario de dominio (raíz); se mantiene al día al cambiar un término |

---

## Extension Version
- **Version**: 6.0.0
- **Manifest Version**: 3
- **Target Browsers**: Chrome >= 88, Edge >= 88, Brave

---

## Notes for Development

1. **Siempre usar async/await** para operaciones con Chrome APIs
2. **Validar datos** antes de procesar (inputs de APIs)
3. **Evitar innerHTML** sin sanitización (seguridad XSS)
4. **Rate limiting** para APIs (evitar baneos)
5. **Timeouts** configurados (12s default)
6. **Logs estructurados** con prefijos: `[POPUP]`, `[BG]`, `[API]`

---

## Configuration Summary

Este archivo configura Claude Code para:
- Entender la arquitectura de extensión Chromium
- Seguir patrones de diseño específicos del proyecto
- Usar español para commits y comunicación
- Conocer APIs externas y estructura de datos
- Aplicar medidas de seguridad relevantes
- Ejecutar tests y validaciones apropiadas

---

## Proceso Uniforme de Agentes (Graph Engineering)

Este proyecto sigue el proceso uniforme definido en `D:\martin\Proyectos\_agent-package\`.
Grafo: `.claude/graph/agent-graph.json` · Estado: `.claude/state/STATE.md` · Visión: `.claude/VISION.md`.

**Integración con hooks existentes**: los hooks de `.claude/settings.json` (prettier en `Edit|Write`,
log de comandos en `Bash`) siguen activos; el runner del grafo se ejecuta además en cada interacción.

### Regla EVAL REPORT (obligatoria)

Cada interacción que **edite archivos o ejecute comandos** DEBE:

1. **PRE-EVAL**: `node scripts/loops/agent-graph-runner.js --phase pre`
2. Ejecutar el cambio.
3. **POST-EVAL**: `node scripts/loops/agent-graph-runner.js --phase post`
4. Al final, incluir el bloque:

```
═══ EVAL REPORT ═══
PRE:  <evals> → ✅/❌
POST: <evals> → ✅/❌
Files touched: <archivos> (<tipo>)
Veredict: ✅ All evals passed | ❌ HARD STOP
```

Si un eval falla → **DETENER**, reportar, no continuar.

Tareas solo lectura → NO ejecutar evals.

### Hard stops

- 100k tokens máx · 5 iteraciones máx · 10 min máx · `onEvalFailure: STOP_AND_REPORT`

### Integración con Hermes

- **Hermes = orquestador externo** (flota de perfiles, cron, entrega).
- **agent-graph = gatekeeper del repo**. Todo perfil Hermes que toque archivos aquí
  ejecuta `graph:pre` / `graph:post` igual que el agente interactivo.
- Los prompts de crons LLM se versionan en `.hermes/prompts/`; solo el schedule vive en Hermes.

### WIP

- Máximo **1** feature en `in_progress` (ver `.claude/state/STATE.md`).
