# AutoNex

## Documento de Diseño y Desarrollo (DDD)

**Autora:** Violetta Korzynnikova  
**Titulación:** Ingeniería Informática  
**Modalidad:** Individual  
**Proyecto:** Aplicación web corporativa de una startup tecnológica.

## 1. Diseño del producto

AutoNex es una startup tecnológica ficticia especializada en la conducción autónoma.

Su producto principal, AutoNex Drive, consiste en una propuesta de software basado en inteligencia artificial para interpretar el entorno de los vehículos y facilitar la toma de decisiones durante la conducción.

La idea surge de la temática de los vehículos autónomos trabajada en la Práctica 1.

El objetivo del producto es contribuir a mejorar la seguridad vial, la eficiencia del transporte y la innovación tecnológica.

Está dirigido principalmente a fabricantes de automóviles y empresas de transporte.

El modelo de negocio se basa en suscripciones mensuales con diferentes planes adaptados a las necesidades de los clientes.

## 2. Necesidades del usuario y propuesta de valor

Los potenciales clientes necesitan soluciones tecnológicas que permitan mejorar la seguridad, reducir los errores humanos y optimizar el funcionamiento de los vehículos.

AutoNex Drive propone responder a estas necesidades mediante el uso de inteligencia artificial, el procesamiento de información y el análisis del entorno.

La propuesta de valor se centra en tres aspectos:

- Seguridad.
- Eficiencia.
- Innovación tecnológica.

## 3. Sitemap

El mapa de navegación se diseñó antes del desarrollo de las páginas para organizar el contenido y facilitar la navegación.

```mermaid
graph TD
    A[Inicio] --> B[Producto]
    A --> C[Startup]
    A --> D[Equipo]
    D --> E[Perfil personal]
    A --> F[Blog]
    A --> G[Socios]
    A --> H[Contacto]
    A --> I[FAQ y legal]
```

Todas las páginas cuentan con un menú de navegación común. El perfil personal es accesible desde el organigrama de la página de equipo.

## 4. Organización y roles

Al tratarse de un proyecto individual, Violetta Korzynnikova desempeña dos roles dentro de la startup.

### CEO - Directora ejecutiva

Responsable de:

- Definir la misión, visión y objetivos.
- Diseñar la propuesta de valor.
- Establecer el modelo de negocio.
- Identificar empresas relevantes del sector.

Este rol permite desarrollar habilidades de planificación, organización y toma de decisiones.

### CTO - Directora de tecnología

Responsable de:

- Diseñar la estructura de la web.
- Programar las páginas mediante HTML, CSS y JavaScript.
- Gestionar el repositorio de GitHub.
- Publicar y mantener la aplicación web.

La elección de este rol está relacionada con mi formación en Ingeniería Informática y mi interés por la tecnología y el desarrollo de software.

## 5. Tecnologías utilizadas

- HTML5: estructura y contenido de las páginas.
- CSS3: diseño visual y estilos comunes.
- JavaScript: validación del formulario de contacto.
- Visual Studio Code: editor de código.
- Git: control de versiones.
- GitHub: almacenamiento y gestión del repositorio.
- GitHub Pages: publicación de la aplicación web.
- Markdown: documentación del proyecto.

Estas tecnologías permiten desarrollar una web estática sin necesidad de utilizar servidores propios ni bases de datos.

Durante la práctica se han trabajado conceptos de navegación, diseño web, rutas relativas, validación de formularios y control de versiones.

## 6. Diseño visual

Se ha elegido una estética tecnológica basada en tonos azul oscuro y turquesa.

El azul oscuro transmite una imagen tecnológica y profesional, mientras que el turquesa permite destacar los elementos interactivos.

Todas las páginas comparten una hoja de estilos CSS para mantener la coherencia visual.

Se han utilizado tarjetas para organizar la información, un menú común para facilitar la navegación y botones para acceder a contenidos relacionados.

Se han utilizado imágenes ilustrativas generadas mediante inteligencia artificial para representar el producto y la actividad de la startup ficticia.

## 7. Ecosistema y socios

Se han seleccionado cuatro empresas reales relacionadas con la conducción autónoma:

- NVIDIA: inteligencia artificial y procesamiento de datos.
- Waymo: tecnología de conducción autónoma.
- Mobileye: visión artificial y asistencia a la conducción.
- Bosch: sensores y componentes electrónicos para vehículos.

Estas empresas se han elegido por su relevancia tecnológica y su relación con el producto propuesto.

No existen acuerdos comerciales reales entre AutoNex y estas empresas.

## 8. Organización del trabajo

El desarrollo se ha dividido en tres fases:

1. Creación del repositorio, estructura de archivos, sitemap, página principal y estilos.
2. Desarrollo de las páginas de producto, startup, equipo, perfil, blog y socios.
3. Desarrollo del formulario de contacto, apartado legal y documentación final.

Git y GitHub permiten registrar los avances mediante commits y mantener un historial de los cambios realizados.

## 9. Estructura del proyecto

```text
autonex/
├── index.html
├── public/
│   ├── producto.html
│   ├── startup.html
│   ├── equipo.html
│   ├── perfil.html
│   ├── blog.html
│   ├── socios.html
│   ├── contacto.html
│   └── legal.html
├── css/
│   └── styles.css
├── images/
│   └── perfil.jpg
├── README.md
├── LICENSE
└── .gitignore
```

## 10. Problemas encontrados y soluciones

Durante el desarrollo inicial se presentó un problema con la visualización de los estilos CSS.

Para resolverlo, se revisaron las rutas de los archivos, el enlace a la hoja de estilos y el guardado de los cambios.

También se ha prestado especial atención a las rutas relativas de las páginas secundarias, ya que se encuentran dentro de la carpeta public.

Para evitar el envío de formularios incompletos o con correos electrónicos incorrectos, se ha implementado una validación mediante JavaScript.

## 11. Conclusiones

Esta práctica ha permitido aplicar conocimientos de desarrollo web y control de versiones a la creación de una startup tecnológica ficticia.

El proyecto combina la planificación empresarial con el desarrollo de una aplicación web corporativa.

Se han trabajado las tecnologías HTML, CSS y JavaScript, así como la organización de archivos, la documentación y el uso de GitHub.

AutoNex representa una propuesta académica relacionada con la inteligencia artificial y el futuro de la movilidad autónoma.

## 12. Enlaces del proyecto

- Repositorio: https://github.com/Violeta-Korzynnikova-Shypak/autonex
- Web pública: https://Violeta-Korzynnikova-Shypak.github.io/autonex/

## 13. Licencia

El código del proyecto se distribuye bajo la licencia MIT.

AutoNex es un proyecto exclusivamente académico.
