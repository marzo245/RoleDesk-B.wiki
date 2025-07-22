# 🏗️ Arquitectura del Sistema - RoleDesk

## 📋 **Visión General de la Arquitectura**

RoleDesk está construido con una **arquitectura simple y efectiva**, priorizando funcionalidad robusta, facilidad de deployment y mantenimiento.

### **🎯 Principios Arquitectónicos**
- **🔀 Separation of Concerns**: Frontend/Backend claramente separados
- **📡 Real-time First**: Comunicación en tiempo real vía WebSockets
- **☁️ Cloud-Native**: Aprovecha servicios en la nube (Supabase)
- **🔒 Security by Design**: Autenticación y autorización integradas
- **⚡ Performance-Optimized**: Latencia mínima para interacciones

---

## 🏢 **Diagrama de arquitectura**

![image](https://github.com/user-attachments/assets/aa54dd95-15f7-41a4-bdf1-e6dbe75a2026)

---

## 🛠️ **Stack Tecnológico Detallado**

### **📱 Frontend (RoleDesk_F)**
```typescript
// Stack principal
Framework: Next.js 15.0
Language: TypeScript 5.0
Styling: Tailwind CSS 3.4
Graphics: PixiJS 7.x
WebRTC: Agora SDK 4.x
State: React Hooks + Context
Icons: Phosphor Icons
```

**Características principales:**
- **🎨 SSR/SSG**: Server-Side Rendering con Next.js
- **🎮 Canvas 2D**: Renderizado optimizado con PixiJS
- **📱 Responsive**: Mobile-first design con Tailwind
- **⚡ Hot Reload**: Desarrollo rápido con Fast Refresh
- **🔧 TypeScript**: Type safety completo

### **⚙️ Backend (RoleDesk_B)**
```typescript
// Stack principal
Runtime: Node.js 18+
Framework: Express.js
Language: TypeScript 5.0
Real-time: Socket.IO 4.x
Validation: Zod
Testing: Jest
```

**Características principales:**
- **🔌 WebSocket**: Comunicación bidireccional con Socket.IO
- **🛡️ Middleware**: Validación, CORS, rate limiting
- **📡 Real-time**: Sincronización de posición de usuarios
- **🔐 Auth**: Integración con Supabase Auth
- **📝 Logging**: Sistema de logs estructurado

### **☁️ Servicios en la Nube**
```yaml
Database: Supabase PostgreSQL
Auth: Supabase Auth + Google OAuth
Storage: Supabase Storage
WebRTC: Agora Cloud Service
Deployment: Vercel (Frontend) + Railway (Backend)
```

---

## 🔧 **Componentes del Sistema**

### **🎨 Frontend Architecture**

```
RoleDesk_F/
├── app/                    # Next.js App Router
│   ├── globals.css        # Estilos globales
│   ├── layout.tsx         # Layout principal
│   ├── page.tsx          # Página de inicio
│   ├── signin/           # Autenticación
│   ├── play/[id]/        # Espacios virtuales
│   ├── editor/[id]/      # Editor de mapas
│   └── manage/[id]/      # Gestión de organizaciones
├── components/            # Componentes reutilizables
│   ├── VideoChat/        # Sistema de video
│   ├── Modal/           # Modales
│   └── Layout/          # Components de layout
├── hooks/                # React hooks personalizados
│   ├── useVideoChat.tsx # Gestión de video
│   └── useModal.tsx     # Gestión de modales
└── utils/                # Utilidades
    ├── supabase/        # Cliente Supabase
    ├── video-chat/      # Lógica WebRTC
    └── pixi/           # Helpers PixiJS
```

### **⚙️ Backend Architecture**

```
RoleDesk_B/
├── src/
│   ├── index.ts          # Punto de entrada
│   ├── routes/           # Endpoints REST
│   ├── sockets/          # Handlers WebSocket
│   ├── middleware/       # Middleware Express
│   ├── types/           # Definiciones TypeScript
│   └── utils/           # Utilidades compartidas
├── docs/                 # Documentación API
└── tests/               # Tests unitarios
```

---

## 🎥 **Arquitectura WebRTC**

### **📹 Sistema de Video Chat**

RoleDesk implementa una **arquitectura dual client** para optimizar video y screen sharing:

```typescript
// Arquitectura de clientes Agora
class VideoChat {
  private primaryClient: IAgoraRTCClient    // Para cámara + audio
  private screenClient: IAgoraRTCClient     // Para pantalla compartida
  
  // Usuario principal: user_12345
  // Cliente pantalla: user_12345_screen
}
```

**Beneficios técnicos:**
- **🔄 Streams independientes**: Cámara y pantalla en canales separados
- **📊 Calidad adaptativa**: Diferentes configuraciones por tipo de contenido
- **🛡️ Fault tolerance**: Si falla pantalla, cámara sigue funcionando
- **⚡ Optimización bandwidth**: Solo se transmite contenido activo

### **🎮 Proximity Detection**

```typescript
// Algoritmo de proximidad simple
function detectProximity(user1: User, user2: User): boolean {
  const distance = Math.sqrt(
    Math.pow(user1.x - user2.x, 2) + 
    Math.pow(user1.y - user2.y, 2)
  );
  return distance < PROXIMITY_THRESHOLD; // 150 píxeles
}
```

---

## 🗄️ **Base de Datos (Supabase)**

### Diagrama de base de datos

![image](https://github.com/user-attachments/assets/6c7ce746-3663-4a59-a825-bc41017481b4)


---

## 🔄 **Comunicación en Tiempo Real**

### **📡 WebSocket Events**

```typescript
// Eventos del cliente al servidor
interface ClientToServerEvents {
  'user-position-update': (position: Position) => void;
  'join-realm': (realmId: string) => void;
  'leave-realm': () => void;
  'video-state-change': (state: VideoState) => void;
}

// Eventos del servidor al cliente
interface ServerToClientEvents {
  'user-joined': (user: User) => void;
  'user-left': (userId: string) => void;
  'user-position-updated': (userId: string, position: Position) => void;
  'proximity-users-changed': (nearbyUsers: User[]) => void;
}
```

### **⚡ Optimizaciones de Performance**

```typescript
// Throttling de actualizaciones de posición
const positionUpdateThrottle = throttle((position: Position) => {
  socket.emit('user-position-update', position);
}, 100); // Máximo 10 actualizaciones por segundo

// Compression delta para estados grandes
function compressMapData(mapData: MapData): CompressedMapData {
  return {
    changed: getDelta(previousMapData, mapData),
    timestamp: Date.now()
  };
}
```

---

## **☁️ Diagrama de infraestructura**

<img width="832" height="987" alt="image" src="https://github.com/user-attachments/assets/adb3b455-e0c0-4ff3-8900-0b5f8cd7f487" />


### **🔧 Variables de Entorno**

```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url_here
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key_here

# Application URLs
NEXT_PUBLIC_BASE_URL=http://localhost:3000(Cambia si esta desplegado)
NEXT_PUBLIC_BACKEND_URL=http://localhost:3001(Cambia si esta desplegado)

# Service Role (for server-side operations)
SERVICE_ROLE=your_service_role_key_here

# Agora.io Video Chat
NEXT_PUBLIC_AGORA_APP_ID=your_agora_app_id_here
APP_CERTIFICATE=your_agora_app_certificate_here


# Backend (.env)
FRONTEND_URL=http://localhost:3000(Cambia si esta desplegado)
SUPABASE_URL=
SERVICE_ROLE=
```

---

## 🧪 **Testing Strategy**

### **🔬 Tipos de Testing**

```typescript
// Unit Tests (Jest)
describe('ProximityEngine', () => {
  it('should detect users within proximity threshold', () => {
    const user1 = { x: 100, y: 100 };
    const user2 = { x: 120, y: 120 };
    expect(isInProximity(user1, user2)).toBe(true);
  });
});

// Integration Tests (Supertest)
describe('Realms API', () => {
  it('should create new realm with valid data', async () => {
    const response = await request(app)
      .post('/api/realms')
      .send(validRealmData)
      .expect(201);
  });
});

// E2E Tests (Cypress)
describe('User Journey', () => {
  it('should allow video chat by proximity', () => {
    cy.visit('/play/test-realm');
    cy.moveAvatar(300, 300);
    cy.get('[data-cy=video-controls]').should('be.visible');
  });
});
```

---

## 📊 **Monitoring y Observability**

### **📈 Métricas Clave**

```typescript
// Métricas de performance
interface SystemMetrics {
  concurrent_users: number;
  average_latency: number;
  webrtc_connections: number;
  realm_load_time: number;
  websocket_messages_per_second: number;
}

// Health checks
app.get('/health', (req, res) => {
  res.json({
    status: 'healthy',
    uptime: process.uptime(),
    memory: process.memoryUsage(),
    timestamp: new Date().toISOString()
  });
});
```

### **🚨 Error Tracking**

```typescript
// Error handling middleware
app.use((error: Error, req: Request, res: Response, next: NextFunction) => {
  logger.error('Unhandled error:', {
    error: error.message,
    stack: error.stack,
    url: req.url,
    method: req.method,
    user: req.user?.id
  });
  
  res.status(500).json({
    message: 'Internal server error',
    requestId: req.id
  });
});
```

---

## 🔒 **Seguridad**

### **🛡️ Medidas Implementadas**

```typescript
// Rate limiting
const rateLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutos
  max: 100, // máximo 100 requests por ventana
  message: 'Too many requests'
});

// Input validation
const realmSchema = z.object({
  name: z.string().min(1).max(100),
  description: z.string().max(500).optional(),
  mapData: z.object({}).passthrough()
});

// CORS configuration
const corsOptions = {
  origin: process.env.FRONTEND_URL,
  credentials: true,
  optionsSuccessStatus: 200
};
```

### **🔐 Autenticación y Autorización**

```typescript
// Middleware de autenticación
async function authenticateUser(req: Request, res: Response, next: NextFunction) {
  const token = req.headers.authorization?.replace('Bearer ', '');
  
  if (!token) {
    return res.status(401).json({ error: 'No token provided' });
  }
  
  try {
    const { data: user } = await supabase.auth.getUser(token);
    req.user = user.user;
    next();
  } catch (error) {
    res.status(401).json({ error: 'Invalid token' });
  }
}
```

---

## 🎯 **Patrones de Diseño Implementados**

### **🏭 Factory Pattern**
```typescript
// Factory para crear clientes WebRTC
class WebRTCClientFactory {
  static createClient(type: 'camera' | 'screen'): IAgoraRTCClient {
    const config = type === 'screen' 
      ? { codec: 'vp8', mode: 'rtc' }
      : { codec: 'h264', mode: 'rtc' };
    
    return AgoraRTC.createClient(config);
  }
}
```

### **👁️ Observer Pattern**
```typescript
// Event emitter para comunicación entre componentes
class ProximityEngine extends EventEmitter {
  updateUserPosition(userId: string, position: Position) {
    this.emit('user-moved', { userId, position });
    
    const nearbyUsers = this.findNearbyUsers(userId, position);
    this.emit('proximity-changed', { userId, nearbyUsers });
  }
}
```

### **🔄 Singleton Pattern**
```typescript
// Instancia única del cliente Supabase
class SupabaseClient {
  private static instance: SupabaseClient;
  private client: SupabaseClientType;
  
  static getInstance(): SupabaseClient {
    if (!SupabaseClient.instance) {
      SupabaseClient.instance = new SupabaseClient();
    }
    return SupabaseClient.instance;
  }
}
```

---

## 📋 **Decisiones Arquitectónicas**

### **✅ Decisiones Tomadas**

| Decisión | Alternativas | Justificación |
|----------|-------------|---------------|
| **Next.js vs React** | Create React App, Vite | SSR, routing integrado, optimizaciones automáticas |
| **Supabase vs Firebase** | PostgreSQL self-hosted | PostgreSQL familiar, RLS potente, costo predecible |
| **Agora vs WebRTC nativo** | Jitsi, Twilio | SDK maduro, escalabilidad global, documentación excelente |
| **PixiJS vs Canvas nativo** | Three.js, Fabric.js | Optimizado para 2D, performance superior, ecosistema |
| **Socket.IO vs WebSockets** | Server-Sent Events | Fallbacks automáticos, rooms integradas, eventos tipados |

### **🔄 Trade-offs Considerados**

- **Simplicidad vs Escalabilidad**: Priorizamos simplicidad para MVP
- **Performance vs Complejidad**: PixiJS añade complejidad pero mejora performance
- **Costo vs Control**: Servicios cloud vs self-hosted
- **Flexibilidad vs Opiniones**: Next.js es opinionado pero acelera desarrollo

---

<div align="center">

**🏗️ Arquitectura robusta para colaboración en tiempo real**

[![Architecture](https://img.shields.io/badge/📐%20View-System%20Design-blue?style=for-the-badge)](#)
[![Technical Docs](https://img.shields.io/badge/📚%20Read-Technical%20Docs-green?style=for-the-badge)](./Documentación-Técnica.md)
[![Implementation](https://img.shields.io/badge/⚙️%20See-Implementation-orange?style=for-the-badge)](./Instalación-y-Configuración.md)

*Diseñada para ser simple, escalable y mantenible*

</div>
