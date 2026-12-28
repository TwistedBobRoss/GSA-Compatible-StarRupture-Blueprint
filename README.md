# GSA-Compatible StarRupture Blueprint

Windows-only GameServerApp blueprint for the StarRupture dedicated server. Current draft **0.1.4**.

## Files

- [Windows blueprint](blueprints/starrupture-windows-gsa.json)
- [Container diagnostic](diagnostics/starrupture-windows-container-test.json) (optional, not required for this review)

## Configuration

| Setting | Value |
| --- | --- |
| Game type | GSA + Steam |
| Steam client / server | 1631270 / 3809400 |
| Windows image | gameserverapp/dediconnect-windows |
| Image tag | `{dynamic-os-tag}-ue5` |
| Executable | `C:\\Users\\ContainerUser\\serverfiles\\StarRuptureServerEOS.exe` |
| Game port | GSA assigned via `-Port={gameserver.game_port}` |
| Configuration | `\\serverfiles\\DSSettings.txt` |

The dynamic tag is documented by GSA for Windows Server 2019 and 2022. Neither runtime has been validated for this blueprint. StarRupture's developer restored dedicated-server support in Hotfix 0.4.1 and retired the old 0.3.5 branch. Use the default public Steam branch.

## Session settings

The default settings leave both automatic creation and loading disabled. To create a fresh world using the config template, enable Create new world with Load saved world disabled. After a save exists, disable creation, enable loading, and set the session folder and save filename to match the actual save. Back up first. Leaving creation enabled can overwrite progress.

The launch flags disable Unreal's web remote-control interface. This also disables in-game Manage Server functionality that depends on it. Configure sessions using DSSettings.txt. Password provisioning and client connectivity still require verification. Do not expose the web-control ports publicly.

## Review and limitations

Version 0.1.4 uses GSA's documented Windows host-relative path convention and corrects fresh-install save defaults. Version 0.1.3 added executable-output logging. The game port variable, image and mount follow GSA documentation.

The reported Docker port-in-use error remains unresolved. These changes do not establish that Docker will start. Steam installation succeeded in the reported test. GSA's activity message does not identify the failing binding, and executable logging cannot capture errors before container startup. No live Windows Docker or GSA runtime test was performed.

Import the JSON into a private Windows blueprint and save a new DEV version. Activate the new version for the server if testing it. Preserve saves before any reinstall. GSA may require its internal game record ID when importing; use the ID from a locally exported StarRupture blueprint if required.

## References

- [GSA blueprint form source](https://github.com/gameserverapp/Platform/blob/main/Documentation/docs/dashboard/blueprints/create_and_manage_blueprints.md)
- [GSA Steam guide source](https://github.com/gameserverapp/Platform/blob/main/Documentation/docs/dashboard/blueprints/how-to/create_steam_blueprint.md)
- [GSA blueprint variables source](https://github.com/gameserverapp/Platform/blob/main/Documentation/docs/dashboard/blueprints/variables.md)
- [Creepy Jar dedicated-server restoration announcement](https://store.steampowered.com/news/app/1631270/view/712293936786312441)
- [Creepy Jar setup guide](https://creepyjar.theymes.com/hc/en/starrupture/articles/setting-up-a-star-rupture-dedicated-server-experimental-feature-using-the-steam-app-34)
- [Steam launch configuration](https://steamdb.info/app/3809400/config/)
- [DSSettings reference](https://nodecraft.com/support/games/starrupture/configuring-your-starrupture-server-with-dssettings-txt)

The developer's support guide could not be retrieved during this review. The DSSettings details were cross-checked using community and hosting references. This is a community draft.

## Docker port-in-use error

The reported GSA activity message is “Could not start game server because port is already in use.” The blueprint declares one game port and passes the assigned value through `-Port={gameserver.game_port}`. GSA's published documentation confirms the variable and image tag. The message alone does not identify a host address, protocol, or port.

If GSA support can inspect the machine, request the original Docker daemon error for the failed start, including the host address, port, protocol, and any Windows networking error code. Ask them to compare the container's requested port bindings against the actual host listeners and excluded port ranges. Include the failure timestamp and server ID. No game reinstall or save deletion is necessary to collect this information.

Console output logging cannot capture a failure before the container starts. No confirmed Docker bind fix has been established for this blueprint.
