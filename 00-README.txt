PROYECTO FINAL - FUNDAMENTOS DE ENRUTAMIENTO
Estudiante: Jheremy Belen Feliciano
Matricula: 2026-0503
Institucion: ITLA
Profesor: Onel Luis Pelegrino

En este repositorio dejo un archivo de texto por cada dispositivo de la topologia
que arme en Packet Tracer. En cada uno explico que comandos use y para que sirve
cada bloque.

Mi matricula termina en 0503, asi que el bloque base de direccionamiento es 5.3.0.0
(X.X = 5.3).

Archivos:
01-SMC1.txt        Switch multicapa (VLAN 2 a 7, SVIs, enlace a R3, EtherChannel)
02-R3-DHCP.txt     Router central: servidor DHCP, rutas y salida al ISP
03-R1.txt          Router con HSRP en espera (standby)
04-R2.txt          Router con HSRP activo (prioridad 110)
05-SW1.txt         Switch de acceso del lado de R1
06-SW2.txt         Switch de acceso del lado de R2 (puente raiz)
07-SW3.txt         Switch de servidores y PCs que cuelga de SMC1
08-SW-WLC.txt      Switch donde estan el WLC y los APs
09-ISP.txt         Router del proveedor de internet
10-WLC-WiFi.txt    Configuracion del WLC y las redes WiFi
11-Servidores-PCs.txt  Servidores con IP fija y PCs por DHCP

Aclaraciones sobre la tabla del proyecto:
- La tabla no da numero de VLAN para WiFi, use la VLAN 6.
- La tabla no da red para la VLAN 999, use 5.3.75.128/29.
Ambas cosas las dejo anotadas para confirmarlas con el profesor.

Direccionamiento resumido:
VLAN 2  Servidores            5.3.74.128/25
VLAN 3  Empleados             5.3.74.0/25
VLAN 4  Finanzas              5.3.75.0/27
VLAN 5  TI                    5.3.75.64/27
VLAN 6  WiFi                  5.3.72.0/23
VLAN 300 Docentes/Estudiantes 5.3.64.0/21   (HSRP virtual 5.3.64.1)
VLAN 500 Academicos           5.3.75.32/27  (HSRP virtual 5.3.75.33)
VLAN 999 Administracion       5.3.75.128/29 (HSRP virtual 5.3.75.129)

Enlaces punto a punto:
R3 - SMC1   5.3.75.96/30
R3 - R1     5.3.75.100/30
R3 - R2     5.3.75.104/30
R3 - ISP    209.165.200.224/29
