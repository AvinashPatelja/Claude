# Claude


> npm install -g mcp-remote

> dotnet tool restore

If DAB is not recognized:
> dotnet tool update --global microsoft.dataapibuilder

> dab --version

Connection String:
> dab init --database-type mssql --connection-string "Server=workorder.cobqxubuodey.us-east-1.rds.amazonaws.com,1433;Database=IdentityDB;Persist Security Info=True;User=admin;Password=****;TrustServerCertificate=True;MultipleActiveResultSets=True;" --config dab-config.json --host-mode Development

Add tables:
> dab add DeviceLive --source [dbo].[DeviceLive] --permissions "anonymous:read"
> dab add User --source [dbo].[AspNetUsers] --permissions "anonymous:read"
> dab add Mapping --source [dbo].[DeviceMappings] --permissions "anonymous:read"
> dab add Gatevalve --source [dbo].[Gatevalves] --permissions "anonymous:read"
> dab add ThreePhase --source [dbo].[ThreePhases] --permissions "anonymous:read"


DAB Start:
> dab start



Install MCP (Add the below json in claude_desktop_config.json):

"mcpServers": {
    "playwright": {
      "command": "npx",
      "args": [
        "@playwright/mcp@latest"
      ]
    },
	"sqlserver": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "http://localhost:5000/mcp"
      ]
    },
	"filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "C:\\Projects\\Practice\\AgenticAI\\MCP"
      ]
    },
    "rest-api": {
      "command": "npx",
      "args": [
        "-y",
        "dkmaker-mcp-rest-api"
      ],
      "env": {
        "REST_BASE_URL": "https://pijeen-api-fbe7enamdhcue6bp.canadacentral-01.azurewebsites.net/",
        "HEADER_Accept": "application/json"
      }
    },
	"excel": {
        "command": "cmd",
        "args": ["/c", "npx", "--yes", "@negokaz/excel-mcp-server"],
        "env": {
            "EXCEL_MCP_PAGING_CELLS_LIMIT": "4000"
        }
    }
  },
