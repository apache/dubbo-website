---
aliases:
  - /en/overview/reference/admin/
title: "Dubbo Admin user guide"
linkTitle: "Dubbo Admin"
description: "Install the control plane, onboard services, publish traffic policies and troubleshoot applications."
type: docs
weight: 20
no_list: true
---

Managed xDS services can discover instances through Kubernetes, Nacos or ZooKeeper. Use Dubbo Admin to inspect instances, switch sources for dual registrations, publish and roll back traffic policies, and manage traditional Nacos and ZooKeeper services. Choose the guide that matches how your applications discover services.

| Goal | Guide |
| --- | --- |
| Start on a new cluster and complete a real RPC | [Install and verify](../../reference/setup/install/) |
| Reuse Istio, install through Helm or connect existing Nacos | [Architecture and installation options](architecture/) |
| Choose a development, demo or production setup, connect ZooKeeper and monitoring | [Profiles and components](profiles/) |
| Check metrics, dashboards and traces | [Verify observability](observability/) |
| Deploy a Java provider and consumer | [Onboard applications](applications/) |
| Identify a discovery source or resolve an ambiguous reference | [Find and bind services](search/) |
| Send 10% of traffic to a release, verify it and roll back | [Manage xDS traffic](governance/) |
| Check an installation, back up policies or uninstall | [Operations and troubleshooting](documentation/) |

Traditional Nacos and ZooKeeper applications can keep their registry and rules. For method or instance diagnostics, see [service debugging and routing](service-debug/) and [logs and metrics](observability/).
