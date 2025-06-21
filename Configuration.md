> [!IMPORTANT]
> The YAML configuration for a dashboard changes after the dashboard has been created.
> This means that setting an option at create time is slightly different from setting it on an existing dashboard.
> See [below](#configuration-at-dashboard-creation-time) for details

> [!IMPORTANT]
> Starting with [version v8.0.0-beta.0](https://github.com/NemesisRE/kiosk-mode/releases/v8.0.0-beta.0) the configuration format for Kiosk Mode has changed.
> This means that if you're running this pre-release version you need to manually define the configuration.
> See [below](#kiosk-mode-new-style-config) for details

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


## Configuration at dashboard creation time
You can add config entries directly at dashboard creation time in the _Raw configuration editor_ but note that the YAML is slightly different:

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

## Kiosk Mode
If installed this allows various pieces of the dashboard layout to be hidden or disabled, optionally depending on the user name, admin/non-admin user, whether on a mobile device, and entity settings.
See the [documentation](https://github.com/NemesisRE/kiosk-mode#config-options) for details.

The latest release (v8) will greatly expand how entity settings can be used,
see the [release notes](https://github.com/NemesisRE/kiosk-mode/releases) for details of the changes.
Because it is still a pre-release Homekit Dashboard uses the older configuration format, see [below](#kiosk-mode-new-style-config) for how to use the new format.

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
Homekit Dashboard looks for a background image for views and areas here:
1. a picture assigned to an area
1. a default picture specified in the config
1. a default picture from the HACS install

in that order and picks the first one it finds.
A warning is shown if nothing is found.

A picture can be assigned to an area by 
1. Go to `Settings->Areas, labels & zones` and select the `Areas` tab
1. Click the pen next to an Area name
1. Follow the instructions in the _ADD PICTURE_ field
1. Click _SAVE_

The picture will now show as the background for that area.

A default picture can be specified in the config with `background_img`:

```yaml
config:
  background_img: /path/to/an/image
```

The image path can also be a URL.
Note that using a large image can slow down the dashboard.

Access to the Home Assistant filesystem is limited, mainly to _/config/www_ which is accessed as _/local_.
So if the steps in [manual install](https://github.com/hwhesselink/homekit-dashboard/wiki/Installation#manual-install) were followed there will be a file `/config/www/view_background.jpg` which would then be specified in the config as:

```yaml
config:
  background_img: /local/view_background.jpg
```

An image that has been set as the background of an area can be used as the default:
1. Go to `Settings->Areas, labels & zones` and select the `Areas` tab
1. Click the area image
1. Get the URL of the image (right-click on the image and select "Copy Image Link" or "Copy Image Address")
1. Delete the first part of the URL up to _/api/image/serve/..._ and use the result in the config:

    ```yaml
    config:
      background_img: /api/image/serve/f16a7c498f0386f9fe6a9d6383763c87/512x512
    ```

## Setting Background Images via the Companion App
1. Make sure the sidebar is visible on your mobile device
1. On the device go to `Settings->Areas, labels & zones` and select the `Areas` tab
1. Click the pen next to an Area name
1. Click on _ADD PICTURE_ and then _Take Photo_
1. Take a picture and crop as desired
1. Click _SAVE_

# Configuring via the Companion App
It is possible to change the area and labels of an entity via the app:
1. Long-click on an entity
1. On the page that appears click the settings cog at top right
1. add or remove labels or
1. select an area (you may have to deselect the _Use device area_ toggle)

# Locking down the dashboard
Do this for e.g. users who have no interest in changing stuff.
1. Set the dashboard as default
1. Disable the sidebar
1. In Kiosk Mode settings set _block_context_menu_ to true for non-admin users or for particular users

# An example dashboard config
The following sets the dashboard name and default background, configures Kiosk Mode for the pre-release version, and makes the hkdb_show_sidebar toggle only affect admin users:
```yaml
type: custom:homekit-dashboard
views: []
config:
  home_name: My Cool Dashboard
  background_img: /local/my_cool_background.jpg
  kiosk_mode:
    hide_dialog_light_color_actions: true
    hide_sidebar: true
    admin_settings:
      hide_sidebar: "[[[ !is_state('input_boolean.hkdb_show_sidebar', 'on') ]]]"
    mobile_settings:
      hide_overflow: true
    non_admin_settings:
      hide_overflow: true
```
