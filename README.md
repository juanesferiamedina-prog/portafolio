# 📁 Portafolio Personal — Juan Esteban Feria Medina

Portafolio web personal desarrollado con **Astro**, diseñado para presentar mi experiencia, proyectos y habilidades como Analista de TI especializado en telecomunicaciones e infraestructura.

🔗 **Demo en vivo:** [tudominio.com](https://tudominio.com)

---

## 📸 Vista previa

![Hero del portafolio](public/preview.png)

---

## 🧱 Estructura del proyecto

```
portafolio/
├── public/
│   ├── icons/              # Iconos SVG de tecnologías
│   │   ├── core-financiero.svg
│   │   ├── docker.svg
│   │   ├── aws.svg
│   │   └── sql-server.svg
│   ├── foto.jpg            # Foto de perfil
│   ├── cv.pdf              # Currículum vitae descargable
│   └── favicon.ico
├── src/
│   ├── layouts/
│   │   └── Layout.astro    # Layout base (navbar + footer)
│   ├── pages/
│   │   └── index.astro     # Página principal del portafolio
│   └── styles/
│       └── global.css      # Estilos globales
├── astro.config.mjs
├── package.json
└── README.md
```

---

## 🚀 Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| [Astro](https://astro.build) | Framework principal |
| HTML5 | Estructura del contenido |
| CSS3 | Estilos y diseño visual |
| Google Fonts (Inter) | Tipografía |
| Simple Icons CDN | Iconos de tecnologías |

---

## ✨ Características

- **Diseño oscuro** con paleta cian sobre fondo `#0d1117`
- **Navbar sticky** con efecto glassmorphism al hacer scroll
- **Secciones:** Hero, Sobre mí, Tecnologías, Experiencia, Proyectos, Formación y Contacto
- **Timeline** para experiencia y formación
- **Grid de proyectos** con imagen, descripción, tags y links
- **Iconos SVG** de tecnologías desde CDN
- **Scroll suave** entre secciones
- **Hover animations** en cards y botones
- **Totalmente responsive**

---

## 🛠️ Instalación y uso local

### Requisitos previos

- [Node.js](https://nodejs.org/) v18 o superior
- npm o yarn

### Pasos

```bash
# 1. Clonar el repositorio
git clone https://github.com/juanestebanferiamedina/portafolio.git

# 2. Entrar a la carpeta
cd portafolio

# 3. Instalar dependencias
npm install

# 4. Iniciar servidor de desarrollo
npm run dev
```

El proyecto estará disponible en `http://localhost:4321`

### Otros comandos

```bash
# Construir para producción
npm run build

# Previsualizar build de producción
npm run preview
```

---

## 📂 Secciones del portafolio

### 🧑 Hero
Presentación principal con foto de perfil, nombre, cargo, ubicación y links de contacto rápido (Email, CV, GitHub, LinkedIn).

### 👤 Sobre mí
Descripción personal y profesional breve.

### ⚙️ Tecnologías
Iconos de las herramientas y tecnologías que manejo: PostgreSQL, MySQL, SQL Server, AWS, Docker y Core Financiero.

### 💼 Experiencia
Timeline con los cargos desempeñados, empresa, descripción y fechas.

### 🗂️ Proyectos
Cards con imagen, descripción, stack tecnológico y links a Demo y GitHub.

### 🎓 Formación
Timeline con títulos académicos obtenidos e institución.

### 📬 Contacto
Links directos a LinkedIn, GitHub y correo electrónico.

---

## 🎨 Personalización

Para cambiar el color principal del portafolio, busca en `src/styles/global.css` el valor `#2dd4bf` y sus variantes `rgba(45,212,191,...)` y reemplázalos por el color de tu preferencia.

Para actualizar la información personal, edita directamente `src/pages/index.astro`.

---

## 📄 Licencia

Este proyecto es de uso personal. Si deseas usarlo como base para tu propio portafolio, puedes hacerlo libremente dando crédito al autor.

---

## 👤 Autor

**Juan Esteban Feria Medina**
- 📍 Medellín, Colombia
- 📧 juanesferiamedina@gmail.com
- 💼 [LinkedIn](https://linkedin.com/in/juan-esteban-feria-medina-451387282/)
- 🐙 [GitHub](https://github.com/juanestebanferiamedina)
