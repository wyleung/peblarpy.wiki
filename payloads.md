# Auth login

## Payload
```json
{
   "Password": "secrettoken",
   "PersistentSession": false
}
```
## Response

HTTP Status=204 No Content

# Auth status

## Response
```json
{
   "Active" : true
}

```

# System info

## Response

```json
{
	"CanChangeChargingPhases" : true,
	"CanChargeSinglePhase" : true,
	"CanChargeThreePhases" : true,
	"CustomerId" : "PBLR-000XXXX",
	"EthMacAddr" : "00:0F:11:XX:XX:XX",
	"FwIdent" : "1.5.1+1+WL-1",
	"Hostname" : "PBLR-000XXXX",
	"HwFixedCableRating" : 32,
	"HwFwCompat" : "wlac-2",
	"HwHas4pRelay" : false,
	"HwHasBop" : true,
	"HwHasBuzzer" : true,
	"HwHasDualSocket" : false,
	"HwHasEthernet" : true,
	"HwHasLed" : true,
	"HwHasLte" : true,
	"HwHasMeter" : true,
	"HwHasMeterDisplay" : true,
	"HwHasPlc" : false,
	"HwHasRfid" : true,
	"HwHasRs485" : true,
	"HwHasSocket" : false,
	"HwHasTpm" : true,
	"HwHasWlan" : true,
	"HwMaxCurrent" : 32,
	"HwOneOrThreePhase" : 3,
	"MainboardPn" : "6004-2300-7700",
	"MainboardSn" : "XX-XX-XXX-XXX",
	"MeterFwIdent" : "736x00",
	"PlcMacAddr" : null,
	"ProductModelName" : "WLAC1-H22R0WELMCR00",
	"ProductPn" : "6004-2300-8101",
	"ProductSn" : "24-00-X00-XXX",
	"ProductVendorName" : "Peblar",
	"WlanApMacAddr" : "00:0F:11:XX:XX:XX",
	"WlanStaMacAddr" : "00:0F:11:XX:XX:XX"
}
```