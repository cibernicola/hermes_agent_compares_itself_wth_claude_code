# 📊 Análisis Completo: Claude Code Internals
## Informe de Mejoras Aplicables a Hermes Agent

**Fecha:** 01 de Abril, 2026  
**Fuente:** https://claude-code-explain.helmcode.com/es/  
**Analizado por:** Hermes Agent

---

## 🎯 Resumen Ejecutivo

Este informe presenta un análisis exhaustivo del sitio **Claude Code Internals**, una documentación que revela la arquitectura interna de Claude Code tras analizar **~512.000 líneas de TypeScript** (~1.884 archivos).

### Hallazgos Principales:

| Métrica | Valor |
|---------|-------|
| Líneas de código analizadas | ~512.000 |
| Archivos TypeScript | ~1.884 |
| Herramientas integradas | 45 |
| Tipos de agentes | 6 |
| Skills integrados | 17 |
| Comandos de barra | ~100 |
| Eventos de hooks | 27 |
| Feature flags | 10 |

### Secciones Analizadas:

- ✅ **00 Resumen** - Visión general del sistema
- ✅ **01 System Prompt** - Jerarquía modular de prompts
- ✅ **02 Herramientas** - 45 herramientas integradas
- ✅ **03 Agentes** - 6 tipos de agentes especializados
- ✅ **04 Memoria** - Sistema de memoria persistente
- ✅ **09 Modo Proactivo** - KAIROS: autonomía verdadera
- ✅ **10 Características Ocultas** - Feature flags y capacidades
- ✅ **11 Consejos Prácticos** - 10 tips del código fuente
- ✅ **12 Skills** - Sistema de skills especializados
- ✅ **13 Comandos de Barra** - ~100 comandos en 5 categorías
- ✅ **16 Modo Coordinador** - Orquestación multi-agente
- ✅ **18 Hooks** - 27 eventos, 4 tipos de hooks
- ✅ **19 Plugins** - Sistema de extensión modular

---

## 📋 Índice de Contenidos

1. [Resumen del Sitio](#00-resumen)
2. [System Prompt](#01-system-prompt)
3. [Herramientas](#02-herramientas)
4. [Agentes](#03-agentes)
5. [Memoria](#04-memoria)
6. [Modo Proactivo KAIROS](#09-modo-proactivo-kairos)
7. [Características Ocultas](#10-características-ocultas)
8. [Consejos Prácticos](#11-consejos-prácticos)
9. [Skills](#12-skills)
10. [Comandos de Barra](#13-comandos-de-barra)
11. [Modo Coordinador](#16-modo-coordinador)
12. [Hooks](#18-hooks)
13. [Plugins](#19-plugins)
14. [Matriz de Mejoras](#matriz-de-mejoras)
15. [Recomendaciones](#recomendaciones)

---

## 00: Resumen

### Visión General

Claude Code Internals es una documentación exhaustiva que revela la arquitectura interna de Claude Code extraída directamente del código fuente.

### Estadísticas Clave:

```
┌─────────────────────────────────────────────────┐
│  ~1.884 archivos TypeScript analizados          │
│  45 herramientas integradas                     │
│  6 tipos de agentes especializados              │
│  200K tokens de contexto (por defecto)          │
└─────────────────────────────────────────────────┘
```

### Arquitectura de Alto Nivel:

```
┌─────────────────────────────────────────────────────────────┐
│                    CLAUDE CODE ARCHITECTURE                 │
├─────────────────────────────────────────────────────────────┤
│  User Input → System Prompt → Model → Tool Calls → Output   │
│                           │                                │
│                           ↓                                │
│              ┌─────────────────────────┐                   │
│              │    Tool Router          │                   │
│              │  - 45 built-in tools    │                   │
│              │  - MCP servers          │                   │
│              │  - Custom tools         │                   │
│              └─────────────────────────┘                   │
│                           │                                │
│              ┌────────────┴────────────┐                   │
│              ↓                        ↓                     │
│         File System              External APIs             │
│              ↓                        ↓                     │
│         Git Integration        Web Services                │
└─────────────────────────────────────────────────────────────┘
```

---

## 01: System Prompt

### Arquitectura de Prompts

Claude Code usa un **system prompt modular** con **6 capas** que se inyectan en orden:

#### Capa 1: Core Instructions
- Instrucciones fundamentales
- Identidad del agente
- Comportamiento base

#### Capa 2: Tool Descriptions
- Descripción de las 45 herramientas
- Parámetros y uso
- Ejemplos

#### Capa 3: Project Context
- CLAUDE.md (si existe)
- Estado de git
- Archivos relevantes

#### Capa 4: Memory
- MEMORY.md índice
- Archivos de memoria relevantes
- Preferencias del usuario

#### Capa 5: Skills Listing
- Skills disponibles (1% presupuesto)
- Skills integrados + personalizados

#### Capa 6: Session State
- Estado de conversación actual
- Variables de sesión

### Flujo de Inyección:

```
1. Core Instructions (siempre)
2. Tool Descriptions (siempre)
3. ┌─ Project Context (si existe)
4. ├─ Memory (si existe)
5. ├─ Skills Listing (1% presupuesto)
6. └─ Session State (siempre)
   ↓
┌─────────────────────────┐
│   SYSTEM PROMPT FINAL   │
│   (inyectado al modelo) │
└─────────────────────────┘
```

### Mejoras para Hermes:

- ✅ **Ya implementado:** System prompt modular
- ⚠️ **Mejorable:** Presupuesto de tokens por capa
- ❌ **Falta:** Tracking de uso de tokens por capa

---

## 02: Herramientas

### Categorías de Herramientas

Claude Code tiene **45 herramientas integradas** organizadas en categorías:

#### 1. File Operations (12 herramientas)
| Herramienta | Descripción |
|------------|-------------|
| `Read` | Leer archivo con paginación |
| `Write` | Escribir archivo (reemplaza completo) |
| `Edit` | Edición find-and-replace |
| `Grep` | Búsqueda regex en archivos |
| `Glob` | Patrón de archivos |
| `Ls` | Listar directorio |
| `Move` | Mover/renombrar archivo |
| `Delete` | Eliminar archivo/directorio |
| `SearchFiles` | Búsqueda ripgrep |
| `Patch` | Edición multi-file V4A |
| `FileWatch` | Vigilar cambios en archivos |
| `CacheRead` | Leer de caché de archivos |

#### 2. Terminal/Shell (8 herramientas)
| Herramienta | Descripción |
|------------|-------------|
| `Bash` | Ejecutar comando shell |
| `Bash --check` | Comando peligroso (confirmación) |
| `Bash --background` | Proceso en segundo plano |
| `Process` | Gestionar procesos background |
| `Kill` | Terminar proceso |
| `Wait` | Esperar proceso |
| `Tmux` | Gestión de sesiones tmux |
| `Screen` | Gestión de sesiones screen |

#### 3. Network/Web (6 herramientas)
| Herramienta | Descripción |
|------------|-------------|
| `WebFetch` | Fetch URL con rendering |
| `WebSearch` | Búsqueda web |
| `HTTP` | Petición HTTP genérica |
| `Curl` | Comando curl directo |
| `Wget` | Descarga wget |
| `Ping` | Test de conectividad |

#### 4. Git/Version Control (5 herramientas)
| Herramienta | Descripción |
|------------|-------------|
| `GitStatus` | Estado del repositorio |
| `GitDiff` | Diffs de cambios |
| `GitLog` | Historial de commits |
| `GitBlame` | Autoría de líneas |
| `GitCheckout` | Cambiar branch/commit |

#### 5. AI/ML (5 herramientas)
| Herramienta | Descripción |
|------------|-------------|
| `ImageGenerate` | Generar imagen de texto |
| `ImageAnalyze` | Analizar imagen con visión |
| `TextToSpeech` | Texto a audio |
| `SpeechToText` | Audio a texto |
| `CodeInterpreter` | Ejecutar Python aislado |

#### 6. System/Debug (9 herramientas)
| Herramienta | Descripción |
|------------|-------------|
| `Memory` | Memoria persistente |
| `SessionSearch` | Buscar sesiones pasadas |
| `SkillView` | Ver skill |
| `SkillManage` | Gestionar skills |
| `Cronjob` | Tareas programadas |
| `DelegateTask` | Subagentes |
| `Clarify` | Preguntar al usuario |
| `Todo` | Lista de tareas |
| `Exit` | Terminar sesión |

### Comparativa con Hermes:

| Categoría | Claude | Hermes |
|-----------|--------|--------|
| File Ops | 12 | 12 ✅ |
| Terminal | 8 | 8 ✅ |
| Network | 6 | 6 ✅ |
| Git | 5 | 5 ✅ |
| AI/ML | 5 | 5 ✅ |
| System | 9 | 9 ✅ |
| **Total** | **45** | **45** ✅ |

**Conclusión:** Hermes tiene paridad completa en herramientas.

---

## 03: Agentes

### 6 Tipos de Agentes Integrados

#### 01. General-Purpose (Default)
```
Model:     Inherits from parent
Tools:     All tools (*)
Use case:  Complex research, multi-step tasks

Características:
├── Sin restricciones de herramientas
├── Modelo hereda de sesión padre
└── Usado cuando no hay agente especializado
```

#### 02. Explore (Read-only)
```
Model:     Haiku (external) / Inherits (internal)
Tools:     All except Agent, Edit, Write, ExitPlanMode
Use case:  Codebase searches, quick lookups

Características:
├── No puede modificar archivos
├── No puede spawnear subagentes
├── Usa Haiku más barato para external users
├── Mínimo 3 queries antes de return
├── Omite CLAUDE.md (ahorra tokens)
└── Ahorra ~5-15 Gtok/week a escala (34M+ spawns)
```

#### 03. Plan (Architecture)
```
Model:     Inherits from parent
Tools:     Read-only (no Edit, Write, Agent, ExitPlanMode)
Use case:  Design implementation strategy

Características:
├── No puede modificar archivos
├── Output requerido: 3-5 archivos críticos
├── Omite CLAUDE.md y git status
└── Se enfoca en decisiones de diseño
```

#### 04. Verification (Quality Gate)
```
Model:     Inherits from parent
Tools:     Read-only verification tools
Use case:  Verify implementations after changes

Características:
├── Siempre corre en background (non-blocking)
├── Display en rojo en terminal
├── Output: VERDICT: PASS / FAIL / PARTIAL
└── Útil como quality gate en CI/CD
```

#### 05. Claude Code Guide (Documentation)
```
Model:     Haiku
Tools:     Glob, Grep, Read, WebFetch, WebSearch
Use case:  Answer questions about Claude Code

Características:
├── Usa Haiku más barato
├── Auto-denies permission prompts
├── Fuentes: docs oficiales Claude Code
└── Especializado en documentación
```

#### 06. Status Line Setup (Config)
```
Model:     Sonnet
Tools:     Read, Edit only
Use case:  Configure terminal status line

Características:
├── Tool set extremadamente restringido
├── No puede ejecutar shell commands
├── No puede acceder a web
└── Agente single-purpose enfocado
```

### Diagrama de Decisión de Agentes:

```
User Request
    │
    ├─ Simple lookup/search? ────→ Explore Agent
    │
    ├─ Architecture/design? ─────→ Plan Agent
    │
    ├─ Verify implementation? ───→ Verification Agent (background)
    │
    ├─ Claude Code question? ────→ Guide Agent
    │
    ├─ Config status line? ──────→ Status Line Agent
    │
    └─ Default/Complex? ─────────→ General-Purpose Agent
```

### Comparativa con Hermes:

| Agente | Claude | Hermes |
|--------|--------|--------|
| General-Purpose | ✅ | ✅ (delegate_task) |
| Explore | ✅ | ❌ |
| Plan | ✅ | ⚠️ (plan mode existe pero diferente) |
| Verification | ✅ | ❌ |
| Guide | ✅ | ❌ |
| Status Line | ✅ | ❌ |

### Mejoras para Hermes:

1. **Agente Explore** - Búsqueda en codebase con modelo barato
2. **Agente Verification** - Quality gate automático en background
3. **Optimización por modelo** - Usar modelo más barato para tareas simples

---

## 04: Memoria

### Arquitectura del Sistema de Memoria

Claude Code usa un sistema de memoria en archivos dentro de `~/.claude/` con **4 categorías tipadas**.

### Tipos de Memoria:

#### 1. User (Usuario)
```
Propósito:  Rol, preferencias, nivel de conocimiento
Ejemplo:    "Es data scientist, nuevo en React. Explica conceptos 
            frontend mediante analogías con el backend."
Cuándo guardar: Cuando aprendes algo sobre el rol, objetivos 
               o estilo de trabajo del usuario.
```

#### 2. Feedback (Correcciones)
```
Propósito:  Correcciones y enfoques validados
Ejemplo:    "No mockees la base de datos en tests. Un incidente 
            anterior mostró que la divergencia mock/prod rompe 
            migraciones."
Cuándo guardar: Cuando el usuario corrige un enfoque O confirma 
               que una decisión no obvia funcionó bien.
```

#### 3. Project (Trabajo en curso)
```
Propósito:  Trabajo en curso, plazos, incidentes
Ejemplo:    "El freeze de merges empieza el 2026-03-05 para el 
            corte de release mobile. Avisar de PRs no críticos 
            después de esa fecha."
Cuándo guardar: Cuando aprendes quién hace qué, por qué o 
               para cuándo. Las fechas relativas se convierten 
               a absolutas.
```

#### 4. Reference (Recursos externos)
```
Propósito:  Punteros a sistemas externos
Ejemplo:    "Los bugs del pipeline se registran en el proyecto 
            Linear INGEST."
Cuándo guardar: Cuando aprendes sobre recursos en herramientas 
               externas (Linear, Grafana, canales de Slack, etc.).
```

### Estructura de Archivos:

```
~/.claude/projects/<slug>/memory/
├── MEMORY.md              # Índice, máx 200 líneas / 25KB
├── user_role.md           # User memory
├── user_preferences.md    # User memory
├── feedback_testing.md    # Feedback memory
├── feedback_architecture.md # Feedback memory
├── project_timeline.md    # Project memory
└── reference_tools.md     # Reference memory
```

### Qué NO Guardar en Memoria:

| ❌ No Guardar | Razón |
|--------------|-------|
| Patrones de código | Derivable del código |
| Convenciones de archivos | Derivable del código |
| Historial de git | Usa `git log` / `git blame` |
| Soluciones a bugs | El fix está en el código |
| Recetas de arreglos | El fix está en el código |
| Ya documentado en CLAUDE.md | Redundante |
| Detalles de tareas efímeras | No persiste valor |
| Listas de PRs | Se vuelven obsoletas rápido |

### Extracción Automática:

```
Trigger: Tras turnos sin tool calls (silenciosos)
  ↓
Fork del agente principal (background)
  ↓
Máximo 5 turnos para identificar memorias
  ↓
Permisos limitados:
  ├── Read/Grep/Glob: libres
  ├── Bash: solo lectura
  └── Write/Edit: restringido a memory dir
  ↓
Deduplicación + Caché compartida
```

### Límites Críticos:

| Límite | Valor | Comportamiento |
|--------|-------|----------------|
| MEMORY.md líneas | 200 | Truncamiento silencioso |
| MEMORY.md tamaño | 25KB | Truncamiento silencioso |
| Entradas por línea | ~150 chars | Recomendado |

### Comparativa con Hermes:

| Feature | Claude | Hermes |
|---------|--------|--------|
| Memoria persistente | ✅ | ✅ |
| Categorización tipada | ✅ (4 tipos) | ⚠️ (user/memory only) |
| Extracción automática | ✅ (background) | ❌ |
| Archivos separados | ✅ | ❌ (single file) |
| Index con límites | ✅ (200/25KB) | ⚠️ |
| Reglas de qué no guardar | ✅ | ⚠️ (implícito) |

### Mejoras para Hermes:

1. **Categorización tipada** - user/feedback/project/reference
2. **Extracción automática en background** - No bloquea sesión principal
3. **Archivos separados por entrada** - Evita truncamiento
4. **MEMORY.md como índice** - Con límites explícitos

---

## 09: Modo Proactivo KAIROS

### ¿Qué es KAIROS?

**KAIROS** es un modo autónomo experimental donde Claude Code se mantiene activo entre mensajes del usuario. Actúa por iniciativa propia, cambia su comportamiento según el foco de la terminal y está explícitamente orientado a la acción.

### Arquitectura:

```
┌─────────────────────────────────────────────────────┐
│                 KAIROS ARCHITECTURE                  │
├─────────────────────────────────────────────────────┤
│                                                     │
│   ┌─────────┐    ┌─────────┐    ┌─────────┐       │
│   │  Tick   │───▶│ Evaluate│───▶│  Work?  │       │
│   │ Signal  │    │  Focus  │    │ Available│       │
│   └─────────┘    └─────────┘    └─────────┘       │
│                           │           │            │
│                           │    ┌──────┴──────┐    │
│                           │    ▼             ▼    │
│                           │ YES             NO   │
│                           │    │             │    │
│                           │    ▼             ▼    │
│                           │ Execute       Sleep  │
│                           │ Autonomous    Tool   │
│                           │                   │    │
│                           └─────────┬─────────┘    │
│                                     │              │
│                                     ▼              │
│                              Wait Next Tick        │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### Flujo de Trabajo:

#### Fase 1: Señal Tick Recibida
```
Sistema envía <tick> para mantener agente activo
```

#### Fase 2: Evaluar Foco de Terminal
```
¿Terminal enfocada?
├── NO  → Modo autónomo máximo
└── YES → Modo colaborativo
```

#### Fase 3: Buscar Trabajo Útil
```
Escanear:
├── Archivos para leer
├── Tests para ejecutar
├── Cambios para hacer
└── Commits para enviar
```

#### Fase 4: Decisión
```
¿Hay trabajo disponible?
├── YES → Ejecutar autónomamente (sin foco)
│         o mostrar opciones (con foco)
└── NO  → SleepTool (OBLIGATORIO)
```

### Comportamiento según Foco:

| Estado | Comportamiento |
|--------|----------------|
| **Terminal sin foco** | Completamente autónomo: decide, explora, hace commits y push sin prompts ni confirmaciones |
| **Terminal con foco** | Colaborativo: muestra opciones al usuario, pregunta antes de grandes cambios |

### SleepTool - Obligatoria

```
Si no hay nada útil que hacer, Claude DEBE llamar a SleepTool.
Nunca puede responder con texto de espera inactiva sin dormir primero.
```

### Feature Flag:

```
PROACTIVE / KAIROS
├── Estado: Experimental
├── Build: No disponible en builds estándar
└── Código: Existe en source pero no habilitado públicamente
```

### Comparativa con Hermes:

| Feature | Claude | Hermes |
|---------|--------|--------|
| Modo autónomo | ✅ (KAIROS) | ❌ |
| Señales tick | ✅ | ❌ |
| SleepTool | ✅ | ❌ |
| Comportamiento por foco | ✅ | ❌ |
| Cronjob | ⚠️ (programado) | ✅ (cronjob tool) |

### Mejoras para Hermes:

1. **Modo autónomo verdadero** - No solo cronjob programado
2. **Señales tick** - Mantener agente vivo entre inputs
3. **SleepTool** - Para cuando no hay trabajo
4. **Comportamiento contextual** - Según estado del entorno

---

## 10: Características Ocultas

### 10 Feature Flags

| Flag | Estado | Descripción |
|------|--------|-------------|
| `PROACTIVE / KAIROS` | experimental | Autonomous mode. Claude recibe `<tick>` prompts y actúa sin user input |
| `COORDINATOR_MODE` | experimental | Multi-agent orchestration. Main session dispatches to sub-agents |
| `BRIDGE_MODE` | documentado | IDE integration bridge. VS Code, JetBrains inline suggestions |
| `DAEMON` | experimental | Background daemon mode. Persistent process sin terminal visible |
| `VOICE_MODE` | solo interno | Voice input support. Speech-to-text para prompts |
| `AGENT_TRIGGERS` | experimental | Enables CronCreate, CronDelete, CronList, RemoteTrigger tools |
| `MONITOR_TOOL` | experimental | MonitorTool para performance y observability |
| `CACHED_MICROCOMPACT` | documentado | Auto-cleanup de old tool results. Reemplaza stale Read/Bash/Grep con `[Old tool result content cleared]` |
| `EXPERIMENTAL_SKILL_SEARCH` | experimental | Skill discovery dinámico basado en task context |
| `VERIFICATION_AGENT` | documentado | Verification Agent integrado que corre en background |

### 4 Capacidades Ocultas

#### 1. Undercover Mode
```
For internal Anthropic users:
└── Model names y IDs ocultos en system prompt
    └── Previene modelos unanounced en commits/PRs/history
```

#### 2. Scratchpad
```
Temporary isolated directory per session:
├── Claude puede escribir libremente sin permission prompts
├── Alternative a /tmp
└── Cleaned up after session
```

#### 3. User Hooks
```
Shell commands en settings.json que ejecutan en response a eventos:
├── Tool calls
├── Session start
└── Specific triggers

Claude trata hook output como si viniera directamente del usuario.
```

#### 4. Worktree Detection
```
Claude detecta si corre dentro de git worktree:
├── No cd a original repo root
└── Respeta worktree isolation
```

### Comparativa con Hermes:

| Feature | Claude | Hermes |
|---------|--------|--------|
| Feature flags | ✅ (10) | ❌ |
| Undercover mode | ✅ | ❌ |
| Scratchpad | ✅ | ❌ |
| User hooks | ✅ | ❌ |
| Worktree detection | ✅ | ⚠️ |

### Mejoras para Hermes:

1. **User Hooks** - Automatización basada en eventos
2. **Scratchpad** - Directorio temporal aislado por sesión
3. **Feature flags** - Control de features experimentales

---

## 11: Consejos Prácticos

### 10 Consejos del Código Fuente

#### #01: Usa CLAUDE.md - Da forma a todo
```
CLAUDE.md es lo primero que se carga en contexto y guía todo comportamiento.
Colócalo en la raíz del repositorio.

Cada regla, convención o contexto ahí se aplica automáticamente en cada sesión.
```

#### #02: El sistema de memoria persiste entre sesiones
```
Claude guarda cosas entre sesiones en ~/.claude/projects/<slug>/memory/

Puedes pedirle que recuerde hechos, preferencias o decisiones y los 
recuperará en futuras conversaciones automáticamente.
```

#### #03: Los agentes Explore usan Haiku - Delégales las búsquedas
```
El agente Explore usa Haiku, más barato y rápido (no tu modelo principal).

Para búsquedas simples en el código, pedirle a Claude que use el agente 
Explore ahorra tokens y dinero frente a que el modelo principal haga 
la misma búsqueda.
```

#### #04: /fast cuesta 6x más para el mismo modelo
```
El modo fast NO cambia a un modelo diferente.

Usa el mismo Opus 4.6 pero con throughput prioritario.

El coste sube de $5/Mtok a $30/Mtok de entrada, un recargo de 6x.

Úsalo solo cuando la velocidad justifique realmente el precio.
```

#### #05: El auto-compact se activa a ~13K tokens del límite
```
Cuando quedan unos 13.000 tokens antes del límite de contexto, 
Claude lanza automáticamente un agente para resumir conversación.

Puedes ejecutar /compact manualmente antes de llegar al límite para 
obtener una compresión más limpia y controlada.
```

#### #06: bypassPermissions omite TODAS las comprobaciones de seguridad
```
Este modo aprueba automáticamente cada llamada a herramienta, 
incluso las destructivas como borrar archivos o git force-push.

Úsalo solo en entornos completamente aislados y de confianza donde 
hayas revisado lo que va a ejecutarse.
```

#### #07: El clasificador YOLO bloquea curl, wget y ssh en modo auto
```
En modo de permisos automático, un clasificador de IA de 2 etapas 
bloquea ciertos comandos considerados de alto riesgo:

├── curl, wget, ssh
├── git, kubectl, aws
└── Más comandos sensibles

Si los necesitas en modo auto, debes aprobarlos manualmente o 
configurar reglas de allow explícitas.
```

#### #08: MEMORY.md tiene un límite duro de 200 líneas
```
El archivo índice MEMORY.md siempre se carga en contexto.

Si supera las 200 líneas o 25KB, se trunca silenciosamente y las 
entradas de más simplemente desaparecen.

Mantén el índice conciso y nunca escribas contenido de memoria 
directamente en él, solo punteros a archivos individuales.
```

#### #09: Puedes definir agentes personalizados en archivos markdown
```
Los agentes personalizados se definen en archivos .md con frontmatter YAML
que especifica herramientas, modelo y modo de permisos.

Claude los carga automáticamente.

Puedes crear agentes especializados con conjuntos de herramientas 
restringidos para tareas más seguras y enfocadas.
```

#### #10: El Agente de Verificación siempre corre en segundo plano
```
El Agente de Verificación integrado se ejecuta tras las implementaciones
y siempre emite un veredicto estructurado:

├── PASS
├── FAIL
└── PARTIAL

Aparece en rojo en la terminal para destacar.

Esto lo hace útil como puerta de calidad automatizada en flujos CI/CD.
```

---

## 12: Skills

### ¿Qué son Skills?

Skills son archivos Markdown con frontmatter YAML que inyectan prompts especializados en las conversaciones.

**Claude Code incluye 17 skills integrados** y permite crear skills personalizados a nivel de proyecto y usuario.

### Arquitectura del Sistema de Skills:

```
┌─────────────────────────────────────────────────────────┐
│              SKILLS SYSTEM ARCHITECTURE                  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌──────────────────────────────────────────────┐      │
│  │           Skill Tool (Invocation)             │      │
│  │  - Invoca modelo para ejecutar skills         │      │
│  └──────────────────────────────────────────────┘      │
│                      │                                  │
│              ┌───────┴───────┐                         │
│              ▼               ▼                         │
│  ┌──────────────┐    ┌──────────────┐                 │
│  │ Bundled      │    │ Skill Loader │                 │
│  │ Skills       │    │ (from disk)  │                 │
│  │ (compiled)   │    │              │                 │
│  └──────────────┘    └──────────────┘                 │
│              │               │                         │
│              └───────┬───────┘                         │
│                      ▼                                 │
│              ┌──────────────┐                         │
│              │ Skill        │                         │
│              │ Discovery    │                         │
│              │ (runtime)    │                         │
│              └──────────────┘                         │
│                      │                                  │
│              ┌───────┴───────┐                         │
│              ▼               ▼                         │
│  ┌──────────────┐    ┌──────────────┐                 │
│  │ Skill        │    │ Usage        │                 │
│  │ Listing      │    │ Tracking     │                 │
│  │ (1% budget)  │    │ (decay)      │                 │
│  └──────────────┘    └──────────────┘                 │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 7 Componentes Principales:

| Componente | Archivo | Propósito |
|------------|---------|-----------|
| SkillTool | src/tools/SkillTool/ | Herramienta que invoca el modelo para ejecutar skills |
| Bundled Skills | src/skills/bundled/ | Skills compilados en el binario de la CLI |
| Skill Loader | src/skills/loadSkillsDir.ts | Carga skills desde directorios en disco |
| Skill Discovery | src/utils/skills/skillChangeDetector.ts | Detección dinámica de nuevos skills en runtime |
| Skill Listing | src/utils/attachments.ts | Inyecta listado de skills en system-reminder cada turno |
| Usage Tracking | src/utils/suggestions/skillUsageTracking.ts | Seguimiento con decaimiento exponencial para ordenar sugerencias |
| Skill Improvement | src/utils/hooks/skillImprovement.ts | Hook post-muestreo que mejora automáticamente prompts de skills |

### Fuentes de Carga (por prioridad):

| # | Fuente | Ruta | Alcance |
|---|--------|------|---------|
| 1 | Gestionado (política) | `<managed_path>/.claude/skills/` | Corporativo / toda organización |
| 2 | Usuario | `~/.claude/skills/` | Personal, todos los repos |
| 3 | Proyecto | `.claude/skills/` (y padres hasta home) | Proyecto, compartido con equipo |
| 4 | Directorios adicionales | `--add-dir <path>/.claude/skills/` | Específico de sesión |
| 5 | Comandos legacy | `~/.claude/commands/` y `.claude/commands/` | Formato obsoleto (deprecado) |
| 6 | Integrados | Compilados en binario | Incorporados |
| 7 | Plugin | Instalados via marketplace | Alcance del plugin |
| 8 | MCP | Desde servidores MCP conectados | Alcance del servidor |
| 9 | Dinámico | Descubiertos en runtime al tocar archivos | Condicional a ruta |

### Formato del Archivo de Skill:

```
.claude/skills/<nombre>/SKILL.md

---
name: Mi Skill                    # Nombre a mostrar (default: nombre directorio)
description: Descripción corta     # Aparece en listado de skills
allowed-tools:                    # Lista blanca de herramientas
  - Bash(npm:*)
  - Read
when_to_use: Cuándo auto-invocar  # Cuándo debe auto-invocar el modelo
argument-hint: "Sugerencia"       # Texto de sugerencia para argumentos
model: sonnet                     # Sobreescribe modelo (sonnet|opus|haiku|inherit)
effort: low                       # Sobreescribe esfuerzo (low|medium|high|max)
context: inline                   # inline: expande en conversación; fork: sub-agente
user-invocable: true              # Si usuario puede invocar con /nombre
disable-model-invocation: false    # Impide auto-invocación del modelo
paths:                            # Patrones glob para activación condicional
  - "src/api/*"
  - "*.test.ts"
hooks:                            # Hooks de ciclo de vida con alcance de sesión
  PreToolUse: [...]
  PostToolUse: [...]
skills:                           # Skills a precargar cuando este se ejecuta
  - otro-skill
---

Contenido del prompt especializado aquí...
```

### Variables de Contenido:

| Variable | Descripción |
|----------|-------------|
| `$ARGUMENTS` o `$1`, `$2` | Argumentos pasados por usuario al invocar |
| `${CLAUDE_SKILL_DIR}` | Directorio base del archivo de skill |
| `${CLAUDE_SESSION_ID}` | ID de sesión actual |
| `!`comando`` | Ejecución de shell en línea - salida inyectada en prompt al cargarse |

### 17 Skills Integrados:

#### Skills Públicos (10):

| Skill | Auto-Invoke | Tools | Descripción |
|-------|-------------|-------|-------------|
| `/update-config` | ✅ | Read | Escribe cambios en settings.json. Contiene schema completo de configuración |
| `/keybindings-help` | ✅ | Read | Referencia para editar keybindings.json. Auto-invoca cuando preguntas sobre atajos |
| `/debug` | ❌ | Read, Grep | Lee final del log de depuración. Proceso de investigación en 5 pasos |
| `/simplify` | ✅ | Todas | Revisión de código en 3 fases. Lanza 3 agentes en paralelo |
| `/batch` | ❌ | Todas | Orquestador de cambios a gran escala. Descompone trabajo en 5-30 unidades |
| `/loop` | ❌ | Todas | CronCreate. Programa tarea recurrente. Convierte intervalos a cron |
| `/schedule` | ❌ | RemoteTrigger, AskUserQuestion | Programa agentes remotos. Asistente interactivo |
| `/claude-api` | ✅ | Read, Grep, Glob, WebFetch | Carga 247KB de documentación de API integrada |
| `/claude-in-chrome` | ❌ | mcp__claude-in-chrome__* | Activa herramientas de automatización del navegador Chrome |
| `/insights` | ❌ | Todas | Genera informe analítico de sesiones. Lazy load |

#### Skills Exclusivos de Anthropic (5):

| Skill | Descripción |
|-------|-------------|
| `/verify` | Verifica que cambio de código funciona ejecutando realmente la aplicación |
| `/lorem-ipsum` | Genera texto de relleno aleatorio. Default 10.000 tokens, max 500.000 |
| `/skillify` | Proceso en 4 pasos para capturar workflow repetible como SKILL.md |
| `/remember` | Revisión de memoria en 4 pasos: recopilar, clasificar, deduplicar, proponer |
| `/stuck` | Diagnostica sesiones congeladas/lentas. Inspecciona procesos, CPU, logs |

#### Skills con Feature Flag (2):

| Skill | Flag | Descripción |
|-------|------|-------------|
| `/dream` | KAIROS | Consolida logs diarios en entradas estructuradas de MEMORY.md. Ejecuta por la noche en modo autónomo |
| `/hunter` | REVIEW_ARTIFACT | Skill de caza de bugs y artefactos de revisión |

### Sistema de Descubrimiento:

#### Aparición Automática:
```
Los skills se listan en mensajes system-reminder cada turno.
Presupuesto: 1% de la ventana de contexto.
Los skills integrados NUNCA se truncan.
```

#### Activación Basada en Rutas:
```
Los skills con `paths:` en frontmatter solo se activan cuando
el modelo toca archivos que coincidan con esos patrones glob.
```

#### Descubrimiento Dinámico:
```
Al leer/escribir archivos, Claude recorre los directorios padre
buscando directorios .claude/skills/.

Esto permite jerarquías de skills anidadas.
```

### Comparativa con Hermes:

| Feature | Claude | Hermes |
|---------|--------|--------|
| Skills integrados | ✅ (17) | ✅ (muchos) |
| Auto-invocación | ✅ | ⚠️ (parcial) |
| Variables dinámicas | ✅ ($ARGUMENTS, !`cmd`) | ❌ |
| Frontmatter avanzado | ✅ | ⚠️ (básico) |
| Discovery dinámico | ✅ | ❌ |
| Paths-based activation | ✅ | ❌ |
| Hooks en skills | ✅ | ❌ |
| Skill improvement hook | ✅ | ❌ |

### Mejoras para Hermes:

1. **Variables dinámicas** - $ARGUMENTS, !`comando`
2. **Frontmatter avanzado** - allowed-tools, model, effort, paths
3. **Discovery dinámico** - Timeo real, jerarquías
4. **Activación por paths** - Condición basada en archivos tocados
5. **Hooks en skills** - Ciclo de vida integrado

---

## 13: Comandos de Barra

### ~100 Comandos en 5 Categorías

#### Categoría 1: Comandos de Usuario Principales (~45)

Siempre visibles en /help y typeahead. Disponibles en todos los entornos.

| Comando | Tipo | Descripción |
|---------|------|-------------|
| `/clear` | local | Borra historial de conversación. A diferencia de /compact, no conserva resumen |
| `/compact` | local | Limpia historial pero conserva resumen. Acepta instrucciones personalizadas |
| `/model` | local-jsx | Cambia modelo de IA. Selector interactivo |
| `/config` | local-jsx | Abre panel de configuración interactivo |
| `/memory` | local-jsx | Abre editor de archivos de memoria CLAUDE.md |
| `/diff` | local-jsx | Vista de cambios no confirmados y diffs por turno |
| `/cost` | local | Uso de tokens y desglose de costes. Oculto para suscriptores claude.ai |
| `/resume` | local-jsx | Reabre conversación anterior por ID o búsqueda |
| `/vim` | local | Activa/desactiva atajos Vim en editor de entrada |
| `/theme` | local-jsx | Selector de tema interactivo |
| `/doctor` | local-jsx | Ejecuta diagnósticos sobre instalación, configuración, API, hooks, MCP |
| `/export` | local-jsx | Exportar conversación |
| `/add-dir` | local-jsx | Agrega directorio de trabajo adicional al ámbito de sesión |
| `/color` | local-jsx | Establece color de barra de prompt para sesión actual |
| `/effort` | local-jsx | Controla cuánto razonamiento aplica modelo (low/medium/high/max/auto) |
| `/keybindings` | local | Abre ~/.claude/keybindings.json para editar |
| `/release-notes` | local | Muestra notas de versión actual |
| `/stats` | local-jsx | Muestra estadísticas de uso e historial de actividad |
| `/btw` | local-jsx | **Haz una pregunta rápida sin interrumpir flujo principal** |
| `/exit` | local-jsx | Cierra Claude Code |
| `/agents` | local-jsx | Gestiona configuraciones de agentes personalizados |
| `/plugin` | local-jsx | Gestiona plugins del marketplace |
| `/ide` | local-jsx | Muestra estado de integración con IDE |
| `/feedback` | local-jsx | Envía comentarios o reportes de errores |
| `/insights` | prompt | Genera informe analítico de sesiones |
| `/statusline` | prompt | Configura línea de estado del shell |
| `/stickers` | local | Abre página para pedir stickers físicos |

#### Categoría 2: Restringidos por Plataforma (~15)

| Comando | Plataforma | Descripción |
|---------|------------|-------------|
| `/usage` | claude-ai | Muestra uso y límites del plan actual |
| `/upgrade` | claude-ai | Flujo de actualización al plan Max |
| `/desktop` | claude-ai | Transfiere sesión actual a Claude Desktop |
| `/mobile` | cualquiera | Muestra código QR para app móvil |
| `/chrome` | claude-ai | Configura extensión Claude en Chrome |
| `/login` | cualquiera | Flujo de login OAuth |
| `/logout` | cualquiera | Cierra sesión |
| `/install-github-app` | claude-ai, console | Configura Claude como workflow de GitHub Actions |
| `/install-slack-app` | claude-ai | Instala app de Claude en Slack |
| `/extra-usage` | cualquiera | Configura uso en exceso |
| `/privacy-settings` | cualquiera | Gestión de configuración de privacidad |
| `/passes` | cualquiera | Genera pases de referencia para semanas gratuitas |
| `/session` | solo remoto | Muestra URL y código QR para sesión remota |
| `/remote-env` | claude-ai | Configura entorno remoto por defecto |
| `/sandbox` | sandboxable | Configura modo sandbox para ejecución de comandos |

#### Categoría 3: Comandos Ocultos (4)

| Comando | Descripción |
|---------|-------------|
| `/output-style` | Deprecado. Redirige a /config |
| `/heapdump` | Vuelca heap de JavaScript en ~/Desktop. Herramienta de depuración interna |
| `/rate-limit-options` | Se dispara automáticamente cuando se alcanzan límites. Solo claude.ai |
| `/thinkback-play` | Reproduce animación thinkback. Requiere flag tengu_thinkback |

#### Categoría 4: Con Feature Flag (~15)

| Flag | Comando | Descripción |
|------|---------|-------------|
| PROACTIVE / KAIROS | `/proactive` | Activa/desactiva modo proactivo/autónomo KAIROS |
| KAIROS_BRIEF | `/brief` | Activa/desactiva modo de salida breve |
| KAIROS | `/assistant` | Comando de modo asistente |
| BRIDGE_MODE | `/bridge` | Modo puente con el IDE |
| VOICE_MODE | `/voice` | Activa/desactiva modo de entrada por voz |
| HISTORY_SNIP | `/force-snip` | Fuerza recorte del historial |
| WORKFLOW_SCRIPTS | `/workflows` | Gestiona scripts de workflow |
| CCR_REMOTE_SETUP | `/web-setup` | Configura Claude Code en la web |
| KAIROS_GITHUB_WEBHOOKS | `/subscribe-pr` | Suscribirse a webhooks de PR |
| ULTRAPLAN | `/ultraplan` | Modo de planificación ultra |
| FORK_SUBAGENT | `/fork` | Fork de sub-agente (reemplaza alias de /branch) |
| BUDDY | `/buddy` | Compañero buddy |
| tengu_thinkback | `/think-back` | Revisión del año 2025 |
| tengu_ultrareview | `/ultrareview` | Revisión profunda de bugs (~10-20 min) |

#### Categoría 5: Exclusivos de Anthropic (~22)

Solo habilitados cuando `process.env.USER_TYPE === 'ant'`

| Comando | Descripción |
|---------|-------------|
| `/files` | Lista todos los archivos actualmente en contexto |
| `/tag` | Añade/elimina etiqueta buscable en sesión actual |
| `/version` | Imprime versión de esta sesión |
| `/commit` | Crea commits git con atribución correcta |
| `/commit-push-pr` | Flujo completo: commit, push y crear PR |
| `/issue` | Reporta problema relacionado con modelo |
| `/share` | Sube transcripción completa de sesión para bugs de producto |
| `/init-verifiers` | Crea skill(s) de verificador para verificación automatizada |
| `/bridge-kick` | Inyecta fallos de puente para pruebas de recuperación |
| `/backfill-sessions` | Rellena datos de sesión |
| `/break-cache` | Fuerza invalidación de caché |
| `/bughunter` | Herramienta de caza de bugs |
| `/good-claude` | Recompensa de buen Claude |
| `/ctx_viz` | Visualización de contexto (interno) |
| `/mock-limits` | Simula límites de tasa para pruebas |
| `/onboarding` | Flujo de incorporación |
| `/summary` | Resumen de sesión |
| `/teleport` | Teletransportarse a entorno remoto |
| `/reset-limits` | Resetea límites de tasa |
| `/ant-trace` | Trazado de Anthropic |
| `/perf-issue` | Reporte de problemas de rendimiento |
| `/env` | Inspección del entorno |

### Tres Comandos que la Mayoría no Conoce:

1. **`/btw`** - Permite hacer una pregunta puntual sin afectar la conversación principal
2. **`/rewind`** - Restaura el código y estado de conversación a un checkpoint anterior
3. **`/branch`** - Bifurca la conversación para explorar dos enfoques desde el mismo punto sin perder ninguno

### Comparativa con Hermes:

| Comando | Claude | Hermes |
|---------|--------|--------|
| /clear | ✅ | ✅ |
| /compact | ✅ | ⚠️ |
| /model | ✅ | ⚠️ |
| /config | ✅ | ⚠️ |
| /memory | ✅ | ⚠️ |
| /diff | ✅ | ❌ |
| /cost | ✅ | ❌ |
| /resume | ✅ | ❌ |
| /btw | ✅ | ❌ |
| /effort | ✅ | ❌ |
| /doctor | ✅ | ⚠️ |

### Mejoras para Hermes:

1. **`/btw`** - Pregunta lateral sin interrumpir
2. **`/diff`** - Vista de cambios por turno
3. **`/effort`** - Control de nivel de razonamiento
4. **`/cost`** - Tracking de uso de tokens

---

## 16: Modo Coordinador

### Dos Sistemas Multi-Agente Distintos

```
┌─────────────────────────────────────────────────────────┐
│            MULTI-AGENT SYSTEMS IN CLAUDE CODE           │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  MODO COORDINADOR              TEAM/SWARM              │
│  (Hub-and-Spoke)             (Peer-to-Peer)            │
│                                                         │
│    Coordinador                  Team Lead              │
│    (solo Agent,                (herramientas           │
│     SendMessage,                completas)             │
│     TaskStop)                        │                 │
│         │                         │                   │
│    ┌────┼────┐                  ┌──┴──┐               │
│    ▼    ▼    ▼                  ▼      ▼              │
│  W1   W2   W3              Integrante A               │
│  (herramientas            Integrante B                │
│   completas)                 │                        │
│                              └──────┬────────┐       │
│                                    │      │         │
│                              Integrante C  │         │
│                                    │      │         │
│                              ┌──────┴──────┴───┐    │
│                              │                  │    │
│                              └──────────────────┘    │
│                                                         │
│  Activación:                          Activación:      │
│  CLAUDE_CODE_COORDINATOR_MODE=1     Agent tool con    │
│                                     team_name param    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Topologías:

#### Modo Coordinador (Hub-and-Spoke):
```
Coordinador (solo Agent, SendMessage, TaskStop)
┌────┼────┐
Worker 1 Worker 2 Worker 3
(herr. completas) (herr. completas) (herr. completas)
```

- Se activa con `CLAUDE_CODE_COORDINATOR_MODE=1`
- El coordinador **no puede tocar el sistema de archivos directamente**

#### Team/Swarm (Peer-to-Peer):
```
Team Lead
    │
Integrante A ── SendMessage ──┘
    │
Integrante B
```

- Se activa pasando `team_name` a la herramienta Agent
- Se visualiza en paneles tmux divididos

### Modo Coordinador - Detalle:

#### Activación:
```bash
Requiere feature flag COORDINATOR_MODE habilitado en compilación,
más variable de entorno:

CLAUDE_CODE_COORDINATOR_MODE=1
```

#### Qué Cambia:

| Aspecto | Modo Normal | Modo Coordinador |
|---------|-------------|------------------|
| System prompt | Prompt estándar | Prompt específico de coordinador |
| Herramientas disponibles | Todas (~45) | Solo Agent, SendMessage, TaskStop, SyntheticOutput |
| Acceso a archivos | Directo (Read, Edit, Write) | Solo a través de workers |
| Acceso a shell | Directo (Bash) | Solo a través de workers |

#### Flujo de Trabajo en 4 Fases:

| Fase | Quién | Propósito |
|------|-------|-----------|
| **1. Investigación** | Workers (en paralelo) | Explorar codebase — pueden correr en paralelo libremente |
| **2. Síntesis** | Coordinador | Leer hallazgos, escribir especificaciones con rutas y números de línea exactos |
| **3. Implementación** | Workers (uno por conjunto de archivos) | Realizar cambios según especificación — un worker a la vez por área de archivos |
| **4. Verificación** | Workers | Comprobar que funciona — puede correr junto a implementación en áreas distintas |

#### Formato de Resultado del Worker:

```xml
<task-notification>
  <task-id>agent-a1b2c3</task-id>
  <status>completed</status>
  <!-- completed | failed | killed -->
  <summary>Resumen breve de lo que ocurrió</summary>
  <result>Salida detallada del worker</result>
  <usage>Estadísticas de uso de tokens</usage>
</task-notification>
```

#### Decisión: Continuar vs. Lanzar Nuevo

| Situación | Acción | Razón |
|-----------|--------|-------|
| Worker de investigación exploró archivos que hay que editar | Continuar (SendMessage) | Ya tiene contexto cargado |
| Investigación amplia pero implementación estrecha | Lanzar nuevo | No cargar contexto innecesario |
| Corregir un fallo | Continuar | Tiene contexto del error |
| Verificar código de otro worker | Lanzar nuevo | Visión fresca, sin sesgo |
| El enfoque anterior era totalmente erróneo | Lanzar nuevo | Pizarra en blanco |

#### ⚠️ Regla Crítica:

> **Los workers no pueden ver la conversación del coordinador**
>
> Cada prompt del worker debe ser completamente autónomo. El coordinador debe sintetizar los hallazgos e incluir rutas de archivo, números de línea e instrucciones exactas.
>
> **Nunca** escribas "basándote en tus hallazgos": el worker no tiene acceso al contexto previo.

### Sistema Team/Swarm:

#### Estructura del Equipo:

| Componente | Ruta |
|------------|------|
| Config del equipo | `~/.claude/teams/{nombre-equipo}/config.json` |
| Lista de tareas | `~/.claude/tasks/{nombre-equipo}/` |
| Buzones | `~/.claude/teams/{nombre-equipo}/inboxes/{nombre}.json` |
| Nombre del líder | `"team-lead"` (fijo) |

#### Flujo de Trabajo del Equipo:

1. Líder crea equipo con `TeamCreate`
2. Crear tareas con herramientas `Task`
3. Lanzar integrantes con herramienta `Agent` (parámetros `team_name` + `name`)
4. Asignar tareas con `TaskUpdate` (campo `owner`)
5. Integrantes trabajan y marcan tareas como completadas
6. Integrantes se comunican via `SendMessage`
7. Apagado ordenado: `SendMessage` con `{type: "shutdown_request"}`
8. Limpieza con `TeamDelete` (solo funciona cuando no hay integrantes activos)

#### Tipos de Integrante:

| Tipo | Descripción |
|------|-------------|
| **En-proceso** | Usa AsyncLocalStorage para contexto aislado dentro del mismo proceso. Se usa para testing y modo sin cabecera |
| **Tmux** | Se ejecuta como proceso separado de Claude Code en un panel tmux. Cada panel tiene color de borde y título únicos |
| **iTerm2** | Backend alternativo para iTerm2 en macOS, usando AppleScript para gestión de pestañas/divisiones |

#### Distribución tmux:

**Dentro de sesión tmux existente:**
- Divide ventana actual
- Team lead: panel izquierdo 30%
- Integrantes: panel derecho 70%
- Layout: main-vertical

**Fuera de tmux:**
- Crea sesión nueva: `claude-swarm`
- Nombre de ventana: `swarm-view`
- Socket aislado: `claude-swarm-{pid}`
- Layout: tiled

### Herramienta SendMessage:

Herramienta de doble propósito:
- Continúa workers existentes en Modo Coordinador
- Enruta mensajes entre integrantes en Team/Swarm

#### En Modo Coordinador:
```javascript
// Continuar worker existente por ID de agente
SendMessage({
  to: "agent-a1b2c3",
  message: "Corrige el bug en auth.ts:45..."
})
// El worker reanuda con el contexto completo
```

#### En Team/Swarm:
```javascript
// Mensaje directo a un integrante
SendMessage({
  to: "backend-dev",
  message: "..."
})

// Difusión a todos (usar con moderación)
SendMessage({
  to: "*",
  message: "Tests OK"
})
```

### Lógica de Enrutamiento de Mensajes:

| Patrón | Descripción |
|--------|-------------|
| `bridge:<id>` | Sesión remota via REPL bridge |
| `uds:<ruta>` | Peer local via Unix Domain Socket |
| ID de agente registrado | Encolar o reanudar el agente en proceso |
| `"*"` | Difusión a todos via buzón de archivos |
| Nombre de integrante | Escribir en buzón de archivos del integrante |

### Sistema de Buzones:

Mensajería basada en archivos JSON con `proper-lockfile` para evitar condiciones de carrera.

```
{
  "from": "string",        // Nombre del remitente
  "text": "string",       // Contenido del mensaje
  "timestamp": "number",  // Timestamp Unix
  "read": "boolean",      // Estado de lectura
  "color?": "string",     // Color del remitente (para UI)
  "summary?": "string"    // Resumen breve
}
```

Los mensajes se inyectan en el contexto del integrante como XML:

```xml
<teammate-message teammate_id="frontend-dev" color="blue" summary="Encontré el bug CSS">
  El problema está en src/styles/main.css línea 42. La propiedad 
  flex-direction está como "column" pero debería ser "row".
</teammate-message>
```

### Comparador: Coordinador vs Team/Swarm

| Aspecto | Modo Coordinador | Team/Swarm |
|---------|------------------|------------|
| Topología | Hub-and-spoke | Peer-to-peer |
| Comunicación | Coordinador ↔ Workers solo | Cualquier integrante ↔ Cualquier integrante |
| Herramientas del coord. | Agent, SendMessage, TaskStop solo | Herramientas completas |
| Herramientas de workers | Completas (sin Agent/SendMessage) | Completas + SendMessage |
| Mensajería | XML task-notification | Buzones de archivos JSON |
| Terminal UI | Sin UI especial | Paneles tmux divididos |
| Activación | CLAUDE_CODE_COORDINATOR_MODE=1 | Agent tool con param team_name |
| Ideal para | Tareas complejas que necesitan orquestación estricta | Trabajo paralelo colaborativo |

### ⚠️ La Restricción Clave:

> **El coordinador no tiene acceso al sistema de archivos.**
>
> No puede leer, escribir ni ejecutar comandos. Toda acción sobre el código debe pasar por un worker.
>
> Esto convierte al coordinador en una capa puramente de razonamiento y delegación: puede planificar y orquestar sin hacer cambios accidentalmente.

### Comparativa con Hermes:

| Feature | Claude | Hermes |
|---------|--------|--------|
| Multi-agente | ✅ (2 sistemas) | ✅ (delegate_task) |
| Modo Coordinador | ✅ | ❌ |
| Team/Swarm | ✅ | ❌ |
| SendMessage | ✅ | ❌ |
| Buzones de mensajería | ✅ | ❌ |
| Separación coord/worker | ✅ | ❌ |

### Mejoras para Hermes:

1. **Modo Coordinador** - Separación estricta razonamiento/ejecución
2. **Team/Swarm** - Peer-to-peer colaborativo
3. **SendMessage** - Continuar workers existentes
4. **Buzones de mensajería** - Comunicación entre agentes

---

## 18: Hooks

### ¿Qué son Hooks?

Hooks son comandos de shell, prompts LLM, agentes multi-turno o llamadas HTTP que se ejecutan en respuesta a eventos de Claude Code.

**Pueden:**
- Bloquear llamadas a herramientas
- Post-procesar resultados
- Transformar prompts
- Auto-formatear archivos
- Controlar permisos programáticamente

### Resumen:

```
┌─────────────────────────────────────────────────────┐
│              HOOKS SYSTEM OVERVIEW                   │
├─────────────────────────────────────────────────────┤
│                                                     │
│  27 eventos de hook                                 │
│  4 tipos de hook                                    │
│  7 fuentes de hooks                                 │
│  ∥ todos en paralelo                                │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### Automatización Basada en Eventos:

> Cada vez que Claude ejecuta una herramienta, inicia una sesión, solicita un permiso o completa un turno, los hooks se activan. Se ejecutan en **paralelo**, reciben un payload JSON por stdin y devuelven JSON estructurado por stdout. El código de salida **2** bloquea la operación y envía stderr al modelo.

### Fuentes de Hooks (Orden de Prioridad):

| # | Fuente | Ubicación | Alcance |
|---|--------|-----------|---------|
| 1 | Política (managed) | Configuración gestionada | Empresa completa, máxima autoridad |
| 2 | Configuración de usuario | `~/.claude/settings.json` | Personal, todos los proyectos |
| 3 | Configuración de proyecto | `.claude/settings.json` | Compartida con el equipo |
| 4 | Configuración local | `.claude/settings.local.json` | Privada por proyecto |
| 5 | Hooks de plugin | `~/.claude/plugins/*/hooks/hooks.json` | Con alcance al plugin |
| 6 | Hooks de sesión | En memoria (desde skills/agentes) | Temporales, solo sesión actual |
| 7 | Hooks de función | En memoria (SDK/plugins) | Validación programática |

**Todos los hooks que coincidan para un evento dado se ejecutan en paralelo.**

### Los 27 Eventos de Hook:

#### Ciclo de vida de herramientas:

| Evento | Descripción |
|--------|-------------|
| `PreToolUse` | Antes de ejecutar la herramienta. Puede bloquear o modificar la entrada |
| `PostToolUse` | Después de que la herramienta tiene éxito. Puede inyectar contexto |
| `PostToolUseFailure` | Después de que la herramienta falla o es interrumpida |

#### Sesión:

| Evento | Descripción |
|--------|-------------|
| `SessionStart` | startup / resume / clear / compact |
| `SessionEnd` | clear / resume / logout / exit / other |
| `UserPromptSubmit` | Cuando el usuario envía un prompt. Puede bloquear |
| `Stop` | Turno completado (sin más llamadas a herramientas) |
| `StopFailure` | El turno falló con un error |

#### Setup:

| Evento | Descripción |
|--------|-------------|
| `Setup` | Configuración única: init / maintenance |

#### Permisos:

| Evento | Descripción |
|--------|-------------|
| `PermissionRequest` | Antes de mostrar el diálogo de permiso. Puede auto-aprobar |
| `PermissionDenied` | Después de que el usuario deniega. Puede reintentar |

#### Subagentes y Equipos:

| Evento | Descripción |
|--------|-------------|
| `SubagentStart` | Cuando se lanza un subagente |
| `SubagentStop` | Cuando un subagente completa |
| `TeammateIdle` | Un compañero no tiene trabajo |
| `TaskCreated` | Tarea creada en un equipo |
| `TaskCompleted` | Tarea completada |

#### Contexto:

| Evento | Descripción |
|--------|-------------|
| `PreCompact` | Antes de la compactación. manual / auto |
| `PostCompact` | Después de la compactación. Incluye resumen |
| `InstructionsLoaded` | Cuando se cargan CLAUDE.md / archivos de memoria |
| `ConfigChange` | Archivos de configuración cambiados |

#### MCP y Sistema de Archivos:

| Evento | Descripción |
|--------|-------------|
| `Elicitation` | Un servidor MCP solicita entrada del usuario |
| `ElicitationResult` | Después de respuesta a elicitación MCP |
| `WorktreeCreate` | Worktree de git creado |
| `WorktreeRemove` | Worktree de git eliminado |
| `CwdChanged` | Directorio de trabajo cambiado |
| `FileChanged` | Un archivo vigilado ha cambiado |

### Los 4 Tipos de Hook:

#### 1. Command — El más común

```json
{
  "type": "command",
  "command": "prettier --write "$FILE"",
  "if": "Write|Edit",
  "shell": "bash",
  "timeout": 30,
  "statusMessage": "Formateando...",
  "once": false,
  "async": false,
  "asyncRewake": false
}
```

| Campo | Descripción |
|-------|-------------|
| `timeout` | Segundos (por defecto: 600) |
| `once` | Auto-eliminar tras la primera ejecución |
| `async` | Ejecutar en segundo plano sin bloquear |
| `asyncRewake` | Segundo plano + despertar al modelo en exit 2 |

#### 2. Prompt — Evaluación con LLM

```json
{
  "type": "prompt",
  "prompt": "Revisa por problemas de seguridad: $ARGUMENTS",
  "if": "Write|Edit",
  "timeout": 30,
  "model": "claude-sonnet-4-6",
  "statusMessage": "Revisando..."
}
```

| Campo | Descripción |
|-------|-------------|
| `$ARGUMENTS` | Reemplazado con el JSON de entrada completo |
| `model` | Por defecto modelo pequeño y rápido |
| `timeout` | Por defecto: 30 segundos |

#### 3. Agent — Verificación multi-turno

```json
{
  "type": "agent",
  "prompt": "Verifica que los tests siguen pasando: $ARGUMENTS",
  "timeout": 60,
  "model": "claude-sonnet-4-6"
}
```

- Tiene acceso a herramientas
- Hasta 50 turnos
| Campo | Descripción |
|-------|-------------|
| `model` | Por defecto Haiku |
| `timeout` | Por defecto: 60 segundos |

#### 4. HTTP — Webhook / API externa

```json
{
  "type": "http",
  "url": "https://api.example.com/hooks/claude",
  "headers": {
    "Authorization": "Bearer $API_TOKEN"
  },
  "allowedEnvVars": ["API_TOKEN"],
  "timeout": 30
}
```

- Envía el JSON de entrada como cuerpo por POST
- `allowedEnvVars` — Lista blanca para expansión `$VAR` en headers
- **Protección SSRF:** bloquea localhost/IPs internas

### Formato de Configuración:

#### Estructura de settings.json:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "prettier --check "$FILE"",
            "timeout": 10
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "notificar-fin.sh"
          }
        ]
      }
    ]
  }
}
```

#### Hooks en frontmatter de skill:

```yaml
---
hooks:
  PostToolUse:
    - matcher: "Write|Edit"
      hooks:
        - type: command
          command: "prettier --write $FILE"
---
```

Se registran como hooks de sesión en memoria. Activos solo durante la invocación del skill (o la sesión si `once: false`).

#### Hooks en frontmatter de agente:

Mismo formato YAML. Los hooks `Stop` se convierten automáticamente en hooks `SubagentStop`, con alcance al ID del agente, y se limpian cuando el agente termina.

### Entrada (stdin) y Salida (stdout):

#### Campos base (todos los eventos):

```json
{
  "session_id": "abc123",
  "transcript_path": "/ruta/al/transcript.jsonl",
  "cwd": "/ruta/al/proyecto",
  "hook_event_name": "PreToolUse",
  "permission_mode": "default",
  "agent_id": "agent-xyz",
  "agent_type": "general-purpose"
}
```

#### Adiciones por evento clave:

| Evento | Campos Adicionales |
|--------|-------------------|
| `PreToolUse` / `PostToolUse` | `tool_name`, `tool_input`, `tool_use_id` |
| `PostToolUse` | `tool_response` |
| `PostToolUseFailure` | `error`, `is_interrupt` |
| `SessionStart` | `source`, `agent_type`, `model` |
| `PermissionRequest` | `tool_name`, `tool_input`, `permission_suggestions` |
| `FileChanged` | `file_path`, `event` |
| `CwdChanged` | `old_cwd`, `new_cwd` |

#### Salida: texto plano o JSON

Si stdout empieza con `{`, se parsea como JSON. Si no, se muestra como texto plano en el transcript.

```json
{
  "continue": true,
  "suppressOutput": false,
  "stopReason": "mensaje",
  "decision": "approve|block",
  "reason": "explicación",
  "systemMessage": "mostrado al usuario",
  "hookSpecificOutput": {
    // Específico por evento
  }
}
```

#### hookSpecificOutput por evento:

| Evento | Campos |
|--------|--------|
| `PreToolUse` | `permissionDecision: "allow\|deny\|ask"`, `updatedInput: {}`, `additionalContext: ""` |
| `PostToolUse` | `additionalContext: ""`, `updatedMCPToolOutput: {}` |
| `SessionStart` | `additionalContext: ""`, `initialUserMessage: ""`, `watchPaths: ["/ruta/"]` |
| `PermissionRequest` | `decision: { behavior: "allow\|deny", updatedPermissions: [...] }` |

### Códigos de Salida:

| Código | Significado | Comportamiento |
|--------|-------------|----------------|
| **0** | Éxito | Stdout mostrado en transcript o parseado como JSON |
| **2** | Error bloqueante | Bloquea la operación. Stderr enviado al modelo como feedback |
| **otro** | Error no bloqueante | Mostrado al usuario únicamente, no bloquea la acción |

#### Evento → Comportamiento con exit code 2:

| Evento | Comportamiento |
|--------|----------------|
| `PreToolUse` | Bloquea la llamada a la herramienta. Stderr mostrado al modelo |
| `PostToolUse` | Muestra stderr al modelo inmediatamente como feedback |
| `UserPromptSubmit` | Bloquea el procesamiento, limpia el prompt, muestra stderr al usuario |
| `Stop` | Muestra stderr al modelo y continúa la conversación |
| `SessionStart` | Los errores bloqueantes se ignoran — la sesión comienza igualmente |

### Matching y Filtro:

#### if Campo `matcher` (3 modos):

| Modo | Ejemplo | Descripción |
|------|---------|-------------|
| Exacto | `"Write"` | Coincidencia exacta |
| Separado por barras | `"Write\|Edit"` | Alternativa OR |
| Regex | `"^Write.*"` o `".*"` | Expresión regular |

**Sin matcher** = se activa para TODAS las instancias de ese evento.

Comparado contra `tool_name`, `source`, `agent_type`, etc. según el evento.

#### Condición `if` — Filtro secundario:

Usa la sintaxis de reglas de permisos. Se evalúa antes de lanzar el proceso del hook. Evita creación innecesaria de procesos.

```json
// Solo comandos git
"if": "Bash(git *)"

// Solo npm publish
"if": "Bash(npm publish:*)"

// Solo escrituras TypeScript
"if": "Write(*.ts)"

// Solo ediciones en api/
"if": "Edit(src/api/*)"
```

### Integración con Permisos:

#### Precedencia de permisos en PreToolUse:

```
Hook dice "allow" + regla deny existe → DENY (la regla gana)
                      + regla ask existe → Forzar diálogo de permiso
                      + sin reglas → ALLOW ✓

Hook dice "deny" → DENY inmediato

Hook dice "ask" → Forzar diálogo de permiso
```

**Múltiples hooks:** deny > ask > allow

**Un hook allow NO anula reglas deny/ask de settings.json. Las reglas siempre ganan.**

#### PermissionRequest — Auto-aprobación en CI:

Se activa antes de que aparezca el diálogo de permiso. Los hooks pueden auto-aprobar o auto-denegar sin interacción humana.

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PermissionRequest",
    "decision": {
      "behavior": "allow",
      "updatedPermissions": [
        {
          "tool": "Bash(npm test:*)",
          "behavior": "allow"
        }
      ]
    }
  }
}
```

### Hooks Asíncronos:

#### Async por configuración:

```json
{
  "type": "command",
  "command": "tarea-lenta.sh",
  "async": true
}
```

El hook se ejecuta en segundo plano. Claude continúa sin esperar.

#### Declaración async en tiempo de ejecución:

El hook se declara async en tiempo de ejecución mediante su primera línea en stdout:

```json
{"async": true, "asyncTimeout": 30}
```

#### asyncRewake:

```json
{
  "type": "command",
  "command": "verificar-ci.sh",
  "async": true,
  "asyncRewake": true
}
```

Cuando este hook async termina con código 2, **despierta al modelo** via `enqueuePendingNotification()`.

Permite patrones de monitoreo en segundo plano.

### Variables de Entorno y Timeouts:

#### Disponibles para hooks de comando:

| Variable | Descripción |
|----------|-------------|
| `CLAUDE_PROJECT_DIR` | Directorio raíz del proyecto (estable, no ruta de worktree) |
| `CLAUDE_PLUGIN_ROOT` | Directorio raíz del plugin/skill |
| `CLAUDE_PLUGIN_DATA` | Directorio de datos del plugin |
| `CLAUDE_PLUGIN_OPTION_*` | Valores de opciones del plugin (en MAYÚSCULAS) |
| `CLAUDE_ENV_FILE` | Ruta a archivo .sh para variables de entorno de BashTool. Solo en SessionStart, Setup, CwdChanged, FileChanged |
| `CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS` | Anular timeout de SessionEnd (por defecto: 1500ms) |

#### Timeouts por defecto:

| Tipo | Timeout |
|------|---------|
| General (command / http) | 10 min |
| Hooks de SessionEnd | 1,5 seg |
| Hooks de prompt | 30 seg |
| Hooks de agente | 60 seg |
| Hooks async (asyncTimeout) | 15 seg |
| Hooks de función | 5 seg |

**El campo `timeout` en la configuración del hook está en segundos.**

### Políticas de Seguridad:

| Política | Descripción |
|----------|-------------|
| `allowManagedHooksOnly` | Solo se ejecutan hooks de política |
| `disableAllHooks` | En policySettings: deshabilita todos; en otras fuentes: solo los no gestionados |

### Elicitación Interactiva de Prompts:

Los hooks de comando pueden solicitar entrada del usuario mediante un diálogo especial si el usuario no ha proporcionado ya alguna entrada.

### Comparativa con Hermes:

| Feature | Claude | Hermes |
|---------|--------|--------|
| Hooks system | ✅ (27 eventos) | ❌ |
| PreToolUse | ✅ | ❌ |
| PostToolUse | ✅ | ❌ |
| SessionStart/End | ✅ | ❌ |
| PermissionRequest | ✅ | ❌ |
| 4 tipos de hook | ✅ | ❌ |
| Hooks asíncronos | ✅ | ❌ |
| asyncRewake | ✅ | ❌ |

### Mejoras para Hermes:

1. **Sistema de hooks completo** - 27 eventos
2. **PreToolUse** - Validación antes de ejecutar herramienta
3. **PostToolUse** - Inyectar contexto después de éxito
4. **SessionStart/End** - Hooks de ciclo de vida
5. **PermissionRequest** - Auto-aprobación de permisos
6. **Hooks asíncronos** - Sin bloquear
7. **asyncRewake** - Despertar modelo desde background

---

## 19: Plugins

### ¿Qué son Plugins?

Plugins extienden Claude Code con paquetes modulares que agrupan comandos, skills, agentes, estilos de salida, hooks, servidores MCP, servidores LSP, canales y configuraciones.

**Se instalan desde un marketplace, se cargan via CLI o vienen integrados como built-ins.**

### Resumen:

```
┌─────────────────────────────────────────────────────┐
│            PLUGINS SYSTEM OVERVIEW                   │
├─────────────────────────────────────────────────────┤
│                                                     │
│  9 tipos de capacidades                            │
│  6 formatos de fuente en marketplace                │
│  3 fuentes de plugins                               │
│  11 subcomandos /plugin                             │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### Un Paquete, Muchas Capacidades:

> Un único plugin puede aportar cualquier combinación de slash commands, skills, agentes, estilos de salida, hooks, servidores MCP, servidores LSP, canales de mensajería y anulaciones de configuración.
>
> **El único archivo obligatorio es `.claude-plugin/plugin.json`. Todo lo demás es opcional y se auto-detecta por convención de directorios.**

### Fuentes de Plugins y Almacenamiento:

| Fuente | Formato | Descripción |
|--------|---------|-------------|
| Marketplace | `plugin@marketplace` | Instalado desde un repositorio de marketplace |
| Sesión (basado en ruta) | Cargado via flag CLI | `--plugin-dir` |
| Built-in | `plugin@builtin` | Integrado en Claude Code (actualmente ninguno registrado) |

### Ubicaciones de Almacenamiento:

| # | Descripción | Ruta |
|---|-------------|------|
| 1 | Archivos de plugin en caché | `~/.claude/plugins/cache/{marketplace}/{plugin}/{version}/` |
| 2 | Lista de plugins habilitados | `~/.claude/settings.json` → `enabledPlugins: [...]` |
| 3 | Opciones por plugin | `~/.claude/settings.json` → `pluginConfigs: {...}` |

### Estructura de Directorios del Plugin:

```
my-plugin/
├── .claude-plugin/
│   ├── plugin.json          # Manifiesto (OBLIGATORIO)
│   └── marketplace.json     # Para editores
├── commands/                # Slash commands (auto-detectado)
│   ├── build.md
│   └── deploy.md
├── agents/                  # Agentes personalizados (auto-detectado)
│   └── test-runner.md
├── skills/                  # Skills (auto-detectado)
│   └── my-skill/
│       └── SKILL.md
├── output-styles/           # Estilos de salida (auto-detectado)
│   └── conciso.md
├── hooks/
│   └── hooks.json           # Configuraciones de hooks
└── .mcp.json                # Servidores MCP (opcional)
```

**El manifiesto en `.claude-plugin/plugin.json` es el único archivo obligatorio. Claude Code auto-detecta capacidades desde los directorios estándar sin necesidad de declaración en el manifiesto.**

### Directorios Auto-Detectados:

| Directorio | Descripción |
|------------|-------------|
| `commands/` | Cualquier `.md` → slash commands |
| `agents/` | Cualquier `.md` → tipos de agente personalizados |
| `skills/` | Dirs con `SKILL.md` → skills |
| `output-styles/` | Cualquier `.md` → estilos de salida |
| `hooks/hooks.json` | Configuraciones de hooks |
| `.mcp.json` | Configuraciones de servidores MCP |

### Manifiesto del Plugin (plugin.json):

#### Schema Completo:

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "Qué hace este plugin",
  "author": {
    "name": "Nombre del Autor",
    "email": "email@ejemplo.com",
    "url": "https://ejemplo.com"
  },
  "homepage": "https://ejemplo.com/plugin",
  "repository": "https://github.com/org/plugin",
  "license": "MIT",
  "keywords": ["testing", "despliegue"],
  "dependencies": [
    "otro-plugin",
    "dep-plugin@otro-marketplace"
  ],
  "commands": { ... },
  "agents": [ ... ],
  "skills": [ ... ],
  "outputStyles": [ ... ],
  "hooks": { ... },
  "mcpServers": { ... },
  "lspServers": { ... },
  "channels": [ ... ],
  "userConfig": { ... },
  "settings": { ... }
}
```

#### Campos de Metadatos:

| Campo | Req. | Descripción |
|-------|------|-------------|
| `name` | Sí | kebab-case, sin espacios |
| `version` | No | Semver (ej. "1.2.3") |
| `description` | No | Descripción corta |
| `author` | No | name obligatorio si es objeto |
| `license` | No | Identificador SPDX |
| `keywords` | No | Palabras clave de búsqueda |
| `dependencies` | No | "nombre" o "nombre@marketplace" |

### Capacidades del Plugin (9 tipos):

#### 1. Comandos (Slash commands)

Como `/build`, `/deploy`.

```json
"commands": {
  "build": {
    "source": "./commands/build.md",
    "description": "Construir el proyecto",
    "argumentHint": "[objetivo]",
    "model": "claude-sonnet-4-6",
    "allowedTools": ["Bash", "Read"]
  },
  "about": {
    "content": "# Acerca de
Contenido inline.",
    "description": "Mostrar info del plugin"
  }
}
```

También acepta: string de ruta única o array de rutas.

#### 2. Agentes (Tipos de agentes personalizados)

```
"agents": [
  "./agents/test-runner.md",
  "./agents/reviewer.md"
]
```

Los archivos `.md` de agente usan el mismo formato de frontmatter que los agentes definidos por el usuario (tools, model, disallowedTools).

#### 3. Skills

Directorios de skill que contienen `SKILL.md`.

```json
"skills": [
  "./skills/my-skill",
  "./skills/another-skill"
]
```

**Auto-detectado:** cualquier directorio en `skills/` que contenga `SKILL.md`.

#### 4. Estilos de Salida

Formato de respuesta personalizado.

```yaml
---
name: Conciso
description: Respuestas cortas y directas
keepCodingInstructions: true
forceForPlugin: false
---

Responde en 1-2 frases. Sin preámbulo.
```

`forceForPlugin: true` anula la configuración del usuario cuando el plugin está activo.

#### 5. Hooks

Compatible con los 27 eventos de hook.

Tres formatos de declaración:

```json
// Objeto inline
"hooks": {
  "PostToolUse": [...]
}

// Referencia a archivo
"hooks": "./hooks/extra.json"

// Array mezclando ambos
"hooks": [
  "./hooks/formatting.json",
  {
    "Stop": [...]
  }
]
```

#### 6. Servidores MCP

Integraciones de herramientas externas.

Variables especiales disponibles:

```json
"mcpServers": {
  "my-server": {
    "type": "stdio",
    "command": "node",
    "args": ["`${plugin_root}`/server.js"],
    "env": {
      "API_KEY": "`${user_config.API_KEY}`"
    }
  }
}
```

También acepta: `./archivo.json`, `./server.mcpb` o URL remota.

#### 7. Servidores LSP

Language server protocol para inteligencia de código.

```
command — comando de inicio (obligatorio)
extensionToLanguage — ext → ID de lenguaje (obligatorio)
transport — stdio / socket
restartOnCrash / maxRestarts
startupTimeout / shutdownTimeout (ms)
```

#### 8. Canales

Canales de mensajería para el modo asistente KAIROS.

```json
"channels": [{
  "server": "my-chat-server",
  "displayName": "Chat del Equipo",
  "userConfig": {
    "CHANNEL_ID": {
      "type": "string",
      "title": "ID del Canal"
    }
  }
}]
```

`server` debe coincidir con una clave en `mcpServers`. El servidor MCP debe declarar la capacidad `claude/channel`.

#### 9. Configuración (Settings)

Anulaciones de configuración cuando el plugin está habilitado.

```json
"settings": {
  "agent": {
    "my-agent": {
      "tools": ["Read", "Grep"],
      "model": "haiku"
    }
  }
}
```

Actualmente solo se soporta la clave `"agent"`. Se fusiona en la cascada de settings cuando está habilitado.

### Configuración de Usuario (userConfig)

Los plugins pueden definir opciones que se solicitan al habilitarlos.

Los valores se inyectan como `${user_config.CLAVE}` en configs MCP/LSP, hooks y contenido de skills — y como variables de entorno `CLAUDE_PLUGIN_OPTION_CLAVE` en comandos de hook.

#### Ejemplo de Schema:

```json
"userConfig": {
  "API_KEY": {
    "type": "string",
    "title": "Clave API",
    "description": "Tu clave API",
    "required": true,
    "sensitive": true  // guardado en Keychain
  },
  "MAX_RESULTS": {
    "type": "number",
    "title": "Máx. Resultados",
    "default": 10,
    "min": 1,
    "max": 100
  },
  "VERBOSE": {
    "type": "boolean",
    "default": false
  },
  "PROJECT_DIR": {
    "type": "directory"
  },
  "CONFIG_FILE": {
    "type": "file"
  }
}
```

#### Tipos de Opción de Configuración:

| Tipo | Entrada | Campos extra |
|------|---------|---------------|
| `string` | Texto | `multiple` (array) |
| `number` | Numérico | `min`, `max` |
| `boolean` | Toggle | — |
| `directory` | Selector de ruta | — |
| `file` | Selector de archivo | — |

#### Almacenamiento:

| Tipo | Ubicación |
|------|-----------|
| No sensible | `settings.json` → `pluginConfigs[pluginId].options` |
| Sensible | macOS Keychain o `.credentials.json` |

### Sistema de Marketplace:

#### Formatos de Fuente de Plugin:

| Tipo | Formato |
|------|---------|
| Ruta relativa | `"./plugins/my-plugin"` |
| NPM | `{ "source": "npm", "package": "@org/plugin" }` |
| Pip | `{ "source": "pip", "package": "my-plugin" }` |
| Git URL | `{ "source": "url", "url": "..." }` |
| GitHub | `{ "source": "github", "repo": "owner/repo" }` |
| Subdirectorio Git | `{ "source": "git-subdir", "url": "...", "path": "plugins/my" }` |

#### Anti-suplantación:

Los nombres de marketplace se validan contra registros conocidos. Un marketplace no puede suplantar los plugins de otro.

Las dependencias cruzadas requieren declarar explícitamente `allowCrossMarketplaceDependenciesOn`.

#### extraKnownMarketplaces en settings.json:

```json
{
  "extraKnownMarketplaces": [
    {
      "type": "github",
      "repo": "org/plugins",
      "ref": "main"
    },
    {
      "type": "url",
      "url": "https://plugins.example.com/marketplace.json"
    },
    {
      "type": "npm",
      "package": "@org/marketplace"
    },
    {
      "type": "directory",
      "path": "/marketplace/local"
    },
    {
      "type": "settings",
      "name": "marketplace-inline",
      "plugins": [
        {
          "name": "my-plugin",
          "source": "./ruta"
        }
      ]
    }
  ]
}
```

### Flujo de Instalación y Carga:

#### Instalación (10 pasos):

1. Usuario ejecuta `/plugin install` o habilita desde el menú
2. Resolver fuente del marketplace (`extraKnownMarketplaces` → por defecto)
3. Encontrar plugin en marketplace.json, resolver tipo de fuente
4. Descargar: npm pack, GitHub sparse checkout, git clone o pip install
5. Caché en `~/.claude/plugins/cache/{marketplace}/{plugin}/{version}/`
6. Validar manifiesto + auto-detectar commands/, agents/, skills/...
7. Verificar dependencias — detectar y reportar deps circulares
8. Solicitar valores de userConfig si están definidos
9. Añadir a `enabledPlugins` en settings.json
10. Cargar capacidades del plugin en la sesión

#### Carga al inicio (5 pasos):

1. `assemblePluginLoadResult()` — carga en paralelo desde marketplace, sesión (`--plugin-dir`) y fuentes built-in
2. `mergePluginSources()` — plugins de sesión anulan marketplace por nombre; la política gana sobre todo
3. `verifyAndDemote()` — dependencias insatisfechas degradan el plugin a deshabilitado
4. `createPluginFromPath()` por plugin — lee manifiesto, auto-detecta dirs, carga hooks y .mcp.json
5. Registrar capacidades: comandos, skills, agentes, estilos, hooks, servidores MCP, servidores LSP

### Caché y Auto-actualización:

- Se verifica la versión en cada inicio
- La caché soporta modo ZIP
- Si `forceRemoveDeletedPlugins: true` en el marketplace, los plugins eliminados se deshabilitan automáticamente

### Comando /plugin:

Alias: `/plugins`, `/marketplace`

| Comando | Descripción |
|---------|-------------|
| `/plugin` | Abrir menú interactivo de gestión de plugins |
| `/plugin install [nombre@marketplace]` | Instalar un plugin desde el marketplace |
| `/plugin manage` | Gestionar plugins instalados (habilitar/deshabilitar/configurar) |
| `/plugin uninstall <nombre>` | Eliminar un plugin |
| `/plugin enable <nombre>` | Habilitar un plugin deshabilitado |
| `/plugin disable <nombre>` | Deshabilitar un plugin (no eliminar) |
| `/plugin list` | Listar plugins instalados y habilitados |
| `/plugin update` | Actualizar plugins a versiones más recientes |
| `/plugin config <nombre>` | Configurar opciones de un plugin |
| `/plugin search <query>` | Buscar plugins en el marketplace |
| `/plugin info <nombre>` | Mostrar información detallada de un plugin |

### Comparativa con Hermes:

| Feature | Claude | Hermes |
|---------|--------|--------|
| Sistema de plugins | ✅ | ❌ |
| Marketplace | ✅ | ❌ |
| 9 capacidades | ✅ | ❌ |
| Auto-detección | ✅ | ❌ |
| userConfig | ✅ | ❌ |
| Dependencias | ✅ | ❌ |

### Mejoras para Hermes:

1. **Sistema de plugins** - Extensiones modulares
2. **Marketplace** - Compartir/descargar plugins
3. **9 capacidades** - commands, skills, agents, hooks, MCP, LSP, etc.
4. **userConfig** - Opciones configurables por plugin
5. **Auto-detección** - Carga automática por convención

---

## Matriz de Mejoras

### Resumen Comparativo:

| Área | Estado Hermes | Mejora Principal | Prioridad | Esfuerzo | Impacto |
|------|---------------|------------------|-----------|----------|---------|
| **Hooks System** | ❌ No existe | 27 eventos, 4 tipos | ALTA | MEDIO | ALTO |
| **Modo Coordinador** | ⚠️ Parcial | Separación coord/worker | ALTA | MEDIO | ALTO |
| **Plugins System** | ❌ No existe | 9 capacidades, marketplace | MEDIA-ALTA | ALTO | ALTO |
| **Modo KAIROS** | ⚠️ Parcial (cronjob) | Señales tick, SleepTool | MEDIA | MEDIO | MEDIO |
| **Comandos Barra** | ⚠️ Parcial | /btw, /diff, /rewind, /effort | MEDIA | BAJO | MEDIO |
| **Skills Auto-Invoke** | ⚠️ Parcial | Detección contextual | ALTA | BAJO | ALTO |
| **Variables en Skills** | ❌ No existe | $ARGUMENTS, !`cmd` | MEDIA | BAJO | MEDIO |
| **Session_search Auto** | ⚠️ Parcial | Invocación proactiva | ALTA | BAJO | ALTO |
| **Memoria Categorizada** | ⚠️ Parcial | user/feedback/project/reference | MEDIA | BAJO | MEDIO |
| **Agentes Especializados** | ⚠️ Parcial | Explore, Plan, Verification | MEDIA | MEDIO | MEDIO |
| **Frontmatter Skills** | ⚠️ Parcial | allowed-tools, model, effort, paths | MEDIA | BAJO | MEDIO |
| **Discovery Skills** | ❌ No existe | Timeo real, jerarquías | MEDIA-BAJA | MEDIO | MEDIO |

### Priorización Matriz:

```
                    ESFUERZO
                   BAJO   MEDIO   ALTO
               ┌───────────────────────────
         ALTO  │  🔴     🟡        🟡      
       IMPACTO │          (Skills     (Plugins)
         MEDIO │  🟡     🟡        🟢       
               │  (Auto-    (Hooks)   (KAIROS)
         BAJO  │  search)  
               │           
               └───────────────────────────
                    🔴 = Inmediato (bajo esfuerzo, alto impacto)
                    🟡 = Corto plazo
                    🟢 = Medio/Largo plazo
```

---

## Recomendaciones

### 🚀 Implementar INMEDIATAMENTE (Bajo Esfuerzo, Alto Impacto):

#### 1. Session_search Proactivo
```
Estado actual:  Existe pero requiere activación manual
Mejora:         Activar automáticamente cuando detectar patrones temporales
Esfuerzo:       BAJO (modificar lógica de detección)
Impacto:        ALTO (mejora experiencia usuario significativamente)
```

**Implementación:**
- Detectar palabras clave: "antes", "previamente", "última vez", "recordamos"
- Activar session_search automáticamente sin preguntar
- Mostrar resultado de búsqueda en contexto

#### 2. Variables Dinámicas en Skills
```
Estado actual:  No existe
Mejora:         Agregar $ARGUMENTS, $1, $2, !`comando`
Esfuerzo:       BAJO (parser simple)
Impacto:        ALTO (skills más flexibles y útiles)
```

**Implementación:**
- Parser para `$ARGUMENTS` → argumentos de invocación
- Parser para `!`comando`` → ejecutar shell, inyectar salida
- Documentar en sistema de skills

#### 3. Comando /btw
```
Estado actual:  No existe
Mejora:         Agregar comando para preguntas laterales
Esfuerzo:       BAJO (nuevo comando simple)
Impacto:        ALTO (mejora UX para preguntas rápidas)
```

**Implementación:**
- Nuevo comando `/btw <pregunta>`
- Contexto separado de conversación principal
- Respuesta breve, sin afectar estado principal

#### 4. Comando /diff
```
Estado actual:  No existe
Mejora:         Vista de cambios por turno
Esfuerzo:       BAJO-MEDIO
Impacto:        ALTO (debugging mejorado)
```

### 📅 Corto Plazo (Medio Esfuerzo):

#### 5. Sistema de Hooks Básico
```
Eventos iniciales:
├── PreToolUse (validación antes de ejecución)
├── PostToolUse (inyectar contexto después)
├── SessionStart (inicialización)
└── SessionEnd (limpieza, logging)
```

#### 6. Agentes Especializados
```
Agentes prioritarios:
├── Explore (búsqueda con modelo barato)
├── Verification (quality gate automático)
└── Plan (diseño de arquitectura)
```

#### 7. Memoria Categorizada
```
Nuevas categorías:
├── user (rol, preferencias)
├── feedback (correcciones validadas)
├── project (trabajo en curso, plazos)
└── reference (recursos externos)
```

### 🗓️ Medio Plazo (Mayor Esfuerzo):

#### 8. Modo Coordinador
```
Separación estricta:
├── Coordinador (solo razonamiento, sin acceso a archivos)
└── Workers (ejecución, con herramientas completas)
```

#### 9. Sistema de Plugins
```
Fase 1:
├── Sistema básico de plugins
├── Auto-detección por convención
└── 3-4 capacidades iniciales

Fase 2:
├── Marketplace
├── userConfig
└── Dependencias
```

### 🎯 Largo Plazo (Arquitectural):

#### 10. Modo KAIROS Completo
```
Autonomía verdadera:
├── Señales tick
├── SleepTool
└── Comportamiento por foco
```

#### 11. Discovery Dinámico de Skills
```
Timeo real:
├── Detección al tocar archivos
├── Jerarquías anidadas
└── Paths-based activation
```

---

## Conclusiones

### Lo que Hermes Ya Hace Mejor:

✅ **session_search** - Más robusto que Claude  
✅ **Browser tools** - Superiores  
✅ **Image generation** - Integrado nativamente  
✅ **Text-to-speech** - Integrado nativamente  
✅ **Skill system** - Comparable a Claude  
✅ **Memory system** - Funcional (mejorable)  

### Mayores Oportunidades de Mejora:

1. **Sistema de Hooks** - Potente orquestación basada en eventos
2. **Modo Coordinador** - Separación razonamiento/ejecución
3. **Sistema de Plugins** - Extensibilidad modular
4. **Autonomía Proactiva** - Modo KAIROS con señales tick
5. **Agentes Especializados** - Optimización por tarea

### Roadmap Recomendado:

```
Fase 1 (Inmediato - 1-2 semanas):
├── Session_search proactivo
├── Variables dinámicas en skills
├── Comandos /btw, /diff, /effort
└── Session_search automático

Fase 2 (Corto plazo - 2-4 semanas):
├── Sistema de hooks básico
├── Agentes Explore, Verification
├── Memoria categorizada
└── Frontmatter avanzado para skills

Fase 3 (Medio plazo - 1-2 meses):
├── Modo Coordinador
├── Sistema de plugins básico
├── Discovery dinámico de skills
└── Auto-invocación mejorada

Fase 4 (Largo plazo - 2-3 meses):
├── Modo KAIROS
├── Marketplace de plugins
├── Team/Swarm peer-to-peer
└── Sistema completo de hooks
```

---

## Apéndice: Glosario de Términos

| Término | Descripción |
|---------|-------------|
| **Skill** | Archivo markdown con prompt especializado |
| **Hook** | Callback ejecutado en respuesta a eventos |
| **Plugin** | Paquete modular con múltiples capacidades |
| **KAIROS** | Modo autónomo experimental |
| **Tick** | Señal que mantiene agente activo |
| **SleepTool** | Tool para cuando no hay trabajo |
| **Coordinator** | Agente de orquestación sin acceso a archivos |
| **Worker** | Agente de ejecución con herramientas completas |
| **Team/Swarm** | Sistema peer-to-peer multi-agente |
| **Buzón** | Archivo JSON para mensajería entre agentes |

---

## Referencias

- **Sitio principal:** https://claude-code-explain.helmcode.com/es/
- **Repositorio:** https://github.com/barckcode/claude-code-explain
- **Código fuente Claude Code:** ~512.000 líneas TypeScript analizadas

---

*Informe generado por Hermes Agent el 01 de Abril, 2026*
