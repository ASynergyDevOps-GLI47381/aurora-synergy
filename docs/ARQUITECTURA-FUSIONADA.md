# 🏗️ ARQUITECTURA FUSIONADA AURORA-NEXUS
## Compilamiento Técnico: Aurora-Synergy + TutorIA = UNIFIED SYSTEM

**Documento Técnico de Integración**
**Fecha:** 11 de Noviembre de 2025
**Versión:** 1.0
**Estado:** Listo para Implementación

---

## 📋 TABLA DE CONTENIDOS

1. Análisis de Compatibilidad
2. Arquitectura Unificada
3. Estructura de Carpetas
4. Integración de Bases de Datos
5. Endpoints y APIs
6. Flujo de Autenticación Unificado
7. Roadmap de Migración
8. Comandos de Deployment

---

## 1. ANÁLISIS DE COMPATIBILIDAD ✅

### Aurora-Synergy (B2B - Empleabilidad)
- **Frontend:** HTML/CSS/JavaScript (GitHub Pages)
- **Backend:** NO REQUIERE (Landing Page estática)
- **Base de Datos:** Cloud (Mercado Pago)
- **Autenticación:** Email + Teléfono verificado

### TutorIA (B2C - Educación)
- **Frontend:** React/TypeScript + Shadcn UI
- **Backend:** Flask + Python 3.11
- **Base de Datos:** SQLite (migrar a PostgreSQL)
- **Autenticación:** JWT + OAuth

### Conclusión: ✅ 100% Compatible
Ambos sistemas pueden coexistir en una única aplicación monorepo.

---

## 2. ARQUITECTURA UNIFICADA 🏛️

```
AURORA-NEXUS (Monorepo)
├── frontend/ (React + TypeScript)
│   ├── src/
│   │   ├── modules/
│   │   │   ├── aurora-synergy/ (B2B)
│   │   │   ├── tutoria/ (B2C)
│   │   │   └── shared/ (Componentes comunes)
│   │   ├── pages/
│   │   ├── components/
│   │   └── hooks/
│   └── public/
├── backend/ (Flask + Python)
│   ├── app/
│   │   ├── modules/
│   │   │   ├── aurora/ (B2B APIs)
│   │   │   ├── tutores/ (B2C APIs)
│   │   │   └── auth/ (Autenticación unificada)
│   │   ├── models/
│   │   ├── routes/
│   │   └── config/
│   └── requirements.txt
├── docs/
│   ├── ARQUITECTURA-FUSIONADA.md (este archivo)
│   ├── API-DOCUMENTATION.md
│   └── DEPLOYMENT.md
└── docker-compose.yml
```

---

## 3. ESTRUCTURA DE CARPETAS UNIFICADA 📁

### Frontend (React/TypeScript)
```typescript
// src/modules/aurora-synergy/
  ├── components/
  │   ├── DashboardAurora.tsx
  │   ├── PredictionChart.tsx
  │   └── EmployeeRiskList.tsx
  ├── pages/
  │   ├── AuroraHome.tsx
  │   ├── AuroraDemo.tsx
  │   └── AuroraPricing.tsx
  └── services/
      └── auroraAPI.ts

// src/modules/tutoria/
  ├── components/
  │   ├── TutorList.tsx
  │   ├── TutorFormModal.tsx
  │   └── TutorDetailView.tsx
  ├── pages/
  │   ├── TutoriaHome.tsx
  │   ├── MyTutors.tsx
  │   └── TutorMarketplace.tsx
  └── services/
      └── tutoriaAPI.ts

// src/shared/
  ├── components/
  │   ├── Navigation.tsx
  │   ├── Footer.tsx
  │   └── AuthModal.tsx
  ├── hooks/
  │   ├── useAuth.ts
  │   ├── useUser.ts
  │   └── useTheme.ts
  └── utils/
      └── api-client.ts
```

### Backend (Flask)
```python
# app/modules/aurora/
  ├── __init__.py
  ├── models.py (Modelo de Empleados, Predicciones)
  ├── routes.py (API endpoints /api/aurora/*)
  ├── services.py (Lógica de predicción)
  └── utils.py

# app/modules/tutores/
  ├── __init__.py
  ├── models.py (Modelo de Tutores)
  ├── routes.py (API endpoints /api/tutores/*)
  ├── services.py (Lógica de gestión de tutores)
  └── utils.py

# app/modules/auth/
  ├── __init__.py
  ├── models.py (Usuario, JWT)
  ├── routes.py (POST /api/auth/register, /login)
  ├── jwt_handler.py
  └── oauth.py
```

---

## 4. INTEGRACIÓN DE BASES DE DATOS 🗄️

### Antes (Separado)
```
Aurora-Synergy → Mercado Pago (Pagos)
TutorIA → SQLite (Datos)
```

### Después (Unificado)
```
AURORA-NEXUS
├── PostgreSQL (Base de datos principal)
│   ├── users (Tabla unificada)
│   ├── aurora_employees (Datos B2B)
│   ├── aurora_predictions (Predicciones)
│   ├── tutores (Datos B2C)
│   ├── tutores_sessions (Sesiones)
│   └── subscriptions (Suscripciones + Pagos)
├── Redis (Cache + Sessions)
└── Mercado Pago API (Procesamiento de pagos)
```

### Schema SQL Unificado
```sql
-- Tabla usuarios unificada
CREATE TABLE users (
    id INT PRIMARY KEY,
    email VARCHAR(255) UNIQUE,
    phone VARCHAR(20) UNIQUE,
    nombre VARCHAR(255),
    role ENUM('admin', 'empresa', 'estudiante', 'tutor'),
    created_at TIMESTAMP,
    verified_at TIMESTAMP
);

-- Tabla de suscripciones
CREATE TABLE subscriptions (
    id INT PRIMARY KEY,
    user_id INT,
    plan ENUM('free', 'aurora_pro', 'tutoria_pro'),
    stripe_customer_id VARCHAR(255),
    status ENUM('active', 'cancelled', 'past_due'),
    created_at TIMESTAMP
);
```

---

## 5. ENDPOINTS Y APIs UNIFICADAS 🔌

### Autenticación Compartida
```bash
POST /api/auth/register
{
  "email": "user@example.com",
  "password": "secure_password",
  "phone": "+52 XXXXXXXXX",
  "role": "empresa" | "estudiante"
}

POST /api/auth/login
{
  "email": "user@example.com",
  "password": "secure_password"
}
```

### Aurora-Synergy Endpoints
```bash
GET /api/aurora/dashboard
GET /api/aurora/predictions/{employee_id}
POST /api/aurora/upload-employees
GET /api/aurora/retention-actions
```

### TutorIA Endpoints
```bash
GET /api/tutores/list
POST /api/tutores/create
PUT /api/tutores/{id}
DELETE /api/tutores/{id}
POST /api/tutores/{id}/publish
```

---

## 6. FLUJO DE AUTENTICACIÓN UNIFICADO 🔐

```
1. Usuario accede a aurora-nexus.com
2. Sistema detecta: ¿Es B2B (Aurora) o B2C (TutorIA)?
3. Redirige a login único
4. Genera JWT token
5. Token contiene: user_id, email, role, permissions
6. Frontend redirige a dashboard correcto
   - Si role = 'empresa' → /aurora/dashboard
   - Si role = 'estudiante' → /tutoria/dashboard
```

---

## 7. ROADMAP DE MIGRACIÓN 🗺️

### FASE 1: Preparación (2 días)
- [ ] Crear repositorio monorepo
- [ ] Configurar TypeScript + Flask boilerplate
- [ ] Migrar componentes React de TutorIA
- [ ] Crear estructura de carpetas unificada

### FASE 2: Integración Base de Datos (2 días)
- [ ] Configurar PostgreSQL
- [ ] Crear schema SQL unificado
- [ ] Migrar datos de SQLite a PostgreSQL
- [ ] Configurar Redis

### FASE 3: Autenticación Unificada (1 día)
- [ ] Implementar JWT en Flask
- [ ] Crear módulo auth compartido
- [ ] Integrar con ambos frontends
- [ ] Testing de login/register

### FASE 4: Integración de APIs (2 días)
- [ ] Adaptar endpoints Aurora para nueva estructura
- [ ] Adaptar endpoints TutorIA para nueva estructura
- [ ] Testing de APIs
- [ ] Documentación

### FASE 5: Testing y Deploy (2 días)
- [ ] Testing E2E
- [ ] Deploy a staging
- [ ] Deploy a producción
- [ ] Monitoreo

---

## 8. COMANDOS DE DEPLOYMENT 🚀

### Local Development
```bash
# Clonar y setup
git clone https://github.com/ASynergyDevOps-GLI47381/aurora-nexus
cd aurora-nexus

# Backend
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py

# Frontend (otra terminal)
cd ../frontend
npm install
npm run dev
```

### Docker
```bash
docker-compose up -d
# Acceder a http://localhost:3000
```

### Producción
```bash
docker-compose -f docker-compose.prod.yml up -d
# URL: https://aurora-nexus.com
```

---

## 📊 ESTADO ACTUAL

✅ **COMPLETADO:**
- Landing page Aurora-Synergy (GitHub Pages)
- Plan estratégico (Google Sheets)
- Mercado Pago integrado
- Calendly configurado
- Autenticación básica

⏳ **EN PROGRESO:**
- Compilamiento técnico (este documento)
- Integración de bases de datos
- APIs unificadas

⏹ **PRÓXIMO:**
- Email campaign (generar primeras ventas)
- Dashboard unificado
- Marketplace de tutores

---

## 🎯 BENEFICIOS DE LA FUSIÓN

1. **Un solo punto de entrada** → aurora-nexus.com
2. **Autenticación centralizada** → Mismo usuario para ambos servicios
3. **Base de datos unificada** → Mejor análisis de datos
4. **Monetización cruzada** → Usuarios B2B pueden ser B2C
5. **Reducción de costos** → Una sola infraestructura
6. **Escalabilidad mejorada** → Arquitectura moderna

---

## 📞 CONTACTO

**Desarrollador:** Jorge Gamarra
**Email:** gamarrajr1406@gmail.com
**WhatsApp:** +52 9987737863

---

**Última actualización:** 11 de Noviembre de 2025
**Siguiente revisión:** 18 de Noviembre de 2025
