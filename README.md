# 📋 Sistema de Flujo de Aprobaciones

**Sistema de Gestión de Solicitudes y Aprobaciones con Firma Digital Integrada**

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-2.3+-green.svg)](https://flask.palletsprojects.com/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0+-orange.svg)](https://sqlalchemy.org)
[![License](https://img.shields.io/badge/License-Apache%202.0-yellow.svg)](LICENSE)

## 🚀 Características Principales

### 📝 Gestión de Solicitudes
- **Creación de solicitudes** con múltiples archivos adjuntos
- **Códigos de instrucción** para categorización
- **Soporte para archivos** PDF, DOC, DOCX, XLS, XLSX, MSG
- **Sistema de urgencias** con priorización automática
- **Búsqueda y filtrado** avanzado de solicitudes

### ✅ Flujos de Aprobación
- **Esquemas de aprobación** configurables por grupo de trabajo
- **Aprobación secuencial** con orden personalizable
- **Estados de solicitud**: Pendiente, Aprobada, Rechazada, En Edición
- **Dashboard específico** para aprobadores
- **Modificación de rutas** de aprobación (solo Admin)

### ✍️ Firma Digital
- **Integración con BigSigner** para firma digital certificada
- **Dos métodos de firma**:
  - Carga manual de archivos firmados
  - Firma digital directa via BigSigner
- **Validación de DNI** del firmante
- **Verificación de integridad** de documentos PDF
- **Soporte para TAG [FIRMA]** en documentos

### 👥 Sistema de Usuarios y Roles
- **4 roles principales**:
  - **Operator**: Crear solicitudes
  - **Approver**: Aprobar y firmar documentos
  - **Admin**: Gestión completa del sistema
  - **Controller**: Seguimiento y control
- **Grupos de trabajo** con permisos específicos
- **Autenticación segura** con bloqueo por intentos fallidos
- **Gestión de contraseñas** con reset automático

### 📊 Reportes y Seguimiento
- **Dashboard ejecutivo** por rol de usuario
- **Estadísticas** de operaciones y aprobaciones
- **Reportes de progreso** y tiempos de procesamiento
- **Seguimiento** de archivos pendientes de firma
- **Auditoría completa** de acciones del sistema

## 🏗️ Arquitectura Técnica

### Stack Tecnológico
```
Frontend:  HTML5, Bootstrap, JavaScript (Vanilla)
Backend:   Flask (Python), SQLAlchemy ORM
Database:  SQLite (desarrollo), PostgreSQL (producción)
Scheduler: APScheduler para tareas automáticas
Email:     Flask-Mail con SMTP
Files:     Gestión de archivos con validación
```

### Estructura del Proyecto
```
approval_flow/
├── app/
│   ├── models/          # Modelos SQLAlchemy
│   ├── views/           # Controladores Flask
│   ├── forms/           # Formularios WTForms
│   ├── utils/           # Utilidades y servicios
│   ├── static/          # CSS, JS, imágenes
│   ├── data/            # parquet data 
│   └── templates/       # Templates HTML
├── uploads/            # Archivos adjuntos
└── admin-script.py     # Herramientas CLI
```


## 📈 Características del Sistema

### Gestión de Archivos
- **Tipos permitidos**: PDF, DOC, DOCX, XLS, XLSX, MSG
- **Validación** de integridad y tipo MIME
- **Backup automático** de archivos firmados
- **Organización** por carpetas de solicitud

### Roles y Permisos
- **Operator**: Crear y editar solicitudes propias
- **Approver**: Aprobar solicitudes y firmar documentos
- **Admin**: Gestión completa de usuarios y configuración
- **Controller**: Seguimiento y reportes del sistema

### Flujos de Aprobación
- **Configurables** por grupo de trabajo
- **Secuenciales** con orden específico de aprobadores
- **Modificables** por administradores (incluso en proceso)
- **Estados claros**: Pendiente → Aprobada → Firmada

## 🤝 Contribución

1. **Fork** el proyecto
2. **Crea** una rama (`git checkout -b feature/nueva-funcionalidad`)
3. **Commit** cambios (`git commit -m 'Agregar nueva funcionalidad'`)
4. **Push** a la rama (`git push origin feature/nueva-funcionalidad`)
5. **Abre** un Pull Request

### Estándares de Código
- **PEP 8** para Python
- **Comentarios** en español para lógica de negocio
- **Tests** para nuevas funcionalidades
- **Documentación** actualizada

## 📝 Changelog

### [v1.0.0] - 2025-09-26
- ✅ **Sistema básico** de flujo de aprobaciones
- ✅ **Integración** con BigSigner para firma digital
- ✅ **Gestión** de usuarios con 4 roles
- ✅ **Dashboard** específico por rol
- ✅ **Notificaciones** automáticas por email
- ✅ **Reportes** básicos de progreso
- ✅ **Validación** de archivos y firmas
- ✅ **Admin CLI** para gestión del sistema


## 📄 Licencia

Este proyecto está licenciado bajo la Licencia Apache 2.0 - ver el archivo [LICENSE](LICENSE) para detalles.

---

<div align="center">

**Desarrollado para optimizar procesos de aprobación empresarial**

[![Built with Flask](https://img.shields.io/badge/Built%20with-Flask-green.svg)](https://flask.palletsprojects.com/)
[![Made with Python](https://img.shields.io/badge/Made%20with-Python-blue.svg)](https://python.org)

</div>
