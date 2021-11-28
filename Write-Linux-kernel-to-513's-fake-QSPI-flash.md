## Fake QSPI clock requirements

1. The speed of QSPI clock must less than 15 MHz. According to the FSBL, I force set the clock frequency at 12500000.
BTW, the sqi work on mode 3.
2. The fake QSPI Flash define a special read command 0x13 (the normal is 0x03).

## Steps of upload

1. Upload the `BOOT.BIN` at QSPI Flash address `0x0`
2. Upload the `image.ub` at QSPI Flash address '0x140000`
