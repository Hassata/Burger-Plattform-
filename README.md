# Architektur: Bürger-Service-Plattform (POC)

## Projektziel: Bürger-Service-Plattform (POC)

Dies ist ein Proof-of-Concept (POC) für eine Open Source-Plattform, die speziell entwickelt wurde, um die Anforderungen der kommunalen IT in Deutschland zu erfüllen. Der Fokus liegt auf drei Kernbereichen: zentrales Identity Management, sichere Datenbereitstellung und die Erstellung einer umfassenden Betriebsdokumentation (Betriebshandbuch). Diese interaktive Anwendung führt Sie durch die gewählte Architektur, die verwendeten Technologien und den Implementierungsplan.

## Interaktive Architektur-Übersicht

Die Plattform basiert auf einem Kubernetes-Cluster. Das folgende Diagramm zeigt die Hauptkomponenten des Technologiestacks.

| Komponente | Technologie | Zweck |
| --- | --- | --- |
| 📦 Orchestrierung | Kubernetes (K3s) | Zentrale Container-Plattform. Zeigt die Beherrschung von Kubernetes und Rancher-ähnlichen Umgebungen. Dient als Basis für alle laufenden Dienste und automatisiert Skalierung und Rollouts. |
| 🔑 Identität | KeyCloak | Direkte Belegung des geforderten Skills. Implementiert Single Sign-On (SSO) und OIDC für die gesamte Plattform, um Benutzer zentral zu verwalten und zu authentifizieren. |
| ☁️ Kollaboration | NextCloud | Direkte Belegung des geforderten Skills. Repräsentiert eine gängige kollaborative Anwendung (z.B. für die interne Verwaltung oder als Bürger-Portal) und wird via SSO an KeyCloak angebunden. |
| 🗃️ Datenbank | PostgreSQL | Direkte Belegung des geforderten Skills. Dient als persistenter Speicher für KeyCloak und NextCloud und zeigt den Betrieb von Datenbank-Clustern in Containern. |
| 📊 OpenData | Nginx | Bereitstellung eines Endpunkts zur Simulation einer OpenData-Schnittstelle. Liefert statische JSON- oder CSV-Dateien aus, um den Anwendungsfall 'Offene Daten' zu demonstrieren. |
| ⚙️ Automatisierung | Terraform & Helm | IaC-Belegung der Infrastruktur (Terraform) und Paketmanagement für Anwendungen (Helm). Dient der automatisierten, wiederholbaren Bereitstellung von KeyCloak und NextCloud. |
| 📈 Monitoring | Prometheus & Grafana | Direkte Belegung des Skills. Aufbau einer zentralen Überwachung für die Container-Umgebung, um die Systemgesundheit und Performance der Dienste (KeyCloak, NextCloud etc.) sicherzustellen. |

## Implementierungs-Phasen (Projekt-Backlog)

Der Aufbau des POC ist in drei logische Phasen unterteilt: Infrastruktur, Dienste und Betrieb.

### Phase 1: Infrastruktur-Provisionierung (Terraform)
* **Repository Setup:** Erstellung eines Git-Repositorys (z.B. GitLab) für das IaC.
* **Cluster Deployment (Simuliert):** Definieren einer Basis-Infrastruktur mit Terraform (z.B. lokale VMs für K3s oder ein minimales GKE-Cluster).
* **Grundlegende Dienste:** Deployment von Ingress Controller und Persistent Volumes für Zustand behaftete Anwendungen.

### Phase 2: Open Source Dienste (Helm & Konfiguration)
* **Datenbank-Deployment:** Bereitstellung eines PostgreSQL-Clusters (ggf. mit einem Operator) zur Nutzung durch KeyCloak und NextCloud.
* **KeyCloak-Deployment:** Installation von KeyCloak über das offizielle Helm Chart. Konfiguration des Realms und der Initialbenutzer.
* **NextCloud-Deployment:** Installation von NextCloud über das offizielle Helm Chart.
* **SSO-Integration:** Konfiguration des OIDC-Clients in KeyCloak und der entsprechenden SSO-Einstellungen in NextCloud, um die KeyCloak-Identitäten zu nutzen.

### Phase 3: Betrieb & Dokumentation
* **Monitoring-Integration:** Deployment des Prometheus-Stacks und Konfiguration eines Grafana-Dashboards, das KeyCloak-Metriken (Health Checks, Latenz) erfasst.
* **OpenData-Schnittstelle:** Deployment eines Nginx-Containers, der statische (simulierte) Datendateien (z.B. JSON von fiktiven Bürgerämtern) bereitstellt und den Zugriff über das Ingress freischaltet.
* **DR-Konzept (Dokumentation):** Erstellung eines Dokuments, das den Backup-Restore-Prozess der KeyCloak- und PostgreSQL-Datenbanken beschreibt (z.B. manuelle Schritte oder mittels Velero/Patroni Operator).

## Betriebskonzepte & Monitoring
Ein Kernziel des POC ist die Definition von Betriebsabläufen. Dies umfasst das Monitoring der Dienste, ein Disaster Recovery-Konzept und die Bereitstellung von offenen Daten.

### Monitoring (Prometheus/Grafana)
Die zentrale Überwachung erfolgt über Prometheus und Grafana. Alle Komponenten (KeyCloak, Nginx, Kubernetes-API) werden so konfiguriert, dass sie Metriken bereitstellen.

### Dokumentation & Daten
#### DR-Konzept (Betriebshandbuch)
Ein zentrales Artefakt dieses POC ist ein Dokument, das den **Backup-Restore-Prozess** für die zustandsbehafteten Dienste (KeyCloak und PostgreSQL) beschreibt. Dies dient als Beleg für die Erstellung von Betriebsdokumentationen und nutzt Tools wie Velero oder datenbankspezifische Operatoren (z.B. Patroni).

#### OpenData-Schnittstelle (Nginx)
Um die Anforderung "OpenData" zu erfüllen, wird ein Nginx-Container bereitgestellt. Dieser liefert statische, simulierte Datendateien (z.B. JSON-Dateien von fiktiven Bürgerämtern) über einen definierten Ingress-Endpunkt aus und macht sie öffentlich zugänglich.
