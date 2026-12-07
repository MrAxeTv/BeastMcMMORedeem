# Integrations and placeholders

## PlaceholderAPI

Use these placeholders on scoreboards, menus, or other systems that resolve PlaceholderAPI values.

| Placeholder | Value |
| --- | --- |
| `%beastmcmmoredeem_credits%` | Available redeem credits |
| `%beastmcmmoredeem_creditsspent%` | Lifetime credits spent |
| `%beastmcmmoredeem_credits_spent%` | Alternate lifetime-spent name |

Local menu placeholders include `%skill%`, `%skilllevel%`, `%levelcap%`, `%selected_amount%`, `%remaining%`, and `%targetlevel%`.

## BeastWithdraw

A compatible [BeastWithdraw](https://modrinth.com/plugin/beastwithdraw) or [BeastWithdraw Plus](https://www.spigotmc.org/resources/beastwithdraw-plus-multy-withdraw.130867/) can create physical credit notes or move existing progress into a note bound to the same skill.

Use `/mcmmocreditwithdraw` for credit notes. Skill-note syntax is `/mcmmocreditwithdraw <skill> <amount|all> [stack]`. Configure the skill mode in `Settings.BeastWithdraw.SkillNotes`. `AUTO` follows the redemption mode, `LEVELS` stores levels, and `EXPERIENCE` uses XP converted through `Settings.Redeem.XPPerCredit`. Check the BeastWithdraw note setup under `Withdraws/BeastMcMMORedeem/` and test both withdrawal and redemption away from live player funds.

Integrators can use the public `me.mraxetv.beastmcmmoiredeem.api.BeastMcMMORedeemAPI` for credit checks and exchanges. Check availability before sending a credit grant.
