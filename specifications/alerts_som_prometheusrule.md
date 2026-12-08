# Alerts som PrometheusRule i fager-monitorering

Trello: https://trello.com/c/VBAPFZPH/619-flytte-alerts-ut-av-grafana-og-inn-i-prometheusrule
Kort-ID: `6abf88a2a64e5a316c8c229b`

## Mål

Alle alerts teamet har i Grafana i dag, flyttes til `PrometheusRule`-ressurser i dette repoet. En
`PrometheusRule` evaluerer PromQL direkte i Mimir og sender til Alertmanager. Den er ikke knyttet
til en datasource i Grafana, så en endring der kan ikke lenger slå av varslingen vår.

Repoet har én mappe per aktivt repo i teamet. Hver mappe har sine alerts som `PrometheusRule`.
En GitHub Actions-workflow deployer til `dev-gcp` og `prod-gcp` når noe endres på `main`.

## Bakgrunn

Teamet har to ganger mistet varsling fordi Grafana endret datasourcen alertene pekte på. Den siste
gangen er beskrevet i
[postmortem for tilsagnsbrev-consumeren](https://github.com/navikt/ekspertbistand/blob/main/postmortem/2026-10-01-tilsagnsbrev-consumer.md).
Nais anbefalte i Slack (sitert på kortet) å legge alerts som `PrometheusRule` og å fange opp
metrikker som forsvinner med `absent()`.

`alerts_export.yml` er en eksport av alle Grafana-alertene våre. Den har 31 regler i én gruppe
(`folder: fager`, intervall 5m):

- 26 regler leser Prometheus i `prod-gcp` (datasource `000000021`).
- 1 regel leser Prometheus i `dev-gcp` (datasource `000000020`).
- 2 regler leser Loki (datasource `PEA2100DC89AE9FE2`): «Frontend errors» og «log errors».
- 2 regler leser spanmetrics fra Nais APM (datasource `PA58DA793C7250F1B`): «Error rate above 5%» for
  `ekspertbistand-frontend` og `min-side-arbeidsgiver`.
- «SQL-spørringer 99% alert» ligger inne to ganger, med likt innhold.
- «pod restarts» er satt på pause (`isPaused: true`).
- «log errors (prometheus datasource)», «Missing new deployment» og de to APM-alertene lå i
  papirkurven i Grafana, og kom med i en ny eksport.
- Nesten alle har `noDataState: OK`. Forsvinner metrikken, går alerten til OK og ingen får vite
  det. Det er samme feilmodus som i postmortem. En PromQL-regel oppfører seg likt: et tomt resultat
  fyrer ikke.

Funn i eksporten som påvirker migreringen:

- Fire regler skriver namespacet feil: `permittering-og-nedbemmanning` i «OOMKilled» og
  «CrashLoopBackoff», `permittering-og-nedbemmaning` i «Deployments» og «BFF HTTP 4xx & 5xx».
  Namespacet heter `permittering-og-nedbemanning`. Disse fire har derfor aldri fyrt for
  permittering.
- `navikt/altinn-rettigheter-proxy` og `navikt/altinn-varsel-firewall` er arkivert. «Maskinporten-token»
  og «Suspekte kall siste døgn» gjelder disse appene, og ingressreglene har et ledd for
  `altinn-rettigheter-proxy` i namespacet `arbeidsgiver`.
- «Bruker-api rapportert altinn-feil» sier «Mer enn 5 % av kallene» i summary, men sjekker
  `antall kall > 100` og `antall feil > 5`. Spørringen heter `ProsentFeil`, men er et antall.
- Flere summaries bruker `{{group}}` og `{{service}}` uten `$labels.`. De blir ikke fylt inn.
- «Jobbkø for ekstern varsling» har en spørring `B` som betingelsen ikke bruker.
- «økning saker hentet» bruker `$__rate_interval`, som bare finnes i Grafana.

Nais-dokumentasjonen ([basic](https://doc.nais.io/observability/alerting/how-to/prometheus-basic/),
[referanse](https://doc.nais.io/observability/alerting/reference/prometheusrule/)) sier:

- `PrometheusRule` legges i teamets namespace med `metadata.labels.team`.
- Hver regel må ha `labels.namespace` og `labels.severity` (`critical`, `warning` eller `info`).
- Alertmanager sender til Slack-kanalen teamet har satt i Nais Console, ut fra `labels.namespace`.
- `summary`, `consequence`, `action`, `runbook_url` og `dashboard_url` vises i Slack-meldingen.

Nais dokumenterer ikke Loki-regler som kode. Loki-alertene kan derfor ikke flyttes på samme måte.

## Beslutninger

| Kilde | Beslutning |
|-------|------------|
| Nais, Slack (sitert på kortet) | Legg alerts som `PrometheusRule`. Fang opp metrikker som forsvinner med `absent()`, i spørringen eller som egen alert. |
| Ken, 2026-12-03 (kort 619) | Nytt repo `fager-monitorering`. Alle alerts flyttes hit nå, metrikker på sikt hvis de kan deployes som kode. |
| Ken, 2026-12-03 (kort 619) | Strukturen speiler de aktive repoene i [teamet](https://github.com/orgs/navikt/teams/fager/repositories): én mappe per repo. |
| Ken, 2026-12-03 (kort 619) | Hver mappe har sine alerts som `PrometheusRule` etter Nais-dokumentasjonen. |
| Ken, 2026-12-03 (kort 619) | En workflow deployer automatisk ved endringer på `main`. |
| Ken, 2026-12-03 (denne økta) | Alle alerts vi har i dag, ligger i `alerts_export.yml`. Den er kilden for migreringen. |
| Ken, 2026-12-03 (review av spec) | Filnavnet skal si at fila inneholder alerts. Repoet får på sikt kode for metrikker og dashboards. |
| Ken, 2026-12-03 (review av spec) | Repoet skal ha en god README. |
| Ken, 2026-12-03 (review av spec) | Når alertene er deployet, går vi gjennom Grafana: migrerte alerts settes på pause, og alerts som ikke er i bruk, slettes. |

### Valg i spec-en

Disse er mine forslag og må bekreftes i review.

- **Filnavn `<type>-<cluster>.yaml`.** Alerts ligger i `<repo>/alerts-prod-gcp.yaml` og
  `<repo>/alerts-dev-gcp.yaml`. Prefikset sier hva fila inneholder, så metrikker og dashboards kan
  få egne filer i samme mappe senere. Suffikset bestemmer clusteret, så workflowen trenger ingen
  egen konfigurasjon. Hver fil er én `PrometheusRule` med `metadata.name: <repo>-alerts` og én
  gruppe med samme navn. Suffikset `-alerts` holder navnet ledig for andre ressurser fra samme
  mappe.
- **Mappen `felles/` for regler som gjelder hele namespacet.** OOMKilled, CrashLoopBackOff,
  replicas, ingress og BFF-feil gjelder alle appene i `fager`. De hører ikke til ett repo.
  Forkastet: å kopiere dem inn i hver mappe med `app`-filter. Da må vi huske å legge dem til for
  hver nye app, og en ny app uten mappe står uten varsling.
- **Alle regler deployes til namespacet `fager` med `labels.namespace: fager`.** Da går alt til
  samme Slack-kanal som før. Regler for permittering spør likevel mot
  `namespace="permittering-og-nedbemanning"` i PromQL.
- **Skrivefeilene i namespace rettes.** De fire reglene får `permittering-og-nedbemanning`. Det
  endrer oppførselen: reglene kan nå fyre for permittering, noe de ikke har gjort før.
- **Ingressreglene deles per namespace.** Leddet for `fager` går i `felles/`, leddet for
  `permittering` går i `permittering/`. Leddet for `arbeidsgiver` flyttes ikke, fordi appen ikke
  kjører lenger.
- **Ingen regler for arkiverte repoer.** «Maskinporten-token», «Suspekte kall siste døgn» og
  ingressleddet for `altinn-rettigheter-proxy` flyttes ikke. Strukturen skal speile aktive repoer.
  Ingen av appene kjører, og teamet håndterer ikke lenger Maskinporten-token selv.
- **«pod restarts» flyttes ikke.** Den er satt på pause, og OOMKilled og CrashLoopBackOff dekker
  restarter som betyr noe.
- **Duplikatet av «SQL-spørringer 99% alert» blir én regel.**
- **`absent()` som egen regel per mappe.** Hver mappe får `MetrikkMangler` med `severity: warning`
  og `for: 30m`, én `absent()` per app-metrikk reglene i mappa bruker. Den fyrer når en app slutter
  å eksponere en metrikk, for eksempel etter en rename eller en endring i scrape. Vi tar bare med
  metrikker appen alltid eksponerer (gauges og totaltellere), ikke feiltellere som først dukker opp
  ved første feil. Plattformmetrikker (`kube_*`, `nginx_*`) får ingen `absent()`.
  Forkastet: `or on() vector(0)` i hver regel. Det skjuler forskjellen på «ingen trafikk» og
  «ingen metrikk», og gir alerter med feil tekst.
- **PromQL i stedet for Grafana-uttrykk.** `reduce`, `threshold`, `math` og `classic_conditions`
  blir én PromQL-sammenligning. `for` beholdes som i Grafana. Grafana reduserte over et vindu
  (`relativeTimeRange`). PromQL ser på siste verdi, og `for` dekker vinduet. Der Grafana-terskelen
  overstyrer en terskel i spørringen (SQL: `> 0.1`, så `> 2.5`), beholder vi den som faktisk gjelder.
- **Alertnavn i CamelCase på norsk**, som Nais anbefaler formen. `summary` beholdes, men
  `{{group}}` og `{{service}}` rettes til `{{ $labels.group }}` og `{{ $labels.service }}`.
  Lange beskrivelser flyttes til `action` der de forteller hva man skal gjøre.
- **Migrerte alerts settes på pause i Grafana, ikke slettet.** Pause er lett å oppheve hvis en
  `PrometheusRule` viser seg å ikke virke. Vi lever med doble varsler i den korte perioden begge
  er aktive. Forkastet: å pause alt i Grafana før deploy. Da står vi uten varsling til workflowen
  har kjørt.
- **Alerts som ikke er i bruk, slettes i Grafana.** Det gjelder duplikatet av «SQL-spørringer 99%
  alert», «pod restarts» og alertene for arkiverte apper (se avklaring 2). Vi sletter dem i
  stedet for å pause dem, så det ikke ligger pausede alerts igjen som ingen vet om skal brukes.
- **`alerts_export.yml` slettes når migreringen er ferdig.** De pausede alertene ligger i Grafana,
  og Git-historikken har fila.

## Avgrensning

Ikke i denne spec-en:

- Loki-alertene «Frontend errors» og «log errors». De blir i Grafana med samme risiko som i dag.
  Nais har ikke dokumentert Loki-regler som kode. De må få et eget kort.
- Dashboards og metrikker i Grafana. Kortet nevner dem «på sikt».
- Nye alerts eller nye terskler. Vi flytter det som finnes, og retter bare feilene listet under
  *Bakgrunn*.
- `AlertmanagerConfig` med egen Slack-formatering eller egen kanal. Vi bruker Nais sin standard.
- Alerts i de enkelte app-repoene (`.nais/alerts.yaml`). Ingen av dem har det i dag.

## Tilnærming

### 1. Mappestruktur

```
fager-monitorering/
├── arbeidsgiver-notifikasjon-produsent-api/
│   ├── alerts-prod-gcp.yaml
│   └── alerts-dev-gcp.yaml
├── min-side-arbeidsgiver/
│   └── alerts-prod-gcp.yaml
├── min-side-arbeidsgiver-api/
│   └── alerts-prod-gcp.yaml
├── permitteringsskjema-api/
│   └── alerts-prod-gcp.yaml
├── permittering/
│   └── alerts-prod-gcp.yaml
├── ekspertbistand/
│   └── alerts-prod-gcp.yaml
├── felles/
│   └── alerts-prod-gcp.yaml
└── .github/workflows/deploy.yaml
```

Repoer uten alerts får ingen mappe før de trenger en. Hver fil følger malen fra Nais:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: <repo>-alerts
  namespace: fager
  labels:
    team: fager
spec:
  groups:
    - name: <repo>-alerts
      rules:
        - alert: <Navn>
          expr: <PromQL>
          for: <varighet>
          labels:
            namespace: fager
            severity: critical
          annotations:
            summary: <tekst>
```

### 2. Regler per mappe

App-til-repo er funnet med kodesøk i `navikt` (nais-manifest og metrikknavn).

| Grafana-tittel | Mappe | Cluster | Alert | Merknad |
|---|---|---|---|---|
| SQL-spørringer 99% alert (2 stk.) | `arbeidsgiver-notifikasjon-produsent-api` | prod | `TregSqlSporring` | Duplikat fjernet. `> 2.5`, `for: 30m` |
| Bruker-api rapportert altinn-feil i graphql (5min) | `arbeidsgiver-notifikasjon-produsent-api` | prod | `AltinnFeilIBrukerApi` | Dagens logikk beholdes (avklaring 3) |
| Retries per partition | `arbeidsgiver-notifikasjon-produsent-api` | prod | `KafkaRetriesPerPartisjon` | `> 2`, `for: 20m` |
| Consumer lag alert (`fager.notifikasjon`) | `arbeidsgiver-notifikasjon-produsent-api` | prod | `ConsumerLagNotifikasjon` | `> 1000`, `for: 1h` |
| Consumer lag nærmesteleder | `arbeidsgiver-notifikasjon-produsent-api` | prod | `ConsumerLagNarmesteleder` | `> 100`, `for: 1h` |
| Emergency break | `arbeidsgiver-notifikasjon-produsent-api` | prod | `EmergencyBrakeEksternVarsling` | Beskrivelsen blir `action` |
| Jobbkø for ekstern varsling er stor og tømmes for sakte | `arbeidsgiver-notifikasjon-produsent-api` | prod | `JobbkoEksternVarslingTommesSakte` | `$D > 1000 && $E > -0.01` blir `and on(namespace, app)`. Ubrukt `B` fjernet |
| økning saker hentet | `arbeidsgiver-notifikasjon-produsent-api` | prod | `IngenSakerHentet` | `$__rate_interval` blir `5m`. `for: 2d` |
| økning notifikasjoner hentet | `arbeidsgiver-notifikasjon-produsent-api` | prod | `IngenNotifikasjonerHentet` | `for: 2d` |
| Consumer lag dev alert | `arbeidsgiver-notifikasjon-produsent-api` | dev | `ConsumerLagNotifikasjon` | `severity: warning`, `> 100`, `for: 2h` |
| Consumer lag alert b9626c34-… (`min-side-arbeidsgiver-*`) | `min-side-arbeidsgiver-api` | prod | `ConsumerLagMinSideArbeidsgiver` | `> 100`, `for: 1h` |
| http requests, 4- og 500 feil | `min-side-arbeidsgiver` | prod | `HttpFeilMinSideArbeidsgiverApi` | Metrikken har `app="min-side-arbeidsgiver"`. Fra BFF-en (avklaring 4) |
| Journalføring av permitteringsmelding | `permitteringsskjema-api` | prod | `JournalforingPermitteringForsinket` | `> 14400` (4 timer) |
| HTTP 4xx / 5xx via ingress, ledd for `permittering` | `permittering` | prod | `Ingress5xxPermittering` | 4xx-alerten er fjernet, se «Kanttilfeller og feilmodus» |
| Consumer lag (`fager.ekspertbistand.*`) | `ekspertbistand` | prod | `ConsumerLagEkspertbistand` | `> 100`, `for: 5m`. Grafana hadde `noDataState: NoData`, så gruppa får `absent()` |
| HTTP 4xx / 5xx via ingress, ledd for `fager` | `felles` | prod | `Ingress5xxFager` | 4xx-alerten er fjernet, se «Kanttilfeller og feilmodus» |
| OOMKilled | `felles` | prod | `OOMKilled` | Namespace rettet. Per app, ikke per pod: fyrer ved minst 2 restarter på 6 timer i pods som er OOMKilled og fortsatt kjører. Resolves når podene er byttet ut. `severity: warning` |
| CrashLoopBackoff | `felles` | prod | `CrashLoopBackOff` | Namespace rettet. `for: 15m` |
| Deployments | `felles` | prod | `IngenTilgjengeligeReplicas` | Namespace rettet |
| BFF HTTP 4xx & 5xx (utenom 401) | `felles` | prod | `BffHttpFeil` | Namespace rettet |
| logginslagg på error nivå, og log errors (prometheus datasource) | `felles` | prod | `LoggFeil` | `logback_events_total{level="error"}` per app i begge namespace, `> 0` over 5m. Erstatter alerten som bare gjaldt `min-side-arbeidsgiver-api` |
| Ny, tilsvarende log errors (prometheus datasource) | `felles` | dev | `LoggFeil` | Som i prod, men `severity: warning` |
| Missing new deployment | `felles` | prod | `ManglendeDeploy` | Siste ReplicaSet eldre enn 8 dager, `for: 15m`. `description` blir `action` og `dashboard_url` |
| Error rate above 5% – ekspertbistand-frontend | `ekspertbistand` | prod | `FeilrateEkspertbistandFrontend` | Spanmetrics, `> 0.05` og over 0,1 kall i sekundet, `for: 5m` |
| Error rate above 5% – min-side-arbeidsgiver | `min-side-arbeidsgiver` | prod | `FeilrateMinSideArbeidsgiver` | Spanmetrics, `> 0.05`, `for: 5m` |

Flyttes ikke: «pod restarts» (pause), «Frontend errors» og «log errors» (Loki), «Maskinporten-token»
og «Suspekte kall siste døgn» (arkiverte repoer).

### 3. `absent()`-regler

`MetrikkMangler` per mappe, med disse metrikkene:

| Mappe | Metrikker |
|---|---|
| `arbeidsgiver-notifikasjon-produsent-api` | `database_execution_seconds`, `graphql_bruker_altinn_success_total`, `kafka_consumer_retries_per_partition`, `processing_emergency_break`, `jobqueue_size`, `saker_hentet_total`, `notifikasjoner_hentet_total` |
| `felles` | `logback_events_total{namespace="fager"}`, i både prod og dev |
| `min-side-arbeidsgiver` | `http_request_duration_seconds_count{app="min-side-arbeidsgiver"}` |
| `permitteringsskjema-api` | `permitteringsskjema_journalforing_oldest_seconds` |
| `ekspertbistand` | `kafka_consumergroup_group_topic_sum_lag{group=~"fager\\.ekspertbistand\\..*"}` |

Hver `absent()` er en egen regel, så Slack-meldingen sier hvilken metrikk som mangler.

Spanmetrics (`traces_spanmetrics_calls_total`) får ingen `absent()`. Seriene for
`ekspertbistand-frontend` manglet i 71 % av 5-minuttersvinduene siste uke, fordi de bare finnes når
appen får trafikk.

### 4. Workflow

`.github/workflows/deploy.yaml`:

- Kjører på `push` til `main`, `pull_request` og `workflow_dispatch`. Path-filter på
  `*/alerts-*-gcp.yaml` og workflowfila. Andre filtyper (metrikker, dashboards) får egne steg når
  de kommer, så denne workflowen deployer bare alerts.
- Jobben `lint` kjører på alle triggere. Den henter `.spec` fra hver fil med `yq` og kjører
  `promtool check rules` fra et SHA-pinnet `prom/prometheus`-image. Syntaksfeil i PromQL stopper
  PR-en før merge.
- Jobbene `deploy-dev` og `deploy-prod` kjører bare på `main`, etter `lint`. Hver samler
  `*/alerts-dev-gcp.yaml` eller `*/alerts-prod-gcp.yaml` til en kommaseparert `RESOURCE` og kaller
  `nais/deploy/actions/deploy` med `CLUSTER`. Deploysteget hoppes over hvis clusteret ikke har filer.
- Toppnivå `permissions: contents: read`. Deployjobbene hever til `id-token: write`.
  `timeout-minutes` på alle jobber. Alle actions pinnes til SHA, som i ekspertbistand.

Forutsetning: Teamet må autorisere `navikt/fager-monitorering` for deploy i Nais Console
(team `fager`, Repositories). Uten det avviser deploy-actionen repoet.

### 5. Utfasing i Grafana

Når alle mappene er deployet, går vi gjennom Grafana-alertene én for én:

1. Sjekk at regelen finnes i Nais Console og i Alertmanager
   (`https://alertmanager.prod-gcp.nav.cloud.nais.io/` og tilsvarende for `dev-gcp`).
2. Sett Grafana-alerten på pause.
3. Slett Grafana-alerter som ikke er i bruk: duplikatet av «SQL-spørringer 99% alert»,
   «pod restarts», «Maskinporten-token» og «Suspekte kall siste døgn» (avklaring 2).
4. «Frontend errors» og «log errors» (Loki) står urørt og aktive.

Vi gjør dette for hånd i Grafana. Etterpå slettes `alerts_export.yml` i en egen commit.

### 6. README

`README.md` er inngangen for alle i teamet som skal legge til eller endre en alert. Den skal
kunne leses uten å kjenne denne spec-en. Innhold, i denne rekkefølgen:

- **Hva repoet er.** Én setning: alerts for team Fager som `PrometheusRule`, deployet til Nais.
  Kort om hvorfor de ikke ligger i Grafana (datasource-endringer slo av varslingen), med lenke til
  postmortem.
- **Struktur.** Én mappe per repo, `felles/` for namespace-brede regler, og filnavnet
  `<type>-<cluster>.yaml`. Si at `alerts-` er den eneste typen nå, og at metrikker og dashboards
  kan komme.
- **Legg til en alert.** Steg for steg: finn eller lag mappa, kopier malen, test uttrykket i
  Grafana Explore, åpne PR. Malen står i README-en med påkrevde felt (`namespace`, `severity`) og
  de valgfrie annotasjonene Nais viser i Slack (`summary`, `consequence`, `action`,
  `runbook_url`, `dashboard_url`).
- **`absent()`.** Når en ny regel bruker en app-metrikk, legg metrikken i `MetrikkMangler` i samme
  mappe. Forklar hvorfor med ett eksempel.
- **Deploy.** PR kjører lint, merge til `main` deployer. Lenker til workflowen, Nais Console og
  Alertmanager for `dev-gcp` og `prod-gcp`.
- **Fjerne en alert.** Fjern regelen fra fila. Fjernes hele fila, må `PrometheusRule` slettes med
  `kubectl delete prometheusrule <repo>-alerts -n fager`.
- **Hvor varslene havner.** Slack-kanalen team `fager` har i Nais Console.
- **Loki-alerter.** Ligger fortsatt i Grafana, og hvilke det er.
- **Lenker.** Nais-dokumentasjonen for `PrometheusRule` og PromQL.

README-en følger `klarsprak` og blir språkvasket før merge.

## Berørte filer

| Fil | Endring |
|-----|---------|
| `arbeidsgiver-notifikasjon-produsent-api/alerts-prod-gcp.yaml` | Ny |
| `arbeidsgiver-notifikasjon-produsent-api/alerts-dev-gcp.yaml` | Ny |
| `min-side-arbeidsgiver/alerts-prod-gcp.yaml` | Ny |
| `min-side-arbeidsgiver-api/alerts-prod-gcp.yaml` | Ny |
| `permitteringsskjema-api/alerts-prod-gcp.yaml` | Ny |
| `permittering/alerts-prod-gcp.yaml` | Ny |
| `ekspertbistand/alerts-prod-gcp.yaml` | Ny |
| `felles/alerts-prod-gcp.yaml` | Ny |
| `felles/alerts-dev-gcp.yaml` | Ny |
| `.github/workflows/deploy.yaml` | Ny: lint på PR, deploy til dev og prod på `main` |
| `README.md` | Skrives fra bunnen, se *README* under *Tilnærming* |
| `alerts_export.yml` | Ble committet som referanse, og er slettet etter at Grafana-alertene ble satt på pause |

## Kanttilfeller og feilmodus

- **Metrikken forsvinner.** Regelen gir tomt resultat og fyrer ikke. `MetrikkMangler` fyrer etter
  30 minutter. Dette er feilmodusen fra postmortem.
- **Plattformmetrikk har byttet navn.** Dette skjedde: `nginx_ingress_controller_requests` finnes
  ikke lenger i Mimir, fordi Nais har byttet til HAProxy. Ingressreglene bruker
  `haproxy_backend_http_responses_total`. Den har bare statusklasser, så 401 og 499 telles med i
  4xx. 4xx-alertene på ingress er derfor fjernet. En skanner ga 14 850 × 401 fra Wonderwall på
  permittering og 2 874 × 404 på ekspertbistand-frontend på ett døgn, og begge alertene fyrte.
- **Mimir har alle cluster i samme tenant.** Uten filter summerer reglene dev og prod, og
  `absent()` fyrer ikke når metrikken bare mangler i prod. Hver selektor filtrerer på
  `k8s_cluster_name`.
- **Spørring på tvers av namespace.** Reglene ligger i `fager`, men noen spør mot
  `permittering-og-nedbemanning`. Vi verifiserer i `prod-gcp` at regelen gir samme resultat i
  Console som i Explore. Begrenser Mimir spørringen til eget namespace, flyttes de reglene til
  namespacet `permittering-og-nedbemanning` (se avklaring 1).
- **Doble varsler i overgangen.** Mellom deploy og pause i Grafana kan samme hendelse varsle to
  ganger. Det er kortvarig og bedre enn ingen varsling.
- **En `PrometheusRule` virker ikke som forventet.** Vi opphever pausen på Grafana-alerten mens vi
  retter regelen. Derfor pauser vi i stedet for å slette migrerte alerts.
- **En fil slettes fra repoet.** Nais deploy fjerner ikke ressurser. `PrometheusRule` blir liggende
  i clusteret til noen kjører `kubectl delete prometheusrule <repo>-alerts -n fager`. README
  beskriver dette. Å fjerne en regel inne i en fil virker, fordi ressursen erstattes.
- **Ugyldig PromQL.** `lint` stopper PR-en. Kommer det likevel en feil til `main`, feiler deploy og
  de gamle reglene i clusteret står uendret.
- **Rettede namespace gir nye varsler.** OOMKilled, CrashLoopBackOff, replicas og BFF-feil dekker nå
  også permittering. Det kan komme varsler som aldri har kommet før. Det er riktig oppførsel.
- **OOMKilled var for følsom.** Den første versjonen fyrte på hver enkelt OOM per pod. Å øke `for`
  hjelper ikke, fordi restart-vinduet holder uttrykket sant en stund etter én OOM. Alle 21 OOM-ene
  de 30 dagene før 4. desember skjedde ved 96–99 % av minnegrensen. Det var appens egen grense,
  ikke press på noden. Regelen krever nå minst 2 restarter på 6 timer per app. Det ga 6 varsler på
  30 dager i stedet for 21.
- **Slack-kanal.** Grafana sendte til `#team-fager-alerts`. Alertmanager sender til kanalen i Nais
  Console. Er de forskjellige, havner varslene et annet sted (se avklaring 5).

## Avklaringer

1. Permittering-reglene ligger i `fager` og spør mot `permittering-og-nedbemanning`. Teamet styrer
   varslingen fra `fager`.
2. `altinn-rettigheter-proxy` og `altinn-varsel-firewall` kjører ikke. Teamet håndterer ikke
   lenger Maskinporten-token selv. «Maskinporten-token», «Suspekte kall» og ingressleddet for
   `arbeidsgiver` flyttes ikke, og slettes i Grafana.
3. «Bruker-api rapportert altinn-feil» beholder dagens logikk: over 5 feil og over 100 kall.
4. `http_request_duration_seconds_count` i «http requests, 4- og 500 feil» kommer fra BFF-en i
   `min-side-arbeidsgiver`.
5. Alle alerts går til `#team-fager-alerts`, både fra `prod-gcp` og `dev-gcp`.
6. «Valg i spec-en» er godtatt, også `felles/` og `severity: warning` på `absent()`-reglene.

## Ferdig når

- [x] Én mappe per repo med alerts, pluss `felles/`, med `PrometheusRule` i `alerts-<cluster>.yaml`
      etter Nais-malen
- [x] Alle regler i tabellen i *Regler per mappe* finnes, med `namespace` og `severity`
- [x] `MetrikkMangler` finnes i hver mappe med app-metrikker
- [x] Hvert uttrykk er testet mot Mimir og gir forventet resultat
- [x] `.github/workflows/deploy.yaml` linter på PR og deployer til `dev-gcp` og `prod-gcp` på `main`,
      med minimale `permissions`, `timeout-minutes` og SHA-pinnede actions
- [x] Repoet er autorisert for deploy i Nais Console, og første deploy er grønn
- [ ] Reglene vises i Nais Console og Alertmanager i begge cluster
- [x] De migrerte alertene er satt på pause i Grafana
- [ ] Grafana-alerter som ikke er i bruk, er slettet. Bare Loki-alertene er fortsatt aktive
- [x] `README.md` dekker alle punktene under *README*, og er språkvasket
- [x] `alerts_export.yml` er slettet
