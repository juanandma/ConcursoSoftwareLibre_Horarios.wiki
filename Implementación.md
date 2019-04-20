**Lenguaje**: Java

Es un proyecto Maven que usa las dependencias:

- hibernate-core 5.3.3.Final
- mysql-connector-java 5.1.45
- junit 4.12

Las clases Asignatura, Hora y Horaid estan creadas a partir de las tablas usadas en la BD, por ingeniería inversa usando Hibernate.

En el paquete **Test Packages/horarios** se encuentra una batería de pruebas creadas con JUnit, para testear las clases **Horarios **y **manejaAsignatura**.
