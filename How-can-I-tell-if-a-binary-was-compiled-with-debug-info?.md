## Linux

Check whether it contains the .debug... sections:  
```sh
$ readelf -S <binary> | grep .debug
  [30] .debug_info       PROGBITS         0000000000000000  0001404c
  [31] .debug_abbrev     PROGBITS         0000000000000000  0003ddbe
  [32] .debug_aranges    PROGBITS         0000000000000000  0003f81f
  [33] .debug_ranges     PROGBITS         0000000000000000  00041c0f
  [34] .debug_line       PROGBITS         0000000000000000  000440af
  [35] .debug_str        PROGBITS         0000000000000000  00048e3b
```

## macOS
