[Português (Brasil)](README.md) | [Português (Portugal)](README.pt_PT.md) | [English](README.en.md) | [Español](README.es.md)

# ST-Custom Login

![Version](https://img.shields.io/badge/version-3.0.0-blue)
![GLPI](https://img.shields.io/badge/GLPI-10.0.10%2B%20%7C%2011.0.x%20%7C%2012.0.x-0069d9)
![PHP](https://img.shields.io/badge/PHP-%3E%3D%208.3-777bb4)
![License](https://img.shields.io/badge/license-GPL--2.0%20or%20later-green)

<img src="pics/service_tic_logo.png" alt="Service TIC Technological Solutions" width="180">

**ST-Custom Login**, developed by **Service TIC Technological Solutions**, lets you customize the GLPI login page and internal visual identity without modifying core files.

Version **3.0.0** adds support for **GLPI 12.0.x**, retains declared compatibility with GLPI 10 and 11, and provides the interface in four languages.

## 🖥️ Results in GLPI 12

### Customized login page

Apply your company's visual identity to the service portal with a background, logo, text, colors and authentication panel positioning.

![Customized GLPI 12 login page](docs/screenshots/login-glpi12.webp)

### Internal interface — expanded menu

Customize the logo and sidebar styling with cards, highlights and organized submenus.

![GLPI 12 with expanded sidebar and Emerald theme](docs/screenshots/menu-expanded.webp)

### Internal interface — collapsed menu

Use a dedicated logo for the collapsed menu to maintain your visual identity in compact mode.

![GLPI 12 with collapsed sidebar](docs/screenshots/menu-collapsed.webp)

> Illustrative screenshots of the 3.0 series. Dashboards are native GLPI features; the plugin customizes the login and menu appearance, not the metrics.

## ✨ Configuration options

### Appearance, sidebar and text

- Independent login and internal area customization, with a master switch.
- Primary color, background dimming (0% to 80%), panel position (left, center or right) and maximum width.
- Title, subtitle, authentication prompt (show, hide or customize) and footer.
- Optional sidebar effect with seven themes: Service TIC, Ocean, Emerald, Violet, Cyan, Ruby and Graphite.
- Automatic login panel centering on mobile devices.

![Appearance, sidebar effect and text settings](docs/screenshots/configuration-appearance.webp)

### Images, logos and favicon

- Custom 16:9 background with preview, replacement and removal.
- Independent login, expanded menu and collapsed menu logos with configurable width and height.
- Custom favicon and restore defaults option.

![Background, logo and favicon settings](docs/screenshots/configuration-images.webp)

| Asset | Formats | Limit |
|---|---|---:|
| Background | PNG, JPEG, WEBP | 12 MiB |
| Logos | PNG, JPEG, WEBP | 3 MiB each |
| Favicon | PNG, JPEG, WEBP, ICO | 1 MiB |

**Background:** 1920 × 1080 (Full HD), 2560 × 1440 (QHD/2K) or 3840 × 2160 (4K). We recommend Full HD WEBP or JPEG for better performance. Logos: up to 4000 × 4000; favicon: up to 1024 × 1024.

## ✅ Compatibility and requirements

| Component | Version / requirement |
|---|---|
| GLPI 10 | 10.0.10 and later within the 10.0.x line |
| GLPI 11 | 11.0.x |
| **GLPI 12** | **12.0.x** |
| PHP | 8.3 or later, subject to GLPI requirements |
| PHP extension | `fileinfo` |
| Languages | Brazilian Portuguese, European Portuguese, English and Spanish |

Version 3.0.0 was validated on an isolated GLPI 12.0.2 installation, according to the technical report. Compatibility with other versions is declared, not a guarantee of full testing across every combination. GLPI 12.1.0 and later are outside the supported range.

## 📦 Installation and upgrade

1. Download `stcustomlogin-3.0.0.zip` from the [official releases](https://github.com/serviceticst/glpi-plugin-custom_login/releases).
2. Extract the `customlogin` directory into the GLPI plugins directory. The `setup.php` file must be directly inside `customlogin/`.
3. Go to **Setup > Plugins**, install and enable ST-Custom Login.
4. Open the plugin settings, customize the interface and save.

**When upgrading:** back up the database, plugin directory and `GLPI_PLUGIN_DOC_DIR/customlogin`. Disable the plugin, replace the old directory with the new one, update if prompted and enable it again. Do not uninstall to upgrade, as uninstallation removes settings and images.

## 🔐 Security

The plugin uses native GLPI permissions, version-appropriate request protection, image validation and private storage. It does not modify GLPI core, access permissions or authentication flows. No external services are required for operation.

## 🎥 Tutorial and support

- [Watch the ST-Custom Login tutorial on YouTube](https://youtu.be/jWSGLCmjV6Q) (usage reference).
- [Version history (CHANGELOG)](CHANGELOG.md).
- [Report issues or suggest improvements](https://github.com/serviceticst/glpi-plugin-custom_login/issues).

**License:** [GPL-2.0-or-later](LICENSE). Historical credits: Original Mod plugin contributors.

If you find this plugin useful, give the repository a ⭐ and share it with the GLPI community.

***

### Developed by: Service TIC Technological Solutions

- [![Email](https://img.icons8.com/ios-filled/16/ffffff/mail.png)](mailto:contato@servicetic.com.br) **Email**: [contato@servicetic.com.br](mailto:contato@servicetic.com.br)
- [![Website](https://img.icons8.com/ios-filled/16/ffffff/domain.png)](http://www.servicetic.com.br) **Website**: [www.servicetic.com.br](http://www.servicetic.com.br)
- [![LinkedIn](https://img.icons8.com/ios-filled/16/ffffff/linkedin-circled.png)](https://www.linkedin.com/company/serviceticst) **LinkedIn**: [@serviceticst](https://www.linkedin.com/company/serviceticst)
- [![Instagram](https://img.icons8.com/ios-filled/16/ffffff/instagram-new.png)](https://www.instagram.com/serviceticst) **Instagram**: [@serviceticst](https://www.instagram.com/serviceticst)
- [![Facebook](https://img.icons8.com/ios-filled/16/ffffff/facebook-new.png)](https://www.facebook.com/serviceticst) **Facebook**: [@serviceticst](https://www.facebook.com/serviceticst)
- [![X](https://img.icons8.com/ios-filled/16/ffffff/x.png)](https://x.com/serviceticst) **Twitter**: [@serviceticst](https://x.com/serviceticst)
- [![YouTube](https://img.icons8.com/ios-filled/16/ffffff/youtube-squared.png)](https://youtube.com/c/serviceticst) **YouTube**: [@serviceticst](https://youtube.com/c/serviceticst)
- [![WhatsApp](https://img.icons8.com/ios-filled/16/ffffff/whatsapp.png)](https://whatsapp.com/channel/0029VaAkV3P59PwXAiDepu3N) **WhatsApp Channel**: [Click here](https://whatsapp.com/channel/0029VaAkV3P59PwXAiDepu3N)

[![Service TIC — contact information and social media](https://github.com/user-attachments/assets/17192a13-f0b6-4531-add0-99c7f46c24b0)](https://servicetic.com.br/links/)
