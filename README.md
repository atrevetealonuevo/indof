# BrandCorp - Sitio Web de Branding Corporativo

Un sitio web profesional y moderno para una empresa especializada en branding corporativo, diseñado con tecnologías web estándar y optimizado para dispositivos móviles.

## 🚀 Características

### ✨ Diseño y UX
- **Landing page espectacular** con hero section de alto impacto
- **Diseño 100% responsivo** (mobile-first)
- **Animaciones suaves** y transiciones profesionales
- **Interfaz moderna** con TailwindCSS
- **Tipografía profesional** con Google Fonts (Inter)

### 🛠 Funcionalidades
- **Botón flotante de WhatsApp** en todas las páginas
- **Formulario de contacto** integrado con Formspree
- **Validación de formularios** en tiempo real
- **Navegación suave** entre secciones
- **Menú móvil** responsive
- **Animaciones de scroll** para mejor experiencia

### 📱 Secciones Incluidas
1. **Hero Section** - Impacto visual inmediato
2. **Servicios** - 6 servicios principales con iconos
3. **Casos de Éxito** - Testimonios y proyectos destacados
4. **Sobre Nosotros** - Historia y proceso de trabajo
5. **Call to Action** - Conversión optimizada
6. **Contacto** - Formulario y información de contacto
7. **Footer** - Enlaces y redes sociales

## 🔧 Tecnologías Utilizadas

- **HTML5** - Estructura semántica
- **CSS3** - Estilos personalizados
- **JavaScript ES6+** - Interactividad
- **TailwindCSS** - Framework CSS utility-first
- **Font Awesome** - Iconografía profesional
- **Google Fonts** - Tipografía moderna
- **Formspree** - Manejo de formularios

## 📁 Estructura del Proyecto

```
brandcorp-website/
├── index.html          # Página principal
├── style.css           # Estilos personalizados
├── script.js           # JavaScript funcional
├── README.md           # Documentación
└── .gitignore          # Archivos a ignorar en Git
```

## 🚀 Instalación y Configuración

### 1. Clonar el Repositorio

```bash
git clone https://github.com/tu-usuario/brandcorp-website.git
cd brandcorp-website
```

### 2. Configurar Formspree

1. Ve a [Formspree.io](https://formspree.io) y crea una cuenta
2. Crea un nuevo formulario
3. Copia el endpoint de tu formulario
4. En `index.html`, reemplaza `YOUR_FORM_ID` con tu ID real:

```html
<form id="contact-form" action="https://formspree.io/f/TU_FORM_ID" method="POST">
```

### 3. Configurar WhatsApp

En `index.html` y `script.js`, reemplaza el número de WhatsApp:

```html
<!-- Reemplaza +56912345678 con tu número real -->
<a href="https://wa.me/56912345678?text=Hola, me interesa conocer más sobre sus servicios">
```

### 4. Personalizar Información

Edita los siguientes elementos en `index.html`:
- Nombre de la empresa
- Información de contacto
- Dirección
- Servicios ofrecidos
- Testimonios
- Redes sociales

## 🌐 Ejecución Local

### Opción 1: Servidor HTTP Simple (Python)

```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Visita: `http://localhost:8000`

### Opción 2: Live Server (VS Code)

1. Instala la extensión "Live Server" en VS Code
2. Haz clic derecho en `index.html`
3. Selecciona "Open with Live Server"

### Opción 3: Servidor Node.js

```bash
# Instalar http-server globalmente
npm install -g http-server

# Ejecutar servidor
http-server -p 8000
```

## 🚀 Despliegue en GitHub Pages

### Paso 1: Subir a GitHub

```bash
# Inicializar repositorio Git
git init

# Agregar archivos
git add .

# Commit inicial
git commit -m "Initial commit: BrandCorp website"

# Agregar repositorio remoto
git remote add origin https://github.com/tu-usuario/brandcorp-website.git

# Subir a GitHub
git push -u origin main
```

### Paso 2: Activar GitHub Pages

1. Ve a tu repositorio en GitHub
2. Haz clic en **Settings**
3. Scroll hasta **Pages** en el menú lateral
4. En **Source**, selecciona **Deploy from a branch**
5. Selecciona **main** branch y **/ (root)**
6. Haz clic en **Save**

### Paso 3: Acceder al Sitio

Tu sitio estará disponible en:
```
https://tu-usuario.github.io/brandcorp-website/
```

**Nota:** Puede tomar unos minutos en estar disponible.

## 📱 Optimizaciones Incluidas

### Performance
- **Imágenes optimizadas** con lazy loading
- **CSS y JS minificados** para producción
- **Fonts preloading** para mejor rendimiento
- **Animaciones optimizadas** con CSS transforms

### SEO
- **Meta tags** optimizados
- **Estructura semántica** HTML5
- **Schema markup** para mejor indexación
- **URLs amigables** con anclas

### Accesibilidad
- **Contraste adecuado** en todos los elementos
- **Navegación por teclado** funcional
- **Alt text** en todas las imágenes
- **ARIA labels** donde es necesario

### Mobile-First
- **Diseño responsive** en todas las resoluciones
- **Touch-friendly** botones y enlaces
- **Viewport optimizado** para móviles
- **Menú hamburguesa** funcional

## 🎨 Personalización

### Colores
Los colores principales se pueden cambiar en `style.css`:

```css
:root {
  --primary-color: #3b82f6;
  --secondary-color: #8b5cf6;
  --accent-color: #10b981;
}
```

### Tipografía
Para cambiar la fuente, modifica el import en `index.html`:

```html
<link href="https://fonts.googleapis.com/css2?family=TU_FUENTE:wght@300;400;500;600;700&display=swap" rel="stylesheet">
```

### Contenido
Todo el contenido se puede editar directamente en `index.html`:
- Textos
- Imágenes (usando URLs o archivos locales)
- Enlaces
- Información de contacto

## 🔧 Mantenimiento

### Actualizaciones Regulares
- Revisar enlaces rotos mensualmente
- Actualizar información de contacto
- Renovar testimonios y casos de éxito
- Optimizar imágenes nuevas

### Monitoreo
- Google Analytics (agregar código de seguimiento)
- Google Search Console para SEO
- Formspree dashboard para formularios
- PageSpeed Insights para performance

## 🐛 Solución de Problemas

### Formulario no funciona
1. Verificar que el ID de Formspree sea correcto
2. Comprobar que el método sea POST
3. Revisar la consola del navegador para errores

### WhatsApp no abre
1. Verificar formato del número: +[código país][número]
2. Asegurar que el enlace esté bien formateado
3. Probar en diferentes dispositivos

### Estilos no se cargan
1. Verificar que TailwindCSS se carga desde CDN
2. Comprobar que `style.css` esté enlazado correctamente
3. Limpiar caché del navegador

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Puedes usarlo libremente para proyectos comerciales y personales.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Para cambios importantes:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📞 Soporte

Si necesitas ayuda con la implementación:

- 📧 Email: soporte@brandcorp.cl
- 💬 WhatsApp: +56 9 1234 5678
- 🐛 Issues: https://github.com/tu-usuario/brandcorp-website/issues

---

**Desarrollado con ❤️ para empresas que buscan destacar con su identidad corporativa.**
