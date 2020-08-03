Release checklist:

This package proper:
  - Update helm-chart/Chart.yml 
  - Update main.Version in version_info.go
  - Commit: `git commit -a -m "Prepare for the 0.1.0-alpha.4 release"`
  - PR & Merge
  - tag: `git tag -a 0.1.0-alpha.1 -m "Release 0.1.0-alpha.1" && git push origin 0.1.0-alpha.1`
  - run `GITHUB_TOKEN=??? goreleaser`
  - Run `helm package helm-chart/`
  - Copy helm package into charts dir
  - Run `helm repo index charts` and upload new package and index.yaml (make sure to give public permissions)
  - Edit github release message

Update docker image for timescaledb-single if the extension has changed.
Update the docker image for timescaledev/timescale_prometheus_extra if the extension has changed.
 

Now update timescale-observability:
  - Update chart/Chart.yaml: change `version`, `app-version` and `dependencies.timescale-prometheus.version`
  - Update chart/values.yml: change `timescale-prometheus.image` to the appropriate tag. 
  - Run `helm dependency update chart/`
  - Commit: `git commit -a -m "Release 0.1.0-alpha.4"`
  - PR, test locally, merge
  - git tag -a 0.1.0-alpha.1 -m "Release 0.1.0-alpha.1" && git push origin 0.1.0-alpha.1
  - cd cli
  - run `GITHUB_TOKEN=??? goreleaser` 
  - cd ..
  - run `helm package chart`
  - Copy helm package into charts dir
  - Run `helm repo index charts` and upload new package and index.yaml (make sure to give public permissions)