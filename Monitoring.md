## Cloudigrade Dashboards

These are maintained by the cloudigrade devs to provide information in support of our SLOs.

- Stage: https://grafana.stage.devshift.net/d/O6v4rMpizda/cloudigrade?orgId=1&var-datasource=crcs02ue1-prometheus&var-namespace=cloudigrade-stage
- Prod: https://grafana.app-sre.devshift.net/d/O6v4rMpizda/cloudigrade?orgId=1&var-datasource=crcp01ue1-prometheus&var-namespace=cloudigrade-prod

## k8s compute resources

These are provided by the platform and show CPU, memory, and network use.

- Stage: https://grafana.stage.devshift.net/d/k8s-compute-resources-namespace-pods/kubernetes-compute-resources-namespace-pods?orgId=1&var-datasource=crcs02ue1-cluster-prometheus&var-namespace=cloudigrade-stage
- Prod: https://grafana.app-sre.devshift.net/d/k8s-compute-resources-namespace-pods/kubernetes-compute-resources-namespace-pods?orgId=1&&var-datasource=crcp01ue1-cluster-prometheus&var-namespace=cloudigrade-prod

## Insights SLO dashboards for cloudigrade

These are provided by the platform and show total request count and status count proportions over time.

- Stage: https://grafana.stage.devshift.net/d/slo-dashboard/slo-dashboard?orgId=1&var-datasource=crcs02ue1-prometheus&var-label=cloudigrade
- Prod: https://grafana.app-sre.devshift.net/d/slo-dashboard/slo-dashboard?orgId=1&var-datasource=crcp01ue1-prometheus&var-label=cloudigrade

## Where does Grafana live?
- Stage: https://grafana.stage.devshift.net/
- Prod: https://grafana.app-sre.devshift.net/

### Other URLs that matter?
- Stage Prometheus: https://prometheus.crcs02ue1.devshift.net/
- Prod Prometheus: https://prometheus.crcp01ue1.devshift.net/

## How to update the dashboard?
The best way to work on the dashboard is to head to the [stage grafana instance](https://grafana.stage.devshift.net/) and open the Cloudigrade dashboard there. You'll be able to make and test all the changes you want, with one catch, you can not save your dashboard directly there. When you go to save you'll be presented with a JSON representation of the dashboard. Paste that JSON whole into [grafana-dashboard-clouddot-insights-cloudigrade.configmap.yaml](https://gitlab.com/cloudigrade/cloudigrade/-/blob/master/dashboards/grafana-dashboard-clouddot-insights-cloudigrade.configmap.yaml) being careful not to break the ConfigMap formatting.

After the code is merged to master, it should automatically deploy to stage. To promote the dashboard from stage to production, [update the ref here](https://gitlab.cee.redhat.com/service/app-interface/-/blob/master/data/services/observability/cicd/saas/saas-grafana.yaml#L414). 

## How do I make my dashboards not suck, any resources?
- [Use thanos to test your PromQL queries](http://thanos-query-mnm-ci.5a9f.insights-dev.openshiftapps.com/)
- [Prometheus Querying Basics Docs](https://prometheus.io/docs/prometheus/latest/querying/basics/)
  - [Query Examples](https://prometheus.io/docs/prometheus/latest/querying/examples/)
- [A blog on counters](https://www.innoq.com/en/blog/prometheus-counters/)
- [Grafana Introduction to PromQL](https://grafana.com/blog/2020/02/04/introduction-to-promql-the-prometheus-query-language/)
- [Official python prometheus client readme](https://github.com/prometheus/client_python/blob/master/README.md)