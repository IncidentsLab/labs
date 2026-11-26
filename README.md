# IncidentLab lab images

A **lab image** is a Linux shell with investigation tools (tcpdump, dig, jq, GNU awk/grep/sed, git, less,
vim) and **one case's public evidence** at `/case`, read-only. It is the optional "real terminal" track of
[IncidentLab](https://incidentlab-3am-outage.netlify.app). The browser Evidence Explorer stays the default,
and your answers are still checked on the site.

## Use one

```sh
docker run -it --rm ghcr.io/incidentslab/lab-ghost-in-the-network:v1
# you start in /case: ls, less README_FIRST.txt, tcpdump -r pcap/app-03_large-request.pcap -nn ...
```

| Case | Image |
|---|---|
| Ghost in the Network | `ghcr.io/incidentslab/lab-ghost-in-the-network:v1` |
| The 3 AM Outage | `ghcr.io/incidentslab/lab-3am-outage:v1` |
| Kubernetes Crime Scene | `ghcr.io/incidentslab/lab-kubernetes-crime-scene:v1` |
| The Insider Commit | `ghcr.io/incidentslab/lab-the-insider-commit:v1` |
| Who Deleted Prod? | `ghcr.io/incidentslab/lab-who-deleted-prod:v1` |

Images run on linux/amd64 and linux/arm64 (Apple Silicon). The site's toolbox has a **Lab** tab with
commands written for these images.

## What is (and isn't) inside

Each image holds the base tools and exactly the files of the case's public evidence zip, the same zip the
site lets you download. No answers, hints, solvers or debriefs are ever in an image. The build proves it:
- the leak gate checks that `/case` equals the public zip file by file (sha256);
- the case solver runs inside the image, with the answer key mounted only for that check;
- after the push, every platform is pulled back and gated again.

## Publish (maintainers)

Actions → **Publish lab images** → Run workflow, with the site ref (default `main`) and the case version
(the published DB version). The workflow builds the evidence from
[YehudaBriskman/incidentlab](https://github.com/YehudaBriskman/incidentlab) with its own
`scripts/build-all.sh` and `scripts/build-lab-image.sh`.
