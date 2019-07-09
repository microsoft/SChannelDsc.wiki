# SChannelSettings

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **IsSingleInstance** | Key | String | Specifies the resource is a single instance, the value must be 'Yes' |Yes|
| **TLS12State** | Write | String | Specifies the state of TLS 1.2 for the .Net Framework 3.5 and 4.0 (not required for v4.6 and above) |Enabled, Disabled, Default|
| **DiffieHellmanMinClientKeySize** | Write | Uint32 | Minimum client key size for the Diffie-Hellman key exchange algorithm |1024, 2048, 3072, 4096|
| **DiffieHellmanMinServerKeySize** | Write | Uint32 | Minimum server key size for the Diffie-Hellman key exchange algorithm |1024, 2048, 3072, 4096|
| **EnableFIPSAlgorithmPolicy** | Write | Boolean | Specifies if the FIPS Algorithm Policy is enabled ||

## Description

This resource is responsible for enabling or disabling ciphers.

The default value for the Ensure parameter is Present. When not specifying this
parameter, the cipher is enabled.

## Examples

### Example 1

This example shows how to configure SChannel.

```powershell
    Configuration Example
    {
        param(
        )

        Import-DscResource -ModuleName SChannelDsc

        node localhost {
            SChannelSettings 'ConfigureSChannel'
            {
                IsSingleInstance              = 'Yes'
                TLS12State                    = 'Enabled'
                DiffieHellmanMinClientKeySize = 4096
                DiffieHellmanMinServerKeySize = 4096
                EnableFIPSAlgorithmPolicy     = $false
            }
        }
    }
```

