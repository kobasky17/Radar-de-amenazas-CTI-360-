# Cyber Intelligence 360 · Community

Panel **local** para Windows que sigue las ciberamenazas **en tiempo real** y las explica en español,
pensado para cualquier persona que quiera estar informada: usuarios, equipos de TI, aulas o la TV de un SOC.

- Recoge noticias y avisos de unas 60 fuentes públicas: CISA KEV, NVD, abuse.ch, CERT, INCIBE, fabricantes, medios especializados, Google News y Bing News.
- Elimina duplicados, clasifica por temas y prioriza por reglas.
- Muestra en un **mapamundi en vivo** qué pasa y en qué país, con avisos de lo nuevo y lo crítico.
- **Opcionalmente**, con una clave de Claude (Anthropic), redacta expedientes claros: qué pasó, cómo funciona,
  a quién afecta y **cómo protegerse**, además de un resumen diario.

Todo se ejecuta en tu PC: tus datos no salen de él, salvo las descargas de las fuentes públicas y, si la activas, las llamadas a la IA.

---

## Qué incluye

| Sección | Qué ves |
|---|---|
| **Overview** | Indicadores del día, alertas, vulnerabilidades explotadas (KEV) y el **mapa de amenazas en vivo**, que se actualiza cada 30 s |
| **Modo TV / SOC** | Botón «Poner en pantalla completa»: mapa con zoom, banderas por país, punto rojo parpadeante en lo nuevo, chat de amenazas en vivo, carrusel de alertas críticas y altas, filtro por severidad y titulares en movimiento |
| **Vitrina** | Todas las noticias en tarjetas con imagen; filtros por tema, periodo y gravedad; «Guardar» para leer después |
| **Módulos** | Seguridad de cuentas, móvil, videojuegos, estafas, IA, privacidad… cada uno con sus expedientes y actividad de malware |
| **Research Lab** | Escribe una pregunta, por ejemplo «¿qué estafas hay con WhatsApp?», y obtén un expediente con evidencias citadas |
| **Reports** | Informe diario: qué pasa, amenazas principales y qué debe saber un usuario común. Se puede imprimir o exportar a Markdown |
| **Sources** | Estado de cada fuente; se pueden activar, desactivar y probar |

## Requisitos

| Herramienta | Versión |
|---|---|
| Windows | 10 / 11 |
| Python | 3.11 o superior, en el `PATH` |
| Node.js | 20 o superior |
| pnpm | 10 o superior (`setup.bat` lo activa con `corepack` si falta) |

Espacio: menos de 1 GB para dependencias, más la base de datos SQLite, que crece unos MB por semana. No necesita Docker.

## Instalación

```bat
git clone https://github.com/<tu-usuario>/cti360-community.git
cd cti360-community
setup.bat
```

Durante la instalación se pregunta **desde dónde se va a usar el panel**:

| Opción | Quién puede abrirlo | Cuándo elegirla |
|---|---|---|
| **1 · Solo este PC (localhost)**, recomendada | Sólo este equipo, en http://localhost:3360 | Uso personal |
| **2 · Toda la red local** | Cualquier equipo, móvil o TV de tu red, en http://IP-del-PC:3360 | Pantalla de un SOC, oficina, aula |

En el modo **red**:

- Se genera una **contraseña de administrador**. Se muestra al instalar y queda en `.env` como `CTI_ADMIN_PASSWORD`.
- Mirar el panel no requiere nada.
- Para cambiar la configuración o las fuentes, o para lanzar trabajos o investigaciones desde otro equipo, hay que entrar en **Acceso admin** (`/login`).
- El instalador ofrece abrir el puerto 3360 en el firewall de Windows, solo para la red local. Pide permisos de administrador.

Para cambiar de modo más adelante, ejecuta `configure-network.bat` y reinicia con `start.bat`.
`setup.bat --local` o `setup.bat --lan` instalan sin preguntar.

## Uso diario

| Acción | Comando |
|---|---|
| Iniciar (API, worker y panel) y abrir el navegador | `start.bat` |
| Detener | `stop.bat` |
| Cambiar el modo de red | `configure-network.bat` |
| Copia de seguridad de la base de datos | `backup.bat` (se guarda en `backups\`) |
| Arrancar al iniciar sesión en Windows (opcional) | `scripts\windows\install-autostart.bat` |
| Quitar el arranque automático | `scripts\windows\uninstall-autostart.bat` |
| Cerrar el puerto del firewall | `scripts\windows\deny-lan.bat` |

Los registros están en `logs\api.log`, `logs\worker.log` y `logs\frontend.log`.

### Ponerlo en una TV

1. Instala en modo **red**, o ejecuta `configure-network.bat` y elige la opción 2.
2. En la TV o en el PC conectado a ella, abre `http://IP-del-PC:3360`.
3. En **Overview**, pulsa **«Poner en pantalla completa»**. Para salir, pulsa `Esc` o el botón «Salir».

El panel se actualiza solo: cada noticia nueva aparece con un punto rojo parpadeante sobre su país.

## Claves API

| Clave | ¿Imprescindible? | Para qué |
|---|---|---|
| `CTI_API_TOKEN` | Sí, se genera sola | Token interno entre el panel y la API |
| `ANTHROPIC_API_KEY` | No | Expedientes redactados por IA, resumen diario, Research Lab con IA |
| `ABUSECH_AUTH_KEY` | Recomendada, gratis | IOC y familias de malware (ThreatFox, MalwareBazaar, URLhaus) |
| `NVD_API_KEY` | Opcional, gratis | Más consultas de CVE por ciclo |
| `OTX_API_KEY` | Opcional, gratis | Pulsos de AlienVault OTX |
| `GITHUB_TOKEN` | Opcional | Más cuota en GitHub Advisories |

**Sin ninguna clave** el panel ya recoge, deduplica, clasifica, prioriza, muestra el mapa en vivo y genera
un informe diario por reglas. Para activar la IA, pega tu clave en **Settings → Claude API Key**: se guarda en `.env`,
nunca en la base de datos.

### Coste de la IA

El presupuesto por defecto es de **US$25 al mes** y se puede cambiar. Al llegar al 80 % aparece un aviso; al 100 % se detiene
el análisis no esencial, pero la recogida de noticias sigue. Con los valores por defecto el gasto suele ser bastante menor.
Las cifras del panel son estimaciones; la facturación real está en la consola de Anthropic.

## Comandos útiles (backend)

```bat
cd backend
.venv\Scripts\python -m cti360.cli collect      & rem recoger ahora
.venv\Scripts\python -m cti360.cli analyze      & rem análisis IA de lo priorizado (consume presupuesto)
.venv\Scripts\python -m cti360.cli report       & rem generar el informe de hoy
.venv\Scripts\python -m cti360.cli backup
.venv\Scripts\python -m pytest                  & rem pruebas del backend
```

Frontend: `cd frontend && pnpm typecheck && pnpm lint && pnpm build`.

## Estructura

```
cti360-community/
├─ backend/        FastAPI + worker (Python): recolectores, clasificación, IA, informes
├─ frontend/       Next.js 15 (App Router) + Tailwind 4
├─ scripts/windows firewall y arranque automático
├─ setup.bat · configure-network.bat · start.bat · stop.bat · backup.bat
└─ ARCHITECTURE.md · SOURCES.md · SECURITY.md · API_DOCUMENTATION.md
```

`data/`, `logs/`, `backups/`, `.env` y `frontend/.env.local` se crean al instalar y **nunca** se suben a Git.

## Solución de problemas

- **El panel no conecta con el backend**: ejecuta `start.bat` y revisa `logs\api.log`.
- **«Worker: sin latido reciente»**: el proceso worker no está en marcha; revisa `logs\worker.log`.
- **Desde otro equipo no abre**:
  - Comprueba que el modo es **red** (`configure-network.bat`).
  - Comprueba que el puerto está abierto (`scripts\windows\allow-lan.bat`).
  - La red de Windows debe estar marcada como **Privada**.
- **«Solo el administrador puede hacer cambios»**: entra en **Acceso admin** con la contraseña de `.env`.
- **Una fuente aparece como «Requiere API key»**: añade esa clave a `.env`; se detecta en el siguiente ciclo.
- **El puerto 3360 u 8360 está ocupado**: `stop.bat`. Si otra instancia sigue abierta, ciérrala en el Administrador de tareas.

## Seguridad

Es una herramienta **defensiva e informativa**:

- No descarga muestras de malware.
- No visita las URL maliciosas que menciona.
- No da instrucciones para atacar.

Más detalles en [SECURITY.md](SECURITY.md). No la publiques directamente en Internet: no tiene HTTPS ni cuentas de usuario.

## Licencia

[MIT](LICENSE). Las banderas usan la fuente Twemoji Country Flags (CC-BY 4.0); ver [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
