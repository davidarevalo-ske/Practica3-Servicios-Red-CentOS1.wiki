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
* **Topología:** Cliente Windows (MobaXterm) $\rightarrow$ Red Local (Bridge) $\rightarrow$ Servidor CentOS Stream (Puerto 22/TCP).

## 02 Despliegue y Configuración
Se instaló y habilitó el demonio `sshd` para garantizar su inicio automático con el sistema:

```bash
sudo dnf install -y openssh-server
sudo systemctl enable --now sshd
<img width="624" height="379" alt="ssh-1" src="https://github.com/user-attachments/assets/a916eced-9704-48d2-bd89-2dc6429095bb" />
