# Installation

1. Download the server JAR from [Modrinth](https://modrinth.com/mod/beastmcmmoredeem) and choose a release matching your server and mcMMO versions.
2. Install [BeastLib](https://modrinth.com/plugin/beastlib) and [mcMMO](https://www.spigotmc.org/resources/official-mcmmo-original-author-returns.64348/) alongside BeastMcMMORedeem in the server's `plugins/` directory. The plugin checks for BeastLib 1.6.22 or newer. The Modrinth installation instructions for 1.0.1 specify 1.6.23 or newer. The configured mcMMO release must expose each skill you want to offer.
3. Start the server and review the console. BeastLib is required for startup and mcMMO must be enabled for skill redemption.
4. Open `plugins/BeastMcMMORedeem/config.yml` to choose storage, allowed skills, and levels or XP.
5. For a staging player, run `/beastmcmmoredeem give TestPlayer 10`. Log in as that player, check `/mcmmocredits`, and redeem a small amount into an enabled skill with `/mcmmoredeem`.

## Where to customize

| File | Controls |
| --- | --- |
| `config.yml` | Credit bounds, skill list, redemption mode, storage, aliases, and audit |
| `Menus/redeem-menu.yml` | Skill and transaction menus, slots, items, animation, and sounds |
| `Lang/en-US.yml` | Messages, prefixes, and command help |

Back up the plugin data folder and database before an upgrade. Restart when replacing a JAR. Use `/beastmcmmoredeem reload` for supported configuration changes and check the console before reopening menus.
