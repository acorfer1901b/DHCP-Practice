# DHCP - Practice A

Guía completa de la práctica **DHCP Practice A**, preparada como material de consulta para realizarla desde cero y repasar sus comprobaciones durante el examen.

La guía sigue la versión más reciente del enunciado incluida en el material: **DHCP. Practice A, 9 páginas**. Esa versión configura tres máquinas (`server`, `cliente` e `impresora`) y añade al final el enrutamiento y NAT. En el ZIP de apuntes también aparece una versión anterior de 8 páginas: contiene una errata en la IP del servidor interno (`192.168.57.0.10`) y no incluye el apartado de NAT. Para esta práctica, la IP correcta del servidor es **192.168.57.10**.

> **Importante:** el enunciado indica que la documentación debe guardarse en `doc/` y que no se deben incluir capturas de pantalla. Se pueden pegar salidas de comandos en texto, pero hay que indicar también el comando que las ha generado. Esta guía no utiliza imágenes.

---

## Índice

1. [Objetivo y topología](#1-objetivo-y-topología)
2. [Archivos del repositorio](#2-archivos-del-repositorio)
3. [Conceptos que hay que entender](#3-conceptos-que-hay-que-entender)
4. [Preparar Git y Vagrant](#4-preparar-git-y-vagrant)
5. [Configurar las interfaces del servidor](#5-configurar-las-interfaces-del-servidor)
6. [Instalar ISC DHCP Server](#6-instalar-isc-dhcp-server)
7. [Configurar `dhcpd.conf`](#7-configurar-dhcpdconf)
8. [Validar y arrancar el servicio DHCP](#8-validar-y-arrancar-el-servicio-dhcp)
9. [Prueba 3: obtener una IP dinámica en el cliente](#9-prueba-3-obtener-una-ip-dinámica-en-el-cliente)
10. [Prueba 4: reservar una IP por MAC para la impresora](#10-prueba-4-reservar-una-ip-por-mac-para-la-impresora)
11. [Prueba 5: enrutamiento y NAT](#11-prueba-5-enrutamiento-y-nat)
12. [Sincronizar el repositorio con GitHub](#12-sincronizar-el-repositorio-con-github)
13. [Diagnóstico de problemas](#13-diagnóstico-de-problemas)
14. [Resumen de direcciones, tiempos y comandos](#14-resumen-de-direcciones-tiempos-y-comandos)
15. [Preguntas rápidas para repasar](#15-preguntas-rápidas-para-repasar)

---

## 1. Objetivo y topología

El objetivo es configurar una máquina Linux como **servidor DHCP**. El servidor estará conectado a dos redes:

- Una red pública, correspondiente a la red física del aula o de casa. Esta conexión permite que el servidor salga a Internet.
- Una red interna de VirtualBox llamada `intnet`, con direccionamiento `192.168.57.0/24`. En esta red estarán el servidor DHCP, un cliente normal y una impresora.

El servidor entrega automáticamente una dirección IP al cliente `cliente`. La máquina `impresora` también solicita su configuración por DHCP, pero el servidor siempre debe asignarle `192.168.57.111` porque su dirección MAC está reservada en `dhcpd.conf`.

### 1.1. Tabla de la red interna

| Equipo | Nombre de la VM | IP en `intnet` | Obtención de IP |
|---|---|---:|---|
| Servidor DHCP | `server` | `192.168.57.10/24` | Configurada fija en Vagrant |
| Cliente | `cliente` | Entre `192.168.57.20` y `192.168.57.50` | Dinámica, mediante DHCP |
| Impresora | `impresora` | `192.168.57.111` | Reserva DHCP asociada a su MAC |

La red es `192.168.57.0/24` y su máscara es `255.255.255.0`.

La IP del servidor no pertenece al rango dinámico. La IP reservada de la impresora tampoco pertenece al rango dinámico.

### 1.2. Esquema lógico

```text
                      RED PÚBLICA
                 (aula / casa / Internet)
                            |
                     interfaz pública
                            |
                    +---------------+
                    |    SERVER     |
                    | DHCP / ROUTER |
                    | 192.168.57.10 |
                    +---------------+
                            |
                  Red interna VirtualBox
                     nombre: intnet
                 red: 192.168.57.0/24
                            |
                +-----------+-----------+
                |                       |
          +-----------+           +-------------+
          |  CLIENTE  |           |  IMPRESORA  |
          | DHCP      |           | DHCP        |
          | .20-.50   |           | .111 fija   |
          +-----------+           +-------------+
```

La red interna `intnet` es una red de nivel 2 aislada: las máquinas conectadas a ella se comunican entre sí, pero no salen a Internet directamente. Por eso, más adelante, el servidor tendrá que hacer de router y aplicar NAT.

### 1.3. Qué hace cada máquina

- **`server`:** tiene dos interfaces configuradas por el proyecto (una pública y otra en `intnet`). Instala `isc-dhcp-server`, entrega las direcciones IP y, en el último apartado, enruta el tráfico de los clientes hacia la red pública.
- **`cliente`:** está conectado a `intnet` y obtiene una IP dinámica del servidor.
- **`impresora`:** está conectada a `intnet`, solicita una IP por DHCP y recibe siempre `192.168.57.111` por su MAC.

---

## 2. Archivos del repositorio

El ZIP entregado contiene esta estructura:

```text
DHCP-Practice-main/
├── README.md
├── Vagrantfile
├── dhcpd.conf
└── doc/
    ├── evidencia_cliente.txt
    └── evidencia_impresora.txt
```

### 2.1. `Vagrantfile`

Define las tres máquinas virtuales y sus conexiones de red. **No instala ISC DHCP Server ni ejecuta scripts de configuración**. La instalación y la configuración del servicio se hacen manualmente dentro de `server` siguiendo esta guía.

### 2.2. `dhcpd.conf`

Contiene la configuración de ISC DHCP: tiempos de concesión, dominio, servidores DNS, rango dinámico y reserva de la impresora.

El archivo incluido conserva parte de la plantilla de ejemplo de Debian y después añade los valores de la práctica. Para evitar confundir valores de ejemplo con valores reales del laboratorio, en el apartado [7](#7-configurar-dhcpdconf) aparece una versión limpia que reúne los parámetros activos de la práctica.

### 2.3. Carpeta `doc/`

Contiene dos notas de evidencia:

- `evidencia_cliente.txt`: indica que el cliente obtuvo una IP dinámica.
- `evidencia_impresora.txt`: indica que la impresora recibió `192.168.57.111`.

El enunciado pide documentar el progreso en texto e incluir el comando que genera cada salida. Esas dos notas son resúmenes; si se necesita una evidencia más completa, añade el comando y su salida real, por ejemplo `ip -br a`, `ip route` o una consulta del archivo de concesiones. No inventes direcciones ni salidas: copia las que muestre tu máquina.

### 2.4. Archivos que se crean dentro de `server`

Estos archivos pertenecen a la máquina virtual y no aparecen inicialmente en el repositorio:

| Ruta dentro de `server` | Función |
|---|---|
| `/etc/default/isc-dhcp-server` | Indica por qué interfaz escucha el servicio DHCP |
| `/etc/dhcp/dhcpd.conf` | Configuración principal del servidor DHCP |
| `/etc/dhcp/dhcpd.conf.bak` | Copia de seguridad antes de modificar la configuración |
| `/var/lib/dhcp/dhcpd.leases` | Base de datos de concesiones DHCP |
| `/var/log/syslog` | Registro de mensajes del sistema, incluidos los mensajes DHCP cuando syslog está configurado |

---

## 3. Conceptos que hay que entender

### 3.1. ¿Qué es DHCP?

DHCP (*Dynamic Host Configuration Protocol*) permite que un equipo cliente solicite automáticamente su configuración de red. El servidor puede asignarle una dirección IP y comunicarle otros parámetros de red, como la máscara, el dominio y los servidores DNS.

En esta práctica se utiliza **ISC DHCP Server**, cuyo proceso servidor se llama `dhcpd` y cuyo servicio de Debian se llama `isc-dhcp-server`.

### 3.2. Concesión o lease

Una dirección dinámica no se entrega necesariamente para siempre. Se concede durante un periodo de tiempo, llamado *lease* o concesión. Antes de que expire, el cliente puede renovar esa concesión.

En esta práctica:

- La concesión dinámica normal tiene un tiempo predeterminado de 1 día.
- El tiempo máximo permitido para una concesión normal es de 8 días.
- La impresora tiene un tiempo predeterminado de 2 horas.

Los tiempos de `dhcpd.conf` se expresan en **segundos**.

### 3.3. Proceso DORA

Cuando un cliente necesita una dirección, se intercambian cuatro mensajes. Es habitual recordarlos como DORA:

| Fase | Mensaje | Qué sucede |
|---|---|---|
| 1 | `DHCPDISCOVER` | El cliente busca un servidor DHCP disponible. |
| 2 | `DHCPOFFER` | El servidor ofrece una dirección IP disponible. |
| 3 | `DHCPREQUEST` | El cliente solicita la dirección que acepta. |
| 4 | `DHCPACK` | El servidor confirma la concesión. |

En el log del servidor aparecen mensajes similares a estos. Las direcciones y MAC del ejemplo del enunciado son ilustrativas; las de tu laboratorio serán las que tengan tus máquinas:

```text
DHCPDISCOVER from <MAC_CLIENTE> via <INTERFAZ_INTERNA>
DHCPOFFER on 192.168.57.X to <MAC_CLIENTE> via <INTERFAZ_INTERNA>
DHCPREQUEST for 192.168.57.X from <MAC_CLIENTE> via <INTERFAZ_INTERNA>
DHCPACK on 192.168.57.X to <MAC_CLIENTE> via <INTERFAZ_INTERNA>
```

### 3.4. IP dinámica frente a reserva por MAC

- **Asignación dinámica:** el cliente recibe una IP disponible dentro de `range`. En esta práctica, el cliente normal recibe una dirección entre `.20` y `.50`.
- **Reserva por MAC:** el servidor identifica al cliente por su dirección física (MAC) y le asigna siempre la IP declarada en `fixed-address`. La impresora recibe `.111`.

La impresora sigue utilizando DHCP: no se configura manualmente la IP en el sistema invitado. La reserva está hecha en el servidor DHCP.

---

## 4. Preparar Git y Vagrant

Ejecuta estos comandos desde la terminal del **host**, dentro de la carpeta que contiene `Vagrantfile`.

### 4.1. Inicializar el repositorio Git

El enunciado pide iniciar un repositorio, crear `.gitignore` y hacer un commit inicial:

```bash
git init
git commit --allow-empty -m "Initial commit: Setup DHCP Practice repository"
```

Crea un `.gitignore` básico para no versionar el estado local de Vagrant ni archivos temporales del editor:

```gitignore
.vagrant/
*.swp
*~
```

Después añade los archivos del proyecto y crea otro commit:

```bash
git add Vagrantfile dhcpd.conf doc .gitignore
git commit -m "Add DHCP practice files"
```

El primer commit vacío es el que propone el enunciado. El segundo guarda los archivos reales del laboratorio.

### 4.2. Entender el `Vagrantfile`

El proyecto utiliza la box:

```ruby
config.vm.box = "debian/bookworm64"
```

Esto indica que las máquinas se crean a partir de Debian Bookworm de 64 bits.

#### Servidor

```ruby
config.vm.define "server" do |server|
  server.vm.hostname = "server"
  server.vm.network "public_network", bridge: "enp4s0"
  server.vm.network "private_network",
                     ip: "192.168.57.10",
                     virtualbox__intnet: "intnet"
end
```

- `public_network`: conecta el servidor a una red física del host mediante un adaptador en puente (*bridged*).
- `bridge: "enp4s0"`: nombre del adaptador de red del **host** seleccionado en este repositorio. No es el nombre de la interfaz interna dentro de Debian.
- `private_network`: crea una segunda conexión de red para la máquina.
- `ip: "192.168.57.10"`: fija la IP del servidor en la red del laboratorio.
- `virtualbox__intnet: "intnet"`: conecta esta interfaz a la red interna de VirtualBox llamada `intnet`.

**Atención:** `enp4s0` depende del equipo anfitrión. Si Vagrant/VirtualBox no encuentra ese adaptador, sustituye el valor por el nombre exacto de la tarjeta física del host o elige el adaptador correcto cuando VirtualBox lo solicite. No cambies la IP interna `192.168.57.10` ni el nombre `intnet` de esta práctica.

#### Cliente

```ruby
config.vm.define "cliente" do |cliente|
  cliente.vm.hostname = "cliente"
  cliente.vm.network "private_network",
                      type: "dhcp",
                      virtualbox__intnet: "intnet"
end
```

`type: "dhcp"` indica que la interfaz de la máquina cliente debe configurarse mediante DHCP. Al usar el mismo `virtualbox__intnet: "intnet"`, el cliente queda conectado a la misma red interna que el servidor.

#### Impresora

```ruby
config.vm.define "impresora" do |impresora|
  impresora.vm.hostname = "impresora"
  impresora.vm.network "private_network",
                      type: "dhcp",
                      mac: "080027112233",
                      virtualbox__intnet: "intnet"
end
```

La impresora también solicita su configuración por DHCP, pero el Vagrantfile le fija la MAC `080027112233`. En la configuración de ISC DHCP esa misma MAC debe escribirse con dos puntos: `08:00:27:11:22:33`.

### 4.3. Validar y arrancar las máquinas

Comprueba el Vagrantfile:

```bash
vagrant validate
```

Arranca primero el servidor:

```bash
vagrant up server
vagrant status
```

Entra en él:

```bash
vagrant ssh server
```

Es recomendable configurar el servidor DHCP antes de arrancar las máquinas cliente e impresora. Una vez que el servicio esté activo, arranca las otras dos:

```bash
vagrant up cliente
vagrant up impresora
vagrant status
```

Acceso a cada máquina:

```bash
vagrant ssh server
vagrant ssh cliente
vagrant ssh impresora
```

Para salir de la máquina virtual:

```bash
exit
```

Otros comandos útiles desde el host:

```bash
vagrant status       # Estado de las máquinas
vagrant halt         # Apaga las máquinas
vagrant reload       # Reinicia las máquinas
vagrant destroy -f   # Elimina las máquinas virtuales
```

`vagrant destroy -f` elimina las máquinas. No lo uses si solo quieres reiniciar el laboratorio.

---

## 5. Configurar las interfaces del servidor

Entra en el servidor:

```bash
vagrant ssh server
```

El servidor tiene que disponer de una interfaz conectada a la red pública y otra conectada a `intnet`. La interfaz interna debe tener `192.168.57.10/24`.

### 5.1. Identificar las interfaces

Ejecuta:

```bash
ip -br a
ip route
```

`ip -br a` presenta las interfaces y sus direcciones de forma resumida. Busca la interfaz que tenga `192.168.57.10/24`: esa es la interfaz de `intnet`.

`ip route` muestra las rutas. La ruta `default` indica por qué puerta de enlace sale el tráfico que no pertenece a una red local.

También puedes mostrar las interfaces y sus direcciones con más detalle:

```bash
ip a
ip link
```

**No memorices un nombre como `enp0s8`, `enp0s9` o `eth1` sin comprobarlo.** Los nombres dependen de cómo VirtualBox presente los adaptadores. Para seleccionar la interfaz DHCP, utiliza la que tenga la IP `192.168.57.10`.

### 5.2. Por qué hay que distinguir la interfaz pública y la interna

El servidor tiene varias conexiones, pero el servicio DHCP de esta práctica debe atender a los clientes de la red interna `intnet`.

No se debe hacer que el servidor DHCP responda indiscriminadamente por la tarjeta conectada al aula o a la red doméstica. Por eso se indica una interfaz concreta en `/etc/default/isc-dhcp-server`.

### 5.3. Primer checkpoint

Antes de continuar, comprueba:

- La máquina se llama `server`.
- Existe una interfaz con `192.168.57.10/24`.
- El servidor tiene también una conexión a la red pública.
- Las tres máquinas están configuradas para usar el mismo nombre de red interna: `intnet`.

---

## 6. Instalar ISC DHCP Server

Esta práctica parte de una máquina Debian en la que el servicio DHCP todavía no está instalado.

### 6.1. Actualizar los repositorios e instalar el paquete

Dentro de `server`:

```bash
sudo apt update
sudo apt install -y isc-dhcp-server
```

El paquete instala el servidor DHCP de ISC. El proceso se llama `dhcpd`.

### 6.2. Elegir la interfaz de escucha

Abre el archivo:

```bash
sudo nano /etc/default/isc-dhcp-server
```

Busca la variable `INTERFACESv4`. Debe contener el nombre de la interfaz interna, es decir, la que tiene `192.168.57.10/24`.

Ejemplo **ilustrativo** (sustituye `INTERFAZ_INTNET` por el nombre real que hayas comprobado con `ip -br a`):

```bash
INTERFACESv4="INTERFAZ_INTNET"
INTERFACESv6=""
```

Por ejemplo, si tu interfaz interna se llamara `enp0s9`, quedaría:

```bash
INTERFACESv4="enp0s9"
INTERFACESv6=""
```

No copies `enp0s9` sin comprobar que es el nombre correcto en tu máquina.

- `INTERFACESv4`: interfaz por la que `isc-dhcp-server` atenderá peticiones IPv4.
- `INTERFACESv6`: se deja vacía porque esta práctica trabaja con DHCP para IPv4.

Guarda el archivo y sal del editor.

### 6.3. Reiniciar antes de configurar la subred

El enunciado indica que se reinicie el servicio antes de declarar la subred. En ese momento es posible que el servicio falle porque todavía no existe una declaración `subnet` válida para la interfaz. Ese error inicial es esperado en esta fase.

```bash
sudo systemctl restart isc-dhcp-server.service
sudo systemctl status isc-dhcp-server.service --no-pager
```

No des por terminada la instalación solo porque el paquete esté instalado. El servicio tiene que quedar activo después de configurar correctamente `dhcpd.conf`.

### 6.4. Hacer una copia de seguridad

Antes de modificar el archivo principal, conserva el original:

```bash
sudo cp -a /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak
```

El fichero de configuración principal se encuentra en:

```text
/etc/dhcp/dhcpd.conf
```

---

## 7. Configurar `dhcpd.conf`

### 7.1. Parámetros solicitados

La práctica define los siguientes valores:

| Parámetro | Valor de la práctica | Explicación |
|---|---:|---|
| Red | `192.168.57.0/24` | Red interna del laboratorio |
| Máscara | `255.255.255.0` | Máscara correspondiente a `/24` |
| Rango dinámico | `192.168.57.20` - `192.168.57.50` | Direcciones para clientes normales |
| Dominio | `alvaro.test` | Dominio configurado en el repositorio de este usuario |
| DNS | `10.0.0.2`, `4.4.4.4` | Servidores DNS que se anuncian a los clientes |
| Concesión predeterminada | `86400` segundos | 1 día |
| Concesión máxima | `691200` segundos | 8 días |
| MAC de la impresora | `08:00:27:11:22:33` | Identificador de la impresora en ISC DHCP |
| IP reservada de la impresora | `192.168.57.111` | Dirección fija asignada por el servidor |
| Concesión predeterminada de la impresora | `7200` segundos | 2 horas |

El enunciado pide que el dominio sea `yourname.test`. En el repositorio la configuración concreta utiliza `alvaro.test`. Si el examen proporciona otro nombre, se sustituye por el nombre indicado en el examen.

### 7.2. Configuración final limpia

El `dhcpd.conf` incluido contiene la plantilla de ejemplo de Debian y añade después los parámetros de esta práctica. Para trabajar de forma clara, se puede sustituir el contenido de `/etc/dhcp/dhcpd.conf` por esta versión, que conserva los valores del repositorio y elimina las opciones de ejemplo genéricas:

```conf
# No realizar actualizaciones DNS dinámicas.
ddns-update-style none;

# Parámetros globales para los clientes normales.
default-lease-time 86400;
max-lease-time 691200;
option domain-name "alvaro.test";
option domain-name-servers 10.0.0.2, 4.4.4.4;

# Red interna del laboratorio.
subnet 192.168.57.0 netmask 255.255.255.0 {
    range 192.168.57.20 192.168.57.50;
}

# Reserva de dirección para la impresora según su MAC.
host impresora {
    hardware ethernet 08:00:27:11:22:33;
    fixed-address 192.168.57.111;
    default-lease-time 7200;
}
```

Para editarlo:

```bash
sudo nano /etc/dhcp/dhcpd.conf
```

Pega la configuración, guarda y cierra.

### 7.3. Explicación de las directivas

#### `ddns-update-style none;`

Desactiva las actualizaciones DNS dinámicas. La práctica no está configurando que DHCP actualice automáticamente registros DNS.

#### `default-lease-time 86400;`

Indica el tiempo de concesión predeterminado para los clientes normales, en segundos.

```text
86400 segundos = 24 horas = 1 día
```

#### `max-lease-time 691200;`

Establece el tiempo máximo de concesión que se puede conceder.

```text
691200 segundos = 8 días
```

No significa que todas las concesiones duren ocho días: el tiempo por defecto sigue siendo un día.

#### `option domain-name "alvaro.test";`

Indica el nombre de dominio que el servidor anuncia a los clientes.

#### `option domain-name-servers 10.0.0.2, 4.4.4.4;`

Anuncia dos servidores DNS a los clientes. Son las direcciones indicadas en el enunciado.

#### `subnet 192.168.57.0 netmask 255.255.255.0 { ... }`

Declara la red para la que el servidor va a entregar direcciones.

#### `range 192.168.57.20 192.168.57.50;`

Define el conjunto de direcciones que se pueden asignar dinámicamente a los clientes normales.

El servidor puede entregar una dirección libre dentro de ese intervalo. No se debe esperar que siempre entregue `.20`: la dirección concreta depende del estado de las concesiones.

#### `host impresora { ... }`

Declara parámetros específicos para la máquina identificada como impresora.

#### `hardware ethernet 08:00:27:11:22:33;`

Identifica la tarjeta de red de la impresora por su dirección MAC. Los pares hexadecimales van separados por dos puntos.

#### `fixed-address 192.168.57.111;`

Indica la dirección que el servidor debe reservar para la MAC declarada.

#### `default-lease-time 7200;`

Sobrescribe el tiempo predeterminado para la impresora:

```text
7200 segundos = 120 minutos = 2 horas
```

### 7.4. Por qué la impresora no utiliza el rango dinámico

El rango dinámico termina en `192.168.57.50`. La reserva de la impresora es `192.168.57.111`, fuera de ese rango. Así no se solapa con las direcciones que se entregan a los clientes normales.

### 7.5. Importante: puerta de enlace y apartado NAT

En el `dhcpd.conf` de este repositorio **no aparece `option routers`** dentro de la declaración de subred. Por tanto, no debes afirmar que este archivo está entregando la puerta de enlace mediante una opción DHCP.

En el apartado 6 del enunciado, la ruta predeterminada de los clientes se cambia manualmente para que utilicen `192.168.57.10` como gateway. Es una operación distinta de la asignación DHCP de la dirección IP.

El apartado de subred del PDF dice que se proporcionarán más datos, pero en la versión recibida no aparece una lista adicional después de esa frase. Por eso, esta guía no añade opciones que no estén en el archivo del repositorio o especificadas claramente en el resto del enunciado.

### 7.6. Directiva `authoritative` de la plantilla

En la plantilla original de ISC DHCP aparece la línea `#authoritative;` comentada. El propio comentario de esa plantilla explica que se puede activar cuando el servidor es el servidor DHCP oficial de la red. El enunciado no pide expresamente que se descomente y el bloque final del repositorio tampoco la activa; por eso esta guía mantiene ese comportamiento. Si el profesor indica que el servidor debe declararse autoritativo, se puede añadir `authoritative;` en el ámbito global del archivo.

### 7.7. Validar la sintaxis

Antes de reiniciar el servicio, comprueba el archivo:

```bash
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf
```

También se puede usar el comando resumido del enunciado:

```bash
sudo dhcpd -t
```

Si no aparecen errores de sintaxis, se puede continuar. Si muestra un error, revisa especialmente:

- Los puntos y coma `;` al final de cada directiva.
- Las llaves `{` y `}` de `subnet` y `host`.
- Que el rango pertenezca a la red declarada.
- Que la MAC tenga el formato `08:00:27:11:22:33`.
- Que las direcciones IP estén bien escritas.

---

## 8. Validar y arrancar el servicio DHCP

### 8.1. Comprobar y reiniciar

En `server`:

```bash
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf
sudo systemctl restart isc-dhcp-server.service
sudo systemctl status isc-dhcp-server.service --no-pager
```

Resultado que se busca en el estado del servicio:

```text
Active: active (running)
```

Si está `failed`, consulta el log antes de seguir.

### 8.2. Comprobar el puerto UDP

El servidor DHCP escucha peticiones de los clientes en UDP 67. El enunciado pide revisar los puertos UDP con:

```bash
sudo ss -lun
```

Para filtrar el puerto de servidor DHCP:

```bash
sudo ss -lunp | grep ':67'
```

El puerto 68 corresponde al lado cliente; el servicio servidor debe aparecer escuchando en UDP 67.

### 8.3. Consultar logs

El enunciado propone:

```bash
sudo cat /var/log/syslog | grep dhcpd
```

Para ver los últimos mensajes:

```bash
sudo grep -i dhcpd /var/log/syslog | tail -n 40
```

Para observar los mensajes mientras un cliente solicita una IP:

```bash
sudo tail -f /var/log/syslog | grep --line-buffered -i dhcpd
```

Si el sistema no tiene `/var/log/syslog` o no muestra los mensajes, consulta el journal del servicio:

```bash
sudo journalctl -u isc-dhcp-server -n 50 --no-pager
sudo journalctl -u isc-dhcp-server -f
```

### 8.4. Ejecutar `dhcpd` en primer plano para depuración

El comando del enunciado es:

```bash
sudo dhcpd -d
```

`-d` hace que `dhcpd` muestre mensajes de depuración en primer plano. Si el servicio ya está en ejecución, deténlo antes de lanzar una segunda instancia para evitar conflictos:

```bash
sudo systemctl stop isc-dhcp-server.service
sudo dhcpd -d -4 <INTERFAZ_INTNET>
```

Sustituye `<INTERFAZ_INTNET>` por la interfaz que tiene `192.168.57.10`. Para salir del modo de depuración, pulsa `Ctrl+C` y vuelve a arrancar el servicio:

```bash
sudo systemctl start isc-dhcp-server.service
```

### 8.5. Checkpoint & Test 2

Antes de pasar al cliente, tienen que cumplirse estas condiciones:

- `dhcpd -t` no muestra errores de sintaxis.
- `systemctl status isc-dhcp-server.service` muestra `active (running)`.
- `ss -lun` muestra el servicio escuchando en UDP 67.
- En `/etc/default/isc-dhcp-server`, `INTERFACESv4` contiene la interfaz de `intnet`.

---

## 9. Prueba 3: obtener una IP dinámica en el cliente

El cliente normal se llama `cliente`. Debe estar conectado a `intnet`, la misma red interna en la que escucha el servidor DHCP.

### 9.1. Arrancar y entrar en el cliente

Desde el host:

```bash
vagrant up cliente
vagrant ssh cliente
```

### 9.2. Identificar la interfaz de red

Dentro de `cliente`:

```bash
ip -br a
ip a
ip route
```

Identifica la interfaz que está conectada a `intnet`. Si aparece una interfaz sin dirección IPv4 o con una configuración antigua, solicita una concesión nueva mediante DHCP.

### 9.3. Liberar y renovar la concesión

El enunciado menciona `ifdown`, `ifup` y `dhclient`.

Si `ifdown` e `ifup` están disponibles y la interfaz está gestionada por `ifupdown`, se puede reiniciar así:

```bash
sudo ifdown <INTERFAZ_CLIENTE>
sudo ifup <INTERFAZ_CLIENTE>
```

La alternativa con `dhclient` es:

```bash
sudo dhclient -r <INTERFAZ_CLIENTE>
sudo dhclient -v <INTERFAZ_CLIENTE>
```

- `dhclient -r`: libera la concesión DHCP anterior.
- `dhclient -v`: solicita una concesión nueva y muestra información del proceso.

Sustituye `<INTERFAZ_CLIENTE>` por la interfaz real. No escribas literalmente los signos `<` y `>`.

### 9.4. Comprobar la IP recibida

```bash
ip a
ip -br a
```

La dirección IPv4 de la interfaz interna debe estar dentro de:

```text
192.168.57.20 - 192.168.57.50
```

No tiene por qué ser siempre la misma IP del rango. Depende de las concesiones disponibles.

### 9.5. Revisar el intercambio DORA en el servidor

Mientras renuevas la dirección en `cliente`, abre otra terminal en `server` y ejecuta:

```bash
sudo grep -i dhcpd /var/log/syslog | tail -n 40
```

Deberías encontrar mensajes equivalentes a:

```text
DHCPDISCOVER from <MAC_CLIENTE> via <INTERFAZ_INTNET>
DHCPOFFER on 192.168.57.X to <MAC_CLIENTE> via <INTERFAZ_INTNET>
DHCPREQUEST for 192.168.57.X from <MAC_CLIENTE> via <INTERFAZ_INTNET>
DHCPACK on 192.168.57.X to <MAC_CLIENTE> via <INTERFAZ_INTNET>
```

Estos cuatro mensajes demuestran que el cliente ha descubierto al servidor, ha recibido una oferta, ha solicitado la dirección y ha recibido la confirmación.

### 9.6. Consultar el archivo de concesiones

En `server`:

```bash
sudo cat /var/lib/dhcp/dhcpd.leases
```

También puedes localizar concesiones del rango dinámico:

```bash
sudo grep -n -A12 'lease 192.168.57.' /var/lib/dhcp/dhcpd.leases
```

La base de datos de concesiones guarda información como:

```text
lease 192.168.57.X {
  starts ...;
  ends ...;
  cltt ...;
  binding state active;
  next binding state free;
  hardware ethernet <MAC_CLIENTE>;
  client-hostname "cliente";
}
```

Los valores concretos de fecha, IP, MAC y nombre dependerán de la máquina real. Lo importante es localizar la IP concedida, la MAC del cliente y el estado de la concesión.

### 9.7. Checkpoint & Test 3

Se considera superado cuando:

- `cliente` obtiene una IP dentro del rango `192.168.57.20`-`192.168.57.50`.
- El servidor registra `DHCPDISCOVER`, `DHCPOFFER`, `DHCPREQUEST` y `DHCPACK`.
- La concesión aparece en `/var/lib/dhcp/dhcpd.leases`.

El enunciado pide guardar los comandos y salidas de diagnóstico en texto dentro de `doc/`.

---

## 10. Prueba 4: reservar una IP por MAC para la impresora

El objetivo es que la máquina `impresora` siempre reciba `192.168.57.111` y que su concesión predeterminada sea de dos horas.

### 10.1. Revisar la MAC en el Vagrantfile

La entrada de la impresora contiene:

```ruby
impresora.vm.network "private_network",
                    type: "dhcp",
                    mac: "080027112233",
                    virtualbox__intnet: "intnet"
```

Vagrant utiliza aquí la MAC sin separadores:

```text
080027112233
```

En ISC DHCP se escribe separando cada pareja hexadecimal con dos puntos:

```text
08:00:27:11:22:33
```

Ambas representaciones corresponden a la misma MAC.

### 10.2. Revisar la reserva en `dhcpd.conf`

El bloque debe ser:

```conf
host impresora {
    hardware ethernet 08:00:27:11:22:33;
    fixed-address 192.168.57.111;
    default-lease-time 7200;
}
```

Explicación:

- `host impresora`: crea una declaración para el dispositivo.
- `hardware ethernet`: identifica la tarjeta por su MAC.
- `fixed-address`: IP reservada para esa MAC.
- `default-lease-time 7200`: tiempo de concesión predeterminado de dos horas para la impresora.

La reserva debe estar fuera del rango dinámico `.20`-`.50`, como sucede con `.111`.

### 10.3. Validar y reiniciar DHCP

En `server`:

```bash
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf
sudo systemctl restart isc-dhcp-server.service
sudo systemctl status isc-dhcp-server.service --no-pager
sudo ss -lun
```

Si el archivo de configuración está bien, el servicio debe continuar activo.

### 10.4. Arrancar y entrar en la impresora

Desde el host:

```bash
vagrant up impresora
vagrant ssh impresora
```

Comprueba la MAC y las interfaces:

```bash
ip link
ip -br a
```

La MAC de la interfaz interna debe coincidir con `08:00:27:11:22:33`.

### 10.5. Liberar y renovar la IP de la impresora

Dentro de `impresora`, identifica la interfaz de `intnet` y ejecuta:

```bash
sudo dhclient -r <INTERFAZ_IMPRESORA>
sudo dhclient -v <INTERFAZ_IMPRESORA>
```

Comprueba el resultado:

```bash
ip a
ip -br a
```

La IP de la interfaz interna debe ser:

```text
192.168.57.111/24
```

Si estás usando Windows como cliente en una variante de la práctica, el enunciado menciona `ipconfig /release`, `ipconfig /renew` e `ipconfig /all`. En las máquinas Debian de este Vagrantfile se usan `dhclient` e `ip a`.

### 10.6. Comprobar en el servidor

En `server`:

```bash
sudo grep -n -A12 -B2 '192.168.57.111' /var/lib/dhcp/dhcpd.leases
sudo grep -i dhcpd /var/log/syslog | tail -n 40
```

La concesión debe estar asociada a la MAC `08:00:27:11:22:33` y a la IP `192.168.57.111`.

### 10.7. Checkpoint & Test 4

Se considera superado cuando:

- La impresora solicita la dirección por DHCP.
- Su MAC coincide con `08:00:27:11:22:33`.
- Recibe exactamente `192.168.57.111`.
- La concesión específica de la impresora es de 7200 segundos (2 horas).
- El cliente normal continúa recibiendo direcciones dentro del rango dinámico `.20`-`.50`.

---

## 11. Prueba 5: enrutamiento y NAT

Este último apartado convierte al servidor Linux en un router entre `intnet` y la red pública. Además, aplica NAT para que los equipos de la red interna puedan comunicarse hacia fuera utilizando la dirección del servidor.

### 11.1. Diferencia entre enrutamiento y NAT

- **IP forwarding:** permite que Linux reenvíe paquetes entre interfaces. Sin él, el servidor no actúa como router IPv4.
- **Ruta predeterminada del cliente:** indica a dónde envía el cliente el tráfico que no pertenece a su red local. En esta práctica se configura para que apunte al servidor `192.168.57.10`.
- **NAT/MASQUERADE:** cambia la dirección IP de origen de los paquetes que salen hacia la red pública, para que las respuestas puedan volver al servidor y este las reenvíe al cliente interno.

### 11.2. Identificar la interfaz pública y la puerta de enlace

En `server`:

```bash
ip -br a
ip route
```

Identifica:

- La interfaz interna: la que tiene `192.168.57.10/24`.
- La interfaz pública: la que está conectada a la red física/externa.
- La puerta de enlace de la red pública: se consulta en la tabla de rutas (`ip route`).

La versión del enunciado muestra `eth1` como ejemplo de interfaz pública y `192.0.2.1` como ejemplo de puerta de enlace. **No copies esos valores sin comprobarlos.** `192.0.2.1` es un valor de ejemplo que se debe sustituir por el gateway real de tu red pública.

### 11.3. Activar IP forwarding en el servidor

El enunciado propone:

```bash
sudo sh -c 'echo "1" > /proc/sys/net/ipv4/ip_forward'
sudo sed -i 's/#net.ipv4.ip_forward=1/net.ipv4.ip_forward=1/' /etc/sysctl.conf
```

- La escritura en `/proc/sys/net/ipv4/ip_forward` activa el reenvío inmediatamente.
- La modificación de `/etc/sysctl.conf` deja la opción configurada para los siguientes arranques, siempre que la línea comentada exista en el archivo.

Comprueba el valor:

```bash
sysctl net.ipv4.ip_forward
```

Debe mostrar:

```text
net.ipv4.ip_forward = 1
```

Si has modificado `/etc/sysctl.conf`, puedes aplicar sus valores con:

```bash
sudo sysctl -p
```

### 11.4. Configurar NAT en el servidor

El comando que aparece en el enunciado es:

```bash
iptables -t nat -A POSTROUTING -s 192.168.57.0/24 -o eth1 -j MASQUERADE
```

Sustituye `eth1` por la interfaz pública real identificada en el apartado 11.2. Ejemplo usando un marcador:

```bash
sudo iptables -t nat -A POSTROUTING \
  -s 192.168.57.0/24 \
  -o <INTERFAZ_PUBLICA> \
  -j MASQUERADE
```

Qué significa cada parte:

- `-t nat`: utiliza la tabla NAT de iptables.
- `-A POSTROUTING`: añade la regla a la cadena que se aplica cuando el paquete va a salir.
- `-s 192.168.57.0/24`: afecta al tráfico que procede de la red interna.
- `-o <INTERFAZ_PUBLICA>`: selecciona la interfaz por la que sale hacia la red pública.
- `-j MASQUERADE`: sustituye la IP de origen por la dirección de la interfaz de salida.

Comprueba la regla:

```bash
sudo iptables -t nat -L POSTROUTING -n -v
```

**Importante:** la interfaz que se pone detrás de `-o` tiene que ser la interfaz de salida pública, no la interfaz interna que tiene `192.168.57.10`.

### 11.5. Cambiar la ruta predeterminada del servidor

El enunciado parte de una ruta predeterminada vía `10.0.2.2` y pide sustituirla por la puerta de enlace de la red pública:

```bash
ip route
```

Si tu tabla contiene esa ruta, el procedimiento del enunciado es:

```bash
sudo ip route del default via 10.0.2.2
sudo ip route add default via <GATEWAY_PUBLICO>
```

Sustituye `<GATEWAY_PUBLICO>` por la puerta de enlace real de la red pública. No copies el `192.0.2.1` que aparece en el PDF: es un ejemplo que el propio enunciado pide reemplazar.

Comprueba el resultado:

```bash
ip route
```

Debe existir una ruta predeterminada a través del gateway público. No ejecutes una eliminación de ruta si no aparece esa ruta en tu tabla.

### 11.6. Configurar los clientes para usar el servidor como gateway

El enunciado indica que los clientes deben utilizar `192.168.57.10` como puerta de enlace.

En cada cliente (`cliente` e `impresora` si se quiere probar también desde ella), consulta primero sus rutas:

```bash
ip route
```

El ejemplo del PDF elimina la ruta predeterminada inicial vía `10.0.2.2` y añade la ruta a través del servidor:

```bash
sudo ip route del default via 10.0.2.2
sudo ip route add default via 192.168.57.10
```

El primer comando solo se ejecuta si esa ruta aparece realmente en `ip route`. Después comprueba:

```bash
ip route
```

La ruta predeterminada del cliente debe mostrar `192.168.57.10` como gateway.

Estas órdenes modifican la tabla de rutas activa. El enunciado pide incluirlas en el script de configuración de los clientes si se automatiza el montaje.

### 11.7. Comprobar el acceso a la red pública

Desde `cliente`:

```bash
ping -c 4 1.1.1.1
```

Esta prueba comprueba conectividad IP hacia fuera. Después prueba también la resolución de nombres:

```bash
ping -c 4 example.com
```

Interpretación:

- Si responde la IP pública, pero falla el nombre, la conectividad IP funciona y hay que revisar la resolución DNS que recibe el cliente.
- Si no responde ni la IP, revisa IP forwarding, regla NAT, interfaz pública, gateway público y ruta predeterminada del cliente.

El enunciado admite comprobar la conectividad haciendo ping a una IP pública o a un nombre de dominio.

### 11.8. Qué comandos deben ir en scripts

El PDF indica que los comandos de IP forwarding y NAT deben incluirse en el script de configuración del servidor, y que los comandos de ruta predeterminada deben incluirse en el script de configuración del cliente.

El repositorio que has adjuntado no contiene scripts de provisionamiento: el `Vagrantfile` solo define máquinas y redes. Por tanto, los comandos anteriores se pueden ejecutar manualmente, pero **no se ejecutarán automáticamente al hacer `vagrant up`** mientras no se añadan provisioners o scripts.

Si se crea un script, hay que adaptar en él la interfaz pública y el gateway a la red en la que se ejecuta. No se debe dejar el ejemplo `eth1` ni `192.0.2.1` como valores fijos sin comprobarlos.

---

## 12. Sincronizar el repositorio con GitHub

El enunciado propone crear primero un repositorio vacío en GitHub, sin README, licencia ni `.gitignore`, y después enlazarlo con el proyecto local.

Desde la carpeta del repositorio, en el **host**:

```bash
git remote add origin <URL_DEL_REPOSITORIO>
git branch -M main
git push -u origin main
```

Sustituye `<URL_DEL_REPOSITORIO>` por la URL real del repositorio de GitHub.

Para comprobar el remoto configurado:

```bash
git remote -v
```

Después de realizar cambios:

```bash
git add .
git commit -m "Describe el cambio"
git pull --rebase origin main
git push
```

Los comandos Git deben ejecutarse desde el directorio de trabajo del host, donde está el repositorio. La ruta `/etc/dhcp/dhcpd.conf` existe dentro de la máquina `server`; para guardar la configuración en Git se debe versionar el archivo `dhcpd.conf` del repositorio o copiar a este los cambios realizados en la máquina virtual.

---

## 13. Diagnóstico de problemas

### 13.1. `isc-dhcp-server` no arranca

Comprueba en este orden:

```bash
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf
sudo systemctl status isc-dhcp-server.service --no-pager
sudo journalctl -u isc-dhcp-server -n 60 --no-pager
```

Causas frecuentes:

- Error de sintaxis en `dhcpd.conf`.
- Falta la declaración de la subred conectada a la interfaz de escucha.
- La interfaz escrita en `INTERFACESv4` no existe o no es la interfaz interna.
- Hay llaves o puntos y coma mal colocados.

### 13.2. Error por no tener una subred configurada

Al instalar el paquete y reiniciarlo antes de escribir la declaración `subnet`, el servicio puede fallar. El enunciado avisa expresamente de que sucederá al principio.

Una vez configurado el bloque:

```conf
subnet 192.168.57.0 netmask 255.255.255.0 {
    range 192.168.57.20 192.168.57.50;
}
```

valida la sintaxis y reinicia el servicio.

### 13.3. El servidor DHCP no escucha

Comprueba la IP de las interfaces y la configuración de escucha:

```bash
ip -br a
cat /etc/default/isc-dhcp-server
sudo ss -lunp | grep ':67'
```

Asegúrate de que `INTERFACESv4` contiene la interfaz con `192.168.57.10`, no la interfaz pública.

### 13.4. El cliente no recibe una IP

Comprueba:

1. Que `server` esté encendido.
2. Que `isc-dhcp-server` esté `active (running)`.
3. Que el servidor escucha en la interfaz de `intnet`.
4. Que el cliente usa `virtualbox__intnet: "intnet"`.
5. Que el rango `192.168.57.20`-`192.168.57.50` no se ha agotado.
6. Que los mensajes DORA llegan al log del servidor.

Renueva desde el cliente:

```bash
sudo dhclient -r <INTERFAZ_CLIENTE>
sudo dhclient -v <INTERFAZ_CLIENTE>
```

### 13.5. La impresora recibe una IP del rango dinámico

Comprueba que la MAC del Vagrantfile y la del bloque `host` coinciden.

En Vagrantfile:

```ruby
mac: "080027112233"
```

En `dhcpd.conf`:

```conf
hardware ethernet 08:00:27:11:22:33;
```

Comprueba la MAC real dentro de la impresora:

```bash
ip link
```

Si has corregido la MAC o la reserva, vuelve a validar y reiniciar el servidor, y libera/renueva la IP de la impresora.

### 13.6. La impresora no recibe `.111`

Comprueba:

```bash
sudo grep -n -A12 -B2 '192.168.57.111' /var/lib/dhcp/dhcpd.leases
sudo grep -i dhcpd /var/log/syslog | tail -n 40
```

Revisa también que `fixed-address` está dentro de `host impresora` y que la IP no se ha escrito dentro del rango dinámico por error.

### 13.7. Los clientes no tienen Internet

Primero comprueba la conectividad interna:

```bash
ping -c 4 192.168.57.10
```

Después revisa en el servidor:

```bash
sysctl net.ipv4.ip_forward
sudo iptables -t nat -L POSTROUTING -n -v
ip route
```

Y en el cliente:

```bash
ip route
```

Debe cumplirse:

- `net.ipv4.ip_forward = 1` en `server`.
- Existe una regla MASQUERADE para el origen `192.168.57.0/24` por la interfaz pública correcta.
- El servidor tiene ruta predeterminada hacia el gateway público.
- El cliente utiliza `192.168.57.10` como gateway.

### 13.8. `ifdown`, `ifup` o `dhclient` no existen

En algunas instalaciones `ifdown` e `ifup` no están instalados o la interfaz no está gestionada por `ifupdown`. Si falta `dhclient`, instala el cliente DHCP de ISC:

```bash
sudo apt update
sudo apt install -y isc-dhcp-client
```

Después renueva la concesión con:

```bash
sudo dhclient -r <INTERFAZ>
sudo dhclient -v <INTERFAZ>
```

### 13.9. Comandos de diagnóstico esenciales

```bash
# Interfaces y direcciones
ip -br a
ip a
ip link

# Rutas
ip route

# Estado del servicio
sudo systemctl status isc-dhcp-server.service --no-pager

# Sintaxis del archivo
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf

# Puerto UDP
sudo ss -lun

# Logs
sudo grep -i dhcpd /var/log/syslog | tail -n 40
sudo journalctl -u isc-dhcp-server -n 50 --no-pager

# Concesiones
sudo cat /var/lib/dhcp/dhcpd.leases

# Reglas NAT e IP forwarding
sysctl net.ipv4.ip_forward
sudo iptables -t nat -L POSTROUTING -n -v
```

---

## 14. Resumen de direcciones, tiempos y comandos

### 14.1. Direccionamiento

| Dato | Valor |
|---|---|
| Red interna | `192.168.57.0/24` |
| Máscara | `255.255.255.0` |
| IP fija del servidor | `192.168.57.10` |
| Rango dinámico | `192.168.57.20` - `192.168.57.50` |
| IP fija de impresora | `192.168.57.111` |
| MAC impresora (Vagrant) | `080027112233` |
| MAC impresora (`dhcpd.conf`) | `08:00:27:11:22:33` |
| Dominio configurado | `alvaro.test` |
| DNS entregados | `10.0.0.2`, `4.4.4.4` |
| Gateway que usarán clientes en NAT | `192.168.57.10` |

### 14.2. Tiempos de concesión

| Equipo/situación | Directiva | Segundos | Tiempo |
|---|---|---:|---|
| Cliente normal, tiempo por defecto | `default-lease-time` global | `86400` | 1 día |
| Cliente normal, límite máximo | `max-lease-time` global | `691200` | 8 días |
| Impresora, tiempo por defecto | `default-lease-time` dentro de `host impresora` | `7200` | 2 horas |

### 14.3. Secuencia rápida de comandos

**En el host:**

```bash
vagrant validate
vagrant up server
vagrant ssh server
```

**En `server`:**

```bash
ip -br a
ip route
sudo apt update
sudo apt install -y isc-dhcp-server
sudo nano /etc/default/isc-dhcp-server
sudo cp -a /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak
sudo nano /etc/dhcp/dhcpd.conf
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf
sudo systemctl restart isc-dhcp-server.service
sudo systemctl status isc-dhcp-server.service --no-pager
sudo ss -lun
```

**En el host, después de que DHCP esté funcionando:**

```bash
vagrant up cliente
vagrant up impresora
```

**En `cliente`:**

```bash
ip -br a
ip route
sudo dhclient -r <INTERFAZ_CLIENTE>
sudo dhclient -v <INTERFAZ_CLIENTE>
ip a
```

**En `server`, para revisar las pruebas:**

```bash
sudo grep -i dhcpd /var/log/syslog | tail -n 40
sudo cat /var/lib/dhcp/dhcpd.leases
```

**En `impresora`:**

```bash
ip link
sudo dhclient -r <INTERFAZ_IMPRESORA>
sudo dhclient -v <INTERFAZ_IMPRESORA>
ip a
```

**En el cliente, tras configurar NAT y la ruta:**

```bash
ip route
ping -c 4 1.1.1.1
ping -c 4 example.com
```

---

## 15. Preguntas rápidas para repasar

### ¿Qué diferencia hay entre `default-lease-time` y `max-lease-time`?

`default-lease-time` es la duración predeterminada de una concesión si el cliente no solicita otra duración. `max-lease-time` limita el tiempo máximo que se puede conceder. En esta práctica son 86400 segundos (1 día) y 691200 segundos (8 días), respectivamente.

### ¿Por qué el servidor tiene dos interfaces de red?

Porque una está conectada a la red pública y la otra a la red interna `intnet`. Los clientes están en la red interna y el servidor puede actuar como router hacia la red pública.

### ¿Por qué el DHCP Server debe escuchar por la interfaz interna?

Porque los clientes de esta práctica están conectados a `intnet`. El servidor debe atender sus peticiones por esa interfaz y no ofrecer direcciones de la red del aula o de casa.

### ¿Qué significa `range`?

Es el intervalo de direcciones IP que el servidor puede asignar dinámicamente a los clientes normales. Aquí va de `192.168.57.20` a `192.168.57.50`.

### ¿Cómo se reconoce a la impresora?

Por su dirección MAC, declarada con `hardware ethernet`. El nombre `impresora` del bloque `host` sirve para identificar la declaración, pero la asociación se hace con la MAC.

### ¿Por qué la impresora recibe siempre la misma IP?

Porque su MAC está asociada con `fixed-address 192.168.57.111` en el bloque `host impresora`.

### ¿Por qué la MAC aparece escrita de dos formas?

Vagrant la escribe como 12 dígitos hexadecimales seguidos (`080027112233`), mientras que ISC DHCP utiliza parejas separadas por dos puntos (`08:00:27:11:22:33`). Es la misma MAC.

### ¿Qué es DORA?

Es la secuencia DHCPDISCOVER, DHCPOFFER, DHCPREQUEST y DHCPACK: descubrimiento, oferta, solicitud y confirmación de la dirección.

### ¿Para qué sirve `dhcpd -t`?

Para comprobar la sintaxis del archivo de configuración del servidor DHCP antes de reiniciar el servicio.

### ¿Dónde se indica la interfaz por la que escucha el servicio?

En `/etc/default/isc-dhcp-server`, mediante la variable `INTERFACESv4`.

### ¿Dónde se guardan las concesiones?

En `/var/lib/dhcp/dhcpd.leases`.

### ¿Qué diferencia hay entre DHCP e IP forwarding?

DHCP asigna la configuración de red a los clientes. IP forwarding permite que el servidor reenvíe paquetes entre interfaces y actúe como router.

### ¿Para qué se usa MASQUERADE?

Para realizar NAT de salida: los paquetes de la red `192.168.57.0/24` salen hacia la red pública usando la dirección de la interfaz pública del servidor.

### ¿Qué gateway debe utilizar el cliente para salir mediante el servidor?

`192.168.57.10`, que es la dirección interna del servidor.

### ¿Por qué `192.0.2.1` no debe copiarse literalmente?

Porque en el enunciado es una dirección de ejemplo que debe sustituirse por la puerta de enlace real de la red pública.

---

## Checklist final de la práctica

- [ ] `server` tiene dos conexiones: pública e interna.
- [ ] La interfaz interna de `server` tiene `192.168.57.10/24`.
- [ ] `isc-dhcp-server` está instalado.
- [ ] `INTERFACESv4` apunta a la interfaz interna correcta.
- [ ] Existe una copia de seguridad `/etc/dhcp/dhcpd.conf.bak`.
- [ ] `dhcpd.conf` contiene el dominio, DNS, tiempos, subred y rango dinámico solicitados.
- [ ] La sintaxis se valida con `dhcpd -t`.
- [ ] El servicio aparece como `active (running)`.
- [ ] El servidor escucha en UDP 67.
- [ ] `cliente` recibe una IP entre `192.168.57.20` y `192.168.57.50`.
- [ ] Los logs muestran el intercambio DORA.
- [ ] La concesión dinámica aparece en `/var/lib/dhcp/dhcpd.leases`.
- [ ] `impresora` tiene la MAC `08:00:27:11:22:33`.
- [ ] `impresora` recibe `192.168.57.111`.
- [ ] La concesión predeterminada de impresora es de 7200 segundos.
- [ ] En `server`, `net.ipv4.ip_forward` vale `1`.
- [ ] La regla NAT utiliza la interfaz pública real.
- [ ] El gateway público del servidor es el correcto.
- [ ] Los clientes utilizan `192.168.57.10` como gateway.
- [ ] El cliente puede acceder a la red pública.
- [ ] Los comandos y salidas de verificación están documentados en texto dentro de `doc/`.
- [ ] Los cambios están guardados en Git y sincronizados con GitHub.

