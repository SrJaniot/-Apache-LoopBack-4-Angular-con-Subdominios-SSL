# 🎯 Apache + Multi-App - Resumen del Proyecto

**Estado**: ✅ Guía Completa Creada - Lista para Implementación

---

## Objetivo

Montar múltiples aplicaciones (LoopBack 4 + Angular) en un único Apache con subdominios SSL automatizado, permitiendo que cada subdominio acceda a su propia app.

**Ejemplo**:
- `app.ejaniot.com` → App 1 (LoopBack 3001 + Angular)
- `papasport.ejaniot.com` → App 2 (LoopBack 3002 + Angular)
- `vanessa.ejaniot.com` → App 3 (LoopBack 3003 + Angular)

---

## 🏗️ Arquitectura

```
Internet
    ↓
[Cloudflare DNS]
    ↓
[Movistar Port Forwarding] :80, :443 → 192.168.1.102:80, :443
    ↓
[Apache Reverse Proxy] (SSL + RewriteRules)
    ├─ VirtualHost: app.ejaniot.com
    │  ├─ Frontend: /var/www/app/dist (Angular compilado)
    │  └─ API: Reverse proxy → localhost:3001 (LoopBack)
    │
    ├─ VirtualHost: papasport.ejaniot.com
    │  ├─ Frontend: /var/www/papasport/dist (Angular compilado)
    │  └─ API: Reverse proxy → localhost:3002 (LoopBack)
    │
    └─ VirtualHost: vanessa.ejaniot.com
       ├─ Frontend: /var/www/vanessa/dist (Angular compilado)
       └─ API: Reverse proxy → localhost:3003 (LoopBack)
```

---

## 🔄 Flujo de Petición (Usuario Final)

```
1. Usuario: Abre vanessa.ejaniot.com en navegador
   ↓
2. DNS: Cloudflare resuelve a 186.115.81.13
   ↓
3. Port Forwarding: Movistar redirige a 192.168.1.102:443
   ↓
4. Apache: VirtualHost vanessa.ejaniot.com
   ├─ ✅ SSL verificado (TLSv1.3)
   ├─ 📄 Sirve index.html desde /var/www/vanessa/dist/
   └─ 🔄 Requiere rewrites SPA para Angular
   ↓
5. Navegador: Descarga HTML + CSS + JS
   ↓
6. Angular: Se ejecuta y hace petición a /api/usuarios
   ↓
7. Apache: Detecta /api/ → Reverse proxy a localhost:3003
   ↓
8. LoopBack 4: Procesa petición, devuelve JSON
   ↓
9. Angular: Renderiza datos
   ↓
10. Usuario: Ve app completamente funcional ✅
```

---

## ⏱️ Timeline de Implementación

### Día 1: Instalación Base (1-2 horas)
- Instalar Apache2
- Habilitar módulos
- Instalar Node.js

### Día 2: Certificados SSL (1 hora)
- Configurar Cloudflare DNS (3 A records)
- Generar certificados con Certbot
- Verificar con nslookup

### Día 3: Configuración Apache (2 horas)
- Crear 3 VirtualHosts
- Configurar Reverse Proxy
- Habilitar Rewrite para SPA
- Verificar sintaxis Apache

### Día 4: Crear Apps LoopBack (2-3 horas)
- Crear 3 proyectos LoopBack 4
- Configurar puertos (3001, 3002, 3003)
- Build y validar localmente

### Día 5: Crear Apps Angular (1-2 horas)
- Crear 3 proyectos Angular
- Build para producción
- Copiar a /var/www/*/dist/

### Día 6: Deploy (1-2 horas)
- Iniciar LoopBack apps con PM2
- Verificar acceso desde navegador
- Testing y troubleshooting

**Total**: 8-12 horas de trabajo efectivo

---

## 📦 Estructura de Carpetas

### En el Servidor (192.168.1.102)

```
/var/www/
├─ app/dist/          ← Frontend Angular compilado (app.ejaniot.com)
├─ papasport/dist/    ← Frontend Angular compilado (papasport.ejaniot.com)
└─ vanessa/dist/      ← Frontend Angular compilado (vanessa.ejaniot.com)

/home/ejaniot/projects/
├─ app-lb4/app/        ← Backend LoopBack 4 (puerto 3001)
├─ papasport-lb4/app/  ← Backend LoopBack 4 (puerto 3002)
└─ vanessa-lb4/app/    ← Backend LoopBack 4 (puerto 3003)

/etc/apache2/sites-available/
├─ app.ejaniot.com.conf
├─ papasport.ejaniot.com.conf
└─ vanessa.ejaniot.com.conf

/etc/letsencrypt/live/
├─ app.ejaniot.com/
├─ papasport.ejaniot.com/
└─ vanessa.ejaniot.com/
```

---

## ✨ Características Principales

### ✅ Implementadas

- **Apache Reverse Proxy**: Múltiples VirtualHosts en un servidor
- **SSL/TLS Automático**: Certbot con renovación cada 90 días
- **Subdominios**: 3 dominios diferentes apuntando a la misma IP
- **Rewrite SPA**: Angular Single Page App funciona correctamente
- **CORS Headers**: Comunicación frontend-backend sin errores
- **Dynamic IP**: Compatible con tu script de actualización
- **PM2 Management**: Apps se reinician automáticamente
- **Production Ready**: Configuración segura y optimizada

### 🔄 Bonificaciones (Opcional)

- **Monitoreo**: PM2 Plus o Grafana
- **Backups automáticos**: BD + archivos estáticos
- **Logs rotados**: Evita llenar disco
- **CDN**: Cloudflare puede servir archivos estáticos
- **Gzip compression**: Reducir transferencia

---

## 🔐 Seguridad Implementada

```
✅ HTTPS obligatorio (redirect HTTP → HTTPS)
✅ TLS 1.3 (cifrado moderno)
✅ Certificados Let's Encrypt (firmados por AC)
✅ Renovación automática cada 90 días
✅ CORS headers controlados
✅ Reverse proxy protege LoopBack (no expuesto)
✅ Firewall UFW (solo puertos necesarios)
✅ IP dinámica se actualiza automáticamente
```

---

## 🧪 Testing Disponible

### Test 1: Apache Corriendo
```bash
sudo systemctl status apache2
```

### Test 2: VirtualHosts Configurados
```bash
apache2ctl -S
```

### Test 3: Certificados SSL
```bash
sudo certbot certificates
```

### Test 4: Acceso HTTPS
```bash
curl -v https://app.ejaniot.com
curl -v https://papasport.ejaniot.com
curl -v https://vanessa.ejaniot.com
```

### Test 5: API Reverse Proxy
```bash
curl -k https://app.ejaniot.com/api/
```

### Test 6: Angular SPA
```bash
# Abre en navegador:
# https://app.ejaniot.com
# https://papasport.ejaniot.com
# https://vanessa.ejaniot.com
```

---

## 📋 Comandos Operacionales Clave

```bash
# Apache
sudo systemctl status apache2
sudo systemctl restart apache2
sudo apache2ctl configtest
apache2ctl -S

# LoopBack Apps (con PM2)
pm2 status
pm2 logs [app-name]
pm2 restart [app-name]
pm2 stop [app-name]
pm2 start ecosystem.config.js

# SSL Certificates
sudo certbot certificates
sudo certbot renew --dry-run

# DNS Testing
nslookup app.ejaniot.com
dig app.ejaniot.com

# Ports
sudo ss -tlnp | grep apache2
sudo ss -tlnp | grep node
```

---

## 🎓 Conceptos Clave Explicados

### 1. ¿Por qué Apache de Reverse Proxy?
- Centraliza manejo de SSL/HTTPS
- Rodea múltiples backends (puertos 3001, 3002, 3003)
- Single point of entry para todas las apps
- Maneja rewrite rules para SPA

### 2. ¿Por qué puertos 3001, 3002, 3003?
- LoopBack necesita puerto específico
- Apache en 80/443 recibe requests
- Apache redirige a LoopBack internamente
- Usuarios ven solo dominio público

### 3. ¿Por qué /api/ reverse proxy?
- Angular hace requests a `/api/*`
- Apache detecta `/api/` → `localhost:3001/`
- LoopBack maneja la API
- Frontend no necesita conocer localhost

### 4. ¿Por qué Rewrite SPA?
- Angular es SPA (Single Page App)
- Todas las rutas → index.html
- JavaScript maneja routing (no servidor)
- Rewrite: `*` → `index.html` except static files

### 5. ¿Por qué la misma IP para 3 dominios?
- Todos apuntan a 186.115.81.13
- Apache VirtualHosts separan por ServerName
- ClientHello TLS incluye SNI (ServerName Indication)
- Apache elige el VirtualHost correcto
- Certificado correcto se envía automáticamente

---

## 🚀 Integración Real

### Flujo de Desarrollo

```
1. Desarrollador: Código en Angular + LoopBack
2. Build local:
   - ng build --production (Angular)
   - npm build (LoopBack)
3. Deploy:
   - Copiar dist/ a /var/www/app/
   - Reiniciar LoopBack con PM2
4. Usuario accede: vanessa.ejaniot.com
5. Apache sirve:
   - index.html (Angular)
   - Redirige /api/* a localhost:3003
6. Resultado: App funcional ✅
```

---

## 📞 Soporte Rápido

**Si algo no funciona:**

1. **Ver logs**: `sudo tail -f /var/log/apache2/app.ejaniot.com-error.log`
2. **Consultar README.md sección 9**: Troubleshooting
3. **Verificar puertos**: `sudo ss -tlnp`
4. **Verificar Apache**: `sudo apache2ctl configtest`
5. **Reiniciar**: `sudo systemctl restart apache2`

---

**Última actualización**: Mayo 2026
**Destinado para**: Multi-app deployment (vanessaapp, papasport, etc.)
**Servidor**: 192.168.1.102 (ejaniot.com, IP dinámica)
