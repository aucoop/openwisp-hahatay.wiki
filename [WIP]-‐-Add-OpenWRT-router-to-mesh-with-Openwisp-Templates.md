Welcome to the openwisp-hahatay wiki!

## Requirements

xxx


## Configuración de un router mesh en la red de Hahatay con OpenWisp

1. Instalar Luci en el router OpenWRT. Si el router tiene una versión OpenWRT estable, Luci se instala por defecto. 
Si es una version SNAPSHOT debe ser instalada:
   ```sh
   opkg update
   opkg luci
   opkg update 
   opkg luci-ssl
   ```


Asegúrate de tener Luci instalado; si no lo está, puedes hacerlo ejecutando el siguiente comando en caso de que sea necesario (luci + luci-ssl). En versiones estables, generalmente ya vienen pre instaladas por defecto.

2. Instalación de OpenWisp
Instala OpenWisp en el router utilizando el siguiente comando con opkg. Asegúrate de estar conectado a un router 4G para tener acceso a Internet.
   ```sh
   opkg update
   opkg install openwisp-config
   ```

3. Install `wpad-mesh-openssL` para permitir encriptado de las redes mesh y eliminar todo los paquetes wpad que haya instalados en el router


5. Añadir en `/etc/resolv.conf` las direcciones IPs de los DNSs para que pueda resolver el hostname de Openwisp:

   ```sh
   nameserver 192.168.10.4
   nameserver 192.168.10.5
   ```

6. Conectar routerWRT  mediante WAN a la LAN de la red interna de hahatay
7. Configurar `/etc/config/openwisp` y hacer restart. (10.175)
   1. Aquí se tienen que relleanar: _url_, _share secret_, `verify_ssl`, `management_interface`.
   2. Si se quieren aplicar algunas template con tags se puede descomentar tag e indicar la tag deseada (slavemeshsunukeur) 
8. Abrir en firewall el wan a: `accept , accept, reject, masquerading`
9. Añadir template de mesh deseado al device.
10. Estar conectados por cable al router OpenWRT, cuando se apliquen los cambios se dejará de tener una IP asignada a la red. En ese momento se hace un reboot manual (tirar del cable). Al iniciar te dará una nueva IP al dispositivo
11. Se habrá asigando una nueva IP al routerOpenWRT. (se puede ver en el router master la nueva IP)
12. Acceder por luci y verificar que está todo como debe.
