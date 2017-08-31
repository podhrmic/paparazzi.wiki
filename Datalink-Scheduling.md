This page contains information about the datalink scheduling. The motivation is to use a controlled channel (_is this the right name?_), instead of Random Access Channel (RACH). The utilization of RACH is considered to be around 30% of the channel capacity(_citation needed_) because multiple devices are accessing at the same time. For Paparazzi, this utilization is higher, because it is mostly the UAV sending telemetry data to the Ground Control Station (GCS), and the GCS occasionally (less than 1Hz) sends a command or data to the UAV (uplink). The utilization of controlled channel is considered to be around 70% (_citation needed_), so it is much higher.

However, the main motivation for Paparazzi is to allow deterministic response for commands and thus allow sending Radio Control packets from GCS to the UAV with minimal delay. Because currently UAV sends lots of telemetry messages, it can be difficult to send small packets uplink at higher rates (~20Hz). The same issue arises when commands are issued - often the GCS operator has to resend commands to the UAV.

## Request-response
Changing the communication  to a request-response scheme initiated by GCS allows us to send time-critical commands to the UAV periodically. Note that this still doesn't guarantee a delivery, because the channel might be too noisy etc. but it improves the current situation significantly.

We use [RFD 900+ Modem](http://store.rfdesign.com.au/rfd-900p-modem/), but [SiK radio](http://ardupilot.org/copter/docs/common-sik-telemetry-radio.html) could be used too. The scheduling concept is generally independent of the radio modem, as long as the baud rate and the channel timing is similar.

## Requirements
We consider standard baud rate of 57600 baud/s. Typically 10 bauds are needed to transport one byte, so we can achieve transfer rate of up to 5.76kbyte/s. If we assume 70% utilization, we get ~4 kbyte/s as the theoretical maximum. Note that the air rate is slightly faster to allow for channel synchronization etc, but we can approximate with the serial rate.

One byte takes ~0.17ms to transfer, and the longest message we can transfer is 256 bytes long (as defined in [Pprzlink](http://wiki.paparazziuav.org/wiki/Messages_Format#Paparazzi_.22PPRZ.22_standard_message_for_direct_serial_connection)). Thus it can take up to 44 ms to transport one message. 

The [Taranis](https://www.frsky-rc.com/product/taranis-x9d-plus-2/) transmitter sends RC frames at ~20Hz, which should be sufficient to control a quadcopter. Hence we require to send a command message to the UAV every 50ms.

## Protocol
Here is Paparazzi message protocol [Pprzlink](https://github.com/paparazzi/pprzlink):

```
PPRZ-message: ABCxxxxxxxDE
    A PPRZ_STX (0x99)
    B LENGTH (A->E)
    C PPRZ_DATA
      0 SENDER_ID
      1 MSG_ID
      2 MSG_PAYLOAD
      . DATA (messages.xml)
    D PPRZ_CHECKSUM_A (sum[B->C])
    E PPRZ_CHECKSUM_B (sum[ck_a])
```

We define a new datalink message ([github](https://github.com/paparazzi/pprzlink/commit/0a1aecbaea640f5441883a6821030f9e0ab43679)):

```xml
    <message name="CHANNEL" id="158">
      <description>Delay in ms before another command arrives</description>
      <field name="delay" type="uint8"/>
    </message>
```

The message has 7 bytes, and is send at 50ms intervals from GCS. If the GCS needs to send more data (such as [RC_5CH](https://github.com/paparazzi/pprzlink/blob/master/message_definitions/v1.0/messages.xml#L2284) message, 13 bytes) it subtracts the time left after UAV receives the message and before GCS sends another message at 50ms increment.

**Example 1:** CHANNEL takes 1.19ms to send (7bytes), PING takes 1.02 ms to send (6 bytes), so there is 50-1.19-1.02 = 47.79[ms] left in the window. We use 6 ms protection interval on each side, so 47.79-12 = 35.79[ms] window Round down to 35 and send that number as `delay` value. 



**Example**: CHANNEL takes 1.19ms to send (7 bytes), RC_5CH takes 2.21ms (13 bytes), so there is 50-2.21-1.36 = 46.43 ms left in the window. We use 6 ms protection interval on each side, we have 34 (round down) ms for UAV data, so `CHANNEL.delay=34`

The UAV receives the message, and knows that it has 34 ms to sends its own telemetry messages. From the FIFO queue, it will select messages that will fit the window (the protection interval is already calculated), so in theory up to 200 bytes.

**Note:** The interval has to be larger, because if GCS sends 8 bytes of CHANNEL, and the UAV has to send a full-length message (256 bytes) then we need (including the two protection intervals of 6ms) 56ms periods.

**Note 2:** If we assume encryption, then we have 16 byte overhead for CHANNEL message (24bytes), so 59.6ms periods will be needed in the worst case. 60ms = 16Hz which is still sufficient for radio control.

## Encryption
The encryption is optional and does not depend on the scheduling described above. The encryption scheme is based on [Galois Embedded Crypto](https://github.com/GaloisInc/gec) and involves 16 bytes of overhead after the initial key exchange. 

The encrypted pprzlink looks like this:
```
PPRZ-message: ABCxxxxxxxFG
    A PPRZ_STX (0x99) (1 byte)
    B LENGTH (A->E) (1 byte)
      C COUNTER (4 bytes)
        // ciphertext-start
        //  PPRZ_DATA
        D 0 SENDER_ID ( 1byte)
        D 1 MSG_ID (1 byte)
        D 2 MSG_PAYLOAD 
        D . DATA (messages.xml)
        // ciptertext-end
      E tag (12 bytes)
    F PPRZ_CHECKSUM_A (sum[B->D]) (1 byte)
    G PPRZ_CHECKSUM_B (sum[ck_a]) (1 byte)
```

And we indeed need to define new messages for the key exchange:

**Telemetry class:**
```xml
    <message name="KEY_EXCHANGE_UAV" id="254">
      <description>Message for key exchange during crypto initialization</description>
      <field name="type" type="uint8" values="P_AE|P_BE|SIG"/>
      <field name="data" type="uint8[]"/>
    </message>


```

**Datalink class:**
```xml
    <message name="KEY_EXCHANGE_GCS" id="159">
      <description>Message for key exchange during crypto initialization</description>
      <field name="type" type="uint8" values="P_AE|P_BE|SIG"/>
      <field name="data" type="uint8[]"/>
    </message>
```