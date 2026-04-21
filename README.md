# 🚀 VELTRO ENTERPRISE - INFRAESTRUCTURA DOCKER

![Docker](https://img.shields.io/badge/Docker-Ready-blue?logo=docker)
![Status](https://img.shields.io/badge/Status-Production-green)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-blue)
![License](https://img.shields.io/badge/License-Private-red)
![Version](https://img.shields.io/badge/Version-1.0.0-orange)

---

## 📑 ÍNDICE

- [📋 Requisitos Previos](#-requisitos-previos)
- [🚀 Instalación y Puesta en Marcha](#-instalación-y-puesta-en-marcha)
- [🔧 Servicios y Puertos](#-servicios-y-puertos)
- [📊 Comandos Útiles](#-comandos-útiles)
- [🔄 Reinicio Completo](#-reinicio-completo-desde-cero)
- [🐛 Solución de Problemas Comunes](#-solución-de-problemas-comunes)
  - [Problema de known_hosts (claves SSH)](#-problema-de-known_hosts-claves-ssh)
- [📁 Estructura de Archivos](#-estructura-de-archivos)
- [🔐 Credenciales](#-credenciales)
- [📌 Notas Finales](#-notas-finales)

---

## 📋 REQUISITOS PREVIOS

> ⚠️ Asegurate de cumplir con estos requisitos antes de comenzar

| Requisito | Versión / Especificación |
|-----------|--------------------------|
| **Docker Desktop** | 4.0+ (Windows 10/11 Pro/Enterprise) |
| **PowerShell** | 5.1+ (recomendado) o CMD |
| **Git** | Opcional |
| **RAM** | 8 GB mínimo (16 GB recomendado) |
| **Disco** | 20 GB libres |
| **CPU** | 4 núcleos |

---

## 🚀 INSTALACIÓN Y PUESTA EN MARCHA

### 1. Clonar/Descargar el proyecto

```powershell
git clone <url-del-repositorio> Veltro_infra
cd Veltro_infra
2. Crear carpetas necesarias
# Desde PowerShell (como Administrador)
New-Item -ItemType Directory -Force -Path @(
    "data/db-master","data/db-slave","data/web","data/grafana",
    "data/prometheus","data/backup","data/fileserver",
    "logs/web","logs/db-master","logs/db-slave","logs/haproxy",
    "logs/backup","logs/waf","logs/monitoring"
) | Out-Null
3. Configurar archivo .env (opcional)
# Contraseñas (cambiar si se desea)
DB_ROOT_PASSWORD=MasterDB_V3ltr0_2025!
DB_SLAVE_ROOT_PASSWORD=SlaveDB_V3ltr0_2025!
DB_APP_PASSWORD=V3ltr0App_2025!
DB_REPLICATION_PASSWORD=Replicator_V3ltr0_2025!
GRAFANA_ADMIN_PASSWORD=Gr4f4n4_V3ltr0_2025!

# Puertos (opcional)
WEB_HTTP_PORT=8081
DB_MASTER_PORT=3316
DB_SLAVE_PORT=3307
4. Levantar toda la infraestructura
docker-compose up -d
docker-compose logs -f
5. Esperar la inicialización

⏱️ La primera vez puede tomar 2-3 minutos.

Start-Sleep -Seconds 90
6. Verificar funcionamiento
docker-compose ps

docker exec svveltrobds mysql -uroot -pSlaveDB_V3ltr0_2025! -e "SHOW SLAVE STATUS\G" | Select-String "Running"

docker exec svveltrobds mysql -uroot -pSlaveDB_V3ltr0_2025! -e "SELECT COUNT(*) FROM veltro_prod.equipos;"
🔧 SERVICIOS Y PUERTOS
Servicio	Contenedor	Puerto	Acceso
Web App	svveltroweb	8081	http://localhost:8081

WAF	veltrowaf	8088	http://localhost:8088

MySQL Master	svveltrobdm	3316	root / MasterDB_V3ltr0_2025!
MySQL Slave	svveltrobds	3307	root / SlaveDB_V3ltr0_2025!
HAProxy Escritura	sqlproxy	6033	Balanceo
HAProxy Lectura	sqlproxy	6032	Balanceo
HAProxy Stats	sqlproxy	8404	admin / admin
Prometheus	svveltromonit	9090	http://localhost:9090

Grafana	grafana	3000	admin / Gr4f4n4_V3ltr0_2025!
Backup SSH	svveltrobackup	2022	root
File Server	fileserver	2222	mlopez
Exporter Master	mysql-exporter-master	9104	Métricas
Exporter Slave	mysql-exporter-slave	9105	Métricas
📊 COMANDOS ÚTILES
🧩 Gestión
docker-compose ps
docker-compose logs svveltrobdm --tail 50
docker-compose restart svveltrobds
docker-compose stop
docker-compose start
docker-compose down
🗄️ Bases de datos
docker exec -it svveltrobdm mysql -uroot -pMasterDB_V3ltr0_2025!
docker exec -it svveltrobds mysql -uroot -pSlaveDB_V3ltr0_2025!
🔑 SSH
ssh -p 2022 root@localhost
ssh -p 2222 mlopez@localhost
📈 Monitoreo
curl http://localhost:9090/api/v1/targets
curl http://localhost:8404/stats
🔁 Replicación
docker exec svveltrobdm mysql -uroot -pMasterDB_V3ltr0_2025! -e "
CREATE DATABASE test_replica;
USE test_replica;
CREATE TABLE prueba (id INT, nombre VARCHAR(50));
INSERT INTO prueba VALUES (1, 'Test replicación');
"

Start-Sleep -Seconds 2

docker exec svveltrobds mysql -uroot -pSlaveDB_V3ltr0_2025! -e "USE test_replica; SELECT * FROM prueba;"
🔄 REINICIO COMPLETO (DESDE CERO)

⚠️ Elimina todos los datos.

docker-compose down -v
Remove-Item ".\data" -Recurse -Force
Remove-Item ".\logs" -Recurse -Force
docker-compose up -d
Start-Sleep -Seconds 90
🐛 SOLUCIÓN DE PROBLEMAS
Error: container unhealthy
docker logs svveltrobds
docker-compose restart svveltrobds
Error: Access denied
docker-compose rm -f svveltrobds
Error: Slave_SQL_Running: No
STOP SLAVE; START SLAVE;
🔑 PROBLEMA DE KNOWN_HOSTS
ssh-keygen -R "[localhost]:2022"
ssh-keygen -R "[localhost]:2222"
📁 ESTRUCTURA
Veltro_infra/
├── docker-compose.yml
├── .env
├── reset.ps1
├── README.md
├── config/
├── scripts/
├── build/
├── data/
└── logs/
🔐 CREDENCIALES
Servicio	Usuario	Contraseña
MySQL Master	root	MasterDB_V3ltr0_2025!
MySQL Slave	root	SlaveDB_V3ltr0_2025!
Grafana	admin	Gr4f4n4_V3ltr0_2025!
HAProxy	admin	admin
📌 NOTAS FINALES
Esperar 90 segundos tras iniciar
Verificar con docker-compose ps
Revisar logs si hay errores
Replicación automática
Backup con SSH sin contraseña
🏁 VELTRO ENTERPRISE

Infraestructura robusta, escalable y lista para producción 🚀
