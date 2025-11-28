# 💸 CostKiller – Asesino de Recursos Ociosos en AWS

¿Tu cuenta de AWS está llena de recursos que no usás? ¿Pagás por EC2s olvidadas, buckets vacíos y Lambdas zombis?  
**CostKiller** llega para salvarte el bolsillo.

---

## 🚀 ¿Qué es CostKiller?

CostKiller es una herramienta automatizada que escanea tu cuenta de AWS en busca de recursos ociosos y te genera un informe del **costo potencialmente ahorrado** si los eliminás.

Este proyecto está pensado como un ejemplo completo **DevOps-friendly** con:

- 🧠 **Python + boto3** para escanear servicios de AWS
- 🐳 **Docker** para empaquetar el analizador
- ☁️ **Lambda** para correrlo serverless
- ⚙️ **Terraform** para desplegar la infraestructura
- 🤖 **GitHub Actions** para escaneos automáticos periódicos
- 📊 **Frontend simple** para visualizar el informe de ahorro

---

## 📂 Estructura del proyecto
```
costkiller/
├── .github/
│   └── workflows/
│       └── scan.yml              # Pipeline para escaneo automático
├── infra/
│   └── terraform/                # Infraestructura AWS (Lambda, roles, etc.)
├── lambda/
│   └── Dockerfile                → Imagen Docker para testing/local o contenedor Lambda
│   └── docker-compose.yml
│   └── handler.py                # Lógica del CostKiller (usa boto3)
│   └── requirements.txt
├── frontend/
│   └── index.html                # Visual simple del ahorro de costos
│   └── script.js
├── scripts/
│   └── run_scan_local.py         # Para testear el escaneo localmente
├── data/
│   └── cost-report.json          # Reportes generados (dummy al principio)
├── README.md
└── .gitignore
```

---

## ⚙️ Cómo funciona

1. **Lambda** escanea los servicios AWS que elijas (EC2, S3, EBS, Lambda, etc.)
2. Detecta recursos sin uso reciente o sin actividad
3. Calcula un estimado del costo mensual de esos recursos
4. Genera un reporte JSON (y se puede visualizar en la web)
5. GitHub Actions lo corre automáticamente cada X días

---

## 📦 Requisitos

- Cuenta de AWS con permisos para describir recursos
- Python 3.9+
- AWS CLI configurado
- Terraform 1.4+
- Node.js (opcional para frontend)

---

## 🐳 Docker para testing local

### Requisitos

- Docker
- AWS CLI configurado (con el perfil adecuado, por ejemplo `default`)



## 🛠️ Cómo empezar

### 1. Clonar el proyecto
```bash
git clone https://github.com/tu-usuario/costkiller.git
cd costkiller
```

### 2. Testear localmente
```bash
cd lambda
pip install -r requirements.txt
python ../scripts/run_scan_local.py
```
ó
```bash
docker compose up --build
cat data/costkiller-report.json
```

### 3. Desplegar con Terraform
```bash
cd infra/terraform
terraform init
terraform apply
```

### 4. Acceder al reporte
Abrí `frontend/index.html` y visualizá el reporte generado.

---

## 🔐 Seguridad

CostKiller **no elimina recursos automáticamente**, solo los detecta y recomienda qué podés borrar.
Todo corre bajo el principio de read-only access salvo que vos decidas lo contrario.

---

## 💡 Roadmap

- Soporte para EC2, S3, EBS y Lambda
- Escaneo multi-región
- Dashboard dinámico con React
- Bot de Slack con recomendaciones automáticas
- Modo “Terminator”: borrar recursos bajo ciertas condiciones

---

## 🧠 Autor

Proyecto creado por @ddecampos como demostración técnica DevOps
✨ Inspirado en el caos presupuestario de las startups
