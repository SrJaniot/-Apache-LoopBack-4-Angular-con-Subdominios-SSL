# 🌐 Guía Completa: Apache + LoopBack 4 + Angular con Subdominios SSL

## 📚 Índice Rápido

- [1. Arquitectura](#1-arquitectura)
- [2. PASO 1: Preparación y Instalación](#2-paso-1-preparación-y-instalación)
- [3. PASO 2: Configuración DNS en Cloudflare](#3-paso-2-configuración-dns-en-cloudflare)
- [4. PASO 3: Instalación de Certbot y Certificados SSL](#4-paso-3-instalación-de-certbot-y-certificados-ssl)
- [5. PASO 4: Configuración de Apache (Reverse Proxy)](#5-paso-4-configuración-de-apache-reverse-proxy)
- [6. PASO 5: Crear Proyectos LoopBack 4 + Angular](#6-paso-5-crear-proyectos-loopback-4--angular)
- [7. PASO 6: Desplegar Aplicaciones](#7-paso-6-desplegar-aplicaciones)
- [8. Testing y Verificación](#8-testing-y-verificación)
- [9. Troubleshooting](#9-troubleshooting)

---

## 1. Arquitectura

### Tu Infraestructura de Múltiples Apps

```
Internet (Usuario)
    ↓
[Cloudflare DNS] ejaniot.com → 186.115.81.13 (dinámica)
    ↓
[Movistar Port Forwarding] :80, :443 → 192.168.1.102:80, :443
    ↓
[Apache en 192.168.1.102]
    ├─ VirtualHost 1: app.ejaniot.com → localhost:3001 (LoopBack 4)
    │  └─ SSL: /etc/letsencrypt/live/app.ejaniot.com/
    │
    ├─ VirtualHost 2: papasport.ejaniot.com → localhost:3002 (LoopBack 4)
    │  └─ SSL: /etc/letsencrypt/live/papasport.ejaniot.com/
    │
    ├─ VirtualHost 3: vanessa.ejaniot.com → localhost:3003 (LoopBack 4)
    │  └─ SSL: /etc/letsencrypt/live/vanessa.ejaniot.com/
    │
    └─ VirtualHost Frontend:
       ├─ app.ejaniot.com → archivos estáticos Angular
       ├─ papasport.ejaniot.com → archivos estáticos Angular
       └─ vanessa.ejaniot.com → archivos estáticos Angular
```

### Flujo de Petición

```
Usuario abre: vanessa.ejaniot.com
    ↓
[DNS Cloudflare] resuelve a 186.115.81.13
    ↓
[Port Forwarding Movistar] :443 → 192.168.1.102:443
    ↓
[Apache] VirtualHost vanessa.ejaniot.com
    ├─ Verifica SSL (TLSv1.3) ✅
    ├─ Sirve archivos Angular desde /var/www/vanessa/dist/
    │  (o /home/ejaniot/vanessa/dist/)
    │  HTML, CSS, JS
    ↓
[Navegador] Carga UI Angular
    ↓
[Angular] Hace peticiones API a /api/*
    ↓
[Apache] Reverse Proxy redirige a localhost:3003
    ↓
[LoopBack 4] Procesa API, devuelve JSON
    ↓
[Angular] Renderiza datos
    ↓
[Usuario] Ve app completamente funcional ✅
```

### Topología Final

```
🏠 Servidor Local (192.168.1.102)
│
├─ 🐧 Apache (puerto 80, 443) - Balanceador/Reverse Proxy
│  │
│  ├─ VirtualHost: app.ejaniot.com (SSL+Reverse Proxy)
│  │  ├─ Archivos estáticos: /var/www/app/dist/ (Angular)
│  │  └─ API: Reverse proxy → localhost:3001 (LoopBack 4)
│  │
│  ├─ VirtualHost: papasport.ejaniot.com (SSL+Reverse Proxy)
│  │  ├─ Archivos estáticos: /var/www/papasport/dist/ (Angular)
│  │  └─ API: Reverse proxy → localhost:3002 (LoopBack 4)
│  │
│  └─ VirtualHost: vanessa.ejaniot.com (SSL+Reverse Proxy)
│     ├─ Archivos estáticos: /var/www/vanessa/dist/ (Angular)
│     └─ API: Reverse proxy → localhost:3003 (LoopBack 4)
│
├─ 🟢 App 1: LoopBack 4 (puerto 3001)
│  ├─ Backend: app.ejaniot.com/api/*
│  └─ BD: PostgreSQL (vanessaapp_db)
│
├─ 🟢 App 2: LoopBack 4 (puerto 3002)
│  ├─ Backend: papasport.ejaniot.com/api/*
│  └─ BD: PostgreSQL (papasport_db)
│
├─ 🟢 App 3: LoopBack 4 (puerto 3003)
│  ├─ Backend: vanessa.ejaniot.com/api/*
│  └─ BD: PostgreSQL (vanessa_db)
│
├─ 📚 PostgreSQL (puerto 5432)
│  ├─ vanessaapp_db
│  ├─ papasport_db
│  └─ vanessa_db
│
└─ 📧 Postfix (puerto 25, 587) - Email
   └─ app@ejaniot.com, papasport@ejaniot.com, etc.
```

---

## 2. PASO 1: Preparación e Instalación

### Paso 1.1: Conectarse al servidor

```bash
# Desde tu máquina local:
ssh ejaniot@192.168.1.102

# O si estás en el servidor ya:
sudo su -
```

### Paso 1.2: Actualizar sistema

```bash
sudo apt update
sudo apt upgrade -y
```

### Paso 1.3: Instalar Apache

```bash
# Instalar Apache2
sudo apt install -y apache2

# Habilitar módulos necesarios
sudo a2enmod proxy
sudo a2enmod proxy_http
sudo a2enmod rewrite
sudo a2enmod ssl
sudo a2enmod headers

# Ver módulos habilitados
apache2ctl -M | grep -E "proxy|ssl|rewrite|headers"
# Debe mostrar: proxy_module, proxy_http_module, ssl_module, rewrite_module, headers_module

# Iniciar Apache
sudo systemctl start apache2
sudo systemctl enable apache2
sudo systemctl status apache2
```

### Paso 1.4: Verificar que Apache escucha

```bash
# Puerto 80 (HTTP)
sudo ss -tlnp | grep :80
# Debe mostrar: 0.0.0.0:80 con apache2

# Puerto 443 (HTTPS)
sudo ss -tlnp | grep :443
# Debe mostrar: 0.0.0.0:443 con apache2

# Abrir puertos en firewall
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw status
```

### Paso 1.5: Instalar Node.js (para LoopBack 4)

```bash
# Instalar Node.js 18+
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs npm

# Verificar
node --version  # v18.x.x
npm --version   # 9.x.x

# (Opcional) Instalar yarn
sudo npm install -g yarn
```

### Paso 1.6: Instalar Certbot

```bash
sudo apt install -y certbot python3-certbot-apache

# Verificar
certbot --version
# certbot 2.x.x
```

---

## 3. PASO 2: Configuración DNS en Cloudflare

### Paso 2.1: Agregar registros A para subdominios

En https://dash.cloudflare.com → tu dominio `ejaniot.com`:

```
Crear estos registros:

Type  | Name       | Content         | TTL  | Proxied
------|------------|-----------------|------|--------
A     | app        | 186.115.81.13   | Auto | OFF ✅
A     | papasport  | 186.115.81.13   | Auto | OFF ✅
A     | vanessa    | 186.115.81.13   | Auto | OFF ✅
A     | @          | 186.115.81.13   | Auto | OFF ✅ (ya existe)
```

**Importante**: 
- Todos apuntan a LA MISMA IP (tu IP pública)
- `Proxied: OFF` (DNS only, no Cloudflare proxy)
- Tu script de IP dinámica actualiza el registro @ (ejaniot.com)
- Los subdominios se resuelven automáticamente

### Paso 2.2: Verificar configuración

```bash
# Desde tu máquina local:
nslookup app.ejaniot.com
nslookup papasport.ejaniot.com
nslookup vanessa.ejaniot.com

# Todos deben mostrar: 186.115.81.13
```

---

## 4. PASO 3: Instalación de Certbot y Certificados SSL

### Paso 3.1: Generar certificados con Certbot

```bash
# Método 1: DNS-challenge (recomendado - usa Cloudflare)
# Ver MISERVER_APACHE.md para configurar credenciales

sudo certbot certonly \
  --dns-cloudflare \
  --dns-cloudflare-credentials ~/.cloudflare/cloudflare.ini \
  -d app.ejaniot.com \
  -d papasport.ejaniot.com \
  -d vanessa.ejaniot.com \
  --email tu_email@gmail.com \
  --agree-tos \
  --non-interactive


#ejemplo para 1 subdominio:
sudo certbot certonly --dns-cloudflare --dns-cloudflare-credentials ~/.cloudflare/cloudflare.ini -d vanessa.ejaniot.com

#ESTE ES EL BUENO POR QUE ME DA 120 SEGUNDOS DE PROPAGACIÓN PARA CLOUDFARE, ASÍ NO FALLA PORQUE NO SE HA PROPAGADO EL DNS
sudo certbot certonly \
  --dns-cloudflare \
  --dns-cloudflare-credentials ~/.cloudflare/cloudflare.ini \
  -d vanessa.ejaniot.com \
  --dns-cloudflare-propagation-seconds 120


# Esto genera:
# /etc/letsencrypt/live/app.ejaniot.com/
# /etc/letsencrypt/live/papasport.ejaniot.com/
# /etc/letsencrypt/live/vanessa.ejaniot.com/
```


**Método 2: Standalone (alternativa si no puedes usar DNS-challenge)**

```bash
# Para CADA subdominio:
sudo certbot certonly --standalone \
  -d app.ejaniot.com \
  --email tu_email@gmail.com \
  --agree-tos \
  --non-interactive

sudo certbot certonly --standalone \
  -d papasport.ejaniot.com \
  --email tu_email@gmail.com \
  --agree-tos \
  --non-interactive

sudo certbot certonly --standalone \
  -d vanessa.ejaniot.com \
  --email tu_email@gmail.com \
  --agree-tos \
  --non-interactive
```

### Paso 3.2: Verificar certificados

```bash
# Ver certificados generados
sudo certbot certificates

# Output:
# Found the following certs:
# - Domains: app.ejaniot.com
#   Path: /etc/letsencrypt/live/app.ejaniot.com/
# - Domains: papasport.ejaniot.com
#   Path: /etc/letsencrypt/live/papasport.ejaniot.com/
# - Domains: vanessa.ejaniot.com
#   Path: /etc/letsencrypt/live/vanessa.ejaniot.com/
```

### Paso 3.3: Configurar renovación automática

```bash
# Certbot automáticamente renueva cada 90 días
# ⚠️ IMPORTANTE: Usar 120 segundos para propagación DNS con Cloudflare Proxied

# Verificar que funciona:
sudo certbot renew --dry-run --dns-cloudflare-propagation-seconds 120

# Ver cron job (ya existe):
sudo systemctl status certbot.timer
```

**⚠️ NOTA IMPORTANTE - Problemas de renovación:**

Si al ejecutar `sudo certbot renew --dry-run` obtienes errores NXDOMAIN:

```
DNS problem: NXDOMAIN looking up TXT for _acme-challenge.ejemplo.com
```

**Solución:**
1. Aumentar tiempo de propagación DNS a 120 segundos (Cloudflare Proxied necesita más tiempo)
2. Regenerar cada certificado problemático con:
```bash
sudo certbot delete --cert-name ejemplo.ejaniot.com
sudo certbot certonly \
  --dns-cloudflare \
  --dns-cloudflare-credentials ~/.cloudflare/cloudflare.ini \
  -d ejemplo.ejaniot.com \
  --dns-cloudflare-propagation-seconds 120
```

**Por qué sucede:** Con Cloudflare en modo "Proxied", Let's Encrypt necesita más tiempo para resolver los cambios DNS. Los 10 segundos por defecto son insuficientes.

ver los certificados en la carpeta: /etc/letsencrypt/live$

---

## 5. PASO 4: Configuración de Apache (Reverse Proxy)

### Paso 4.0: Crear carpetas en /var/www

```bash
# Crear carpetas para cada app
sudo mkdir -p /var/www/app/dist
sudo mkdir -p /var/www/papasport/dist
sudo mkdir -p /var/www/vanessa/dist

# Dar permisos correctos
sudo chown -R www-data:www-data /var/www/app
sudo chown -R www-data:www-data /var/www/papasport
sudo chown -R www-data:www-data /var/www/vanessa

sudo chmod -R 755 /var/www/app
sudo chmod -R 755 /var/www/papasport
sudo chmod -R 755 /var/www/vanessa

# Verificar que se crearon
ls -la /var/www/ | grep -E "app|papasport|vanessa"
```

### Paso 4.1: Crear VirtualHost para app.ejaniot.com





Crear el VirtualHost con `nano` (pega exactamente el bloque y guarda con Ctrl+O, Enter, Ctrl+X):

```bash
sudo nano /etc/apache2/sites-available/app.ejaniot.com.conf
# (pegas el contenido siguiente en el editor)
```

Pegar en `nano`:

```apache
<VirtualHost *:80>
  ServerName app.ejaniot.com
  ServerAlias www.app.ejaniot.com

  RewriteEngine On
  RewriteCond %{HTTPS} off
  RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
</VirtualHost>

<VirtualHost *:443>
  ServerName app.ejaniot.com
  ServerAlias www.app.ejaniot.com

  SSLEngine on
  SSLCertificateFile /etc/letsencrypt/live/app.ejaniot.com/fullchain.pem
  SSLCertificateKeyFile /etc/letsencrypt/live/app.ejaniot.com/privkey.pem

  DocumentRoot /var/www/app/dist

  <Directory /var/www/app/dist>
    Options FollowSymLinks
    AllowOverride All
    Require all granted
  </Directory>

  RewriteEngine On

  # Sirve archivos y carpetas reales normalmente
  RewriteCond %{REQUEST_FILENAME} -f [OR]
  RewriteCond %{REQUEST_FILENAME} -d
  RewriteRule ^ - [L]

  # Para rutas Angular sin extension, devolver index.html
  RewriteCond %{REQUEST_URI} !\.[a-zA-Z0-9]+$
  RewriteRule ^ index.html [L]

  ErrorLog ${APACHE_LOG_DIR}/app-error.log
  CustomLog ${APACHE_LOG_DIR}/app-access.log combined
</VirtualHost>
```

### Paso 4.2: Crear VirtualHost para papasport.ejaniot.com

Crear el VirtualHost con `nano` (pega exactamente el bloque y guarda con Ctrl+O, Enter, Ctrl+X):

```bash
sudo nano /etc/apache2/sites-available/papasport.ejaniot.com.conf
# (pegas el contenido siguiente en el editor)
```

Pegar en `nano`:

```apache
<VirtualHost *:80>
  ServerName papasport.ejaniot.com
  ServerAlias www.papasport.ejaniot.com
  RewriteEngine On
  RewriteCond %{HTTPS} off
  RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
</VirtualHost>

<VirtualHost *:443>
  ServerName papasport.ejaniot.com
  ServerAlias www.papasport.ejaniot.com
    
  SSLEngine on
  SSLCertificateFile /etc/letsencrypt/live/papasport.ejaniot.com/fullchain.pem
  SSLCertificateKeyFile /etc/letsencrypt/live/papasport.ejaniot.com/privkey.pem
    
  DocumentRoot /var/www/papasport/dist
    
  <Directory /var/www/papasport/dist>
    Options FollowSymLinks
    AllowOverride All
    Require all granted
  </Directory>

  RewriteEngine On

  # Sirve archivos y carpetas reales normalmente
  RewriteCond %{REQUEST_FILENAME} -f [OR]
  RewriteCond %{REQUEST_FILENAME} -d
  RewriteRule ^ - [L]

  # Para rutas Angular sin extension, devolver index.html
  RewriteCond %{REQUEST_URI} !\.[a-zA-Z0-9]+$
  RewriteRule ^ index.html [L]
    
  ErrorLog ${APACHE_LOG_DIR}/papasport-error.log
  CustomLog ${APACHE_LOG_DIR}/papasport-access.log combined
</VirtualHost>
```

### Paso 4.3: Crear VirtualHost para vanessa.ejaniot.com

Crear el VirtualHost con `nano` (pega exactamente el bloque y guarda con Ctrl+O, Enter, Ctrl+X):

```bash
sudo nano /etc/apache2/sites-available/vanessa.ejaniot.com.conf
# (pegas el contenido siguiente en el editor)
```

Pegar en `nano`:

```apache
<VirtualHost *:80>
  ServerName vanessa.ejaniot.com
  ServerAlias www.vanessa.ejaniot.com
  RewriteEngine On
  RewriteCond %{HTTPS} off
  RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
</VirtualHost>

<VirtualHost *:443>
  ServerName vanessa.ejaniot.com
  ServerAlias www.vanessa.ejaniot.com
    
  SSLEngine on
  SSLCertificateFile /etc/letsencrypt/live/vanessa.ejaniot.com/fullchain.pem
  SSLCertificateKeyFile /etc/letsencrypt/live/vanessa.ejaniot.com/privkey.pem
    
  DocumentRoot /var/www/vanessa/dist
    
  <Directory /var/www/vanessa/dist>
    Options FollowSymLinks
    AllowOverride All
    Require all granted
  </Directory>

  RewriteEngine On

  # Sirve archivos y carpetas reales normalmente
  RewriteCond %{REQUEST_FILENAME} -f [OR]
  RewriteCond %{REQUEST_FILENAME} -d
  RewriteRule ^ - [L]

  # Para rutas Angular sin extension, devolver index.html
  RewriteCond %{REQUEST_URI} !\.[a-zA-Z0-9]+$
  RewriteRule ^ index.html [L]
    
  ErrorLog ${APACHE_LOG_DIR}/vanessa-error.log
  CustomLog ${APACHE_LOG_DIR}/vanessa-access.log combined
</VirtualHost>
```

### Paso 4.4: Habilitar VirtualHosts

```bash
# Habilitar los 3 VirtualHosts
sudo a2ensite app.ejaniot.com.conf
sudo a2ensite papasport.ejaniot.com.conf
sudo a2ensite vanessa.ejaniot.com.conf

# Desactivar VirtualHost por defecto (si existe)
sudo a2dissite 000-default.conf

# Verificar sintaxis
sudo apache2ctl configtest
# Output: Syntax OK

# Reiniciar Apache
sudo systemctl restart apache2

# Ver VirtualHosts habilitados
apache2ctl -S | grep -E "VirtualHost|app|papasport|vanessa"
```

---

### Paso 4.5: Dominio principal — `ejaniot.com` (usar `sudo nano`)

```bash
# Crear carpeta para el dominio principal
sudo mkdir -p /var/www/ejaniot/dist

# Permisos
sudo chown -R www-data:www-data /var/www/ejaniot
sudo chmod -R 755 /var/www/ejaniot

# Verificar
ls -la /var/www/ejaniot
```

Crear el VirtualHost con `nano` (pega exactamente el bloque y guarda con Ctrl+O, Enter, Ctrl+X):

```bash
sudo nano /etc/apache2/sites-available/ejaniot.com.conf
# (pegas el contenido siguiente en el editor)
```

Pegar en `nano`:

```apache
<VirtualHost *:80>
  ServerName ejaniot.com
  ServerAlias www.ejaniot.com

  RewriteEngine On
  RewriteCond %{HTTPS} off
  RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
</VirtualHost>

<VirtualHost *:443>
  ServerName ejaniot.com
  ServerAlias www.ejaniot.com

  SSLEngine on
  SSLCertificateFile /etc/letsencrypt/live/ejaniot.com/fullchain.pem
  SSLCertificateKeyFile /etc/letsencrypt/live/ejaniot.com/privkey.pem

  DocumentRoot /var/www/ejaniot/dist

  <Directory /var/www/ejaniot/dist>
    Options FollowSymLinks
    AllowOverride All
    Require all granted
  </Directory>

  RewriteEngine On

  # Sirve archivos y carpetas reales normalmente
  RewriteCond %{REQUEST_FILENAME} -f [OR]
  RewriteCond %{REQUEST_FILENAME} -d
  RewriteRule ^ - [L]

  # Para rutas Angular sin extension, devolver index.html
  RewriteCond %{REQUEST_URI} !\.[a-zA-Z0-9]+$
  RewriteRule ^ index.html [L]

  ErrorLog ${APACHE_LOG_DIR}/ejaniot.com-error.log
  CustomLog ${APACHE_LOG_DIR}/ejaniot.com-access.log combined
</VirtualHost>
```

Después guarda, habilita el sitio y recarga Apache:

```bash
sudo a2ensite ejaniot.com.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

Si necesitas que `www.ejaniot.com` redirija a la versión `ejaniot.com`, la configuración anterior ya cubre `ServerAlias` y la redirección a HTTPS.


## 6. PASO 5: Crear Proyectos LoopBack 4 + Angular

### Paso 5.1: Crear estructura de carpetas

```bash
# Crear carpeta para proyectos
mkdir -p ~/projects
cd ~/projects

# Carpetas para cada app
mkdir -p app-lb4 app-angular
mkdir -p papasport-lb4 papasport-angular
mkdir -p vanessa-lb4 vanessa-angular
```

### Paso 5.2: Crear primer proyecto LoopBack 4 (app)

```bash
cd ~/projects/app-lb4

# Crear proyecto
lb4 app --name app

# Responder preguntas:
# - Application name: app
# - Project root directory: app
# - Description: Main application
# - Project template: rest-crud (o empty)

cd app

# Instalar dependencias
npm install
```

### Paso 5.3: Configurar puerto 3001 en LoopBack 4

Editar `app/src/application.ts`:

```typescript
export class AppApplication extends BootMixin(
  ServiceMixin(RepositoryMixin(RestApplication)),
) {
  constructor(options: ApplicationConfig = {}) {
    super(options);

    // Puerto personalizado
    this.bind(RestBindings.CONFIG_KEY).to({
      host: 'localhost',
      port: 3001,  // ← CAMBIAR SEGÚN APP
      openApiSpec: {
        setServersFromRequest: true,
      },
    });
    // ... resto del código
  }
}
```

### Paso 5.4: Crear proyecto Angular (app)

```bash
cd ~/projects/app-angular

# Crear proyecto Angular
ng new app --routing --style=css

# O si ya tienes el proyecto:
# ng build --production
```

### Paso 5.4.1: Hacer que Angular maneje las rutas

Si al hacer click en una ruta no carga nada o al recargar ves 404, Angular no está resolviendo como SPA. Asegúrate de esto:

```html
<!-- src/index.html -->
<base href="/">
```

Y compila con rutas absolutas para que los assets y el router funcionen bien en el dominio raíz:

```bash
ng build --production --base-href / --deploy-url /
```

Esto hace que Angular cargue la aplicación desde `/` y que Apache entregue `index.html` para cualquier ruta interna como `/clientes`, `/ventas` o `/dashboard`.

### Paso 5.4.2: Opción clásica con `.htaccess`

Si prefieres resolverlo como antes con `.htaccess`, también funciona. En ese caso, deja `AllowOverride All` activo en el VirtualHost y crea un archivo `.htaccess` dentro de la carpeta que Apache sirve, por ejemplo en `/var/www/app/dist/.htaccess`:

```bash
sudo nano /var/www/app/dist/.htaccess
```

Pega exactamente esto dentro de `nano`:

Antes de probarlo, confirma estas dos cosas en Apache:

```bash
sudo a2enmod rewrite
sudo systemctl restart apache2
```

Y en el VirtualHost debe existir este bloque, porque sin `AllowOverride All` Apache ignora el `.htaccess`:

```apache
<Directory /var/www/app/dist>
  AllowOverride All
  Require all granted
</Directory>
```

```apache
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /

  Options -MultiViews

  RewriteCond %{REQUEST_URI} \.(?:js|mjs|css|map|png|jpg|jpeg|gif|webp|svg|ico|woff2?|ttf|eot|txt|json|xml|html?)$ [NC]
  RewriteRule ^ - [L]

  RewriteCond %{REQUEST_FILENAME} -f [OR]
  RewriteCond %{REQUEST_FILENAME} -d
  RewriteRule ^ - [L]

  RewriteCond %{REQUEST_URI} !\.[a-zA-Z0-9]+$
  RewriteRule ^ index.html [L]
</IfModule>
```

Si lo quieres para `papasport` o `vanessa`, cambia solo la ruta:

```bash
sudo nano /var/www/papasport/dist/.htaccess
sudo nano /var/www/vanessa/dist/.htaccess
```

Con esto, Angular maneja las rutas internas y Apache entrega `index.html` al recargar o al entrar directo a una ruta.

### Paso 5.4.3: Purga de cache cuando no toma cambios

Si hiciste cambios en `.htaccess`, `index.html` o en los bundles y sigues viendo el comportamiento viejo, haz esto:

1. Cloudflare: **Caching -> Configuration -> Purge Everything**.
2. Navegador: borra cache/historial del sitio (o usa ventana privada).
3. Prueba otra vez rutas internas (`/tabla`, `/torneo/fase-final`, etc.).

Esto evita que Cloudflare o el navegador sirvan archivos antiguos aunque Apache ya este correcto.

### Paso 5.5: Build Angular y copiar a Apache

```bash
cd ~/projects/app-angular/app

# Build Angular
ng build --production

# Copiar archivos estáticos a Apache
sudo mkdir -p /var/www/app/dist
sudo cp -r dist/app/* /var/www/app/dist/

# Permisos
sudo chown -R www-data:www-data /var/www/app/
sudo chmod -R 755 /var/www/app/
```

### Paso 5.6: Subir archivos con FileZilla

Si vas a subir archivos manualmente con FileZilla a una carpeta como `/var/www/papasport/dist`, primero dale permisos temporales de escritura a tu usuario y luego vuelve a proteger la carpeta al terminar.

```bash
# Permiso temporal para subir archivos con FileZilla
# Reemplaza 'ejaniot' por tu usuario real si es distinto
sudo chown -R ejaniot:www-data /var/www/papasport/dist
sudo chmod -R 775 /var/www/papasport/dist
```

Abre FileZilla, conecta por SFTP y sube los archivos a `/var/www/papasport/dist`.

Cuando termines, vuelve a proteger la carpeta:

```bash
sudo chown -R www-data:www-data /var/www/papasport/dist
sudo chmod -R 755 /var/www/papasport/dist
```

Si quieres dejar tu usuario con acceso sin abrir tanto permiso, usa grupo compartido en lugar de `775` permanente, pero para despliegues puntuales lo anterior es lo más simple.

### Repetir para otras apps (papasport, vanessa)

```bash
# Para papasport:
# - Puerto LoopBack: 3002
# - Carpeta Apache: /var/www/papasport/dist

# Para vanessa:
# - Puerto LoopBack: 3003
# - Carpeta Apache: /var/www/vanessa/dist
```

---

## 7. PASO 6: Desplegar Aplicaciones

### Paso 6.1: Iniciar LoopBack 4 Applications

```bash
# Terminal 1: App 1
cd ~/projects/app-lb4/app
npm start
# Listening on 0.0.0.0 port 3001

# Terminal 2: App 2
cd ~/projects/papasport-lb4/app
npm start
# Listening on 0.0.0.0 port 3002

# Terminal 3: App 3
cd ~/projects/vanessa-lb4/app
npm start
# Listening on 0.0.0.0 port 3003
```

**Mejor: Usar PM2 para mantenerlas en background**

```bash
# Instalar PM2 globalmente
sudo npm install -g pm2

# Crear ecosystem.config.js
cat > ~/ecosystem.config.js << 'EOF'
module.exports = {
  apps: [
    {
      name: 'app',
      cwd: '/home/ejaniot/projects/app-lb4/app',
      script: 'npm',
      args: 'start',
      instances: 1,
      env: {
        NODE_ENV: 'production',
        PORT: 3001
      }
    },
    {
      name: 'papasport',
      cwd: '/home/ejaniot/projects/papasport-lb4/app',
      script: 'npm',
      args: 'start',
      instances: 1,
      env: {
        NODE_ENV: 'production',
        PORT: 3002
      }
    },
    {
      name: 'vanessa',
      cwd: '/home/ejaniot/projects/vanessa-lb4/app',
      script: 'npm',
      args: 'start',
      instances: 1,
      env: {
        NODE_ENV: 'production',
        PORT: 3003
      }
    }
  ]
};
EOF

# Iniciar con PM2
pm2 start ecosystem.config.js

# Ver estado
pm2 status

# Ver logs
pm2 logs

# Guardar configuración de PM2
pm2 save
pm2 startup

# Las apps se reiniciarán automáticamente si el servidor se reinicia
```

### Paso 6.2: Verificar que Apache recibe las apps

```bash
# Verificar que Apache está escuchando
sudo ss -tlnp | grep apache2
# Debe mostrar: :80 y :443

# Verificar que LoopBack 4 está escuchando
sudo ss -tlnp | grep node
# Debe mostrar: 127.0.0.1:3001, 127.0.0.1:3002, 127.0.0.1:3003

# Ver logs de Apache
sudo tail -f /var/log/apache2/app.ejaniot.com-access.log
sudo tail -f /var/log/apache2/papasport.ejaniot.com-access.log
sudo tail -f /var/log/apache2/vanessa.ejaniot.com-access.log
```

---

## 8. Testing y Verificación

### Test 1: Verificar Apache está corriendo

```bash
sudo systemctl status apache2
# Output: active (running)
```

### Test 2: Verificar certificados SSL

```bash
# Ver certificados instalados
sudo certbot certificates

# Verificar que están en Apache
sudo grep -r "SSLCertificateFile" /etc/apache2/sites-available/

# Test SSL (desde máquina local)
curl -v https://app.ejaniot.com 2>&1 | grep -i "ssl\|tls"
# Debe mostrar: TLSv1.3
```

### Test 3: Acceder a la aplicación desde navegador

```
Abre:
- https://app.ejaniot.com
- https://papasport.ejaniot.com
- https://vanessa.ejaniot.com

Cada uno debe mostrar su aplicación Angular correspondiente ✅
```

### Test 4: Verificar que API funciona

```bash
# Desde tu máquina local:
curl -k https://app.ejaniot.com/api/
curl -k https://papasport.ejaniot.com/api/
curl -k https://vanessa.ejaniot.com/api/

# Deben devolver respuestas JSON de las apps ✅
```

### Test 5: Verificar Reverse Proxy

```bash
# Conectarse al servidor
ssh ejaniot@192.168.1.102

# Ver que Apache redirige correctamente
curl -I http://localhost/api/
# Debe redirigir a https

curl -I https://app.ejaniot.com/api/
# HTTP/1.1 200 OK (desde LoopBack)
```

### Test 6: Verificar rendimiento

```bash
# Apache test
ab -n 100 -c 10 https://app.ejaniot.com/
# Output: Completed 100 requests, etc.

# Verificar memoria de LoopBack
pm2 status
# Mostrar CPU, memoria de cada app
```

---

## 9. Troubleshooting

### ❌ ERROR 1: "ERR_INVALID_REDIRECT_URL"

**Síntoma**:
```
curl: (60) SSL: certificate problem
```

**Causa**: Certificados SSL no están instalados o rutas incorrectas

**Solución**:
```bash
# Verificar certificados
sudo certbot certificates

# Verificar rutas en VirtualHosts
sudo grep "SSLCertificate" /etc/apache2/sites-available/app.ejaniot.com.conf

# Si no existen, regenerar:
sudo certbot certonly -d app.ejaniot.com --agree-tos

# Reiniciar Apache
sudo systemctl restart apache2
```

---

### ❌ ERROR 2: "Failed to connect to localhost:3001"

**Síntoma**:
```
Proxy: The proxy server could not connect
```

**Causa**: LoopBack 4 no está corriendo en ese puerto

**Solución**:
```bash
# Verificar que LoopBack está escuchando
sudo ss -tlnp | grep 3001

# Si no, iniciar la app
cd ~/projects/app-lb4/app
npm start

# O con PM2:
pm2 start app
```

---

### ❌ ERROR 3: "Access Denied" en /var/www/app/dist

**Síntoma**:
```
403 Forbidden
```

**Causa**: Permisos incorrectos en carpetas

**Solución**:
```bash
# Verificar permisos
ls -la /var/www/app/

# Corregir permisos
sudo chown -R www-data:www-data /var/www/app/
sudo chmod -R 755 /var/www/app/

# Reiniciar Apache
sudo systemctl restart apache2
```

---

### ❌ ERROR 4: "Infinite redirect"

**Síntoma**:
```
Redirect limit exceeded
```

**Causa**: RewriteRule mal configurada

**Solución**:
```bash
# Verificar VirtualHost
sudo cat /etc/apache2/sites-available/app.ejaniot.com.conf

# Asegúrarse que solo tiene UNA rewrite de HTTP→HTTPS
# Y UNA rewrite SPA en la sección HTTPS

# Verificar sintaxis
sudo apache2ctl configtest

# Reiniciar
sudo systemctl restart apache2
```

---

### ❌ ERROR 5: "No space left on device"

**Síntoma**:
```
npm ERR! no space available on disk
```

**Causa**: Disco lleno

**Solución**:
```bash
# Ver espacio disponible
df -h

# Limpiar logs
sudo journalctl --vacuum=2weeks

# Limpiar cache npm
npm cache clean --force

# Limpiar paquetes innecesarios
sudo apt autoremove -y
```

---

### ❌ ERROR 6: "Cannot GET /index.html"

**Síntoma**:
```
Cannot GET /index.html (desde Angular)
```

**Causa**: Angular no está configurado como SPA, faltan archivos o Apache no redirige rutas internas a `index.html`

**Solución**:
```bash
# Verificar que existen archivos
ls -la /var/www/app/dist/

# Si no existen, build y copiar
cd ~/projects/app-angular/app
ng build --production --base-href / --deploy-url /
sudo cp -r dist/app/* /var/www/app/dist/

# Verificar permisos
sudo chown -R www-data:www-data /var/www/app/dist/

# Reiniciar Apache
sudo systemctl restart apache2
```

Si el `build` ya está bien pero al recargar sigue dando 404, revisa que el VirtualHost tenga estas reglas en la sección `:443`:

```apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} -f [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^ - [L]
RewriteCond %{REQUEST_URI} !\.[a-zA-Z0-9]+$
RewriteRule ^ index.html [L]
```

Si aun asi no se refleja, ejecuta **Purge Everything** en Cloudflare y limpia cache/historial del navegador.

---

### ❌ ERROR 7: "CORS error"

**Síntoma**:
```
Access to XMLHttpRequest blocked by CORS policy
```

**Causa**: Headers CORS no configurados en Apache

**Solución**:
```bash
# Habilitar mod_headers
sudo a2enmod headers

# Si el VirtualHost es solo frontend estatico, evita resolver CORS en Apache.
# Configura CORS en tu backend/API real.

sudo nano /etc/apache2/sites-available/app.ejaniot.com.conf

# Reiniciar
sudo systemctl restart apache2
```

---

### ❌ ERROR 8: "Too many redirects"

**Síntoma**:
```
ERR_TOO_MANY_REDIRECTS
```

**Causa**: Redirect HTTP→HTTPS en loop

**Solución**:
```bash
# Ver VirtualHost configuration
sudo cat /etc/apache2/sites-available/app.ejaniot.com.conf

# Asegúrarse:
# - VirtualHost *:80 redirige a https
# - VirtualHost *:443 no redirige a https

# Desactivar conflicto de .htaccess
sudo a2enmod rewrite
sudo systemctl restart apache2
```

---

## 📋 Checklist de Configuración

```
✅ Apache instalado y corriendo
✅ Módulos habilitados: proxy, proxy_http, ssl, rewrite, headers
✅ Puertos 80 y 443 abiertos en firewall
✅ Node.js 18+ instalado
✅ Certbot instalado
✅ Certificados SSL generados para 3 dominios
✅ VirtualHosts creados para cada app
✅ Archivos estáticos Angular copiados a /var/www/*/dist/
✅ LoopBack 4 apps corriendo en puertos 3001, 3002, 3003
✅ PM2 configurado para iniciar apps automáticamente
✅ DNS Cloudflare apunta todos subdominios a 186.115.81.13
✅ Port forwarding Movistar :80/:443 → 192.168.1.102:80/:443
✅ HTTPS funciona para todos los subdominios
✅ Reverse Proxy funciona (/api/ → LoopBack)
✅ Angular SPA funciona (rewrites a index.html)
```

---

## 🚀 Próximos Pasos

1. **Agregar más apps**: Copiar estructura de VirtualHost y LoopBack
2. **Monitoreo**: Configurar alertas si Apache/apps se caen
3. **Backup**: Automatizar backup de /var/www y BD
4. **Logs**: Rotar logs automáticamente
5. **Dominio raíz**: Agregar www.ejaniot.com como portal

---

**¡Guía lista para implementar!** 🌐✨

Comienza con [PASO 1](#2-paso-1-preparación-e-instalación).
