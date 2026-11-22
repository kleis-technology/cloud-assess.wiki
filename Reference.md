# Life cycle steps

Cloud Assess uses 4 life cycle steps
- `manufacturing`
- `transport`
- `use`
- `end-of-life`

In the responses of the API, the step `end-of-life` is named `end_of_life`.

# Environmental indicators

We describe the environmental indicators available in Cloud Assess.
The impact files of the inventory contain all of them.
The API returns ADPe, ADPf, AP, GWP, LU, ODP, PM, POCP, WU, CTUe, CTUh_c, CTUh_nc, Epf, Epm, Ept and IR,
but not GWPb, GWPf, GWPlu and TPE.

Abiotic depletion
- ADPe (kg_Sb_Eq), Abiotic Depletion Potential for Elements. Measures the depletion of non-fossil mineral resources (metals and minerals) expressed in kilograms of antimony equivalent (kg Sb eq).
- ADPf (MJ_net_calorific_value), Abiotic Depletion Potential for Fossil Fuels. Measures consumption of non-renewable fossil resources, expressed in megajoules based on net calorific value (MJ).

Acidification
- AP (mol_H_p_Eq), Acidification Potential. Measures the potential for substances to cause acidification in the environment, mainly by reducing pH in soil and water through emissions such as SO₂, NOx, etc.

Ecotoxicity and human toxicity
- CTUe (CTUe), Comparative Toxic Unit for ecosystems. Estimates the fraction of species potentially affected by toxic releases in freshwater ecosystems.
- CTUh_c (CTUh), Human Toxicity (Carcinogenic), measured in Comparative Toxic Units for human health (CTUh). Quantifies the potential for toxic emissions to cause cancer in humans.
- CTUh_nc (CTUh), Human Toxicity (Non-Carcinogenic) — also measured in CTUh, but for non-cancer health effects in humans.

Eutrophication
- Epf (kg_P_Eq), Eutrophication Potential, Freshwater. Assesses nutrient enrichment in freshwater bodies, which can lead to excessive algae growth, using kilograms of phosphate equivalent (kg P eq).
- Epm (kg_N_Eq), Eutrophication Potential, Marine. Same impact, focused on marine water bodies, measured in kilograms of nitrogen equivalent (kg N eq).
- Ept (mol_N_Eq), Eutrophication Potential, Terrestrial. Focuses on nutrient enrichment in terrestrial ecosystems, expressed in moles of nitrogen equivalent (mol N eq).

Climate change
- GWP (kg_CO2_Eq), Global Warming Potential. Measures the contribution to climate change by greenhouse gases, expressed in kilograms of carbon dioxide equivalent (kg CO₂ eq).
- GWPb (kg_CO2_Eq), Global Warming Potential, Biogenic. Covers CO₂ emissions originally captured by biomass, released in combustion or decomposition of bio-based materials.
- GWPf (kg_CO2_Eq), Global Warming Potential, Fossil. Calculated from greenhouse gases released by fossil sources, i.e., burning fossil fuels.
- GWPlu (kg_CO2_Eq), Global Warming Potential, Land Use & Land Use Change. Reflects impact of land use changes (e.g., deforestation, agriculture), measured in kg CO₂ eq.

Ionizing radiation
- IR (kBq_U235_Eq), Ionizing Radiation. Potential impact on human health from exposure to radioactive substances, measured as kilobecquerel of Uranium-235 equivalent (kBq U235 eq).

Land use
- LU (u), Land Use. Impact related to changes or occupation of land area, often measured as "u" for dimensionless units, sometimes as square meters or soil quality points.

Ozone
- ODP (kg_CFC_11_Eq), Ozone Depletion Potential. Measures the potential harm to the stratospheric ozone layer, expressed in kilograms of CFC-11 equivalent (kg CFC-11 eq).
- POCP (kg_NMVOC_Eq), Photochemical Ozone Creation Potential. Indicates potential for ground-level ozone formation from emissions of non-methane volatile organic compounds (NMVOC), measured in kilograms of NMVOC equivalent (kg NMVOC eq).

Human health
- PM (disease_incidence), Particulate Matter Formation Potential. Assesses effects on human health due to emissions of particulate matter; outcome is disease incidence or changes in mortality.

Water
- WU (m3_world_eq_deprived), Water Use. Measures water consumption, factoring in local water scarcity; expressed in cubic meters of world-equivalent deprived water (m³ world eq deprived).

Energy
- TPE (MJ_net_calorific_value), Total Primary Energy. All energy consumed as primary energy from renewable and non-renewable sources, expressed in megajoules, net calorific value (MJ).

# API

Since version 3.0.0, the API of Cloud Assess is served by `lcaac serve`, and declared in
`trusted_library/lcaac.yaml` (key `api`). Its OpenAPI specification is served at `GET /openapi.json`.

## Endpoints

| Endpoint                  | Functional unit           | Rows of the request (data source) |
|---------------------------|---------------------------|-----------------------------------|
| `POST /compute_resources` | Computing resources (FU5) | `compute_resources` (`compute_inventory`) |
| `POST /virtual_machines`  | Virtual machines (FU6)    | `virtual_machines` (`vm_inventory`) |
| `POST /storage_resources` | Block storage (FU7)       | `storage_resources` (`storage_space_inventory`) |
| `POST /pools`             | Pool of equipment         | none, the pool is given by `id` |

Every endpoint `POST /<name>` has a batch version `POST /<name>/batch`, taking `{"requests": [<request>, ...]}`
and returning `{"results": [<response>, ...]}` in the same order.
The server also provides `GET /health` (`{"status": "UP"}`) and `GET /` (name, version and endpoints of the API).

## Requests

| Endpoint            | Fields                                                     | Fields of each row |
|---------------------|------------------------------------------------------------|--------------------|
| `compute_resources` | `period`, `total_vcpu`                                     | `id`, `pool_id`, `quantity`, `vcpu`, `meta` |
| `virtual_machines`  | `period`, `total_vcpu`, `total_ram`, `total_storage`       | `id`, `pool_id`, `quantity`, `vcpu`, `ram`, `storage`, `meta` |
| `storage_resources` | `period`, `total_vcpu`, `total_storage`                    | `id`, `pool_id`, `quantity`, `vcpu`, `storage`, `meta` |
| `pools`             | `period`, `id`, `meta`                                     | |

- `period` is the period of the assessment (default `1 hour`).
- The rows of the request replace the rows of the corresponding inventory file, for this request only.
  The response contains one result per row.
- `total_vcpu`, `total_ram` and `total_storage` describe the whole pool of resources,
  and are used to allocate the impacts of the pool to each resource.
  By default, they are the sum over the rows of the request (`quantity` times the size of each row).
- `meta` is optional, never read, and returned as is.
- Quantities are given as text (`"4 GB"`), as a number in the default unit (`4`),
  or as an object (`{"amount": 4, "unit": "GB"}`). Identifiers are strings.
- Unknown fields are errors.

## Responses

For the endpoints with rows:
```json
{
  "request": {"period": "1 hour"},
  "results": [
    {
      "row": {"id": "vm-01", "pool_id": "client_vm", "...": "..."},
      "outputs": {
        "total":         {"GWP": {"amount": 0.128, "unit": "kg CO2-Eq"}, "...": "..."},
        "manufacturing": {"GWP": {"amount": 0.043, "unit": "kg CO2-Eq"}, "...": "..."},
        "transport":     {"...": "..."},
        "use":           {"...": "..."},
        "end_of_life":   {"...": "..."}
      }
    }
  ]
}
```
For `pools`, the response is `{"request": ..., "outputs": ...}`, with the same `outputs`.
The impacts are over the whole `period`, and the life cycle steps add up to the `total`.

Errors are `{"error": ..., "frames": [...]}`, with the status 400 (the request cannot be read, e.g. a wrong unit),
404 (unknown endpoint), 422 (the evaluation fails, e.g. a virtual machine in an unknown pool) or 500 (the API does not fit the models).
Note that `POST /pools` with an unknown `id` is not an error.
