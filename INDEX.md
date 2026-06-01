# 📚 Índice General - Apache Multi-App Guide

## 📖 Documentación Disponible

### 1. **README.md** ← EMPIEZA AQUÍ
   - **Propósito**: Guía completa paso a paso
   - **Contenido**:
     - Sección 1: Arquitectura (visual y flujo de petición)
     - Sección 2: PASO 1 - Instalación (Apache, Node, Certbot)
     - Sección 3: PASO 2 - DNS en Cloudflare (3 A records)
     - Sección 4: PASO 3 - Certificados SSL (Certbot)
     - Sección 5: PASO 4 - VirtualHosts Apache (3 apps)
     - Sección 6: PASO 5 - Crear LoopBack 4 + Angular
     - Sección 7: PASO 6 - Deploy y PM2
     - Sección 8: Testing (6 tests diferentes)
     - Sección 9: Troubleshooting (8 errores comunes)
   - **Tiempo**: 2-3 horas lectura + implementación

### 2. **PROJECT_SUMMARY.md**
   - **Propósito**: Resumen ejecutivo del proyecto
   - **Contiene**:
     - Objetivo y arquitectura visual
     - Flujo de petición detallado
     - Timeline de 6 días
     - Estructura de carpetas
     - Características principales
     - Conceptos clave explicados
     - Integración real
   - **Uso**: Lee primero para entender el proyecto

### 3. **MISERVER_APACHE.md** ⚠️ NO EN GIT
   - **Propósito**: Tu configuración específica del servidor
   - **Contiene**:
     - Información general del servidor
     - Detalles de cada app (3 en total)
     - Configuración DNS Cloudflare
     - Estructura de carpetas en servidor
     - Configuración detallada Apache
     - Comandos operacionales
     - Troubleshooting específico
   - **Uso**: Referencia rápida durante operaciones
   - **Protección**: Agregado a .gitignore (NO commitear)

### 4. **COMO_ABRIR_UNA_SESION.md**
   - **Propósito**: Guía para iniciar chat sin contexto
   - **Contiene**:
     - Opciones para abrir sesión
     - Flujos de trabajo rápidos
     - Preguntas que deberías hacer
     - Checklist antes de preguntar
   - **Uso**: Lee cuando necesites ayuda en futuras sesiones

### 5. **.gitignore**
   - **Propósito**: Protege información sensible
   - **Archivos excluidos**:
     - MISERVER_APACHE.md (credenciales)
     - .env (variables de entorno)
     - node_modules
     - dist (builds locales)

---

## 🚀 Guía Rápida según Situación

### Si NUNCA has usado Apache
1. Lee **PROJECT_SUMMARY.md** (5-10 min)
2. Lee **README.md** completo
3. Comienza con PASO 1 (Instalación)

### Si ya tienes Apache pero no VirtualHosts
1. Lee **README.md** PASO 4 (VirtualHosts)
2. Consulta **MISERVER_APACHE.md** para tu configuración
3. Copia configuración y personaliza

### Si necesitas agregar más apps
1. Lee **README.md** PASO 5 (Crear LoopBack + Angular)
2. Repite el proceso para cada app nueva
3. Actualiza **MISERVER_APACHE.md** con nuevas apps

### Si algo no funciona
1. Ve a **README.md** PASO 9: Troubleshooting
2. Encuentra el error que matches el tuyo
3. Sigue pasos de solución
4. Si persiste, consulta **MISERVER_APACHE.md** para debugging

### Si necesitas ayuda de chat
1. Lee **COMO_ABRIR_UNA_SESION.md**
2. Proporciona información clara (error exacto, comandos ejecutados)
3. Abre una sesión sin necesidad de contexto

---

## 📋 Flujo de Implementación

### Semana 1: Configuración Base

**Día 1: Instalación**
- [ ] Leer README PASO 1
- [ ] Instalar Apache2
- [ ] Instalar Node.js
- [ ] Instalar Certbot
- [ ] Verificar en MISERVER_APACHE.md

**Día 2: DNS + SSL**
- [ ] Leer README PASO 2-3
- [ ] Agregar 3 A records en Cloudflare
- [ ] Generar certificados con Certbot
- [ ] Verificar con nslookup y certbot certificates

**Día 3: Apache Configuration**
- [ ] Leer README PASO 4
- [ ] Crear 3 VirtualHosts
- [ ] Verificar sintaxis: `apache2ctl configtest`
- [ ] Reiniciar Apache

### Semana 2: Aplicaciones

**Día 4: LoopBack 4**
- [ ] Leer README PASO 5
- [ ] Crear 3 proyectos LoopBack
- [ ] Configurar puertos (3001, 3002, 3003)
- [ ] Testing local: `curl localhost:3001`

**Día 5: Angular**
- [ ] Crear 3 proyectos Angular
- [ ] Build para producción
- [ ] Copiar a /var/www/*/dist/

**Día 6: Deploy**
- [ ] Iniciar LoopBack con PM2
- [ ] Verificar acceso desde navegador
- [ ] Testing según README PASO 8

---

## 🔑 Archivos Clave en Servidor

### Apache
```
/etc/apache2/sites-available/
├─ app.ejaniot.com.conf
├─ papasport.ejaniot.com.conf
└─ vanessa.ejaniot.com.conf
```

### Frontend (Angular)
```
/var/www/
├─ app/dist/
├─ papasport/dist/
└─ vanessa/dist/
```

### Backend (LoopBack)
```
/home/ejaniot/projects/
├─ app-lb4/app/
├─ papasport-lb4/app/
└─ vanessa-lb4/app/
```

### SSL Certificates
```
/etc/letsencrypt/live/
├─ app.ejaniot.com/
├─ papasport.ejaniot.com/
└─ vanessa.ejaniot.com/
```

---

## ✅ Checklist Final

### Instalación ✅
- [ ] Apache corriendo: `sudo systemctl status apache2`
- [ ] Módulos habilitados: `apache2ctl -M | grep proxy`
- [ ] Node.js 18+: `node --version`
- [ ] Certbot instalado: `certbot --version`

### DNS ✅
- [ ] 3 A records en Cloudflare
- [ ] DNS propaga: `nslookup app.ejaniot.com`

### SSL ✅
- [ ] 3 certificados generados: `certbot certificates`
- [ ] Paths correctos en VirtualHosts

### Apache ✅
- [ ] 3 VirtualHosts creados
- [ ] Sintaxis correcta: `apache2ctl configtest`
- [ ] Puertos escuchando: `sudo ss -tlnp | grep apache2`

### Applications ✅
- [ ] 3 LoopBack proyectos creados
- [ ] 3 Angular proyectos creados
- [ ] Angular builds copiados a /var/www/
- [ ] LoopBack corriendo con PM2

### Testing ✅
- [ ] HTTPS funciona para 3 dominios
- [ ] API reverse proxy funciona
- [ ] Angular SPA funciona (rewrites)
- [ ] Acceso desde navegador exitoso

---

## 📞 Comandos Más Usados

```bash
# Verificación rápida
apache2ctl -S              # Ver VirtualHosts
apache2ctl configtest      # Verificar sintaxis
sudo systemctl status apache2  # Estado Apache
pm2 status                 # Estado apps Node

# Debugging
sudo tail -f /var/log/apache2/error.log
sudo tail -f /var/log/apache2/app.ejaniot.com-access.log
pm2 logs

# Reiniciar servicios
sudo systemctl restart apache2
pm2 restart all

# Certificados
sudo certbot certificates
sudo certbot renew --dry-run
```

---

## 🎓 Conceptos Clave

| Concepto | Explicación |
|----------|------------|
| **VirtualHost** | Configuración de Apache para un dominio/subddominio |
| **Reverse Proxy** | Apache redirige /api/ a localhost:3001 internamente |
| **SNI** | Server Name Indication - TLS identifica certificado por dominio |
| **SPA Rewrite** | Todas las rutas → index.html para Single Page App |
| **PM2** | Gestor de aplicaciones Node.js, reinicia automáticamente |
| **Certbot** | Herramienta para generar certificados Let's Encrypt |
| **CORS Headers** | Permite comunicación frontend-backend |

---

## 🆘 Soporte Rápido

**Problema**: "Cannot GET /"
→ Solución: Archivos Angular no copiados, revisar `/var/www/app/dist/`

**Problema**: "Proxy: The proxy server could not connect"
→ Solución: LoopBack no está corriendo, `pm2 status`

**Problema**: "ERR_TOO_MANY_REDIRECTS"
→ Solución: RewriteRule mal configurado, revisar `/etc/apache2/sites-available/*.conf`

**Problema**: "403 Forbidden"
→ Solución: Permisos incorrectos, `sudo chown -R www-data:www-data /var/www/app`

**Problema**: "Certificate not installed"
→ Solución: Certbot no generó certificado, `sudo certbot certificates`

---

## 📖 Documentación Relacionada

- **PostgreSQL + SSL**: `V:\proyectos\postgres-15-guide\README.md`
- **Mailserver**: `V:\proyectos\mailserver-guide\README.md`
- **Contexto General**: Este índice

---

**¡Listo para empezar!** 🌐✨

**Comienza por**:
1. Lee [PROJECT_SUMMARY.md](PROJECT_SUMMARY.md) (10 min)
2. Lee [README.md](README.md) (2-3 horas)
3. Implementa según [PASO 1](README.md#2-paso-1-preparación-y-instalación)
