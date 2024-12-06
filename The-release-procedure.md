For now, the release procedure is manual. Refer to [#8](https://github.com/tarantool/grafana-dashboard/issues/8) for updates. Release pipeline is as follows.

1. Merge all PRs you plan to include in the release.
2. Download release artifacts. Release artifacts are essentially test etalon JSONs, which should be updated on each code-related commit (CI checks it):
    1. Tarantool 3 Prometheus: https://github.com/tarantool/grafana-dashboard/blob/master/tests/Prometheus/dashboard_tarantool3_compiled.json
    2. Tarantool 3 InfluxDB: https://github.com/tarantool/grafana-dashboard/blob/master/tests/InfluxDB/dashboard_tarantool3_compiled.json
    3. Tarantool Cartridge Prometheus: https://github.com/tarantool/grafana-dashboard/blob/master/tests/Prometheus/dashboard_cartridge_compiled.json
    4. Tarantool Cartridge InfluxDB: https://github.com/tarantool/grafana-dashboard/blob/master/tests/InfluxDB/dashboard_cartridge_compiled.json
    5. Tarantool Data Grid 2 Prometheus: https://github.com/tarantool/grafana-dashboard/blob/master/tests/Prometheus/dashboard_tdg_compiled.json
    6. Tarantool Data Grid 2 InfluxDB: https://github.com/tarantool/grafana-dashboard/blob/master/tests/InfluxDB/dashboard_tdg_compiled.json
3. Login to Tarantool Grafana account on [grafana.com](https://grafana.com/). Credentials can be obtained on [secrets.vk.team](https://secrets.vk.team) (collection: `Tarantool/etc`, key: `Grafana dashboard`).
4. Upload new dashboard revisions. Use the "Upload revision" button at the bottom of each page. (If there weren't any changes in the dashboard, you may skip uploading a new revision. But it is also ok to upload a new revision with the same contents to keep revision numbers pretty. I'm sticking to the "same dashboards (e.g. Tarantool Data Grid 2) for different datasources (Prometheus/InfluxDB) have the same revision" rule.)
    1. Tarantool 3 Prometheus: https://grafana.com/grafana/dashboards/21474
    2. Tarantool 3 InfluxDB: https://grafana.com/grafana/dashboards/21484
    3. Tarantool Cartridge Prometheus: https://grafana.com/grafana/dashboards/13054
    4. Tarantool Cartridge InfluxDB: https://grafana.com/grafana/dashboards/12567
    5. Tarantool Data Grid 2 Prometheus: https://grafana.com/grafana/dashboards/16406
    6. Tarantool Data Grid 2 InfluxDB: https://grafana.com/grafana/dashboards/16405
5. If required, update dashboard description and screenshots. Use My account->ORG SETTINGS->My dashboards->Settings.
6. Create a release PR ([example](https://github.com/tarantool/grafana-dashboard/commit/c0dba2a9fad996f4e545e58f49b1c2dbfb66c455)) and merge it. Don't forget to update revision links in the commit body and CHANGELOG.
7. Create a corresponding tag on the master branch and push it ([example](https://github.com/tarantool/grafana-dashboard/tags)).
8. Create a release page for the tag ([example](https://github.com/tarantool/grafana-dashboard/releases/tag/3.2.0)). For release names, I prefer `X.Y.Z: Main update`.
9. Share the news with users.

The most relevant (and the only meaningful) step here is uploading new revisions to the Grafana. After revisions are uploaded, each time a user will import a dashboard by its link/id, they will receive a new one. master push, tag push and release page are more about keeping the changes visible and communicating with users. There isn't even a single trace of X.Y.Z semantic versioning on Grafana website or in dashboard artifacts.

To check the release, you may start some example app (see [README](https://github.com/tarantool/grafana-dashboard?tab=readme-ov-file#example-app)) and import the dashboard (also see [README](https://github.com/tarantool/grafana-dashboard?tab=readme-ov-file#installation)). TDG2 dashboards don't have a proper stand in this repo, but you still can import the dashboard to check that its contents are new (most panels will display `No data`).