# drones-backup

Este repositorio contiene respaldos de configuraciones CLI de Betaflight para diferentes drones. Cada carpeta corresponde a un modelo de dron y contiene archivos de texto exportados desde Betaflight configurator.

## Estructura

- `tiny-air65-1/`
- `tiny-mobula6-hdzero-lux/`
- `tiny-t-motor-weBleed/`

Cada carpeta incluye archivos `.txt` con la configuración CLI exportada.

## Uso

Puedes restaurar la configuración de un dron siguiendo estos pasos:

1. Abre Betaflight Configurator.
2. Conecta el dron correspondiente.
3. Ve a la pestaña "CLI".
4. Copia y pega el contenido del archivo `.txt` correspondiente.
5. Presiona Enter para aplicar los comandos.

## Comandos útiles de Betaflight

- **Crash Recovery**  
  Activa la recuperación tras un accidente:
  ```
  set crash_recovery = ON
  save
  ```

- **Guardar configuración actual**
  ```
  diff all
  ```

- **Restaurar configuración desde backup**
  Copia y pega el contenido del archivo de backup en la CLI.

- **Reiniciar el controlador de vuelo**
  ```
  reboot
  ```

Consulta la [documentación oficial de Betaflight](https://betaflight.com/docs/) para más comandos