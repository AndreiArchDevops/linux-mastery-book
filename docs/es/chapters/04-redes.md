# 04. Redes

La red en Linux se compone de interfaces, direcciones, rutas, sockets, reglas de firewall y resolucion de nombres. El diagnostico empieza revisando cada capa en orden.

```mermaid
flowchart TD
  App[Aplicacion] --> Socket[Socket]
  Socket --> TCPUDP[TCP o UDP]
  TCPUDP --> IP[Ruteo IP]
  IP --> Enlace[Interfaz de red]
  Enlace --> Medio[LAN, Wi-Fi, VPN, red cloud]
```

## Comandos base

```bash
ip addr
ip route
ss -tulpn
resolvectl status
ping -c 3 1.1.1.1
curl -I https://example.com
```

## Rutas

```bash
ip route get 8.8.8.8
```

La ruta por defecto se usa cuando no existe una ruta mas especifica.

## Firewall

```bash
sudo nft list ruleset
sudo ufw status verbose
```

!!! tip "Buena practica"
    Abre solo los puertos que el host realmente sirve y documenta por que existen.

!!! warning "Nota de seguridad"
    Un servicio ligado a `0.0.0.0` queda expuesto en todas las interfaces IPv4 salvo que el firewall lo bloquee.

## Ejercicio

Usa `ss -tulpn` para encontrar sockets TCP en escucha. Para cada uno, identifica el proceso y si debe ser accesible desde otros hosts.

## Laboratorio: DNS contra ruteo

```bash
ping -c 2 1.1.1.1
getent hosts example.com
curl -v https://example.com/
ip route get 1.1.1.1
```
