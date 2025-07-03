# 🚀 Instalación y Configuración - RoleDesk

## ⚡ **Instalación Rápida (5 minutos)**

### **� Requisitos**
- **Node.js 18+** ([Descargar aquí](https://nodejs.org/))
- **Cuenta Supabase** ([Gratis aquí](https://supabase.com/))

### **� Pasos de Instalación**

#### **1. Clonar y configurar**
```bash
# Clonar proyecto
git clone https://github.com/usuario/proyecto_arsw_salareuniones.git
cd proyecto_arsw_salareuniones

# Instalar dependencias (toma ~2 minutos)
cd RoleDesk_B && npm install
cd ../RoleDesk_F && npm install
```

#### **2. Configurar Supabase**
```bash
# Crear cuenta en https://supabase.com
# Crear nuevo proyecto
# Ir a Settings > API y copiar:
# - URL del proyecto
# - anon public key
```

#### **3. Variables de entorno**
```bash
# Backend: crear RoleDesk_B/.env
SUPABASE_URL=https://tu-proyecto.supabase.co
SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

# Frontend: crear RoleDesk_F/.env.local  
NEXT_PUBLIC_API_URL=http://localhost:5000
NEXT_PUBLIC_SUPABASE_URL=https://tu-proyecto.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

#### **4. Iniciar aplicación**
```bash
# Terminal 1: Backend
cd RoleDesk_B && npm run dev

# Terminal 2: Frontend  
cd RoleDesk_F && npm run dev

# ✅ Aplicación lista en http://localhost:3000
```

---

## 🔧 **Configuración Detallada (Opcional)**

### **🗄️ Configurar Base de Datos**

#### **Crear tablas en Supabase**
```sql
-- Ir a Supabase Dashboard > SQL Editor
-- Ejecutar este script:

CREATE TABLE user_profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id),
  display_name VARCHAR(255),
  avatar_url VARCHAR(500),
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE realms (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  description TEXT,
  map_data JSONB DEFAULT '{}',
  owner_id UUID REFERENCES user_profiles(id),
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Las tablas se crearán automáticamente al ejecutar
```

#### **Configurar autenticación**
```bash
# En Supabase Dashboard > Authentication > Settings
# Site URL: http://localhost:3000
# Redirect URLs: http://localhost:3000/auth/callback
```

### **🔐 Google OAuth (Opcional)**

```bash
# 1. Ir a https://console.cloud.google.com
# 2. Crear proyecto > APIs & Services > Credentials
# 3. Crear OAuth 2.0 Client ID
# 4. Agregar URLs autorizadas:
#    - http://localhost:3000
#    - https://tu-proyecto.supabase.co

# 5. En Supabase Dashboard > Authentication > Providers
#    - Habilitar Google
#    - Agregar Client ID y Secret

# 6. Agregar a .env.local:
GOOGLE_CLIENT_ID=tu-client-id.googleusercontent.com
GOOGLE_CLIENT_SECRET=tu-client-secret
```

---

## ⚠️ **Problemas Comunes**

### **❌ Error: Puerto en uso**
```bash
# Matar proceso en puerto 3000
npx kill-port 3000

# O usar puerto diferente
PORT=3001 npm run dev
```

### **❌ Error: No conecta a Supabase**
```bash
# Verificar variables de entorno
echo $SUPABASE_URL
echo $SUPABASE_ANON_KEY

# Verificar que el proyecto Supabase esté activo
```

### **❌ Error: WebRTC no funciona**
```bash
# WebRTC requiere HTTPS en producción
# En desarrollo localhost funciona sin HTTPS
# Verificar que el navegador tenga permisos de cámara/micrófono
```

---

## 🚀 **Despliegue en Producción**

### **Opción 1: Vercel (Recomendado)**
```bash
# Frontend
cd RoleDesk_F
npm install -g vercel
vercel

# Configurar variables en Vercel dashboard:
# NEXT_PUBLIC_API_URL=https://tu-backend.vercel.app
# NEXT_PUBLIC_SUPABASE_URL=https://tu-proyecto.supabase.co
# NEXT_PUBLIC_SUPABASE_ANON_KEY=...

# Backend  
cd RoleDesk_B
vercel

# Configurar variables:
# SUPABASE_URL=https://tu-proyecto.supabase.co
# SUPABASE_ANON_KEY=...
```

### **Opción 2: Railway**
```bash
# 1. Conectar GitHub repo en railway.app
# 2. Configurar variables de entorno
# 3. Deploy automático
```

---

## 📋 **Scripts Útiles**

### **Backend (RoleDesk_B)**
```bash
npm run dev       # Desarrollo con hot reload
npm run build     # Build para producción  
npm run start     # Ejecutar build
npm run test      # Ejecutar tests
```

### **Frontend (RoleDesk_F)**
```bash
npm run dev       # Desarrollo con hot reload
npm run build     # Build para producción
npm run start     # Servidor de producción
npm run test      # Ejecutar tests
```

---

## 🧪 **Verificar Instalación**

### **✅ Checklist de Verificación**
```bash
# 1. Backend funcionando
curl http://localhost:5000/health
# Debe retornar: {"status": "ok"}

# 2. Frontend funcionando  
# Abrir http://localhost:3000
# Debe cargar la página de inicio

# 3. Supabase conectado
# En la consola del navegador no debe haber errores de conexión

# 4. Autenticación funciona
# Botón de "Sign in with Google" debe funcionar

# 5. Socket.IO conectado
# En la consola del navegador debe mostrar: "Socket connected"
```

---

<div align="center">

**� ¡Instalación Completa!**

*RoleDesk está listo para usar en http://localhost:3000*

[![� Empezar](https://img.shields.io/badge/🚀-Empezar%20Ahora-success?style=for-the-badge)](http://localhost:3000)
[![� Documentación](https://img.shields.io/badge/📚-Ver%20Docs-blue?style=for-the-badge)](../Home.md)

**¿Problemas?** Consulta la sección de [Problemas Comunes](#️-problemas-comunes) o abre un issue en GitHub.

</div>
