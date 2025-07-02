# 🚀 Instalación y Configuración - RoleDesk

## 📋 **Requisitos del Sistema**

### **💻 Requisitos de Desarrollo**
- **Node.js**: 18.0+ (LTS recomendado)
- **npm**: 9.0+ o **pnpm**: 8.0+
- **Git**: 2.30+
- **Cuenta de Supabase**: Para base de datos y autenticación
- **Cuenta de Google**: Para OAuth (opcional)

### **🌐 Navegadores Soportados**
- **Chrome**: 100+
- **Firefox**: 100+
- **Safari**: 15+
- **Edge**: 100+

### **📱 Dispositivos Móviles**
- **iOS**: 15.0+
- **Android**: 10.0+ (API nivel 29+)


## 🏗️ **Instalación Manual Paso a Paso**

### **1️⃣ Preparación del Entorno**

#### **Clone del Repositorio**
```bash
git clone https://github.com/usuario/proyecto_arsw_salareuniones.git
cd proyecto_arsw_salareuniones
```

#### **Verificar Versiones**
```bash
node --version    # Debe ser 18.0+
npm --version     # Debe ser 9.0+
git --version     # Debe ser 2.30+
```

### **2️⃣ Configuración del Backend**

#### **Instalación de Dependencias**
```bash
cd RoleDesk_B
npm install

# O usando pnpm (más rápido)
pnpm install
```

#### **Variables de Entorno**
```bash
# Crear archivo .env desde template
cp .env.example .env

# Editar variables de entorno
nano .env
```

**Contenido del archivo `.env`:**
```env
# ===== CONFIGURACIÓN BÁSICA =====
NODE_ENV=development
PORT=5000
API_VERSION=v1

# ===== SUPABASE CONFIGURATION =====
SUPABASE_URL=https://tu-proyecto.supabase.co
SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

# ===== CORS CONFIGURATION =====
FRONTEND_URL=http://localhost:3000
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:3001

# ===== FILE UPLOADS =====
MAX_FILE_SIZE=10485760  # 10MB
UPLOAD_PATH=./uploads

# ===== LOGGING =====
LOG_LEVEL=debug
LOG_FILE=./logs/app.log

# ===== WEBRTC =====
STUN_SERVER=stun:stun.l.google.com:19302
# TURN servers opcionales para producción
# TURN_SERVER_URL=turn:your-turn-server.com:3478
# TURN_USERNAME=username
# TURN_PASSWORD=password
```

#### **Setup de Base de Datos**
```bash
# Configuración con Supabase (Método principal)
# 1. Crear cuenta en https://supabase.com
# 2. Crear nuevo proyecto
# 3. Obtener URL y Keys del dashboard
# 4. Configurar variables en .env (ver sección anterior)
# 5. El schema se crea automáticamente en el primer uso

# Verificar conexión
npm run db:check
```

### **3️⃣ Configuración del Frontend**

#### **Instalación de Dependencias**
```bash
cd ../RoleDesk_F
npm install

# O usando pnpm
pnpm install
```

#### **Variables de Entorno**
```bash
# Crear archivo .env.local
cp .env.example .env.local

# Editar configuración
nano .env.local
```

**Contenido del archivo `.env.local`:**
```env
# ===== API CONFIGURATION =====
NEXT_PUBLIC_API_URL=http://localhost:5000
NEXT_PUBLIC_WS_URL=ws://localhost:5000

# ===== SUPABASE CONFIGURATION =====
NEXT_PUBLIC_SUPABASE_URL=https://tu-proyecto.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

# ===== APP CONFIGURATION =====
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_APP_NAME="RoleDesk"
NEXT_PUBLIC_APP_VERSION="1.0.0"

# ===== FEATURES FLAGS =====
NEXT_PUBLIC_ENABLE_ANALYTICS=false
NEXT_PUBLIC_ENABLE_ERROR_REPORTING=false
NEXT_PUBLIC_ENABLE_PWA=true

# ===== GOOGLE OAUTH (OPCIONAL) =====
GOOGLE_CLIENT_ID=tu-google-client-id.googleusercontent.com
GOOGLE_CLIENT_SECRET=tu-google-client-secret
```

---

## 🔧 **Configuración de Servicios Externos**

### **🗄️ Supabase Setup**

#### **1. Crear Proyecto en Supabase**
```bash
# Ir a https://supabase.com
# Crear nuevo proyecto
# Obtener URL y Keys del dashboard
```

#### **2. Configurar Schema de Base de Datos**
```sql
-- Ejecutar en Supabase SQL Editor
-- Crear tablas principales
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
  organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  map_data JSONB NOT NULL DEFAULT '{}',
  settings JSONB DEFAULT '{}',
  share_token VARCHAR(50) UNIQUE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Ver archivo completo: /database/schema.sql
```

#### **3. Configurar Autenticación**
```sql
-- En Supabase Dashboard > Authentication > Settings
-- Habilitar providers: Google OAuth
-- Configurar URLs de redirect:
-- Site URL: http://localhost:3000
-- Redirect URLs: http://localhost:3000/auth/callback
```

#### **4. Configurar Storage**
```sql
-- Crear bucket para archivos
INSERT INTO storage.buckets (id, name, public) 
VALUES ('avatars', 'avatars', true);

INSERT INTO storage.buckets (id, name, public) 
VALUES ('map-assets', 'map-assets', true);

-- Configurar políticas de acceso
CREATE POLICY "Avatar images are publicly accessible" ON storage.objects
FOR SELECT USING (bucket_id = 'avatars');

CREATE POLICY "Users can upload their own avatar" ON storage.objects
FOR INSERT WITH CHECK (bucket_id = 'avatars' AND auth.uid()::text = (storage.foldername(name))[1]);
```

### **🔐 Google OAuth Setup**

#### **1. Configurar Google Cloud Console**
```bash
# 1. Ir a https://console.cloud.google.com
# 2. Crear nuevo proyecto o seleccionar existente
# 3. Habilitar Google+ API
# 4. Crear credenciales OAuth 2.0
# 5. Configurar URLs autorizadas:
#    - http://localhost:3000
#    - https://tu-proyecto.supabase.co
```

#### **2. Configurar en Supabase**
```bash
# En Supabase Dashboard > Authentication > Providers
# Habilitar Google
# Agregar Client ID y Client Secret
```

---

## 🚀 **Ejecución en Desarrollo**

### **🔄 Modo Desarrollo Completo**

#### **Terminal 1: Backend**
```bash
cd RoleDesk_B
npm run dev

# O con debugging
npm run dev:debug

# Output esperado:
# [INFO] Server starting on port 5000
# [INFO] Connected to Supabase
# [INFO] Socket.IO server ready
# [INFO] 🚀 Server ready at http://localhost:5000
```

#### **Terminal 2: Frontend**
```bash
cd RoleDesk_F
npm run dev

# Output esperado:
# ▲ Next.js 15.0.0
# - Local:        http://localhost:3000
# - Network:      http://192.168.1.100:3000
# ✓ Ready in 2.1s
```

### **🔧 Scripts de Desarrollo Disponibles**

#### **Backend Scripts**
```bash
npm run dev          # Desarrollo con hot reload
npm run dev:debug    # Desarrollo con debugger
npm run build        # Build para producción
npm run start        # Ejecutar build de producción
npm run test         # Tests unitarios
npm run test:watch   # Tests en modo watch
npm run test:e2e     # Tests end-to-end
npm run lint         # Linting con ESLint
npm run lint:fix     # Fix automático de linting
npm run type-check   # Verificación de tipos TypeScript
```

#### **Frontend Scripts**
```bash
npm run dev          # Desarrollo con hot reload
npm run build        # Build para producción
npm run start        # Servidor de producción
npm run lint         # Linting con ESLint
npm run lint:fix     # Fix automático de linting
npm run type-check   # Verificación de tipos TypeScript
npm run test         # Tests unitarios con Jest
npm run test:watch   # Tests en modo watch
npm run test:e2e     # Tests E2E con Cypress
npm run storybook    # Storybook para componentes
```

---

## 🐳 **Desarrollo con Docker**

### **🔧 Setup con Docker Compose**
```bash
# 1. Asegurar que Docker esté instalado
docker --version
docker-compose --version

# 2. Crear archivo .env para Docker
cp .env.docker.example .env.docker

# 3. Levantar servicios de desarrollo
docker-compose up -d

# 4. Ver logs
docker-compose logs -f

# 5. Acceder a la aplicación
# Frontend: http://localhost:3000
# Backend: http://localhost:5000
```

### **📁 Archivos de Configuración Docker**

#### **docker-compose.yml**
```yaml
version: '3.8'

services:
  # Frontend Service
  frontend:
    build:
      context: ./RoleDesk_F
      dockerfile: Dockerfile.dev
    ports:
      - "3000:3000"
    volumes:
      - ./RoleDesk_F:/app
      - /app/node_modules
    environment:
      - NEXT_PUBLIC_API_URL=http://backend:5000
      - NEXT_PUBLIC_WS_URL=ws://backend:5000
      - NEXT_PUBLIC_SUPABASE_URL=${NEXT_PUBLIC_SUPABASE_URL}
      - NEXT_PUBLIC_SUPABASE_ANON_KEY=${NEXT_PUBLIC_SUPABASE_ANON_KEY}
    depends_on:
      - backend
    networks:
      - roledesk-network

  # Backend Service
  backend:
    build:
      context: ./RoleDesk_B
      dockerfile: Dockerfile.dev
    ports:
      - "5000:5000"
    volumes:
      - ./RoleDesk_B:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development
      - SUPABASE_URL=${SUPABASE_URL}
      - SUPABASE_ANON_KEY=${SUPABASE_ANON_KEY}
      - SUPABASE_SERVICE_ROLE_KEY=${SUPABASE_SERVICE_ROLE_KEY}
      - FRONTEND_URL=http://frontend:3000
    networks:
      - roledesk-network

networks:
  roledesk-network:
    driver: bridge
```

### **🛠️ Comandos Docker Útiles**
```bash
# Ver estado de contenedores
docker-compose ps

# Reconstruir servicios
docker-compose build

# Reiniciar servicios específicos
docker-compose restart backend frontend

# Ver logs específicos
docker-compose logs backend
docker-compose logs frontend

# Acceder a contenedor para debugging
docker-compose exec backend bash

# Limpiar y rebuild completo
docker-compose down
docker-compose build --no-cache
docker-compose up -d
```

---

## 🧪 **Testing y Calidad**

### **🔬 Configuración de Testing**

#### **Tests Unitarios**
```bash
# Backend
cd RoleDesk_B
npm test                    # Ejecutar todos los tests
npm run test:watch          # Modo watch
npm run test:coverage       # Con reporte de cobertura

# Frontend
cd RoleDesk_F
npm test                    # Tests unitarios
npm run test:coverage       # Con cobertura
```

#### **Tests End-to-End**
```bash
cd RoleDesk_F
npm run test:e2e           # Tests E2E con Cypress
npm run test:e2e:headed    # Modo visual
npm run test:e2e:record    # Grabar tests
```

#### **Ejemplo de Test E2E**
```typescript
// cypress/e2e/user-journey.cy.ts
describe('User Journey: Create and Join Realm', () => {
  it('should allow user to create realm and invite others', () => {
    // Login
    cy.visit('/signin')
    cy.get('[data-cy=google-login]').click()
    cy.url().should('include', '/dashboard')
    
    // Create realm
    cy.get('[data-cy=create-realm]').click()
    cy.get('[data-cy=realm-name]').type('Test Workspace')
    cy.get('[data-cy=realm-template]').select('office')
    cy.get('[data-cy=create-button]').click()
    
    // Verify realm creation
    cy.url().should('include', '/play/')
    cy.get('[data-cy=user-avatar]').should('be.visible')
    cy.get('[data-cy=realm-canvas]').should('be.visible')
    
    // Test movement
    cy.get('[data-cy=realm-canvas]').click(300, 300)
    cy.wait(2000) // Wait for movement animation
    
    // Verify proximity features
    cy.get('[data-cy=proximity-indicator]').should('not.exist')
  })
})
```

### **📊 Métricas de Calidad**

#### **Umbrales de Calidad Requeridos**
```javascript
// jest.config.js - Cobertura mínima
module.exports = {
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80
    }
  }
}
```

#### **Lighthouse CI**
```yaml
# .github/workflows/lighthouse.yml
name: Lighthouse CI
on: [push]
jobs:
  lighthouse:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: run Lighthouse CI
        run: |
          npm install -g @lhci/cli@0.12.x
          lhci autorun
        env:
          LHCI_GITHUB_APP_TOKEN: ${{ secrets.LHCI_GITHUB_APP_TOKEN }}
```

---

## 🚀 **Deployment en Producción**

### **☁️ Opción 1: Vercel + Railway (Recomendado)**

#### **Frontend en Vercel**
```bash
# 1. Instalar Vercel CLI
npm i -g vercel

# 2. Login y configurar
vercel login
cd RoleDesk_F
vercel

# 3. Configurar variables de entorno en Vercel Dashboard
# NEXT_PUBLIC_API_URL=https://tu-backend.railway.app
# NEXT_PUBLIC_SUPABASE_URL=https://tu-proyecto.supabase.co
# NEXT_PUBLIC_SUPABASE_ANON_KEY=...
```

#### **Backend en Railway**
```bash
# 1. Conectar repositorio en Railway.app
# 2. Configurar variables de entorno
# 3. Deploy automático desde GitHub
```

### **☁️ Opción 2: AWS/GCP/Azure**

#### **Usando Terraform**
```hcl
# infrastructure/main.tf
provider "aws" {
  region = "us-east-1"
}

resource "aws_ecs_cluster" "roledesk" {
  name = "roledesk-cluster"
}

resource "aws_ecs_service" "backend" {
  name            = "roledesk-backend"
  cluster         = aws_ecs_cluster.roledesk.id
  task_definition = aws_ecs_task_definition.backend.arn
  desired_count   = 2

  load_balancer {
    target_group_arn = aws_lb_target_group.backend.arn
    container_name   = "backend"
    container_port   = 5000
  }
}
```

### **🔄 CI/CD Pipeline**

#### **GitHub Actions completo**
```yaml
# .github/workflows/deploy.yml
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
          cache: 'npm'

      - name: Install dependencies
        run: |
          cd RoleDesk_B && npm ci
          cd ../RoleDesk_F && npm ci

      - name: Run tests
        run: |
          cd RoleDesk_B && npm test
          cd ../RoleDesk_F && npm test

      - name: E2E tests
        run: |
          cd RoleDesk_F && npm run test:e2e

  deploy-frontend:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v20
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.ORG_ID }}
          vercel-project-id: ${{ secrets.PROJECT_ID }}
          working-directory: ./RoleDesk_F

  deploy-backend:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Railway
        run: |
          npm install -g @railway/cli
          railway login --token ${{ secrets.RAILWAY_TOKEN }}
          cd RoleDesk_B
          railway up
```

---

## 🔧 **Troubleshooting Común**

### **❌ Problemas Frecuentes y Soluciones**

#### **Error: Puerto 3000 ya en uso**
```bash
# Solución 1: Matar proceso
lsof -ti:3000 | xargs kill -9

# Solución 2: Usar puerto diferente
cd RoleDesk_F
PORT=3001 npm run dev
```

#### **Error: Cannot connect to database**
```bash
# Verificar conexión a Supabase
cd RoleDesk_B
npm run db:check

# Verificar variables de entorno
echo $SUPABASE_URL
echo $SUPABASE_ANON_KEY

# Verificar que el proyecto Supabase esté activo
# Ir a https://supabase.com/dashboard
```

#### **Error: WebRTC no funciona**
```bash
# Verificar HTTPS en producción
# WebRTC requiere HTTPS excepto en localhost

# Verificar STUN/TURN servers
# Configurar en .env:
STUN_SERVER=stun:stun.l.google.com:19302
```

#### **Error: Socket.IO connection failed**
```bash
# Verificar CORS configuration
# En backend .env:
ALLOWED_ORIGINS=http://localhost:3000,https://tu-dominio.com

# Verificar firewall
# Puerto 5000 debe estar abierto
```

### **📊 Health Checks**

#### **Script de Verificación**
```bash
#!/bin/bash
# scripts/health-check.sh

echo "🔍 RoleDesk Health Check"
echo "========================"

# Backend Health
echo "📡 Checking Backend..."
curl -f http://localhost:5000/health || echo "❌ Backend not responding"

# Frontend Health
echo "🎨 Checking Frontend..."
curl -f http://localhost:3000 || echo "❌ Frontend not responding"

# Database Health
echo "🗄️ Checking Database..."
cd RoleDesk_B && npm run db:ping || echo "❌ Database not responding"

echo "✅ Health check complete"
```

---

<div align="center">

**🚀 ¡Todo listo para desarrollar!**

[![Get Started](https://img.shields.io/badge/🎯%20Get-Started%20Now-success?style=for-the-badge)](http://localhost:3000)
[![View Docs](https://img.shields.io/badge/📚%20View-Documentation-blue?style=for-the-badge)](#)
[![Join Discord](https://img.shields.io/badge/💬%20Join-Discord-purple?style=for-the-badge)](https://discord.gg/roledesk)

*Si encuentras problemas, consulta nuestra sección de troubleshooting o abre un issue en GitHub*

</div>

---

## ⚙️ **Configuración Específica de RoleDesk**

### **🎯 Arquitectura Simplificada**

RoleDesk utiliza una arquitectura simple y moderna:
- **Frontend**: Next.js 15 + TypeScript + Tailwind CSS
- **Backend**: Node.js + Express + Socket.io
- **Base de Datos**: Supabase (PostgreSQL en la nube)
- **Autenticación**: Supabase Auth + Google OAuth
- **Storage**: Supabase Storage para archivos
- **Real-time**: Socket.io para comunicación en tiempo real
- **Video/Audio**: WebRTC nativo del navegador

### **📦 Servicios Externos Requeridos**

#### **1. Supabase (Obligatorio)**
```bash
# ✅ Propósito: Base de datos, autenticación, storage
# 🌐 Cómo obtener: https://supabase.com (plan gratuito disponible)
# 📝 Configuración: Ver sección "Supabase Setup" arriba
```

#### **2. Google OAuth (Opcional)**
```bash
# ✅ Propósito: Autenticación con Google
# 🌐 Cómo obtener: https://console.cloud.google.com
# 📝 Configuración: Ver sección "Google OAuth Setup" arriba
```

#### **3. TURN Server (Opcional - Solo para producción)**
```bash
# ✅ Propósito: WebRTC para usuarios detrás de NAT/firewall estricto
# 🌐 Opciones: Twilio, Metered.ca, o self-hosted coturn
# 📝 Solo necesario si tienes problemas de conectividad WebRTC
```

### **🔧 Scripts de NPM Disponibles**

#### **Backend (RoleDesk_B)**
```json
{
  "scripts": {
    "dev": "ts-node-dev --respawn --transpile-only src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js",
    "test": "jest",
    "test:watch": "jest --watch",
    "lint": "eslint src --ext .ts",
    "lint:fix": "eslint src --ext .ts --fix",
    "db:check": "node scripts/check-db.js",
    "db:ping": "node scripts/ping-supabase.js"
  }
}
```

#### **Frontend (RoleDesk_F)**
```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "test": "jest",
    "test:watch": "jest --watch",
    "type-check": "tsc --noEmit"
  }
}
```

### **📁 Estructura de Archivos de Configuración**

```
proyecto_arsw_salareuniones/
├── RoleDesk_B/
│   ├── .env                 # Variables de entorno backend
│   ├── .env.example         # Template de variables
│   ├── package.json         # Dependencias backend
│   └── tsconfig.json        # Configuración TypeScript
├── RoleDesk_F/
│   ├── .env.local           # Variables de entorno frontend
│   ├── .env.example         # Template de variables
│   ├── package.json         # Dependencias frontend
│   ├── next.config.js       # Configuración Next.js
│   └── tailwind.config.js   # Configuración Tailwind
└── docker-compose.yml       # Configuración Docker (opcional)
```

### **🚨 Variables de Entorno Críticas**

#### **Mínimas para que funcione:**
```env
# Backend (.env)
SUPABASE_URL=https://tu-proyecto.supabase.co
SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

# Frontend (.env.local)
NEXT_PUBLIC_API_URL=http://localhost:5000
NEXT_PUBLIC_SUPABASE_URL=https://tu-proyecto.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

#### **Para funcionalidad completa:**
```env
# Agregar Google OAuth
GOOGLE_CLIENT_ID=tu-client-id.googleusercontent.com
GOOGLE_CLIENT_SECRET=tu-client-secret

# Para producción
NEXT_PUBLIC_APP_URL=https://tu-dominio.com
```

---
