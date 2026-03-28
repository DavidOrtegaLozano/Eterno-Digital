# 💍 Eterno Digital — Webs de Boda Personalizadas

## 🎯 Descripción del Proyecto

Sitio web de presentación/landing page para **Eterno Digital**, un servicio B2B que ofrece webs de boda personalizadas a fincas de bodas como producto de colaboración con margen de beneficio.

Creado a partir del dossier comercial en PowerPoint, respetando exactamente los colores, tipografías y contenido de la presentación original.

---

## ✅ Funcionalidades Implementadas

### Contenido (9 secciones del PPT)
- **Hero** — Branding, título principal con animación de entrada
- **El Problema** — 3 tarjetas con los problemas de organizar una boda
- **La Solución** — Web personalizada con grid de 6 características
- **El Producto** — 6 funcionalidades con tarjetas interactivas
- **Panel para Novios** — Demo visual del dashboard con datos reales del PPT
- **Para la Finca** — 4 beneficios del modelo de colaboración
- **Modelo de Colaboración** — 3 pasos + caja de precios
- **Potencial de Ingresos** — Tabla + barras animadas + contador
- **CTA + Footer** — Llamada a la acción y pie de página

### Animaciones y Efectos
- ✨ Partículas/sparkles flotantes en el Hero
- 🎠 Círculos decorativos con parallax y flotación CSS
- 🌊 Scroll suave con `scroll-behavior: smooth`
- 👁️ Intersection Observer para revelar elementos al hacer scroll (fade-up, slide-left, slide-right)
- ⏱️ Animaciones con delays escalonados (stagger) en tarjetas
- 🔢 Contadores animados (números que crecen al entrar en viewport)
- 📊 Barras de progreso animadas
- ✨ Efecto shimmer/brillo en el botón CTA dorado
- 🌟 Efecto glow pulsante en botones
- 🃏 Efecto 3D tilt en tarjetas al mover el ratón
- 📏 Barra de progreso de scroll en la parte superior
- 🔝 Navbar con aparición suave en scroll con blur backdrop
- 🎨 Gradiente mesh en el hero
- Separadores con línea dorada degradada entre secciones

---

## 🎨 Colores de Marca (Exactos del PPT)

| Variable | Color | Uso |
|----------|-------|-----|
| `--dark` | `#2C1520` | Fondo secciones oscuras |
| `--gold` | `#C9A96E` | Acento dorado, logo |
| `--pink-rose` | `#B5526A` | Acento rosa/labels |
| `--light-rose` | `#C4899A` | Texto cursiva |
| `--soft-pink` | `#E8C4CC` | Subtítulos en oscuro |
| `--dark-mauve` | `#5C2D3E` | Círculos decorativos |
| `--medium-mauve` | `#8B5168` | Círculos secundarios |
| `--muted` | `#7A5A62` | Texto cuerpo en claro |
| `--cream` | `#F9F4F0` | Fondo secciones claras |

## 🔤 Tipografías

- **Headings**: Georgia, serif (bold, italic para acento)
- **Labels**: Trebuchet MS, sans-serif (bold, uppercase)
- **Body**: Calibri / Arial, sans-serif

---

## 📁 Estructura de Archivos

```
index.html     # Página principal (todo en un solo archivo)
README.md      # Este documento
```

---

## 🚀 URI de Entrada

| Ruta | Descripción |
|------|-------------|
| `/` o `index.html` | Landing page principal |
| `#hero` | Sección Hero |
| `#problema` | Sección El Problema |
| `#solucion` | Sección La Solución |
| `#producto` | Sección El Producto |
| `#panel` | Sección Panel para Novios |
| `#finca` | Sección Para la Finca |
| `#modelo` | Sección Modelo de Colaboración |
| `#ingresos` | Sección Potencial de Ingresos |
| `#cta` | Sección CTA / Footer |

---

## 🔧 Tecnologías

- HTML5 semántico
- CSS3 puro (variables, animaciones, grid, flexbox, intersection observer)
- JavaScript vanilla (sin frameworks ni librerías externas)
- Google Fonts (Playfair Display como fallback)

---

## 📋 Próximos Pasos Sugeridos

1. **Formulario de contacto** — Añadir formulario real para que las fincas se pongan en contacto
2. **Demo interactiva** — Página de demo del producto real (web de boda ejemplo)
3. **Panel de novios real** — Implementar el dashboard con la Table API
4. **Galería de ejemplos** — Screenshots o demos de webs de boda creadas
5. **SEO** — Meta tags, Open Graph, structured data
6. **Analytics** — Integrar Google Analytics o Plausible
7. **Formulario RSVP de demo** — Mostrar el flujo completo de confirmación
