# 🌐 Secure Infrastructure & Services Deployment

Repositorio dedicado al despliegue, configuración y securización de los servicios de red más comunes y críticos en la infraestructura de una organización. El enfoque principal es entender la arquitectura cliente-servidor desde la perspectiva de un operador de **NOC** y protegerla con la mentalidad de un analista de **SOC**.

---

## 🛠️ Servicios a Implementar y Securizar

Cada servicio se documentará de forma independiente, detallando su instalación, configuración de red, análisis de logs y directivas de seguridad:

1.  **HTTP/HTTPS (Nginx / Apache):** Desactivación de firmas de servidor, forzado de TLS 1.3 y configuración de cabeceras de seguridad.
2.  **DNS (Bind9):** Configuración de zonas seguras, transferencia de zonas restringida y mitigación de ataques de amplificación.
3.  **FTP (vsftpd):** Configuración de usuarios enjaulados (*chroot*), desactivación de accesos anónimos y cifrado mediante FTPS.
4.  **SSH (OpenSSH):** Implementación de bastionado (*Bastion Host*) y control granular de accesos.
5.  **SMTP (Postfix):** Configuración básica de correo seguro y restricciones de retransmisión (*Relay*).
6.  **PROXY (Squid):** Filtrado de contenido web, control de acceso por horarios y restricción de navegación maliciosa.
