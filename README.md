# 🔬 RED SCIENCE
### Plataforma web de divulgación científica | React · Vite · PWA

<p align="center">
  <img src="public/icons/logo.png" alt="RED SCIENCE Logo" width="110" />
</p>

<p align="center">
  <strong>Una experiencia web para explorar los avances, protagonistas y desafíos de la ciencia, tecnología e innovación en Colombia.</strong>
</p>

<p align="center">
  <a href="https://22carlosnarvaez.github.io/React/">
    <img src="https://img.shields.io/badge/🌐_Aplicación-Demo-2563EB?style=for-the-badge" alt="Aplicación web" />
  </a>
  <a href="https://github.com/22CarlosNarvaez/React">
    <img src="https://img.shields.io/badge/GitHub-Repositorio-181717?style=for-the-badge&logo=github" alt="Repositorio GitHub" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/Bootstrap-5-7952B3?style=flat-square&logo=bootstrap&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/PWA-Enabled-5A0FC8?style=flat-square&logo=pwa&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-En%20desarrollo-success?style=flat-square" />
</p>

---

## 📑 Tabla de contenidos

- [1. Descripción del proyecto](#-1-descripción-del-proyecto)
- [2. Objetivos](#-2-objetivos-del-proyecto)
- [3. Características principales](#-3-características-principales)
- [4. Interfaz gráfica](#-4-interfaz-gráfica)
- [5. Arquitectura del proyecto](#-5-arquitectura-del-proyecto)
- [6. Funcionamiento de los módulos](#-6-funcionamiento-de-los-módulos)
- [7. Navegación y rutas](#-7-navegación-y-rutas)
- [8. Tecnologías utilizadas](#-8-tecnologías-utilizadas)
- [9. Instalación y ejecución](#-9-instalación-y-ejecución)
- [10. Scripts disponibles](#-10-scripts-disponibles)
- [11. Arquitectura PWA](#-11-arquitectura-pwa)
- [12. Integración y consumo de API](#-12-integración-y-consumo-de-api)
- [13. Despliegue y automatización](#-13-despliegue-y-automatización)
- [14. Estado actual y mejoras futuras](#-14-estado-actual-y-mejoras-futuras)
- [15. Autor](#-15-autor)

---

## 🔬 1. Descripción del proyecto

**RED SCIENCE** es una aplicación web progresiva (Progressive Web App) desarrollada con React, orientada a la presentación de información sobre los avances científicos, tecnológicos y de innovación en Colombia.

La plataforma reúne diferentes módulos de información en una interfaz moderna, organizada y adaptable. Su contenido permite visualizar iniciativas científicas, consultar perfiles de personas relacionadas con el desarrollo científico y experimentar con el consumo de servicios externos mediante una API REST.

El proyecto integra conceptos fundamentales del desarrollo frontend moderno, incluyendo arquitectura basada en componentes, navegación mediante rutas, manejo de estados, consumo de servicios HTTP, persistencia local de preferencias y configuración de aplicaciones web progresivas.

La aplicación está construida bajo una estructura modular que facilita el mantenimiento del código y permite ampliar sus funcionalidades sin comprometer la organización general del proyecto.

### Información general

| Propiedad | Descripción |
|---|---|
| Nombre | RED SCIENCE |
| Tipo | Aplicación web progresiva (PWA) |
| Categoría | Desarrollo web / Divulgación científica |
| Frontend | React |
| Herramienta de construcción | Vite |
| Estilos | Bootstrap 5 |
| Navegación | React Router DOM |
| API externa | Rick and Morty API |
| Despliegue | GitHub Pages |
| Estado | En desarrollo |

## 🎯 2. Objetivos del proyecto

### Objetivo general

Desarrollar una aplicación web moderna y adaptable que permita presentar información relacionada con la ciencia, la tecnología y la innovación, aplicando tecnologías actuales de desarrollo frontend y principios de organización modular.

### Objetivos específicos

- Implementar interfaces mediante componentes reutilizables de React.
- Organizar el código mediante separación de funcionalidades y responsabilidades.
- Construir un sistema de navegación utilizando React Router DOM.
- Desarrollar formularios con validaciones y manejo de estados.
- Implementar un sistema de personalización visual con temas claro y oscuro.
- Consumir información desde una API REST externa.
- Incorporar funcionalidades de búsqueda, filtrado y paginación.
- Configurar capacidades PWA para mejorar la disponibilidad e instalación de la aplicación.
- Automatizar el proceso de compilación y publicación mediante GitHub Actions.

## ✨ 3. Características principales

RED SCIENCE integra diferentes funcionalidades que permiten explorar la información y utilizar los componentes de la aplicación.

### 🧪 Módulo de divulgación científica

La página principal presenta seis tarjetas informativas relacionadas con temas de interés científico y tecnológico en Colombia:

| Tarjeta | Contenido |
|---|---|
| Misiones Científicas | Bioeconomía, alimentación, transición energética, soberanía sanitaria y ciencia para la paz. |
| Soberanía Sanitaria | Iniciativas y proyectos relacionados con investigación y desarrollo en salud. |
| Becas sin Endeudamiento | Información sobre oportunidades de formación de alto nivel. |
| Ciencia con Enfoque Territorial | Indicadores relacionados con investigadores y grupos de investigación. |
| Inteligencia Artificial | Información sobre políticas y desarrollo de inteligencia artificial. |
| Pendientes y Críticas | Indicadores y desafíos de la investigación y el desarrollo científico. |

### 👥 Módulo de perfiles científicos

La sección `Props` presenta perfiles de personas relacionadas con diferentes avances científicos.

Características:

- Presentación mediante tarjetas individuales.
- Fotografía o avatar con iniciales como alternativa.
- Nombre y cargo de cada persona.
- Etiquetas temáticas.
- Descripción de sus aportes científicos.
- Distribución adaptable mediante Bootstrap.

### 🔌 Módulo de consumo de API

La sección `API` permite consultar personajes de Rick and Morty mediante una solicitud HTTP a un servicio externo.

Incluye:

- Consulta de información mediante `fetch`.
- Búsqueda de personajes por nombre.
- Actualización de resultados mientras se escribe.
- Indicadores de carga.
- Manejo de errores.
- Mensajes cuando no existen coincidencias.
- Tarjetas con imágenes e información de personajes.
- Paginación dinámica.
- Cancelación de solicitudes anteriores mediante `AbortController`.

### 🔐 Sistema de autenticación visual

Incluye tres pantallas relacionadas con la gestión de acceso:

- Inicio de sesión.
- Registro de usuarios.
- Recuperación de contraseña.

Los formularios incorporan validaciones básicas, estados de carga y mensajes de retroalimentación.

**Importante:** La autenticación es demostrativa. No existe conexión con un backend, base de datos ni sistema real de sesiones. El registro no crea usuarios y la recuperación de contraseña no envía correos electrónicos.

### 🌗 Sistema de temas

La aplicación permite alternar entre dos apariencias:

- Tema claro.
- Tema oscuro.

El sistema:

- Detecta la preferencia visual del dispositivo.
- Permite cambiar manualmente el tema.
- Actualiza el atributo `data-bs-theme` del documento.
- Guarda la selección en `localStorage`.
- Recupera la preferencia al volver a abrir la aplicación.

### 🔎 Buscador inteligente

El encabezado incorpora un buscador de navegación que permite encontrar secciones y opciones disponibles.

Características:

- Búsqueda por palabras clave.
- Comparación sin distinguir mayúsculas ni tildes.
- Sugerencias dinámicas.
- Coincidencias ordenadas por relevancia.
- Navegación mediante teclado.
- Acceso directo a las rutas encontradas.

Cuando no existe una coincidencia, genera una ruta de búsqueda general `/search?q=...`, cuya pantalla todavía está pendiente de implementación.

### 📱 Aplicación web progresiva (PWA)

La configuración PWA incorpora:

- Manifiesto de aplicación.
- Iconos de instalación.
- Icono adaptable (*maskable*).
- Registro automático del service worker.
- Actualización automática del service worker.
- Recursos precargados mediante Workbox.
- Configuración para instalación en dispositivos compatibles.

---

## 🎨 4. Interfaz gráfica

RED SCIENCE utiliza una interfaz construida con componentes de React y herramientas de diseño de Bootstrap 5.

La experiencia visual está organizada alrededor de una navegación superior, contenido central y pie de página.

### Identidad visual

- Nombre de marca: RED SCIENCE.
- Iconografía relacionada con la ciencia.
- Tarjetas con bordes redondeados.
- Jerarquía visual mediante títulos, subtítulos y textos descriptivos.
- Colores adaptables al tema seleccionado.
- Diseño responsive para diferentes dispositivos.

### Estructura de la interfaz

| Elemento | Componente | Responsabilidad |
|---|---|---|
| Encabezado | `Header.jsx` | Marca, navegación y controles. |
| Contenido principal | `Main.jsx` | Presentación de información científica. |
| Perfiles | `Props.jsx` | Presentación de perfiles científicos. |
| Consumo de API | `Api.jsx` | Consulta y visualización de personajes. |
| Buscador | `SearchBar.jsx` | Búsqueda inteligente de destinos. |
| Cambio de tema | `ThemeToggle.jsx` | Alternancia de apariencia. |
| Pie de página | `Footer.jsx` | Sección inferior de la aplicación. |
| Botón reutilizable | `Boton.jsx` | Componente de botón de ejemplo. |

### Captura de la aplicación

La configuración PWA incluye una captura de pantalla declarada en `public/PWA.png`.

![Captura de configuración PWA](public/PWA.png)

---

## 🏗️ 5. Arquitectura del proyecto

El proyecto utiliza una arquitectura modular organizada por funcionalidades (*feature-based architecture*), separando los componentes según su responsabilidad dentro de la aplicación.

La estructura diferencia los módulos funcionales, los recursos gráficos, los componentes compartidos y los archivos de configuración.

### Estructura general del repositorio

```text
React/
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── public/
│   ├── PWA.png
│   ├── descarga.png
│   ├── descargab.png
│   ├── favicon.svg
│   │
│   └── icons/
│       ├── icon-192.png
│       ├── icon-512.png
│       ├── icon-maskable-512.png
│       ├── icons.svg
│       └── logo.png
│
├── src/
│   │
│   ├── assets/
│   │   ├── hero.png
│   │   ├── react.svg
│   │   └── vite.svg
│   │
│   ├── features/
│   │   │
│   │   ├── auth/
│   │   │   └── components/
│   │   │       ├── ForgotPassword.jsx
│   │   │       ├── Login.jsx
│   │   │       └── Register.jsx
│   │   │
│   │   └── landing/
│   │       └── components/
│   │           ├── Api.jsx
│   │           ├── Boton.jsx
│   │           ├── Footer.jsx
│   │           ├── Header.jsx
│   │           ├── Main.jsx
│   │           ├── Navitems.js
│   │           ├── Props.jsx
│   │           ├── SearchBar.jsx
│   │           └── ThemeToggle.jsx
│   │
│   ├── shared/
│   │   └── hooks/
│   │       └── useTheme.js
│   │
│   ├── App.jsx
│   └── main.jsx
│
├── .gitignore
├── .oxlintrc.json
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
└── README.md
```

### 5.1. Directorio `src/`

Es el núcleo de la aplicación. Contiene la lógica de React, los componentes, las funcionalidades y los recursos utilizados durante el desarrollo.

#### `src/features/`

Agrupa los módulos funcionales de la aplicación.

**Módulo `auth/`**

Contiene los componentes asociados a los formularios de autenticación:

| Archivo | Función |
|---|---|
| `Login.jsx` | Gestiona el formulario de inicio de sesión. |
| `Register.jsx` | Gestiona el formulario de registro y sus validaciones. |
| `ForgotPassword.jsx` | Gestiona la solicitud visual de recuperación de contraseña. |

**Módulo `landing/`**

Contiene los componentes correspondientes a la interfaz principal y sus funcionalidades complementarias.

| Archivo | Función |
|---|---|
| `Api.jsx` | Consume la API externa y muestra sus resultados. |
| `Boton.jsx` | Componente de botón de ejemplo. |
| `Footer.jsx` | Construye el pie de página. |
| `Header.jsx` | Construye el encabezado y la navegación. |
| `Main.jsx` | Presenta el contenido científico de la página principal. |
| `Navitems.js` | Centraliza los enlaces, menús y palabras clave de navegación. |
| `Props.jsx` | Presenta los perfiles científicos. |
| `SearchBar.jsx` | Implementa el buscador inteligente. |
| `ThemeToggle.jsx` | Permite alternar entre los temas visuales. |

#### `src/shared/`

Almacena funcionalidades compartidas que pueden ser utilizadas por diferentes módulos.

**`hooks/useTheme.js`**

Implementa un hook personalizado de React para administrar el tema visual.

Sus responsabilidades son:

- Obtener el tema guardado.
- Detectar la preferencia del sistema.
- Administrar el estado mediante `useState`.
- Actualizar el tema mediante `useEffect`.
- Persistir la selección en `localStorage`.
- Exponer la función `toggleTheme`.

#### `src/assets/`

Contiene recursos gráficos utilizados por los componentes de la aplicación.

Incluye imágenes y recursos SVG.

### 5.2. Archivos principales

| Archivo | Responsabilidad |
|---|---|
| `App.jsx` | Define las rutas y la estructura general de la interfaz. |
| `main.jsx` | Inicializa React y carga los estilos y scripts de Bootstrap. |
| `index.html` | Define el documento HTML, metadatos y punto de montaje. |
| `vite.config.js` | Configura Vite, la ruta base y el plugin PWA. |
| `package.json` | Define dependencias, información y scripts del proyecto. |
| `package-lock.json` | Mantiene bloqueadas las versiones de dependencias. |
| `.oxlintrc.json` | Contiene la configuración del analizador Oxlint. |
| `.gitignore` | Define los archivos y directorios excluidos de Git. |

### 5.3. Flujo arquitectónico

El funcionamiento general sigue esta secuencia:

```text
                 index.html
                     |
                     v
                  main.jsx
                     |
                     v
                   App.jsx
                     |
              React Router DOM
                     |
          +----------+----------+
          |          |          |
          v          v          v
        Landing    Auth       Shared
          |          |          |
          v          v          v
       Main.jsx    Login      useTheme
       Props.jsx   Register      |
       Api.jsx     Forgot        |
          |          |          |
          +----------+----------+
                     |
                     v
             Interfaz de usuario
```

### 5.4. Responsabilidades y separación de módulos

La organización permite mantener responsabilidades diferenciadas:

- **Presentación:** componentes encargados de representar información.
- **Navegación:** administración de rutas y destinos.
- **Estado:** manejo de información mediante hooks de React.
- **Persistencia local:** almacenamiento de preferencias visuales.
- **Integración externa:** consumo de datos mediante solicitudes HTTP.
- **Configuración:** herramientas de construcción, PWA y despliegue.

Esta separación facilita la incorporación de nuevos módulos y reduce el acoplamiento entre funcionalidades.

---

## 🧭 6. Funcionamiento de los módulos

### 6.1. Inicialización de React

El archivo `main.jsx` utiliza `createRoot` para montar la aplicación en el elemento `root` definido en `index.html`.

También incorpora:

- `StrictMode` de React.
- Estilos de Bootstrap.
- JavaScript de Bootstrap.
- El componente principal `App`.

### 6.2. Sistema de navegación

`App.jsx` utiliza `BrowserRouter`, `Routes` y `Route` de React Router DOM.

La propiedad `basename="/React"` permite que las rutas funcionen correctamente cuando la aplicación está publicada bajo el subdirectorio de GitHub Pages.

### 6.3. Navegación centralizada

`Navitems.js` define los destinos principales, las opciones de menú y las palabras clave asociadas.

Este archivo es utilizado tanto por `Header.jsx` como por `SearchBar.jsx`, evitando duplicar la configuración de navegación.

### 6.4. Búsqueda inteligente

`SearchBar.jsx` utiliza:

- `useState` para controlar la consulta y las sugerencias.
- `useMemo` para calcular coincidencias.
- `useNavigate` para cambiar de ruta.
- Normalización de texto para ignorar tildes y mayúsculas.
- Eventos de teclado para seleccionar sugerencias.

### 6.5. Gestión del tema

El hook `useTheme.js` mantiene el estado del tema y sincroniza su valor con el documento HTML.

La preferencia se guarda utilizando la clave `theme` en el almacenamiento local.

### 6.6. Gestión de formularios

Los módulos de autenticación utilizan estados locales para controlar los datos introducidos, los errores y los indicadores de carga.

En el registro también se verifica que la contraseña tenga al menos seis caracteres y que coincida con su confirmación.

---

## 🗺️ 7. Navegación y rutas

La aplicación utiliza React Router DOM 7 para administrar las diferentes vistas.

| Ruta | Componente | Descripción |
|---|---|---|
| `/` | `Main.jsx` | Página principal de RED SCIENCE. |
| `/props` | `Props.jsx` | Perfiles de personas relacionadas con la ciencia. |
| `/api` | `Api.jsx` | Consumo de la API de Rick and Morty. |
| `/login` | `Login.jsx` | Inicio de sesión demostrativo. |
| `/register` | `Register.jsx` | Registro demostrativo. |
| `/forgot-password` | `ForgotPassword.jsx` | Recuperación de contraseña demostrativa. |
| Cualquier otra ruta | Vista 404 | Página no encontrada. |

**Nota:** La ruta `/search` todavía no cuenta con una vista implementada. Las opciones de perfil, configuración, notificaciones, ayuda y términos del menú también están pendientes de funcionalidad.

---

## 🧰 8. Tecnologías utilizadas

El desarrollo de RED SCIENCE integra diferentes herramientas del ecosistema JavaScript.

| Tecnología | Versión declarada | Aplicación |
|---|---|---|
| React | 19.2.8 | Construcción de componentes. |
| React DOM | 19.2.8 | Renderizado de la interfaz. |
| Vite | 8.3.0 | Desarrollo y compilación. |
| React Router DOM | 7.18.4 | Navegación entre rutas. |
| Bootstrap | 5.3.8 | Diseño responsive y componentes visuales. |
| JavaScript | ES Modules | Lógica e interactividad. |
| styled-components | 6.6.0 | Dependencia disponible para estilos basados en componentes. |
| vite-plugin-pwa | 2.0.0 | Configuración PWA. |
| Workbox | Integrado mediante el plugin PWA | Precarga y gestión de recursos del service worker. |
| Oxlint | 1.81.0 | Análisis estático del código. |

---

## ⚙️ 9. Instalación y ejecución

Para ejecutar RED SCIENCE en un entorno local, sigue estos pasos.

### Requisitos previos

- Node.js 20.19+ o 22.12+.
- npm.
- Git.
- Editor de código recomendado: Visual Studio Code.

### Paso 1. Clonar el repositorio

```bash
git clone https://github.com/22CarlosNarvaez/React.git
```

### Paso 2. Ingresar al proyecto

```bash
cd React
```

### Paso 3. Instalar dependencias

```bash
npm install
```

### Paso 4. Ejecutar el servidor de desarrollo

```bash
npm run dev
```

Vite iniciará el servidor local y mostrará en la terminal la dirección para acceder a la aplicación.

### Paso 5. Abrir en el navegador

Accede a la dirección local que proporciona Vite, normalmente:

```text
http://localhost:5173/
```

---

## 📦 10. Scripts disponibles

El proyecto cuenta con los siguientes comandos definidos en `package.json`.

| Comando | Descripción |
|---|---|
| `npm run dev` | Ejecuta el servidor de desarrollo. |
| `npm run build` | Genera los archivos optimizados para producción. |
| `npm run preview` | Permite previsualizar la compilación. |
| `npm run lint` | Ejecuta el análisis estático con Oxlint. |

### Compilación de producción

```bash
npm run build
```

Los archivos generados se almacenan en:

```text
dist/
```

### Previsualización

```bash
npm run preview
```

### Análisis del código

```bash
npm run lint
```

---

## 📱 11. Arquitectura PWA

RED SCIENCE incorpora capacidades de Progressive Web App mediante `vite-plugin-pwa`.

La configuración se encuentra en `vite.config.js`.

### Configuración principal

| Propiedad | Configuración |
|---|---|
| Plugin | `VitePWA` |
| Registro | `autoUpdate` |
| Ruta base | `/React/` |
| Scope | `/React/` |
| Start URL | `/React/` |
| Display | `standalone` |
| Theme color | `#000000` |
| Background color | `#ffffff` |

### Recursos PWA

Dentro de `public/icons/` se encuentran los recursos utilizados para la instalación:

- `icon-192.png`: icono de 192 × 192 píxeles.
- `icon-512.png`: icono de 512 × 512 píxeles.
- `icon-maskable-512.png`: icono adaptable a diferentes máscaras.
- `logo.png`: logotipo de la aplicación.
- `PWA.png`: captura de pantalla declarada en el manifiesto.

### Service Worker y Workbox

La configuración utiliza:

- Registro automático de actualizaciones.
- Precarga de archivos JavaScript, JSX, CSS, HTML e imágenes.
- Recursos incluidos explícitamente en la configuración.
- Gestión de recursos para mejorar la disponibilidad de la aplicación.

### Instalación

Para instalar la aplicación en un dispositivo compatible:

1. Accede a la aplicación mediante HTTPS o desde `localhost`.
2. Abre las opciones de instalación del navegador.
3. Selecciona instalar aplicación, si el navegador ofrece esa posibilidad.

**Observación técnica:** El manifiesto PWA tiene configurado actualmente el nombre `Lumora` y el nombre corto `Lumora`, mientras que la interfaz y el documento HTML utilizan la identidad RED SCIENCE. Esta configuración puede unificarse en futuras actualizaciones.

---

## 🌐 12. Integración y consumo de API

Uno de los módulos prácticos del proyecto es el consumo de la API pública de Rick and Morty.

**Servicio utilizado:**

https://rickandmortyapi.com/

**Endpoint principal:**

```text
https://rickandmortyapi.com/api/character
```

### Parámetros de consulta

| Parámetro | Función |
|---|---|
| `page` | Número de página que se desea consultar. |
| `name` | Nombre del personaje que se desea buscar. |

### Ejemplo de solicitud

```javascript
fetch(
  `https://rickandmortyapi.com/api/character?page=1&name=rick`
)
```

### Proceso de consulta

1. El usuario introduce el nombre de un personaje.
2. El estado de búsqueda se actualiza.
3. Se espera un intervalo de 400 milisegundos antes de consultar.
4. Se realiza una petición HTTP utilizando `fetch`.
5. La respuesta se transforma a formato JSON.
6. Se actualizan los personajes y la cantidad de páginas.
7. React renderiza los resultados en tarjetas.

### Manejo de estados

El módulo utiliza los siguientes estados:

- `characters`: personajes obtenidos.
- `search`: término de búsqueda.
- `page`: página actual.
- `totalPages`: cantidad total de páginas.
- `loading`: indicador de carga.
- `error`: información de errores.

También implementa `AbortController` para cancelar solicitudes anteriores cuando cambia la consulta o la página.

---

## 🚀 13. Despliegue y automatización

El proyecto está publicado mediante GitHub Pages y utiliza GitHub Actions para automatizar el proceso de construcción y despliegue.

### Aplicación publicada

**RED SCIENCE:**

https://22carlosnarvaez.github.io/React/

### Repositorio

https://github.com/22CarlosNarvaez/React

### Integración continua y despliegue

El archivo de automatización se encuentra en:

```text
.github/workflows/deploy.yml
```

El flujo se ejecuta cuando se realiza un `push` a la rama `main` o cuando se inicia manualmente.

### Etapas del flujo CI/CD

```text
       Push a la rama main
                |
                v
       Descargar repositorio
                |
                v
        Configurar Node.js
                |
                v
       Instalar dependencias
             npm ci
                |
                v
       Construir aplicación
          npm run build
                |
                v
      Configurar GitHub Pages
                |
                v
        Subir carpeta dist
                |
                v
        Publicar aplicación
                |
                v
          GitHub Pages
```

### Tecnologías de automatización

- GitHub Actions.
- Node.js 20.
- npm.
- Vite.
- GitHub Pages.

### Publicación manual

Si deseas generar la versión de producción localmente:

```bash
npm run build
```

Posteriormente, los archivos de `dist/` pueden utilizarse para realizar el despliegue en un servicio de alojamiento compatible.

---

## 🚧 14. Estado actual y mejoras futuras

RED SCIENCE cuenta con una base funcional para continuar desarrollando nuevas características.

Las siguientes mejoras permitirían ampliar las capacidades del proyecto:

| Área | Mejora propuesta |
|---|---|
| Backend | Implementar una API propia para gestionar usuarios y datos. |
| Autenticación | Incorporar inicio de sesión y registro reales. |
| Seguridad | Implementar autenticación segura y gestión de sesiones. |
| Recuperación | Integrar un servicio de envío de correos electrónicos. |
| Base de datos | Almacenar información de usuarios y contenido. |
| Búsqueda | Crear una página de resultados para `/search`. |
| Navegación | Completar las opciones de perfil, configuración y notificaciones. |
| PWA | Unificar el nombre de instalación y la identidad visual. |
| Contenido | Ampliar la información sobre ciencia y tecnología en Colombia. |
| Interfaz | Continuar mejorando accesibilidad y experiencia responsive. |

---

## 👨‍💻 15. Autor

**Carlos Andres Castro Jaramillo**

Desarrollador del proyecto RED SCIENCE.

Este proyecto representa la aplicación práctica de conocimientos relacionados con desarrollo frontend, arquitectura de componentes, navegación web, consumo de servicios externos y aplicaciones web progresivas.

### Información del desarrollador

| Dato | Información |
|---|---|
| Autor | Carlos Andres Castro Jaramillo |
| Usuario de GitHub | `@22CarlosNarvaez` |
| Proyecto | RED SCIENCE |
| Tecnologías principales | React, JavaScript, Vite y Bootstrap |
| Repositorio | [GitHub - RED SCIENCE](https://github.com/22CarlosNarvaez/React) |
| Aplicación | [Ver RED SCIENCE](https://22carlosnarvaez.github.io/React/) |

### Enlaces

- **GitHub:** https://github.com/22CarlosNarvaez
- **Repositorio del proyecto:** https://github.com/22CarlosNarvaez/React
- **Aplicación publicada:** https://22carlosnarvaez.github.io/React/

---

<p align="center">
  <strong>🔬 RED SCIENCE</strong>
  <br />
  <em>La ciencia, la tecnología y la innovación como motores de transformación.</em>
  <br /><br />
  Desarrollado por <strong>Carlos Andres Castro Jaramillo</strong>.
</p>
