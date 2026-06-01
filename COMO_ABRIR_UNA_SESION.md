# 🔍 Cómo Abrir una Sesión en Esta Carpeta

Cuando quieras trabajar en **apache-multiapp-guide** sin tener que dar contexto completo:

---

## 📍 Opción 1: Lectura Previa (Recomendado)

**En VS Code:**
1. Abre la carpeta: `V:\proyectos\apache-multiapp-guide`
2. Abre **INDEX.md** (5 minutos)
3. Decide tu situación
4. Abre el archivo correspondiente

**Luego escribe en el chat:**

```
Estoy en apache-multiapp-guide. Acabo de leer INDEX.md.
Mi situación: [ELIGE UNA]
- [ ] Necesito instalar y configurar Apache desde 0
- [ ] Necesito agregar un 4to subdominio
- [ ] Tengo un error en VirtualHost
- [ ] Necesito ayuda con LoopBack/Angular
```

---

## 📍 Opción 2: Resumen Rápido

**Copia esto en el chat:**

```
Estoy en V:\proyectos\apache-multiapp-guide

Mi objetivo: [ESCRIBE TU OBJETIVO]

Mi pregunta es: [ESCRIBE PREGUNTA]

Contexto:
- Servidor: 192.168.1.102 (ejaniot.com, IP dinámica)
- Apache: [¿Instalado? ¿Configurado?]
- Subdominios: [¿Cuáles quieres?]
- Problema: [Si hay uno]
```

---

## 📍 Opción 3: Para Problemas Específicos

**Si tienes un error:**

```
Estoy en apache-multiapp-guide, sección [README/PROJECT_SUMMARY/etc]

Ejecuté: [COMANDO QUE EJECUTASTE]

Error exacto:
[COPIA Y PEGA EL ERROR]

¿Cómo lo resuelvo?
```

---

## 🎯 Flujos de Trabajo Rápidos

### "Quiero empezar desde 0"
1. Lee `INDEX.md` → "Guía Rápida según Situación" → "Si NUNCA has usado Apache"
2. Lee `README.md` completo
3. Comienza con PASO 1
4. Pregunta al chat si algo no funciona

### "Necesito un 4to subdominio"
1. Lee `README.md` PASO 4 (VirtualHosts)
2. Copia la estructura para app.ejaniot.com
3. Personaliza para tu nuevo subdominio (ej: apps.ejaniot.com)
4. Aplica en Apache
5. Pregunta si hay dudas

### "Mi app no funciona"
1. Lee `README.md` PASO 9: Troubleshooting
2. Busca el error que ves
3. Sigue pasos de solución
4. Si persiste, pregunta al chat con error exacto

### "Quiero cambiar puertos"
1. Lee `MISERVER_APACHE.md` sección "Apps Configuradas"
2. Personaliza puertos (3001, 3002, 3003)
3. Actualiza configuración Apache
4. Reinicia servicios

---

## ❓ Preguntas que Deberías Tener Respuesta

**Antes de escribir**, verifica que puedas responder:

```
[ ] ¿Dónde estoy? (Qué sección de qué archivo)
[ ] ¿Qué intento hacer? (Objetivo claro)
[ ] ¿Qué salió mal? (Error exacto, no interpretación)
[ ] ¿Qué comandos ejecuté? (Para reproducir)
[ ] ¿Qué intenté para solucionarlo? (Ya lo probé?)
```

**Con esto podré ayudarte mejor** ✅

---

## 📋 Checklist para Buena Sesión

```
Antes de preguntar:
[ ] Tengo abierta la carpeta apache-multiapp-guide
[ ] He leído INDEX.md o PROJECT_SUMMARY.md
[ ] Conozco mi situación (instalando/configurando/debuggeando)
[ ] Tengo el error EXACTO (no resumen)
[ ] Tengo los comandos que ejecuté
[ ] He intentado los pasos de Troubleshooting (README PASO 9)
[ ] Sé qué versión de Apache/Node tengo
```

---

## 🚀 Ejemplos de Buenos Mensajes

### ✅ Buen Mensaje
```
Estoy en apache-multiapp-guide.

Ejecuté: sudo apache2ctl configtest

Error:
AH00526: Syntax error on line 42 of /etc/apache2/sites-available/app.ejaniot.com.conf
Invalid command 'SSLEngine', perhaps misspelled or defined by a module that's not loaded?

¿Qué módulo falta?
```

### ❌ Mensaje Vago
```
Apache no funciona
Ayuda!
```

---

## 📞 Cuando Contactar

**NO necesitas contexto si:**
- Tienes error específico
- Ejecutaste comando exacto
- Sabes línea del error
- Describiste qué intentas

**Proporciona contexto si:**
- Es pregunta general
- No hay error (solo duda)
- Necesitas entender concepto
- Quieres validar enfoque

---

## 🎓 Estructura Rápida de Archivos

Para referencia rápida:

| Archivo | Para |
|---------|------|
| **INDEX.md** | Orientación general |
| **README.md** | Guía paso a paso |
| **PROJECT_SUMMARY.md** | Entender arquitectura |
| **MISERVER_APACHE.md** | Tu configuración específica |
| **.gitignore** | Protección de credenciales |

---

## 🆘 Problemas Comunes en Chat

### "No entiendo la arquitectura"
→ Lee `PROJECT_SUMMARY.md` sección "🏗️ Arquitectura"

### "Tengo que crear un 4to subdominio"
→ Lee `README.md` PASO 4, luego copia estructura

### "Apache está lento"
→ Lee `MISERVER_APACHE.md` sección "Monitoreo"

### "Certificados SSL no funcionan"
→ Lee `README.md` sección 9, ERROR 1-3

### "PM2 no está manteniendo apps vivas"
→ Lee `README.md` PASO 6.1

---

## ✨ Consejos Finales

1. **Lee primero**: Antes de preguntar, busca en los docs
2. **Sé específico**: "Error en línea X" es mejor que "no funciona"
3. **Copia exacto**: Errores exactos, no interpretados
4. **Menciona intento**: "Intenté X, Y, Z y no funcionó"
5. **Proporciona contexto**: Qué LoopBack version, Apache version, OS

---

**¡Listo para ayudarte!** 🚀

**Estructura recomendada para mensajes:**
```
Estoy en [ARCHIVO], leyendo [SECCIÓN]

Objetivo: [QUÉ INTENTO HACER]

Ejecuté: [COMANDO]

Resultado: [ERROR O OUTPUT]

¿Cuál es el siguiente paso?
```
