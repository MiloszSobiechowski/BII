## 1. Schemat adresacji i parametry stanowisk

| Parametr | Stanowisko 1 (Router 1) | Stanowisko 2 (Router 2) |
| :--- | :--- | :--- |
| **Model sprzętu / RouterOS** | MikroTik RB433AH (`7.25.1`) | MikroTik RB433AH (`7.23.7`) |
| **Interfejs WAN (`ether3` – DHCP)** | `192.168.48.14` | `192.168.48.15` |
| **Sieć LAN (`ether2`)** | `10.0.0.0/24` | `10.0.1.0/24` |
| **Brama LAN (Router)** | `10.0.0.1/24` | `10.0.1.1/24` |
| **Host testowy w sieci LAN (PC)** | `10.0.0.2/24` (trasa do `10.0.1.0/24` przez `10.0.0.1`) | `10.0.1.2/24` (trasa do `10.0.0.0/24` przez `10.0.1.1`) |
| **Adres IP tunelu (`wg1`)** | `10.10.10.1/24` | `10.10.10.2/24` |
| **Port nasłuchu WireGuard** | `13231/UDP` | `13231/UDP` |

---

## 2. Konfiguracja routerów MikroTik (Eksport `.rsc`)

### Router 1 (`10.0.0.1` / WAN: `192.168.48.14`)

```routeros
# 2026-11-01 14:06:51 by RouterOS 7.25.1
# software id = V048-3ZM9
# model = RB433AH
# serial number = 279401A4C125

/interface ethernet
set [ find default-name=ether3 ] mtu=1420

/interface wireguard
add listen-port=13231 name=wg1 private-key="mGE2N0+wnEfcUiBBhTnbrlGIZNwqx4U6PJWkb4jEKHE="

/interface wireguard peers
add allowed-address=10.10.10.0/24,10.0.1.0/24 !client-listen-port \
    endpoint-address=192.168.48.15 endpoint-port=13231 interface=wg1 name=peer1 \
    public-key="+sQDc1VWVcXmZil49yYYC9FrHn4skKdrAnBJnyoWWxg="

/ip address
add address=10.0.0.1/24 interface=ether2 network=10.0.0.0
add address=10.10.10.1/24 interface=wg1 network=10.10.10.0

/ip dhcp-client
add interface=ether3 name=client1

/ip route
add dst-address=10.0.1.0/24 gateway=10.10.10.2
```

### Router 2 (`10.0.1.1` / WAN: `192.168.48.15`)

```routeros
# 2026-09-15 12:55:31 by RouterOS 7.23.7
# software id = DCVT-16HA
# model = RB433AH
# serial number = 2803014C5BF0

/interface wireguard
add listen-port=13231 mtu=1420 name=wg1

/interface wireguard peers
add allowed-address=10.10.10.0/24,10.0.0.0/24 endpoint-address=192.168.48.14 \
    endpoint-port=13231 interface=wg1 name=peer1 \
    public-key="Gc5VgpxX78QNAj+mx/G6T8ny0G81y35jo2uNifVsjzE="

/ip address
add address=10.0.1.1/24 interface=ether2 network=10.0.1.0
add address=10.10.10.2/24 interface=wg1 network=10.10.10.0

/ip dhcp-client
add interface=ether3 name=client1

/ip route
add dst-address=10.0.0.0/24 gateway=10.10.10.1
```

---

## 3. Wyniki pomiarów przepustowości (`iperf3`)

Pomiary przeprowadzono pomiędzy hostami w sieciach LAN (`10.0.0.2` <-> `10.0.1.2`) przez zaszyfrowany tunel WireGuard.

### Zestawienie zbiorcze

| Nr testu | Tryb transmisji | Protokół | Czas | Przesłane dane | Średnia przepustowość | Jitter / Straty pakietów |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **Test #1** | Half-duplex (`10.0.0.2` -> `10.0.1.2`) | **TCP** | `5.04 s` | `17.4 MB` | **28.9 Mbit/s** | — |
| **Test #2** | Half-duplex (`10.0.0.2` -> `10.0.1.2`, `-b 100M`) | **UDP** | `5.28 s` | `19.5 MB` | **31.0 Mbit/s** | Jitter: `0.411 ms`, Straty: `66%` (`27289/41395`) |
| **Test #3** | Full-duplex (ruch jednoczesny na krzyż) | **TCP** | `5.01 s` | `12.2 MB` | **20.5 Mbit/s** *(w jedną stronę)* | — |

### Wnioski z pomiarów i analizy MTU

1. **Wydajność szyfrowania:** Maksymalna przepustowość tunelu WireGuard na płytach RouterBOARD **RB433AH** (architektura MIPSBE bez sprzętowej akceleracji kryptograficznej ChaCha20-Poly1305) wynosi około **29–31 Mbit/s**. W teście UDP z zadanym pasmem `100 Mbit/s` nadmiarowe datagramy są odrzucane przez bufor procesora routera (strata na poziomie **66%**). W trybie **Full-duplex** przepustowość w pojedynczym kierunku spada do **20.5 Mbit/s** (łącznie ponad `40 Mbit/s` ruchu dwukierunkowego), ponieważ CPU musi jednocześnie szyfrować ruch wychodzący i deszyfrować przychodzący.
2. **Dobór MTU:** Ze względu na narzut nagłówków enkapsulacji WireGuard (60 bajtów dla IPv4), przy standardowym MTU sieci Ethernet w pracowni (`1500 B`) bezpieczna wartość MTU interfejsu `wg1` bez fragmentacji pakietów wynosi `1420 B`.

### Surowy log z serwera `iperf3` (`10.0.1.2`)

```text
u335778@user-Precision-3460:~$ iperf3 -s
-----------------------------------------------------------
Server listening on 5201 (test #1)
-----------------------------------------------------------
Accepted connection from 10.0.0.2, port 52586
[  5] local 10.0.1.2 port 5201 connected to 10.0.0.2 port 52594
[ ID] Interval           Transfer     Bitrate
[  5]   0.00-1.00   sec  3.25 MBytes  27.3 Mbits/sec                  
[  5]   1.00-2.00   sec  3.50 MBytes  29.3 Mbits/sec                  
[  5]   2.00-3.00   sec  3.50 MBytes  29.4 Mbits/sec                  
[  5]   3.00-4.00   sec  3.50 MBytes  29.4 Mbits/sec                  
[  5]   4.00-5.00   sec  3.50 MBytes  29.4 Mbits/sec                  
[  5]   5.00-5.04   sec   128 KBytes  26.2 Mbits/sec                  
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate
[  5]   0.00-5.04   sec  17.4 MBytes  28.9 Mbits/sec                  receiver
-----------------------------------------------------------
Server listening on 5201 (test #2)
-----------------------------------------------------------
Accepted connection from 10.0.0.2, port 60778
[  5] local 10.0.1.2 port 5201 connected to 10.0.0.2 port 41567
[ ID] Interval           Transfer     Bitrate         Jitter    Lost/Total Datagrams
[  5]   0.00-1.00   sec  3.58 MBytes  30.1 Mbits/sec  0.808 ms  2510/5106 (49%)  
[  5]   1.00-2.00   sec  3.61 MBytes  30.3 Mbits/sec  0.774 ms  5635/8251 (68%)  
[  5]   2.00-3.00   sec  3.60 MBytes  30.2 Mbits/sec  0.816 ms  5639/8247 (68%)  
[  5]   3.00-4.00   sec  3.62 MBytes  30.3 Mbits/sec  0.834 ms  5629/8248 (68%)  
[  5]   4.00-5.00   sec  3.62 MBytes  30.3 Mbits/sec  0.682 ms  5654/8272 (68%)  
[  5]   5.00-5.28   sec  1.45 MBytes  43.6 Mbits/sec  0.411 ms  2222/3271 (68%)  
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Jitter    Lost/Total Datagrams
[  5]   0.00-5.28   sec  19.5 MBytes  31.0 Mbits/sec  0.411 ms  27289/41395 (66%)  receiver
-----------------------------------------------------------
Server listening on 5201 (test #3)
-----------------------------------------------------------
Accepted connection from 10.0.0.2, port 60146
[  5] local 10.0.1.2 port 5201 connected to 10.0.0.2 port 60158
[ ID] Interval           Transfer     Bitrate
[  5]   0.00-1.00   sec  2.50 MBytes  20.9 Mbits/sec                  
[  5]   1.00-2.00   sec  2.62 MBytes  22.0 Mbits/sec                  
[  5]   2.00-3.00   sec  2.50 MBytes  21.0 Mbits/sec                  
[  5]   3.00-4.00   sec  2.38 MBytes  19.9 Mbits/sec                  
[  5]   4.00-5.00   sec  2.12 MBytes  17.8 Mbits/sec                  
[  5]   5.00-5.01   sec   128 KBytes  82.9 Mbits/sec                  
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate
[  5]   0.00-5.01   sec  12.2 MBytes  20.5 Mbits/sec                  receiver
```