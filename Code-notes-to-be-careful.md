"static whatever x, y;" makes also y static


Don't put floats in Q_memset, only ints or result can be wrong.
`Q_memset(nextTempEntityDisplayTime, 0, sizeof nextTempEntityDisplayTime);
Q_memset(nextHUDChannelTime, 0, sizeof nextHUDChannelTime);`