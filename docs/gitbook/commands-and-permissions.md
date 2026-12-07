# Commands and permissions

| Player command | Permission |
| --- | --- |
| `/mcmmoredeem` | `BeastMcMMORedeem.Redeem` |
| `/mcmmoredeem help` | `BeastMcMMORedeem.Help` |
| `/mcmmoredeem <skill> [amount]` | `BeastMcMMORedeem.Redeem.SkillCommand` |
| `/mcmmocredits` or `/mcmmoredeem credits` | `BeastMcMMORedeem.Credits.Balance` |
| `/mcmmoredeem send <player> <amount>` | `BeastMcMMORedeem.Credits.Send` |

Player permissions above default to everyone. Default aliases include `/bmr` for redeem, `/mcredits` for balance, and `/bmcmmo` for administration. Edit alias lists under `Settings.Commands`.

## Administration

Commands below start with `/beastmcmmoredeem` unless another command is shown. `BeastMcMMORedeem.Admin` grants the listed administration permissions and defaults to operators.

| Subcommand | Permission suffix under `BeastMcMMORedeem.Admin.` |
| --- | --- |
| `reload` | `Reload` |
| `version` | `Version` |
| `balance <player>` | `Credits.ViewOthers` |
| `give <player> <amount>` | `Credits.Give` |
| `take <player> <amount>` | `Credits.Take` |
| `set <player> <amount>` | `Credits.Set` |
| `/mcmmoredeem reset <player>` | `Credits.Reset` |
| `migrate yaml mysql` | `Migrate` |

Use the configured `-s` flag on a supported admin command to suppress the target notification. For a protected large change, use the configured `--confirm` flag. Both flags belong at the end of the command, after the player and amount.
