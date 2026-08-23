# SISTEMA DE GESTIÓN DE PEDIDOS DE ALMUERZO i2t — MAPA DE NAVEGACIÓN (SITEMAP)

> **Proyecto Integrador — Segunda Etapa (Diseño de Interfaz)**
> Arquitectura de Información con trazabilidad 100% a Casos de Uso [CU01]–[CU15] + RN-03

---

## 1. DIAGRAMA MERMAID.JS (graph TD)

> Copiar este bloque en https://mermaid.live o en cualquier visor Mermaid (VS Code, Notion, Obsidian, GitHub, etc.)

```mermaid
graph TD
    %% ==================== ESTILOS ====================
    classDef public fill:#e5e7eb,stroke:#6b7280,stroke-width:2px,color:#1f2937
    classDef gateway fill:#0f172a,stroke:#334155,stroke-width:2px,color:#ffffff
    classDef empleado fill:#1d4ed8,stroke:#1e3a8a,stroke-width:2px,color:#ffffff
    classDef coordinador fill:#ea580c,stroke:#9a3412,stroke-width:2px,color:#ffffff
    classDef admin fill:#7c3aed,stroke:#5b21b6,stroke-width:2px,color:#ffffff
    classDef modal fill:#ffffff,stroke:#64748b,stroke-width:2px,stroke-dasharray:5 5,color:#1f2937
    classDef modalCritico fill:#dc2626,stroke:#991b1b,stroke-width:3px,color:#ffffff

    %% ==================== ACCESO PÚBLICO ====================
    START(["🏢 SISTEMA i2t<br/>Pantalla Inicial / Landing"]):::public

    subgraph PUBLICO ["🌐 ZONA PÚBLICA — Sin Autenticación (Gris Claro)"]
        direction TB
        PUB_LOGIN["🔐 Login<br/>[CU02]"]:::public
        FORM_LOGIN["Formulario Login<br/>Email @i2t.com.ar + Contraseña<br/>[CU02]"]:::public
        VAL_LOGIN{"Validación<br/>Credenciales"}:::public
        MODAL_LOGIN_ERROR["Modal: Credenciales inválidas<br/>Reintentar"]:::modal
        LINK_RECUPERO["Link: ¿Olvidaste tu contraseña?"]:::public
        MODAL_RECUPERO["Modal: Recuperar Contraseña<br/>Envío enlace simulado"]:::modal

        PUB_REGISTRO["📝 Registro<br/>[CU01]"]:::public
        FORM_REGISTRO["Formulario Registro<br/>Nombre + Email + Pass + Confirmación<br/>[CU01]"]:::public
        MODAL_REG_OK["Modal: Registro Exitoso<br/>Cuenta creada [CU01]"]:::modal
        MODAL_REG_ERROR["Modal: Error Validación<br/>Dominio / Campos"]:::modalCritico
    end

    %% ==================== GATEWAY ====================
    GATEWAY{"🔀 Router Autenticado<br/>Redirección por ROL<br/>(Post-Login)"}:::gateway
    NAV_GLOBAL["🧭 Navegación Global<br/>Header + Sidebar + Logout<br/>(Persistente)"]:::gateway

    %% ==================== EMPLEADO ====================
    subgraph EMPLEADO ["👤 PANEL EMPLEADO — Azul Corporativo #1d4ed8"]
        direction TB
        EMP_DASH["Dashboard Empleado<br/>KPIs: Asistencia / Pedido / Plato del día"]:::empleado

        EMP_PERFIL["Mi Perfil<br/>[CU03]"]:::empleado
        FORM_PERFIL["Formulario Edición Perfil<br/>Datos personales + Preferencias<br/>[CU03]"]:::empleado
        MODAL_PERFIL_OK["Modal: Confirmar Cambios Perfil<br/>[CU03]"]:::modal

        EMP_ASISTENCIA["Configurar Asistencia<br/>[CU04]"]:::empleado
        CAL_ASISTENCIA["Calendario / Grilla Semanal<br/>Lun-Vie (Selección días presenciales)<br/>[CU04]"]:::empleado
        TABLA_ASISTENCIA["Tabla Resumen Asistencia<br/>Estado: Presencial / Remoto"]:::empleado

        EMP_MENU["Consultar Menú Semanal<br/>[CU05]"]:::empleado
        VISTA_MENU["Vista Grilla Menú A / B<br/>por día habilitado<br/>[CU05]"]:::empleado
        DETALLE_PLATO["Pantalla Detalle Plato<br/>Ingredientes + Foto<br/>[CU05]"]:::empleado

        EMP_PEDIDO["Realizar Pedido Semanal<br/>[CU06]"]:::empleado
        FORM_PEDIDO["Formulario Selección<br/>Menú A/B por día presencial<br/>[CU06]"]:::empleado
        TABLA_PEDIDO_ACTUAL["Tabla Pedido Actual<br/>Resumen + Estado: Pendiente"]:::empleado

        GESTION_PEDIDO{"Gestión Pedido Activo"}:::empleado
        MODAL_MODIFICAR["Modal: Modificar Pedido<br/>Edición selección<br/>[CU07]"]:::modal
        MODAL_CONF_MOD["Modal: Confirmar Modificación<br/>[CU07]"]:::modal
        MODAL_CANCELAR["Modal CRÍTICO: Cancelar Pedido<br/>⚠️ Advertencia: Acción irreversible<br/>[CU08]"]:::modalCritico
        MODAL_CONF_CANCEL["Modal: Confirmación Cancelación<br/>[CU08]"]:::modalCritico
        MODAL_CONFIRMAR["Modal: Confirmar Pedido<br/>Cierre Jueves 12:00hs<br/>[CU09]"]:::modal

        EMP_HISTORIAL["Historial de Pedidos<br/>[Desafío]"]:::empleado
        TABLA_HISTORIAL["Tabla Listado Histórico<br/>+ Filtros (Semana / Estado) / Búsqueda<br/>[Desafío]"]:::empleado
        DETALLE_HISTORIAL["Pantalla Detalle<br/>Pedido Histórico<br/>[Desafío]"]:::empleado
        BTN_REPETIR["Acción: Repetir Pedido<br/>[Desafío]"]:::empleado
    end

    %% ==================== COORDINADOR ====================
    subgraph COORDINADOR ["🟠 PANEL COORDINADOR DE ALMUERZOS — Naranja #ea580c"]
        direction TB
        COORD_DASH["Dashboard Coordinador<br/>KPIs: Menú publicado / Pedidos del día"]:::coordinador

        COORD_MENU["Cargar / Gestionar<br/>Menú Semanal<br/>[CU13]"]:::coordinador
        TABLA_MENU["Tabla Menú Semanal<br/>Lun-Vie: Menú A / Menú B / Estado<br/>[CU13]"]:::coordinador
        MODAL_PLATO["Modal: Alta / Edición Plato<br/>Nombre + Descripción + Tipo (A/B)<br/>[CU13]"]:::modal
        MODAL_CONF_PLATO["Modal: Confirmar Guardado Plato<br/>[CU13]"]:::modal
        MODAL_DEL_PLATO["Modal: Eliminar Plato<br/>Confirmación<br/>[CU13]"]:::modal

        COORD_FERIADOS["Configurar Feriados<br/>en Calendario<br/>[CU14]"]:::coordinador
        VISTA_CAL_FERIADOS["Vista Calendario Anual<br/>Agosto 2026<br/>[CU14]"]:::coordinador
        FORM_FERIADO["Formulario Alta Feriado<br/>Fecha + Motivo<br/>[CU14]"]:::coordinador
        MODAL_FERIADO_OK["Modal: Confirmar Feriado<br/>Bloquea pedidos del día<br/>[CU14]"]:::modal

        COORD_PEDIDOS["Consultar Lista<br/>Pedidos Diarios<br/>[CU15]"]:::coordinador
        TABLA_PEDIDOS_DIA["Tabla Pedidos del Día<br/>Agrupado: Total A / Total B<br/>[CU15]"]:::coordinador
        DETALLE_PEDIDO_DIA["Tabla Detalle por Empleado<br/>Nombre + Sector + Menú + Estado<br/>[CU15]"]:::coordinador
        FILTROS_PEDIDOS["Filtros: Fecha / Plato / Sector<br/>[CU15]"]:::coordinador
        BTN_EXPORT["Acción: Exportar Lista<br/>para Aromas Light (Excel/PDF)<br/>[CU15]"]:::coordinador
    end

    %% ==================== ADMINISTRADOR ====================
    subgraph ADMIN ["🟣 PANEL ADMINISTRADOR — Violeta #7c3aed"]
        direction TB
        ADMIN_DASH["Dashboard Administrador<br/>KPIs: Usuarios totales / Activos / Admins"]:::admin

        ADMIN_USUARIOS["Gestión Usuarios y Roles<br/>[CU12]"]:::admin
        TABLA_USUARIOS["Tabla Listado Usuarios<br/>Nombre + Email + Rol + Estado<br/>+ Búsqueda / Filtros<br/>[CU12]"]:::admin
        
        MODAL_ROL["Modal: Modificación de Rol<br/>Selector: Empleado / Coordinador / Admin<br/>[CU12]"]:::modal
        MODAL_CONF_ROL["Modal: Confirmar Cambio Rol<br/>[CU12]"]:::modal

        MODAL_BAJA["Modal CRÍTICO: Baja Usuario<br/>⚠️ Confirmar eliminación<br/>[CU12]"]:::modalCritico
        VAL_RN03{"Validación RN-03<br/>¿Es el último Admin?"}:::modalCritico
        MODAL_RN03_BLOQUEO["Modal CRÍTICO: BLOQUEADO<br/>🚫 No se puede eliminar<br/>al último Administrador<br/>[RN-03]"]:::modalCritico
        MODAL_CONF_BAJA["Modal: Confirmar Baja Usuario<br/>[CU12]"]:::modalCritico
    end

    %% ==================== FLUJOS ====================
    START --> PUB_LOGIN
    START --> PUB_REGISTRO

    PUB_LOGIN --> FORM_LOGIN --> VAL_LOGIN
    VAL_LOGIN -- "❌ Error" --> MODAL_LOGIN_ERROR --> FORM_LOGIN
    VAL_LOGIN -- "✅ OK" --> GATEWAY
    FORM_LOGIN -.-> LINK_RECUPERO --> MODAL_RECUPERO

    PUB_REGISTRO --> FORM_REGISTRO
    FORM_REGISTRO -- "✅ Válido" --> MODAL_REG_OK --> PUB_LOGIN
    FORM_REGISTRO -- "❌ Inválido" --> MODAL_REG_ERROR --> FORM_REGISTRO

    GATEWAY --> EMP_DASH
    GATEWAY --> COORD_DASH
    GATEWAY --> ADMIN_DASH
    GATEWAY -.-> NAV_GLOBAL

    %% Empleado flujos
    EMP_DASH --> EMP_PERFIL --> FORM_PERFIL --> MODAL_PERFIL_OK
    EMP_DASH --> EMP_ASISTENCIA --> CAL_ASISTENCIA --> TABLA_ASISTENCIA
    EMP_DASH --> EMP_MENU --> VISTA_MENU --> DETALLE_PLATO
    EMP_DASH --> EMP_PEDIDO --> FORM_PEDIDO --> TABLA_PEDIDO_ACTUAL --> GESTION_PEDIDO
    CAL_ASISTENCIA -.->|"Día NO presencial<br/>deshabilita"| FORM_PEDIDO
    VISTA_MENU -.-> FORM_PEDIDO
    GESTION_PEDIDO --> MODAL_MODIFICAR --> MODAL_CONF_MOD
    GESTION_PEDIDO --> MODAL_CANCELAR --> MODAL_CONF_CANCEL
    GESTION_PEDIDO --> MODAL_CONFIRMAR
    EMP_DASH --> EMP_HISTORIAL --> TABLA_HISTORIAL --> DETALLE_HISTORIAL
    TABLA_HISTORIAL --> BTN_REPETIR -.-> FORM_PEDIDO

    %% Coordinador flujos
    COORD_DASH --> COORD_MENU --> TABLA_MENU
    TABLA_MENU --> MODAL_PLATO --> MODAL_CONF_PLATO --> TABLA_MENU
    TABLA_MENU --> MODAL_DEL_PLATO --> TABLA_MENU
    COORD_DASH --> COORD_FERIADOS --> VISTA_CAL_FERIADOS --> FORM_FERIADO --> MODAL_FERIADO_OK --> VISTA_CAL_FERIADOS
    VISTA_CAL_FERIADOS -.->|"Feriado bloquea"| FORM_PEDIDO
    COORD_DASH --> COORD_PEDIDOS --> TABLA_PEDIDOS_DIA --> DETALLE_PEDIDO_DIA
    TABLA_PEDIDOS_DIA --> FILTROS_PEDIDOS
    TABLA_PEDIDOS_DIA --> BTN_EXPORT

    %% Admin flujos
    ADMIN_DASH --> ADMIN_USUARIOS --> TABLA_USUARIOS
    TABLA_USUARIOS --> MODAL_ROL --> MODAL_CONF_ROL --> TABLA_USUARIOS
    TABLA_USUARIOS --> MODAL_BAJA --> VAL_RN03
    VAL_RN03 -- "SÍ: Último Admin" --> MODAL_RN03_BLOQUEO --> TABLA_USUARIOS
    VAL_RN03 -- "NO: Hay más admins" --> MODAL_CONF_BAJA --> TABLA_USUARIOS
```

---

## 2. SITEMAP ESTRUCTURADO EN TEXTO (Lectura Jerárquica)

### NIVEL 0 — ACCESO AL SISTEMA
**0. Sistema de Gestión de Pedidos de Almuerzo i2t**
- Pantalla Inicial / Landing Corporativa (presentación + CTA a Login/Registro)

### NIVEL 1 — ZONA PÚBLICA (Sin Login) `Gris Claro #e5e7eb`
**1.1 Login [CU02]**
- 1.1.1 `Formulario de Login` [CU02] — Email @i2t.com.ar + Contraseña + Recordarme + Validación en línea
- 1.1.2 `Modal: Credenciales inválidas` — Error, reintentar
- 1.1.3 `Link: ¿Olvidaste tu contraseña?` → `Modal: Recuperar Contraseña` (envío enlace simulado)
- 1.1.4 Derivación: Login OK → **Gateway Autenticado (Router por Rol)**

**1.2 Registro [CU01]**
- 1.2.1 `Formulario de Registro` [CU01] — Nombre completo + Email @i2t.com.ar + Contraseña + Confirmación + Términos
  - Tabla: Validación dominio institucional / longitud contraseña
- 1.2.2 `Modal: Registro Exitoso` [CU01] → Redirige a Login
- 1.2.3 `Modal Crítico: Error de Validación` [CU01] — Dominio no permitido / campos incompletos

**1.3 Gateway Autenticado** `Negro Azulado #0f172a`
- Router que detecta ROL del usuario y redirige a Dashboard correspondiente
- `Navegación Global Persistente`: Header (breadcrumb + notificaciones + avatar) + Sidebar (menú por rol) + Logout. Visible en TODAS las vistas autenticadas.

---

### NIVEL 2 — PANEL EMPLEADO `Azul Corporativo #1d4ed8`

**2.0 Dashboard Empleado** (Hub central)
- KPIs: Asistencia configurada / Pedido semanal (pendiente/confirmado) / Plato del día / Estado semana + Accesos rápidos

**2.1 Mi Perfil [CU03]**
- 2.1.1 `Formulario Edición Perfil` [CU03] — Nombre + Email (solo lectura) + Nueva contraseña + Preferencias alimentarias
- 2.1.2 `Modal: Confirmar Cambios` [CU03] — Guardar / Descartar

**2.2 Configurar Asistencia [CU04]**
- 2.2.1 `Calendario/Grilla Semanal` [CU04] — Lunes a Viernes, toggle Presencial/Remoto
- 2.2.2 `Tabla Resumen Asistencia` — Contador de días presenciales
- *Regla visual*: Días NO marcados como presenciales **deshabilitan** automáticamente las tarjetas de pedido en [CU06].

**2.3 Consultar Menú Semanal [CU05]**
- 2.3.1 `Vista Grilla Menú A / B por día` [CU05] — Solo días presenciales habilitados, feriados bloqueados
- 2.3.2 `Pantalla Detalle Plato` [CU05] — Foto + ingredientes + tipo

**2.4 Realizar Pedido Semanal [CU06]**
- 2.4.1 `Formulario Selección Menú` [CU06] — Radio Menú A / B por cada día habilitado (validación plazo: Jueves 12:00)
- 2.4.2 `Tabla Pedido Actual` — Resumen en tiempo real (ej: 2 de 3 días seleccionados)

**2.5 Gestión del Pedido Activo (sub-flujo crítico)**
- 2.5.1 `Modal: Modificar Pedido` [CU07] — Edita selección previa → `Modal: Confirmar Modificación` [CU07]
- 2.5.2 `Modal CRÍTICO: Cancelar Pedido` [CU08] — **Rojo #dc2626** con advertencia irreversible ("¿Estás seguro? Se perderá el pedido") → `Modal: Confirmación Cancelación` [CU08]
- 2.5.3 `Modal: Confirmar Pedido` [CU09] — **Confirmación final** antes del cierre, muestra resumen agrupado → Estado pasa a "Confirmado"

**2.6 Historial de Pedidos [Desafío]**
- 2.6.1 `Tabla Listado Histórico` [Desafío] — Semana + Período + Detalle (badges A/B) + Estado (Entregado/Cancelado/Pendiente) + Porciones
  - Sub-componentes: `Filtros/Búsqueda por semana` + `Paginación`
- 2.6.2 `Pantalla Detalle Pedido Histórico` [Desafío] — Desglose día por día
- 2.6.3 `Acción: Repetir Pedido` [Desafío] — Precarga [CU06] con selección histórica

---

### NIVEL 2 — PANEL COORDINADOR DE ALMUERZOS `Naranja #ea580c`

**3.0 Dashboard Coordinador**
- KPIs: Menú semana publicado (estado + última edición) + Solicitudes del día (37 porciones: 22A/15B) + Accesos rápidos

**3.1 Cargar / Gestionar Menú Semanal [CU13]**
- 3.1.1 `Tabla Menú Semanal` [CU13] — Columnas: Día | Menú A | Menú B | Estado (Publicado/Borrador)
- 3.1.2 `Modal: Alta / Edición Plato` [CU13] — Formulario: Nombre + Descripción + Tipo (A/B) + Día asignado
- 3.1.3 `Modal: Confirmar Guardado Plato` [CU13] — Validación guardado
- 3.1.4 `Modal: Eliminar Plato` [CU13] — Confirmación de eliminación (secundario, no crítico)

**3.2 Configurar Feriados en Calendario [CU14]**
- 3.2.1 `Vista Calendario Anual` [CU14] — Grilla Agosto 2026 (Lun-Dom), diferenciación visual: Feriado (rojo) / Fin de semana (gris) / Hábil (blanco)
- 3.2.2 `Formulario Alta Feriado` [CU14] — Click en día → Fecha + Motivo
- 3.2.3 `Modal: Confirmar Feriado` [CU14] — Confirma bloqueo → El día bloquea pedidos para TODOS los empleados

**3.3 Consultar Lista de Pedidos Diarios [CU15]**
- 3.3.1 `Tabla Pedidos del Día (Agrupado)` [CU15] — KPIs: Total porciones + Recuento agrupado (A:22 B:15 + %)
- 3.3.2 `Tabla Detalle por Empleado` [CU15] — Empleado + Sector + Día + Menú (badge A/B) + Estado
- 3.3.3 `Filtros: Fecha / Plato / Sector` [CU15]
- 3.3.4 `Acción: Exportar Lista para Aromas Light` [CU15] — Excel/PDF consolidado

---

### NIVEL 2 — PANEL ADMINISTRADOR `Violeta #7c3aed`

**4.0 Dashboard Administrador**
- KPIs: Usuarios totales (48) / Activos (42) / Administradores (2) — Alerta crítico mínimo 1 + Actividad reciente (timeline)

**4.1 Gestión de Usuarios y Roles [CU12]**
- 4.1.1 `Tabla Listado Usuarios` [CU12] — Nombre + Correo + Rol (badge color) + Estado + Acciones
  - Sub-componentes: `Búsqueda por nombre/email` + `Filtros por rol/estado` + `Botón Nuevo Usuario`
- 4.1.2 `Modal: Modificación de Rol` [CU12] — Selector: Empleado / Coordinador / Administrador → `Modal: Confirmar Cambio Rol` [CU12]
- 4.1.3 `Modal CRÍTICO: Baja Usuario` [CU12] — **Rojo #dc2626** — "¿Eliminar a [usuario]?"
  - **4.1.3.1 Validación RN-03 (Regla de Negocio Crítica)** → Decisión:
    - **SÍ es último Admin** → `Modal CRÍTICO: BLOQUEADO — No se puede eliminar al último Administrador` [RN-03] — Botón deshabilitado, alerta roja persistente
    - **NO es último Admin** → `Modal: Confirmar Baja Usuario` [CU12] — Eliminación efectiva + Toast éxito

---

### LEYENDA DE TRAZABILIDAD Y COLORES

| Zona | Color | Hex | Casos de Uso |
|------|-------|-----|--------------|
| **Pública** | Gris Claro | `#e5e7eb` | [CU01] Registro, [CU02] Login |
| **Empleado** | Azul Corporativo | `#1d4ed8` | [CU03] Perfil, [CU04] Asistencia, [CU05] Menú, [CU06] Pedido, [CU07] Modificar, [CU08] Cancelar, [CU09] Confirmar, [Desafío] Historial |
| **Coordinador** | Naranja | `#ea580c` | [CU13] Menú Semanal, [CU14] Feriados, [CU15] Pedidos Diarios |
| **Administrador** | Violeta | `#7c3aed` | [CU12] Gestión Usuarios/Roles |
| **Modales Críticos** | Rojo Brillante | `#dc2626` | [CU08] Cancelar, [CU12] Baja + [RN-03] Validación último admin |
| **Modales Standard** | Blanco Discontinuo | `#ffffff` dash | Confirmaciones no críticas |
| **Gateway** | Negro Azulado | `#0f172a` | Router post-login |

**Cobertura:** 11/11 Casos de Uso requeridos mapeados (100%) + RN-03 + Desafío Historial. Cada nodo incluye etiqueta [CUxx] para auditoría de Requerimientos → Diseño.

> **Nota de Implementación:** Este sitemap está 1:1 alineado con el prototipo `index.html` entregado (vistas `#view-public`, `#empleado-*`, `#admin-*`, `#coord-*` y modales `#cancelarModal`, `#modificarModal`, `#confirmModal`, etc.). Usar el selector superior "Developer Tool" para validar la navegación por rol.
