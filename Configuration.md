> [!IMPORTANT]
> The YAML configuration for a dashboard changes after the dashboard has been created.
> This means that setting an option at create time is slightly different from setting it on an existing dashboard.
> See [below](#dashboard-configuration) for details

> [!IMPORTANT]
> Starting with [version v8.0.0-beta.0](https://github.com/NemesisRE/kiosk-mode/releases/v8.0.0-beta.0) the configuration format for Kiosk Mode has changed.
> This means that if you're running this pre-release version you need to manually define the configuration.
> See _link below_ for details

# Dashboard configuration
Several aspects of Homekit Dashboard can be configured via a _config_ entry in dashboard settings:

```yaml
type: custom:homekit-dashboard
views: []
config:
  one_or_more: config_settings
```

For example to change the name on the home page you add a _home_name_ config entry:

1. Go to your dashboard and click on the pen icon at the top right to open the dashboard editor

    (Note: if you have Kiosk Mode installed this is hidden by default on mobile devices)
1. If there isn't a "config:" line add one at the bottom
1. Under the config line add a "home_name:" line so that your dashboard configuration now looks like:

    ```yaml
    type: custom:homekit-dashboard
    views: []
    config:
      home_name: My Cool Dashboard
    ```

1. click on _SAVE_

You can also add config entries directly **at dashboard creation time** but note that the YAML is slightly different:

```yaml
strategy:
  type: custom:homekit-dashboard
  views: []
  config:
    home_name: My Cool Dashboard
```

The config must start with "strategy:" and all following lines are indented by 2 spaces.

> [!NOTE]
> The whole _config_ section is optional and Homekit Dashboard should work out of the box with just the _type_ and _views_ lines if installed via HACS.
> If installed manually the default background config option must be set.

## Home page name
As described above the dashboard name can be set with `home_name`.

## Default background
The default background for views and areas can be set with `background_img`.
This can be a URL or an image from Home Assistant, see _Setting Background Images_.
If Homekit Dashboard was installed via HACS a default background will also have been installed.
If not, one needs to be defined or you'll get a warning.

## Views
These are the pages accessed from the icons at the top of the dashboard.
They can be reordered, removed, and have their name and icon changed.
A _views_ section is only needed if you want to make changes to the default.
Adding it will override a _home_name_ setting.

The default is:

```yaml
config:
  views:
    - area_id: home
      name: My Home
      icon: mdi:home
    - area_id: climate
      name: Climate
      icon: mdi:fan
    - area_id: light
      name: Lights
      icon: mdi:lightbulb
    - area_id: security
      name: Security
      icon: mdi:security
    - area_id: media
      name: Media
      icon: mdi:music
    - area_id: water
      name: Water
      icon: mdi:water
```

Each group of 3 lines starting with a dash represents a view.
The view's _area_id_ must remain the same but the _name_ and _icon_ values can be changed.
Views can be reordered or left out altogether.

## Areas
TBD

## Kiosk Mode
If installed this allows various pieces of the dashboard layout to be hidden or disabled, optionally depending on the user name, admin/non-admin user, whether on a mobile device, and entity settings.
See the [documentation](https://github.com/NemesisRE/kiosk-mode#config-options) for details.

The latest release (v8) will greatly expand how entity settings can be used,
see the [release notes](https://github.com/NemesisRE/kiosk-mode/releases) for details of the changes.
Because it is still a pre-release Homekit Dashboard uses the older configuration format, see _below_ for how to use the new format.

The default configuration if there is no _kiosk_mode_ config section, is:

```yaml
config:
  kiosk_mode:
    hide_dialog_light_color_actions: true
    non_admin_settings:
      hide_overflow: true
      hide_sidebar: true
    mobile_settings:
      hide_overflow: true
      hide_sidebar: true
```

This configuration hides the sidebar on mobile devices in all cases, so once you select the dashboard it can't be exited.
You can define a Home Assistant toggle to override this:

1. Go to `Settings->Devices & services` and select the `Helpers` tab
1. Click _CREATE HELPER_
1. Select _Toggle_
1. Name it `hkdb_show_sidebar`
1. Click _CREATE_

(You may need to reset the Companion App frontend cache to pick up the change)

Homekit Dashboard will detect the presence of the toggle and automatically extend the default kiosk_mode config to:

```yaml
config:
  kiosk_mode:
    hide_dialog_light_color_actions: true
    non_admin_settings:
      hide_overflow: true
      hide_sidebar: true
    mobile_settings:
      hide_overflow: true
      hide_sidebar: true
    entity_settings:
      - entity:
          input_boolean.hkdb_show_sidebar: 'on'
        hide_sidebar: false
```

The last 4 lines make hkdb_show_sidebar (which you can now find on the Overview dashboard) toggle the visibility of the sidebar.

As always, these config entries are only needed if you want to change the default behaviour.

### Kiosk Mode new-style config
If you've installed the pre-release Kiosk Mode with the new-style config you need to manually set the config:

```yaml
config:
  kiosk_mode:
    hide_dialog_light_color_actions: true
    non_admin_settings:
      hide_overflow: true
      hide_sidebar: true
    mobile_settings:
      hide_overflow: true
      hide_sidebar: "[[[ !is_state('input_boolean.hkdb_show_sidebar', 'on') ]]]"
```

# Setting Background Images
card-mod for background to set single color?
discuss how to add backgrounds, (how to add a default?)
explain how to add to 1 area and then use for default
how to set image if not HACS
bg in areas overrides background_img overrides from HACS install
can be URL

# configuring via the app
bg
area
labels

## settings - companion app - make dashb def on this device

## long press opens entity settings to change labels and area

# how and why to enable hkdb_show_sidebar


NOT TIP: give me stars
> [!TIP]
> If you like this package, please star the [project at GitHub][repositoryUrl]!
