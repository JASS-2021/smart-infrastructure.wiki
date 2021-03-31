Initial conditions:
Raspberry Pi with current docker image A (DI_A), new update for docker image B (DI_B).
Theoretical instances on the Raspberry Pi 1 and 2 (DC_1, DC_2).
DC_1 running with DI_A, DC_2 inactive. DC_1 used for active service.

1. **Github**: Change on `trunk`
2. **Github**: Build and Test
3. **Github**: `docker build`
4. **Github**: push to image registry
5. **Github**: Notify Broker on Raspberry Pi
6. **Broker**: Download DI_B, start DC_2 with DI_A
7. **Broker**: Wait for DC_2 start-up finished
8. **Broker**: Sync DC_1 to DC_2
9. **Broker**: Switch to DC_2 for active service
10. **Broker**: shutdown DC_1, restart DC_1 with DI_B
11. **Broker**: Wait for DC_1 start-up finished
12. **Broker**: Switch to DC_1 for active service
12. **Broker**: shutdown DC_2, Delete DI_A