# Pylontech H3X Predictive Dispatch dashboard

The dashboard uses Home Assistant's native cards. **Overview** shows live site power and measured battery response. **Forecast** shows the next 16 price intervals and modeled costs and battery use. **Controls & diagnostics** includes Shelly phase readings, configuration, OCPP and Pylontech device links, and the optional H3X Modbus Translator panel.

Add this configuration to `configuration.yaml`, merging it into any existing `lovelace` configuration.

```yaml
lovelace:
  dashboards:
    h3x-predictive-dispatch:
      mode: yaml
      title: Pylontech H3X Predictive Dispatch
      icon: mdi:home-battery
      show_in_sidebar: true
      filename: custom_components/h3x_predictive_dispatch/dashboards/h3x-predictive-dispatch.yaml
```

Restart Home Assistant after changing the dashboard configuration. The packaged YAML follows integration updates. For a dashboard imported in storage mode, reimport the YAML when upgrading. The Energy card uses your Home Assistant Energy settings and shows cumulative energy today. The Live power tiles show Dispatch's instantaneous readings.

The dashboard uses the default Predictive Dispatch entity IDs. If you have renamed a Dispatch entity, adjust the corresponding dashboard reference. Battery readings resolve through the official Pylontech bindings in Dispatch. Open the Pylontech device page for manufacturer controls and diagnostics.
