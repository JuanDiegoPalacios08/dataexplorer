# DataExplorer – Entorno de pruebas y monitoreo con Nginx, Prometheus y Grafana

Proyecto final de la asignatura **Sistemas Operativos**.  
El objetivo es construir un entorno de laboratorio para un servidor web basado en **Nginx**, desplegado en máquinas virtuales con **Vagrant + VirtualBox**, y monitorizado en tiempo real con **Prometheus + Grafana**.

El entorno permite:

- Levantar dos máquinas virtuales Ubuntu con un solo comando.
- Configurar automáticamente Nginx mediante **Ansible**.
- Desplegar **Prometheus, Grafana, node_exporter y nginx_exporter** usando **Docker Compose**.
- Ejecutar una prueba de carga en Python y observar las métricas en Grafana.

---

## 1. Arquitectura del proyecto

El archivo `Vagrantfile` define dos máquinas virtuales:

- **DE-Web-G1 (`web`)**
  - Rol: Servidor web Nginx.
  - Sistema: Ubuntu 22.04 (`ubuntu/jammy64`).
  - CPU: 2 vCPU.
  - Memoria: 1.5 GB RAM.
  - Red: Adaptador Host-Only con IP **`192.168.56.101`**.

- **DE-Monitoring-G1 (`monitoring`)**
  - Rol: Prometheus, Grafana y exporters.
  - Sistema: Ubuntu 22.04 (`ubuntu/jammy64`).
  - CPU: 2 vCPU.
  - Memoria: 4 GB RAM.
  - Red: Adaptador Host-Only con IP **`192.168.56.102`**.

Ambas VMs se crean y configuran automáticamente con **Vagrant** y se aprovisionan dentro con **Ansible (ansible_local)** mediante el playbook `ansible/playbook.yml`.

---

## 2. Requisitos en el host

Antes de usar el proyecto, debes tener instalado en tu máquina física:

- [VirtualBox](https://www.virtualbox.org/)  
- [Vagrant](https://developer.hashicorp.com/vagrant)  
- [Git](https://git-scm.com/)  
- [Python 3](https://www.python.org/) y `pip` (para la prueba de carga)

Opcional (pero recomendable):

- Navegador web actualizado (Chrome, Firefox, Edge, etc.).

---

## 3. Descarga del repositorio

1. Abre una terminal (Git Bash, PowerShell o similar).
2. Clona este repositorio:

   ```bash
   git clone https://github.com/JuanDiegoPalacios08/dataexplorer.git
