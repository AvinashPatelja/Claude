# Claude


> npm install -g mcp-remote

> dotnet tool restore

If DAB is not recognized:
> dotnet tool update --global microsoft.dataapibuilder

> dab --version

## Connection String:
> dab init --database-type mssql --connection-string "Server=workorder.cobqxubuodey.us-east-1.rds.amazonaws.com,1433;Database=IdentityDB;Persist Security Info=True;User=admin;Password=Oxygen07;TrustServerCertificate=True;MultipleActiveResultSets=True;" --config dab-config.json --host-mode Development

Add tables:
> dab add DeviceLive --source [dbo].[DeviceLive] --permissions "anonymous:read"
> dab add User --source [dbo].[AspNetUsers] --permissions "anonymous:read"
> dab add Mapping --source [dbo].[DeviceMappings] --permissions "anonymous:read"
> dab add Gatevalve --source [dbo].[Gatevalves] --permissions "anonymous:read"
> dab add ThreePhase --source [dbo].[ThreePhases] --permissions "anonymous:read"


DAB Start:
> dab start
