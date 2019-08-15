References:

KICKR API:
http://developers.wahooligan.com/android

`com.wahoofitness.connector.conn.characteristics.CPMCPW_Helper` method `sendSetErgMode` contains
```
byte[] data = CPMCPWR_SetModeErgPacket.encodeRequest(powerWatts);
BTLEQueueResult res = this.executeWriteCommand(data, com.wahoofitness.connector.packets.Packet.Type.CPMCP
```

`encodeRequest` encodes the packet like so:
```
byte[] data = new byte[]{CPMCPW_OpCode.TRAINER_SET_ERG_MODE.getCode(), (byte)watts, (byte)(watts >> 8)};
```
`TRAINER_SET_ERG_MODE` is `66`