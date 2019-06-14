DataGridView

Con el DataGridView podemos visualizar y editar datos tabulares de diferentes tipos de fuentes de datos, mostrándolo en una tabla además puede mostrar vistas de solo lectura de una pequeña cantidad de datos, o puede ampliarlo para mostrar vistas editables de conjuntos de datos muy grandes. Se compone básicamente de filas y columnas. Cada columna tiene su encabezado, donde se puede cambiar el texto del encabezado. El texto del encabezado se puede cambiar en el diseñador o también se puede cambiar mediante programación. Las barras de desplazamiento verticales y horizontales aparecen automáticamente cada vez que se necesitan. Las barras de desplazamiento se utilizan para desplazarse por las páginas para ver más contenido.

El DataGridView control también puede usarse en independiente modo con ningún almacén de datos subyacente. Para obtener un ejemplo de código que usa un independiente DataGridView control, vea Tutorial: Crear una independiente de Windows Forms DataGridView Control

PRINCIPALES PROPIEDADES

ACCESIBILIDAD AccessibleDescription Obtiene o establece la descripción del control que las aplicaciones cliente de accesibilidad utilizan. AccessibleName Obtiene o establece el nombre del control que las aplicaciones cliente de accesibilidad utilizan. AccessibleRole Obtiene o establece el rol accesible del control.

APARIENCIA BackgroundColor Obtiene o establece el color de fondo de DataGridView.

Cuadros de Dialogo.
Un cuadro de dialogo puede usarse para mostrar información textual y permitir a los usuarios tomar decisiones con los botones.

Para formar el cuadro de dialogo se utiliza la siguiente línea de código: MessageBox.Show (String, string, MessageBoxButtons,MessageBoxIcon) String: El primer String es el cuerpo del “Mensaje de Texto”. String: El segundo String es el “Título de ventana”. MessageBoxButtons: Para definir los botones que aparecerán en el diálogo. MessageBoxIcon.Exclamation: Tipo de Icono que aparecerá en el cuadro de diálogo.
Windows Presentation Foundation (WPF) le permite crear varios tipos de cuadros de diálogo, incluidos los cuadros de mensaje, cuadros de diálogo comunes y cuadros de diálogo personalizados. Este tema describe cada uno y el ejemplo de cuadro de diálogo proporciona ejemplos relacionados.

Cuadros de mensaje Un cuadro de mensaje es un cuadro de diálogo que puede usarse para mostrar información textual y permitir a los usuarios tomar decisiones con los botones. En la siguiente figura se muestra un cuadro de mensaje que muestra información de texto, realiza una pregunta y proporciona tres botones al usuario para responderla.

Base de Datos

Se llama base de datos, o también banco de datos, a un conjunto de información perteneciente a un mismo contexto, ordenada de modo sistemático para su posterior recuperación, análisis y/o transmisión. Existen actualmente muchas formas de bases de datos, que van desde una biblioteca hasta los vastos conjuntos de datos de usuarios de una empresa de telecomunicaciones.

Las bases de datos son el producto de la necesidad humana de almacenar la información, es decir, de preservarla contra el tiempo y el deterioro, para poder acudir a ella posteriormente. En ese sentido, la aparición de la electrónica y la computación brindó el elemento digital indispensable para almacenar enormes cantidades de datos en espacios físicos limitados, gracias a su conversión en señales eléctricas o magnéticas.

Sistema de gestión de Bases de Datos (SGBD)

Un SGBD permite el almacenamiento, manipulación y consulta de datos pertenecientes a una base de datos organizada en uno o varios ficheros. El lenguaje conceptual del sistema de gestión permite abordar de manera todas las tareas para el mantenimiento y explotación del sistema de gestión.

En la manipulación de una BD intervienen funciones como:

1. consultar la BD para obtener datos específicos.
2. actualizar la BD para reflejar cambios en el mini mundo.
3. generar informes a partir de los datos.
La manipulación de la BD consiste en consultar y actualizar los datos. Las consultas y actualizaciones se deben especificar con precisión en el lenguaje del sistema de bases de datos antes de que sean procesadas. Un SGBD ofrece a los usuarios una representación conceptual de los datos que no incluyen muchos detalles de cómo se almacenan.

Arquitectura

Mostramos los tres principales niveles que presentan las bases de datos. Los usuarios no tienen por qué conocer como están organizados y almacenados los datos.

Por este motivo una base de datos debe presentar los datos de forma que el usuario pueda interpretarlos y modificarlos. Evidentemente esto no lo podemos aplicar a un informático que necesite saber dónde se encuentran físicamente los datos para poder tratarlos.

Cuando se propuso una arquitectura de tres niveles para los DBMS cuyo objetivo principal era separar la BD física de los programa de aplicación. Los tres niveles son:

1. Nivel interno o físico Es el más cercano al almacenamiento físico, es decir, tal y como están almacenados en el ordenador. Describe la estructura física de la BD mediante un esquema interno.
2. Nivel externo o de visión Es el más cercano a los usuarios, es decir, es donde se describen varios esquemas externos o vistas de usuarios.
3. Nivel conceptual Describe la estructura de toda la BD para un grupo de usuarios mediante un esquema conceptual. Este esquema describe las entidades, atributos, relaciones, operaciones de los usuarios y restricciones, ocultando los detalles de las estructuras físicas de almacenamiento

Administrador

El DBA (Administrador de la Base de Datos) es el responsable del control general del sistema a nivel técnico. Posee el máximo nivel de privilegios. Entre sus tareas están:

1. Definir el esquema conceptual.

2. Definir el esquema interno.

3. Establecer un enlace con los usuarios.

4. Definir las restricciones de seguridad y de integridad.

5. Definir las políticas de vaciado y recarga.

6. Supervisar el rendimiento.

Arquitectura Cliente-Servidor

Esta arquitectura consiste básicamente en un cliente que realiza peticiones a otro programa (el servidor) que le da respuesta. Aunque esta idea se puede aplicar a programas que se ejecutan sobre una sola computadora es más ventajosa en un sistema operativo multiusuario distribuido a través de una red de computadoras. La interacción cliente-servidor es el soporte de la mayor parte de la comunicación por redes. Ayuda a comprender las bases sobre las que están construidos los algoritmos distribuidos.