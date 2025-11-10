In this tutorial, we assume you are a Cloud Provider who wants to display 
the environmental footprint of its *virtual machine service* to its customers. 

This tutorial will guide you through
- Initial configuration of Cloud Assess
- Deploying Cloud Assess in a Kubernetes environment
- Automating configuration updates

For this tutorial, you will need to checkout the Cloud Assess repository
```bash
git clone https://github.com/kleis-technology/cloud-assess
```
You will also need 
- access to a Kubernetes cluster
- command line tool `helm`

# Configuring Cloud Assess

The folder `trusted_library` is organized as follows
- The `lib` folder contains the lca as code models (`*.lca` files). They encode
  the allocation rules to compute the environmental impacts of various services
  (e.g. virtual machines).
- The `inventory` contains your inventory, i.e. the list of all your physical
  equipments, as well as their impact factors.

Configuring Cloud Assess consists in filling in the various inventories 
and their related impact files.

## Datacenters

For this tutorial, we will assume that you have 3 datacenters located in 3
different countries (Switzerland, Germany, and France). These datacenters are
described in `dc_inventory.csv`. For each datacenter, you need to provide
- `id`, a unique identifier, e.g. `dc-ch`, `dc-de` or `dc-fr`
- `geo`, a geographic location, e.g. `CH`, `DE` or `FR`
- `total_power`, the nominal power (in `kW`) of the whole datacenter, e.g. `5000 kW`
- `lifespan`, the estimated lifespan (in `year`) of the datacenter, e.g. `25 year`
- `reserved_power`, the power (in `kW`) you have reserved in the datacenter, e.g. `100 kW`
- `power_usage_effectiveness`, the power usage effectiveness (dimensionless), e.g. `1.2`



# Deploying Cloud Assess

# Automating configuration updates


