# 📋 Descripción del Proyecto - RoleDesk

## 🌍 **Contexto y Motivación**

### **El Problema**

Los equipos remotos enfrentan desafíos significativos para mantener la espontaneidad y naturalidad de las interacciones presenciales. Las herramientas tradicionales de videoconferencia requieren programar reuniones formales, perdiendo esas conversaciones casuales que impulsan la innovación y construyen vínculos de equipo.

### **Nuestra Propuesta**

**RoleDesk** es una plataforma de oficina virtual navegable que permite interacciones espontáneas mediante:

- **🗺️ Espacios virtuales navegables** en 2D donde los usuarios se mueven libremente
- **� Video chat por proximidad** que se activa automáticamente al acercarse
- **� Controles intuitivos** tanto para escritorio como móvil
- **🎨 Personalización de espacios** mediante editor visual

## 🎯 **Qué Es RoleDesk**

RoleDesk es una aplicación web que recrea la experiencia de una oficina física en un entorno virtual. Los usuarios navegan por mapas 2D personalizables donde pueden:

- Moverse libremente usando controles WASD o táctiles
- Activar video llamadas automáticamente al acercarse a otros usuarios
- Personalizar espacios virtuales con diferentes plantillas y elementos
- Acceder desde cualquier dispositivo con navegador web

### **Características Principales Implementadas**

#### **�️ Navegación en Espacios Virtuales**
- Mapas 2D renderizados con PixiJS para performance óptimo
- Movimiento fluido con avatares personalizables
- Diferentes plantillas de espacios (oficina, casual, reuniones)

#### **📹 Video Chat por Proximidad**
- Activación automática basada en distancia entre usuarios
- Implementación con WebRTC para comunicación peer-to-peer
- Controles de audio/video integrados en la interfaz

#### **🎨 Editor de Mapas**
- Interfaz visual para personalizar espacios
- Colocación de elementos decorativos y funcionales
- Guardado y carga de configuraciones personalizadas

#### **📱 Experiencia Móvil**
- Controles táctiles optimizados para smartphones
- Interfaz adaptativa que funciona en diferentes tamaños de pantalla
- Joystick virtual para navegación precisa

#### **🔐 Gestión de Usuarios**
- Sistema de autenticación con Google OAuth
- Roles de Owner (propietario) y Usuario
- Gestión de permisos para editar espacios

## �️ **Arquitectura e Implementación**

### **Stack Tecnológico**

#### **Frontend (RoleDesk_F)**
- **⚛️ Next.js 14** con TypeScript para desarrollo moderno
- **🎨 Tailwind CSS** para estilos responsivos
- **🎮 PixiJS** para renderizado eficiente de mapas 2D
- **📹 WebRTC** para comunicación peer-to-peer
- **🔌 Socket.io Client** para eventos en tiempo real

#### **Backend (RoleDesk_B)**
- **🟢 Node.js** con Express y TypeScript
- **🔌 Socket.io** para comunicación bidireccional
- **🗄️ Supabase** para base de datos y autenticación
- **☁️ Vercel** para despliegue

### **Funcionalidades Clave**

- **Navegación fluida** en espacios 2D
- **Video chat automático** por proximidad
- **Editor visual** para personalizar mapas
- **Persistencia** de configuraciones de usuario
- **Responsive design** para móvil y escritorio

## 📊 **Estado del Proyecto**

### **✅ Implementado y Funcional**

- Sistema de navegación 2D con controles WASD y táctiles
- Video chat por proximidad usando WebRTC(Faltan bugs por interferencia en los tracks)
- Editor de mapas con interfaz visual
- Autenticación con Google OAuth
- Sistema de roles Owner/Usuario
- Interfaz móvil optimizada(aun falta implementar bien)
- Persistencia de datos en Supabase


## 🚀 **Despliegue y Configuración**

RoleDesk está diseñado para ser accesible y fácil de configurar:

- **Aplicación web** accesible desde cualquier navegador moderno
- **No requiere instalación** de software adicional
- **Configuración simple** con variables de entorno
- **Base de datos Supabase** para almacenamiento confiable

---

## 📚 **Recursos y Enlaces**

### **Documentación**
- [🏗️ Arquitectura del Sistema](./Arquitectura-del-Sistema.md)
- [� Historias de Usuario](./Historias-de-Usuario.md)
- [🔧 Instalación y Configuración](./Instalación-y-Configuración.md)
- [� Documentación Técnica](./Documentación-Técnica.md)

### **Repositorios**
- **Frontend**: `/RoleDesk_F/` - Aplicación Next.js
- **Backend**: `/RoleDesk_B/` - Servidor Node.js
