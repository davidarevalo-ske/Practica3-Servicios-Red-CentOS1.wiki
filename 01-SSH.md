Markdown


# Servicio SSH (Acceso Remoto Seguro)

| Servicio | Puerto / Protocolo | Regla Firewalld | Aseguramiento SELinux / Sistema |
| :--- | :--- | :--- | :--- |
| **SSH (sshd)** | 22 / TCP | `--add-service=ssh` | Puerto etiquetado `ssh_port_t` |

---

## 01 Arquitectura y Requisitos
* **Sistema Operativo Servidor:** CentOS Stream
* **Modo de Red:** Adaptador Puente (*Bridge Adapter*) en VirtualBox
* **Dirección IP Servidor:** `192.168.100.145`
* **Dirección IP Cliente (Windows):** `192.168.100.144`
* **Topología:** Cliente Windows (MobaXterm) -> Red Local (Bridge) -> Servidor CentOS Stream (Puerto 22/TCP).

## 02 Despliegue y Configuración
Se instaló y habilitó el demonio `sshd` para garantizar su inicio automático con el sistema:

```bash
sudo dnf install -y openssh-server
sudo systemctl enable --now sshd
ARRASTRA_AQUI_ssh-1.png

03 Aseguramiento Seguridad SELinux/Firewall
Se permitió el tráfico del servicio SSH de forma permanente en firewalld y se recargaron las reglas:

Bash


sudo firewall-cmd --add-service=ssh --permanent
sudo firewall-cmd --reload
Puerto abierto: 22/tcp

Política SELinux: El demonio sshd_t opera bajo el contexto de puerto predeterminado ssh_port_t.

04 Pruebas de Aceptación y Troubleshooting
Evidencia de Conexión Remota
Conexión exitosa desde el equipo anfitrión Windows mediante MobaXterm hacia arevalo@192.168.100.145:

ARRASTRA_AQUI_ssh-2.png

Incidentes Comunes y Solución
Error Connection refused al conectar desde Windows:

Causa: El servicio sshd está detenido o no instalado.

Solución: Ejecutar sudo systemctl enable --now sshd y verificar con sudo systemctl status sshd.

Error Connection timed out (Tiempo de espera agotado):

Causa: La máquina virtual está en modo NAT en lugar de Adaptador Puente, o el firewall bloquea el puerto 22.

Solución: Cambiar la red de VirtualBox a Adaptador Puente y ejecutar sudo firewall-cmd --add-service=ssh --permanent && sudo firewall-cmd --reload.

Error Permission denied (publickey,password):

Causa: Contraseña incorrecta o intento de acceso con root cuando PermitRootLogin está restringido.

Solución: Iniciar sesión con un usuario estándar del sistema (arevalo) y escalar privilegios con sudo.


5. **Poner tus 2 fotos:**
   * Borra únicamente las palabras `ARRASTRA_AQUI_ssh-1.png` y arrastra tu archivo **`ssh-1.png`** exactamente en ese espacio vacío.
   * Borra únicamente las palabras `ARRASTRA_AQUI_ssh-2.png` y arrastra tu archivo **`ssh-2.png`** exactamente en ese espacio vacío.
6. Baja y haz clic en el botón verde **Save Page**.

**Verificación:** Revisa que la tabla de arriba, los cuadros negros de comandos y las dos fotos se vean limpios y ordenados. 

Avísame cuando tengas lista la página `01-SSH` y te paso el bloque limpio para la página **`02-NTP`**.