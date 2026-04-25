# Práctica Servidor Web con Docker y Nginx

---

## 1. Título

Implementación y personalización de dos servidores web con Nginx utilizando contenedores Docker en Linux

---

## 2. Tiempo de duración

120 minutos

---

## 3. Fundamentos

Docker es una plataforma de virtualización basada en contenedores que permite empaquetar aplicaciones junto con todas sus dependencias en unidades llamadas contenedores. A diferencia de las máquinas virtuales tradicionales, los contenedores son más ligeros, rápidos y eficientes, ya que comparten el mismo núcleo del sistema operativo.

Un contenedor es una instancia de una imagen. En esta práctica se utilizó la imagen oficial de Nginx, que es un servidor web de alto rendimiento ampliamente utilizado para servir contenido web, actuar como proxy inverso, balanceador de carga y servidor de aplicaciones.

Nginx funciona mediante la entrega de archivos HTML al navegador del cliente. El archivo principal que se carga por defecto es `index.html`, el cual se encuentra en la ruta `/usr/share/nginx/html/` dentro del contenedor. Al modificar este archivo, es posible personalizar el contenido que se muestra en el navegador.

Docker permite interactuar con los contenedores mediante comandos como `docker run`, `docker ps` y `docker cp`. Este último es especialmente importante, ya que permite copiar archivos entre el sistema anfitrión y el contenedor, facilitando la edición de contenido.

Además, el uso de puertos permite exponer servicios del contenedor al exterior. Por ejemplo, al usar `-p 8089:80`, se enlaza el puerto 8089 del host con el puerto 80 del contenedor, permitiendo acceder al servidor web desde el navegador.

### Figura 1-1. Arquitectura de contenedores Docker

👉 *Agregar captura o imagen de referencia (máximo 800px)*

---

## 4. Conocimientos previos

Para realizar esta práctica el estudiante necesita tener claro los siguientes temas:

* Comandos básicos de Linux (cd, ls, nano, sudo)
* Manejo de la terminal
* Uso de navegador web
* Conceptos básicos de redes (puertos)
* Fundamentos de Docker

---

## 5. Objetivos a alcanzar

* Implementar contenedores con Nginx utilizando Docker
* Manipular archivos dentro de contenedores
* Personalizar páginas web mediante HTML
* Comprender el funcionamiento del mapeo de puertos
* Ejecutar múltiples servidores web simultáneamente

---

## 6. Equipo necesario

* Computador con sistema operativo Linux (Kali Linux)
* Docker instalado
* Navegador web
* Editor de texto (nano)

---

## 7. Material de apoyo

* Documentación oficial de Docker
* Documentación oficial de Nginx
* Guía de la asignatura
* Cheat Sheet de comandos Linux

---

## 8. Procedimiento

### Paso 1: Instalación de Docker

Se instaló Docker en el sistema Linux mediante el gestor de paquetes.

 *Agregar captura: instalación de Docker*

---

### Paso 2: Verificación de instalación

Se verificó la instalación ejecutando el comando:

```bash
docker --version
```

 *Agregar captura: versión de Docker*

---

### Paso 3: Creación de contenedores Nginx

```bash
sudo docker run -d --name nginx1 -p 8089:80 nginx
sudo docker run -d --name nginx2 -p 8090:80 nginx
```

 *Agregar captura: creación de contenedores*

---

### Paso 4: Verificación de contenedores

```bash
sudo docker ps
```

 *Agregar captura: contenedores en ejecución*

---

### Paso 5: Copiar archivo del primer servidor

```bash
sudo docker cp nginx1:/usr/share/nginx/html/index.html ./index1.html
```

 *Agregar captura: copia del archivo*

---

### Paso 6: Edición del archivo

Se editó el archivo `index1.html` con información institucional utilizando el editor nano.

 *Agregar captura: edición del archivo*

---

### Paso 7: Subir archivo al contenedor

```bash
sudo docker cp index1.html nginx1:/usr/share/nginx/html/index.html
```

 *Agregar captura: subida del archivo*

---

### Paso 8: Repetición del proceso para el segundo servidor

Se realizó el mismo procedimiento para el contenedor nginx2, agregando información personal.

 *Agregar captura: proceso en segundo servidor*

---

### Paso 9: Verificación en navegador

Se accedió a los servidores mediante:

* http://localhost:8089
* http://localhost:8090

 *Agregar captura: servidor 1 funcionando*
 *Agregar captura: servidor 2 funcionando*

---

## 9. Resultados esperados

Como resultado de la práctica, se logró desplegar correctamente dos servidores web independientes utilizando contenedores Docker. Cada servidor muestra contenido distinto, cumpliendo con los requisitos planteados:

* El primer servidor presenta información institucional
* El segundo servidor presenta información personal del estudiante

Esto demuestra el correcto uso de contenedores, manipulación de archivos y exposición de servicios mediante puertos.


## 10. Bibliografía (APA 7)

* Merkel, D. (2014). Docker: Lightweight Linux containers for consistent development and deployment. *Linux Journal*, 2014(239).
* Docker Inc. (2024). *Docker Documentation*. https://docs.docker.com/
* Nginx. (2024). *Nginx Documentation*. https://nginx.org/en/docs/
* Turnbull, J. (2014). *The Docker Book*. James Turnbull

---
