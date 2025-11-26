# Stuff for Home Assistant

This repository contains a collection of items I have created or modified for **Home Assistant**, aimed at enhancing home automation. It includes **blueprints** and (in the future) **scripts** to customize and improve Home Assistant functionality.

## Contents

### Blueprints

#### 1. `Actions on On, Off or Unavailable` (on_off_unavailable.yaml)

This blueprint allows you to execute actions when an entity is in the **on**, **off**, or **unavailable** state. It’s helpful for creating automations that depend on a specific entity's state without needing complex logic. This blueprint is based on "Simple Boolean Actions" (https://community.home-assistant.io/t/simple-boolean-actions/908482)

##### Features:
- Allows specifying actions to take when an entity is in **on**, **off**, or **unavailable** states.
- Actions are optional

#### 2. `thermo_on_off_door`

This blueprint is designed to automate thermostat behavior based on a door sensor's state. When the door is activated, it turns off the thermostat; when the door is deactivated, it restores the thermostat to its previous state.

##### Features:
- Turns off the thermostat when the door sensor is triggered.
- Restores the thermostat to its previous state when the door sensor is deactivated.

## Contributions

If you have any suggestions or improvements for any of the blueprints, feel free to open a **pull request** or an **issue**. Contributions are welcome!

## License

This project is licensed under the [GPL-3 License](LICENSE).
