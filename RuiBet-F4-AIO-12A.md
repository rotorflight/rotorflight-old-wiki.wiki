The JHEMCU RuiBet F4 AI0 is an F411 based 1-2S AIO with an integrated 12A 4-in-1 BLHeli_S ESC, with 2 serial ports (UART 1, UART 2), a I2C port (SDA and SCL) and an SBUS interface (inverted RX2).

# Configure Resources

After flashing RF with the JHEF411 board, apply custom defaults. Then paste this output of the Rotorflight Target Builder in the CLI:
```
# remove resources
resource MOTOR 1     NONE
resource MOTOR 2     NONE
resource MOTOR 3     NONE
resource MOTOR 4     NONE
resource LED_STRIP 1 NONE
resource I2C_SDA 1   NONE
resource I2C_SCL 1   NONE

# resources
resource MOTOR 1     A09
resource MOTOR 2     A08
resource SERVO 1     A15
resource SERVO 2     B09
resource SERVO 3     B08
resource SERVO 4     NONE

set tail_rotor_mode = MOTORIZED

# timers
timer  A09   AF1     # M1 - pin A09: TIM1 CH2 (AF1)
timer  A08   AF1     # M2/S4 - pin A08: TIM1 CH1 (AF1)
timer  A15   AF1     # S1 - pin A15: TIM2 CH1 (AF1)
timer  B09   AF2     # S2 - pin B09: TIM4 CH4 (AF2)
timer  B08   AF2     # S3 - pin B08: TIM4 CH3 (AF2)

# dma
dma pin A09 0        # M1 - 0: DMA2 Stream 6 Channel 0
dma pin A08 0        # M2/S4 - 0: DMA2 Stream 6 Channel 0
dma pin A15 0        # S1 - 0: DMA1 Stream 5 Channel 3
# No dma on S2 pin and timer
dma pin B08 0        # S3 - 0: DMA1 Stream 7 Channel 2
```

# Start Configuring

Configure your craft by roughly following the configuration steps detailed in the [K110 with Play F4](K110-with-Play-F4) walk-through, and adjust parameters if needed.

TODO: board orientation?