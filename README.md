# BlockCopilotPlugin

A Dataverse plugin that blocks the creation of Copilot Studio agents in restricted environments and automatically notifies the user by email with guidance on how to proceed through the official request process.

---

## How It Works

When a user attempts to create a Copilot Studio agent (`bot` entity), the plugin fires at the **Pre-Validation** stage and:

1. **Sends a notification email** to the user explaining the restriction and linking to the official request app
2. **Blocks the creation** by throwing an `InvalidPluginExecutionException`

Because the step runs in Pre-Validation (outside the main Dataverse transaction), the email is sent and committed even though the agent creation is blocked.

### Email template loading — priority order

The plugin loads the HTML email template using the following fallback chain:

```
1. GitHub (raw URL)         ← primary source, centralized across all environments
         ↓ if unreachable
2. Built-in HTML in DLL     ← hardcoded fallback, always available
```

---

## Plugin Registration

| Property | Value |
|---|---|
| **Assembly** | BlockCopilotPlugin |
| **Class** | BlockCopilotPlugin.BlockBotCreation |
| **Message** | Create |
| **Primary Entity** | bot |
| **Stage** | Pre-Validation |
| **Execution Mode** | Synchronous |
| **Deployment** | Server Only |
| **Isolation Mode** | Sandbox |

---

## Updating the Email Template

The HTML template is hosted in this repository. To update the email content **across all environments at once**:

1. Go to [`BlockCopilotEmailTemplate.html`](./BlockCopilotEmailTemplate.html) in this repo
2. Click the **pencil icon** (Edit) in the top right
3. Make your changes directly in the browser
4. Click **Commit changes**

The next time the plugin fires in any environment, it will automatically fetch and use the updated template — **no redeployment required**.

### Available placeholder

| Placeholder | Replaced with |
|---|---|
| `USER_NAME` | Full name of the user who triggered the block |

---

## Project Structure

```
BlockCopilotPlugin/
├── BlockCopilotPlugin/
│   ├── BlockBotCreation.cs         # Plugin logic
│   ├── BlockCopilotPlugin.csproj   # Project file (.NET 4.7.1)
│   ├── BlockCopilotPluginKey.pfx   # Signing key
│   └── app.config
├── packages/                       # NuGet dependencies
├── BlockCopilotEmailTemplate.html  # Email template (edit to update content)
└── README.md
```

---

## Deploying to Other Environments

### Prerequisites
- [XrmToolBox](https://www.xrmtoolbox.com/) with **Plugin Registration Tool**
- Access to the target Dataverse environment
- The compiled DLL: `BlockCopilotPlugin/bin/Release/BlockCopilotPlugin.dll`

### Option A — Via Power Platform Solution (recommended)

A managed solution packages the plugin assembly and step together for one-click deployment.

1. In the **source environment**, go to [make.powerapps.com](https://make.powerapps.com) → **Solutions**
2. Open the solution containing this plugin
3. **Export** → Managed → download the `.zip`
4. In the **target environment** → **Solutions** → **Import solution** → upload the `.zip`

The plugin assembly and step are installed and active automatically.

### Option B — Manual via XrmToolBox

1. Open **Plugin Registration Tool** and connect to the target environment
2. Click **Register** → **Register New Assembly**
3. Select `BlockCopilotPlugin/bin/Release/BlockCopilotPlugin.dll`
   - Isolation Mode: **Sandbox**
   - Location: **Database**
4. Click **Register Selected Plugins**
5. Right-click `BlockCopilotPlugin.BlockBotCreation` → **Register New Step**

| Field | Value |
|---|---|
| Message | `Create` |
| Primary Entity | `bot` |
| Event Pipeline Stage | `Pre-Validation` |
| Execution Mode | `Synchronous` |
| Deployment | `Server Only` |

6. Click **Register New Step**

---

## Building from Source

### Requirements
- Visual Studio 2019 or later
- .NET Framework 4.7.1

### Build

```bash
MSBuild BlockCopilotPlugin/BlockCopilotPlugin.csproj /p:Configuration=Release
```

Output: `BlockCopilotPlugin/bin/Release/BlockCopilotPlugin.dll`

### Updating the assembly in an existing environment

After rebuilding:

1. In XrmToolBox → Plugin Registration Tool
2. Select `(Assembly) BlockCopilotPlugin` → click **Update**
3. Select the new `bin/Release/BlockCopilotPlugin.dll`
4. Click **Update Selected Plugins**

---

## Key Configuration (in `BlockBotCreation.cs`)

| Constant | Description |
|---|---|
| `TemplateUrl` | Raw GitHub URL of the HTML email template |
| `FromEmail` | Sender email address (must have an active Dataverse mailbox) |
| `SharePointUrl` | URL shown in the plugin exception message |

To change any of these values, update the constants, rebuild, and update the assembly in the target environments.

---

## Maintainers

Automations Team — Center of Excellence  
`EUsrvc_CenterOfExcellence@daikineurope.com`
