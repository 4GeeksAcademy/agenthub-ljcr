# SPECS.md

## AgentHub - Vision to Spec

## 1) Vision del producto
AgentHub es un panel de administracion web para operar una plataforma de agentes de IA multi-cliente. Debe permitir supervisar salud operativa, gestionar usuarios y agentes, administrar skills, revisar contrataciones y resolver errores, todo desde una UI clara, rapida y consistente.

Objetivo de producto:
- Reducir tiempo de supervision y respuesta operativa.
- Centralizar acciones frecuentes (ver detalle, configurar, eliminar, resolver).
- Asegurar trazabilidad de datos criticos mediante vistas tabulares y modales de detalle.

## 2) Stack tecnologico
- HTML5 semantico.
- Tailwind CSS v4 via CDN.
- Vanilla JavaScript (ES6+).
- Cero frameworks (sin React, Vue, Angular, Svelte, etc.).

Restricciones tecnicas:
- El modo oscuro/claro debe implementarse con utilidades `dark:` de Tailwind.
- Navegacion lateral persistente en desktop.
- Interacciones accesibles por teclado (Tab, Enter, Escape) para dropdowns y modales.

## 3) Arquitectura funcional base
### 3.1 Layout global
- Sidebar persistente con 6 entradas: Dashboard, Gestion de usuarios, Gestion de agentes, Skills, Contrataciones de agentes, Log de errores.
- Topbar con titulo de seccion activa y toggle de tema (claro/oscuro).
- Main content con render por seccion activa (single-page behavior con JS vanilla).

### 3.2 Patron de interaccion transversal
- Dropdown de acciones por fila/tarjeta con patron comun (boton `...`, menu contextual, click fuera para cerrar).
- Modales de detalle en overlay con backdrop, boton cerrar y cierre por click en backdrop.
- Estado de UI centralizado en memoria (objeto JS): seccion activa, tema, dropdown abierto, modal activo, filas expandidas.

### 3.3 Modelo de datos minimo (front-only)
- Datos mock iniciales en JS para usuarios, agentes, skills, contratos y errores.
- IDs unicos por entidad para vincular filas, dropdowns y modales.
- Campos de estado normalizados para render condicional de badges y acciones.

## 4) Especificaciones por seccion (6/6)

## 4.1 Dashboard
### Especificacion 1
- Componente: Tarjeta metrica "Ingresos totales (mes actual)".
- Contenido: etiqueta, valor monetario, variacion mensual opcional.
- Comportamiento: se renderiza al cargar dashboard; formatea moneda; soporta tema claro/oscuro sin perder contraste.

### Especificacion 2
- Componente: Tarjeta metrica "Perdida por descuentos y cupones".
- Contenido: total perdido, porcentaje sobre ingresos.
- Comportamiento: usa estilo de alerta informativa (no critica); mantiene consistencia tipografica con otras metricas.

### Especificacion 3
- Componente: Tarjeta metrica "Agentes activos".
- Contenido: contador total de agentes en estado activo para todos los clientes.
- Comportamiento: badge de estado positivo; actualizable por refresco de datos mock sin recargar pagina.

### Especificacion 4
- Componente: Tarjeta metrica "Agentes fallando".
- Contenido: contador total de agentes en estado fallando.
- Comportamiento: resalta prioridad visual (color de riesgo); clic opcional para navegar al Log de errores filtrado.

### Especificacion 5
- Componente: Placeholder de grafico semanal.
- Contenido: contenedor rotulado "Actividad semanal" con area reservada para chart.
- Comportamiento: altura fija responsive; muestra estado vacio si no hay serie de datos.

## 4.2 Gestion de usuarios
### Especificacion 1
- Componente: Tabla de usuarios.
- Contenido: columnas nombre, email, plan, estado, acciones.
- Comportamiento: scroll horizontal en pantallas pequenas; cabecera fija opcional; filas zebra opcionales.

### Especificacion 2
- Componente: Dropdown de acciones por fila.
- Contenido: opciones "Ver detalle" y "Eliminar".
- Comportamiento: se abre con boton `...`; solo un dropdown abierto a la vez; se cierra al hacer click fuera o presionar Escape.

### Especificacion 3
- Componente: Modal de detalle de usuario.
- Contenido: registro completo (id, nombre, email, plan, estado, fecha alta, notas).
- Comportamiento: se abre desde "Ver detalle"; cierre por boton y por click en backdrop; bloqueo de scroll de fondo mientras esta abierto.

### Especificacion 4
- Componente: Accion eliminar usuario.
- Contenido: confirmacion previa (inline o dialog simple).
- Comportamiento: al confirmar, elimina fila del estado local y muestra feedback no intrusivo (toast o mensaje).

## 4.3 Gestion de agentes
### Especificacion 1
- Componente: Lista/tabla de agentes.
- Contenido: nombre de agente, propietario, estado (activo/inactivo/fallando), skills colapsadas, acciones.
- Comportamiento: estado renderizado con badge; orden estable por nombre o ultima actualizacion.

### Especificacion 2
- Componente: Control expandible de skills.
- Contenido: lista de skills asociadas al agente.
- Comportamiento: oculto por defecto; al expandir, revela con transicion suave (altura/opacidad); conserva estado expandido por fila mientras no cambie seccion.

### Especificacion 3
- Componente: Dropdown de acciones de agente.
- Contenido: "Configurar" y "Eliminar".
- Comportamiento: patron comun de dropdown; cierre por click fuera y Escape.

### Especificacion 4
- Componente: Modal de configuracion de agente.
- Contenido: prompt de sistema actual del agente en bloque legible (monoespaciado opcional).
- Comportamiento: se abre desde "Configurar"; permite copiar prompt; cierre por boton/backdrop/Escape.

## 4.4 Skills
### Especificacion 1
- Componente: Bloque explicativo "Que es una skill".
- Contenido: texto breve que define skill como capacidad modular adjuntable a agentes.
- Comportamiento: visible en la parte superior de la seccion; estilo informativo con buen contraste en ambos temas.

### Especificacion 2
- Componente: Catalogo de skills.
- Contenido: nombre, descripcion breve, contador de agentes con skill habilitada.
- Comportamiento: render en tabla o cards; contador alineado y legible.

### Especificacion 3
- Componente: Dropdown de acciones por skill.
- Contenido: "Ver detalle" y "Eliminar".
- Comportamiento: mismo patron reusable de dropdown global.

### Especificacion 4
- Componente: Detalle de skill.
- Contenido: descripcion extendida, casos de uso, agentes asociados.
- Comportamiento: modal overlay reutilizable; cierre por boton/backdrop/Escape.

## 4.5 Contrataciones de agentes
### Especificacion 1
- Componente: Tabla de contratos.
- Contenido: cliente, agente alquilado, skills contratadas, fechas de contrato, importe total pagado, acciones.
- Comportamiento: soporta contratos activos y pasados; formato de fecha consistente; importe en moneda local.

### Especificacion 2
- Componente: Celda de skills contratadas.
- Contenido: resumen corto (ej. "3 skills") y/o chips de skills.
- Comportamiento: si excede ancho, truncado con acceso a detalle completo en modal.

### Especificacion 3
- Componente: Dropdown de acciones de contrato.
- Contenido: al menos "Ver detalle".
- Comportamiento: abre modal de detalle de contrato; cierre por patron global.

### Especificacion 4
- Componente: Modal de desglose de contrato.
- Contenido: metadata del contrato y lista desglosada de skills con precio individual y subtotal.
- Comportamiento: calcula y muestra total verificable (suma de skills + extras si aplica).

## 4.6 Log de errores
### Especificacion 1
- Componente: Tabla de errores de ejecucion.
- Contenido: timestamp, agente, tipo de error, descripcion breve, acciones.
- Comportamiento: orden descendente por timestamp por defecto.

### Especificacion 2
- Componente: Badges de severidad/tipo.
- Contenido: categorias (info, warning, critical o por tipo tecnico).
- Comportamiento: codigo de color consistente y accesible; texto siempre legible en ambos temas.

### Especificacion 3
- Componente: Dropdown de acciones de error.
- Contenido: "Ver detalle" y "Marcar como resuelto".
- Comportamiento: "Ver detalle" abre modal con traza completa; "Marcar como resuelto" actualiza estado visual de la fila.

### Especificacion 4
- Componente: Modal de traza completa.
- Contenido: stack trace completa, contexto basico (agente, fecha, severidad, correlacion id).
- Comportamiento: scroll interno si la traza es larga; cierre por boton/backdrop/Escape.

## 5) Inventario de componentes UI reutilizables
- AppShell: contenedor global con sidebar + topbar + main.
- SidebarNav: navegacion lateral persistente con item activo.
- Topbar: titulo de vista + toggle de tema.
- ThemeToggle: switch claro/oscuro con persistencia local.
- MetricCard: tarjeta para KPIs del dashboard.
- SectionPanel: bloque estandar con titulo, descripcion y contenido.
- DataTable: tabla reutilizable para usuarios, contratos y errores.
- StatusBadge: badge para estado/severidad.
- ActionsDropdown: boton `...` + menu de acciones.
- ModalOverlay: modal base reutilizable para detalles/configuracion/traza.
- CollapsibleList: lista expandible con transicion suave (skills por agente).
- ToastMessage: feedback breve para acciones completadas (eliminar, resolver).
- EmptyState: estado vacio con mensaje y CTA opcional.

## 6) Criterios de aceptacion verificables (interacciones)

### 6.1 Navegacion lateral
- Dado que el usuario hace click en una seccion de SidebarNav, cuando la accion se ejecuta, entonces el contenido principal cambia a esa seccion sin recargar la pagina.
- Dado que una seccion esta activa, cuando se renderiza SidebarNav, entonces el item correspondiente aparece destacado visualmente.
- Dado viewport desktop, cuando el usuario navega entre secciones, entonces la sidebar permanece visible de forma persistente.

### 6.2 Toggle claro/oscuro
- Dado que el usuario activa ThemeToggle, cuando cambia el estado, entonces toda la interfaz alterna entre tema claro y oscuro usando clases `dark:`.
- Dado que el tema fue cambiado, cuando el usuario refresca la pagina, entonces se conserva la preferencia de tema.
- Dado que existen badges, tablas y modales, cuando cambia el tema, entonces todos mantienen contraste legible (sin texto ilegible).

### 6.3 Dropdowns de acciones
- Dado cualquier boton `...`, cuando el usuario hace click, entonces se abre solo su menu asociado.
- Dado un dropdown abierto, cuando el usuario hace click fuera o presiona Escape, entonces el dropdown se cierra.
- Dado un dropdown abierto, cuando el usuario abre otro dropdown, entonces el anterior se cierra automaticamente.

### 6.4 Modales de detalle
- Dado una accion "Ver detalle" o "Configurar", cuando el usuario la ejecuta, entonces se abre un modal overlay centrado con backdrop.
- Dado un modal abierto, cuando el usuario hace click en el backdrop o en el boton cerrar o presiona Escape, entonces el modal se cierra.
- Dado un modal abierto, cuando se intenta hacer scroll en el fondo, entonces el contenido de fondo no se desplaza.

### 6.5 Expandible de skills en agentes
- Dado una fila de agente colapsada, cuando el usuario activa el control expandible, entonces se muestra la lista de skills con transicion suave.
- Dado una fila expandida, cuando el usuario vuelve a activar el control, entonces la lista se colapsa con transicion suave.
- Dado multiples filas, cuando el usuario expande una fila, entonces no se alteran automaticamente las demas filas salvo que se defina comportamiento acordeon.

### 6.6 Marcar error como resuelto
- Dado una fila en Log de errores, cuando el usuario selecciona "Marcar como resuelto", entonces la fila actualiza su estado visual a resuelto.
- Dado un error resuelto, cuando se re-renderiza la tabla, entonces el estado resuelto persiste en el estado local actual.
- Dado un error resuelto, cuando el usuario abre su detalle, entonces el modal refleja que el error esta marcado como resuelto.

## 7) Definicion de terminado (DoD)
- Las 6 secciones existen y son accesibles desde SidebarNav.
- Todas las acciones interactivas solicitadas funcionan con mouse y teclado basico.
- El tema claro/oscuro aplica globalmente con Tailwind `dark:`.
- Los modales y dropdowns usan componentes reutilizables y comportamiento consistente.
- No se usan frameworks; solo HTML5, Tailwind CDN y JS vanilla.
