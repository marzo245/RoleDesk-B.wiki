# 👥 Historias de Usuario - RoleDesk

## 📋 **Metodología INVEST**

Nuestras historias de usuario siguen los principios **INVEST** para garantizar calidad y claridad:

- **🔸 Independent** (Independiente): Cada historia es auto-contenida
- **🔸 Negotiable** (Negociable): Detalles pueden ajustarse con stakeholders  
- **🔸 Valuable** (Valiosa): Proporciona valor claro al usuario
- **🔸 Estimable** (Estimable): Scope y esfuerzo son claros
- **🔸 Small** (Pequeña): Completable en un sprint (1-2 semanas)
- **🔸 Testable** (Testeable): Criterios de aceptación verificables

---

## 🗂️ **Épicas y Organización**

### **📊 Resumen de Épicas**

| 🏷️ **Épica** | 📝 **Descripción** | 📈 **Progreso** | 🎯 **Prioridad** |
|-------------|------------------|----------------|-----------------|
| **🔐 Authentication** | Sistema de login y permisos | ████████████ 100% | 🔴 Critical |
| **🗺️ Virtual Spaces** | Creación y navegación de espacios | ████████████ 100% | 🔴 Critical |
| **👥 User Presence** | Sistema de presencia y avatares | ████████████ 100% | 🔴 Critical |
| **🎥 Video Communication** | Chat por proximidad | ████████████ 100% | 🔴 Critical |
| **🎨 Map Editor** | Herramientas de edición | ████████████ 100% | 🟡 High |
| **🏢 Organization Management** | Gestión de equipos | ██████████░░ 85% | 🟡 High |
| **📱 Mobile Experience** | App móvil optimizada | ████████░░░░ 70% | 🟢 Medium |
| **🤖 AI Features** | Asistente inteligente | ██░░░░░░░░░░ 20% | 🔵 Low |

---

# 🔐 **ÉPICA 1: Authentication & Authorization**

## **US-001: Login con Google OAuth**

**Como** desarrollador remoto  
**Quiero** poder iniciar sesión con mi cuenta de Google  
**Para** acceder rápidamente a la plataforma sin crear otra cuenta

### **🎯 Criterios de Aceptación**

#### **Escenario 1: Login exitoso**
```gherkin
GIVEN que soy un usuario no autenticado
WHEN hago clic en "Iniciar sesión con Google"
AND completo el flujo OAuth de Google
THEN soy redirigido al dashboard principal
AND veo mi avatar con la foto de perfil de Google
AND puedo acceder a todas las funcionalidades de usuario
```

#### **Escenario 2: Primer login (registro)**
```gherkin
GIVEN que es mi primera vez en la plataforma
WHEN completo el login con Google
THEN soy redirigido a un onboarding de 3 pasos
AND puedo personalizar mi avatar y configuración
AND se crea automáticamente un workspace personal
```

#### **Escenario 3: Error de autenticación**
```gherkin
GIVEN que inicio el proceso de login
WHEN ocurre un error en OAuth (usuario cancela, red, etc.)
THEN veo un mensaje de error claro y útil
AND puedo reintentar el proceso
AND soy mantenido en la página de login
```

### **📏 Estimación**: 5 Story Points
### **🏷️ Labels**: `authentication`, `oauth`, `frontend`, `backend`
### **🔗 Dependencies**: Configuración de Supabase Auth

---

## **US-002: Sistema de Roles y Permisos**

**Como** administrador de equipo  
**Quiero** asignar diferentes roles a los miembros  
**Para** controlar quién puede editar mapas, invitar usuarios y administrar la organización

### **🎯 Criterios de Aceptación**

#### **Escenario 1: Asignación de roles**
```gherkin
GIVEN que soy admin de una organización
WHEN accedo a la configuración de miembros
THEN puedo ver una lista de todos los usuarios
AND puedo cambiar el rol de cada usuario (Viewer/Editor/Admin)
AND los cambios se aplican inmediatamente
```

#### **Escenario 2: Permisos de Editor**
```gherkin
GIVEN que soy usuario con rol "Editor"
WHEN accedo a un realm
THEN puedo editar mapas y objetos
AND puedo invitar nuevos usuarios con rol Viewer o Editor
AND NO puedo cambiar roles de otros usuarios
AND NO puedo eliminar la organización
```

#### **Escenario 3: Permisos de Viewer**
```gherkin
GIVEN que soy usuario con rol "Viewer"
WHEN accedo a un realm
THEN puedo navegar y usar videochat
AND NO puedo editar mapas ni objetos
AND NO puedo invitar usuarios
AND NO puedo acceder a configuraciones
```

### **📏 Estimación**: 8 Story Points
### **🏷️ Labels**: `authorization`, `permissions`, `backend`, `database`
### **🔗 Dependencies**: US-001 (Login OAuth)

---

# 🗺️ **ÉPICA 2: Virtual Spaces**

## **US-003: Navegación Básica en Espacios Virtuales**

**Como** miembro de equipo remoto  
**Quiero** mover mi avatar por el espacio virtual  
**Para** simular el movimiento natural en una oficina física

### **🎯 Criterios de Aceptación**

#### **Escenario 1: Movimiento con mouse**
```gherkin
GIVEN que estoy en un espacio virtual
WHEN hago clic en cualquier punto accesible del mapa
THEN mi avatar se mueve suavemente a esa posición
AND el movimiento toma entre 1-3 segundos dependiendo la distancia
AND otros usuarios ven mi movimiento en tiempo real
```

#### **Escenario 2: Movimiento con teclado**
```gherkin
GIVEN que estoy en un espacio virtual
WHEN uso las teclas WASD o flechas direccionales
THEN mi avatar se mueve continuamente en la dirección presionada
AND la velocidad es constante y natural (aprox 100px/segundo)
AND puedo cambiar dirección fluidamente
```

#### **Escenario 3: Colisiones y límites**
```gherkin
GIVEN que me muevo por el espacio
WHEN intento mover mi avatar a través de una pared u obstáculo
THEN el movimiento se detiene en el borde del obstáculo
AND no puedo atravesar objetos sólidos
AND recibo feedback visual de la colisión
```

#### **Escenario 4: Indicador de posición**
```gherkin
GIVEN que hay otros usuarios en el espacio
WHEN me muevo
THEN mi avatar muestra una sombra o indicador direccional
AND otros usuarios pueden ver hacia dónde me dirijo
AND mi estado de movimiento se sincroniza < 100ms
```

### **📏 Estimación**: 13 Story Points
### **🏷️ Labels**: `core-feature`, `real-time`, `pixi.js`, `frontend`
### **🔗 Dependencies**: US-001 (Authentication)

---

## **US-004: Creación de Realms (Espacios)**

**Como** líder de equipo  
**Quiero** crear un nuevo espacio virtual para mi equipo  
**Para** tener un ambiente personalizado donde colaborar

### **🎯 Criterios de Aceptación**

#### **Escenario 1: Creación exitosa**
```gherkin
GIVEN que tengo permisos de admin o editor
WHEN hago clic en "Crear nuevo realm"
AND completo el formulario con nombre y descripción
AND selecciono un template inicial (oficina, aula, etc.)
THEN el nuevo realm se crea en menos de 5 segundos
AND soy redirigido automáticamente al nuevo espacio
AND puedo invitar miembros inmediatamente
```

#### **Escenario 2: Validación de formulario**
```gherkin
GIVEN que estoy creando un realm
WHEN ingreso un nombre que ya existe en mi organización
THEN veo un error "Nombre ya existe, elige otro"
AND no puedo continuar hasta cambiar el nombre
AND las sugerencias de nombres similares aparecen
```

#### **Escenario 3: Templates disponibles**
```gherkin
GIVEN que estoy seleccionando un template
WHEN reviso las opciones disponibles
THEN veo al menos 5 templates: Oficina, Aula, Coworking, Café, Personalizado
AND cada template muestra una preview imagen
AND puedo ver una descripción del layout incluido
```

### **📏 Estimación**: 8 Story Points
### **🏷️ Labels**: `realm-management`, `templates`, `frontend`, `backend`
### **🔗 Dependencies**: US-001 (Authentication), US-002 (Permissions)

---

# 👥 **ÉPICA 3: User Presence**

## **US-005: Visualización de Presencia Multi-usuario**

**Como** miembro del equipo  
**Quiero** ver dónde están ubicados mis compañeros en tiempo real  
**Para** saber quién está disponible y acercarme a colaborar

### **🎯 Criterios de Aceptación**

#### **Escenario 1: Presencia en tiempo real**
```gherkin
GIVEN que hay otros usuarios conectados al mismo realm
WHEN entro al espacio virtual
THEN veo todos los avatares de usuarios activos
AND cada avatar muestra el nombre del usuario
AND los avatares se actualizan en tiempo real (< 200ms de latencia)
```

#### **Escenario 2: Estados de presencia**
```gherkin
GIVEN que veo los avatares de otros usuarios
WHEN observo los indicadores de estado
THEN cada avatar muestra uno de estos estados:
  - 🟢 Disponible (verde)
  - 🟡 Ocupado (amarillo) 
  - 🔴 No molestar (rojo)
  - ⚫ Ausente (gris)
AND el color del indicador es visible claramente
```

#### **Escenario 3: Información de usuario al hover**
```gherkin
GIVEN que veo otros avatares
WHEN hago hover sobre un avatar
THEN veo un tooltip con:
  - Nombre completo del usuario
  - Estado actual y tiempo en ese estado
  - Actividad actual (ej: "Editando mapa", "En videollamada")
AND el tooltip aparece en menos de 300ms
```

#### **Escenario 4: Límites de usuarios concurrentes**
```gherkin
GIVEN que hay muchos usuarios en el realm
WHEN hay más de 50 usuarios conectados
THEN el sistema mantiene performance fluida
AND puedo filtrar/buscar usuarios específicos
AND usuarios fuera de mi viewport se cargan bajo demanda
```

### **📏 Estimación**: 13 Story Points
### **🏷️ Labels**: `real-time`, `presence`, `socket.io`, `frontend`, `backend`
### **🔗 Dependencies**: US-003 (Navigation)

---

## **US-006: Personalización de Avatar**

**Como** usuario de la plataforma  
**Quiero** personalizar mi avatar y perfil  
**Para** representarme de manera única en el espacio virtual

### **🎯 Criterios de Aceptación**

#### **Escenario 1: Personalización básica**
```gherkin
GIVEN que accedo a mi configuración de perfil
WHEN hago clic en "Personalizar avatar"
THEN puedo seleccionar entre al menos 10 opciones de:
  - Color de cabello (8+ opciones)
  - Color de piel (6+ opciones)  
  - Ropa/outfit (10+ opciones)
  - Accesorios (sombreros, lentes, etc.)
AND veo una preview en tiempo real de los cambios
```

#### **Escenario 2: Guardado de configuración**
```gherkin
GIVEN que he personalizado mi avatar
WHEN hago clic en "Guardar cambios"
THEN los cambios se aplican inmediatamente en todos los realms
AND otros usuarios ven mi nuevo avatar instantáneamente
AND la configuración persiste entre sesiones
```

#### **Escenario 3: Avatar por defecto**
```gherkin
GIVEN que soy un nuevo usuario
WHEN completo el primer login
THEN se me asigna automáticamente un avatar aleatorio pero atractivo
AND puedo cambiarlo inmediatamente si deseo
AND el avatar inicial no es idéntico a otros usuarios recientes
```

### **📏 Estimación**: 5 Story Points
### **🏷️ Labels**: `avatar`, `customization`, `frontend`, `user-profile`
### **🔗 Dependencies**: US-001 (Authentication)

---

# 🎥 **ÉPICA 4: Video Communication**

## **US-007: Video Chat Automático por Proximidad**

**Como** desarrollador en un equipo remoto  
**Quiero** que el video chat se active automáticamente cuando me acerco a compañeros  
**Para** tener conversaciones naturales sin configurar reuniones manuales

### **🎯 Criterios de Aceptación**

#### **Escenario 1: Activación automática**
```gherkin
GIVEN que estoy navegando por el espacio virtual
WHEN me acerco a menos de 150 píxeles de otro usuario
THEN se activa automáticamente el audio entre nosotros
AND aparece una notificación discreta "Audio conectado con [Nombre]"
AND puedo escuchar al otro usuario claramente
```

#### **Escenario 2: Escalación a video**
```gherkin
GIVEN que tengo audio activado con otro usuario
WHEN permanezco cerca por más de 10 segundos
OR cualquiera de los dos activa manualmente el video
THEN se inicia automáticamente el video chat
AND veo la cámara del otro usuario en un overlay no intrusivo
AND puedo reposicionar/redimensionar la ventana de video
```

#### **Escenario 3: Grupos dinámicos**
```gherkin
GIVEN que estoy en video chat con un usuario
WHEN un tercer usuario se acerca a nosotros
THEN se crea automáticamente un grupo de video chat
AND todos los participantes ven las cámaras de los demás
AND máximo 6 usuarios pueden estar en el mismo grupo
```

#### **Escenario 4: Desactivación por distancia**
```gherkin
GIVEN que estoy en video chat por proximidad
WHEN me alejo más de 200 píxeles de todos los participantes
THEN el video se desactiva automáticamente después de 5 segundos
AND recibo notificación "Video chat finalizado"
AND puedo reactivarlo manualmente si me acerco de nuevo
```

#### **Escenario 5: Calidad adaptativa**
```gherkin
GIVEN que estoy en video chat con otros usuarios
WHEN la conexión de internet es lenta
THEN la calidad de video se ajusta automáticamente
AND prioriza la calidad de audio sobre video
AND veo un indicador de calidad de conexión
```

### **📏 Estimación**: 21 Story Points
### **🏷️ Labels**: `webrtc`, `proximity`, `core-feature`, `real-time`, `complex`
### **🔗 Dependencies**: US-005 (User Presence), US-003 (Navigation)

---

## **US-008: Compartir Pantalla en Video Chat**

**Como** desarrollador en sesión de pair programming  
**Quiero** compartir mi pantalla durante el video chat de proximidad  
**Para** mostrar código y colaborar en tiempo real

### **🎯 Criterios de Aceptación**

#### **Escenario 1: Iniciar compartir pantalla**
```gherkin
GIVEN que estoy en video chat con otros usuarios
WHEN hago clic en el botón "Compartir pantalla"
AND selecciono qué ventana/pantalla compartir
THEN mi pantalla se comparte con todos en el grupo
AND aparece un indicador "Compartiendo pantalla" visible para mí
AND otros usuarios ven mi pantalla en tamaño completo con opción de minimizar
```

#### **Escenario 2: Control de calidad de pantalla compartida**
```gherkin
GIVEN que estoy compartiendo pantalla
WHEN el ancho de banda es limitado
THEN la calidad se ajusta automáticamente (fps y resolución)
AND mantengo al menos 15 FPS para código/texto
AND puedo ajustar manualmente la calidad si es necesario
```

#### **Escenario 3: Finalizar compartir pantalla**
```gherkin
GIVEN que estoy compartiendo pantalla
WHEN hago clic en "Dejar de compartir"
OR me alejo del grupo de proximidad
THEN la pantalla compartida se desactiva inmediatamente
AND otros usuarios ven nuevamente las cámaras normales
AND recibo confirmación de que se detuvo el compartir
```

### **📏 Estimación**: 13 Story Points
### **🏷️ Labels**: `screen-sharing`, `webrtc`, `collaboration`
### **🔗 Dependencies**: US-007 (Proximity Video Chat)

---

# 🎨 **ÉPICA 5: Map Editor**

## **US-009: Editor Visual de Mapas**

**Como** administrador de workspace  
**Quiero** poder editar visualmente el diseño del espacio virtual  
**Para** personalizar el ambiente según las necesidades de mi equipo

### **🎯 Criterios de Aceptación**

#### **Escenario 1: Herramientas básicas de edición**
```gherkin
GIVEN que tengo permisos de editor en un realm
WHEN accedo al modo editor
THEN veo una barra de herramientas con opciones:
  - Brush/Pencil para dibujar pisos
  - Eraser para borrar elementos
  - Object placement para agregar muebles
  - Selection tool para mover objetos
AND puedo alternar entre herramientas fácilmente
```

#### **Escenario 2: Colocación de objetos**
```gherkin
GIVEN que estoy en modo editor
WHEN selecciono la herramienta "Object placement"
AND elijo un objeto de la biblioteca (escritorio, silla, planta, etc.)
THEN puedo hacer clic en el mapa para colocar el objeto
AND el objeto se posiciona exactamente donde hice clic
AND puedo rotar el objeto con las teclas R o rueda del mouse
```

#### **Escenario 3: Grid snapping**
```gherkin
GIVEN que estoy colocando o moviendo objetos
WHEN tengo activado el "Grid snapping"
THEN todos los objetos se alinean automáticamente a una cuadrícula
AND puedo ver la cuadrícula de fondo como guía visual
AND puedo alternar el snapping con la tecla G
```

#### **Escenario 4: Deshacer/Rehacer**
```gherkin
GIVEN que estoy editando el mapa
WHEN cometo un error o quiero revertir cambios
THEN puedo usar Ctrl+Z para deshacer hasta 20 acciones
AND puedo usar Ctrl+Y para rehacer acciones deshechas
AND veo confirmación visual de qué acción se deshizo/rehizo
```

### **📏 Estimación**: 21 Story Points
### **🏷️ Labels**: `editor`, `pixi.js`, `complex`, `tools`
### **🔗 Dependencies**: US-002 (Permissions), US-004 (Realm Creation)

---

## **US-010: Edición Colaborativa en Tiempo Real**

**Como** miembro del equipo con permisos de edición  
**Quiero** ver en tiempo real las ediciones que hacen otros usuarios  
**Para** colaborar simultáneamente en el diseño del espacio

### **🎯 Criterios de Aceptación**

#### **Escenario 1: Cambios en tiempo real**
```gherkin
GIVEN que dos editores están modificando el mismo mapa
WHEN el Editor A coloca un objeto
THEN el Editor B ve el objeto aparecer inmediatamente (< 500ms)
AND ambos editores ven el cursor/indicador del otro editor
AND no hay conflictos de versión o duplicación de objetos
```

#### **Escenario 2: Indicadores de otros editores**
```gherkin
GIVEN que estoy editando un mapa con otros usuarios
WHEN otros editores están activos
THEN veo cursores de colores diferentes para cada editor
AND veo el nombre del editor cerca de su cursor
AND veo qué herramienta está usando cada editor
```

#### **Escenario 3: Resolución de conflictos**
```gherkin
GIVEN que dos editores intentan modificar el mismo objeto simultáneamente
WHEN ocurre un conflicto de edición
THEN el sistema da prioridad al primer cambio (timestamp)
AND el segundo editor recibe notificación del conflicto
AND puede intentar la acción nuevamente si es relevante
```

### **📏 Estimación**: 13 Story Points
### **🏷️ Labels**: `real-time`, `collaboration`, `conflict-resolution`, `socket.io`
### **🔗 Dependencies**: US-009 (Map Editor)

---

# 🏢 **ÉPICA 6: Organization Management**

## **US-011: Invitación de Miembros del Equipo**

**Como** administrador de organización  
**Quiero** invitar nuevos miembros a mi workspace  
**Para** expandir mi equipo y darles acceso a los espacios virtuales

### **🎯 Criterios de Aceptación**

#### **Escenario 1: Invitación por email**
```gherkin
GIVEN que soy admin de una organización
WHEN accedo a la sección "Invitar miembros"
AND ingreso una dirección de email válida
AND selecciono el rol inicial (Viewer/Editor/Admin)
THEN se envía automáticamente una invitación por email
AND el invitado recibe el email en menos de 5 minutos
AND el email contiene un link único válido por 7 días
```

#### **Escenario 2: Aceptación de invitación**
```gherkin
GIVEN que recibí una invitación por email
WHEN hago clic en el link de invitación
AND completo el proceso de login/registro
THEN soy agregado automáticamente a la organización
AND tengo acceso inmediato a los realms permitidos
AND recibo un tour de onboarding de la plataforma
```

#### **Escenario 3: Link de invitación compartible**
```gherkin
GIVEN que quiero invitar múltiples personas
WHEN genero un "link de invitación grupal"
THEN obtengo una URL que puede compartir públicamente
AND puedo configurar la fecha de expiración (1 día - 30 días)
AND puedo establecer un límite de usos (1-100 personas)
AND puedo ver quién se unió usando ese link
```

### **📏 Estimación**: 8 Story Points
### **🏷️ Labels**: `organization`, `invitations`, `email`, `backend`
### **🔗 Dependencies**: US-002 (Role System)

---

## **US-012: Dashboard de Administración**

**Como** administrador de organización  
**Quiero** tener un dashboard con métricas y gestión de usuarios  
**Para** monitorear la actividad y administrar mi workspace efectivamente

### **🎯 Criterios de Aceptación**

#### **Escenario 1: Métricas de uso**
```gherkin
GIVEN que accedo al dashboard de admin
WHEN reviso la sección de métricas
THEN veo estadísticas de los últimos 30 días:
  - Usuarios activos diarios/semanales
  - Tiempo promedio de sesión por usuario
  - Realms más utilizados
  - Horas totales de video chat por proximidad
AND puedo exportar estas métricas en CSV/PDF
```

#### **Escenario 2: Gestión de usuarios**
```gherkin
GIVEN que estoy en el dashboard de admin
WHEN accedo a la lista de usuarios
THEN veo todos los miembros con su información:
  - Nombre, email, rol actual
  - Última actividad y tiempo total de uso
  - Estado actual (online/offline)
  - Realms a los que tiene acceso
AND puedo editar roles, suspender usuarios, o revocar acceso
```

#### **Escenario 3: Configuración de organización**
```gherkin
GIVEN que soy admin de la organización
WHEN accedo a configuración general
THEN puedo modificar:
  - Nombre y descripción de la organización
  - Logo/branding personalizado
  - Configuraciones de privacidad y seguridad
  - Integrations con herramientas externas (Slack, etc.)
AND los cambios se aplican inmediatamente para todos los usuarios
```

### **📏 Estimación**: 13 Story Points
### **🏷️ Labels**: `admin-dashboard`, `analytics`, `user-management`
### **🔗 Dependencies**: US-011 (Team Invitations), US-002 (Role System)

---

# 📱 **ÉPICA 7: Mobile Experience**

## **US-013: Aplicación Móvil Responsiva**

**Como** miembro del equipo que trabaja en movimiento  
**Quiero** acceder a RoleDesk desde mi dispositivo móvil  
**Para** participar en conversaciones y ver la actividad del equipo

### **🎯 Criterios de Aceptación**

#### **Escenario 1: Navegación móvil optimizada**
```gherkin
GIVEN que accedo a RoleDesk desde un dispositivo móvil
WHEN entro a un realm
THEN veo una versión optimizada del espacio virtual
AND puedo navegar usando gestos táctiles (tap para mover, pinch para zoom)
AND los controles están adaptados para pantallas pequeñas
AND la interfaz es usable sin teclado físico
```

#### **Escenario 2: Video chat móvil**
```gherkin
GIVEN que estoy usando RoleDesk en móvil
WHEN me acerco a otros usuarios
THEN se activa el video chat como en desktop
AND puedo alternar entre cámara frontal y trasera
AND la interfaz de video está optimizada para pantalla móvil
AND puedo usar audio hands-free con auriculares Bluetooth
```

#### **Escenario 3: Performance en móvil**
```gherkin
GIVEN que uso RoleDesk en un dispositivo móvil
WHEN navego por espacios con múltiples usuarios
THEN mantengo al menos 30 FPS en dispositivos modernos
AND el consumo de batería es razonable (< 20% por hora)
AND la app funciona offline para revisar espacios sin usuarios activos
```

### **📏 Estimación**: 21 Story Points
### **🏷️ Labels**: `mobile`, `responsive`, `performance`, `touch-ui`
### **🔗 Dependencies**: US-007 (Proximity Video), US-003 (Navigation)

---

## **US-014: Notificaciones Push Inteligentes**

**Como** usuario móvil  
**Quiero** recibir notificaciones relevantes sobre actividad en mi equipo  
**Para** mantenerme conectado sin tener la app siempre abierta

### **🎯 Criterios de Aceptación**

#### **Escenario 1: Notificaciones de proximidad**
```gherkin
GIVEN que tengo la app en background
WHEN un compañero se acerca a mi ubicación en el espacio virtual
THEN recibo una notificación push: "[Nombre] está cerca en [Realm]"
AND puedo hacer tap para abrir directamente el video chat
AND puedo configurar qué compañeros pueden enviarme este tipo de notificaciones
```

#### **Escenario 2: Notificaciones de menciones**
```gherkin
GIVEN que estoy fuera de la app
WHEN alguien me menciona en un chat de proximidad
OR me invita a un realm específico
THEN recibo notificación inmediata con el contenido
AND puedo responder directamente desde la notificación
AND la notificación incluye avatar y nombre del remitente
```

#### **Escenario 3: Control granular de notificaciones**
```gherkin
GIVEN que accedo a configuración de notificaciones
WHEN reviso las opciones disponibles
THEN puedo controlar individualmente:
  - Proximidad de compañeros (ON/OFF)
  - Invitaciones a realms (ON/OFF)
  - Menciones directas (ON/OFF)
  - Horario "No molestar" (ej: 6PM - 8AM)
AND puedo configurar notificaciones diferentes por realm
```

### **📏 Estimación**: 8 Story Points
### **🏷️ Labels**: `notifications`, `mobile`, `background-processing`
### **🔗 Dependencies**: US-013 (Mobile App)

---

# 🤖 **ÉPICA 8: AI Features (Future)**

## **US-015: Asistente de Reuniones con IA**

**Como** participante en video chats de proximidad  
**Quiero** que la IA tome notas automáticas y genere resúmenes  
**Para** enfocarme en la conversación sin preocuparme por documentar

### **🎯 Criterios de Aceptación**

#### **Escenario 1: Transcripción automática**
```gherkin
GIVEN que estoy en un video chat con IA habilitada
WHEN la conversación incluye términos como "acción", "tarea", "deadline"
THEN la IA genera automáticamente un resumen estructurado
AND identifica action items con responsables
AND envía el resumen a todos los participantes al finalizar
```

#### **Escenario 2: Sugerencias inteligentes**
```gherkin
GIVEN que la IA detecta una discusión técnica recurrente
WHEN sugiere documentar la decisión
THEN puedo aceptar crear un documento colaborativo automáticamente
AND la IA pre-llena el documento con el contexto de la conversación
AND invita a los participantes relevantes a colaborar
```

### **📏 Estimación**: 34 Story Points
### **🏷️ Labels**: `ai`, `transcription`, `future`, `complex`
### **🔗 Dependencies**: US-007 (Proximity Video), Integración con APIs de IA

---

# 📊 **Resumen de Story Points por Épica**

| 🏷️ **Épica** | 📊 **Total Points** | 📈 **Complejidad** | 🎯 **Prioridad** |
|-------------|-------------------|------------------|-----------------|
| 🔐 Authentication | 13 points | Media | Critical |
| 🗺️ Virtual Spaces | 21 points | Alta | Critical |
| 👥 User Presence | 18 points | Alta | Critical |
| 🎥 Video Communication | 34 points | Muy Alta | Critical |
| 🎨 Map Editor | 34 points | Muy Alta | High |
| 🏢 Organization Management | 21 points | Alta | High |
| 📱 Mobile Experience | 29 points | Alta | Medium |
| 🤖 AI Features | 34 points | Muy Alta | Low |

**📈 Total del Proyecto**: 204 Story Points  
**⏱️ Estimación de Tiempo**: 20-25 sprints (40-50 semanas)

---

# 🧪 **Criterios de Definición de "Done"**

Para que cada historia se considere completada, debe cumplir:

## **✅ Criterios Técnicos**
- [ ] **Code Review** completado y aprobado por al menos 1 peer
- [ ] **Tests unitarios** escritos con mínimo 80% de cobertura
- [ ] **Tests de integración** pasando para flujos críticos
- [ ] **Performance** cumple con KPIs establecidos
- [ ] **Accessibility** cumple estándares WCAG 2.1 nivel AA
- [ ] **Security** pasa análisis de vulnerabilidades

## **✅ Criterios Funcionales**
- [ ] **Todos los criterios de aceptación** validados
- [ ] **Testing manual** por QA en diferentes dispositivos/browsers
- [ ] **Documentación** técnica actualizada
- [ ] **User documentation** actualizada si es necesario
- [ ] **Demo** funcional disponible para stakeholders

## **✅ Criterios de Deployment**
- [ ] **CI/CD pipeline** pasa sin errores
- [ ] **Deployment a staging** exitoso
- [ ] **Smoke tests** en ambiente de staging
- [ ] **Performance monitoring** configurado
- [ ] **Rollback plan** documentado y probado

---

<div align="center">

**🎯 Construyendo el futuro paso a paso**

[![View Kanban](https://img.shields.io/badge/📋%20View-Kanban%20Board-blue?style=for-the-badge)](https://github.com/usuario/proyecto_arsw_salareuniones/projects)
[![Sprint Planning](https://img.shields.io/badge/📅%20Current-Sprint%20Planning-green?style=for-the-badge)](#)
[![User Feedback](https://img.shields.io/badge/💬%20Share-User%20Feedback-purple?style=for-the-badge)](https://github.com/usuario/proyecto_arsw_salareuniones/discussions)

*Cada historia nos acerca más a transformar la colaboración remota*

</div>
