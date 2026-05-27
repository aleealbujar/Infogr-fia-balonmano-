# 🤾‍♂️ Infografía Interactiva: Balonmano para Niños

¡Bienvenido al repositorio oficial del proyecto educativo interactivo **Balonmano Kids**! Esta aplicación web es una infografía adaptada con un enfoque lúdico, accesible y moderno (*Bento Grid Style*) diseñada especialmente para que los niños aprendan de forma autónoma y divertida los fundamentos tácticos y dinámicos del balonmano.

---

## 🚀 Características Principales

* **Diseño Bento Amigable:** Tarjetas modulares de colores llamativos (*Vivid Palette*) que organizan la información sin abrumar visualmente.
* **Interactividad Total:** Sistema dinámico con acordeones interactivos para tipos de lanzamientos y generación automática de componentes mediante JavaScript.
* **PWA Ready:** Incluye un manifiesto PWA incrustado en `Data URI` para que pueda instalarse en dispositivos móviles y funcionar en modo *standalone* sin configuraciones complejas de servidor.
* **Simulador Táctico Visual:** Representación a escala de una pista de balonmano ($40\text{m} \times 20\text{m}$) estilizada como una pizarra deportiva interactiva.
* **Sistema de Autoevaluación:** Módulo de examen dinámico que mezcla preguntas con retroalimentación inmediata y explicaciones educativas.
* **Accesibilidad (A11y):** Incorpora un enlace de salto de contenido (`.saltar-contenido`) y un **Modo de Alto Contraste** nativo de un solo clic para mejorar la legibilidad.

---

## 🛠️ Tecnologías Utilizadas

* **HTML5 & CSS3** (Variables CSS nativas para el control del Modo Contraste).
* **Bootstrap 5.3.2** (Estructura de rejilla fluida y maquetación responsiva).
* **Bootstrap Icons 1.11.1** (Soporte iconográfico intuitivo).
* **JavaScript (Vanilla ES6)** (Inyección de datos dinámicos y lógica del Quiz).
* **Google Fonts** (Tipografía redonda *Nunito*).

---

## 📁 Estructura del Código

El proyecto está diseñado bajo la filosofía **Single-File Component**, lo que significa que todo el código fuente reside en un único archivo autónomo. Esto facilita su distribución, descarga directa y visualización *offline*:

* `index.html` (Contiene la estructura semántica, los estilos CSS encapsulados, el manifiesto y la lógica de programación).

---

## 🎮 Guía de Despliegue y Uso

### 1. Ejecución Local (El método más rápido)
1. Copia el código fuente completo proporcionado.
2. Crea un archivo en tu ordenador llamado `index.html`.
3. Pega el código dentro del archivo y guárdalo.
4. Haz doble clic sobre el archivo para abrirlo al instante en cualquier navegador web moderno (Chrome, Edge, Firefox, Safari).

### 2. Guardar en un Repositorio (GitHub/GitLab)
```bash
# Inicializa el repositorio
git init

# Añade tu archivo index.html y este README
git add .

# Guarda los cambios
git commit -m "feat: Versión inicial de la infografía interactiva de Balonmano"

# Vincula y sube a tu nube
git remote add origin [https://github.com/TU_USUARIO/balonmano-kids.git](https://github.com/TU_USUARIO/balonmano-kids.git)
git branch -M main
git push -u origin main