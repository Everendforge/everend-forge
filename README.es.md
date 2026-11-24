<p align="center"><img src="assets/everend-forge-logo-on-light.png" width="120" alt="Marca Everend Forge"></p>

<h1 align="center">Everend Forge</h1>
<p align="center">Tres aplicaciones gratuitas y open source para crear mundos, narrativas ramificadas y publicaciones.<br>Everend Forge Suite es el producto integrado, privado y comercial.</p>

<p align="center"><a href="README.md">English</a> · <a href="https://website-everend-forge.pages.dev/">Sitio del producto</a> · <a href="https://github.com/SoleipDreams/everend-forge-worldnotion/releases/latest">Descargar WorldNotion</a> · <a href="https://github.com/SoleipDreams/everend-forge-pathbranching/releases/latest">Descargar PathBranching</a> · <a href="https://github.com/SoleipDreams/everend-forge-compendium/releases/latest">Descargar Compendium</a></p>

## Empieza aquí

- [Roadmap](ROADMAP.md)
- [Arquitectura](docs/Docs/architecture.md)
- [Mapa de repositorios](docs/Docs/repo-map.md)
- [Modelo de negocio](docs/Docs/monetization.md)
- [Cómo contribuir](CONTRIBUTING.md)
- [Licencias](LICENSE) y [política de marca](TRADEMARKS.md)

## Aplicaciones

| Aplicación | Para qué sirve | Descargar |
|---|---|---|
| [WorldNotion](https://github.com/SoleipDreams/everend-forge-worldnotion) | Crear y organizar canon en una bóveda local de Markdown. | [Releases](https://github.com/SoleipDreams/everend-forge-worldnotion/releases/latest) |
| [PathBranching](https://github.com/SoleipDreams/everend-forge-pathbranching) | Diseñar historias interactivas y exportar paquetes runtime. | [Releases](https://github.com/SoleipDreams/everend-forge-pathbranching/releases/latest) |
| [Compendium](https://github.com/SoleipDreams/everend-forge-compendium) | Publicar una enciclopedia estática para compartir. | [Releases](https://github.com/SoleipDreams/everend-forge-compendium/releases/latest) |

~~~mermaid
flowchart LR
  A[WorldNotion: canon] --> B[PathBranching: decisiones]
  B --> C[Paquete runtime]
  A --> D[Compendium: publicación]
  B --> D
~~~

## Cómo encajan

Cada aplicación funciona por separado y conserva el contenido en formatos portables. La Suite opcional integra las tres en un escritorio con flujo unificado, activación, actualizaciones y soporte. Comprar la Suite no cambia las licencias open source de las aplicaciones.

Repositorios de apoyo: [Everend Spec](https://github.com/SoleipDreams/everend-forge-specs), [Plugins](https://github.com/SoleipDreams/everend-forge-plugins) y [mundo de demostración](https://github.com/SoleipDreams/everend-forge-demworld).

## Licencias

El código de las aplicaciones está bajo MIT o Apache-2.0, a elección de quien lo recibe; la documentación usa CC BY 4.0 cuando así se indica. Conserva los avisos legales requeridos al redistribuir. Los nombres y logotipos Everend tienen una política separada en [TRADEMARKS.md](TRADEMARKS.md).

## Apoyo

Si Everend Forge te resulta útil, puedes apoyar su desarrollo en [Ko-fi](https://ko-fi.com/heinzdbv).
