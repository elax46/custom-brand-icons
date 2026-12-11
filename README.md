[![GitHub release (latest by date)](https://img.shields.io/github/v/release/elax46/custom-brand-icons?style=for-the-badge)](https://github.com/elax46/custom-brand-icons/releases/latest)
[![GitHub Downloads](https://img.shields.io/github/downloads/elax46/custom-brand-icons/total?style=for-the-badge)](https://github.com/elax46/custom-brand-icons/releases)
[![MIT License][mit-shield]][mit-license]
![GitHub file size in bytes](https://img.shields.io/github/size/elax46/custom-brand-icons/dist/custom-brand-icons.js?label=entry%20size&style=for-the-badge)
![GitHub last commit](https://img.shields.io/github/last-commit/elax46/custom-brand-icons?style=for-the-badge)
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support-yellow?style=for-the-badge&logo=buymeacoffee&logoColor=white)](https://www.buymeacoffee.com/elax46)

[mit-license]: https://opensource.org/licenses/MIT
[mit-shield]: https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge

# Custom brand icons

![logo](https://res.cloudinary.com/dcongin7u/image/upload/v1775920018/cbi-logo_pho7hp.png)

#### Custom brand icons use the prefix `phu:`
#### Append Name (of the icon) after `phu:`
- Example: `phu:eggs` <img src="/icon-svg/eggs.svg" title="Preview" alt="Preview" width="24"/>
- Example: `phu:chicken` <img src="/icon-svg/chicken.svg" title="Preview" alt="Preview" width="24"/>


<!-- ha-marketplace:exclude-start -->

# Icon Requests

Want an icon? [contribute to the project](#developer-workflow).

![2FA](https://res.cloudinary.com/dcongin7u/image/upload/v1620853194/example_pwvozi.jpg)

## Iconify

All icons are available in the [framework Iconify](https://github.com/iconify). You can use icons using the prefix `cbi`. Anyone who uses this icon set via the framework is reminded to comply with the license. For commercial purposes you can contact us

- For all information  visit the website https://iconify.design
- For use visit https://iconify.design/docs/usage/
- Browse Icons  https://icon-sets.iconify.design/cbi/


## Available Icons

To view all available icons, you can go to the following address. The icon viewer also allows you to generate a `custom brand-icons.js` with only the icons you want, allowing you to streamline the icon pack and eliminate loading issues.
 -  [Icon Finder](https://elax46.github.io/custom-brand-icons/)

<!-- ha-marketplace:exclude-end -->

# Installation Methods

#### Marketplace

We recommend installing Custom brand icons card via [Marketplace](https://www.home-assistant.io/integrations/marketplace/)
[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=elax46&repository=custom-brand-icons&category=frontend)

After installing through Marketplace:
1. Add the following lines to your `configuration.yaml`

    ```yaml
    frontend:
      extra_module_url:
        - /local/community/custom-brand-icons/custom-brand-icons.js
    ```

2. (Optional) YAML mode users. Add the following to your lovelace configuration using the Raw Config editor under Configure UI or ui-lovelace.yaml.

    ```yaml
    resources:
      - type: js
        url: /local/community/custom-brand-icons/custom-brand-icons.js
    ```

#### Manual Installation

To add custom repositories please follow [this guide](https://hacs.xyz/docs/faq/custom_repositories/). Set URL to `` and category to `Lovelace`.

> [!IMPORTANT]
> The pack is now split across several files. If you are upgrading a manual
> installation, replacing only `custom-brand-icons.js` will leave you with no
> icons at all — download the chunks too.

1. Download **all** the files attached to the [latest release](/releases/latest) — `custom-brand-icons.js` plus every `cbi-*.js` chunk.
2. Copy them **all into the same directory**, `<config>/www/custom-brand-icons/`, creating it if needed. The entry file loads the chunks from alongside itself, so they must stay together.

3. Add the following to the `frontend` section of your `configuration.yaml`

    ```yaml
    frontend:
      extra_module_url:
        - /local/custom-brand-icons/custom-brand-icons.js
    ```

4. (Optional) YAML mode users. Add the following to your lovelace configuration using the Raw Config editor under Configure UI or ui-lovelace.yaml.

    ```yaml
    resources:
      - type: js
        url: /local/custom-brand-icons/custom-brand-icons.js
    ```

5. Restart Home Assistant.

---

<!-- ha-marketplace:exclude-start -->

# User Manual

#### Custom brand icons use the prefix `phu:`
#### Append Name (of the icon) after `phu:`
- Example: `phu:eggs` <img src="/icon-svg/eggs.svg" title="Preview" alt="Preview" width="24"/>
- Example: `phu:chicken` <img src="/icon-svg/chicken.svg" title="Preview" alt="Preview" width="24"/>

Example of custom brand icons a lovelace card:

```yaml
entities:
  - entity: light.lampada_entrance
    icon: 'phu:go'
    name: Go
  - entity: light.monitor_2_right
    icon: 'phu:play'
    name: play 1
  - entity: light.monitor_2_left
    icon: 'phu:play'
    name: play 2
show_header_toggle: false
title: Custom brand icons
type: entities
```

---

# Don't see the icon?

#### Hard Reload (browser cache issue)
- Reload browser by holding CTRL and pressing F5.
- For Mac, hold ⌘ CMD and ⇧ SHIFT, then press R.

#### Redownload Integration
1. From settings, select on *Marketplace*.
2. Select on *Integrations*.
3. From the top header bar (Integrations, Frontend), select *Frontend*.
4. Search *custom-brand-icons* on the search bar.
5. Select *Custom brand icons*.
6. From the top right, select the 3 vertical dots which opens a dropdown menu.
7. Select *Redownload*.
8. **Hard reload** browser.

#### Reinstall Integration
1. Open the dropdown menu from **Step 6** of **Redownload Integration**.
2. Select *Remove*, then select *Remove* again on the popup.
3. This should bring you back to /hacs/frontend
4. From the top right, select the 3 vertical dots which opens a dropdown menu.
5. Select on *Custom repositories*.
6. Find *Custom brand icons* and select it.
7. On the bottom right, select the big blue *Download* icon.
8. **Hard reload** browser.


#### Create a smaller version of the icon pack

1. Go to [icon viewer](https://elax46.github.io/custom-brand-icons/)
2. Select all the icons you want to add to your HA instance
3. Download the js file and install it manually in Home Assistant


### 📦 Release Schedule

New icons are released **in batches, roughly every two weeks**, rather than one release per icon. This keeps Marketplace update notifications to a minimum and reduces cache-related issues after updating.

- Merged icons will be included in the **next scheduled release**, so it may take up to ~2 weeks before your icon is available in `custom-brand-icons.js`.
- If there are only a few new icons, the release may be postponed and merged into the following one.
- Urgent fixes (broken icons, build problems) are released as soon as possible.

Need an icon right away? You can use the [Icon Finder](https://elax46.github.io/custom-brand-icons/) to generate your own `custom-brand-icons.js` or build the pack locally.

--- 

<!-- ha-marketplace:exclude-end -->

Please read the [contribution guidelines](CONTRIBUTING.md) before opening a pull request.