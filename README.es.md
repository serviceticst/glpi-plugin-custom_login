[Português (Brasil)](README.md) | [Português (Portugal)](README.pt_PT.md) | [English](README.en.md) | [Español](README.es.md)

# ST-Custom Login

![Versión](https://img.shields.io/badge/version-3.0.0-blue)
![GLPI](https://img.shields.io/badge/GLPI-10.0.10%2B%20%7C%2011.0.x%20%7C%2012.0.x-0069d9)
![PHP](https://img.shields.io/badge/PHP-%3E%3D%208.3-777bb4)
![Licencia](https://img.shields.io/badge/license-GPL--2.0%20or%20later-green)

<img src="pics/service_tic_logo.png" alt="Service TIC Soluções Tecnológicas" width="180">

**ST-Custom Login**, desarrollado por **Service TIC Soluções Tecnológicas**, permite personalizar la pantalla de inicio de sesión y la identidad visual interna de GLPI sin modificar archivos del núcleo.

La versión **3.0.0** añade soporte para la serie **GLPI 12.0.x**, mantiene la compatibilidad declarada con GLPI 10 y 11 y ofrece la interfaz en cuatro idiomas.

## 🖥️ Resultado en GLPI 12

### Pantalla de inicio de sesión personalizada

Aplica la identidad visual de tu empresa al portal de atención, con imagen de fondo, logotipo, textos, colores y posicionamiento del panel de autenticación.

![Pantalla de inicio de sesión personalizada en GLPI 12](docs/screenshots/login-glpi12.webp)

### Interfaz interna — menú expandido

Personaliza el logotipo y el estilo del menú lateral, con tarjetas, elementos destacados y submenús organizados.

![GLPI 12 con menú lateral expandido y tema Esmeralda](docs/screenshots/menu-expanded.webp)

### Interfaz interna — menú contraído

Utiliza un logotipo específico para el menú contraído, manteniendo la identidad visual también en el modo compacto.

![GLPI 12 con menú lateral contraído](docs/screenshots/menu-collapsed.webp)

> Capturas ilustrativas de la serie 3.0. Los paneles de indicadores son funciones nativas de GLPI; el plugin personaliza el inicio de sesión y el menú, no los indicadores.

## ✨ Opciones de configuración

### Apariencia, menú lateral y textos

- Activación independiente de la personalización del inicio de sesión y del área interna, con un interruptor general.
- Color principal, oscurecimiento del fondo (0 % a 80 %), posición del panel (izquierda, centro o derecha) y anchura máxima.
- Título, subtítulo, texto de autenticación (mostrar, ocultar o personalizar) y pie de página.
- Efecto visual opcional en el menú lateral con siete temas: Service TIC, Océano, Esmeralda, Violeta, Cian, Rubí y Grafito.
- Centrado automático del panel de inicio de sesión en dispositivos móviles.

![Configuración de apariencia, efecto lateral y textos](docs/screenshots/configuration-appearance.webp)

### Imágenes, logotipos y favicon

- Imagen de fondo personalizada en 16:9, con vista previa, sustitución y eliminación.
- Logotipos independientes para el inicio de sesión, el menú expandido y el menú contraído, con anchura y altura configurables.
- Favicon personalizado y opción de restablecer los valores predeterminados.

![Configuración de imagen de fondo, logotipos y favicon](docs/screenshots/configuration-images.webp)

| Recurso | Formatos | Límite |
|---|---|---:|
| Imagen de fondo | PNG, JPEG, WEBP | 12 MiB |
| Logotipos | PNG, JPEG, WEBP | 3 MiB cada uno |
| Favicon | PNG, JPEG, WEBP, ICO | 1 MiB |

**Imagen de fondo:** 1920 × 1080 (Full HD), 2560 × 1440 (QHD/2K) o 3840 × 2160 (4K). Recomendamos WEBP o JPEG en Full HD para un mejor rendimiento. Logotipos: hasta 4000 × 4000; favicon: hasta 1024 × 1024.

## ✅ Compatibilidad y requisitos

| Componente | Versión / requisito |
|---|---|
| GLPI 10 | 10.0.10 y posteriores de la serie 10.0.x |
| GLPI 11 | 11.0.x |
| **GLPI 12** | **12.0.x** |
| PHP | 8.3 o superior, respetando los requisitos de GLPI |
| Extensión de PHP | `fileinfo` |
| Idiomas | Portugués BR, Portugués PT, Inglés y Español |

La versión 3.0.0 fue validada en una instalación aislada de GLPI 12.0.2, según el informe técnico. La compatibilidad con las demás versiones es declarada, no una garantía de pruebas completas en todas las combinaciones. GLPI 12.1.0 y posteriores están fuera del intervalo admitido.

## 📦 Instalación y actualización

1. Descarga `stcustomlogin-3.0.0.zip` desde las [versiones oficiales](https://github.com/serviceticst/glpi-plugin-custom_login/releases).
2. Extrae la carpeta `customlogin` en el directorio de plugins de GLPI. El archivo `setup.php` debe quedar directamente dentro de `customlogin/`.
3. Accede a **Configuración > Complementos**, instala y activa ST-Custom Login.
4. Abre la configuración del plugin, personaliza la interfaz y guarda los cambios.

**Al actualizar:** realiza una copia de seguridad de la base de datos, la carpeta del plugin y `GLPI_PLUGIN_DOC_DIR/customlogin`. Desactiva el plugin, sustituye la carpeta anterior por la nueva, actualiza si se solicita y vuelve a activarlo. No desinstales el plugin para actualizarlo, ya que la desinstalación elimina la configuración y las imágenes.

## 🔐 Seguridad

El plugin utiliza permisos nativos de GLPI, protección de solicitudes según la versión, validación de imágenes y almacenamiento privado. No modifica el núcleo, los permisos de acceso ni los flujos de autenticación de GLPI. No requiere servicios externos para funcionar.

## 🎥 Tutorial y soporte

- [Mira el tutorial de ST-Custom Login en YouTube](https://youtu.be/jWSGLCmjV6Q) (referencia de uso).
- [Historial de versiones (CHANGELOG)](CHANGELOG.md).
- [Notificar problemas o sugerir mejoras](https://github.com/serviceticst/glpi-plugin-custom_login/issues).

**Licencia:** [GPL-2.0-or-later](LICENSE). Créditos históricos: Original Mod plugin contributors.

Si el plugin te resulta útil, deja una ⭐ en el repositorio y compártelo con la comunidad GLPI.

***

### Desarrollado por: Service TIC Soluções Tecnológicas

- [![Correo electrónico](https://img.icons8.com/ios-filled/16/ffffff/mail.png)](mailto:contato@servicetic.com.br) **Correo electrónico**: [contato@servicetic.com.br](mailto:contato@servicetic.com.br)
- [![Sitio web](https://img.icons8.com/ios-filled/16/ffffff/domain.png)](http://www.servicetic.com.br) **Sitio web**: [www.servicetic.com.br](http://www.servicetic.com.br)
- [![LinkedIn](https://img.icons8.com/ios-filled/16/ffffff/linkedin-circled.png)](https://www.linkedin.com/company/serviceticst) **LinkedIn**: [@serviceticst](https://www.linkedin.com/company/serviceticst)
- [![Instagram](https://img.icons8.com/ios-filled/16/ffffff/instagram-new.png)](https://www.instagram.com/serviceticst) **Instagram**: [@serviceticst](https://www.instagram.com/serviceticst)
- [![Facebook](https://img.icons8.com/ios-filled/16/ffffff/facebook-new.png)](https://www.facebook.com/serviceticst) **Facebook**: [@serviceticst](https://www.facebook.com/serviceticst)
- [![X](https://img.icons8.com/ios-filled/16/ffffff/x.png)](https://x.com/serviceticst) **Twitter**: [@serviceticst](https://x.com/serviceticst)
- [![YouTube](https://img.icons8.com/ios-filled/16/ffffff/youtube-squared.png)](https://youtube.com/c/serviceticst) **YouTube**: [@serviceticst](https://youtube.com/c/serviceticst)
- [![WhatsApp](https://img.icons8.com/ios-filled/16/ffffff/whatsapp.png)](https://whatsapp.com/channel/0029VaAkV3P59PwXAiDepu3N) **Canal de WhatsApp**: [Haz clic aquí](https://whatsapp.com/channel/0029VaAkV3P59PwXAiDepu3N)

[![Service TIC — contactos y redes sociales](https://github.com/user-attachments/assets/17192a13-f0b6-4531-add0-99c7f46c24b0)](https://servicetic.com.br/links/)
