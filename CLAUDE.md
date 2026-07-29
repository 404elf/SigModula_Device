# CLAUDE

## Environment
- Target platform: STM32F407ZGT6
- Build environment: Keil MDK (Arm Compiler 5)
- Cube firmware baseline: STM32Cube FW F4 V1.28.3

## Code Layout
- Application logic in `APP/`
- Board support code in `BSP/`
- Generated STM32 framework code in `Core/` and `Drivers/`
- Keil project in `MDK-ARM/Project.uvprojx`

## Change Policy
- Make surgical changes only.
- Avoid unrelated refactors.
- Follow the existing style in nearby files.
