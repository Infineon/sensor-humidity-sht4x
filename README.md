# Sensirion SHT40 digital humidity and temperature sensor driver library for ModusToolbox&trade;

## Overview

This library provides functions for interfacing with [SHT40 digital humidity and temperature sensor](https://sensirion.com/products/catalog/SHT40) from Sensirion on PSOC&trade; Edge device.

## Quick start

Follow these steps to add the driver in an application for PSOC&trade; Edge AI Kit.

1. Create a [PSOC&trade; Edge MCU: Empty application](https://github.com/Infineon/mtb-example-psoc-edge-empty-app) by following "Create a new application" section in [AN235935](https://www.infineon.com/AN235935) – Getting started with PSOC&trade; Edge E84 MCU on ModusToolbox&trade; application note.

2. Add the *sensor-humidity-sht4x* library to the application using Library Manager

3. Place the following code in the main.c file of the non-secure application of your project (proj_cm33_ns) to read humidity and temperature values.

    ```cpp
    #include "cybsp.h"
    #include "mtb_hal.h"
    #include "retarget_io_init.h"
    #include "mtb_sht4x.h"

    cy_stc_scb_i2c_context_t i2c_controller_context;
    mtb_hal_i2c_t CYBSP_I2C_CONTROLLER_hal_obj;

    int main(void)
    {
        cy_rslt_t result = CY_RSLT_SUCCESS;
        int32_t humidity;
        int32_t temperature;

        /* Initializes the device and board peripherals. */
        result = cybsp_init();

        /* Board initialization failed. Stops program execution. */
        if (CY_RSLT_SUCCESS != result)
        {
            CY_ASSERT(0);
        }

        /* Enables global interrupts. */
        __enable_irq();

        /* Initializes retarget-io middleware. */
        init_retarget_io();

        /* Initializes I2C. */
        result = Cy_SCB_I2C_Init(CYBSP_I2C_CONTROLLER_HW,
                                &CYBSP_I2C_CONTROLLER_config,
                                &i2c_controller_context);

        if (CY_RSLT_SUCCESS != result)
        {
            CY_ASSERT(0);
        }

        Cy_SCB_I2C_Enable(CYBSP_I2C_CONTROLLER_HW);

        /* Setting up the HAL object that corresponds to the I2C driver. */
        result = mtb_hal_i2c_setup(&CYBSP_I2C_CONTROLLER_hal_obj,
                                &CYBSP_I2C_CONTROLLER_hal_config,
                                &i2c_controller_context,
                                NULL);

        if (CY_RSLT_SUCCESS != result)
        {
            CY_ASSERT(0);
        }

        /* Initializes and configure the sensor. */
        result = mtb_sht4x_init(&CYBSP_I2C_CONTROLLER_hal_obj, MTB_SHT40_ADDRESS_DEFAULT);
        if (CY_RSLT_SUCCESS != result)
        {
            CY_ASSERT(0);
        }
        
        for (;;)
        {
            /* Gets the humidity and temperature data and prints the results to the UART terminal. */
            result = mtb_sht4x_measure_high_precision(&CYBSP_I2C_CONTROLLER_hal_obj, &temperature,
                                                    &humidity);
            if (CY_RSLT_SUCCESS != result)
            {
                CY_ASSERT(0);
            }
            else
            {
                printf("Humidity    : %ld milli RH\r\n", (long)humidity);
                printf("Temperature : %ld milli degC\r\n\r\n", (long)temperature);
            }
            Cy_SysLib_Delay(1000);
        }
    }
    ```

## More information

For more information, see the following documents:

* [API reference guide](./api_reference.md)
* [ModusToolbox&trade; software environment, quick start guide, documentation, and videos](https://www.infineon.com/modustoolbox)
* [AN239191](https://www.infineon.com/AN239191) – Getting started with graphics on PSOC&trade; Edge MCU
* [Infineon Technologies AG](https://www.infineon.com)


---
© 2025, Cypress Semiconductor Corporation (an Infineon company) or an affiliate of Cypress Semiconductor Corporation.
