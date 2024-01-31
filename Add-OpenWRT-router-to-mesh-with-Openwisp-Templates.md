Welcome to the openwisp-hahatay wiki!

Requirements
xxx


## Configuración de un router mesh en la red de Hahatay con OpenWisp

1. Instalación de Luci.
Asegúrate de tener Luci instalado; si no lo está, puedes hacerlo ejecutando el siguiente comando en caso de que sea necesario (luci + luci-ssl). En versiones estables, generalmente ya vienen pre instaladas por defecto.

2. Instalación de OpenWisp
Instala OpenWisp en el router utilizando el siguiente comando con opkg. Asegúrate de estar conectado a un router 4G para tener acceso a Internet.
`opkg update`
`opkg install openwisp-config`

3. Install _wpad-mesh-openssL_ para permitir encriptado de las redes mesh y eliminar todo los paquetes wpad que haya instalados en el router

4. Añadir en _/etc/hosts_ la direccion IP del controlador OpenWisp y su hostname.
`192.168.10.175 openwisp.intranet-hahatay.org`


