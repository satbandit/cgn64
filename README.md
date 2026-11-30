# cgn64 – Tunnel Homelab ⇄ VPS (WireGuard)

Ein schlanker WireGuard-Tunnel als Docker-Container, um ein Homelab **hinter CGNAT** (kein eigenes
öffentliches IPv4, z. B. bei Glasfaser-, Kabel- oder Mobilfunkanschlüssen) über einen kleinen
**VPS mit öffentlicher IP** erreichbar zu machen.

*A lightweight WireGuard tunnel (Docker) that makes a home lab behind carrier-grade NAT reachable through a VPS
with a public IP. Documentation in German.*

```
Homelab (hinter CGNAT)  ══ cgn64-Tunnel ══►  VPS (öffentliche IP)  ◄── Internet
Sender: home/compose.yaml                     Empfänger: vps/compose.yaml
```

Die **Homelab-Seite (Sender)** baut die Verbindung von innen nach außen zum VPS auf – das funktioniert auch
ohne eigene öffentliche IP. Die **VPS-Seite (Empfänger)** nimmt die Verbindung an und macht das Homelab
darüber aus dem Internet erreichbar.

## Eigenschaften

- **Kein Schlüsseltausch:** Beide Seiten leiten ihre WireGuard-Schlüssel aus einem gemeinsamen Geheimnis
  (`TUNNEL_SECRET`) ab. Es reicht, auf beiden Seiten denselben Wert einzutragen.
- **Nur `alpine` + Shell-Skript:** kein eigenes Image, die nötigen Pakete werden beim Start installiert und
  zwischengespeichert (`apk-cache`), ein Neustart braucht danach kein Internet.
- **Routing ins Heimnetz:** Der VPS erreicht das komplette LAN hinter dem Tunnel (`LAN_SUBNET`).
- **Optionale Portweiterleitung** VPS → Homelab für TCP/UDP-Ports (oder ein Reverse-Proxy auf dem VPS übernimmt das).
- **Selbstheilung:** Die Homelab-Seite startet neu, wenn zu lange kein Handshake kommt (`HEAL_AFTER`).
- **Healthcheck:** Der Container gilt als gesund, solange der letzte Handshake jünger als 3 Minuten ist.
- Räumt beim Beenden seine iptables-Regeln und das Interface wieder auf.

## Einrichtung

**Voraussetzungen:** Docker auf beiden Seiten, ein Linux-Kernel mit WireGuard (Standard seit 5.6),
auf dem VPS ist der UDP-Port (`CGN64_PORT`, Standard 55820) in der Firewall freigegeben.

1. Ein gemeinsames Geheimnis erzeugen:
   ```bash
   openssl rand -base64 32
   ```
2. **VPS (Empfänger):** `vps/.env.beispiel` nach `vps/.env` kopieren, `TUNNEL_SECRET` und `LAN_SUBNET` eintragen, starten:
   ```bash
   cd vps && docker compose up -d && docker logs -f cgn64-vps
   ```
3. **Homelab (Sender):** `home/.env.beispiel` nach `home/.env` kopieren, dasselbe `TUNNEL_SECRET` und `VPS_ENDPOINT`
   (IP oder DNS-Name des VPS) eintragen, starten:
   ```bash
   cd home && docker compose up -d && docker logs -f cgn64-home
   ```
4. Im Log erscheint „Verbindung zum Gegenüber steht (Handshake ok)“. Der VPS erreicht das Homelab jetzt
   über das Tunnelnetz (`TUNNEL_NET`, Standard `10.13.37.x`) und das eingetragene `LAN_SUBNET`.

Auf dem Homelab-Host muss IP-Forwarding aktiv sein, wenn der VPS auch andere Geräte im LAN erreichen soll
(`sysctl -w net.ipv4.ip_forward=1`) – das Skript warnt, falls nicht.

## Einstellungen

| Variable | Seite | Bedeutung |
|---|---|---|
| `TUNNEL_SECRET` | beide | gemeinsames Geheimnis (≥ 20 Zeichen), muss identisch sein |
| `VPS_ENDPOINT` | Homelab | öffentliche IP oder DNS-Name des VPS |
| `CGN64_PORT` | beide | UDP-Port des Tunnels (Standard 55820) |
| `TUNNEL_NET` | beide | Tunnelnetz, die ersten drei Zahlen (Standard 10.13.37) |
| `LAN_SUBNET` | beide | Heimnetz hinter dem Tunnel (Homelab: leer = automatisch) |
| `FORWARD_TCP_PORTS` / `FORWARD_UDP_PORTS` | beide | Ports, die der VPS direkt ins Homelab weiterleitet, z. B. `80,443` (`-` = aus) |
| `TARGET_HOST` | Homelab | Ziel im LAN für weitergeleitete Ports (`-` = der Homelab-Host selbst) |
| `FORCE_PORTS` | VPS | `true` = Ports auch weiterleiten, wenn sie auf dem VPS belegt sind |
| `KEEPALIVE` | Homelab | Sekunden zwischen Keepalives (Standard 5) |
| `HEAL_AFTER` | beide | Sekunden ohne Handshake bis zum Neustart, `0` = aus |
| `WAN_IF` | VPS | Internet-Interface des VPS, leer = automatisch |

TCP-Port 22 und der Tunnel-Port selbst werden nie weitergeleitet.

## Sicherheit

- Die `.env`-Dateien enthalten das Geheimnis – **nie veröffentlichen** (sind per `.gitignore` ausgeschlossen).
- Wer `TUNNEL_SECRET` kennt, kann sich als Gegenstelle ausgeben. Lang und zufällig wählen.

## Lizenz

MIT – siehe [LICENSE](LICENSE).
