# ✈️ Globetrotter Companion

**Globetrotter Companion** es una aplicación web interactiva, ligera y autónoma diseñada para viajeros. Permite realizar conversiones multidivisa de cualquier parte del mundo y explorar guías turísticas con resúmenes históricos, mapas interactivos y los 10 principales destinos de cada país seleccionado.

El proyecto está diseñado bajo un enfoque **Serverless y No-API**, lo que significa que no depende de bases de datos externas ni de APIs de pago (como Google Maps o conversores comerciales), garantizando un funcionamiento 100% gratuito, rápido y sin configuraciones complejas.

---

## 🚀 Características Clave

- **💱 Conversor Universal de Divisas:** Lógica matemática local para calcular conversiones cruzadas instantáneas utilizando el Dólar Estadounidense (USD) como moneda puente.
- **📍 Guía Turística Mundial:** Menú organizado por regiones que incluye:
  - Todo el continente Americano (Norte, Centro, Caribe y Sudamérica).
  - Países de la Eurozona.
  - Destinos clave de Asia, África y Medio Oriente (China, Japón, Arabia Saudita, Qatar, Marruecos y Turquía).
- **🗺️ Mapas sin API:** Integración de mapas dinámicos mediante el uso de recuadros geométricos embebidos de **OpenStreetMap** (código abierto y libre).
- **📸 Generador de Destinos Inteligente:** Renderizado dinámico de tarjetas para los 10 lugares turísticos imperdibles de cada país, enlazando imágenes automatizadas de paisajes de alta resolución a través de la plataforma Unsplash.
- **📱 Diseño Responsivo:** Interfaz limpia y moderna adaptada para visualización óptima en computadoras, tabletas y dispositivos móviles.

---

## 🛠️ Tecnologías Utilizadas

El proyecto fue desarrollado utilizando tecnologías nativas del estándar web para asegurar ligereza y portabilidad:

- **HTML5:** Estructuración semántica de la aplicación.
- **CSS3:** Diseño personalizado basado en variables de color (`:root`), Flexbox y CSS Grid para la adaptabilidad de las tarjetas.
- **JavaScript (ES6+):** Motor lógico para el procesamiento de las conversiones de monedas, la gestión del estado de la aplicación al cambiar de país y la inyección dinámica de los elementos turísticos en el DOM.
- **OpenStreetMap:** Servicio geográfico libre para la visualización de los mapas.

---

## 📂 Estructura del Proyecto

El proyecto está estructurado de forma minimalista en un único archivo ejecutable:

```path
globetrotter-companion/
│
├── index.html          # Código fuente principal (HTML, CSS y JS embebido)
└── README.md           # Documentación del proyecto (este archivo)

📝 Autoría y Créditos
Este proyecto ha sido desarrollado con fines educativos y de demostración técnica de capacidades en desarrollo frontend moderno y estructuración lógica de datos locales.

Derechos Reservados © 2026: Mgtr. Elkis H. Mora Chérigo.