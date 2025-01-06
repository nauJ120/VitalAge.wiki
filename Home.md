# VitalAge

## **Índice**

1. [Inicio (Home)](#inicio)
2. [Características Principales](#características-principales)
3. [Guía de Configuración](#guía-de-configuración)
4. [Arquitectura del Sistema](#arquitectura-del-sistema)
5. [Contribuciones](#contribuciones)
6. [FAQ (Preguntas Frecuentes)](#faq-preguntas-frecuentes)
7. [Contacto](#contacto)

---

## **Inicio**

Bienvenido a la Wiki de **VitalAge**, una solución integral para la gestión de hogares geriátricos. Este proyecto combina tecnología móvil y servicios en la nube para optimizar procesos relacionados con la administración de residentes, medicamentos, actividades y nutrición en un hogar geriátrico.

Esta wiki te ayudará a:
- Comprender las funcionalidades clave del sistema.
- Configurar correctamente el entorno para trabajar con la aplicación.
- Contribuir al desarrollo del proyecto.
- Resolver dudas frecuentes.

---

## **Características Principales**

### Administración de Residentes
- Registro completo de datos personales y médicos.
- Consulta y actualización de información en tiempo real.

### Control de Medicamentos
- Registro de medicamentos asociados a cada residente.
- Programación de horarios y alertas automáticas para su administración.

### Gestión Nutricional
- Registro de indicadores clave como peso, IMC e historial nutricional.
- Visualización gráfica del progreso de los residentes.

### Dashboard Informativo
- Resumen de datos críticos sobre el estado del hogar geriátrico.
- Visualización de alertas y métricas clave.

### Agenda y Actividades
- Planificación de terapias grupales y actividades recreativas.
- Registro de asistencia y evaluaciones.

---

## **Guía de Configuración**

### Requisitos Previos

- **Software necesario**:
  - Android Studio.
  - Java Development Kit (JDK) 8 o superior.
  - Dispositivo Android o emulador configurado.
- **Accesos requeridos**:
  - Cuenta en Firebase para autenticar y administrar servicios de backend.

### Pasos para Configurar el Proyecto

1. **Clonar el repositorio**:
   ```bash
   git clone https://github.com/usuario/proyecto-tesis.git
   ```

2. **Abrir el proyecto en Android Studio**:
   - Abre Android Studio y selecciona la carpeta del proyecto descargado.

3. **Configurar Firebase**:
   - Accede a [Firebase Console](https://console.firebase.google.com/) y crea un nuevo proyecto.
   - Descarga el archivo `google-services.json` desde Firebase.
   - Coloca el archivo `google-services.json` dentro de la carpeta `app` de tu proyecto.

4. **Instalar dependencias**:
   - Asegúrate de que el archivo `build.gradle` contiene todas las dependencias necesarias:
     ```gradle
     implementation platform('com.google.firebase:firebase-bom:32.0.0')
     implementation 'com.google.firebase:firebase-auth'
     implementation 'com.google.firebase:firebase-database'
     implementation 'com.google.firebase:firebase-storage'
     ```

5. **Ejecutar la aplicación**:
   - Conecta un dispositivo físico o inicia un emulador desde Android Studio.
   - Haz clic en **Run** para compilar y ejecutar la aplicación.

---

## **Arquitectura del Sistema**

### Diseño Arquitectónico

VitalAge sigue una arquitectura cliente-servidor basada en la nube. Los componentes principales son:

#### Cliente:
- Aplicación móvil desarrollada en Kotlin.
- Diseño responsivo enfocado en la experiencia del usuario (UI/UX).

#### Servidor:
- **Firebase**:
  - Autenticación de usuarios (Firebase Auth).
  - Base de datos en tiempo real para sincronización de datos.
  - Almacenamiento de archivos para registros multimedia.

---

## **Contribuciones**

### Cómo Contribuir

1. **Haz un fork del repositorio**:
   ```bash
   git fork https://github.com/usuario/proyecto-tesis.git
   ```

2. **Crea una nueva rama**:
   ```bash
   git checkout -b feature/nueva-funcionalidad
   ```

3. **Realiza los cambios necesarios y súbelos a tu rama**:
   ```bash
   git commit -m "Añadida nueva funcionalidad"
   git push origin feature/nueva-funcionalidad
   ```

4. **Abre un pull request** en el repositorio principal.

### Normas para Contribuir
- Sigue el estilo de codificación definido en el proyecto.
- Documenta cualquier cambio importante en los módulos existentes.
- Escribe pruebas unitarias para nuevas funcionalidades.

---

## **FAQ (Preguntas Frecuentes)**

### ¿Qué versiones de Android son compatibles?
La aplicación soporta Android 7.0 (API 24) y versiones superiores.

### ¿Puedo usar otro backend en lugar de Firebase?
No se recomienda, ya que la arquitectura está optimizada para Firebase.

### ¿Qué hago si encuentro un bug?
Por favor, abre un ticket en la sección de "Issues" del repositorio y proporciona:
- Una descripción detallada del problema.
- Pasos para reproducirlo.
- Capturas de pantalla si es posible.

---

## **Contacto**

Si tienes dudas o sugerencias, puedes contactarnos a través de [correo electrónico](mailto:contacto@vitalage.com).
