# Sensirion SHT40 digital humidity and temperature sensor driver library API reference guide

## General description

A basic set of APIs for interacting with Sensirion SHT40 humidity and temperature sensor. 

For more information about the SHT40 digital humidity and temperature sensor, see [Sensirion SHT40 digital humidity and temperature sensor](https://sensirion.com/products/catalog/SHT40).

## Code snippets

### Snippet 1: Humidity sensor driver initialization and de-initialization 

The following snippet initializes the I2C and SHT40, and then does the configuration of the SHT40 sensor.

```
/* Initializes the I2C master interface for the SHT40 humidity sensor. */
result = Cy_SCB_I2C_Init(CYBSP_I2C_CONTROLLER_HW,
         &CYBSP_I2C_CONTROLLER_config,
         &CYBSP_I2C_CONTROLLER_context);

if(CY_RSLT_SUCCESS != result)
{
   CY_ASSERT(0);
}

Cy_SCB_I2C_Enable(CYBSP_I2C_CONTROLLER_HW);


/* Setting up the HAL object that corresponds to the I2C driver. */
result = mtb_hal_i2c_setup(&CYBSP_I2C_CONTROLLER_hal_obj,
         &CYBSP_I2C_CONTROLLER_hal_config,
         &CYBSP_I2C_CONTROLLER_context,
         NULL);

if(CY_RSLT_SUCCESS != result)
{
   CY_ASSERT(0);
}


/* Initializes and configures the sensor. */
result = mtb_sht4x_init(&CYBSP_I2C_CONTROLLER_hal_obj, MTB_SHT40_ADDRESS_DEFAULT);
if (CY_RSLT_SUCCESS != result)
{
   CY_ASSERT(0);
}

```


### Snippet 2: Read humidity and temperature data

The following snippet shows how to read the humidity and temperature data.

```
result = mtb_sht4x_measure_high_precision(&CYBSP_I2C_CONTROLLER_hal_obj, &temperature, &humidity);
if (CY_RSLT_SUCCESS != result)
{
   CY_ASSERT(0);
}
```


## Enumerations

Enumeration used for selecting an I2C address.

```
typedef enum
{
   /** Uses the default addresses for the SHT35 sensors (0x44). */
   MTB_SHT40_ADDRESS_DEFAULT  = SHT40_I2C_ADDR_44,
   MTB_SHT40_ADDRESS_SEC      = SHT40_I2C_ADDR_45
} mtb_sht40_address_t;
```


## Functions

cy_rslt_t `mtb_sht4x_init(mtb_hal_i2c_t* i2c_instance, mtb_sht40_address_t i2c_address)`
- Initializes the I2C instance and configures the SHT40 humidity sensor

cy_rslt_t `mtb_sht4x_measure_high_precision(mtb_hal_i2c_t* i2c_instance, int32_t* temperature, int32_t* humidity)`
- Single shot measurement with high precision

cy_rslt_t `mtb_sht4x_measure_medium_precision(mtb_hal_i2c_t* i2c_instance, int32_t* temperature, int32_t* humidity)`
- Single shot measurement with medium precision

cy_rslt_t `mtb_sht4x_measure_low_precision(mtb_hal_i2c_t* i2c_instance, int32_t* temperature, int32_t* humidity)`
- Single shot measurement with low precision

cy_rslt_t `mtb_sht4x_soft_reset(mtb_hal_i2c_t* i2c_instance)`
- Performs a soft reset

void `mtb_sht4x_free(mtb_hal_i2c_t* i2c_instance)`
- Frees up any resources allocated by `mtb_sht4x_init()`

cy_rslt_t `mtb_sht4x_measure_nonblocking(int32_t* temperature, int32_t* humidity)`
- This is the non-blocking API to read sensor data
- Note: This API should be preceded by `mtb_sht4x_measurement_init()` API. The application code must also ensure a delay of ~10 msec between two API calls.

void `mtb_sht4x_measurement_init(uint8_t cmd)`
- Send the measurement initialization command based on precision

## Function documentation

#### mtb_sht4x_init

- cy_rslt_t `mtb_sht4x_init(mtb_hal_i2c_t* i2c_instance, mtb_sht40_address_t i2c_address)`

  **Summary:** This function initializes the I2C instance and configures the SHT40.

  **Parameter**

   Parameters            |  Description       
   :-------              |  :------------
   [in] i2c_instance    |  Pointer to an initialized I2C object
   [in] i2c_address    |  I2C address to use when communicating with the sensor

   <br>

  **Return**
  - cy_rslt_t: Status of execution

#### mtb_sht4x_measure_high_precision

- cy_rslt_t `mtb_sht4x_measure_high_precision(mtb_hal_i2c_t* i2c_instance, int32_t* temperature, int32_t* humidity)`

  **Summary:** Single shot measurement with high precision.
 
  **Parameter**

   Parameters            |  Description       
   :-------              |  :------------
   [in] i2c_instance    |  Pointer to an initialized I2C object
   [in] temperature    |  Measured temperature in milli degree Celsius
   [in] humidity    |  Measured humidity in milli percent RH

   <br>

  **Return**
  - cy_rslt_t: Status of execution

#### mtb_sht4x_measure_medium_precision

- cy_rslt_t `mtb_sht4x_measure_medium_precision(mtb_hal_i2c_t* i2c_instance, int32_t* temperature, int32_t* humidity)`

  **Summary:** Single shot measurement with medium precision.
 
  **Parameter:**
 
   Parameters            |  Description       
   :-------              |  :------------
   [in] i2c_instance    |  Pointer to an initialized I2C object
   [in] temperature    |  Measured temperature in milli degree Celsius
   [in] humidity    |  Measured humidity in milli percent relative humidity (RH)
   

   <br>

   **Return**
   - cy_rslt_t: Status of execution

#### mtb_sht4x_measure_low_precision

- cy_rslt_t `mtb_sht4x_measure_low_precision(mtb_hal_i2c_t* i2c_instance, int32_t* temperature, int32_t* humidity)`

  **Summary:** Single shot measurement with low precision.
  
  **Parameter**

   Parameters            |  Description       
   :-------              |  :------------
   [in] i2c_instance    |  Pointer to an initialized I2C object
   [in] temperature    |  Measured temperature in milli degree Celsius
   [in] humidity    |  Measured humidity in milli percent RH
   
   <br>

  **Return**
  - cy_rslt_t: Status of execution

#### mtb_sht4x_soft_reset

- cy_rslt_t `mtb_sht4x_soft_reset(mtb_hal_i2c_t* i2c_instance)`

  **Summary:** Performs a soft reset.
  
  **Parameter**

   Parameters            |  Description       
   :-------              |  :------------
   [in] i2c_instance    |  Pointer to an initialized I2C object

   <br>
 
   **Return**
   - cy_rslt_t: Status of execution

#### mtb_sht4x_free

- void `mtb_sht4x_free(mtb_hal_i2c_t* i2c_instance)`

  **Summary:** Frees up any resources allocated by mtb_sht4x_init().
  
  **Parameter**

   Parameters            |  Description       
   :-------              |  :------------
   [in] i2c_instance    |  Pointer to an initialized I2C object

   <br>

#### mtb_sht4x_measure_nonblocking

- cy_rslt_t `mtb_sht4x_measure_nonblocking(int32_t* temperature, int32_t* humidity)`

  **Summary:** This is the non-blocking API to read sensor data.
  
  **Note:** This API should be preceded by `mtb_sht4x_measurement_init()` API. The application code must also ensure a delay of ~10 msec between two API calls.

  **Parameter**

   Parameters            |  Description       
   :-------              |  :------------
   [in] temperature    |  Pointer to temperature
   [in] humidity    |  Pointer to humidity   

   <br>
 
   **Return**
   - cy_rslt_t: Status of execution

#### mtb_sht4x_measurement_init

- void `mtb_sht4x_measurement_init(uint8_t cmd)`

  **Summary:** Send the measurement initialization command based on precision.
  
  **Parameter**

   Parameters            |  Description       
   :-------              |  :------------
   [in] cmd    |  Measurement initialization command based on precision

   <br>


---
© 2025, Cypress Semiconductor Corporation (an Infineon company) or an affiliate of Cypress Semiconductor Corporation.
