[Português (Brasil)](README.md) | [Português (Portugal)](README.pt_PT.md) | [English](README.en.md) | [Español](README.es.md)

# ST-Custom Login

![Versão](https://img.shields.io/badge/version-3.0.0-blue)
![GLPI](https://img.shields.io/badge/GLPI-10.0.10%2B%20%7C%2011.0.x%20%7C%2012.0.x-0069d9)
![PHP](https://img.shields.io/badge/PHP-%3E%3D%208.3-777bb4)
![Licença](https://img.shields.io/badge/license-GPL--2.0%20or%20later-green)

<img src="pics/service_tic_logo.png" alt="Service TIC Soluções Tecnológicas" width="180">

O **ST-Custom Login**, desenvolvido pela **Service TIC Soluções Tecnológicas**, permite personalizar o ecrã de início de sessão e a identidade visual interna do GLPI, sem modificar ficheiros do núcleo.

A versão **3.0.0** adiciona suporte à série **GLPI 12.0.x**, mantém a compatibilidade declarada com GLPI 10 e 11 e disponibiliza a interface em quatro idiomas.

## 🖥️ Resultado no GLPI 12

### Ecrã de início de sessão personalizado

Aplique a identidade visual da sua empresa ao portal de atendimento, com imagem de fundo, logótipo, textos, cores e posicionamento do painel de autenticação.

![Ecrã de início de sessão personalizado no GLPI 12](docs/screenshots/login-glpi12.webp)

### Interface interna — menu expandido

Personalize o logótipo e o estilo do menu lateral, com cartões, destaques e submenus organizados.

![GLPI 12 com menu lateral expandido e tema Esmeralda](docs/screenshots/menu-expanded.webp)

### Interface interna — menu recolhido

Utilize um logótipo específico para o menu recolhido, mantendo a identidade visual também no modo compacto.

![GLPI 12 com menu lateral recolhido](docs/screenshots/menu-collapsed.webp)

> Capturas de ecrã ilustrativas da série 3.0. Os painéis de indicadores são funcionalidades nativas do GLPI; o plugin personaliza o início de sessão e o menu, não os indicadores.

## ✨ Possibilidades de configuração

### Aparência, menu lateral e textos

- Ativação independente da personalização do início de sessão e da área interna, com um interruptor geral.
- Cor principal, escurecimento do fundo (0% a 80%), posição do painel (esquerda, centro ou direita) e largura máxima.
- Título, subtítulo, texto de autenticação (mostrar, ocultar ou personalizar) e rodapé.
- Efeito visual opcional no menu lateral, com sete temas: Service TIC, Oceano, Esmeralda, Violeta, Ciano, Rubi e Grafite.
- Centralização automática do painel de início de sessão em dispositivos móveis.

![Configuração da aparência, do efeito lateral e dos textos](docs/screenshots/configuration-appearance.webp)

### Imagens, logótipos e favicon

- Imagem de fundo personalizada em 16:9, com pré-visualização, substituição e remoção.
- Logótipos independentes para o início de sessão, o menu expandido e o menu recolhido, com largura e altura configuráveis.
- Favicon personalizado e opção de repor as predefinições.

![Configuração da imagem de fundo, dos logótipos e do favicon](docs/screenshots/configuration-images.webp)

| Recurso | Formatos | Limite |
|---|---|---:|
| Imagem de fundo | PNG, JPEG, WEBP | 12 MiB |
| Logótipos | PNG, JPEG, WEBP | 3 MiB cada |
| Favicon | PNG, JPEG, WEBP, ICO | 1 MiB |

**Imagem de fundo:** 1920 × 1080 (Full HD), 2560 × 1440 (QHD/2K) ou 3840 × 2160 (4K). Recomendamos WEBP ou JPEG em Full HD para melhor desempenho. Logótipos: até 4000 × 4000; favicon: até 1024 × 1024.

## ✅ Compatibilidade e requisitos

| Componente | Versão / requisito |
|---|---|
| GLPI 10 | 10.0.10 e posteriores da série 10.0.x |
| GLPI 11 | 11.0.x |
| **GLPI 12** | **12.0.x** |
| PHP | 8.3 ou superior, respeitando os requisitos do GLPI |
| Extensão PHP | `fileinfo` |
| Idiomas | Português BR, Português PT, Inglês e Espanhol |

A versão 3.0.0 foi validada numa instalação isolada do GLPI 12.0.2, de acordo com o relatório técnico. A compatibilidade com as restantes versões é declarada, não uma garantia de testes completos em todas as combinações. GLPI 12.1.0 e posteriores estão fora do intervalo suportado.

## 📦 Instalação e atualização

1. Descarregue `stcustomlogin-3.0.0.zip` nas [versões oficiais](https://github.com/serviceticst/glpi-plugin-custom_login/releases).
2. Extraia a pasta `customlogin` para o diretório de plugins do GLPI. O ficheiro `setup.php` deve ficar diretamente dentro de `customlogin/`.
3. Aceda a **Configurar > Plug-ins**, instale e ative o ST-Custom Login.
4. Abra as configurações do plugin, personalize a interface e guarde.

**Ao atualizar:** faça uma cópia de segurança da base de dados, da pasta do plugin e de `GLPI_PLUGIN_DOC_DIR/customlogin`. Desative o plugin, substitua a pasta antiga pela nova, atualize se solicitado e volte a ativá-lo. Não desinstale o plugin para atualizar, pois a desinstalação remove as configurações e as imagens.

## 🔐 Segurança

O plugin utiliza permissões nativas do GLPI, proteção dos pedidos de acordo com a versão, validação de imagens e armazenamento privado. Não modifica o núcleo, as permissões de acesso nem os fluxos de autenticação do GLPI. Não necessita de serviços externos para funcionar.

## 🎥 Tutorial e suporte

- [Veja o tutorial do ST-Custom Login no YouTube](https://youtu.be/jWSGLCmjV6Q) (referência de utilização).
- [Histórico de versões (CHANGELOG)](CHANGELOG.md).
- [Comunicar problemas ou sugerir melhorias](https://github.com/serviceticst/glpi-plugin-custom_login/issues).

**Licença:** [GPL-2.0-or-later](LICENSE). Créditos históricos: Original Mod plugin contributors.

Se o plugin foi útil, deixe uma ⭐ no repositório e partilhe com a comunidade GLPI.

***

### Desenvolvido por: Service TIC Soluções Tecnológicas (Developed by: Service TIC Technological Solutions)

- [![E-mail](https://img.icons8.com/ios-filled/16/ffffff/mail.png)](mailto:contato@servicetic.com.br) **E-mail**: [contato@servicetic.com.br](mailto:contato@servicetic.com.br)
- [![Website](https://img.icons8.com/ios-filled/16/ffffff/domain.png)](http://www.servicetic.com.br) **Site**: [www.servicetic.com.br](http://www.servicetic.com.br)
- [![LinkedIn](https://img.icons8.com/ios-filled/16/ffffff/linkedin-circled.png)](https://www.linkedin.com/company/serviceticst) **LinkedIn**: [@serviceticst](https://www.linkedin.com/company/serviceticst)
- [![Instagram](https://img.icons8.com/ios-filled/16/ffffff/instagram-new.png)](https://www.instagram.com/serviceticst) **Instagram**: [@serviceticst](https://www.instagram.com/serviceticst)
- [![Facebook](https://img.icons8.com/ios-filled/16/ffffff/facebook-new.png)](https://www.facebook.com/serviceticst) **Facebook**: [@serviceticst](https://www.facebook.com/serviceticst)
- [![X](https://img.icons8.com/ios-filled/16/ffffff/x.png)](https://x.com/serviceticst) **Twitter**: [@serviceticst](https://x.com/serviceticst)
- [![YouTube](https://img.icons8.com/ios-filled/16/ffffff/youtube-squared.png)](https://youtube.com/c/serviceticst) **YouTube**: [@serviceticst](https://youtube.com/c/serviceticst)
- [![WhatsApp](https://img.icons8.com/ios-filled/16/ffffff/whatsapp.png)](https://whatsapp.com/channel/0029VaAkV3P59PwXAiDepu3N) **Canal WhatsApp**: [Clique aqui](https://whatsapp.com/channel/0029VaAkV3P59PwXAiDepu3N)

[![Service TIC — contactos e redes sociais](https://github.com/user-attachments/assets/17192a13-f0b6-4531-add0-99c7f46c24b0)](https://servicetic.com.br/links/)
