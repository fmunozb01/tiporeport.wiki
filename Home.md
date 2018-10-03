# Programa tipo report
El objetivo de este programa es mostrar una arquitectura de desarrollo más robusta, esta arquitectura tiene como base el patrón de diseño MVC, el principio de diseño separación de intereses y por último pero no menos importante el principio KISS.

Cuenta con los siguientes objetos de desarrollo:

* **Y_REPORT_EXAMPLE:** Programa de ejemplo principal
* **Y_REPORT_EXAMPLE_EVE:** Manejo de eventos del programa
* **Y_REPORT_EXAMPLE_F01:** Implementación de clases
* **Y_REPORT_EXAMPLE_TOP:** Definición de clases
* **ZIF_ALV:** Interface para el prototipo de las clases globales relacionadas a los tipos de ALV
* **ZIF_DATA:** Interface para el prototipo de las clases locales LCL_DATA que se crearían en los programas ABAP que hagan acceso a la base de datos
* **ZIF_REPORT:** Interface para el prototipo de las clases locales LCL_REPORT que se crearían en los programas ABAP de tipo reporte
* **ZCL_ALV_TABLE:** Clase para manejo del ALV simple que abstrae la funcionalidad de la clase CL_SALV_TABLE, usa la interface ZFI_ALV como prototipo
