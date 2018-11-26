En el siguiente apartado se destino a la descripción de estructuras de datos utilizadas. Esta sección será divida en tres sectores principales que son Disk Nodes, ControllerNode y aplicación Odisey MediaFile, debido a que en cada uno de estos componentes se utilizaron estructuras diferentes que se complementan cuando se comunican entre sí.

#### Disk Nodes
Los Disk Nodes con clientes que están siendo controlados por un servidor llamado Controller Nodes que será mencionado más adelante en esta sección. En total son cuatro Disk Nodes los que se utilizan en este proyecto para utilizar la estructura de raid 5 la cual está definida en la sección de [descripción de los algoritmos utilizados](https://github.com/juanpa1220/OdisseyMediaPlayer/wiki/Descripción-de-los-algoritmos-utilizados) junto a sus algoritmos. Cada Disk Node está siendo controlado por la aplicación TECMFS-Disk la cual recibe una dirección IP y un puerto para comunicarse con el servidor

#### Controller Nodes
#### Odisey MediaFile