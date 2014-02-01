
## Enforcing HTTPS connections

```xml
	<system.webServer>
	...
    <rewrite>
      <rules>
        <rule name="HTTPs Redirect" stopProcessing="true">
          <match url=".*" />
          <conditions logicalGrouping="MatchAny">
            <add input="{HTTP_X_FORWARDED_PROTO}" pattern="^https$" negate="true" />
          </conditions>
          <action type="Redirect" url="https://{HTTP_HOST}{REQUEST_URI}" appendQueryString="true" redirectType="Permanent" />
        </rule>
      </rules>
    </rewrite>
	...
	</system.webServer>
```