# Tasky 📝
### Un gestor de tareas personal simple y minimalista

**Autor:** Franco Dionofrio  
**Carrera:** Desarrollo de Software  
**Fecha:** 15 de julio de 2026  

---

## 📝 Descripción del Proyecto

**Tasky** es una aplicación web sencilla diseñada para gestionar tareas diarias mediante un tablero visual interactivo. Permite crear, categorizar y mover tareas entre diferentes columnas de estado, guardando toda la información localmente de manera persistente.

---

## 🛠️ Tecnologías

*   **Frontend:** HTML5, CSS vanilla y JavaScript (interacciones y manipulación del DOM).
*   **Backend:** Node.js con Express para la API REST.
*   **Base de Datos:** SQLite3 (base de datos local en archivo).

---

## 🚀 Cómo Levantar el Proyecto

Sigue estos sencillos pasos para iniciar la aplicación localmente:

### Requisitos Previos

*   Tener instalado [Node.js](https://nodejs.org/) (versión 16 o superior).
*   Tener instalado [Git](https://git-scm.com/) (para clonar el repositorio).

### Paso 1: Descargar el Repositorio y Abrir la Carpeta

Clona el repositorio y entra en la carpeta del proyecto ejecutando:

```bash
git clone https://github.com/Noversal/final-ingenieria-software.git
cd final-ingenieria-software
```

*(Si descargaste el proyecto como archivo ZIP, descomprímelo y abre una terminal dentro de la carpeta extraída).*

### Paso 2: Instalar Dependencias

Instala los módulos necesarios ejecutando:

```bash
npm install
```

*(Esto instalará `express` y `sqlite3`)*.

### Paso 3: Iniciar el Servidor

Ejecuta el siguiente comando para levantar la aplicación:

```bash
npm start
```

Al iniciarse, el servidor creará automáticamente un archivo llamado `database.sqlite` en la raíz del proyecto para guardar los datos.

### Paso 4: Abrir en el Navegador

Abre tu navegador web e ingresa a:

👉 **[http://localhost:3000](http://localhost:3000)**