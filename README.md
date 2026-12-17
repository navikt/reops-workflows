# reops-workflows

Felles GitHub Actions-workflows for applikasjonene til Team ResearchOps.

Repoet inneholder to typer workflows:

- **Flyter:** `release`, `refresh` og `rollback` dekker hele deployen, fra bygg eller tag til prod. Navn som slutter på `-dev-prod`, deployer til dev og prod. Navn uten, deployer bare til prod.
- **Byggeklosser:** `build` og `deploy` bygger og deployer ett image. Flytene bruker dem, og applikasjonene kan bruke dem direkte, for eksempel til deploy av brancher til test.

Hver applikasjon har egne, korte workflows som bestemmer når det bygges og deployes, kjører CI først og eier concurrency-gruppen.

Repoet må være offentlig. Offentlige repoer, som `innblikk-frontend`, kan bare bruke workflows fra offentlige repoer ([GitHub-dokumentasjon](https://docs.github.com/en/actions/reference/workflows-and-actions/reusing-workflow-configurations#access-to-reusable-workflows)). Ikke legg hemmeligheter her.

## Workflows

### `release.yaml` og `release-dev-prod.yaml`

Bygger commiten som startet workflowen og deployer imaget. Etter deploy til prod lages en [release-tag](#release-tagger) på commiten. Kalleren kjører CI før denne.

`release.yaml` deployer bare til prod. Bruk den når dev brukes til å teste brancher, slik at en merge ikke overskriver det som testes. `release-dev-prod.yaml` deployer det samme imaget til dev og så prod, så dev blir en sjekk før prod.

| Input           | Beskrivelse                                                 |
| --------------- | ----------------------------------------------------------- |
| `dev-manifest`  | Nais-manifest for `dev-gcp`. Bare i `release-dev-prod.yaml` |
| `prod-manifest` | Nais-manifest for `prod-gcp`                                |
| `runner`        | Runner for bygget. Standard er `ubuntu-latest`              |
| `build-args`    | Ekstra build-args, én per linje                             |

Kalleren må gi `contents: write`, `packages: read` og `id-token: write`.

### `refresh.yaml` og `refresh-dev-prod.yaml`

Bygger koden i den nyeste release-taggen på nytt uten lagcache og deployer den, slik at oppdaterte base-images og pakker kommer ut selv når ingen kode merges. Lager ingen ny tag. Finnes det ingen release-tag ennå, gjør den ingenting.

`refresh.yaml` deployer bare til prod. Bruk den når dev brukes til å teste brancher, slik at den nattlige kjøringen ikke overskriver det som testes. `refresh-dev-prod.yaml` deployer til dev og så prod.

| Input           | Beskrivelse                                                 |
| --------------- | ----------------------------------------------------------- |
| `dev-manifest`  | Nais-manifest for `dev-gcp`. Bare i `refresh-dev-prod.yaml` |
| `prod-manifest` | Nais-manifest for `prod-gcp`                                |
| `runner`        | Runner for bygget. Standard er `ubuntu-latest`              |
| `build-args`    | Ekstra build-args, én per linje                             |

Kalleren må gi `contents: read`, `packages: read` og `id-token: write`.

### `rollback.yaml` og `rollback-dev-prod.yaml`

Deployer imaget i en valgt release-tag på nytt. Etter deploy til prod lages en ny release-tag på samme commit, slik at nattlig refresh bygger koden det ble rullet tilbake til.

`rollback.yaml` deployer bare til prod. `rollback-dev-prod.yaml` deployer til dev og prod samtidig, så en feil i dev stopper ikke rollback av prod.

| Input           | Beskrivelse                                                  |
| --------------- | ------------------------------------------------------------ |
| `tag`           | Release-taggen det skal rulles tilbake til                   |
| `dev-manifest`  | Nais-manifest for `dev-gcp`. Bare i `rollback-dev-prod.yaml` |
| `prod-manifest` | Nais-manifest for `prod-gcp`                                 |

Kalleren må gi `contents: write` og `id-token: write`.

### `build.yaml`

Bygger et image med `nais/docker-build-push` og pusher det til Nais-registeret.

| Input        | Beskrivelse                                                                               |
| ------------ | ----------------------------------------------------------------------------------------- |
| `ref`        | Branch, tag eller commit som skal bygges. Standard er commiten som startet workflowen     |
| `push`       | Push imaget. Sett til `false` i CI for bare å sjekke at imaget bygger. Standard er `true` |
| `runner`     | Runner for bygget. Standard er `ubuntu-latest`                                            |
| `fresh`      | Bygg uten lagcache, slik at oppdaterte base-images og pakker kommer med                   |
| `build-args` | Ekstra build-args, én per linje. `GIT_SHA` settes automatisk                              |

Outputs: `image` (med digest når imaget er pushet) og `source-sha`.

`NODE_AUTH_TOKEN` sendes alltid som build-secret, slik at private `@navikt`-pakker kan installeres. Dockerfiler som ikke bruker den, ignorerer den.

Kalleren må gi `contents: read`, `packages: read` og `id-token: write`, også når `push` er `false`, fordi Nais-innloggingen alltid kjøres.

### `deploy.yaml`

Deployer et image med `nais/deploy` og venter til de nye podene er klare.

| Input         | Beskrivelse                                                                                                                                                                            |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `cluster`     | `dev-gcp` eller `prod-gcp`                                                                                                                                                             |
| `environment` | GitHub-environment med beskyttelsesregler og deploy-historikk. Standard er clusternavnet. Sett den når to apper i samme cluster trenger ulike regler, for eksempel `test` og `dev-gcp` |
| `manifest`    | Sti til Nais-manifestet                                                                                                                                                                |
| `ref`         | Commiten manifestet hentes fra. Standard er commiten som startet workflowen                                                                                                            |
| `image`       | Image som skal deployes                                                                                                                                                                |

Output: `deployed-at`, tidspunktet da rollouten var ferdig, i UTC som `YYYYMMDD-HHMMSS`.

Kalleren må gi `contents: read` og `id-token: write`.

`nais/deploy` v3 deployer med `nais apply`. Manifester med `apiVersion` sendes videre som de er, med `metadata.annotations`. Det er bare det nye Nais-formatet uten `apiVersion` som ikke støtter annotasjoner ([CLI-dokumentasjon](https://cli.nais.io/nais_apply.html)).

## Bruk

Alle workflows som deployer til dev eller prod, deler concurrency-gruppen `deploy`. Da kjører de én om gangen, i rekkefølge, og ingen blir kansellert.

`.github/workflows/release.yaml`:

```yaml
name: Release
on:
  push:
    branches: [main]

concurrency:
  group: deploy
  cancel-in-progress: false
  queue: max

jobs:
  ci:
    uses: ./.github/workflows/ci.yaml
    permissions:
      contents: read

  release:
    needs: ci
    uses: navikt/reops-workflows/.github/workflows/release-dev-prod.yaml@v1
    permissions:
      contents: write
      packages: read
      id-token: write
    with:
      dev-manifest: .nais/nais-dev.yaml
      prod-manifest: .nais/nais-prod.yaml
```

Refresh kalles på samme måte fra en workflow med `schedule`, og rollback fra en workflow med `workflow_dispatch` og input `tag`.

For deploy av brancher til et test-miljø brukes `build.yaml` og `deploy.yaml` direkte:

```yaml
jobs:
  build:
    uses: navikt/reops-workflows/.github/workflows/build.yaml@v1
    permissions:
      contents: read
      packages: read
      id-token: write

  deploy:
    needs: build
    uses: navikt/reops-workflows/.github/workflows/deploy.yaml@v1
    permissions:
      contents: read
      id-token: write
    with:
      cluster: dev-gcp
      environment: test
      manifest: .nais/nais-test.yaml
      ref: ${{ needs.build.outputs.source-sha }}
      image: ${{ needs.build.outputs.image }}
```

## Versjonering

Applikasjonene bruker `@v1`. Taggen `v1` flyttes til nyeste kompatible versjon, så endringer når alle applikasjonene uten en PR i hvert repo. Lag en ny hovedversjon (`v2`) ved endringer som krever endringer hos kallerne. Fjerner vi noe som ingen kallere bruker lenger, holder det med en ny `v1.x`.

Etter at en endring er merget til `main`:

```bash
git tag -a v1.3.0 -m "Kort beskrivelse"
git tag -f v1 "v1.3.0^{commit}"
git push origin v1.3.0
git push -f origin v1
```

## Release-tagger

En release-tag er en annotert git-tag, `release-<tidspunkt>`, på en commit som er deployet til prod. Tidspunktet er når prod-deployen ble ferdig, og tag-meldingen er imaget som ble deployet.

Release og rollback har en egen jobb, `tag-release`, som lager taggen etter at prod-deployen er ferdig. Refresh har ingen slik jobb, fordi den deployer samme commit på nytt. Den nyeste release-taggen peker derfor alltid på commiten som kjører i prod.

Taggen får tidspunktet fra deployen, ikke fra når `tag-release` kjører. Feiler `tag-release` og kjøres på nytt med "Re-run failed jobs" etter at en nyere release er tagget, havner taggen derfor bak den nyere i historikken, og refresh bygger fortsatt riktig commit. Se [Tagger og images](docs/tagger-og-images.md) for et eksempel.

Flytene bruker tre composite actions i `.github/actions/`:

- `tag-release` lager en release-tag på en commit, med imaget som tag-melding og deploy-tidspunktet i navnet. Feiler hvis imaget ikke har digest. Finnes taggen allerede på samme commit, gjør den ingenting. Brukes av release og rollback.
- `find-newest-release` finner den nyeste release-taggen og commiten den peker på. Brukes av refresh.
- `read-release-tag` leser commiten og imaget fra en valgt release-tag, og feiler hvis taggen mangler eller ikke har et image med digest. Brukes av rollback.

Alle forutsetter at repoet er sjekket ut. De er laget for flytene, ikke for å brukes direkte fra applikasjonene.

## Flytene bruker `$/`

Flytene kaller byggeklossene med `$/.github/workflows/...` og actionene med `$/.github/actions/...`. `$/` peker på dette repoet, på samme commit som flyten selv ([GitHub-dokumentasjon](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_iduses)). Dermed bruker `release-dev-prod.yaml@v1.3.0` alltid byggeklossene og actionene fra v1.3.0, uansett hvor `v1` peker.

## Sjekke workflows lokalt

actionlint kjenner ikke `$/` ennå, så de feilmeldingene må ignoreres:

```bash
go run github.com/rhysd/actionlint/cmd/actionlint@latest -ignore 'is not following the format' -ignore 'because ref is missing' .github/workflows/*.yaml
```

## Versjoner av actions

Nais-actions refereres med full commit-SHA og versjonen som kommentar:

```yaml
uses: nais/deploy/actions/deploy@427e29c94d911626a023a76f402f6dcae1f840b7 # v3
```

Nais gjør det samme i for eksempel [`nais/docker-build-push`](https://github.com/nais/docker-build-push/blob/main/action.yml). Disse actionene logger inn i Nais (`id-token: write`) og deployer, så de skal ikke kunne endres uten at vi merker det. En versjonstag som `@v2` kan flyttes av den som eier actionen, mens en commit-SHA ikke kan endres ([GitHub-dokumentasjon](https://docs.github.com/en/actions/reference/security/secure-use#using-third-party-actions)).

Når du legger til en ny Nais-action, slå opp commit-SHA-en for versjonen du vil bruke. Står det en linje som slutter på `^{}`, er det den SHA-en som er commiten:

```bash
git ls-remote --tags https://github.com/<eier>/<action> 'v2*'
```
