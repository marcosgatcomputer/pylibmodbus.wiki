Running `unit-tests-client.c` and `unit-tests-server.c`: ./unit-tests-client rtu

Baud rate should be changed in the code, together with port, parity etc.

With the original code, collisions occur in the bus, to correct it a delay (usleep(1000)) was introduced before processing the dataframe on the server (above if (query[header_length] == 0x03))

Snapshot with collisions:
