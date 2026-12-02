---
templateKey: blog-post
title: Telemetry for OpenStack in StarlingX 13.0
author: Cindy Spear
date: 2027-01-19T00:00:00.000Z
category:
  - label: Features & Updates
    id: category-A7fnZYrE1
---
Telemetry is the largest new feature set in StarlingX OpenStack for the 13.0 release, giving you the metrics, alarms and automated actions you need to keep an eye on your OpenStack cloud. <!-- more -->

Visibility is essential for reliable cloud operations. To help operators monitor health, track resource usage, and respond to issues proactively, StarlingX 13.0 introduces four new telemetry components:

- **StarlingX Prometheus (app-prometheus):** a platform-managed application that provides centralized aggregation and storage of time-series data, for unified health tracking across your entire StarlingX cloud.
- **OpenStack Prometheus Exporter:**  an OpenStack service that exposes inventory, status and quota metrics for OpenStack resources and services, so you can track resource usage and core service availability in your OpenStack cloud.
- **OpenStack Ceilometer:** an OpenStack telemetry agent that captures granular hypervisor and instance-level utilization data directly from the virtualization layer, so you can track resource consumption per tenant in your OpenStack cloud.
- **OpenStack Aodh:** an alarm engine for your OpenStack cloud that evaluates user-defined rules and triggers actions, such as webhook notifications, when the conditions you define are met.

# StarlingX Prometheus Application

The StarlingX Prometheus application (app-prometheus) packages the open source Prometheus stack as a common platform application. In StarlingX 13.0, StarlingX OpenStack is the only application that is integrated with it. Additional StarlingX applications will integrate with it in future releases.

The application collects time-series metrics and stores them in one central place. It automatically discovers the metrics endpoints that applications register, which in the 13.0 release are the Ceilometer exporters, scrapes them on a fixed interval, and keeps the results in its time-series database. From there you can query your usage data with PromQL or the Prometheus HTTP API, and feed it into external dashboards and capacity planning tools.

The Prometheus application is a platform application rather than part of the OpenStack application, and therefore you need to set it up separately by 'applying' it when you want to store metrics. You need to set up Prometheus before StarlingX OpenStack, so that it starts collecting Ceilometer metrics. If you already have StarlingX OpenStack up and running when starting the Prometheus application, just reapply StarlingX OpenStack to get the metrics collection going.

# OpenStack Prometheus Exporter

The OpenStack Prometheus Exporter gives you the big picture of your OpenStack cloud. It exports metrics for monitoring the OpenStack control plane health and API responsiveness, and for tracking resource utilization, global resource quotas and core service availability across your OpenStack cloud infrastructure.

Each time your monitoring system scrapes it, the exporter queries the OpenStack APIs and publishes inventory and status information for resources such as instances, hypervisors, networks, ports, images, volumes and stacks, all in Prometheus format. These metrics are intended for your external monitoring and analytics systems, and the StarlingX Prometheus application doesn't collect them. The exporter is disabled by default, and you can turn it on through Helm chart overrides.

# OpenStack Ceilometer

Ceilometer gives you the fine-grained view of your OpenStack cloud. It captures detailed data points that users or billing systems can use to track resource usage for each tenant. Ceilometer is enabled by default in the StarlingX OpenStack application and runs three components:

- The **compute exporter** runs on each compute host and captures hypervisor and instance-level utilization directly from the virtualization layer, showing the amount of physical resources each tenant consumes.
- The **central exporter** polls OpenStack service APIs, such as Nova, Neutron, Glance and Cinder, to show the state and resource usage of each service.
- The **notification agent** listens for OpenStack service notifications and turns them into events for Aodh.

Both exporters publish their metrics in Prometheus format for the StarlingX Prometheus application to collect.

# OpenStack Aodh

Aodh is the alarm and triggering service for your OpenStack cloud, and it is also enabled by default. You define alarm rules on the telemetry data collected by Ceilometer, and Aodh fires alerts or triggers actions when a threshold is crossed or a specific event occurs:

- **Metric-based alarms** are checked against the metrics stored in the Prometheus application, for example average CPU usage above 80% for five minutes.
- **Event-based alarms** fire on specific OpenStack events captured by Ceilometer, such as an instance going into an error state.

When an alarm changes state, Aodh sends an HTTP or HTTPS POST to the endpoint you configured, with a JSON description of the state change. You can point these webhooks at your own recovery automation or at the tools your operations team already uses.

Aodh alarms also open the door to auto-scaling. If you use OpenStack Heat, you can connect Heat scaling policies to Aodh alarms so your applications add or remove instances as load changes.

# How the Components Work Together

The telemetry stack has two separate alarm paths, which you can use on their own or together, plus an independent path for external monitoring.

- **Metrics:** Ceilometer collects metrics from OpenStack services and compute hosts, the Prometheus application stores them, and Aodh raises alarms when a metric crosses a threshold you set.
- **Events:** OpenStack services publish notifications when something happens, Ceilometer turns them into events, and Aodh raises alarms on the events you care about.
- **External monitoring:** the OpenStack Prometheus Exporter publishes cloud-wide inventory and status metrics for your own monitoring systems. It works on its own, separate from Ceilometer and Aodh, and its metrics aren't stored in the Prometheus application or available for Aodh alarms.

The metrics and event paths meet at the Aodh API, which you use to create, manage and query your alarm definitions. The event path doesn't touch Prometheus, so event-based alarms work even if you never apply the Prometheus application.

# Use Cases

Here are a few ways operators can put the new telemetry services to work in their OpenStack cloud.

- **Track resource usage per tenant:** the Ceilometer compute exporter captures CPU, memory, disk and network usage for each instance directly from the hypervisor, and the Prometheus application stores it. You can query that data with PromQL to see how much each tenant consumes, and feed it into your capacity planning, chargeback or billing tools. For more information, see [Configure Ceilometer for Telemetry Data Collection](https://docs.starlingx.io/r/stx.13.0/system_configuration/openstack/ceilometer-de9e15bc631f.html).
- **Get notified when an instance fails:** create an event-based Aodh alarm that fires when an instance goes into an error state, and set your incident management tool as the alarm action. Aodh sends an HTTP or HTTPS POST to that endpoint as soon as the event arrives. This path doesn't use Prometheus, so it works even if you haven't applied the Prometheus application. For more information, see [Integrate with External Systems](https://docs.starlingx.io/r/stx.13.0/system_configuration/openstack/integrate-with-external-systems-dce0d20596a7.html).
- **Add your OpenStack cloud to an existing monitoring platform:** enable the OpenStack Prometheus Exporter and point your external monitoring system at its endpoint to get a cloud-wide view of instances, hypervisors, networks, volumes and service status. Your monitoring system can scrape the Ceilometer exporters as well, alongside the Prometheus application. For more information, see [Configure OpenStack Exporter for Metrics Collection](https://docs.starlingx.io/r/stx.13.0/system_configuration/openstack/prometheus-openstack-exporter.html).

# Getting Started

To set up the telemetry services for your deployment, see the [Observability Overview](https://docs.starlingx.io/r/stx.13.0/system_configuration/openstack/observability-overview.html) in the StarlingX documentation. It walks through configuring Ceilometer, setting up the Prometheus application, managing alarms with Aodh, and connecting the telemetry services to external systems.

For the complete list of updates and new features in StarlingX 13.0, check out the [release notes](https://docs.starlingx.io/r/stx.13.0/releasenotes/index.html#release-notes) and the [project documentation](https://docs.starlingx.io/r/stx.13.0/).

# About StarlingX

Visit the StarlingX website today for further information about the project, check out the [code](https://opendev.org/starlingx), or follow the [installation guides](https://docs.starlingx.io/r/stx.13.0/deploy_install_guides/index-install-e083ca818006.html) to try out the new features. If you are already evaluating or using the software please fill out the [user survey](https://openinfrafoundation.formstack.com/forms/starlingx_user_survey) and help the community improve the project based on your feedback.
