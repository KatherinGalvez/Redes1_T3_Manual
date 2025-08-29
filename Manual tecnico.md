# Manual de Configuración de VTP y VLANs

Este documento describe la configuración de **VTP y VLANs** en los switches, así como las pruebas de conectividad entre PCs.

---

## 1. Configuración de VTP y VLANs

A continuación, se muestran los comandos utilizados en cada switch:

### 1.1 Switch servidor (S1) — VTP SERVER y crear VLANs

```bash
enable
configure terminal
hostname servidor

! VTP
vtp mode server
vtp version 2
vtp domain 202006633
vtp password 202006633

! Crear las 3 VLANs 
vlan 13
 name ADMON
exit
vlan 23
 name MERCA
exit
vlan 33
 name VENTAS
exit

! Configurar el enlace hacia transparente (puerto físico que usaste)
interface fa0/1
 switchport mode trunk
exit

end
write memory
```

### 1.2 Switch transparente (S2) — VTP TRANSPARENT (no sincroniza, pero deja pasar)
```bash
enable
configure terminal
hostname transparente

vtp mode transparent
vtp version 2
vtp domain 202006633
vtp password 202006633

! Trunks hacia servidor y clientes
interface fa0/1
 switchport mode trunk   ! hacia servidor
exit
interface fa0/2
 switchport mode trunk   ! hacia cliente01
exit
interface fa0/3
 switchport mode trunk   ! hacia cliente02
exit

end
write memory
```

### 1.3 Switch cliente01 (S3) — VTP CLIENT + puertos access
```bash
enable
configure terminal
hostname cliente01

vtp mode client
vtp version 2
vtp domain 202006633
vtp password 202006633

! Trunks (hacia transparente y hacia cliente02)
interface fa0/1
 switchport mode trunk    ! hacia transparente (S2)
exit
interface fa0/5
 switchport mode trunk    ! hacia cliente02 (S4)
exit

! Puertos de PCs 
interface fa0/2
 switchport mode access
 switchport access vlan 33   ! PC en ADMON
exit
interface fa0/3
 switchport mode access
 switchport access vlan 13   ! PC en MERCA
exit
interface fa0/4
 switchport mode access
 switchport access vlan 23   ! PC en VENTAS
exit

end
write memory
```

### 1.4 Switch cliente02 (S4) — VTP CLIENT + puertos access
```bash
enable
configure terminal
hostname cliente02

vtp mode client
vtp version 2
vtp domain 202006633
vtp password 202006633

! Trunks
interface fa0/1
 switchport mode trunk   ! hacia transparente
exit
interface fa0/5
 switchport mode trunk   ! hacia cliente01
exit

! Puertos de PCs
interface fa0/2
 switchport mode access
 switchport access vlan 33   ! PC en ADMON
exit
interface fa0/3
 switchport mode access
 switchport access vlan 13   ! PC en MERCA
exit
interface fa0/4
 switchport mode access
 switchport access vlan 23   ! PC en VENTAS
exit

end
write memory
```


## 2. Verificación de Configuración

### 2.1 Estado de VTP

En cada switch ejecutar:

```bash
show vtp status
```

![Captura del show vtp status en Switch Servidor](servidor1.png)
![Captura del show vtp status en Switch Transparente](transparente1.png)
![Captura del show vtp status en Switch Cliente01](cliente1.png)
![Captura del show vtp status en Switch Cliente02](cliente2.png)

---

### 2.2 Estado de VLANs

En cada switch ejecutar:

```bash
show vlan brief
```

![Captura del show vlan brief en Switch Servidor](servidor2.png)
![Captura del show vlan brief en Switch Transparente](transparente2.png)
![Captura del show vlan brief en Switch Cliente01](cliente11.png)
![Captura del show vlan brief en Switch Cliente02](cliente22.png)

---

## 3. Pruebas de Conectividad

### 3.1 Comunicación Exitosa (Misma VLAN)

Ejemplo:

* **192.168.100.11 (VENTAS cliente01)** ↔ **192.168.100.21 (VENTAS cliente02)**
* **192.168.100.12 (ADMON cliente01)** ↔ **192.168.100.22 (ADMON cliente02)**

```bash
ping 192.168.100.21
ping 192.168.100.22
```

![Ping exitoso entre PCs en la misma VLAN](conecciones.png)

---

### 3.2 Comunicación Fallida (Diferentes VLANs)

Ejemplo:

* **192.168.100.11 (VENTAS cliente01)** ↔ **192.168.100.22 (ADMON cliente02)**

```bash
ping 192.168.100.22
```

![Ping fallido entre PCs en diferentes VLANs](conecciones.png)

---

## 4. Conclusiones

* El protocolo **VTP** permitió la propagación automática de VLANs entre switches.
* La comunicación entre PCs de la **misma VLAN** fue exitosa.
* La comunicación entre PCs de **diferentes VLANs** no fue posible, como se esperaba, debido a la falta de enrutamiento entre VLANs.

---

