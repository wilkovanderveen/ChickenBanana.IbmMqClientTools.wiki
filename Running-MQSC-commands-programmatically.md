Use the `ScriptExecutor` class to run the generated scripts for the `MqscScriptbuilder`

```csharp
 var scriptBuilder = new MqscScriptBuilder("QM1");
            scriptBuilder.AddClientConnectionChannel("DemoChannel", "DEV1")
                .WithDescription("Demo Channel Description")
                .WithDefaultReconnection()
                .WithSsl()
                    .WithCertificateLabel("My first label");

            var script = scriptBuilder.Build();
```
