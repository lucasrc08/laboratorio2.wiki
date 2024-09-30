# Dificultades Encontradas:
* **Configuración del Servidor Web (HTTP en Puerto 80):**

**Descripcion del Problema:**
Se experimentaron dificultades al configurar el servidor web para aceptar conexiones HTTP en el puerto 80. Esto podría haber sido causado por una mala configuración del servicio o restricciones en el firewall que bloqueaban las solicitudes al puerto 80.

**Posible Solución:** Se verificó que el servicio web estuviera correctamente configurado para escuchar en el puerto 80 y que las reglas del firewall permitieran el tráfico en dicho puerto. Además, fue necesario comprobar que el servidor web estaba correctamente enlazado a la dirección IP asignada dentro de la red SOHO.

* **Manejo del Servidor DNS:**

**Descripcion del Problema:** Se presentaron dificultades al configurar y gestionar el servidor DNS. Este debía resolver el nombre de dominio personalizado hacia la dirección IP del servidor web.

**Posible Solución:** Se revisó la configuración de la zona DNS y se aseguró que el nombre de dominio personalizado se resolviera correctamente hacia la dirección IP del servidor web. Se verificó también que todos los dispositivos de la red estuvieran utilizando el servidor DNS configurado.

