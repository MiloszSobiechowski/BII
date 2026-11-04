# Numer routera: 07

# 0. Pełny reset ustawień routera
```
/system reset-configuration no-defaults=yes skip-backup=yes
```
# 1. Utworzenie interfejsu bridge (LAN dla ether1, ether2), przydzielenie IP 192.168.88.254/24 dla bridge.
```
/interface bridge
add name=bridge-LAN

/interface bridge port
add bridge=bridge-LAN interface=ether1
add bridge=bridge-LAN interface=ether2

/ip address
add address=192.168.88.254/24 interface=bridge-LAN
```
# 2. Klonujemy adres MAC wbudowanej karty sieciowej komputera w pracowni w MikroTiku na porcie WAN (ether3).
```
/interface ethernet
set ether3 mac-address=CC:96:E5:25:8A:00
```
# 3. Konfiguracja WAN (ether3), DHCP client na ether3 (powinniśmy otrzymać ten sam IP jak na naklejce na komputerze, jeżeli poprawnie sklonowaliśmy adres MAC).
```
/ip dhcp-client
add interface=ether3 disabled=no use-peer-dns=no
```
# 4. Uruchamiamy usługi: serwer DNS, serwer DHCP w sieci lokalnej 192.168.88.100-200.
```
/ip pool
add name=dhcp_pool_LAN ranges=192.168.88.100-192.168.88.200

/ip dhcp-server
add name=dhcp-lan interface=bridge-LAN address-pool=dhcp_pool_LAN disabled=no

/ip dhcp-server network
add address=192.168.88.0/24 gateway=192.168.88.254 dns-server=192.168.88.254

/ip dns
set allow-remote-requests=yes
```
# 5. Maskarada na interfejs ether3 (out-interface)
Przypomnienie: Masquerade to rodzaj NAT, który automatycznie podmienia źródłowy adres IP pakietów na adres IP interfejsu wychodzącego, np. WAN. Dzięki temu wiele komputerów z prywatnej sieci LAN może korzystać z Internetu przez jeden adres IP routera.
Konfiguracja firewall (chain input)
```
/ip firewall nat
add chain=srcnat action=masquerade out-interface=ether3
```
# 6. Skonfiguruj zaporę sieciową dla łańcucha input, chroniącą router przed nieautoryzowanym dostępem. 
Reguły powinny obejmować:

- akceptację pakietów established,related,
```
add action=accept chain=input comment="Akceptacja pakietow estabilished, related" connection-state=established,related
```
- odrzucanie pakietów invalid,
```
add action=drop chain=input comment="Odrzucanie pakietow invalid" connection-state=invalid
```
- dopuszczenie ruchu niezbędnego do uzyskania dzierżawy DHCP na interfejsie WAN,
```
add action=accept chain=input comment="Ruch niezbedny do DHCP na WAN" dst-port=68 in-interface=ether3 protocol=udp
```
- dopuszczenie z sieci LAN ruchu niezbędnego do zarządzania routerem oraz obsługi DNS,
```
add action=accept chain=input comment="Dopuszczenie z LAN ruchu niezbednego do zarzadzania routerem i DNS" dst-port=8291 in-interface=bridge-LAN protocol=tcp
```
- blokowanie pozostałego ruchu przychodzącego od strony WAN,
```
add action=drop chain=input comment="Blokowanie pozostalego ruchu WAN" in-interface=ether3
```
- końcowe odrzucenie pozostałego ruchu.

```
add action=drop chain=input comment="Odrzucenie pozostalego ruchu"
```
# 7. Reguły należy ustawić w odpowiedniej kolejności, tak aby reguły akceptujące działały przed regułami blokującymi.
Jest to ustawione w następującej kolejności:
```
/ip firewall filter
add action=accept chain=input comment="Akceptacja pakietow estabilished, related" connection-state=\
    established,related
add action=accept chain=input comment="Ruch niezbedny do DHCP na WAN" dst-port=68 in-interface=ether3 protocol=\
    udp
add action=accept chain=input comment="Dopuszczenie z LAN ruchu niezbednego do zarzadzania routerem i DNS" \
    dst-port=8291 in-interface=bridge-LAN protocol=tcp
add action=drop chain=input comment="Odrzucanie pakietow invalid" connection-state=invalid
add action=drop chain=input comment="Blokowanie pozostalego ruchu WAN" in-interface=ether3
add action=drop chain=input comment="Odrzucenie pozostalego ruchu"
```
# 8. Zezwolić na zarządzanie routerem wyłącznie z zaufanego adresu w sieci LAN.
```
add action=accept chain=input comment="Zarzadzanie (TCP) z zaufanego LAN" dst-port=8291,53 in-interface=bridge-LAN protocol=tcp src-address=192.168.88.0/24
```
# 9. Skonfiguruj przekierowanie portu TCP 2137 na adres WAN routera (ether3) na adres IP komputera w pracowni i port TCP 22, na którym działa serwer SSH. Zapewnij odpowiednią regułę firewall w łańcuchu forward. Dostęp powinien być możliwy z sieci, z której adres WAN routera jest osiągalny.
```
/ip firewall nat
add action=dst-nat chain=dstnat dst-port=2137 in-interface=ether3 protocol=tcp to-addresses=192.168.88.75 to-ports=22

/ip firewall filter
add action=accept chain=forward comment="Przepuszczenie ruchu w Firewall" connection-nat-state=dstnat in-interface=ether3 protocol=tcp
```
# 10. Skonfiguruj mechanizm port-knocking umożliwiający dostęp do usługi WinBox (TCP 8291) od strony WAN wyłącznie klientom, którzy poprawnie wykonają następującą sekwencję:

- Połączenie TCP z portem 31337.
```
/ip firewall filter
add action=add-src-to-address-list address-list=Knock1 address-list-timeout=5s chain=input comment="Po\C5\82\C4\85czenie TCP z portem 31337" dst-port=31337 in-interface=ether3 protocol=tcp
```
- Pakiet ICMP Echo Request o rozmiarze 1306 bajtów.
```
/ip firewall filter
add action=add-src-to-address-list address-list=Knock2 address-list-timeout=5s chain=input comment="Pakiet ICMP Echo Request o rozmiarze 1306 bajt\C3\B3w" icmp-options=8:0-255 in-interface=ether3 packet-size=1306 protocol=icmp src-address-list=Knock1
```
- Połączenie TCP z portem 1337.
```
/ip firewall filter
add action=add-src-to-address-list address-list=Knock3 address-list-timeout=5s chain=input comment="Po\C5\82\C4\85czenie TCP z portem 1337" dst-port=1337 in-interface=ether3 protocol=tcp src-address-list=Knock2
```
- Pakiet ICMP Echo Request o rozmiarze 26 bajtów.
```
/ip firewall filter
add action=add-src-to-address-list address-list=Winbox_access address-list-timeout=1h chain=input comment="Pakiet ICMP Echo Request o rozmiarze 36 bajt\C3\B3w" icmp-options=8:0-255 in-interface=ether3 packet-size=36 protocol=icmp src-address-list=Knock3
```
---

Każdy kolejny krok musi nastąpić w ciągu 5 sekund od poprzedniego. Po poprawnym zakończeniu sekwencji zezwól na dostęp do WinBox z adresu IP klienta przez określony czas. Pozostałym klientom zablokuj dostęp do usługi od strony WAN.
LAN = bridge1 (ether1, ether2)
WAN = ether3

---
```
# jan/02/1970 00:47:49 by RouterOS 6.49.21
# software id = 8XDX-DTE3
#
# model = 433AH
# serial number = 213D014D6F48
/interface bridge
add name=bridge-LAN
/interface ethernet
set [ find default-name=ether3 ] mac-address=CC:96:E5:25:8A:00
/interface wireless security-profiles
set [ find default=yes ] supplicant-identity=MikroTik
/ip pool
add name=dhcp_pool_LAN ranges=192.168.88.100-192.168.88.200
/ip dhcp-server
add address-pool=dhcp_pool_LAN disabled=no interface=bridge-LAN name=dhcp-lan
/interface bridge port
add bridge=bridge-LAN interface=ether1
add bridge=bridge-LAN interface=ether2
/ip address
add address=192.168.88.254/24 interface=bridge-LAN network=192.168.88.0
/ip dhcp-client
add disabled=no interface=ether3 use-peer-dns=no
/ip dhcp-server network
add address=192.168.88.0/24 dns-server=192.168.88.254 gateway=192.168.88.254
/ip dns
set allow-remote-requests=yes
/ip firewall filter
add action=accept chain=input comment="Akceptacja pakietow estabilished, related" connection-state=\
    established,related
add action=accept chain=input comment="Ruch niezbedny do DHCP na WAN" dst-port=68 in-interface=ether3 protocol=\
    udp
add action=accept chain=input comment="Dopuszczenie z LAN ruchu niezbednego do zarzadzania routerem i DNS" \
    dst-port=8291 in-interface=bridge-LAN protocol=tcp
add action=drop chain=input comment="Odrzucanie pakietow invalid" connection-state=invalid
add action=drop chain=input comment="Blokowanie pozostalego ruchu WAN" in-interface=ether3
add action=drop chain=input comment="Odrzucenie pozostalego ruchu"
/ip firewall nat
add action=masquerade chain=srcnat out-interface=ether3
/system routerboard settings
set enter-setup-on=delete-key
```

```
# jan/02/1970 01:33:31 by RouterOS 6.49.21
# software id = 8XDX-DTE3
#
# model = 433AH
# serial number = 213D014D6F48
/interface bridge
add name=bridge-LAN
/interface ethernet
set [ find default-name=ether3 ] mac-address=CC:96:E5:0C:83:6D
/interface wireless security-profiles
set [ find default=yes ] supplicant-identity=MikroTik
/ip pool
add name=dhcp_pool_LAN ranges=192.168.88.100-192.168.88.200
/ip dhcp-server
add address-pool=dhcp_pool_LAN disabled=no interface=bridge-LAN name=dhcp-lan
/interface bridge port
add bridge=bridge-LAN interface=ether1
add bridge=bridge-LAN interface=ether2
/ip address
add address=192.168.88.254/24 interface=bridge-LAN network=192.168.88.0
add address=192.168.48.75/25 interface=ether3 network=192.168.48.0
/ip dhcp-client
add disabled=no interface=ether3 use-peer-dns=no
/ip dhcp-server network
add address=192.168.88.0/24 dns-server=192.168.88.254 gateway=192.168.88.254
/ip dns
set allow-remote-requests=yes servers=8.8.8.8
/ip firewall filter
add action=accept chain=input comment="Akceptacja pakietow estabilished, related" connection-state=established,related
add action=accept chain=input comment="Ruch niezbedny do DHCP na WAN" dst-port=68 in-interface=ether3 protocol=udp
add action=accept chain=input comment="Dopuszczenie z LAN ruchu niezbednego do zarzadzania routerem i DNS" dst-port=8291 protocol=tcp \
    src-address-list=Winbox_access
add action=accept chain=input comment="Zarzadzanie (TCP) z zaufanego LAN" dst-port=8291,53 in-interface=bridge-LAN protocol=tcp src-address=\
    192.168.88.0/24
add action=accept chain=forward comment="Przepuszczenie ruchu w Firewall" connection-nat-state=dstnat in-interface=ether3 protocol=tcp
add action=add-src-to-address-list address-list=Knock1 address-list-timeout=5s chain=input comment="Polaczenie TCP z portem 31337" dst-port=\
    31337 in-interface=ether3 protocol=tcp
add action=add-src-to-address-list address-list=Knock2 address-list-timeout=5s chain=input comment=\
    "Pakiet ICMP Echo Request o rozmiarze 1306 bajtow" icmp-options=8:0-255 in-interface=ether3 packet-size=1306 protocol=icmp \
    src-address-list=Knock1
add action=add-src-to-address-list address-list=Knock3 address-list-timeout=5s chain=input comment="Polaczenie TCP z portem 1337" dst-port=\
    1337 in-interface=ether3 protocol=tcp src-address-list=Knock2
add action=add-src-to-address-list address-list=Winbox_access address-list-timeout=1h chain=input comment=\
    "Pakiet ICMP Echo Request o rozmiarze 36 bajtow" icmp-options=8:0-255 in-interface=ether3 packet-size=36 protocol=icmp src-address-list=\
    Knock3
add action=drop chain=input comment="Odrzucanie pakietow invalid" connection-state=invalid
add action=drop chain=input comment="Blokowanie pozostalego ruchu WAN" in-interface=ether3
add action=drop chain=input comment="Odrzucenie pozostalego ruchu"
/ip firewall nat
add action=masquerade chain=srcnat out-interface=ether3
add action=dst-nat chain=dstnat comment="Przekierowanie portu w NAT (DST-NAT)" dst-port=2137 in-interface=ether3 protocol=tcp to-addresses=\
    192.168.88.200 to-ports=22
/system routerboard settings
set enter-setup-on=delete-key
```
