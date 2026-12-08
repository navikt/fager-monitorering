# fager-monitorering

Alerts for team Fager, skrevet som `PrometheusRule` og deployet til Nais med GitHub Actions.

Alertene lå tidligere i Grafana. To ganger sluttet de å varsle fordi Grafana endret datasourcen
de pekte på, se
[postmortem for tilsagnsbrev-consumeren](https://github.com/navikt/ekspertbistand/blob/main/postmortem/2026-10-01-tilsagnsbrev-consumer.md).
En `PrometheusRule` evaluerer PromQL direkte i Mimir og er ikke knyttet til en datasource i Grafana.

## Struktur

```
<repo>/alerts-prod-gcp.yaml   alerts for appene i <repo>, deployes til prod-gcp
<repo>/alerts-dev-gcp.yaml    alerts for appene i <repo>, deployes til dev-gcp
felles/alerts-prod-gcp.yaml   regler for hele namespacet (OOMKilled, CrashLoopBackOff, ingress, BFF)
```

Mappene heter det samme som repoet appen ligger i. Et repo uten alerts har ingen mappe.

Filnavnet er `<type>-<cluster>.yaml`. `alerts` er den eneste typen i dag. Metrikker og dashboards
kan få egne filer i samme mappe senere. Clusteret i filnavnet bestemmer hvor fila deployes.

Hver fil er én `PrometheusRule` som heter `<mappe>-alerts`, med én gruppe med samme navn.

## Legg til en alert

1. Finn mappa for repoet appen ligger i. Finnes den ikke, lag den.
2. Test uttrykket i [Grafana Explore](https://grafana.nav.cloud.nais.io/explore) mot Mimir. Sjekk
   at det gir et resultat i dag. Et uttrykk som aldri gir resultat, fyrer aldri.
3. Legg regelen i `alerts-<cluster>.yaml`. Lag fila fra malen under hvis den ikke finnes. Hver
   selektor i uttrykket må ha `k8s_cluster_name` (se under).
4. Bruker regelen en metrikk som appen selv eksponerer, legg til en `MetrikkMangler`-regel for den
   (se under).
5. Åpne en PR. Workflowen sjekker syntaksen. Merge til `main` deployer.

Mal for en ny fil:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: <mappe>-alerts
  namespace: fager
  labels:
    team: fager
spec:
  groups:
    - name: <mappe>-alerts
      rules:
        - alert: NavnPaAlerten
          expr: |
            min_metrikk{k8s_cluster_name="prod", app="min-app"} > 100
          for: 5m
          labels:
            namespace: fager
            severity: critical
          annotations:
            summary: "Hva som har skjedd, gjerne med {{ $labels.app }}"
```

`labels.namespace` og `labels.severity` er påkrevd. Alertmanager bruker `namespace` til å finne
Slack-kanalen. `severity` er `critical`, `warning` eller `info`.

Disse annotasjonene vises i Slack-meldingen. Bare `summary` er påkrevd:

| Annotasjon | Innhold |
|---|---|
| `summary` | Hva som har skjedd |
| `consequence` | Hva det betyr for brukerne eller systemet |
| `action` | Hva den som får varselet, skal gjøre |
| `runbook_url` | Lenke til en runbook |
| `dashboard_url` | Lenke til dashboard eller logger |

### Filtrer på cluster

Mimir har data fra alle cluster i samme tenant. En regel uten filter ser både dev og prod. Da
summerer `sum()` begge clusterne, og `absent()` fyrer ikke når metrikken mangler i prod så lenge
den finnes i dev. Bruk `k8s_cluster_name="prod"` i `alerts-prod-gcp.yaml` og
`k8s_cluster_name="dev"` i `alerts-dev-gcp.yaml`, på hver selektor.

### Namespace

Alle regler ligger i namespacet `fager`, også de for permittering. Uttrykket kan likevel spørre mot
et annet namespace, for eksempel `namespace="permittering-og-nedbemanning"`. Labels fra uttrykket
kan brukes som `{{ $labels.<navn> }}` i annotasjonene. `namespace: fager` på regelen bestemmer hvor
varselet sendes, men `{{ $labels.namespace }}` i teksten viser fortsatt namespacet fra uttrykket.

## Når en metrikk forsvinner

En regel fyrer bare når uttrykket gir et resultat. Slutter appen å eksponere metrikken, for
eksempel etter en rename, blir resultatet tomt og regelen fyrer aldri. Det var dette som skjedde i
postmortemen.

Derfor har hver mappe en `MetrikkMangler`-regel per metrikk som appen eksponerer:

```yaml
        - alert: MetrikkMangler
          expr: absent(saker_hentet_total{k8s_cluster_name="prod"})
          for: 30m
          labels:
            namespace: fager
            severity: warning
            metrikk: saker_hentet_total
          annotations:
            summary: "Metrikken saker_hentet_total finnes ikke i prod-gcp. IngenSakerHentet kan ikke fyre."
```

Labelen `metrikk` må være med. Uten den har alle `MetrikkMangler`-reglene like labels, og
Alertmanager slår dem sammen til ett varsel.

Ta bare med metrikker som alltid finnes, som gauges og tellere som registreres ved oppstart. En
feilteller som først dukker opp ved første feil, vil gi `MetrikkMangler` hele tiden.
Plattformmetrikker som `kube_*` og `haproxy_*` trenger ingen `MetrikkMangler`. Det gjelder også
spanmetrics (`traces_spanmetrics_*`), som bare finnes når appen får trafikk.

## Ingress

Nais bruker HAProxy som ingress-controller. `haproxy_backend_http_responses_total` har labelen
`proxy="<namespace>_svc_<service>_<port>"`, for eksempel `fager_svc_min-side-arbeidsgiver_http`.
`code` er bare statusklassen (`2xx`, `4xx`, `5xx`), så du kan ikke skille ut 401 eller 499.

Vi har derfor ingen 4xx-alert på ingress. 401 fra Wonderwall og 404 på stier som skannere prøver,
ga falske alarmer. Vi følger med på klientfeil via `BffHttpFeil`, feilrate fra spanmetrics og
frontend-alertene i Grafana.

## Deploy

[Workflowen](.github/workflows/deploy.yaml) kjører når en `*/alerts-*-gcp.yaml` endres:

- På PR kjører den `promtool check rules` på alle filene.
- På `main` deployer den alle `*/alerts-dev-gcp.yaml` til `dev-gcp` og alle
  `*/alerts-prod-gcp.yaml` til `prod-gcp`.

Repoet må være autorisert for deploy under *Repositories* for team `fager` i
[Nais Console](https://console.nav.cloud.nais.io/team/fager).

Etter deploy finner du reglene under *Alerts* for team `fager` i Nais Console, og i Alertmanager
for [prod-gcp](https://alertmanager.prod-gcp.nav.cloud.nais.io/) og
[dev-gcp](https://alertmanager.dev-gcp.nav.cloud.nais.io/).

Du kan teste lokalt med `promtool`:

```sh
yq '.spec' felles/alerts-prod-gcp.yaml > /tmp/felles.yaml
promtool check rules /tmp/felles.yaml
```

## Fjern en alert

Fjern regelen fra fila og merge. Ressursen i clusteret erstattes ved neste deploy.

Sletter du hele fila, blir `PrometheusRule` liggende i clusteret, fordi Nais deploy ikke fjerner
ressurser. Slett den for hånd:

```sh
kubectl delete prometheusrule <mappe>-alerts -n fager --context prod-gcp
```

## Hvor varslene havner

Alertmanager sender varslene til Slack-kanalen team `fager` har satt opp under *Settings* i
[Nais Console](https://console.nav.cloud.nais.io/team/fager).

## Alerts som fortsatt ligger i Grafana

Nais har ikke dokumentert Loki-regler som kode. Disse to ligger derfor fortsatt i Grafana, i mappa
`fager`:

- «Frontend errors» varsler om feil og exceptions som Faro rapporterer fra frontendene.
- «log errors» varsler om logglinjer med nivå `ERROR` i `fager` og `permittering-og-nedbemanning`,
  med feilmeldingen.

`LoggFeil` i `felles/` varsler om de samme feilene ut fra `logback_events_total`, i både prod og
dev. Den sier hvilken app som logget feil, men ikke hva feilen var.

## Lenker

- [Nais: Prometheus alerts](https://doc.nais.io/observability/alerting/how-to/prometheus-basic/)
- [Nais: `PrometheusRule`-referanse](https://doc.nais.io/observability/alerting/reference/prometheusrule/)
- [Prometheus: alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)
- [PromQL](https://prometheus.io/docs/prometheus/latest/querying/basics/)
