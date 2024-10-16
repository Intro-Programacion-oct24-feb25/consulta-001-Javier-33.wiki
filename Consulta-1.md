## 1. Investigar sobre Entornos de virtualización para pruebas y desarrollo – Docker.
## 2. Crear una wiki con la información investigada.
## 3. Agregar la bibliografía.

Para empezar, ¿Qué es un entorno de virtualizacion?, un entorno de virtualizacion es un proceso que permite a una computadora compartir sus recursos de hardware con varios entornos separados de forma digital. Cada entorno virtualizado se ejecuta dentro de los recursos asignados, como la memoria, la potencia de procesamiento y el almacenamiento. Hoy en día,  la virtualización de servidores nos permite desplegar entornos de desarrollo, facilitando gran parte de las tareas de Desarrollo Web y la sostenibilidad de nuestros proyectos Web.

Existen diversas alternativas interesantes para conseguir crear nuestro entorno de desarrollo virtualizado. En esta ocasion hablaremos de Docker.

Docker es un software que permite el despliegue de aplicaciones en contenedores, que son al fin y al cabo como máquinas virtuales. De un modo similar a Vagrant, se puede compartir la configuración de los contenedores donde se van a desplegar las aplicaciones, para que sean idénticas en todos los entornos de los desarrolladores, incluso en el servidor de producción.

¿Como funciona Docker?
La tecnología Docker utiliza el kernel de Linux y sus funciones, como los grupos de control y los espacios de nombre, para dividir los procesos y ejecutarlos de manera independiente. El propósito de los contenedores es ejecutar varios procesos y aplicaciones por separado para que se pueda aprovechar mejor la infraestructura y, al mismo tiempo, conservar la seguridad que se obtendría con los sistemas individuales.
Las herramientas de los contenedores, como Docker, proporcionan un modelo de implementación basado en imágenes. Esto permite compartir fácilmente una aplicación o un conjunto de servicios, con todas las dependencias en varios entornos. Docker también automatiza la implementación de las aplicaciones (o los conjuntos de procesos que las constituyen) en el entorno de contenedores.

Algunas de sus ventajas: Modularidad, capas y control de versiones de imágenes, restauración, implementación rápida.

Bibliografía: 
https://www.arsys.es/blog/entornos-desarrollo-virtualizacion
https://aws.amazon.com/es/what-is/virtualization/
https://www.redhat.com/es/topics/containers/what-is-docker

