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

## 🏢 **Arquitectura de Alto Nivel**

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web Browser]
        MOBILE[Mobile Browser]
    end
    
    subgraph "Frontend"
        NEXT[Next.js App]
        PIXI[PixiJS Canvas]
        AGORA[Agora WebRTC]
    end
    
    subgraph "Backend Services"
        API[Node.js API]
        WS[Socket.IO Server]
        AUTH[Auth Handler]
    end
    
    subgraph "Cloud Services"
        SUPA[(Supabase)]
        OAUTH[Google OAuth]
        CDN[Vercel CDN]
    end
    
    WEB --> NEXT
    MOBILE --> NEXT
    NEXT --> API
    NEXT --> WS
    NEXT --> AGORA
    PIXI --> NEXT
    
    API --> SUPA
    WS --> SUPA
    AUTH --> OAUTH
    AUTH --> SUPA
    
    NEXT --> CDN
```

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

### **📊 Schema Principal**

```sql
-- Organizaciones
organizations {
  id: UUID PRIMARY KEY
  name: VARCHAR(255)
  slug: VARCHAR(100) UNIQUE
  settings: JSONB
  created_at: TIMESTAMPTZ
}

-- Espacios virtuales
realms {
  id: UUID PRIMARY KEY
  organization_id: UUID REFERENCES organizations(id)
  name: VARCHAR(255)
  map_data: JSONB
  share_token: VARCHAR(50)
  created_at: TIMESTAMPTZ
}

-- Miembros de organizaciones
organization_members {
  id: UUID PRIMARY KEY
  organization_id: UUID REFERENCES organizations(id)
  user_id: UUID REFERENCES auth.users(id)
  role: user_role
  joined_at: TIMESTAMPTZ
}
```

### **🔐 Row Level Security (RLS)**

```sql
-- Solo miembros pueden ver organizaciones
CREATE POLICY "Members can view organizations" ON organizations
FOR SELECT USING (
  id IN (
    SELECT organization_id FROM organization_members 
    WHERE user_id = auth.uid()
  )
);

-- Solo admins pueden editar mapas
CREATE POLICY "Admins can edit realms" ON realms
FOR UPDATE USING (
  organization_id IN (
    SELECT organization_id FROM organization_members 
    WHERE user_id = auth.uid() AND role IN ('admin', 'editor')
  )
);
```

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

## 🚀 **Deployment Architecture**

### **☁️ Arquitectura de Producción**

```mermaid
graph LR
    subgraph "Vercel Edge Network"
        CDN[Global CDN]
        EDGE[Edge Functions]
    end
    
    subgraph "Railway Cloud"
        API[Node.js API]
        WS[Socket.IO Server]
    end
    
    subgraph "Supabase Cloud"
        DB[(PostgreSQL)]
        AUTH[Auth Service]
        STORAGE[File Storage]
    end
    
    subgraph "Agora Cloud"
        RTC[WebRTC Servers]
        TURN[TURN Servers]
    end
    
    CDN --> API
    EDGE --> WS
    API --> DB
    API --> AUTH
    WS --> STORAGE
    CDN --> RTC
```

### **🔧 Variables de Entorno**

```bash
# Frontend (.env.local)
NEXT_PUBLIC_API_URL=https://api.roledesk.com
NEXT_PUBLIC_SUPABASE_URL=https://proyecto.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1...
NEXT_PUBLIC_AGORA_APP_ID=agora-app-id

# Backend (.env)
SUPABASE_URL=https://proyecto.supabase.co
SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGciOiJIUzI1...
FRONTEND_URL=https://roledesk.com
PORT=5000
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
