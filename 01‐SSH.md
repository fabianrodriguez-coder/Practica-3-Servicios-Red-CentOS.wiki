# 01 - ADMINISTRACIÓN REMOTA SSH

## 1. Arquitectura y Requisitos

SSH (Secure Shell) es un protocolo que permite administrar un servidor de manera remota mediante una conexión segura. En esta práctica se utiliza para acceder al servidor CentOS Stream desde otro equipo mediante MobaXterm.

**Requisitos:**
- Servidor CentOS Stream.
- Conexión de red.
- Servicio OpenSSH.
- Cliente MobaXterm.
- Firewalld y SELinux habilitados.

## 2. Despliegue y Configuración

### 2.1 Instalación de OpenSSH

Para instalar el servicio SSH se utiliza el siguiente comando:

```bash
sudo dnf install openssh-server -y
```

### 2.2 Iniciar y habilitar el servicio

```bash
sudo systemctl enable --now sshd
```

Para comprobar su funcionamiento:

```bash
sudo systemctl status sshd
```

### 2.3 Cambiar el puerto SSH

Por seguridad, se modifica el puerto predeterminado 22 por el puerto 2222.

Se edita el archivo de configuración:

```bash
sudo nano /etc/ssh/sshd_config
```

Se agrega o modifica la siguiente línea:

```bash
Port 2222
```

### 2.4 Configuración de SELinux

Se instala la herramienta necesaria:

```bash
sudo dnf install policycoreutils-python-utils -y
```

Se permite el nuevo puerto para SSH:

```bash
sudo semanage port -a -t ssh_port_t -p tcp 2222
```

### 2.5 Configuración de Firewalld

Se permite el puerto 2222:

```bash
sudo firewall-cmd --permanent --add-port=2222/tcp
```

Se aplican los cambios:

```bash
sudo firewall-cmd --reload
```

Se comprueban los puertos permitidos:

```bash
sudo firewall-cmd --list-ports
```

### 2.6 Reiniciar el servicio

Primero se comprueba que la configuración no tenga errores:

```bash
sudo sshd -t
```

Después se reinicia SSH:

```bash
sudo systemctl restart sshd
```

Se verifica el puerto de escucha:

```bash
sudo ss -tlnp | grep sshd
```

## 3. Aseguramiento de Seguridad SELinux/Firewall

Para mantener protegido el servidor se aplican las siguientes medidas:

- Mantener activo el cortafuegos Firewalld.
- Permitir únicamente los puertos necesarios.
- Utilizar SELinux para controlar los accesos.
- Cambiar el puerto SSH predeterminado.
- Utilizar contraseñas seguras para las cuentas de usuario.

## 4. Pruebas de Aceptación y Troubleshooting

### 4.1 Prueba de conexión SSH

Desde otro equipo se utiliza el siguiente comando:

```bash
ssh -p 2222 usuario@IP_DEL_SERVIDOR
```

Se debe reemplazar el usuario y la dirección IP por los datos correspondientes al servidor CentOS.

### 4.2 Problemas comunes y soluciones

**Problema 1: No se puede establecer conexión SSH.**

Solución: comprobar que el servicio esté activo mediante:

```bash
sudo systemctl status sshd
```

**Problema 2: El cortafuegos bloquea la conexión.**

Solución: comprobar que el puerto 2222 esté permitido en Firewalld.

**Problema 3: SELinux impide utilizar el nuevo puerto.**

Solución: verificar que el puerto esté registrado correctamente mediante:

```bash
sudo semanage port -l | grep ssh
```

### 4.3 Evidencias

En este apartado se incorporarán capturas de pantalla que demuestren:

1. Instalación del servicio OpenSSH.
2. Modificación del puerto SSH.
3. Configuración de Firewalld y SELinux.
4. Estado activo del servicio.
5. Conexión remota exitosa mediante MobaXterm.

**Resultado esperado:** disponer de un servicio SSH funcional que permita administrar remotamente el servidor CentOS Stream utilizando el puerto 2222.