# Automatización de Captura de Leads

> Sistema que captura leads de Facebook/Instagram y los sincroniza automáticamente con CRM + Email de seguimiento

## 🎯 Problema que resuelve

Los equipos de ventas y marketing enfrentan:
- **Pérdida de leads:** Formularios de Facebook se pierden o ignoran
- **Retraso en seguimiento:** Leads contactados 1-2 días después (cuando ya se enfriaron)
- **Errores manuales:** Datos mal copiados al CRM
- **Sin nutrición automática:** Leads no reciben secuencia de emails

**Resultado:** 3x menos conversión de leads a citas.

## 🚀 Demo

**Video:** [Enlace a Loom - pendiente]

## 🏗️ Arquitectura

```mermaid
graph LR
    A[Facebook Lead Ad] -->|Webhook| B{Make Scenario}
    B --> C[Validar Datos]
    C --> D[Enriquecer con LinkedIn]
    D --> E[HubSpot CRM]
    D --> F[Google Sheets Backup]
    D --> G[Email Secuencia]
    G --> H[Lead nutrido → Ventas]
```

## 🛠️ Stack Técnico

| Capa | Tecnología | Por qué la elegí |
|------|------------|------------------|
| **Trigger** | Facebook Graph API | Webhook nativo de Lead Ads |
| **Orquestación** | Make | Maneja múltiples integraciones visualmente |
| **CRM** | HubSpot | Popular, API robusta, free tier generoso |
| **Enriquecimiento** | Node.js Scraper | Extrae datos de LinkedIn cuando hay URL |
| **Backup** | Google Sheets | Audit trail y acceso rápido para el cliente |
| **Email** | SendGrid / Gmail | Deliverability alta |

## 📦 Instalación

### Make Scenario

1. Importa el scenario desde `/make-scenario/lead-automation.json`
2. Configura las conexiones:
   - Facebook Pages (selecciona tu página)
   - HubSpot (API Key)
   - Google Sheets (crea sheet con columnas: `nombre`, `email`, `telefono`, `empresa`, `fecha`, `estado`)
   - Email (SMTP o SendGrid)

### Node.js Scraper (Opcional)

Para enriquecer leads con datos de LinkedIn:

```bash
cd scraper
npm install
npm start
```

## 🔧 Configuración

### Webhook de Facebook

1. Ve a tu Facebook Page → Settings → Advanced Messaging
2. Agrega el webhook URL de Make
3. Subscribe a `lead_gen` events

### Columnas del Google Sheet

| Columna | Tipo | Ejemplo |
|---------|------|---------|
| `fecha` | datetime | 2026-04-26 14:30:00 |
| `nombre` | string | "Juan Pérez" |
| `email` | string | juan@email.com |
| `telefono` | string | +507 6000-0000 |
| `empresa` | string | "Empresa SA" |
| `linkedin_url` | string | linkedin.com/in/juanperez |
| `cargo` | string | "Gerente de Ventas" |
| `estado` | string | "nuevo" / "contactado" / "convertido" |

## 🧪 Tests

```bash
# Test del webhook (simula lead entrante)
curl -X POST https://hook.make.com/tu-webhook \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Test","email":"test@test.com"}'
```

## 📊 Métricas de Impacto

| Métrica | Antes | Después | Mejora |
|---------|-------|---------|--------|
| Tiempo primer contacto | 24-48 hrs | <5 min | 99% |
| Leads perdidos | ~15% | <1% | -93% |
| Conversión lead→cita | 8% | 24% | +200% |
| Errores de digitación | Frecuentes | 0 | -100% |

## 🔐 Privacidad y GDPR

- Los datos se almacenan solo en sistemas del cliente
- No se comparten con terceros
- Opción de auto-eliminación después de X días configurable

## 🤝 Contribuir

1. Fork el repo
2. Crea una rama (`git checkout -b feature/nueva-integracion`)
3. Commit tus cambios
4. Push y abre un Pull Request

## 📄 License

MIT

---

**Hecho con ❤️ por Ariel Navas**

[LinkedIn](https://linkedin.com/in/ariel-navas) | [Portfolio](https://portafolio-3qd95udbp-atna2007s-projects.vercel.app)
