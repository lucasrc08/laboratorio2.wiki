### Configuración VLANs

![WhatsApp Image 2024-09-29 at 8 52 11 PM](https://github.com/user-attachments/assets/18ce58f8-64a7-46e8-864a-81fd88f69060)


### Conectividad entre los PCs

![WhatsApp Image 2024-09-29 at 5 54 30 PM](https://github.com/user-attachments/assets/d342208e-74ea-4ce2-87b6-10e9a620b3a2)

Para comprobar la conectividad entre los dispositivos se utilizó el comando Ping para revisar el envío de paquetes, de esta forma se asegura que los dispositivos si tienen conectividad con su puerta de enlace al no presentar problemas de conectividad físicos o de enlace y los VLANs funcionan correctamente. Finalmente, logramos identificar que no hay conexión predeterminada entre PCs de diferente VLAN debido a que están diseñadas para segmentar el tráfico en una red, creando dominios de broadcast separados. 

### Configuración protocolo STP

![Punto 10 comprobacion STP](https://github.com/user-attachments/assets/4dd0a162-a962-498a-8526-69b739199f4d)

Se evidencia atrevés del comando "show spanning tree" que el switch designado como puente raíz es el SW1, lo consideramos de esta forma debido a su ubicación para gestionar de mejor manera las rutas de tráfico y mejorar la eficiencia.

### Verificación telnet
![Punto 11 telnet PC2 al Router](https://github.com/user-attachments/assets/f7c596ab-fa46-4485-8b37-475df7c2d554)

### Configuración de enrutamiento
![WhatsApp Image 2024-09-29 at 8 25 57 PM](https://github.com/user-attachments/assets/6ed5f08a-3192-4f53-bc9e-59a26dcc39f3)
![WhatsApp Image 2024-09-29 at 9 23 23 PM](https://github.com/user-attachments/assets/f004f9ce-2b76-4a17-a01d-1f7788df2bb1)

