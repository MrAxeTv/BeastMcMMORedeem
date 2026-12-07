# Redemption and menus

1. Open `/mcmmoredeem` and select a skill.
2. Use the blue and red amount buttons, reset, or maximum in the transaction selector. The default steps are 1, 8, and 16 credits.
3. Compare the selected amount, maximum redeemable amount, and remaining credits in the menu before confirming.

With `Settings.Redeem.UseExperienceMode: false`, one credit adds one mcMMO level. The level-based check enforces the applicable mcMMO level cap before spending credits. With the switch enabled, one credit grants the configured `Settings.Redeem.XPPerCredit` experience. Successful redemption updates the balance and lifetime credits spent.

## Control the skills

`Settings.Redeem.Skills` defines the offered set, limited by skills available in the installed mcMMO release. `Settings.DisabledSkills` can temporarily block listed skills. Check both settings if a skill is missing or refuses redemption.

## Customize the interface

Configure each menu in `Menus/redeem-menu.yml`, including rows, slots, fillers, item lore, models, sounds, and animation. Selector amount controls live under `Menus.Transaction`. Configure chat amount entry as a fallback by disabling the selector. The direct skill command can prefill the amount, depending on menu settings.
