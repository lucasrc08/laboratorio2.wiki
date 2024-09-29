El laboratorio permitió configurar y probar una red SOHO funcional, con servicios IPv4 (DHCP, DNS, NAT) y enrutamiento OSPF. La segmentación de tráfico mediante VLANs fue exitosa, y la red cumple con los requerimientos de comunicación y servicios web solicitados. A continuacion se detallan los principales resultados obtenidos:

***


# Resultados Alcanzados
* **Verificacion de Conectividad:** Se comprobó que no había conectividad entre PCs pertenecientes a VLANs distintas. Esto se debe a que, al no haber configurado un enrutador o un switch de capa 3 para el enrutamiento inter-VLAN, las VLANs no pueden comunicarse entre sí. Este comportamiento es esperado, ya que las VLANs están segmentadas para aislar el tráfico.

* **Asignacion de Direccionamiento IP:** Se asignaron correctamente las direcciones IP a cada dispositivo terminal y nodo intermedio. Para ello se utilizó una combinación de asignación estática y dinámica (a través de DHCP).

* **Creacion de Vlans:** Se crearon y configuraron correctamente las VLANs en los switches correspondientes. Las VLANs fueron segmentadas de acuerdo a los requerimientos de la red. A continuación se detallan las VLANs implementadas:

1. VLAN 20: Guest.

2. VLAN 40: Internal.

3. VLAN 55: Server.

4. VLAN 99: Native

* **Protocolo de Enrutamiento:** El protocolo de enrutamiento OSPF fue configurado en las interfaces requeridas para garantizar el enrutamiento entre las redes WAN.

* **Accesos a Servicios Web:** Se configuró el servidor DNS y un servidor web en la red. Todos los usuarios de las diferentes VLANs pueden acceder a la página web personalizada alojada en el servidor mediante el dominio configurado en el DNS. Se realizó la prueba accediendo al sitio web desde diferentes dispositivos, confirmando la resolución de nombres y el acceso HTTP desde el puerto 80.



