# LuminaOpt — Catálogo Oficial de Versiones y Mod Loaders

Este repositorio centraliza la matriz de compatibilidad y descargas de **LuminaOpt** para **Fabric**, **NeoForge** y **Forge**, incluyendo soporte de **OpenGL + LuminaShader**, **200 Chunks LOD** y **Vulkan (VulkanMod)**.

> **Instalador Universal Standalone (doble clic `.jar`):** [Descargar LuminaOpt v2.0.0](https://github.com/TRYN28/LuminaOpt/releases/download/v2.0.0/LuminaOpt-2.0.0-mc26.4.1-installer.jar)  
> **Shaderpack Standalone (`LuminaShader.zip`):** [Descargar LuminaShader v2.0.0](https://github.com/TRYN28/LuminaOpt/releases/download/v2.0.0/LuminaShader-2.0.0.zip)  
> **Código Fuente Principal:** [TRYN28/LuminaOpt](https://github.com/TRYN28/LuminaOpt)

---

## Matriz de Versiones (Fabric / NeoForge / Forge)

| Minecraft | Estado | Fabric | NeoForge | Forge | OpenGL + LuminaShader | 200 Chunks LOD | Vulkan (VulkanMod) | Realms |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **26.4.1** | ⭐ Recomendada | ✅ | ✅ | ⚠️ Parcial* | ✅ | ✅ | ⏳ Próximamente | ✅ |
| **26.4** | ✅ Soportada | ✅ | ✅ | ⚠️ Parcial* | ✅ | ✅ | ⏳ Próximamente | ✅ |
| **26.3** | ✅ Soportada | ✅ | ✅ | ⚠️ Parcial* | ✅ | ✅ | ⏳ Próximamente | ✅ |
| **26.2** | ✅ Soportada | ✅ | ✅ | ⚠️ Parcial* | ✅ | ✅ | ⏳ Próximamente | ✅ |
| **26.1.2** | ✅ Soportada | ✅ | ✅ | ⚠️ Parcial* | ✅ | ✅ | ✅ (Fabric) | ✅ |
| **1.21.4** | 📦 LTS | ✅ | ✅ | ⚠️ Parcial* | ✅ | ✅ | ✅ (Fabric) | ✅ |
| **1.21.1** | 📦 LTS | ✅ | ✅ | ⚠️ Parcial* | ✅ | ✅ | ✅ (Fabric) | ✅ |
| **1.20.1** | 📦 Clásica | ✅ | — | ✅ | ✅ | ✅ | ✅ (Fabric) | ✅ |

*\*Nota técnica sobre Forge en 26.x / 1.21.x:* Los motores modernos de renderizado (Sodium, Iris y Distant Horizons) migraron oficialmente a **Fabric** y **NeoForge**. El instalador de LuminaOpt detecta automáticamente las builds disponibles en Modrinth para cada loader.

---

## Catálogo Automático (`versions.json`)
El archivo [`versions.json`](./versions.json) proporciona el índice estructurado consumible por herramientas y launchers.
