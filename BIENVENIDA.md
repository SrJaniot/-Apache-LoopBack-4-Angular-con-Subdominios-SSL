# 🌐 Apache Multi-App Guide - Bienvenida

**Última actualización**: Mayo 2026
**Estado**: ✅ Guía Completa - Lista para Implementación
**Destino**: Montar múltiples aplicaciones (LoopBack 4 + Angular) con subdominios SSL

---

## 🎯 ¿Qué es esto?

Una guía **completa y paso a paso** para:

✅ Instalar y configurar Apache como reverse proxy
✅ Crear múltiples VirtualHosts con subdominios
✅ Generar certificados SSL automáticos con Certbot
✅ Desplegar aplicaciones LoopBack 4 (backend)
✅ Desplegar aplicaciones Angular (frontend)
✅ Que cada subdominio apunte a su propia app

**Ejemplo final:**
- `app.ejaniot.com` → App 1 (LoopBack 3001 + Angular)
- `papasport.ejaniot.com` → App 2 (LoopBack 3002 + Angular)
- `vanessa.ejaniot.com` → App 3 (LoopBack 3003 + Angular)

---

## 🗂️ Estructura de Archivos

```
apache-multiapp-guide/
│
├─ README.md (1500+ líneas)
│  └─ Guía paso a paso completa
│     • PASO 1: Instalación
│     • PASO 2: DNS en Cloudflare
│     • PASO 3: Certificados SSL
│     • PASO 4: VirtualHosts Apache
│     • PASO 5: LoopBack 4 + Angular
│     • PASO 6: Deploy + PM2
│     • Sección 8: Testing (6 tests)
│     • Sección 9: Troubleshooting
│
├─ PROJECT_SUMMARY.md
│  └─ Resumen ejecutivo
│     • Objetivo y arquitectura
│     • Timeline de implementación
│     • Conceptos clave
│
├─ INDEX.md
│  └─ Índice de navegación
│     • Guía rápida según situación
│     • Checklist de implementación
│     • Comandos frecuentes
│
├─ MISERVER_APACHE.md (⚠️ NO EN GIT)
│  └─ Tu configuración específica
│     • Apps configuradas (3)
│     • Credenciales
│     • Directorios
│
├─ COMO_ABRIR_UNA_SESION.md
│  └─ Cómo abrir chat sin contexto
│     • Flujos de trabajo
│     • Preguntas checklist
│
└─ .gitignore
   └─ Protege credenciales
```

---

## 🚀 Por Dónde Empezar

### Para Principiantes Absolutos
1. **Lee**: `PROJECT_SUMMARY.md` (10 minutos)
   - Entenderás la arquitectura
   - Verás el objetivo final
   
2. **Lee**: `INDEX.md` → Sección "Guía Rápida" (5 minutos)
   - Sigue tu situación específica
   
3. **Lee**: `README.md` (2-3 horas)
   - Guía paso a paso
   - Todos los comandos

4. **Implementa**: PASO 1, PASO 2, etc.

### Para Usuarios con Apache Existente
1. **Lee**: `README.md` PASO 4 (VirtualHosts)
2. **Consulta**: `MISERVER_APACHE.md` para tu configuración
3. **Personaliza**: Adapta a tu setup

### Si Solo Necesitas Agregar Más Apps
1. **Lee**: `README.md` PASO 5 (LoopBack 4 + Angular)
2. **Repite**: Estructura para cada nueva app
3. **Actualiza**: `MISERVER_APACHE.md`

---

## 📋 Checklist Rápido

Después de implementar todo, deberías tener:

```
✅ Apache corriendo (puerto 80, 443)
✅ 3 VirtualHosts configurados
✅ 3 certificados SSL (Let's Encrypt)
✅ 3 aplicaciones LoopBack 4 (puerto 3001, 3002, 3003)
✅ 3 aplicaciones Angular (archivos compilados en /var/www/)
✅ PM2 manteniendo apps vivas
✅ 3 subdominios accesibles por HTTPS
✅ Reverse proxy funcionando (/api/ → LoopBack)
```

---

## 🔧 Tecnologías Usadas

| Componente | Tecnología | Propósito |
|-----------|-----------|----------|
| Servidor Web | Apache2 | Reverse proxy, SSL/HTTPS, VirtualHosts |
| Backend | LoopBack 4 | REST API, manejo de lógica |
| Frontend | Angular | Single Page App, UI/UX |
| SSL | Let's Encrypt + Certbot | Certificados HTTPS automáticos |
| Process Manager | PM2 | Mantener apps Node.js vivas |
| DNS | Cloudflare | Resolución de dominios, A records |

---

## 🎓 Conceptos Clave

**VirtualHost**: Configuración de Apache para cada dominio/subdominio

**Reverse Proxy**: Apache recibe requests y redirige a LoopBack internamente

**SPA Rewrite**: Apache redirige todas las rutas a index.html para Angular

**Certificado SSL**: Encriptación HTTPS, renovado automáticamente por Certbot

**Port Forwarding**: Movistar redirige :80, :443 a tu servidor

**SNI**: TLS identifica cual certificado usar por el nombre del dominio

---

## ⏱️ Tiempo Estimado

| Tarea | Tiempo |
|------|--------|
| Lectura de docs | 1-2 horas |
| Instalación Apache | 30 minutos |
| Configuración DNS | 15 minutos |
| Certificados SSL | 15 minutos |
| VirtualHosts Apache | 1 hora |
| Crear LoopBack apps | 1-2 horas |
| Crear Angular apps | 1-2 horas |
| Deploy + Testing | 1 hora |
| **TOTAL** | **6-10 horas** |

---

## 🆘 Troubleshooting Rápido

**"Certificate not found"**
→ Ejecuta: `sudo certbot certificates`

**"Cannot GET /"**
→ Archivos Angular no copiados: `cp -r dist/app/* /var/www/app/dist/`

**"Proxy: The proxy server could not connect"**
→ LoopBack no está corriendo: `pm2 status`

**"ERR_TOO_MANY_REDIRECTS"**
→ RewriteRule mal configurado, revisa VirtualHost

**"403 Forbidden"**
→ Permisos: `sudo chown -R www-data:www-data /var/www/app`

**Ver logs para debugging:**
```bash
sudo tail -f /var/log/apache2/error.log
pm2 logs
```

---

## 📞 Documentación Relacionada

- **PostgreSQL + SSL**: `V:\proyectos\postgres-15-guide\README.md`
- **Mailserver**: `V:\proyectos\mailserver-guide\README.md`

Todos estos proyectos comparten la misma infraestructura (ejaniot.com, IP dinámica, Cloudflare)

---

## ✨ Ventajas de Esta Guía

✅ **Completa**: Todo lo que necesitas, paso a paso
✅ **Específica**: Adaptada a tu infraestructura (IP dinámica, Cloudflare)
✅ **Práctica**: Comandos listos para copiar-pegar
✅ **Segura**: SSL automático, actualización automática de DNS
✅ **Escalable**: Agregar más apps fácilmente
✅ **Referenceable**: Consulta rápida con `MISERVER_APACHE.md`

---

## 🎯 Objetivo Final

Después de implementar esta guía, podrás:

🌐 Acceder a múltiples apps desde navegador (HTTPS)
🔄 Cada subdominio tiene su propia app
📱 Frontend Angular + Backend LoopBack en cada app
🔐 Todo protegido con SSL/TLS
⚡ Apps se reinician automáticamente si caen
📈 Fácil agregar más apps sin reconfiguration mayor

---

## 🚀 Ahora Sí, ¡Comienza!

**Próximo paso**: Abre `INDEX.md` y sigue la guía para tu situación.

**O directamente**: Lee `PROJECT_SUMMARY.md` para entender la arquitectura.

---

**¡Mucho éxito con tu setup!** 🎉

Cualquier duda: Lee los archivos correspondientes o abre una sesión de chat.
