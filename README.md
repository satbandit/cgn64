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

1. Ein gemeinsames Geheimnis erzeugen – siehe [Geheimnis erzeugen](#geheimnis-tunnel_secret-erzeugen), z. B.:
   ```bash
   openssl rand -hex 32
   ```
2. **VPS (Empfänger):** `vps/einstellungen.beispiel` nach `vps/.env` kopieren, `TUNNEL_SECRET` und `LAN_SUBNET` eintragen, starten:
   ```bash
   cd vps && docker compose up -d && docker logs -f cgn64-vps
   ```
3. **Homelab (Sender):** `home/einstellungen.beispiel` nach `home/.env` kopieren, dasselbe `TUNNEL_SECRET` und `VPS_ENDPOINT`
   (IP oder DNS-Name des VPS) eintragen, starten:
   ```bash
   cd home && docker compose up -d && docker logs -f cgn64-home
   ```
4. Im Log erscheint „Verbindung zum Gegenüber steht (Handshake ok)“. Der VPS erreicht das Homelab jetzt
   über das Tunnelnetz (`TUNNEL_NET`, Standard `10.13.37.x`) und das eingetragene `LAN_SUBNET`.

Auf dem Homelab-Host muss IP-Forwarding aktiv sein, wenn der VPS auch andere Geräte im LAN erreichen soll
(`sysctl -w net.ipv4.ip_forward=1`) – das Skript warnt, falls nicht.

## Geheimnis (TUNNEL_SECRET) erzeugen

cgn64 braucht nur **ein einziges Geheimnis**: `TUNNEL_SECRET`. Daraus leiten beide Seiten ihre
WireGuard-Schlüssel selbst ab – es müssen **keine Schlüsselpaare erzeugt oder ausgetauscht** werden.
Wichtig ist nur: **auf beiden Seiten exakt derselbe Wert**, mindestens 20 Zeichen, zufällig.

Empfohlen sind 32 Zufallsbytes als Hex-Zeichenkette (64 Zeichen, nur `0-9a-f` – keine Sonderzeichen,
die in der Einstellungsdatei stören könnten). Einen der folgenden Befehle **einmal** ausführen:

| System | Befehl |
|---|---|
| Linux / macOS (OpenSSL) | `openssl rand -hex 32` |
| Linux ohne OpenSSL | `head -c 32 /dev/urandom \| od -An -tx1 \| tr -d ' \n'; echo` |
| mit Docker (überall) | `docker run --rm alpine sh -c "head -c 32 /dev/urandom \| od -An -tx1 \| tr -d ' \n'; echo"` |
| Python 3 | `python3 -c "import secrets; print(secrets.token_hex(32))"` |
| Windows PowerShell 7 | `[Convert]::ToHexString([Security.Cryptography.RandomNumberGenerator]::GetBytes(32)).ToLower()` |
| Windows PowerShell 5.1 | `$b = New-Object byte[] 32; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b); ($b \| % { $_.ToString('x2') }) -join ''` |

### Direkt eintragen (Linux)

Liegen beide Seiten im selben Verzeichnis (z. B. zum Vorbereiten), erzeugt das in einem Schritt beide
Einstellungsdateien mit demselben Geheimnis – ohne dass es auf dem Bildschirm erscheint:

```bash
S=$(openssl rand -hex 32)
cp vps/einstellungen.beispiel  vps/.env  && sed -i "s|^TUNNEL_SECRET=.*|TUNNEL_SECRET=$S|" vps/.env
cp home/einstellungen.beispiel home/.env && sed -i "s|^TUNNEL_SECRET=.*|TUNNEL_SECRET=$S|" home/.env
unset S
chmod 600 vps/.env home/.env
```

Auf zwei getrennten Rechnern: den Wert einmal erzeugen und auf sicherem Weg (z. B. SSH, Passwortmanager)
auf die andere Seite übertragen – nicht per Chat oder unverschlüsselter Mail.

### Prüfen, ob beide Seiten gleich sind

Ohne das Geheimnis anzuzeigen – auf **beiden** Rechnern im jeweiligen Ordner ausführen; die Ausgaben müssen
übereinstimmen:

```bash
grep '^TUNNEL_SECRET=' .env | sha256sum
```

Stimmen sie nicht, kommt kein Handshake zustande (im Log: „Warte auf Handshake mit dem Gegenüber …“).

### Geheimnis wechseln

Neues Geheimnis erzeugen, auf **beiden** Seiten eintragen und beide Container neu starten
(`docker compose up -d --force-recreate`). Die Schlüssel ändern sich dadurch automatisch mit.

## Einstellungen

**Alle Einstellungen stehen in der `.env`** der jeweiligen Seite – die `compose.yaml` muss nicht angepasst werden.
Die Vorlagen `home/einstellungen.beispiel` und `vps/einstellungen.beispiel` enthalten jede Einstellung mit
Erklärung; nicht gesetzte Werte nehmen die Vorgabe aus der `compose.yaml`. Fest ist nur `ROLE`
(welche Seite die Datei ist).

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
| `CGN64_INTERFACE` | beide | Name des Tunnel-Interfaces (Standard `cgn64`) |
| `CGN64_DATA` | beide | Ordner für Paket-Cache (und am VPS den Status) – Homelab: `.`, VPS: `/docker/cgn64` |

TCP-Port 22 und der Tunnel-Port selbst werden nie weitergeleitet.

## Sicherheit

- Die `.env`-Dateien enthalten das Geheimnis – **nie veröffentlichen** (sind per `.gitignore` ausgeschlossen).
- Wer `TUNNEL_SECRET` kennt, kann sich als Gegenstelle ausgeben. Lang und zufällig wählen.

## Lizenz

MIT – siehe [LICENSE](LICENSE).
