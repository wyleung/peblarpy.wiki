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

# Config user

## Payload

### Patch
```json
{
   "UserDefinedChargeLimitCurrent": 17
}
```

```json
{SolarChargingEnable: false}
```

```json
{"SolarChargingEnable":true,"SolarChargingMode":"MaxSolar"}
```


```json
{SolarChargingMode: "OptimizedSolar"}
```


```json
{SolarChargingMode: "PureSolar"}
```

## Response
```json
{
	"BopFallbackCurrent" : 8000,
	"BopHomeWizardAddress" : "",
	"BopSource" : "ct",
	"BopSourceParameters" : "{}",
	"ConnectedPhases" : 3,
	"CurrentCtrlBopCtType" : "CTK05-14",
	"CurrentCtrlBopEnable" : true,
	"CurrentCtrlBopFuseRating" : 25,
	"CurrentCtrlFixedChargeCurrentLimit" : 20,
	"GroundMonitoring" : true,
	"GroupLoadBalancingEnable" : false,
	"GroupLoadBalancingFallbackCurrent" : 6,
	"GroupLoadBalancingMaxCurrent" : 0,
	"GroupLoadBalancingRole" : "",
	"HmiBuzzerVolume" : 4,
	"HmiLedIntensityManual" : 100,
	"HmiLedIntensityMax" : 100,
	"HmiLedIntensityMin" : 1,
	"HmiLedIntensityMode" : "Auto",
	"LocalSmartChargingAllowed" : true,
	"PhaseRotation" : "RST",
	"PredefinedCpoName" : "",
	"ScheduledChargingAllowed" : true,
	"ScheduledChargingEnable" : false,
	"SeccOcppActive" : false,
	"SeccOcppUri" : "",
	"SessionManagerChargeWithoutAuth" : false,
	"SolarChargingAllowed" : true,
	"SolarChargingEnable" : false,
	"SolarChargingMode" : "OptimizedSolar",
	"SolarChargingSource" : "homewizard",
	"SolarChargingSourceParameters" : "{\"address\":\"p1meter-00XX00\"}",
	"TimeZone" : "Europe/Amsterdam",
	"UserDefinedChargeLimitCurrent" : 16,
	"UserDefinedChargeLimitCurrentAllowed" : true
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

# Statistics session

## Response

```json
{
	"data" : 
	[
		{
			"averagePower" : 
			[
				0,
				0,
				0
			],
			"timestamp" : "2024-07-01T14:56:24Z"
		},
		{
			"averagePower" : 
			[
				0,
				0,
				0
			],
			"timestamp" : "2024-07-01T14:52:35Z"
		},
		{
			"averagePower" : 
			[
				0,
				0,
				0
			],
			"timestamp" : "2024-07-01T14:47:35Z"
		},
		{
			"averagePower" : 
			[
				0,
				0,
				0
			],
			"timestamp" : "2024-07-01T14:42:35Z"
		},
		{
			"averagePower" : 
			[
				0,
				0,
				0
			],
			"timestamp" : "2024-07-01T14:37:35Z"
		},
		{
			"averagePower" : 
			[
				0,
				0,
				0
			],
			"timestamp" : "2024-07-01T14:32:35Z"
		},
		{
			"averagePower" : 
			[
				0,
				0,
				0
			],
			"timestamp" : "2024-07-01T14:27:35Z"
		},
		{
			"averagePower" : 
			[
				0,
				0,
				0
			],
			"timestamp" : "2024-07-01T14:22:35Z"
		},
		{
			"averagePower" : 
			[
				775,
				0,
				0
			],
			"timestamp" : "2024-07-01T14:17:35Z"
		},
		{
			"averagePower" : 
			[
				971,
				0,
				0
			],
			"timestamp" : "2024-07-01T14:12:35Z"
		},
		{
			"averagePower" : 
			[
				963,
				0,
				0
			],
			"timestamp" : "2024-07-01T14:07:35Z"
		},
		{
			"averagePower" : 
			[
				1356,
				0,
				0
			],
			"timestamp" : "2024-07-01T14:02:35Z"
		},
		{
			"averagePower" : 
			[
				3157,
				0,
				0
			],
			"timestamp" : "2024-07-01T13:57:35Z"
		},
		{
			"averagePower" : 
			[
				3755,
				0,
				0
			],
			"timestamp" : "2024-07-01T13:52:35Z"
		},
		{
			"averagePower" : 
			[
				3723,
				0,
				0
			],
			"timestamp" : "2024-07-01T13:47:35Z"
		},
		{
			"averagePower" : 
			[
				3729,
				0,
				0
			],
			"timestamp" : "2024-07-01T13:42:35Z"
		},
		{
			"averagePower" : 
			[
				3609,
				0,
				0
			],
			"timestamp" : "2024-07-01T13:37:35Z"
		},
		{
			"averagePower" : 
			[
				3780,
				0,
				0
			],
			"timestamp" : "2024-07-01T13:32:35Z"
		},
		{
			"averagePower" : 
			[
				4175,
				0,
				0
			],
			"timestamp" : "2024-07-01T13:27:35Z"
		},
		{
			"averagePower" : 
			[
				418,
				0,
				0
			],
			"timestamp" : "2024-07-01T13:22:35Z"
		},
		{
			"averagePower" : 
			[
				0,
				0,
				0
			],
			"timestamp" : "2024-07-01T13:17:35Z"
		},
		{
			"averagePower" : 
			[
				0,
				0,
				0
			],
			"timestamp" : "2024-07-01T13:12:35Z"
		}
	]
}
```

# System diagnotics snapshot

## Response
```json
{
	"Signals" : 
	[
		{
			"Identifier" : 140,
			"Unit" : 
			[
				"A",
				"A",
				"A"
			],
			"Value" : 
			[
				"2.17",
				"0.72",
				"0.51"
			]
		},
		{
			"Identifier" : 52,
			"Unit" : 
			[
				"A",
				"A",
				"A"
			],
			"Value" : 
			[
				"0.0",
				"0.0",
				"0.0"
			]
		},
		{
			"Identifier" : 53,
			"Unit" : 
			[
				"V",
				"V",
				"V"
			],
			"Value" : 
			[
				"0.0",
				"0.0",
				"0.0"
			]
		},
		{
			"Identifier" : 31,
			"Unit" : 
			[
				"A"
			],
			"Value" : 
			[
				"0.0"
			]
		},
		{
			"Identifier" : 127,
			"Unit" : 
			[
				""
			],
			"Value" : 
			[
				"N/A"
			]
		},
		{
			"Identifier" : 128,
			"Unit" : 
			[
				""
			],
			"Value" : 
			[
				"N/A"
			]
		},
		{
			"Identifier" : 142,
			"Unit" : 
			[
				""
			],
			"Value" : 
			[
				"Current limiter"
			]
		}
	]
}

```