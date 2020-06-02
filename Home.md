Release checklist:

This package proper:
  - Update helm-chart/Chart.yml 
  - Update main.Version
  - Commit
  - tag: `git tag -a 0.1.0-alpha.1 -m "Release 0.1.0-alpha.1"` and `git push origin 0.1.0-alpha.1`
  - run `GITHUB_TOKEN=??? goreleaser`
  - docker push (3 tags)
  - Run `helm package helm-chart/`
  - Copy helm package into charts dir
  - Run `helm repo index charts` and upload new package and index.yaml (make sure to give public permissions)
  - Edit github release message

Update docker image for timescaledb-single if the extension has changed.

Now update timescale-observability:
  - Update chart/Chart.yaml: change `version`, `app-version` and `dependencies.timescale-prometheus.version`
  - Update chart/values.yml: change `timescale-prometheus.image` to the appropriate tag. 
  - Run `helm dependency update chart/`
  - Commit
  - run `helm package chart`
  - Copy helm package into charts dir
  - Run `helm repo index charts` and upload new package and index.yaml (make sure to give public permissions)
  - Create a release in the github web interface