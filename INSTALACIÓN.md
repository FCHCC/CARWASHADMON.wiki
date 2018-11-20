# PROCESO DE INSTALACION

## ¿Cómo instalar el ambiente de desarrollo?
* Para descargar eclipse seguir los pasos en : https://www.eclipse.org/oxygen/
* Para descargar JDK 8 seguir los pasos en : https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
* Para descargar e instalar tomcat 8 seguir los pasos en : https://tomcat.apache.org/download-80.cgi

## ¿Cómo ejecutar pruebas manualmente?
1. Descargar el proyecto de github
2. Exportar proyecto en eclipse oxygen 
3. Hacer clic derecho>maven>updateproject
4. Hacer clic derecho>runas>mavenbuild>clean install
5. Configurar TOMCAT como servidor en: windows>showview>servers>clicktoaddserver>añadir TOMCAT8.0>siguiente>añadir ruta de tomcat8.0>siguiente>añadir carwashadmin>aceptar
6. Hacer clic en servers>seleccionar servidor>clic en start
8. Abrir navegador y escribir http://localhost:8080/carwashadmin/login

## ¿Cómo implementar la solución en producción en un ambiente local?
1. Clic derecho en proyecto eclipse>exportar>warfile
2. Copiar WAR en ApacheTomCat>webapps
3. Iniciar TOMCAT(asegurate de tener los permisos de administrador)
4. Abrir navegador y escribir http://localhost:8080/carwashadmin/login


