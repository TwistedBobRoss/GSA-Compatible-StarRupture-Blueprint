# GSA-Compatible StarRupture Blueprint

A Windows-native GameServerApp (GSA) blueprint draft for the StarRupture dedicated server. Version **0.1.3** uses GSA's official Windows Unreal Engine container and Steam installation support.

## Status

The JSON parses successfully. GSA import, Steam installation, Windows container startup, client connections, save loading and remote-control restrictions have not been verified in a live GSA instance. Use a disposable test server first.

## Blueprint

[Windows GSA blueprint](blueprints/starrupture-windows-gsa.json)

| Setting | Value |
| --- | --- |
| GSA game type | GSA + Steam |
| Operating system | Windows |
| Steam client ID | 1631270 |
| Steam dedicated server ID | 3809400 |
| Docker image | gameserverapp/dediconnect-windows |
| Image tag | {dynamic-os-tag}-ue5 |
| Executable | C:\\Users\\ContainerUser\\serverfiles\\StarRuptureServerEOS.exe |
| Game port | 7777 UDP, assigned by GSA |
| Monitoring | Container, automatic recovery disabled during testing |
| Config file | /serverfiles/DSSettings.txt |

The dynamic OS tag is intended to select the appropriate GSA image for the Windows host. Server 2019 and 2022 runtime compatibility remains to be tested. The Linux form is intentionally absent.

## Import and test

1. Create a private Custom game blueprint in GSA and use its import option with the JSON above.
2. If GSA requires a game record ID, export a fresh Custom game blueprint and use its `blueprint.app_id` value. This draft omits that internal GSA ID because the StarRupture record ID is unknown.
3. Review the Windows image, Steam IDs, executable and port before saving a DEV version.
4. For a new world, set Create new world to `true` and Load saved world to `false`. Install a disposable test server, join and save.
5. Stop the server. Set Create new world to `false` and Load saved world to `true`. Verify the session name and save filename match the saved world before restarting.
6. Rejoin and confirm the world persists. Test backup and restore on a separate instance.

Never leave creation mode enabled on a world you want to keep. Back up existing saves before changing session settings.

## Port troubleshooting

GSA assigns the game port and passes it to StarRupture via `-Port={gameserver.game_port}`. The blueprint declares no RCON or query port. GSA does not automatically check custom port conflicts. If Docker reports a port collision even after changing the game port, obtain the underlying Docker error from GSA support. The generic dashboard message does not identify the failing binding.

Version 0.1.3 enables GSA executable-output logging in `/serverfiles/logs` and registers that directory for log discovery. This helps only after the container and executable start. A Docker port-bind rejection can still leave logs blank.

Version 0.1.1 uses GSA's documented `{container.home_root}/serverfiles` host mount. The previous `{host.container_root}` variable was not found in the current published variable reference. This correction has not been verified to resolve the port error.

### Container startup diagnostic

The [one-port startup diagnostic](diagnostics/starrupture-windows-container-test.json) keeps the required GSA game port and launches PowerShell for five minutes in place of the game. It tests whether the GSA Windows container can start with the same port mapping. It cannot host players.

Import this as a separate private blueprint. If the container starts and prints the test message, compare the game executable and launch configuration. If the same port error occurs, the game process is unlikely to be the source. GSA or the Windows Docker host must provide the underlying error to identify the binding.

A previous no-port diagnostic was rejected by GSA validation and has been removed.

## Security and limitations

The launch arguments propose disabling Unreal's web remote-control interfaces. Verify the flags work on the installed build and confirm the interfaces are inaccessible externally. Do not publicly forward TCP 7777. Restrict inbound access to the required UDP game port.

The blueprint does not configure Source Query or Source RCON. Container monitoring confirms process/container availability only. Native log discovery and the save directory paths need runtime confirmation. The configured backup includes the StarRupture Saved directory; preserve DSSettings.txt separately.

## Repository layout

```text
blueprints/starrupture-windows-gsa.json
README.md
CHANGELOG.md
```

## References

- [GSA blueprint form](https://docs.gameserverapp.com/dashboard/blueprints/create_and_manage_blueprints/)
- [GSA Steam blueprint guide](https://docs.gameserverapp.com/dashboard/blueprints/how-to/create_steam_blueprint/)
- [StarRupture dedicated server configuration](https://steamdb.info/app/3809400/config/)
- [DSSettings reference](https://nodecraft.com/support/games/starrupture/configuring-your-starrupture-server-with-dssettings-txt)

This is a community blueprint. It is not an official GSA or Creepy Jar release.
