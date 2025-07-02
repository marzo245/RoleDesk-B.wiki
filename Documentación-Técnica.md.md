# 📖 Documentación Técnica - RoleDesk

## 📋 **Guía de Navegación**

Esta página contiene documentación técnica detallada para desarrolladores que quieren contribuir al proyecto o entender su funcionamiento interno.

### **📑 Secciones Disponibles**
- **[API Reference](#-api-reference)** - Endpoints REST completos
- **[Socket.IO Events](#-socketio-events)** - Eventos en tiempo real
- **[Database Schema](#️-database-schema)** - Estructura de datos
- **[Component Library](#-component-library)** - Componentes React
- **[Coding Standards](#-coding-standards)** - Estándares de código
- **[Performance Guidelines](#-performance-guidelines)** - Optimizaciones
- **[Security Practices](#️-security-practices)** - Prácticas de seguridad

---

## 🔌 **API Reference**

### **🔐 Authentication Endpoints**

#### **POST /api/auth/login**
Iniciar sesión con credenciales de Google OAuth.

```typescript
interface LoginRequest {
  code: string          // OAuth authorization code
  redirectUri: string   // OAuth redirect URI
}

interface LoginResponse {
  user: {
    id: string
    email: string
    displayName: string
    avatar: string
  }
  accessToken: string
  refreshToken: string
  expiresIn: number
}
```

**Ejemplo de uso:**
```javascript
const response = await fetch('/api/auth/login', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    code: 'oauth_code_from_google',
    redirectUri: 'http://localhost:3000/auth/callback'
  })
})

const { user, accessToken } = await response.json()
```

#### **POST /api/auth/refresh**
Renovar token de acceso usando refresh token.

```typescript
interface RefreshRequest {
  refreshToken: string
}

interface RefreshResponse {
  accessToken: string
  expiresIn: number
}
```

#### **POST /api/auth/logout**
Cerrar sesión del usuario actual.

```typescript
// Headers requeridos: Authorization: Bearer <token>
interface LogoutResponse {
  message: string
  success: boolean
}
```

### **🏢 Organization Endpoints**

#### **GET /api/organizations**
Obtener organizaciones del usuario actual.

```typescript
interface Organization {
  id: string
  name: string
  slug: string
  role: 'viewer' | 'editor' | 'admin'
  memberCount: number
  realmsCount: number
  createdAt: string
  settings: {
    allowGuestAccess: boolean
    maxMembersPerRealm: number
    videoQuality: 'low' | 'medium' | 'high'
  }
}

interface OrganizationsResponse {
  organizations: Organization[]
  total: number
}
```

#### **POST /api/organizations**
Crear nueva organización.

```typescript
interface CreateOrganizationRequest {
  name: string
  slug: string
  description?: string
  settings?: Partial<Organization['settings']>
}

interface CreateOrganizationResponse {
  organization: Organization
  inviteLink: string
}
```

#### **GET /api/organizations/:id/members**
Obtener miembros de una organización.

```typescript
interface OrganizationMember {
  id: string
  userId: string
  displayName: string
  email: string
  avatar: string
  role: 'viewer' | 'editor' | 'admin'
  joinedAt: string
  lastSeen: string
  isOnline: boolean
}

interface MembersResponse {
  members: OrganizationMember[]
  total: number
  pagination: {
    page: number
    limit: number
    totalPages: number
  }
}
```

### **🗺️ Realm Endpoints**

#### **GET /api/realms**
Obtener realms accesibles para el usuario.

```typescript
interface Realm {
  id: string
  name: string
  description: string
  organizationId: string
  organizationName: string
  thumbnail: string
  playerCount: number
  maxPlayers: number
  isPublic: boolean
  shareToken?: string
  mapData: {
    width: number
    height: number
    background: string
    objects: MapObject[]
  }
  permissions: {
    canEdit: boolean
    canInvite: boolean
    canManage: boolean
  }
  createdAt: string
  updatedAt: string
}

interface RealmsResponse {
  realms: Realm[]
  total: number
}
```

#### **POST /api/realms**
Crear nuevo realm.

```typescript
interface CreateRealmRequest {
  name: string
  description?: string
  organizationId: string
  template?: 'office' | 'classroom' | 'coworking' | 'custom'
  isPublic?: boolean
  maxPlayers?: number
}

interface CreateRealmResponse {
  realm: Realm
  shareLink: string
}
```

#### **PUT /api/realms/:id/map**
Actualizar mapa del realm.

```typescript
interface UpdateMapRequest {
  mapData: {
    width: number
    height: number
    background: string
    objects: MapObject[]
  }
  version: number  // Para control de versiones
}

interface MapObject {
  id: string
  type: 'wall' | 'floor' | 'furniture' | 'decoration'
  position: { x: number, y: number }
  size: { width: number, height: number }
  rotation: number
  sprite: string
  properties: Record<string, any>
  collision: boolean
  zIndex: number
}
```

### **👤 User Endpoints**

#### **GET /api/users/profile**
Obtener perfil del usuario actual.

```typescript
interface UserProfile {
  id: string
  email: string
  displayName: string
  avatar: string
  preferences: {
    theme: 'light' | 'dark' | 'auto'
    language: string
    notifications: {
      proximity: boolean
      mentions: boolean
      invitations: boolean
    }
    video: {
      defaultQuality: 'low' | 'medium' | 'high'
      autoActivation: boolean
      backgroundBlur: boolean
    }
  }
  stats: {
    totalSessions: number
    totalMinutes: number
    realmsCreated: number
    collaborations: number
  }
}
```

#### **PUT /api/users/profile**
Actualizar perfil del usuario.

```typescript
interface UpdateProfileRequest {
  displayName?: string
  avatar?: string
  preferences?: Partial<UserProfile['preferences']>
}
```

---

## 📡 **Socket.IO Events**

### **🔌 Connection Events**

#### **Client → Server Events**

```typescript
interface ClientToServerEvents {
  // User presence
  'user:join-realm': (data: { realmId: string, position?: Position }) => void
  'user:leave-realm': (data: { realmId: string }) => void
  'user:move': (data: { position: Position, timestamp: number }) => void
  'user:status-change': (data: { status: UserStatus, message?: string }) => void
  
  // Video chat
  'video:join-group': (data: { groupId: string }) => void
  'video:leave-group': (data: { groupId: string }) => void
  'video:offer': (data: { targetUserId: string, offer: RTCSessionDescription }) => void
  'video:answer': (data: { targetUserId: string, answer: RTCSessionDescription }) => void
  'video:ice-candidate': (data: { targetUserId: string, candidate: RTCIceCandidate }) => void
  
  // Map editing
  'map:start-editing': (data: { realmId: string }) => void
  'map:stop-editing': (data: { realmId: string }) => void
  'map:object:add': (data: { realmId: string, object: MapObject }) => void
  'map:object:update': (data: { realmId: string, objectId: string, changes: Partial<MapObject> }) => void
  'map:object:delete': (data: { realmId: string, objectId: string }) => void
  
  // Chat
  'chat:message': (data: { realmId: string, message: string, type: 'text' | 'system' }) => void
  'chat:typing': (data: { realmId: string, isTyping: boolean }) => void
}
```

#### **Server → Client Events**

```typescript
interface ServerToClientEvents {
  // User presence
  'user:joined': (data: { user: UserPresence, realm: RealmInfo }) => void
  'user:left': (data: { userId: string, realm: RealmInfo }) => void
  'user:moved': (data: { userId: string, position: Position, timestamp: number }) => void
  'user:status-changed': (data: { userId: string, status: UserStatus, message?: string }) => void
  'users:list': (data: { users: UserPresence[] }) => void
  
  // Proximity
  'proximity:group-formed': (data: { groupId: string, userIds: string[] }) => void
  'proximity:group-dissolved': (data: { groupId: string }) => void
  'proximity:user-entered': (data: { groupId: string, userId: string }) => void
  'proximity:user-left': (data: { groupId: string, userId: string }) => void
  
  // Video chat
  'video:group-created': (data: { groupId: string, users: string[] }) => void
  'video:offer-received': (data: { fromUserId: string, offer: RTCSessionDescription }) => void
  'video:answer-received': (data: { fromUserId: string, answer: RTCSessionDescription }) => void
  'video:ice-candidate-received': (data: { fromUserId: string, candidate: RTCIceCandidate }) => void
  
  // Map editing
  'map:editor-joined': (data: { userId: string, userName: string }) => void
  'map:editor-left': (data: { userId: string }) => void
  'map:object:added': (data: { object: MapObject, authorId: string }) => void
  'map:object:updated': (data: { objectId: string, changes: Partial<MapObject>, authorId: string }) => void
  'map:object:deleted': (data: { objectId: string, authorId: string }) => void
  
  // System
  'error': (data: { code: string, message: string, details?: any }) => void
  'notification': (data: { type: 'info' | 'warning' | 'error', message: string }) => void
}
```

### **🎯 Event Usage Examples**

#### **User Movement Handling**
```typescript
// Cliente enviando movimiento
socket.emit('user:move', {
  position: { x: 300, y: 200 },
  timestamp: Date.now()
})

// Cliente recibiendo movimiento de otros
socket.on('user:moved', (data) => {
  const { userId, position, timestamp } = data
  updateUserPosition(userId, position, timestamp)
})
```

#### **Proximity Video Chat Flow**
```typescript
// Cliente detecta proximidad y envía oferta
socket.on('proximity:user-entered', async ({ groupId, userId }) => {
  const offer = await createWebRTCOffer()
  socket.emit('video:offer', {
    targetUserId: userId,
    offer: offer
  })
})

// Cliente recibe oferta y responde
socket.on('video:offer-received', async ({ fromUserId, offer }) => {
  const answer = await createWebRTCAnswer(offer)
  socket.emit('video:answer', {
    targetUserId: fromUserId,
    answer: answer
  })
})
```

---

## 🗄️ **Database Schema**

### **📊 Core Tables**

#### **Organizations Table**
```sql
CREATE TABLE organizations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  slug VARCHAR(100) UNIQUE NOT NULL,
  description TEXT,
  settings JSONB DEFAULT '{
    "allowGuestAccess": false,
    "maxMembersPerRealm": 50,
    "videoQuality": "medium",
    "autoSaveInterval": 30,
    "theme": {
      "primaryColor": "#3B82F6",
      "secondaryColor": "#1E40AF"
    }
  }',
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  
  CONSTRAINT valid_slug CHECK (slug ~ '^[a-z0-9-]+$'),
  CONSTRAINT min_name_length CHECK (LENGTH(name) >= 2)
);

-- Indexes
CREATE INDEX idx_organizations_slug ON organizations(slug);
CREATE INDEX idx_organizations_created_at ON organizations(created_at DESC);
```

#### **Realms Table**
```sql
CREATE TABLE realms (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  share_token VARCHAR(50) UNIQUE DEFAULT encode(gen_random_bytes(32), 'hex'),
  is_public BOOLEAN DEFAULT false,
  max_players INTEGER DEFAULT 50,
  map_data JSONB NOT NULL DEFAULT '{
    "width": 1920,
    "height": 1080,
    "background": "#f0f0f0",
    "objects": [],
    "version": 1
  }',
  settings JSONB DEFAULT '{
    "proximityRadius": 150,
    "videoAutoActivation": true,
    "chatEnabled": true,
    "screenShareEnabled": true
  }',
  thumbnail VARCHAR(255),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  
  CONSTRAINT min_map_size CHECK (
    (map_data->>'width')::int >= 800 AND 
    (map_data->>'height')::int >= 600
  ),
  CONSTRAINT max_players_limit CHECK (max_players BETWEEN 1 AND 100)
);

-- Indexes
CREATE INDEX idx_realms_organization_id ON realms(organization_id);
CREATE INDEX idx_realms_share_token ON realms(share_token) WHERE share_token IS NOT NULL;
CREATE INDEX idx_realms_public ON realms(is_public) WHERE is_public = true;
CREATE INDEX idx_realms_updated_at ON realms(updated_at DESC);

-- GIN index for map_data JSONB queries
CREATE INDEX idx_realms_map_data ON realms USING GIN(map_data);
```

#### **User Profiles Table**
```sql
CREATE TABLE user_profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  display_name VARCHAR(255),
  avatar_url VARCHAR(500),
  avatar_config JSONB DEFAULT '{
    "hair": "brown",
    "skin": "light",
    "outfit": "casual",
    "accessories": []
  }',
  preferences JSONB DEFAULT '{
    "theme": "auto",
    "language": "en",
    "notifications": {
      "proximity": true,
      "mentions": true,
      "invitations": true,
      "email": false
    },
    "video": {
      "defaultQuality": "medium",
      "autoActivation": true,
      "backgroundBlur": true,
      "micAutoMute": false
    },
    "privacy": {
      "showOnlineStatus": true,
      "allowDirectMessages": true
    }
  }',
  stats JSONB DEFAULT '{
    "totalSessions": 0,
    "totalMinutes": 0,
    "realmsCreated": 0,
    "collaborations": 0,
    "videoMinutes": 0
  }',
  last_seen TIMESTAMPTZ DEFAULT NOW(),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  
  CONSTRAINT valid_display_name CHECK (
    display_name IS NULL OR LENGTH(TRIM(display_name)) >= 2
  )
);

-- Indexes
CREATE INDEX idx_user_profiles_display_name ON user_profiles(display_name);
CREATE INDEX idx_user_profiles_last_seen ON user_profiles(last_seen DESC);
CREATE INDEX idx_user_profiles_stats ON user_profiles USING GIN(stats);
```

#### **Organization Members Table**
```sql
CREATE TYPE user_role AS ENUM ('viewer', 'editor', 'admin');

CREATE TABLE organization_members (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES user_profiles(id) ON DELETE CASCADE,
  role user_role NOT NULL DEFAULT 'viewer',
  invited_by UUID REFERENCES user_profiles(id),
  joined_at TIMESTAMPTZ DEFAULT NOW(),
  
  UNIQUE(organization_id, user_id)
);

-- Indexes
CREATE INDEX idx_org_members_organization_id ON organization_members(organization_id);
CREATE INDEX idx_org_members_user_id ON organization_members(user_id);
CREATE INDEX idx_org_members_role ON organization_members(role);
CREATE INDEX idx_org_members_joined_at ON organization_members(joined_at DESC);
```

### **📈 Analytics Tables**

#### **User Sessions Table**
```sql
CREATE TABLE user_sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES user_profiles(id) ON DELETE CASCADE,
  realm_id UUID REFERENCES realms(id) ON DELETE SET NULL,
  organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  started_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  ended_at TIMESTAMPTZ,
  duration_minutes INTEGER GENERATED ALWAYS AS (
    CASE 
      WHEN ended_at IS NOT NULL THEN 
        EXTRACT(EPOCH FROM (ended_at - started_at)) / 60
      ELSE NULL 
    END
  ) STORED,
  activities JSONB DEFAULT '[]',
  device_info JSONB DEFAULT '{}',
  ip_address INET,
  user_agent TEXT
);

-- Indexes
CREATE INDEX idx_sessions_user_id ON user_sessions(user_id);
CREATE INDEX idx_sessions_realm_id ON user_sessions(realm_id) WHERE realm_id IS NOT NULL;
CREATE INDEX idx_sessions_started_at ON user_sessions(started_at DESC);
CREATE INDEX idx_sessions_duration ON user_sessions(duration_minutes) WHERE ended_at IS NOT NULL;
```

### **🔄 Database Functions**

#### **Update User Stats Function**
```sql
CREATE OR REPLACE FUNCTION update_user_stats()
RETURNS TRIGGER AS $$
BEGIN
  -- Update stats when session ends
  IF TG_OP = 'UPDATE' AND OLD.ended_at IS NULL AND NEW.ended_at IS NOT NULL THEN
    UPDATE user_profiles 
    SET 
      stats = jsonb_set(
        jsonb_set(
          jsonb_set(
            stats,
            '{totalSessions}',
            ((stats->>'totalSessions')::int + 1)::text::jsonb
          ),
          '{totalMinutes}',
          ((stats->>'totalMinutes')::int + NEW.duration_minutes)::text::jsonb
        ),
        '{lastSession}',
        to_jsonb(NEW.ended_at)
      ),
      last_seen = NEW.ended_at
    WHERE id = NEW.user_id;
  END IF;
  
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_user_stats
  AFTER UPDATE ON user_sessions
  FOR EACH ROW
  EXECUTE FUNCTION update_user_stats();
```

---

## 🎨 **Component Library**

### **🧩 Core Components**

#### **UserAvatar Component**
```typescript
interface UserAvatarProps {
  user: {
    id: string
    displayName: string
    avatar?: string
    status: 'online' | 'away' | 'busy' | 'offline'
  }
  size?: 'sm' | 'md' | 'lg' | 'xl'
  showStatus?: boolean
  showTooltip?: boolean
  onClick?: (userId: string) => void
  className?: string
}

const UserAvatar: React.FC<UserAvatarProps> = ({
  user,
  size = 'md',
  showStatus = true,
  showTooltip = true,
  onClick,
  className
}) => {
  const sizeClasses = {
    sm: 'w-8 h-8 text-xs',
    md: 'w-12 h-12 text-sm',
    lg: 'w-16 h-16 text-base',
    xl: 'w-20 h-20 text-lg'
  }

  const statusColors = {
    online: 'bg-green-500',
    away: 'bg-yellow-500',
    busy: 'bg-red-500',
    offline: 'bg-gray-400'
  }

  return (
    <div className={cn('relative inline-block', className)}>
      <div
        className={cn(
          'rounded-full overflow-hidden border-2 border-white shadow-lg cursor-pointer transition-transform hover:scale-105',
          sizeClasses[size]
        )}
        onClick={() => onClick?.(user.id)}
      >
        {user.avatar ? (
          <img
            src={user.avatar}
            alt={user.displayName}
            className="w-full h-full object-cover"
          />
        ) : (
          <div className="w-full h-full bg-gradient-to-br from-blue-400 to-purple-500 flex items-center justify-center text-white font-semibold">
            {user.displayName?.charAt(0).toUpperCase() || '?'}
          </div>
        )}
      </div>
      
      {showStatus && (
        <div
          className={cn(
            'absolute -bottom-0.5 -right-0.5 w-3 h-3 rounded-full border-2 border-white',
            statusColors[user.status]
          )}
        />
      )}
      
      {showTooltip && (
        <Tooltip content={`${user.displayName} (${user.status})`} />
      )}
    </div>
  )
}
```

#### **RealmCard Component**
```typescript
interface RealmCardProps {
  realm: {
    id: string
    name: string
    description?: string
    thumbnail?: string
    playerCount: number
    maxPlayers: number
    isPublic: boolean
    organizationName: string
  }
  userRole: 'viewer' | 'editor' | 'admin'
  onJoin: (realmId: string) => void
  onEdit?: (realmId: string) => void
  onManage?: (realmId: string) => void
  onDelete?: (realmId: string) => void
}

const RealmCard: React.FC<RealmCardProps> = ({
  realm,
  userRole,
  onJoin,
  onEdit,
  onManage,
  onDelete
}) => {
  const canEdit = userRole === 'editor' || userRole === 'admin'
  const canManage = userRole === 'admin'

  return (
    <Card className="overflow-hidden hover:shadow-lg transition-shadow">
      <div className="relative">
        <div className="aspect-video bg-gradient-to-br from-blue-100 to-purple-100 flex items-center justify-center">
          {realm.thumbnail ? (
            <img
              src={realm.thumbnail}
              alt={realm.name}
              className="w-full h-full object-cover"
            />
          ) : (
            <div className="text-gray-400">
              <MapIcon className="w-12 h-12" />
            </div>
          )}
        </div>
        
        {/* Player count indicator */}
        <div className="absolute top-2 left-2 bg-black/70 text-white px-2 py-1 rounded-full text-xs flex items-center gap-1">
          <div className="w-2 h-2 bg-green-500 rounded-full" />
          {realm.playerCount}/{realm.maxPlayers}
        </div>
        
        {/* Public indicator */}
        {realm.isPublic && (
          <div className="absolute top-2 right-2 bg-blue-500 text-white px-2 py-1 rounded-full text-xs">
            Public
          </div>
        )}
      </div>
      
      <CardContent className="p-4">
        <div className="flex justify-between items-start mb-2">
          <div>
            <h3 className="font-semibold text-lg">{realm.name}</h3>
            <p className="text-sm text-gray-600">{realm.organizationName}</p>
          </div>
          
          <DropdownMenu>
            <DropdownMenuTrigger asChild>
              <Button variant="ghost" size="sm">
                <MoreVerticalIcon className="w-4 h-4" />
              </Button>
            </DropdownMenuTrigger>
            <DropdownMenuContent align="end">
              <DropdownMenuItem onClick={() => onJoin(realm.id)}>
                <PlayIcon className="w-4 h-4 mr-2" />
                Join Realm
              </DropdownMenuItem>
              
              {canEdit && (
                <DropdownMenuItem onClick={() => onEdit?.(realm.id)}>
                  <EditIcon className="w-4 h-4 mr-2" />
                  Edit Map
                </DropdownMenuItem>
              )}
              
              {canManage && (
                <>
                  <DropdownMenuItem onClick={() => onManage?.(realm.id)}>
                    <SettingsIcon className="w-4 h-4 mr-2" />
                    Manage
                  </DropdownMenuItem>
                  <DropdownMenuSeparator />
                  <DropdownMenuItem 
                    onClick={() => onDelete?.(realm.id)}
                    className="text-red-600"
                  >
                    <TrashIcon className="w-4 h-4 mr-2" />
                    Delete
                  </DropdownMenuItem>
                </>
              )}
            </DropdownMenuContent>
          </DropdownMenu>
        </div>
        
        {realm.description && (
          <p className="text-sm text-gray-700 mb-3 line-clamp-2">
            {realm.description}
          </p>
        )}
        
        <Button 
          onClick={() => onJoin(realm.id)}
          className="w-full"
          size="sm"
        >
          Join Realm
        </Button>
      </CardContent>
    </Card>
  )
}
```

---

## 📏 **Coding Standards**

### **💡 General Principles**
- **Clean Code**: Código limpio, legible y autodocumentado
- **DRY**: Don't Repeat Yourself - evitar duplicación
- **SOLID**: Principios de diseño orientado a objetos
- **Convention over Configuration**: Seguir convenciones establecidas

### **📝 TypeScript Guidelines**

#### **Type Definitions**
```typescript
// ✅ Good: Descriptive interface names
interface UserPresence {
  userId: string
  position: Position
  status: UserStatus
  lastUpdate: number
}

// ❌ Bad: Generic names
interface Data {
  id: string
  x: number
  y: number
  s: string
}

// ✅ Good: Use union types for controlled values
type UserStatus = 'online' | 'away' | 'busy' | 'offline'

// ❌ Bad: Use string for controlled values
interface User {
  status: string  // Could be anything
}

// ✅ Good: Use generics for reusable types
interface ApiResponse<T> {
  data: T
  success: boolean
  message?: string
  pagination?: {
    page: number
    limit: number
    total: number
  }
}
```

#### **Function Signatures**
```typescript
// ✅ Good: Clear parameter types and return type
async function calculateProximityGroups(
  users: UserPosition[],
  radius: number = 150
): Promise<ProximityGroup[]> {
  // Implementation
}

// ❌ Bad: Unclear types
async function calculate(data: any): Promise<any> {
  // Implementation
}

// ✅ Good: Use object parameters for complex functions
interface CreateRealmOptions {
  name: string
  organizationId: string
  template?: RealmTemplate
  maxPlayers?: number
  isPublic?: boolean
}

async function createRealm(options: CreateRealmOptions): Promise<Realm> {
  // Implementation
}
```

### **⚛️ React Guidelines**

#### **Component Structure**
```typescript
// ✅ Good: Well-structured component
interface VideoCallProps {
  participants: User[]
  isActive: boolean
  onLeave: () => void
  onToggleMute: () => void
  className?: string
}

const VideoCall: React.FC<VideoCallProps> = ({
  participants,
  isActive,
  onLeave,
  onToggleMute,
  className
}) => {
  // Hooks at the top
  const [isMuted, setIsMuted] = useState(false)
  const [isVideoEnabled, setIsVideoEnabled] = useState(true)
  
  // Effect hooks
  useEffect(() => {
    if (!isActive) {
      setIsMuted(false)
      setIsVideoEnabled(true)
    }
  }, [isActive])
  
  // Event handlers
  const handleMuteToggle = useCallback(() => {
    setIsMuted(!isMuted)
    onToggleMute()
  }, [isMuted, onToggleMute])
  
  // Early returns
  if (!isActive) {
    return null
  }
  
  // Main render
  return (
    <div className={cn('video-call-container', className)}>
      {/* Component JSX */}
    </div>
  )
}

export default VideoCall
```

#### **Custom Hooks**
```typescript
// ✅ Good: Reusable custom hook
interface UseWebRTCOptions {
  autoConnect?: boolean
  iceServers?: RTCIceServer[]
  onConnectionChange?: (state: RTCPeerConnectionState) => void
}

function useWebRTC(options: UseWebRTCOptions = {}) {
  const [localStream, setLocalStream] = useState<MediaStream | null>(null)
  const [remoteStreams, setRemoteStreams] = useState<Map<string, MediaStream>>(new Map())
  const [connectionState, setConnectionState] = useState<RTCPeerConnectionState>('new')
  
  const initializeLocalStream = useCallback(async () => {
    try {
      const stream = await navigator.mediaDevices.getUserMedia({
        video: true,
        audio: true
      })
      setLocalStream(stream)
      return stream
    } catch (error) {
      console.error('Failed to get user media:', error)
      throw error
    }
  }, [])
  
  const createPeerConnection = useCallback((userId: string) => {
    // Implementation
  }, [])
  
  return {
    localStream,
    remoteStreams,
    connectionState,
    initializeLocalStream,
    createPeerConnection
  }
}
```

### **🎨 CSS/Styling Guidelines**

#### **Tailwind CSS Classes**
```typescript
// ✅ Good: Organized class names
const classes = cn(
  // Layout
  'flex items-center justify-between',
  // Spacing
  'px-4 py-2 gap-3',
  // Appearance
  'bg-white rounded-lg shadow-md',
  // States
  'hover:shadow-lg transition-shadow',
  // Responsive
  'md:px-6 lg:py-3',
  // Conditional
  isActive && 'bg-blue-50 border-blue-200',
  className
)

// ❌ Bad: Unorganized classes
const classes = 'flex bg-white px-4 hover:shadow-lg md:px-6 items-center rounded-lg py-2 shadow-md transition-shadow justify-between gap-3 lg:py-3'
```

### **📊 Performance Guidelines**

#### **React Performance**
```typescript
// ✅ Good: Memoized expensive calculations
const ProximityIndicator: React.FC<Props> = ({ users, currentUser }) => {
  const nearbyUsers = useMemo(() => {
    return users.filter(user => 
      calculateDistance(currentUser.position, user.position) < PROXIMITY_RADIUS
    )
  }, [users, currentUser.position])
  
  const handleUserClick = useCallback((userId: string) => {
    // Handler implementation
  }, [])
  
  return (
    <div>
      {nearbyUsers.map(user => (
        <UserAvatar
          key={user.id}
          user={user}
          onClick={handleUserClick}
        />
      ))}
    </div>
  )
}

// ✅ Good: Memoized component for expensive renders
const MemoizedPixiCanvas = React.memo(PixiCanvas, (prevProps, nextProps) => {
  return (
    prevProps.width === nextProps.width &&
    prevProps.height === nextProps.height &&
    prevProps.objects.length === nextProps.objects.length
  )
})
```

#### **Bundle Size Optimization**
```typescript
// ✅ Good: Dynamic imports for large components
const MapEditor = lazy(() => import('./MapEditor'))
const VideoChat = lazy(() => import('./VideoChat'))

// ✅ Good: Tree shaking friendly imports
import { debounce } from 'lodash-es'
import { format } from 'date-fns/format'

// ❌ Bad: Imports entire library
import _ from 'lodash'
import * as dateFns from 'date-fns'
```

---

## 🛡️ **Security Practices**

### **🔐 Authentication Security**

#### **JWT Token Handling**
```typescript
// ✅ Good: Secure token storage and validation
class AuthService {
  private static readonly TOKEN_KEY = 'roledesk_token'
  private static readonly REFRESH_KEY = 'roledesk_refresh'
  
  static getToken(): string | null {
    // Use httpOnly cookies in production
    if (typeof window === 'undefined') return null
    return localStorage.getItem(this.TOKEN_KEY)
  }
  
  static setToken(token: string, refreshToken: string): void {
    // Set with expiration
    localStorage.setItem(this.TOKEN_KEY, token)
    localStorage.setItem(this.REFRESH_KEY, refreshToken)
    
    // Set automatic refresh
    this.scheduleTokenRefresh(token)
  }
  
  static async validateToken(token: string): Promise<boolean> {
    try {
      const payload = JSON.parse(atob(token.split('.')[1]))
      return payload.exp * 1000 > Date.now()
    } catch {
      return false
    }
  }
  
  private static scheduleTokenRefresh(token: string): void {
    const payload = JSON.parse(atob(token.split('.')[1]))
    const expiresIn = (payload.exp * 1000) - Date.now()
    const refreshTime = Math.max(expiresIn - 60000, 30000) // 1 min before expiry
    
    setTimeout(() => {
      this.refreshToken()
    }, refreshTime)
  }
}
```

#### **Input Validation**
```typescript
// ✅ Good: Comprehensive input validation
import { z } from 'zod'

const createRealmSchema = z.object({
  name: z.string()
    .min(2, 'Name must be at least 2 characters')
    .max(100, 'Name must be less than 100 characters')
    .regex(/^[a-zA-Z0-9\s-]+$/, 'Name contains invalid characters'),
  
  description: z.string()
    .max(500, 'Description must be less than 500 characters')
    .optional(),
    
  organizationId: z.string().uuid('Invalid organization ID'),
  
  maxPlayers: z.number()
    .int('Max players must be an integer')
    .min(1, 'Must allow at least 1 player')
    .max(100, 'Cannot exceed 100 players')
    .default(50),
    
  mapData: z.object({
    width: z.number().min(800).max(5000),
    height: z.number().min(600).max(5000),
    objects: z.array(mapObjectSchema).max(1000)
  })
})

// Usage in API endpoint
export async function POST(request: Request) {
  try {
    const body = await request.json()
    const validatedData = createRealmSchema.parse(body)
    
    // Process validated data
    const realm = await createRealm(validatedData)
    return Response.json({ realm })
    
  } catch (error) {
    if (error instanceof z.ZodError) {
      return Response.json(
        { error: 'Validation failed', details: error.errors },
        { status: 400 }
      )
    }
    
    return Response.json(
      { error: 'Internal server error' },
      { status: 500 }
    )
  }
}
```

### **🔒 Data Protection**

#### **SQL Injection Prevention**
```typescript
// ✅ Good: Using parameterized queries
async function getUserRealms(userId: string, organizationId: string): Promise<Realm[]> {
  const { data, error } = await supabase
    .from('realms')
    .select(`
      id,
      name,
      description,
      player_count,
      organizations!inner(id, name)
    `)
    .eq('organization_id', organizationId)
    .in('id', 
      supabase
        .from('organization_members')
        .select('organization_id')
        .eq('user_id', userId)
    )
  
  if (error) throw error
  return data
}

// ❌ Bad: String concatenation (vulnerable to SQL injection)
async function badQuery(userId: string) {
  const query = `SELECT * FROM realms WHERE user_id = '${userId}'`
  // Never do this!
}
```

#### **XSS Prevention**
```typescript
// ✅ Good: Sanitize user input
import DOMPurify from 'dompurify'

function sanitizeUserInput(input: string): string {
  return DOMPurify.sanitize(input, {
    ALLOWED_TAGS: ['b', 'i', 'em', 'strong'],
    ALLOWED_ATTR: []
  })
}

// ✅ Good: Use React's built-in XSS protection
const ChatMessage: React.FC<{ message: string }> = ({ message }) => {
  // React automatically escapes content
  return <div>{message}</div>
  
  // For HTML content, sanitize first
  const sanitizedContent = sanitizeUserInput(message)
  return <div dangerouslySetInnerHTML={{ __html: sanitizedContent }} />
}
```

---

<div align="center">

**📖 Documentación viva que evoluciona con el proyecto**

[![API Docs](https://img.shields.io/badge/📚%20API-Documentation-blue?style=for-the-badge)](http://localhost:5000/docs)
[![Component Library](https://img.shields.io/badge/🎨%20Component-Library-purple?style=for-the-badge)](http://localhost:6006)
[![Code Standards](https://img.shields.io/badge/📏%20Code-Standards-green?style=for-the-badge)](#)

*Mantenemos esta documentación actualizada con cada commit*

</div>
