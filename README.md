# Blindaje Médico Quirúrgico — Landing Page

## Estructura de archivos

```
BMQ/
├── index.html          ← Página principal
├── styles.css          ← Estilos (tokens, componentes, responsive)
├── script.js           ← Navbar, scroll reveal, formularios, webhook
├── README.md
└── images/
    ├── hero_medico.png
    ├── logo.png
    ├── civil.png
    ├── penal.png
    ├── disciplinario.png
    ├── administrativo.png
    ├── precontractual.png
    ├── historia_clinica.png
    └── mediacion.png
```

## Configuración de webhooks (n8n)

Abra `script.js` y reemplace las dos URLs placeholder:

```js
// Formulario "Agendar reunión"
const WEBHOOK_URL = 'https://YOUR_N8N_WEBHOOK/reunion';

// Formulario "Solicitar cobertura"
const WEBHOOK_URL = 'https://YOUR_N8N_WEBHOOK/cobertura';
```

Ambos formularios envían JSON y tienen **fallback automático a WhatsApp** si el webhook no responde.

### Payload — Agendar reunión
```json
{
  "tipo": "reunion",
  "nombre": "Dr. Juan Pérez",
  "especialidad": "Cirugía plástica",
  "ciudad": "Medellín",
  "whatsapp": "+573001234567",
  "timestamp": "2025-03-01T10:00:00.000Z"
}
```

### Payload — Solicitud de cobertura
```json
{
  "tipo": "solicitud_cobertura",
  "paciente_nombre": "María García",
  "paciente_fecha_nac": "1985-06-15",
  "tipo_procedimiento": "Rinoplastia",
  "lugar_procedimiento": "Clínica Las Américas",
  "fecha_procedimiento": "2025-03-10",
  "profesional_nombre": "Dr. Juan Pérez",
  "profesional_whatsapp": "+573001234567",
  "plan_cobertura": "plus",
  "timestamp": "2025-03-01T10:00:00.000Z"
}
```

## Personalización rápida

| Variable | Ubicación | Descripción |
|----------|-----------|-------------|
| Número WhatsApp | `index.html` y `script.js` | Reemplazar `573000000000` |
| URL Webhook reunión | `script.js` línea ~46 | URL de n8n |
| URL Webhook cobertura | `script.js` línea ~96 | URL de n8n |
| Tarifas planes | `index.html` sección coberturas | Actualizar anualmente según IPC |

## Paleta de colores

| Token | Valor | Uso |
|-------|-------|-----|
| `--hero-bg` | `#0B1C2D` | Fondo hero y secciones oscuras |
| `--primary` | `#1E3A5F` | Color institucional principal |
| `--accent-gold` | `#B8933E` | Acentos, eyebrows, badges |
| `--accent` | `#C0C5CE` | Textos sobre fondo oscuro |

## Cómo agregar las imágenes

Coloque cada imagen en la carpeta `images/` con el nombre exacto indicado. El hero usa `hero_medico.png` como fondo con opacidad reducida (overlay oscuro institucional).
