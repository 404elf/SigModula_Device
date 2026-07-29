# AGENTS

## Project Overview
- MCU: STM32F407ZGT6 (HSE 25MHz)
- IDE/Toolchain: Keil MDK, Arm Compiler 5
- Firmware package: STM32Cube FW F4 V1.28.3

## Repository Structure
- `BSP/`: low-level board drivers
- `APP/`: application/business logic
- `Core/`, `Drivers/`: STM32 generated framework code
- `MDK-ARM/`: Keil project files (`Project.uvprojx`)

## Development Notes
- Keep changes minimal and targeted.
- Prefer preserving existing coding style and file organization.
- This repository currently has no standalone CLI/unit-test workflow.
