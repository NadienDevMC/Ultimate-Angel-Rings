# Changelog

## 1.0.3 

### Fixed

- **The game no longer fails to load with Curios 17.** The mod only accepted Curios 16, so it showed
  "requires curios 16.0.0 or above, and below 17" on Minecraft 26.3
  ([#2](https://github.com/NadienDevMC/Ultimate-Angel-Rings/issues/2)). Now requires Curios 17.0.2 or
  newer and NeoForge 26.3.0.97 or newer.
- The issue tracker link in the mod list now points to the right repository.

## 1.0.3 (Español)

### Corregido

- **El juego ya no falla al cargar con Curios 17.** El mod solo aceptaba Curios 16 y en Minecraft 26.3
  mostraba "requires curios 16.0.0 or above, and below 17"
  ([#2](https://github.com/NadienDevMC/Ultimate-Angel-Rings/issues/2)). Ahora requiere Curios 17.0.2 o
  superior y NeoForge 26.3.0.97 o superior.
- El enlace para reportar errores de la lista de mods ahora apunta al repositorio correcto.

## 1.0.2 

### Added

- **Server config to limit horizontal flight speed.** New `ultimateangelring-server.toml` with
  `maxHorizontalSpeed` (blocks per second, `0` = unlimited, the default). It only limits horizontal
  speed while flying with the Angel Ring, so vertical speed is untouched and players can still build
  upwards comfortably. Elytra, creative and spectator are never affected. The value is synced from the
  server to every client.

## 1.0.2 (Español)

### Añadido

- **Configuración de servidor para limitar la velocidad horizontal de vuelo.** Nuevo archivo
  `ultimateangelring-server.toml` con `maxHorizontalSpeed` (bloques por segundo, `0` = sin límite, el
  valor por defecto). Solo limita la velocidad horizontal al volar con el Angel Ring, así que la
  vertical no cambia y se puede seguir construyendo hacia arriba. Los élitros, el creativo y el
  espectador nunca se ven afectados. El valor se sincroniza del servidor a todos los clientes.
