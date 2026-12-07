# Storage and audit

`Settings.Credits.Storage.Type` selects the backend. Back up the entire plugin data folder and any remote database before changing storage settings.

| Setting | Where balances live |
| --- | --- |
| `File` | One YAML file per player under `Players/`. This is the default. |
| `SQL` | Local SQLite, normally `data/credits.db`. |
| `MySQL` | Remote database with a configured driver, connection pool, and table. |
| `Legacy_YAML` | Older all-player YAML file. |

For a legacy YAML-to-MySQL move, configure the destination, confirm the source file under `Settings.Credits.Storage.LegacyYamlFile`, and run `/beastmcmmoredeem migrate yaml mysql`. Check the audit and verify sample balances and lifetime spent totals before relying on the destination. A storage type change by itself does not migrate data.

`Settings.Credits.StartingBalance` applies when the balance is created. `Settings.Credits.MaxBalance: 0` means no configured cap. Online data loads asynchronously, so allow it to finish before spending or transferring credits.

The default audit file is `logs/credits-audit.log`. `Settings.Audit` controls whether commands, migrations, and supported BeastWithdraw exchanges are logged. Protect the audit file and database credentials when sending troubleshooting details.
