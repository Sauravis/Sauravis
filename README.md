<p align="center">
  <img src="assets/cabecera.png" alt="José Diego Ramos Manzanares: Help Desk, soporte de aplicaciones, sistemas y redes y desarrollo" width="100%">
</p>

<p align="center">
  <b>Técnico IT · Help Desk · Soporte de aplicaciones</b>
</p>

<p align="center">
  <a href="https://linkedin.com/in/josediegoramos"><img src="https://img.shields.io/badge/LinkedIn-josediegoramos-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:ramosmanz.it@gmail.com"><img src="https://img.shields.io/badge/Email-ramosmanz.it%40gmail.com-0f766e?logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

## 👋 Sobre mí

Técnico informático con formación en **Desarrollo de Aplicaciones Multiplataforma (DAM)**. Tengo experiencia en soporte y mantenimiento de equipos, resolución de incidencias y colaboración en el desarrollo de aplicaciones móviles.

Mi perfil combina el soporte y el desarrollo: conozco el trabajo diario de atender incidencias y también el de desarrollar aplicaciones. Me interesa seguir creciendo profesionalmente en **soporte IT**, **soporte de aplicaciones** y **desarrollo de software**.

<table>
  <tr>
    <td width="50%" valign="top">
      <b>🎧 Help Desk</b><br>
      Atención de incidencias, soporte a usuarios y mantenimiento de equipos.
    </td>
    <td width="50%" valign="top">
      <b>🧩 Soporte de aplicaciones</b><br>
      Apoyo en aplicaciones web y conocimiento de herramientas ITSM como GLPI.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>🖥️ Sistemas y redes</b><br>
      Windows, Linux, Windows Server, Active Directory, TCP/IP, DNS y DHCP.
    </td>
    <td width="50%" valign="top">
      <b>💻 Desarrollo</b><br>
      Aplicaciones móviles y web con React Native, React, PHP y MySQL.
    </td>
  </tr>
</table>

---

## 🚀 Proyectos destacados

### 🖥️ [KERASS](https://github.com/Sauravis/kerass): monitorización y diagnóstico de equipos IT

<a href="https://github.com/Sauravis/kerass">
  <img src="https://raw.githubusercontent.com/Sauravis/kerass/main/docs/images/panel-resumen.png" alt="Panel de KERASS con datos de demostración: resumen de equipos, incidencias abiertas, estado de los equipos y uso de recursos" width="100%">
</a>

Sistema que recopila información de equipos Windows, detecta problemas mediante reglas de diagnóstico y centraliza los informes e incidencias en una API con un panel web de consulta.

- **Funcionalidades:** agente de diagnóstico local, alta segura de equipos, envío de informes, detección y seguimiento de incidencias y panel web con inicio de sesión.
- **Arquitectura:** agente en PowerShell, API en C#/.NET, PostgreSQL y panel web. La integración con LEVIAIR se ha validado con un ticket ficticio y actualmente permanece desconectada.
- **Estado:** API y panel desplegados en el entorno de desarrollo; agente y flujos de envío probados en laboratorios aislados con datos ficticios. No está instalado para monitorizar equipos reales.

<p>
  <img src="https://img.shields.io/badge/PowerShell-5391FE?logo=powershell&logoColor=white" alt="PowerShell">
  <img src="https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white" alt="C#">
  <img src="https://img.shields.io/badge/.NET-512BD4?logo=dotnet&logoColor=white" alt=".NET">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker">
</p>

👉 **[Ver el repositorio de KERASS](https://github.com/Sauravis/kerass)**

### 🎫 [LEVIAIR](https://github.com/Sauravis/leviair): plataforma web de gestión de servicios TI (ITSM)

<a href="https://github.com/Sauravis/leviair">
  <img src="assets/leviair.png" alt="LEVIAIR con datos de demostración: inicio del supervisor en el navegador y bandejas de tickets en un móvil" width="100%">
</a>

Aplicación web para el soporte informático de una organización, con una vista para cada perfil: empleado, técnico, supervisor y administración. Une mis dos áreas: es una herramienta de soporte IT construida como proyecto de desarrollo.

- **Funcionalidades:** portal de autoservicio, tickets con SLA y prioridad por impacto y urgencia, bandejas de trabajo, asignación automática, notificaciones por correo, inventario de equipos y auditoría protegida.
- **Arquitectura:** SPA en React y TypeScript con una API REST en PHP (Slim 4) por capas, MySQL, un worker para tareas en segundo plano y todo el entorno en Docker Compose.
- **Estado:** proyecto de portfolio en la versión 0.6.0, con CI en GitHub Actions y pruebas unitarias, de integración y extremo a extremo. Se ejecuta en local con datos de demostración y no está desplegado en un servidor público.

<p>
  <img src="https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white" alt="GitHub Actions">
</p>

👉 **[Ver el repositorio de LEVIAIR](https://github.com/Sauravis/leviair)**

### 🏖️ [iJanda](https://github.com/Sauravis/ijanda): guía turística móvil de La Janda (Cádiz)

<a href="https://github.com/Sauravis/ijanda">
  <img src="assets/ijanda.jpg" alt="Cinco pantallas reales de iJanda en Android: categorías, ficha de un lugar, portada, mapa y agenda de eventos" width="100%">
</a>

App móvil que reúne en un solo sitio los lugares de interés de los siete municipios de la comarca: playas, senderos, monumentos, gastronomía, fiestas y alojamiento. Proyecto de portfolio de DAM, desarrollado de principio a fin.

- **Funcionalidades:** registro e inicio de sesión, exploración por categorías, buscador con filtros por categoría y municipio, mapa con OpenStreetMap, agenda de eventos con calendario y favoritos guardados en la cuenta.
- **Arquitectura:** app React Native (Expo) que consume una API REST en PHP (Slim 4) con autenticación por token y base de datos MySQL.
- **Estado:** funcional en local, con entorno Docker reproducible, APK de Android y pruebas en un dispositivo Android real. La API no está desplegada en un servidor público.

<p>
  <img src="https://img.shields.io/badge/React%20Native-61DAFB?logo=react&logoColor=black" alt="React Native">
  <img src="https://img.shields.io/badge/Expo-1B1F23?logo=expo&logoColor=white" alt="Expo">
  <img src="https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker">
</p>

👉 **[Ver el repositorio de iJanda](https://github.com/Sauravis/ijanda)**

---

## 🛠️ Tecnologías y conocimientos

- **Desarrollo:** JavaScript, React Native, PHP, Python, Java
- **Bases de datos:** SQL, MySQL
- **Sistemas:** Windows, Linux, Windows Server, Active Directory
- **Redes:** TCP/IP, DNS, DHCP, subnetting
- **Herramientas y virtualización:** Git, GitHub, Docker, VirtualBox, Proxmox, GLPI, Zabbix, Nagios

En mis proyectos también he trabajado con TypeScript, React, Expo, Slim 4, Docker Compose, Nginx y GitHub Actions.

---

## 💼 Experiencia

**Técnico Informático** — *Ayuntamiento de Barbate*  
Soporte y mantenimiento básico de equipos, resolución de incidencias y apoyo en aplicaciones web.

**Desarrollador de aplicaciones (prácticas FCT)** — *Boira Development*  
Colaboración en el desarrollo y mantenimiento de aplicaciones con React Native.

**Atención al cliente** — *Lidl y Mercadona*  
Atención al público, resolución de consultas y gestión de incidencias.

---

## 🎓 Formación

**Técnico Superior en Desarrollo de Aplicaciones Multiplataforma (DAM)**  
Cesur Plaza Elíptica

---

## 🌍 Idiomas

- **Español:** nativo
- **Inglés:** B2

---

## 📫 Contacto

- **LinkedIn:** [linkedin.com/in/josediegoramos](https://linkedin.com/in/josediegoramos)
- **Email:** [ramosmanz.it@gmail.com](mailto:ramosmanz.it@gmail.com)

<sub>Las capturas de iJanda incluyen fotografías de Wikimedia Commons con licencias libres. Sus autores y licencias figuran en el <a href="https://github.com/Sauravis/ijanda#imágenes-créditos-y-licencias">repositorio del proyecto</a>.</sub>
