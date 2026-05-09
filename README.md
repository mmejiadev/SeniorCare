# 🏥 Senior Care - Sistema de Monitoreo de Pacientes

Sistema web de monitoreo en tiempo real para residencias de adultos mayores, con integración de dispositivos wearables (relojes inteligentes) para seguimiento de constantes vitales.

## 📋 Características Principales

### ✅ Implementadas en Frontend

- **Dashboard Principal** - Vista general con métricas clave
- **Monitoreo en Tiempo Real** - Constantes vitales actualizadas desde dispositivos
- **Sistema de Alertas** - Notificaciones automáticas para valores críticos
- **Perfiles de Pacientes** - Información médica completa
- **Gráficos Estadísticos** - Visualización de tendencias (diario, semanal, mensual, anual)
- **Búsqueda y Filtros** - Localización rápida de pacientes
- **Diseño Responsive** - Adaptable a móviles, tablets y desktop
- **Código de Colores** - Sistema visual de prioridades (verde/amarillo/rojo)

### 📊 Datos Monitoreados

1. **Frecuencia Cardíaca** - Latidos por minuto
2. **Presión Arterial** - Sistólica/Diastólica
3. **Temperatura Corporal** - En grados Celsius
4. **Nivel de Oxígeno** - Saturación (SpO2)
5. **Nivel de Glucosa** - Para pacientes diabéticos

### 👤 Información de Pacientes

- Datos personales (nombre, edad, habitación)
- Tipo de sangre
- Alergias registradas
- Condiciones médicas
- Historial de medicación
- Contactos de emergencia

## 🗂️ Estructura del Proyecto

```
senior-care/
├── public/
│   └── index.html              # HTML principal
├── src/
│   ├── components/
│   │   └── SeniorCareDashboard.jsx  # Componente principal
│   ├── styles/
│   │   └── SeniorCare.css      # Estilos CSS
│   ├── App.jsx                 # Componente raíz
│   └── index.js                # Entry point
├── package.json
└── README.md
```

## 🚀 Instalación y Configuración

### Prerequisitos

- Node.js (v14 o superior)
- npm o yarn

### Pasos de Instalación

1. **Clonar o crear el proyecto**
```bash
npx create-react-app senior-care
cd senior-care
```

2. **Instalar dependencias**
```bash
npm install lucide-react recharts
```

3. **Copiar los archivos**
   - `SeniorCareDashboard.jsx` → `src/components/`
   - `SeniorCare.css` → `src/styles/`
   - Actualizar `App.jsx` e `index.html`

4. **Ejecutar el proyecto**
```bash
npm start
```

La aplicación estará disponible en `http://localhost:3000`

## 📦 Dependencias

```json
{
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "lucide-react": "^0.263.1",
    "recharts": "^2.5.0"
  }
}
```

### Bibliotecas Utilizadas

- **React** - Framework JavaScript para UI
- **Lucide React** - Iconos modernos
- **Recharts** - Gráficos interactivos
- **CSS Puro** - Estilos sin dependencias adicionales

## 🎨 Componentes Principales

### 1. SeniorCareDashboard
Componente principal que contiene toda la aplicación.

### 2. StatCard
Tarjetas de estadísticas con métricas clave.

### 3. PatientCard
Tarjeta individual de paciente con información resumida.

### 4. PatientDetailView
Modal con información detallada del paciente.

## 🔧 Personalización

### Modificar Colores de Estado

En `SeniorCare.css`, busca las clases:
- `.status-good` - Pacientes con valores normales
- `.status-warning` - Pacientes que requieren atención
- `.status-critical` - Pacientes en estado crítico

### Agregar Nuevos Signos Vitales

1. En `SeniorCareDashboard.jsx`, actualiza el objeto `vitals`:
```javascript
vitals: {
  heartRate: 85,
  bloodPressure: "145/90",
  // Agregar nuevo valor aquí
  newVital: 120
}
```

2. Agregar componente visual en la sección de vitales

### Modificar Rangos de Alerta

Busca la función `getStatusBadge()` y ajusta la lógica según tus necesidades.

## 🌐 Integración con Backend (Próximos Pasos)

### APIs a Implementar

```javascript
// Endpoints sugeridos
GET    /api/patients              // Listar pacientes
GET    /api/patients/:id          // Detalle de paciente
GET    /api/patients/:id/vitals   // Constantes vitales
POST   /api/alerts                // Crear alerta
GET    /api/stats                 // Estadísticas generales
```

### Conexión con Dispositivos IoT

Los relojes inteligentes deberán enviar datos en formato JSON:

```json
{
  "patientId": "123",
  "timestamp": "2024-01-20T10:30:00Z",
  "vitals": {
    "heartRate": 75,
    "bloodPressure": "120/80",
    "temperature": 36.6,
    "oxygenLevel": 98,
    "glucoseLevel": 100
  }
}
```

## 📱 Características Responsive

- **Desktop** (> 1024px) - Grid de 3 columnas
- **Tablet** (768px - 1024px) - Grid de 2 columnas
- **Mobile** (< 768px) - Grid de 1 columna

## 🔐 Seguridad (A Implementar)

- [ ] Autenticación de usuarios
- [ ] Roles y permisos (admin, enfermera, médico)
- [ ] Encriptación de datos sensibles
- [ ] Logs de acceso y cambios
- [ ] Cumplimiento HIPAA/GDPR

## 📈 Roadmap

### Fase 1 - Frontend ✅ (Actual)
- [x] Dashboard principal
- [x] Visualización de pacientes
- [x] Gráficos estadísticos
- [x] Sistema de alertas
- [x] Diseño responsive

### Fase 2 - Backend (Próximo)
- [ ] API REST con Node.js/Express
- [ ] Base de datos (PostgreSQL/MongoDB)
- [ ] Autenticación JWT
- [ ] WebSockets para tiempo real
- [ ] Integración con dispositivos IoT

### Fase 3 - Avanzado
- [ ] Sistema de medicación
- [ ] Calendario de citas
- [ ] Reportes en PDF
- [ ] Notificaciones push
- [ ] App móvil (React Native)
- [ ] Dashboard para familiares
- [ ] Inteligencia artificial para predicción de riesgos

## 🤝 Contribución

Este es un proyecto en desarrollo. Sugerencias de mejora:

1. Optimización de rendimiento
2. Tests unitarios
3. Accesibilidad (WCAG 2.1)
4. Internacionalización (i18n)
5. Modo oscuro

## 📄 Licencia

Proyecto educativo - Uso libre

## 👨‍💻 Soporte

Para dudas o sugerencias sobre el desarrollo, contacta al equipo de desarrollo.

---

**Versión:** 1.0.0  
**Última actualización:** Enero 2025  
**Estado:** En desarrollo activo 🚧