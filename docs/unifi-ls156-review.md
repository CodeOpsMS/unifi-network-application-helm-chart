# LinuxServer ls156 / Chart 1.0.6: Imageprüfung

Stand: 29. November 2026. Das neueste [LinuxServer-Release](https://github.com/linuxserver/docker-unifi-network-application/releases/tag/10.6.109-ls156)
ist **10.6.109-ls156**, veröffentlicht am 25.11.2026. Chart **1.0.6** aktualisiert
das bisherige Image **10.6.109-ls154**. Die UniFi-Anwendung bleibt bei **10.6.109**;
`appVersion` bleibt deshalb unverändert.

## Image und Kompatibilität

Der [Quellvergleich ls154 bis ls156](https://github.com/linuxserver/docker-unifi-network-application/compare/10.6.109-ls154...10.6.109-ls156)
enthält zwei Commits, die ausschließlich `package_versions.txt` verändern.
Beide Dockerfiles, `readme-vars.yml`, die Build-Pipeline und sämtliche Dateien
unter `root/` einschließlich der Startskripte sind unverändert.

Die direkte Registry-Abfrage ergab für `latest` und `10.6.109-ls156` denselben
Index. Die Digests des Index, der Plattformmanifeste und der Konfigurationsblobs
wurden aus den empfangenen Bytes berechnet und gegen ihre Referenzen geprüft.
Die Image-Labels nennen Quellrevision `59f1f78a33ae25362083101f4251a48a16f6be02`
und Buildzeit `2026-11-25T01:28:33+00:00`.

| Manifest | SHA256-Digest |
| --- | --- |
| Index | `sha256:31d2bc6f7df15fd737d7995e3907bf24e106e8b55deae22ad7bdea183c9b2e8b` |
| Linux/amd64 | `sha256:90536adfdd0394927c94ac58d35599d671edd969b287ec30f84e6a34632d503b` |
| Linux/arm64 | `sha256:e2c32c72be231d6739eab924f5a29b941f1a5ac3dbec033f8c5cb839deb35ff8` |

Auf AMD64 und ARM64 ist die OCI-Container-Konfiguration abgesehen von den
Image-Labels identisch zu ls154. Entrypoint `/init`, Arbeitsverzeichnis,
Umgebungsvariablen, Volume `/config` und deklarierte Ports bleiben gleich.
Der Chart behält deshalb seine Values, Templates, externe MongoDB-Anbindung,
PUID/PGID, Java-Heap-Vorgaben, Probes und Speicherverwaltung bei.

## Paket- und Sicherheitsänderungen

Die [Upstream-Paketliste](https://github.com/linuxserver/docker-unifi-network-application/blob/10.6.109-ls156/package_versions.txt)
enthält folgende Änderungen gegenüber ls154:

| Paket | ls154 | ls156 |
| --- | --- | --- |
| `apt`, `apt-utils`, `libapt-pkg7.0` | `3.2.0` | `3.2.1ubuntu0.1` |
| `base-files` | `14ubuntu6.2` | `14ubuntu6.3` |
| `jrt-fs` | `25.0.5.0.3` | `25.0.5.1` |
| `libc-bin`, `libc-gconv-modules-extra`, `libc6`, `locales` | `2.43-2ubuntu2.4` | `2.43-2ubuntu2.7` |
| `openjdk-25-jre-headless` | `25.0.5.0.3+1-1~26.04.1` | `25.0.5.1+2-1~26.04.1` |
| `perl-base` | `5.40.1-7ubuntu0.3` | `5.40.1-7ubuntu0.4` |

Die neuen OpenJDK-, glibc- und APT-Versionen entsprechen den korrigierten Versionen
für Ubuntu 26.04 in [USN-9157-1](https://ubuntu.com/security/notices/USN-9157-1),
[USN-9065-1](https://ubuntu.com/security/notices/USN-9065-1) und
[USN-8996-1](https://ubuntu.com/security/notices/USN-8996-1).
`artifacthub.io/containsSecurityUpdates` bleibt daher `true`; die Änderungsnotizen
beziehen sich auf diese neuen Pakete. Die Updates von `perl-base` und `base-files`
sind ebenfalls in der Paketliste enthalten. Diese Zuordnung ersetzt keinen
vollständigen Schwachstellenscan. Die UniFi-Anwendung und MongoDB-Anbindung ändern
sich nicht.

## Prüfung und Veröffentlichung

Values, Artifact-Hub-Metadaten und erwartete Runtime-Digests sind auf ls156
abgestimmt. Die bestehende Versionsprüfung bleibt bei **10.6.109**. Frühere
Runtime-Berichte für ls154 werden nicht als Nachweis für dieses Update verwendet.

```sh
make bootstrap
make validate
source .tools/env.sh
python3 scripts/release-automation.py package
```

Das statisch geprüfte Archiv liegt unter
`build/release-input/unifi-network-application-1.0.6.tgz`. Der **Lint and test**-
Workflow kann den sauberen PR-Commit mit `integration=true` zusätzlich in einem
kurzlebigen kind-Cluster prüfen. Die Ergebnisse und das genaue Archiv stehen
in dessen CI-Artefakten; diese Dokumentation nimmt das Ergebnis nicht vorweg.

Nach dem Merge nach `main` testet die vorhandene Release-Pipeline den endgültigen
Commit und veröffentlicht genau dessen geprüftes Archiv als GitHub Release,
auf GitHub Pages und in GHCR. Bis dahin bleibt **1.0.5** die veröffentlichte
Chart-Version. Eine frische Testinstallation zertifiziert keine Migration eines
bestehenden Controllers oder Geräteadoption.

Siehe [Release-Verfahren](../CONTRIBUTING.md#release-procedure) und
[Upgrade-Hinweise](OPERATIONS.de.md#upgrade-auf-chart-106--linuxserver-ls156).
