# aa1-odoo-aws-3capas
Despliegue del ERP Odoo 19 en AWS con una arquitectura de 3 capas en alta disponibilidad.

## Fase 1. Análisis, diseño y documentación
### Definición de la arquitectura en 3 capas y ventajas e inconvenientes frente a un único servidor (monolito) y a una arquitectura en 2 capas
Una arquitectura de 3 capas en AWS se compone por una capa de **presentación** (pública), una capa de **aplicación** (privada) y una capa de **datos** (privada).
Para llevar a cabo esta arquitectura necesitamos crear una VPC con 6 subredes: 2 públicas para la capa de presentación y 4 privadas para las capas de aplicación y de datos. Cada capa tiene una subred en la AZ (Availability Zone) A y la otra en la AZ B para conservar una alta disponibilidad en el caso de que se caigan los servidores de una de las dos.

Dado que la capa de presentación tiene dos subredes públicas a las que se les permite el acceso a Internet (IGW) mediante una tabla de rutas (route table), es la única capa accesible a través de Internet por los usuarios. El balanceador (ALB) es el que se encarga de recibir las peticiones y repartirlas entre los servidores de la aplicación. 
Las subredes privadas obtienen su acceso a internet mediante un NAT Gateway que es el servicio de red encargado de permitir su salida a Internet, pero, a su vez, deniega las conexiones entrantes no solicitadas desde el exterior. 

En esta arquitectura esto nos permite proteger de terceros las capas de aplicación y de datos para evitar exponer información sensible y que caiga en manos inadecuadas (ciberdelincuentes). Esta es la ventaja principal de la arquitectura en 3 capas frente a la de un único servidor (monolito) y a la arquitectura en dos capas. Además, la arquitectura en monolito solamente utiliza una AZ por lo que si el servidor se cae, la aplicación dejaría de funcionar, lo que podría ocasionar pérdidas económicas a la empresa. Esto último no perjudica a una arquitectura en dos capas, puesto que se utilizan dos AZs como en la arquitectura de tres capas, pero la capa de aplicación está totalmente expuesta a Internet, por lo que podría ser vulnerada y que un ciberdelincuente obtuviese finalmente acceso a la capa de datos (a pesar de que las bases de datos se encontrasen alojadas en subredes privadas).
La única ventaja que yo observo en estas dos arquitecturas frente a la de 3 capas es que son más sencillas de montar y, por lo tanto, mucho más económicas de mantener, por lo que podrían ser ideales para una PYME (por ejemplo).

### Descripción de los elementos de una arquitectura en 3 capas
- **VPC**: Una Virtual Private Cloud es una red virtual privada y aislada dentro de una nube pública. Se utiliza para gestionar recursos (instancias EC2, bases de datos y contenedores) y tener control absoluto sobre direccionamiento IP, rutas y seguridad. 
- **Subredes**: Son un rango de direcciones IP dentro de la VPC. Se utilizan para crear recursos de AWS (como instancias de EC2) en subredes específicas. Pueden ser públicas (permiten el acceso directo a Internet) o privadas (restringen la comunicación a la red interna de la VPC).
- **IGW**: El Internet Gateway (*puerta de enlace de Internet*) es el componente de la VPC que permite la comunicación a Internet de forma bidireccional (permite que los recursos con IP pública envíen y reciban tráfico externo). Permite que una subred sea pública siempre y cuando su tabla de rutas (route table) contenga la ruta `0.0.0.0/0 -> IGW`.
- **NAT Gateway**: Un Network Address Translation es un servicio que permite que las instancias de una subred privada se conecten a servicios fuera de la VPC (acceso a Internet), pero no permite que los servicios externos accedan a dichas instancias.
- **Bastion host**: Es un servidor intermedio que ofrece un único punto de acceso desde una red externa a los recursos de subredes privadas (como instancias EC2 o bases de datos RDS). Permite administrar mediante el puerto 22 (SSH) las instancias que no tienen acceso directo desde Internet.
- **ALB**: Un Application Load Balancer es un balanceador de carga que distribuye automáticamente el tráfico entrante entre varios destinos (como instancias EC2, contenedores o direcciones IP) en una o más AZs (zonas de disponibilidad). Solamente envía el tráfico a los destinos que están sanos una vez pasan los *health checks* (comprobaciones de estado).
- **Target Group**: Un grupo de destino es el conjunto de destinos al que el ALB envía el tráfico entrante según unas reglas y un protocolo o puerto definidos. Se encarga de recibir el tráfico del listener, llevar las comprobaciones de estado y únicamente usa destinos sanos (el ALB se encarga de monitorizarlos para ello pasando los *health checks*). Pueden admitir varios tipos de destino (instancias EC2, direcciones IP o funciones Lambda) y un mismo destino puede estar en varios grupos.
- **Launch Template**: Es una "plantilla de lanzamiento" con la información de la configuración de las instancias EC2 que un Auto Scaling Group usa para lanzarlas. Guarda esa configuración para que no se tengan que lanzar cada vez que se necesita una nueva instancia.
- **ASG**: Un Auto Scaling Group (grupo de escalado automático) es un grupo lógico de instancias EC2 que ajusta automáticamente su número según la demanda del número de instancias necesarias o del estado de salud de las mismas. Se encarga de que siempre haya una cantidad correcta de instancias para gestionar la carga de la aplicación.
- **EC2 con Docker**: EC2 es un servidor virtual en la nube donde corre la aplicación; se lanza a partir de una AMI (*Amazon Machine Image*) que contiene el software y el sistema operativo necesarios para arrancar la EC2. Docker es la plataforma que empaqueta Odoo (en el caso de este proyecto) en un contenedor sobre ese servidor.
- **EFS**: Elastic File System es un servicio de almacenamiento de archivos elástico y sin servidor, que tiene como objetivo compartir datos de archivos sin aprovisionar ni administrar capacidad (crece y disminuye automáticamente a medida que se añaden o eliminan archivos). De este modo, es capaz de dar un sistema de archivos común a varias instancias a la vez.
- **RDS Multi-AZ**: Una Relational Database Service es un servicio de alta disponibilidad que mantiene una réplica de la base de datos "en espera" en otra zona de disponibilidad (AZ). Si la instancia principal o su zona fallan, RDS la sustituye automáticamente por la réplica. Por lo tanto, su función principal es dar alta disponibilidad a la base de datos sin intervención manual.
- **Security Groups**: Un grupo de seguridad funciona como un firewall virtual que controla el tráfico que puede llegar a un recurso y salir de él según las reglas que se hayan establecido previamente.

### Diagrama de la arquitectura en 3 capas
<img width="1179" height="635" alt="AWS Cloud (N Virginia USA)" src="https://github.com/user-attachments/assets/96507ca6-c921-468f-9828-9caa559a4dcb" />



### Plan de direccionamiento
| Subred | CIDR | AZ | Tipo | Ruta 0.0.0.0/0 | Recursos |
|---|---|---|---|---|---|
| odoo-public-a | 10.100.1.0/24 | A | Pública | Internet Gateway | ALB, NAT Gateway, Bastion Host |
| odoo-public-b | 10.100.2.0/24 | B | Pública | Internet Gateway | ALB |
| odoo-app-a | 10.100.3.0/24 | A | Privada (aplicación) | NAT Gateway | EC2 Odoo (ASG), EFS |
| odoo-app-b | 10.100.4.0/24 | B | Privada (aplicación) | NAT Gateway | EC2 Odoo (ASG), EFS |
| odoo-data-a | 10.100.5.0/24 | A | Privada (datos) | Sin salida a Internet | RDS principal |
| odoo-data-b | 10.100.6.0/24 | B | Privada (datos) | Sin salida a Internet | RDS standby |

### Tabla de grupos de seguridad
| Security Group     | Asociado a                        | Inbound rules     | Origen                       |
| ------------------ | --------------------------------- | ----------------- | ---------------------------- |
| SG-ALB             | Application Load Balancer         | HTTP 80           | 0.0.0.0/0 (IGW)              |
| SG-Bastion         | EC2 Bastion Host                  | SSH 22            | IP pública (Mi IP)           |
| SG-EC2             | Instancias Odoo (Launch Template) | HTTP 80 <br> SSH 22 | SG-ALB <br> SG-Bastion     |
| SG-EFS             | Montaje de EFS                    | NFS 2049          | SG-EC2                       |
| SG-Postgres        | Instancia RDS                     | PostgreSQL 5432   | SG-EC2                       |

- SG-ALB: el security group del balanceador es el único que tiene permitida la entrada desde Internet. Tiene una regla inbound HTTP (puerto 80) con origen 0.0.0.0/0 (Internet Gateway), es decir, cualquier dirección IP, así cualquier usuario puede acceder a la web.

- SG-Bastion: el security group del Bastion Host tiene abierto el puerto 22 (SSH) con origen la propia IP pública de nuestro ordenador. Así solamente nosotros podemos conectarnos directamente a las instancias de EC2, a través del Bastion, en caso de necesitar configurar algo.

- SG-EC2: el security group de las instancias EC2 tienen los puertos 80 y 22 abiertos. El 80 sólo acepta tráfico con origen SG-ALB, de modo que los usuarios acceden a la aplicación únicamente a través del balanceador. El puerto 22 sólo acepta tráfico con origen SG-Bastion, por lo que solamente podemos administrar las instancias desde el bastion.

- SG-EFS: el security group del sistema de ficheros tiene como regla de entrada NFS (puerto 2049) con origen SG-EC2. Así todas las instancias comparten los mismos ficheros y los datos viven fuera de la instancia para que no se pierdan cuando el ASG elimine una.

- SG-Postgres: el security group de la base de datos PostgreSQL tiene abierto el puerto 5432 (el puerto por defecto de PostgreSQL) con origen SG-EC2. Así solamente las instancias de Odoo pueden acceder a la base de datos y los datos se guardan fuera de la instancia para que no se pierdan cuando el ASG elimine una.

> *NOTA: como en la actividad de aprendizaje no se solicita modificar las reglas outbound, he mantenido todas por defecto de AWS, que permiten todo el tráfico hacia 0.0.0.0/0.*

### Explicación de por qué Odoo necesita EFS y RDS
Odoo necesita EFS y RDS porque el ASG crea y elimina instancias constantemente (como se ha mencionado previamente hace comprobaciones de estado en cada una de las instancias y las sustituye si son malas), por lo que si no utilizara EFS y RDS, todo lo guardado dentro del disco de una instancia o dentro de un contenedor se perdería. El ASG también puede eliminar una instancia cuando se reduce la capacidad de la aplicación o cuando se termina con una de ellas a mano, que, de cualquiera de los dos modos, la instancia se ve reemplazada de inmediato sin perder nada de información (siempre y cuando se utilice EFS y RDS).
Por ello, si se guardara únicamente la información en el contenedor quedaría en su capa de escritura y se perdería al eliminarse; en el disco de la instancia ocurriría lo mismo y se perderían la base de datos, los adjuntos y las sesiones guardadas.

### Estimación del coste mensual 
> *NOTA: Este precio se ha calculado teniendo en cuenta que puede haber desde 2 instancias de EC2 hasta 4 (por ello habría que hacer una media aproximada). La capacidad mensual del NAT Gateway se ha calculado sobre 1 TB al igual que la capacidad del Balanceador (ALB). En la base de datos he dejado 20 GB que es lo que yo tengo en mi proyecto en concreto.*
<img width="1782" height="855" alt="price" src="https://github.com/user-attachments/assets/919c1fe3-22c2-4cf1-ad69-2c6d9d4b00da" />



## Fase 2. Capa de red y seguridad
### Mapa de recursos de la VPC
<img width="1622" height="596" alt="mapa-recursos-VPC" src="https://github.com/user-attachments/assets/103ea43d-1095-4517-acac-3e3eaaebd630" /> 


### Listado de subredes con su CIDR y AZ
<img width="1680" height="242" alt="subredes-CIDR-AZ" src="https://github.com/user-attachments/assets/9e1350dc-ce59-4cd4-beca-d0a16a097d6a" />


### Tablas de rutas con sus asociaciones
**Tabla de ruta pública que tiene asociadas las dos subredes públicas**
<img width="1173" height="378" alt="public-Route-Table" src="https://github.com/user-attachments/assets/f22106ad-96bb-473b-a738-518b9fd307ee" />

**Tabla de ruta de aplicación que tiene asociadas las dos subredes privadas destinadas a la app**
<img width="1157" height="384" alt="app-Route-Table" src="https://github.com/user-attachments/assets/66770c96-fc46-4679-ab7b-410bdb75b52f" />

**Tabla de ruta de datos que tiene asociadas las dos subredes privadas destinadas a la base de datos**
<img width="1156" height="365" alt="data-Route-Table" src="https://github.com/user-attachments/assets/58d768d6-24a0-498c-bf33-05f0bb7bbca6" />


### Reglas de entrada de cada grupo de seguridad
#### **SG del Balanceador**
<img width="1202" height="494" alt="SG-ALB" src="https://github.com/user-attachments/assets/141590db-ca41-4d8c-8e25-27594f9acebd" />

#### **SG del Bastion Host**
<img width="1246" height="502" alt="SG-bastion" src="https://github.com/user-attachments/assets/ce5269bd-3a05-4871-a56e-4a697edd5c28" />

#### **SG de la instancia EC2**
<img width="1358" height="517" alt="SG-EC2" src="https://github.com/user-attachments/assets/1cd347e0-53c0-437b-ab64-d4e7beb8ddc7" />

#### **SG del EFS**
<img width="1337" height="497" alt="SG-EFS" src="https://github.com/user-attachments/assets/80eca465-9c6a-470b-a813-7efc82245226" />

#### **SG del Postgres**
<img width="1388" height="500" alt="SG-postgres" src="https://github.com/user-attachments/assets/54411323-5d14-4663-8f5f-dfd13388c179" />


### Conexión SSH al bastion
Para la conexión por SSH al EC2 Bastion Host me he dirigido a la página que lanza mi laboratorio actual y he abierto AWS Details para poder descargar el archivo PEM que contiene la clave privada para poder conectarme posteriormente a la instancia desde mi máquina por el puerto 22. 
<img width="1771" height="645" alt="pem" src="https://github.com/user-attachments/assets/08cc086f-1ea9-4e22-ad05-23f666e419c1" />

Una vez descargada, he abierto una consola de Ubuntu (desde PowerShell ya que yo utilizo Windows) y he realizado los siguientes pasos:
1. He creado un directorio oculto llamado *ssh*.
2. He utilizado el comando `chmod 700` en dicho directorio para otorgar únicamente permiso absoluto a mi usuario y quitar los permisos de lectura, escritura y ejecución a grupos y otros (comprobado en la siguiente línea de comandos con `ls -la` para listar archivos ocultos y mostrar el directorio en formato largo.
3. He copiado el archivo .pem descargado previamente (*labuser.pem*) de mi directorio de descargas al nuevo directorio *ssh*.
4. He cambiado los permisos del archivo *labuser.pem* con el comando `chmod 400` para otorgar solamente permiso de lectura a mi usuario y posteriormente he comprobado que el comando se ha ejecutado con éxito.
5. He lanzado el comando `ssh -i` seguido del archivo .pem y la IP pública de la máquina EC2 del bastion creada con Amazon Linux 2023 para autenticarme con mi clave privada y poder tomar control de la EC2.
<img width="757" height="560" alt="pem2" src="https://github.com/user-attachments/assets/44981309-9cf9-43c2-9730-931afa3c8b1e" />

> *NOTA: Crear el directorio **ssh** en oculto y realizar el cambio de permisos de dicho directorio y del archivo .pem lo he hecho voluntariamente como medida preventiva de seguridad, al igual que la censura de mi IP pública y la IP de mi instancia de EC2.*


## Fase 3. Capa de datos y primera instancia de Odoo
### RDS en Multi-AZ y sin acceso público
<img width="1404" height="828" alt="rds1" src="https://github.com/user-attachments/assets/9a9a71a2-a55d-49b4-a848-7339684fd16b" />
<img width="718" height="315" alt="rds2" src="https://github.com/user-attachments/assets/378aa38f-3e87-4879-951f-f90bba3e83b5" />


### DB subnet group
<img width="1257" height="477" alt="SUBNET" src="https://github.com/user-attachments/assets/df9e4233-5a79-4888-b37c-d670105fed31" />



### EFS con puntos de montaje en las dos AZ
<img width="1521" height="800" alt="efs" src="https://github.com/user-attachments/assets/68fcf5d8-7a53-4a6b-b24f-cf1cf210b5f0" />



### Conexión por SSH a la primera instancia Odoo a través del Bastion
> *NOTA: Adjunto una resolución de problemas que he tenido a la hora de conectarme por SSH a la instancia a través del Bastion Host.*

En esta primera captura se aprecia como no podía conectarme con el agente SSH porque no lo había arrancado en esa terminal, por lo que he usado el comando `eval "$(ssh-agent -s)` para configurar la terminal y poder utilizar el agente.
Posteriormente, al ejecutar `ssh -J ec2-user@100.57.93.87 ubuntu@10.100.3.113` para entrar a la instancia de Odoo privada a través del bastion, mi terminal se ha quedado colgada y he tenido que cancelar el comando con `Ctrl + C`.
<img width="736" height="193" alt="1" src="https://github.com/user-attachments/assets/2b3439ab-f8b5-4d60-bf3e-22234f85a3ac" />

Para averiguar que ha podido fallar exactamente, he ejecutado el siguiente comando `ssh -v -J ec2-user@100.57.93.87 ubuntu@10.100.3.113` (con *verbose* para que me especificara cuál podía ser el problema de conexión). Como podemos observar el log se detiene cuando se conecta por el puerto 22 al bastion.
<img width="883" height="537" alt="2" src="https://github.com/user-attachments/assets/b38ad635-c67c-4f88-a238-7e958420b320" />

He mirado cuál es mi IP pública con el comando `curl ifconfig.me` y comparándola con la IP pública que había configurado ayer en el bastion, he descubierto que había cambiado (terminación actualmente en 8 y en el bastion terminaba en 3).
<img width="417" height="39" alt="3" src="https://github.com/user-attachments/assets/8f3bea39-f2da-435e-a30d-16eb9f784722" />
<img width="1243" height="228" alt="4" src="https://github.com/user-attachments/assets/ed83073a-c290-4e6a-9f0e-69425a332f10" />

Una vez modificado, he podido acceder a la instancia de Odoo a través del bastion, sin embargo, al ejecutar el comando solicitado `sudo tail -f /var/log/cloud-init-output.log` para poder hacer captura de la evidencia del **final del log de cloud-init sin errores**, me he fijado que al montar la RDS se me ha olvidado ponerle nombre a la base de datos, por lo tanto he procedido a eliminar la instancia EC2 de inicialización de Odoo y la RDS para crear una nueva y volver a ejecutar el archivo bash correctamente para que popularice la RDS sin ningún error.
<img width="1095" height="360" alt="5" src="https://github.com/user-attachments/assets/e3453a3a-e5ad-4659-83f1-2dc7ca918608" />


### Progreso del user-data `sudo tail -f /var/log/cloud-init-output.log`
<img width="734" height="385" alt="01" src="https://github.com/user-attachments/assets/5a64c278-1877-4a09-929c-bd9ed51c2fe6" />
<img width="1087" height="120" alt="02" src="https://github.com/user-attachments/assets/20bb5d3b-b752-4ff4-8570-956da20f2bc1" />


### Contenedor odoo19 en marcha `sudo docker ps` y `sudo docker logs --tail=100 odoo19`
<img width="1092" height="94" alt="03" src="https://github.com/user-attachments/assets/706d9231-6315-4c98-b5f7-7b5eeff1799e" />
<img width="1683" height="875" alt="04" src="https://github.com/user-attachments/assets/6d76ff11-d145-410f-ae89-71f85fba5fab" />


### EFS montado `df -h | grep odoo-efs`
<img width="792" height="41" alt="05" src="https://github.com/user-attachments/assets/c23aaa3e-ec09-4147-b067-e2109fc54b75" />



## Fase 4. Capa de presentación, Auto Scaling y pruebas de alta disponibilidad
Una vez listas las instancias del ASG (estado *healthy* en el Target Group) he decidido terminar con la primera instancia de inicialización.
<img width="1275" height="607" alt="F1" src="https://github.com/user-attachments/assets/513f5076-69bc-4bee-b7a6-79fbbc3688ac" />
<img width="1210" height="212" alt="F2" src="https://github.com/user-attachments/assets/10ebd85a-45eb-4257-9b73-fea01435ffef" />


### Pruebas de alta disponibilidad
#### 1. Persistencia:

*Una vez cambiada la contraseña, he instalado la aplicación Facturación de Odoo y he creado una factura con el fichero adjunto factura_demo.jpg*
<img width="1895" height="942" alt="FFAA" src="https://github.com/user-attachments/assets/ccd592a3-0407-4cce-aaef-dc5a62c9355b" />


#### 2. Autorreparación:

Termino con la instancia de la AZ B:
<img width="913" height="211" alt="p2-1" src="https://github.com/user-attachments/assets/ac120340-0fc3-4f1f-98fe-92f5fa9c13cd" />

El ASG comienza a lanzar una nueva instancia de EC2:
<img width="1656" height="366" alt="p2-2" src="https://github.com/user-attachments/assets/266f9515-43cc-4d2b-8e12-16e7a1512bf4" />

Finalmente, compruebo en el Target Group del balanceador como la nueva instancia de la AZ B pasa a healthy:
<img width="825" height="321" alt="p2-3" src="https://github.com/user-attachments/assets/4d3c053d-b681-4350-9371-0b1d50379687" />


#### 3. Escalado

Dentro del ASG cambio la capacidad deseada de 2 a 3:
<img width="912" height="417" alt="p3-1" src="https://github.com/user-attachments/assets/6eedae85-fad7-49e8-9fca-0086c38229d3" />

La nueva instancia se crea en la AZ A:
<img width="886" height="222" alt="p3-2" src="https://github.com/user-attachments/assets/b3c43356-3c0e-4b28-94dd-cd9064e12ea3" />

Vuelvo a cambiar la capacidad deseada de 3 a 2 instancias:
<img width="1612" height="301" alt="p3-3" src="https://github.com/user-attachments/assets/48c9c309-99fb-4b10-851a-c65f8039740a" />


#### 4. Failover de la base de datos

Reiniciando la instancia con la opción *reboot with failover*:
<img width="1654" height="305" alt="p4-1" src="https://github.com/user-attachments/assets/12b30b80-2162-4383-8441-1c9cda140d0d" />

Comprobación de los eventos en *logs $ events* dentro de RDS:
<img width="1435" height="268" alt="p4-2" src="https://github.com/user-attachments/assets/dd9e504d-fddc-48af-b6f4-4ec6a3876b23" />

Comprobación de los segundos exactos que le ha costado reiniciarse (35 segundos en total) desde la CloudShell que tiene incorporada AWS:
<img width="591" height="687" alt="p4-3" src="https://github.com/user-attachments/assets/0135fee7-bc7f-4c46-999a-0fd0933a179a" />


En Odoo al actualizarlo nada más darle a la opción de *reboot with failover* seguía funcionando con total normalidad.


#### 5. Aislamiento

Instancias sin IP pública:
<img width="1242" height="561" alt="p5-1" src="https://github.com/user-attachments/assets/cbca95b7-22e4-4e4e-ba7c-666f241231df" />
<img width="1219" height="566" alt="p5-2" src="https://github.com/user-attachments/assets/56344ce9-d0dc-46f6-8ba9-ced1fd270f75" />


RDS sin IP pública:

<img width="446" height="339" alt="p5-3" src="https://github.com/user-attachments/assets/a0b2643f-9c56-4e4a-82b9-8430a046d71e" />

Acceso a Odoo permitido por el Balanceador (ALB) tanto de las instancias como del RDS:
<img width="1363" height="538" alt="p5-4" src="https://github.com/user-attachments/assets/d0a4a9d8-af32-485e-98d1-56ae778ecdc2" />
<img width="1341" height="518" alt="p5-5" src="https://github.com/user-attachments/assets/9d0459e2-32c4-4c1d-a579-79ce59058871" />
<img width="1229" height="380" alt="p5-6" src="https://github.com/user-attachments/assets/c96ad5e1-16f3-4b3f-abf3-6fb250713770" />


### Launch Template
<img width="1426" height="774" alt="launch-template" src="https://github.com/user-attachments/assets/7211fdd0-53fd-4e57-a580-b31d3cee2916" />

### Target Group 
<img width="1572" height="593" alt="tg" src="https://github.com/user-attachments/assets/99139891-5f21-4347-8758-ba01a4700600" />

### ALB con su listener
<img width="1618" height="524" alt="alb-listener" src="https://github.com/user-attachments/assets/3209675a-8db7-4507-9270-f2a21d1bb130" />

### ASG con su política de escalado e historial de actividad
<img width="1538" height="535" alt="asg1" src="https://github.com/user-attachments/assets/21e789e4-5f79-487a-bafd-f28e51a478a6" />
<img width="360" height="553" alt="asg2" src="https://github.com/user-attachments/assets/af2bceef-46a5-4308-8b13-ee01f478b5e9" />
<img width="1631" height="591" alt="asg3" src="https://github.com/user-attachments/assets/82394960-4675-4394-8ad7-731a47c6539b" />

### Odoo abierto con el DNS del ALB
<img width="460" height="59" alt="alb1" src="https://github.com/user-attachments/assets/db90587b-6fb3-40cf-a5e7-202b922282ce" />
<img width="1287" height="290" alt="alb2" src="https://github.com/user-attachments/assets/8c972b06-7e59-431e-8d33-89a449c1bbd3" />



## Ampliaciones voluntarias
### HTTPS en el ALB (listener 443 con certificado) y redirección de HTTP a HTTPS
#### Primero he registrado mi dominio en *dnsexit.com* con el nombre *actividadaprendizaje*
<img width="913" height="368" alt="1-extra-1" src="https://github.com/user-attachments/assets/3c710d4d-335f-48ff-add8-93d2f2a46c80" />
<img width="834" height="641" alt="2-extra-2" src="https://github.com/user-attachments/assets/501dcaed-7234-4ba0-b118-f9de945e7bab" />

#### Posteriormente, me he dirigido a mi nuevo DNS y he añadido un registro CAA para que no haya ningún problema con AWS
> *NOTA: La primera vez me ha dado error AWS al registrar el certificado por no haber realizado este paso*
<img width="1805" height="707" alt="extra-3" src="https://github.com/user-attachments/assets/16617486-73c0-4876-bff9-18ecd5078062" />

#### Dentro de AWS en Certificate Manager he solicitado un nuevo certificado
<img width="1881" height="456" alt="extra-4" src="https://github.com/user-attachments/assets/70a8bea0-b8de-4ace-a141-8306ad64fa4a" />
<img width="1658" height="414" alt="extra-5" src="https://github.com/user-attachments/assets/42bd1c22-b34f-4cc4-8677-2beb82e986b7" />

#### El nombre de la web de Odoo he decidido que sea *odoo.actividadaprendizaje.work.gd*
<img width="1284" height="811" alt="extra-6" src="https://github.com/user-attachments/assets/b1878071-0a64-46b7-a6be-911e1c235c1f" />

#### Una vez solicitado, dentro del propio certificado, nos dirigimos a la parte de *domain validation* y nos fijamos en el nombre y en el valor del CNAME (los copiaremos y pegaremos en el siguiente paso).
<img width="1460" height="197" alt="extra-7" src="https://github.com/user-attachments/assets/85138b86-3808-436b-9f11-096a00d95aec" />

#### Nos dirigimos de nuevo a *dnsexit.com* y volvemos a editar el dominio que hemos creado añadiendo un *alias/CNAME Record*
<img width="1586" height="358" alt="extra-8" src="https://github.com/user-attachments/assets/cbbb814a-3228-4e39-921c-40fa7df6dffc" />

#### En el alias pondremos el nombre del CNAME que hemos visto previamente (eliminando la parte final, es decir, *actividadaprendizaje.work.gd* puesto que lo rellena automáticamente *dnsexit*).
#### Seleccionamos *external host* y pegamos ahí el valor del CNAME.
<img width="1234" height="439" alt="extra-9" src="https://github.com/user-attachments/assets/95d97612-9952-4416-ad41-6d9599670a12" />

#### Una vez finalizados estos pasos, en AWS miramos si nuestro certificado ya ha sido aprobado.
<img width="1555" height="221" alt="extra-10" src="https://github.com/user-attachments/assets/97c550c8-a3f1-4cdf-9eca-b83e693cab7f" />

#### Nos dirigimos a EC2 y vamos a nuestro balanceador (ALB) para modificar nuestro listener y cambiar del puerto 80 (HTTP) para que se redirija al puerto 443 (HTTPS)
<img width="1320" height="766" alt="extra-2" src="https://github.com/user-attachments/assets/6dffaa28-af30-4f7f-a710-fd644b22fd15" />

#### Después añadimos otro listener con el protocolo 443 redirigiéndolo hacia nuestro Target Group del balanceador (TG-ALB) y seleccionamos el certificado que hemos creado previamente (desde ACM).
<img width="1574" height="753" alt="extra-11" src="https://github.com/user-attachments/assets/d43c21d6-9af5-4eff-83c0-74d4142fb871" />
<img width="1545" height="627" alt="extra-12" src="https://github.com/user-attachments/assets/05802e26-93df-4407-bf2f-a5c080377cd0" />

#### En este punto he recordado que Odoo no podía salir hacia el puerto 443 porque no había puesto una nueva regla inbound dentro del Security Group del balanceador (SG-ALB), por lo tanto, es primordial ir al Security Group y añadir el puerto 443 con origen 0.0.0.0/0 al igual que teníamos el puerto 80
<img width="1464" height="310" alt="extra-13" src="https://github.com/user-attachments/assets/55032b98-c842-4523-b3a4-a465462f764c" />


#### De este modo ya estaría completado el proceso de redirigir de HTTP a HTTPS con certificado, pero he decidido cambiarle el nombre al dominio, para ello, copiamos el enlace de Odoo que nos proporciona el balanceador
<img width="1500" height="783" alt="dextra" src="https://github.com/user-attachments/assets/bde9dd2e-9f32-44df-a2b9-f1257748d97c" />

#### Volvemos a *dnsextra.com* para añadir un nuevo alias/CNAME al que yo he llamado *odoo.actividadaprendizaje.work.gd* con un external host con el DNS del balanceador
<img width="1192" height="552" alt="dextra-2" src="https://github.com/user-attachments/assets/82beebdf-8869-4b04-a84d-be239c199886" />

#### Finalmente, he accedido al nuevo enlace mediante HTTP y automáticamente se ha redirigido a HTTPS
<img width="1348" height="680" alt="dextra-3" src="https://github.com/user-attachments/assets/e2af4eb5-3ae4-4f64-87ef-603f60604b51" />


### Un NAT Gateway por AZ, explicando qué problema resuelve
> *NOTA: El proceso es exactamente el mismo que se ha realizado a la hora de crear el primer NAT Gateway. Posteriormente se he creado las route tables necesarias para la AZ B.*

<img width="1885" height="589" alt="nat-azb" src="https://github.com/user-attachments/assets/5ea7105f-9e52-4c18-88d9-4cf8a5e2cf1b" />
<img width="1119" height="576" alt="nat-azb-2" src="https://github.com/user-attachments/assets/9b3c0285-6ad9-442f-aa5f-0bb8cd3b5b8e" />
<img width="1103" height="564" alt="nat-azb-3" src="https://github.com/user-attachments/assets/b4191f54-8718-4fd1-a6bc-d6026b3217ce" />
<img width="1138" height="553" alt="nat-azb-4" src="https://github.com/user-attachments/assets/56a5938e-8161-4379-b929-dd51cc6ac3e7" />

#### Tener un NAT Gateway en cada AZ evita que la salida a Internet dependa de una sola zona. Si una AZ falla, las instancias de la otra siguen saliendo a Internet por su propia NAT, y la aplicación sigue funcionando.
