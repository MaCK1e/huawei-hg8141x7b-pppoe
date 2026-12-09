# Guía de Extracción de Credenciales PPPoE — Huawei HG8141X7b-50 (`V5R025C00S131`)

Procedimiento completo para habilitar acceso administrativo local, calcular la contraseña CLI de la cuenta `TELMEX`, capturar las credenciales PPPoE (VLAN 881) mediante espejo de puertos (`portmirror`) en Wireshark y cerrar los servicios expuestos al terminar.

---

## Notas técnicas del firmware (`V5R025C00S131`)

* **Consola restringida:** Tanto en `SU_WAP>` como dentro de `shell` (`WAP(Dopra Linux) #`), los binarios estándar de Linux (`ls`, `cp`, `cat`, `head`, `grep`, `strings`) están bloqueados y devuelven `ERROR::Command is not existed`.
* **Configuración cifrada:** `/mnt/jffs2/hw_ctree.xml` viene cifrado en el sistema de archivos; la captura en vivo del protocolo **PAP** mediante `set portmirror` entrega el usuario (`Peer-ID`) y la contraseña (`Password`) directamente en texto claro.
* **Mapeo de puertos confirmado (`set portmirror ?`):**
  * `10`: Puerto óptico **PON** (origen).
  * `1–5`: Puertos físicos **LAN Ethernet** (destino; en esta guía se usa el puerto `4`).

---

## 0. Calcular la contraseña CLI (`TELMEX`) desde la etiqueta

La cuenta de consola es `TELMEX` y su contraseña corresponde a los **primeros 10 caracteres en mayúsculas del hash MD5** de la clave impresa en la etiqueta trasera de la ONT (ejemplo genérico: `TU_CLAVE_ETIQUETA` $\rightarrow$ `A1B2C3D4E5`).

Ejecuta uno de estos comandos en **PowerShell** sustituyendo `TU_CLAVE_ETIQUETA` por la clave impresa en tu equipo:

* **Con Python:**
  ```powershell
  python -c "import hashlib; print(hashlib.md5(b'TU_CLAVE_ETIQUETA').hexdigest()[:10].upper())"
  ```

* **Con PowerShell nativo (sin Python):**
  ```powershell
  $md5 = [System.Security.Cryptography.MD5]::Create()
  $bytes = [System.Text.Encoding]::ASCII.GetBytes("TU_CLAVE_ETIQUETA")
  ([BitConverter]::ToString($md5.ComputeHash($bytes)) -replace '-','').Substring(0,10)
  ```

---

## 1. Habilitar SSH y Telnet en la ONT

1. Entra a `http://192.168.1.254` e inicia sesión.
2. Ve a **Seguridad > Control de acceso al dispositivo**.
3. Presiona **F12**, abre la pestaña **Consola** y cambia el desplegable de contexto de `top` a **`frameContent (acl.asp)`**.
4. Pega y ejecuta el siguiente bloque en JavaScript para abrir los puertos `22` y `23` en la LAN:

```javascript
var Form = new webSubmitForm();
Form.usingPrefix('x');
Form.addParameter('HTTPLanEnable', '1');
Form.addParameter('HTTPWifiEnable', '1');
Form.addParameter('HTTPSWanEnable', '0');
Form.addParameter('TELNETLanEnable', '1');
Form.addParameter('SSHLanEnable', '1');
Form.endPrefix();
Form.setAction('set.cgi?x=InternetGatewayDevice.X_HW_Security.AclServices&RequestFile=html/bbsp/acl/acl.asp');
Form.addParameter('x.X_HW_Token', getValue('onttoken'));
Form.submit();
```

> **Verificación:** La página interna se recarga automáticamente sin error `403`.

---

## 2. Conectar por SSH y escalar a `SU_WAP>`

1. Abre **PowerShell** y conéctate forzando la pseudo-terminal (`-t`) y habilitando `+ssh-rsa` para compatibilidad con el servidor Dropbear de la ONT:

```powershell
ssh -t -o HostKeyAlgorithms=+ssh-rsa -o PubkeyAcceptedAlgorithms=+ssh-rsa TELMEX@192.168.1.254
```

2. Cuando solicite contraseña, ingresa el resultado de 10 caracteres en mayúsculas obtenido en el paso 0 (por ejemplo, **`A1B2C3D4E5`**) y presiona **Enter**.
3. Al aparecer el prompt `WAP>`, escala privilegios ejecutando:

```text
su
```

4. Vuelve a ingresar la misma contraseña CLI (**`A1B2C3D4E5`**) y presiona **Enter** hasta ver **`SU_WAP>`**.

---

## 3. Capturar usuario y contraseña PPPoE con Wireshark

1. Abre **Wireshark**, inicia una captura en tu interfaz **Ethernet** y escribe en la barra de filtro:

```text
pap
```

2. En la consola `SU_WAP>`, activa el espejo de puertos del PON (`10`) hacia el puerto LAN de tu PC (`4`, ajusta `destport` si usas otro puerto):

```text
set portmirror sourceport 10 destport 4 mirrordata 2 enable 1
```

3. En la interfaz web de la ONT (`http://192.168.1.254`), ve a **WAN > Configuración WAN**, desmarca **Habilitar WAN**, haz clic en **Aplicar**, espera 3 segundos, vuelve a marcar **Habilitar WAN** y haz clic en **Aplicar**.
4. En **Wireshark**, selecciona el paquete **`PAP Authenticate-Request`** y despliega **Password Authentication Protocol** para copiar:
   * **`Peer-ID`**: Usuario PPPoE.
   * **`Password`**: Contraseña PPPoE.

> **Verificación:** El paquete inmediato posterior en Wireshark es **`PAP Authenticate-Ack`**.

---

## 4. Apagar el espejo de puertos y cerrar SSH/Telnet

1. En `SU_WAP>`, desactiva el espejo de puertos y sal de ambos niveles de consola:

```text
set portmirror sourceport 10 destport 4 mirrordata 2 enable 0
quit
quit
```

2. Cierra Wireshark sin guardar la captura.
3. En el navegador (`http://192.168.1.254` → **Seguridad > Control de acceso al dispositivo**), abre **F12 > Consola** en **`frameContent (acl.asp)`** y vuelve a deshabilitar Telnet y SSH:

```javascript
var Form = new webSubmitForm();
Form.usingPrefix('x');
Form.addParameter('HTTPLanEnable', '1');
Form.addParameter('HTTPWifiEnable', '1');
Form.addParameter('HTTPSWanEnable', '0');
Form.addParameter('TELNETLanEnable', '0');
Form.addParameter('SSHLanEnable', '0');
Form.endPrefix();
Form.setAction('set.cgi?x=InternetGatewayDevice.X_HW_Security.AclServices&RequestFile=html/bbsp/acl/acl.asp');
Form.addParameter('x.X_HW_Token', getValue('onttoken'));
Form.submit();
```

4. Confirma en PowerShell que ambos puertos quedaron cerrados (`TcpTestSucceeded : False`):

```powershell
Test-NetConnection 192.168.1.254 -Port 23; Test-NetConnection 192.168.1.254 -Port 22
```