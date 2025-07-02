# 🏗️ Arquitectura del Sistema - RoleDesk

## 📋 **Visión General de la Arquitectura**

RoleDesk está construido siguiendo principios de **arquitectura moderna distribuida**, priorizando escalabilidad, mantenibilidad y performance en tiempo real.

### **🎯 Principios Arquitectónicos**
- **🔀 Separation of Concerns**: Frontend/Backend claramente separados
- **📡 Event-Driven**: Comunicación asíncrona basada en eventos
- **🚀 Scalability-First**: Diseñado para escalar horizontalmente
- **🔒 Security by Design**: Seguridad integrada en cada capa
- **⚡ Performance-Optimized**: Latencia mínima para interacciones en tiempo real

---

## 🏢 **Arquitectura de Alto Nivel**

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web Browser]
        MOBILE[Mobile Browser]
        PWA[PWA App]
    end
    
    subgraph "CDN & Load Balancing"
        CF[CloudFlare CDN]
        LB[Load Balancer]
    end
    
    subgraph "Frontend Services"
        NEXT[Next.js App]
        STATIC[Static Assets]
        SW[Service Worker]
    end
    
    subgraph "Backend Services"
        API[REST API Server]
        WS[WebSocket Server]
        AUTH[Auth Service]
        ROOM[Room Manager]
        PROX[Proximity Engine]
        FILE[File Upload Service]
    end
    
    subgraph "Real-time Infrastructure"
        REDIS[Redis Pub/Sub]
        SOCKET[Socket.IO Cluster]
    end
    
    subgraph "Database Layer"
        PG[(PostgreSQL)]
        SUPABASE[Supabase Services]
        S3[(Object Storage)]
    end
    
    subgraph "External Services"
        GOOGLE[Google OAuth]
        WEBRTC[WebRTC STUN/TURN]
        MONITORING[Monitoring & Logs]
    end
    
    %% Connections
    WEB --> CF
    MOBILE --> CF
    PWA --> CF
    CF --> LB
    LB --> NEXT
    LB --> API
    LB --> WS
    
    API --> AUTH
    API --> ROOM
    WS --> SOCKET
    WS --> PROX
    
    SOCKET --> REDIS
    ROOM --> REDIS
    PROX --> REDIS
    
    AUTH --> PG
    ROOM --> PG
    API --> S3
    
    AUTH --> GOOGLE
    WS --> WEBRTC
    API --> MONITORING
```

---

## 🎨 **Frontend Architecture**

### **🏗️ Stack Tecnológico**
```typescript
// Frontend Technology Stack
const FRONTEND_STACK = {
  framework: "Next.js 15",
  language: "TypeScript 5.8+",
  styling: "Tailwind CSS 3.4",
  graphics: "PixiJS 8.0",
  realTime: "Socket.IO Client",
  webRTC: "Native WebRTC APIs",
  stateManagement: "React Hooks + Context",
  testing: "Jest + React Testing Library",
  e2e: "Cypress"
}
```

### **📁 Estructura de Carpetas**
```
RoleDesk_F/
├── app/                          # Next.js App Router
│   ├── (auth)/                   # Auth routes group
│   ├── play/[id]/               # Dynamic realm routes
│   ├── editor/[id]/             # Map editor routes
│   ├── manage/[id]/             # Admin management
│   └── globals.css              # Global styles
├── components/                   # Reusable components
│   ├── Layout/                  # Layout components
│   ├── Modal/                   # Modal system
│   ├── VideoChat/               # Video chat UI
│   └── ...
├── hooks/                       # Custom React hooks
│   ├── useSocket.ts             # Socket.IO integration
│   ├── useVideoChat.ts          # WebRTC management
│   └── useUserPresence.ts       # User presence logic
├── utils/                       # Utility functions
│   ├── supabase/                # Supabase helpers
│   ├── pixi/                    # PixiJS utilities
│   └── video-chat/              # WebRTC helpers
└── public/                      # Static assets
```

### **🎮 PixiJS Graphics Architecture**
```typescript
// Graphics Engine Structure
class RoleDesk {
  private app: PIXI.Application
  private viewport: Viewport
  private layers: {
    background: PIXI.Container
    objects: PIXI.Container
    users: PIXI.Container
    ui: PIXI.Container
  }
  
  constructor() {
    this.initializePixiApp()
    this.setupViewport()
    this.createLayers()
    this.setupEventHandlers()
  }
  
  // Optimized rendering pipeline
  private setupRenderLoop() {
    this.app.ticker.add(() => {
      this.updateUserPositions()
      this.cullOffscreenObjects()
      this.optimizeRenderOrder()
    })
  }
}
```

### **📱 Responsive Design Strategy**
```css
/* Mobile-first responsive breakpoints */
:root {
  --mobile: 320px;
  --tablet: 768px;
  --desktop: 1024px;
  --large: 1440px;
}

/* Adaptive UI components */
.realm-canvas {
  @apply w-full h-screen;
  
  @screen mobile {
    touch-action: pan-x pan-y;
    user-select: none;
  }
  
  @screen desktop {
    cursor: pointer;
  }
}
```

---

## ⚙️ **Backend Architecture**

### **🏗️ Stack Tecnológico**
```typescript
// Backend Technology Stack
const BACKEND_STACK = {
  runtime: "Node.js 18+",
  language: "TypeScript 5.8+",
  framework: "Express.js 4.18",
  realTime: "Socket.IO 4.7",
  database: "PostgreSQL (via Supabase)",
  cache: "Redis 7.0",
  auth: "Supabase Auth",
  testing: "Jest + Supertest",
  monitoring: "Winston + Prometheus"
}
```

### **📁 Estructura de Servicios**
```
RoleDesk_B/
├── src/
│   ├── index.ts                 # Server entry point
│   ├── routes/                  # REST API routes
│   │   ├── auth.ts              # Authentication endpoints
│   │   ├── realms.ts            # Realm management
│   │   ├── users.ts             # User operations
│   │   └── uploads.ts           # File upload handling
│   ├── sockets/                 # WebSocket handlers
│   │   ├── connection.ts        # Connection management
│   │   ├── movement.ts          # User movement events
│   │   ├── proximity.ts         # Proximity calculations
│   │   └── rooms.ts             # Room state management
│   ├── services/                # Business logic
│   │   ├── AuthService.ts       # Authentication logic
│   │   ├── RealmService.ts      # Realm operations
│   │   ├── UserService.ts       # User management
│   │   └── ProximityEngine.ts   # Proximity algorithms
│   ├── middleware/              # Express middleware
│   │   ├── auth.ts              # Auth validation
│   │   ├── rateLimit.ts         # Rate limiting
│   │   └── validation.ts        # Input validation
│   └── utils/                   # Utility functions
       ├── database.ts           # DB connections
       ├── redis.ts              # Redis helpers
       └── logger.ts             # Logging utilities
```

### **🔧 Microservices Design**
```typescript
// Service-oriented architecture
interface ServiceInterface {
  name: string
  version: string
  dependencies: string[]
  healthCheck(): Promise<boolean>
  start(): Promise<void>
  stop(): Promise<void>
}

class ProximityService implements ServiceInterface {
  name = "proximity-engine"
  version = "1.0.0"
  dependencies = ["redis", "socket.io"]
  
  private spatialIndex: SpatialIndex
  private updateInterval: NodeJS.Timer
  
  async calculateProximityGroups(users: User[]): Promise<ProximityGroup[]> {
    // Efficient spatial clustering algorithm
    return this.spatialIndex
      .query(users)
      .cluster(PROXIMITY_RADIUS)
      .optimizeByBandwidth()
  }
}
```

---

## 🗄️ **Database Architecture**

### **📊 Schema Design**
```sql
-- Core entities schema
CREATE TABLE organizations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  slug VARCHAR(100) UNIQUE NOT NULL,
  settings JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE realms (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id UUID REFERENCES organizations(id),
  name VARCHAR(255) NOT NULL,
  description TEXT,
  map_data JSONB NOT NULL DEFAULT '{}',
  settings JSONB DEFAULT '{}',
  share_token VARCHAR(50) UNIQUE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE user_profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id),
  display_name VARCHAR(255),
  avatar_config JSONB DEFAULT '{}',
  preferences JSONB DEFAULT '{}',
  last_seen TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE organization_members (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id UUID REFERENCES organizations(id),
  user_id UUID REFERENCES user_profiles(id),
  role user_role DEFAULT 'viewer',
  joined_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(organization_id, user_id)
);

CREATE TYPE user_role AS ENUM ('viewer', 'editor', 'admin');
```

### **⚡ Performance Optimizations**
```sql
-- Spatial indexing for proximity calculations
CREATE INDEX idx_user_positions_spatial ON user_positions 
USING GiST (position);

-- Composite index for organization queries
CREATE INDEX idx_org_members_composite ON organization_members 
(organization_id, role, joined_at);

-- Partial index for active users
CREATE INDEX idx_active_users ON user_profiles (last_seen) 
WHERE last_seen > NOW() - INTERVAL '1 hour';
```

### **🔄 Real-time Subscriptions**
```typescript
// Supabase real-time subscriptions
class RealtimeManager {
  private supabase: SupabaseClient
  
  subscribeToRealmChanges(realmId: string, callback: Function) {
    return this.supabase
      .channel(`realm:${realmId}`)
      .on('postgres_changes', {
        event: '*',
        schema: 'public',
        table: 'realms',
        filter: `id=eq.${realmId}`
      }, callback)
      .subscribe()
  }
  
  subscribeToUserPresence(realmId: string, callback: Function) {
    return this.supabase
      .channel(`presence:${realmId}`)
      .on('presence', { event: 'sync' }, callback)
      .on('presence', { event: 'join' }, callback)
      .on('presence', { event: 'leave' }, callback)
      .subscribe()
  }
}
```

---

## 🔄 **Real-time Communication**

### **📡 Socket.IO Event Architecture**
```typescript
// Event-driven communication schema
interface SocketEvents {
  // User movement and presence
  'user:move': { position: Position, timestamp: number }
  'user:status': { status: UserStatus, message?: string }
  'user:join': { realmId: string, user: UserInfo }
  'user:leave': { realmId: string, userId: string }
  
  // Proximity and video chat
  'proximity:enter': { userIds: string[], groupId: string }
  'proximity:exit': { userIds: string[], groupId: string }
  'video:offer': { targetUserId: string, offer: RTCSessionDescription }
  'video:answer': { targetUserId: string, answer: RTCSessionDescription }
  'video:ice-candidate': { targetUserId: string, candidate: RTCIceCandidate }
  
  // Map editing
  'map:object:add': { object: MapObject, authorId: string }
  'map:object:update': { objectId: string, changes: Partial<MapObject> }
  'map:object:delete': { objectId: string, authorId: string }
  
  // Room management
  'room:created': { room: Room, authorId: string }
  'room:settings:update': { roomId: string, settings: RoomSettings }
}
```

### **🎯 Proximity Detection Algorithm**
```typescript
class ProximityEngine {
  private readonly INTERACTION_RADIUS = 150 // pixels
  private readonly UPDATE_INTERVAL = 100    // ms
  private spatialGrid: Map<string, Set<string>>
  
  calculateProximityGroups(users: UserPosition[]): ProximityGroup[] {
    // Spatial hashing for O(n) proximity detection
    this.updateSpatialGrid(users)
    
    const groups: ProximityGroup[] = []
    const visited = new Set<string>()
    
    for (const user of users) {
      if (visited.has(user.id)) continue
      
      const nearbyUsers = this.findNearbyUsers(user)
      if (nearbyUsers.length > 1) {
        groups.push({
          id: generateGroupId(),
          users: nearbyUsers,
          center: this.calculateCentroid(nearbyUsers),
          created: Date.now()
        })
        
        nearbyUsers.forEach(u => visited.add(u.id))
      }
    }
    
    return groups
  }
  
  private findNearbyUsers(center: UserPosition): UserPosition[] {
    const gridCells = this.getAdjacentGridCells(center.position)
    const nearby: UserPosition[] = []
    
    for (const cell of gridCells) {
      const usersInCell = this.spatialGrid.get(cell) || new Set()
      for (const userId of usersInCell) {
        const user = this.getUserPosition(userId)
        if (this.calculateDistance(center.position, user.position) <= this.INTERACTION_RADIUS) {
          nearby.push(user)
        }
      }
    }
    
    return nearby
  }
}
```

---

## 🎥 **WebRTC Architecture**

### **📹 Video Chat Implementation**
```typescript
class WebRTCManager {
  private peerConnections: Map<string, RTCPeerConnection>
  private localStream: MediaStream | null = null
  private configuration: RTCConfiguration = {
    iceServers: [
      { urls: 'stun:stun.l.google.com:19302' },
      { 
        urls: 'turn:your-turn-server.com:3478',
        username: 'username',
        credential: 'password'
      }
    ]
  }
  
  async initializeLocalStream(): Promise<MediaStream> {
    try {
      this.localStream = await navigator.mediaDevices.getUserMedia({
        video: {
          width: { ideal: 1280, max: 1920 },
          height: { ideal: 720, max: 1080 },
          frameRate: { ideal: 30, max: 60 }
        },
        audio: {
          echoCancellation: true,
          noiseSuppression: true,
          autoGainControl: true
        }
      })
      
      return this.localStream
    } catch (error) {
      throw new Error(`Failed to access media devices: ${error.message}`)
    }
  }
  
  async createPeerConnection(userId: string): Promise<RTCPeerConnection> {
    const pc = new RTCPeerConnection(this.configuration)
    
    // Add local stream tracks
    if (this.localStream) {
      this.localStream.getTracks().forEach(track => {
        pc.addTrack(track, this.localStream!)
      })
    }
    
    // Handle ICE candidates
    pc.onicecandidate = (event) => {
      if (event.candidate) {
        this.socketManager.emit('video:ice-candidate', {
          targetUserId: userId,
          candidate: event.candidate
        })
      }
    }
    
    // Handle remote stream
    pc.ontrack = (event) => {
      const remoteVideo = document.getElementById(`video-${userId}`) as HTMLVideoElement
      if (remoteVideo) {
        remoteVideo.srcObject = event.streams[0]
      }
    }
    
    this.peerConnections.set(userId, pc)
    return pc
  }
}
```

### **🔧 Adaptive Quality Control**
```typescript
class QualityController {
  private currentBitrate: number = 1000000 // 1 Mbps initial
  private targetLatency: number = 50       // 50ms target
  
  async adjustQuality(stats: RTCStatsReport) {
    const videoStats = this.extractVideoStats(stats)
    
    if (videoStats.packetsLost > 0.02) { // >2% packet loss
      await this.reduceQuality()
    } else if (videoStats.rtt > this.targetLatency) {
      await this.reduceFrameRate()
    } else if (videoStats.quality === 'excellent') {
      await this.increaseQuality()
    }
  }
  
  private async reduceQuality() {
    const sender = this.getCurrentVideoSender()
    const params = sender.getParameters()
    
    if (params.encodings[0]) {
      params.encodings[0].maxBitrate = Math.max(
        this.currentBitrate * 0.8,
        200000 // Minimum 200 Kbps
      )
      
      await sender.setParameters(params)
      this.currentBitrate = params.encodings[0].maxBitrate
    }
  }
}
```

---

## 🔒 **Security Architecture**

### **🛡️ Security Layers**
```typescript
// Multi-layer security implementation
class SecurityManager {
  
  // 1. Authentication Layer
  async validateJWT(token: string): Promise<User | null> {
    try {
      const { data: user } = await this.supabase.auth.getUser(token)
      return user?.user || null
    } catch (error) {
      this.logger.warn('JWT validation failed', { error })
      return null
    }
  }
  
  // 2. Authorization Layer
  async checkPermission(userId: string, resource: string, action: string): Promise<boolean> {
    const userRoles = await this.getUserRoles(userId)
    const requiredPermissions = this.getRequiredPermissions(resource, action)
    
    return requiredPermissions.some(permission => 
      userRoles.includes(permission)
    )
  }
  
  // 3. Input Validation Layer
  validateRealmData(data: unknown): RealmData {
    const schema = z.object({
      name: z.string().min(1).max(100),
      description: z.string().max(500).optional(),
      mapData: z.object({
        width: z.number().min(100).max(5000),
        height: z.number().min(100).max(5000),
        objects: z.array(mapObjectSchema).max(1000)
      })
    })
    
    return schema.parse(data)
  }
  
  // 4. Rate Limiting Layer
  async checkRateLimit(userId: string, action: string): Promise<boolean> {
    const key = `rate_limit:${userId}:${action}`
    const current = await this.redis.incr(key)
    
    if (current === 1) {
      await this.redis.expire(key, 60) // 1 minute window
    }
    
    const limit = this.getRateLimit(action)
    return current <= limit
  }
}
```

### **🔐 Data Encryption**
```typescript
// End-to-end encryption for sensitive data
class EncryptionService {
  private algorithm = 'aes-256-gcm'
  
  encrypt(data: string, key: Buffer): EncryptedData {
    const iv = crypto.randomBytes(16)
    const cipher = crypto.createCipher(this.algorithm, key, iv)
    
    let encrypted = cipher.update(data, 'utf8', 'hex')
    encrypted += cipher.final('hex')
    
    const authTag = cipher.getAuthTag()
    
    return {
      data: encrypted,
      iv: iv.toString('hex'),
      authTag: authTag.toString('hex')
    }
  }
  
  decrypt(encryptedData: EncryptedData, key: Buffer): string {
    const decipher = crypto.createDecipher(
      this.algorithm, 
      key, 
      Buffer.from(encryptedData.iv, 'hex')
    )
    
    decipher.setAuthTag(Buffer.from(encryptedData.authTag, 'hex'))
    
    let decrypted = decipher.update(encryptedData.data, 'hex', 'utf8')
    decrypted += decipher.final('utf8')
    
    return decrypted
  }
}
```

---

## 📊 **Monitoring & Observability**

### **📈 Metrics Collection**
```typescript
// Comprehensive monitoring setup
class MonitoringService {
  private prometheus = new promClient.Registry()
  
  constructor() {
    this.setupMetrics()
    this.setupHealthChecks()
  }
  
  private setupMetrics() {
    // Business Metrics
    this.activeUsers = new promClient.Gauge({
      name: 'roledesk_active_users_total',
      help: 'Number of currently active users',
      labelNames: ['realm_id', 'organization_id']
    })
    
    this.videoChatDuration = new promClient.Histogram({
      name: 'roledesk_video_chat_duration_seconds',
      help: 'Duration of video chat sessions',
      buckets: [30, 60, 300, 600, 1800, 3600] // 30s to 1h
    })
    
    // Technical Metrics
    this.socketConnections = new promClient.Gauge({
      name: 'roledesk_socket_connections_total',
      help: 'Number of active WebSocket connections'
    })
    
    this.proximityCalculations = new promClient.Counter({
      name: 'roledesk_proximity_calculations_total',
      help: 'Number of proximity calculations performed'
    })
  }
  
  recordUserJoin(realmId: string, organizationId: string) {
    this.activeUsers.inc({ realm_id: realmId, organization_id: organizationId })
  }
  
  recordVideoChatEnd(duration: number) {
    this.videoChatDuration.observe(duration)
  }
}
```

### **🔍 Distributed Tracing**
```typescript
// OpenTelemetry integration
import { trace, SpanStatusCode } from '@opentelemetry/api'

class TracingService {
  private tracer = trace.getTracer('roledesk-backend')
  
  async traceProximityCalculation(users: User[]) {
    const span = this.tracer.startSpan('proximity.calculate')
    
    try {
      span.setAttributes({
        'users.count': users.length,
        'calculation.type': 'spatial_grid'
      })
      
      const result = await this.proximityEngine.calculate(users)
      
      span.setAttributes({
        'groups.created': result.length,
        'calculation.duration_ms': Date.now() - span.startTime
      })
      
      span.setStatus({ code: SpanStatusCode.OK })
      return result
      
    } catch (error) {
      span.recordException(error)
      span.setStatus({ 
        code: SpanStatusCode.ERROR, 
        message: error.message 
      })
      throw error
    } finally {
      span.end()
    }
  }
}
```

---

## 🚀 **Deployment Architecture**

### **☁️ Cloud Infrastructure**
```yaml
# Docker Compose for local development
version: '3.8'
services:
  frontend:
    build: ./RoleDesk_F
    ports:
      - "3000:3000"
    environment:
      - NEXT_PUBLIC_API_URL=http://backend:5000
      - NEXT_PUBLIC_WS_URL=ws://backend:5000
    depends_on:
      - backend
  
  backend:
    build: ./RoleDesk_B
    ports:
      - "5000:5000"
    environment:
      - DATABASE_URL=postgresql://user:pass@postgres:5432/roledesk
      - REDIS_URL=redis://redis:6379
      - SUPABASE_URL=${SUPABASE_URL}
      - SUPABASE_ANON_KEY=${SUPABASE_ANON_KEY}
    depends_on:
      - postgres
      - redis
  
  postgres:
    image: postgres:15
    environment:
      - POSTGRES_DB=roledesk
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
    volumes:
      - postgres_data:/var/lib/postgresql/data
  
  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data

volumes:
  postgres_data:
  redis_data:
```

### **🔄 CI/CD Pipeline**
```yaml
# GitHub Actions workflow
name: Deploy to Production
on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: |
          cd RoleDesk_F && npm ci
          cd ../RoleDesk_B && npm ci
      
      - name: Run tests
        run: |
          cd RoleDesk_F && npm test
          cd ../RoleDesk_B && npm test
      
      - name: E2E tests
        run: |
          cd RoleDesk_F && npm run test:e2e

  deploy-frontend:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v20
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.ORG_ID }}
          vercel-project-id: ${{ secrets.PROJECT_ID }}

  deploy-backend:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Railway
        run: |
          railway login --token ${{ secrets.RAILWAY_TOKEN }}
          railway up --service backend
```

---

<div align="center">

**🏗️ Arquitectura sólida para el futuro de la colaboración**

[![Architecture Docs](https://img.shields.io/badge/📖%20Deep%20Dive-Architecture%20Docs-blue?style=for-the-badge)](#)
[![Performance Metrics](https://img.shields.io/badge/📊%20View-Performance%20Metrics-green?style=for-the-badge)](#)
[![Security Audit](https://img.shields.io/badge/🔒%20Security-Audit%20Report-red?style=for-the-badge)](#)

*Construida para escalar, diseñada para durar*

</div>
