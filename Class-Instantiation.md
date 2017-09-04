The class requires no parameters to instantiate using the class constructor. The I2C initialization and search / detect of available memories is performed in the [begin()](https://github.com/SV-Zanshin/MB85_FRAM/wiki/begin()) function call. The I2C is initialized with the Arduino [wire library](https://www.arduino.cc/en/Reference/Wire).

***

### Example:

    MB85_FRAM_Class FRAM;
