
# Portal Interno de Sistemas — InnovaTech Solutions

## Descripción del proyecto

Este proyecto corresponde al portal interno de mantenimiento de la empresa **InnovaTech Solutions**.  
El portal es utilizado por el departamento de sistemas para consultar el estado general del sistema, publicar avisos internos y ejecutar scripts de mantenimiento y monitorización.

El control de versiones se gestiona mediante **Git local**, siguiendo buenas prácticas profesionales y manteniendo trazabilidad de los cambios.

---

## Estructura del proyecto

portalEmpresaGit/
├── index.html
├── styles.css
├── README.md
└── scripts/
├── backup.sh
└── monitor.py



---

## Descripción de los archivos

### index.html
Página principal del portal interno.  
Muestra:
- Estado actual del sistema
- Avisos internos importantes
- Información de versión en el pie de página

---

### styles.css
Hoja de estilos del portal.  
Define el formato visual del sitio, incluyendo:
- Tipografía
- Márgenes
- Colores del estado del sistema
- Estilo del pie de página

---

## Scripts de mantenimiento

### scripts/backup.sh
Script de copia de seguridad del sistema.

Funciones:
- Simula el inicio del proceso de backup
- Informa del progreso
- Finaliza indicando que el proceso se ha completado correctamente

#### Ejecución:
```bash
./scripts/backup.sh

## Auditoría de cambios

- Línea modificada: Estado del sistema
- Versión responsable: a3839e40 
- Motivo del cambio: Solicitud del responsable de sistemas para poner el portal en MANTENIMIENTO y actualizar aviso
