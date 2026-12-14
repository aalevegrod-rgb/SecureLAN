# SECURELAN
## Diseño e implantación de una red empresarial segura

**Anteproyecto – Proyecto Intermodular de Administración de Sistemas Informáticos en Red**

| Información | Datos |
| :--- | :--- |
| **Ciclo Formativo** | Técnico Superior en Administración de Sistemas Informáticos en Red |
| **Centro educativo** | IES Triana |
| **Autor** | Alejandro Vega Rodríguez |
| **Curso académico** | 2026/2027 |

---

## Índice

1. [Introducción](#1-introducción)
2. [Título](#2-título)
3. [Descripción](#3-descripción)
4. [Justificación](#4-justificación)
5. [Objetivos](#5-objetivos)
6. [Lenguajes de programación y tecnologías](#6-lenguajes-de-programación-y-tecnologías)
7. [Prototipo de interfaz de usuario](#7-prototipo-de-interfaz-de-usuario)
8. [Gestor de base de datos](#8-gestor-de-base-de-datos)
9. [Entornos de aplicación del proyecto](#9-entornos-de-aplicación-del-proyecto)
10. [Fases de desarrollo](#10-fases-de-desarrollo)
11. [Módulos del ciclo formativo relacionados](#11-módulos-del-ciclo-formativo-relacionados)
12. [Anexos y Bibliografía](#12-anexos-y-bibliografía)

---

## 1. Introducción

En este proyecto está documentado cómo voy a diseñar e implantar una red segura para una pequeña empresa (unos 50 trabajadores). Existirá DHCP para asignar direcciones IP automáticas a los dispositivos, crearé VLANs para separar los distintos departamentos y zonas, utilizaré DNS para acceder a los equipos mediante nombres en lugar de IPs, configuraré un firewall con monitorización en tiempo real para supervisar el tráfico en todo momento y, por último, implantaré un sistema de control de acceso para auditar a qué recursos accede cada trabajador, cuándo y desde qué equipo, almacenando toda la actividad en *logs*.

* **Red y seguridad (VLAN, DHCP, DNS y Firewall):** OPNsense.
* **Control de acceso y dominio:** Samba sobre Ubuntu Server.
* **Logs y monitorización:** Grafana junto a Loki y Prometheus.

---

## 2. Título

**SecureLAN: diseño e implantación de una red empresarial segura**

---

## 3. Descripción

En este proyecto vamos a diseñar y montar desde cero la red informática de una pequeña empresa de unos 50 empleados, centrándonos en la seguridad y el control. Para evitar que todos los equipos se vean entre sí sin restricciones, segmentaremos la red en **tres VLANs** (**Administración, Comercial y Servidores**), asegurando que cada departamento acceda únicamente a los recursos que le corresponden.

Sobre esta base levantaremos los servicios clave para que la oficina funcione en el día a día: **DHCP** para asignar direcciones IP automáticamente en cada subred, **DNS** para gestionar los nombres internos, un **firewall** que controle tanto la salida al exterior como el tráfico entre departamentos, y un **sistema de control de acceso** centralizado basado en roles y usuarios.

Además, integraremos un sistema de monitorización en tiempo real: todos los registros del cortafuegos y los accesos a las carpetas compartidas se envían a un servidor central, lo que nos permite supervisar el estado de la red y detectar cualquier anomalía de un vistazo mediante paneles visuales en **Grafana**.

---

## 4. Justificación

Muchas pequeñas empresas montan su red en plano, es decir, todos los dispositivos conectados a la misma subred sin segmentación ni filtrado. Esto provoca que cualquier equipo pueda ver al resto de ordenadores o alcanzar directamente los servidores, facilitando el acceso a información confidencial o la rápida propagación de *malware* por toda la red. Además, sin auditoría centralizada resulta imposible identificar el origen de un incidente.

Con **SecureLAN** esto no sucedería ya que:

* Separamos la red por VLANs para que cada departamento acceda únicamente a lo estrictamente necesario.
* Controlamos todo el tráfico mediante un firewall configurado con reglas basadas en el principio de mínimo privilegio.
* Registramos y visualizamos toda la actividad en un único panel para detectar anomalías al instante.

Al analizar lo que suelen utilizar las empresas actualmente para proteger y segmentar la red se encuentran varios inconvenientes:

* **Soluciones de fabricantes:** Son equipos y plataformas muy completas que combinan switches, firewall y gestión en la nube. Su desventaja es que obligan a comprar hardware de la marca, pagar licencias o suscripciones y quedarse atado al fabricante, lo que resulta caro para una empresa pequeña.
* **Firewall de software libre:** Son programas gratuitos que convierten un ordenador normal en un firewall profesional. Su desventaja es que, por sí solos, no resuelven el diseño completo de la red ni muestran de forma visual lo que está pasando.
* **Entorno Microsoft:** Es una solución muy extendida en empresas para controlar usuarios y permisos. Su desventaja es que requiere licencias de Windows Server.

Mi idea no es inventar algo nuevo, sino juntar herramientas gratuitas y de código abierto para que una empresa pequeña tenga una red segura sin pagar licencias. Elijo **OPNsense** porque en un mismo router puedo utilizar DHCP, DNS, VLANs y Firewall desde una interfaz web clara. También elijo **Samba** porque permite tener usuarios y control de acceso parecido al de Windows pero gratis. Por último elijo **Grafana** porque sus paneles son muy intuitivos y visuales.

Lo que diferencia a **SecureLAN** es que lo conecta todo para que los *logs* del firewall y el control de acceso acaben en el mismo panel y así se pueda ver toda la red en una única pantalla.

---

## 5. Objetivos

El objetivo principal se basa en diseñar, montar y probar una red segura para una pequeña empresa, con la red separada por departamentos, un firewall con monitorización y un control de acceso con registros. Otros puntos a tener en cuenta son:

* Diseñar el esquema de direccionamiento IPv4 y la segmentación de VLANs.
* Configurar las interfaces VLAN, servidores DHCP (con reservas fijas para servidores) y resolución DNS interna en OPNsense.
* Aplicar políticas de filtrado en el firewall de OPNsense siguiendo el principio de mínimo privilegio.
* Desplegar un Controlador de Dominio con Samba en Ubuntu Server con usuarios, grupos departamentales y carpetas compartidas con permisos diferenciados.
* Configurar la auditoría de accesos para registrar qué usuario accede, a qué recurso, a qué hora y desde qué equipo.
* Desplegar mediante Docker Compose la pila de monitorización (Grafana, Loki, Alloy y Prometheus) en un servidor dedicado.
* Crear paneles en tiempo real en Grafana y configurar alertas tempranas (intentos fallidos de inicio de sesión, escaneo de puertos y accesos no permitidos entre VLANs).

---

## 6. Lenguajes de programación y tecnologías

En general, este proyecto no se basa en programación pura, aunque sí utilizaré scripts y ficheros de configuración para automatizar tareas y consultas.

### 6.1. Lenguajes de scripting y consulta

* **Bash (Linux):** Para automatizar tareas en los servidores Linux, como hacer copias de seguridad de configuraciones o comprobar que los servicios funcionan. Viene en todos los Linux y ya lo he usado en el grado.
* **YAML (Docker Compose):** No es programar como tal, es un fichero de texto donde escribo qué contenedores quiero arrancar y cómo se conectan entre sí.
* **LogQL y PromQL:** Son los lenguajes que utilizamos dentro de Grafana para consultar los datos de Loki y Prometheus. Mientras que con **LogQL** filtramos los registros de eventos (como los bloqueos del cortafuegos o los accesos a las carpetas de Samba), **PromQL** nos permite extraer métricas para dibujar las gráficas de rendimiento y consumo de recursos en los paneles.

### 6.2. Tecnologías y herramientas

* **VirtualBox:** Para la creación de máquinas virtuales; lo elijo por su fluidez, lo bien que funciona y porque lo he utilizado en clase. Soporta cualquier SO pudiendo configurar hardware específico.
* **Cisco Packet Tracer:** Permite crear un esquema provisional de la red para probar que el direccionamiento y el enrutamiento funcionan bien antes de pasar a virtualización.
* **OPNsense:** Junta todos los servicios de red en una sola máquina virtual con una interfaz web limpia y envío de *logs* por Syslog.
* **Samba (Ubuntu Server):** Implementa un controlador de dominio compatible con Active Directory (usuarios, grupos y carpetas) a coste cero en licencias.
* **Prometheus + Node Exporter:** Herramientas desplegadas sobre Docker para vigilar el consumo de CPU, RAM y disco del servidor de monitorización en tiempo real.
* **Grafana Alloy + Loki:** Recogen y almacenan los registros Syslog de OPNsense y los eventos de auditoría de Samba etiquetándolos con mínimo consumo de RAM.
* **Grafana OSS:** Ofrece paneles visuales en tiempo real y motor de alertas conectando Prometheus y Loki en una única interfaz web.
* **Docker + Docker Compose:** Permite encender, reiniciar o replicar toda la pila de monitorización (Prometheus, Node Exporter, Grafana Alloy, Loki y Grafana) mediante un único fichero YAML.
* **Wireshark, Nmap y Ping:** Herramientas estándar para verificar el aislamiento entre VLANs, comprobar puertos abiertos y analizar paquetes en tiempo real.

---

## 7. Prototipo de interfaz de usuario

El proyecto cuenta con dos interfaces principales: el panel de administración de **OPNsense** y el cuadro de mando centralizado de **Grafana**. El prototipo contempla las siguientes cuatro vistas:

### 7.1. Seguridad de la Red (Resumen general)
Panel general donde se puede consultar el estado global de la infraestructura, el tráfico WAN entrante/saliente, los bloqueos por interfaz, la salud del cortafuegos (CPU/RAM) y las alertas activas.

### 7.2. Firewall en Tiempo Real
Interfaz para consultar el consumo de ancho de banda por VLAN, el estado del enlace WAN y la tabla en vivo con las últimas conexiones denegadas.

### 7.3. Control de accesos
Panel para auditar la actividad de los usuarios en Samba, los accesos permitidos y denegados a carpetas compartidas y los intentos fallidos de inicio de sesión por hora.

### 7.4. Alerta de seguridad
Interfaz para visualizar las alertas activas, su gravedad (crítica, alta o media) y las reglas de detección temprana (fuerza bruta, escaneo de puertos y accesos no autorizados entre VLANs).

---

## 8. Gestor de base de datos

Este proyecto no necesita una base de datos relacional tradicional tipo MySQL, porque la información generada consiste en registros de eventos en tiempo real y series temporales. Por ello se emplean:

* **Loki:** para almacenar los *logs* de texto de OPNsense y Samba indexados por etiquetas.
* **Prometheus:** para guardar las métricas numéricas y series temporales a lo largo del tiempo.
* **Samba:** que guarda en su propio directorio LDAP/TDB los usuarios, grupos y equipos del dominio.
* **Grafana:** que utiliza una base de datos interna SQLite para guardar sus paneles y usuarios.

### 8.1. Modelo entidad-relación

```text
DEPARTAMENTO (id_departamento, nombre, id_vlan)
VLAN (id_vlan, numero, nombre, red, mascara, puerta_enlace)
USUARIO (id_usuario, nombre_usuario, nombre_completo, id_departamento)
DISPOSITIVO (id_dispositivo, nombre, MAC, IP, tipo, id_vlan)
EVENTO_ACCESO (id_evento, fecha_hora, id_usuario, id_dispositivo, recurso, resultado)
EVENTO_FIREWALL (id_evento, fecha_hora, IP_origen, IP_destino, puerto, protocolo, accion, id_vlan)
ALERTA (id_alerta, fecha_hora, tipo, gravedad, descripcion)
