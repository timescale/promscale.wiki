Release checklist:

This package proper:
  - Update helm-chart/Chart.yml and commit
  - Run `helm package helm-chart/`
  - Copy helm package into charts dir
  - Run `helm repo index charts` and upload new package and index.yaml (make sure to give public permissions)
  - tag: `git tag -a 0.1.0-alpha.1 -m "Release 0.1.0-alpha.1"`
  - run goreleaser

Now update timescale-observability:
  - Update chart/Chart.yaml: change `version`, `app-version` and `dependencies.timescale-prometheus.version`
  - Update chart/values.yml: change `timescale-prometheus.image` to the appropriate tag. 
  - Run `helm dependency update chart/`
  - Commit
  - run `helm package chart`
  - Copy helm package into charts dir
  - Run `helm repo index charts` and upload new package and index.yaml (make sure to give public permissions)
  - Create a release in the github web interface