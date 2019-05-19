Running `unit-tests-client.c` and `unit-tests-server.c`: ./unit-tests-client rtu

Baud rate should be changed in the code, together with port, parity etc.

With the original code, collisions occur in the bus, to correct it a delay (usleep(1000)) was introduced before processing the dataframe on the server (above if (query[header_length] == 0x03))

Snapshot with collisions:

![Bus Collision before adding delay on server](https://github.com/marcosgatcomputer/pylibmodbus/blob/master/rpi_chip_tests/collision.BMP)

Note magenta trace (server Drive Enable) going high before the yellow (client Drive Enable) goes low. The collision is obvious from the bus signal (cyan), where the last bits are attenuated while the server tries to write on the bus before its turn.

After the delay was added the tests run OK, see for instance:

![Modbus RTU working fine](https://github.com/marcosgatcomputer/pylibmodbus/blob/master/rpi_chip_tests/modbus_ok_1.BMP)

See also log file:

[unit-tests-client.c log](https://github.com/marcosgatcomputer/pylibmodbus/blob/master/rpi_chip_tests/client_log_chip.txt)


### Notes:
-For Pocket CHIP, the original libmodbus library was not able to open the correct files on /sys/class/gpio due to the size of the pin number (1015, 1016, etc, instead of 17 for Rpi). The library with the bug solved is in the `libmodbus_CHIP` folder. Compile and install from there. This fix might work for other hardware with similar GPIO pin numbers.

-The modified client and server files are in the `libmodbus_client_server_tests` folder.