## 4.2 API message specification

The API messages supported by **HBee24** are described in this section.

### API type ID `0x01`: Set Coordinator (command)

- **Direction:** Host → HBee24 (Coordinator)
- This API message determines the operation mode of the network coordinator.
- HBee24 operates in two modes: **Install mode** and **Operation mode**.
- New devices can join the network in **Install mode**, but not in **Operation mode**.
- The host may allow new devices to join the network during operation by changing the mode from **Operation mode** to **Install mode**.

| Field | Description |
|---|---|
| API Type ID | `0x01` |
| Message Name | Set Coordinator |
| Message Type | Command |
| Direction | Host → HBee24 (Coordinator) |
| Mode 1 | Install mode |
| Mode 2 | Operation mode |
| Join Permission | Allowed only in Install mode |
| Note | To allow a new device to join during operation, the host must switch the coordinator to Install mode. |

#### Payload

| Byte | Field | Size | Description |
|---|---|---:|---|
| 0 | API Type ID | 1 byte | `0x01` |
| 1 | Mode | 1 byte | `0x00`: Operation mode, `0x01`: Install mode |

<table style="border-collapse: collapse; width: 100%;">
  <thead>
    <tr>
      <th colspan="2" style="border: 1px solid #999; padding: 8px; text-align: left;">Frame Fields</th>
      <th style="border: 1px solid #999; padding: 8px; text-align: left;">Offset</th>
      <th style="border: 1px solid #999; padding: 8px; text-align: left;">Example</th>
      <th style="border: 1px solid #999; padding: 8px; text-align: left;">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="2" style="border: 1px solid #999; padding: 8px;">Start Delimiter</td>
      <td style="border: 1px solid #999; padding: 8px;">0</td>
      <td style="border: 1px solid #999; padding: 8px;">0x7E</td>
      <td style="border: 1px solid #999; padding: 8px;"></td>
    </tr>
    <tr>
      <td rowspan="2" style="border: 1px solid #999; padding: 8px;">Length</td>
      <td style="border: 1px solid #999; padding: 8px;">MSB</td>
      <td style="border: 1px solid #999; padding: 8px;">1</td>
      <td style="border: 1px solid #999; padding: 8px;">0x00</td>
      <td rowspan="2" style="border: 1px solid #999; padding: 8px;">Data length in bytes. The example indicates 3-byte data.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #999; padding: 8px;">LSB</td>
      <td style="border: 1px solid #999; padding: 8px;">2</td>
      <td style="border: 1px solid #999; padding: 8px;">0x03</td>
    </tr>
    <tr>
      <td rowspan="3" style="border: 1px solid #999; padding: 8px;">Data</td>
      <td style="border: 1px solid #999; padding: 8px;">API Type ID</td>
      <td style="border: 1px solid #999; padding: 8px;">3</td>
      <td style="border: 1px solid #999; padding: 8px;">0x02</td>
      <td style="border: 1px solid #999; padding: 8px;"></td>
    </tr>
    <tr>
      <td style="border: 1px solid #999; padding: 8px;">Result</td>
      <td style="border: 1px solid #999; padding: 8px;">4</td>
      <td style="border: 1px solid #999; padding: 8px;">0xA5</td>
      <td style="border: 1px solid #999; padding: 8px;">
        Response to Set Coordinator Command: ACK/NACK<br>
        * 0xA5 - ACK<br>
        * 0x5A - NACK
      </td>
    </tr>
    <tr>
      <td style="border: 1px solid #999; padding: 8px;">Code</td>
      <td style="border: 1px solid #999; padding: 8px;">5</td>
      <td style="border: 1px solid #999; padding: 8px;">0x00</td>
      <td style="border: 1px solid #999; padding: 8px;">
        Status code for the response. In case of ACK, the code is 0x00.<br>
        Supported values include the following:<br>
        * 0x00 - Success<br>
        * 0xF1 - Wrong parameters (e.g., Network mode 0xFF)
      </td>
    </tr>
    <tr>
      <td colspan="2" style="border: 1px solid #999; padding: 8px;">Checksum</td>
      <td style="border: 1px solid #999; padding: 8px;">6</td>
      <td style="border: 1px solid #999; padding: 8px;">0x58</td>
      <td style="border: 1px solid #999; padding: 8px;"></td>
    </tr>
  </tbody>
</table>