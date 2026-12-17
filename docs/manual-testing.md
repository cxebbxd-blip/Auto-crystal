# Settings regression checks

Run the same checks in separate disposable instances for Minecraft 1.21.11 and 26.3. Follow the [installation instructions](../README.md#installation) with Mod Menu enabled. Record the JAR name for each run. Keep your normal profile untouched.

## Save and discard

1. Open **Mods → Auto Hit Crystal → Configure**. In a new profile, confirm all four delays are one tick and both Click Simulation switches are off.
2. Set the hotbar switch delay to 3 ticks and the crystal break delay to 7 ticks. Enable Click Simulation only on the Auto Crystal tab. Select **Done**.
3. Restart Minecraft. Confirm both delays persisted and only the Auto Crystal switch is on.
4. Change both delays, then select **Cancel**. Reopen the screen and confirm the saved values are still 3 and 7. Repeat using Escape.
5. Close the game and confirm the instance contains `config/autohitcrystal.properties`.

## Upgrade from an older configuration

Use a fresh test instance with a copy of an older configuration containing a zero-tick delay. Confirm that the new properties file is absent before launching. Skip this check if no older configuration is available.

Open the settings and confirm that the affected delay now reads one tick. Save with **Done**, restart and verify it still reads one tick. Check that a distinct valid value from the older configuration also survived the upgrade to rule out a reset to defaults.

Record the game version, action, expected value and actual value for any mismatch.
