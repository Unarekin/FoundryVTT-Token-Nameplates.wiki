There are several layers where the actual nameplate configuration can be determined for a given token displayed in the scene.

<img width="325" align="right" alt="image" src="https://github.com/user-attachments/assets/f3e06d65-bc95-401e-be8b-30b1df985d63" />

They are determined in order of most to least specific:
- Token-specific overrides: If "Enable Token Overrides" *and* "Enable Nameplates" are both set, these settings are used
- Actor settings: If token overrides are not enabled and nameplates are enabled on the actor, these settings are used
- Actor *type* settings: If the above two are not set, and actor-type settings are enabled, these are used
- Global settings: If none of the above are set, and global settings are enabled, these are used
- Defaults: Otherwise, the default settings based on Foundry's own configuration are used

If nameplates aren't appearing as you might expect, a first step would be to confirm where the settings are actually coming from.  The very top of the nameplate configuration window for a given actor or token will tell you what it is currently using.

<img width="567" height="175" alt="image" src="https://github.com/user-attachments/assets/25f09215-948d-4939-95b6-a64b51ad1c2d" />