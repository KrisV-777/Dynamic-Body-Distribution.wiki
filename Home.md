Dynamic Body Distribution (DBD) is a **config-driven framework** that allows dynamically altering body morphs and textures of every (humanoid) actor in the game. In this wiki we will go over the general setup to use the framework and how to write the necessary configurations that control which characters get which morphs/textures.

# Setup

Before anything else, ensure you have readily available:

*   **Skin Textures**
    
*   **Bodyslide presets**
    

You can download both from Nexus Mods and install them normally using your preferred mod manager.

## Textures

To register body textures in DBD:

1.  Open the texture mod folder in your file explorer.
    
2.  Inside it, open the `textures` folder
    
3.  Copy **all** files in this folder to: `textures/DBD/<texture_profile>`
    - Replace `<texture_profile>` with a name of your choice.
    - *Example*: `femalebody_1.dds` is usually located in `<texture_mod>/textures/actors/character/female/`.  
After copying, you should find the texture in: `<dbd_config_mod>/textures/dbd/<texture_profile>/actors/character/female/`
    

⚠️ **Important rules:**

*   The name of the profile is used to refer to the textures in configs; choose descriptive names.

*   A texture profile must contain exactly one folder with the body texture set. If more than one is present, split them into multiple profiles.
    
*   Names starting with `.` are **private** and will be excluded from wildcard selection.
    
## Bodyslide Presets

To register Bodyslide presets:

1.  Locate the `.xml` file of the preset you installed.
    
2.  Copy it into:
    
    `Data/SKSE/DBD/Female`
    
    or:
    
    `Data/SKSE/DBD/Male`
    
    depending on the intended gender.
    

⚠️ **Important rules:**

*   The `.xml` filename is used as the preset name in configs; choose descriptive names.
    
*   Regenerate all Bodyslide outputs using the **Zero Slider** default preset to ensure morphs work correctly.
    
*   Names starting with `.` are **private** and excluded from wildcard selection.
 

# Configuration Files

Configuration files define:

*   **Which actors** are targeted.
    
*   **Which sliders** (morphs) they use.
    
*   **Which textures** they use.
    

To create one:

1.  Go to: `Data/SKSE/DBD/Configurations`
    
2.  Create a new `.yml` file — name it however you want.
    
3.  You can have multiple configuration files, e.g.:
    
    *   One per NPC/Reference.

    *   One per faction/race/keyword.

    *   One for randomizing textures for all (remaining) NPCs.
        

- - -

### Example Config

```yaml
Target:
  Reference:
    - 0x14|Skyrim.esm
    - 0x69|Nice.esp
  ActorBase:
    - 0x7|Skyrim.esm
  Keyword:
    - 0x14ABC|ExampleMod.esp
  Faction:
    - 0x14DEF|ExampleMaster.esm
  Race:
    - 0x14GHI|ExampleLight.esl
Sliders:
  - bodyslide_preset01
  - bodyslide_preset02
Textures:
  - texture_profile

```

## Field Breakdown

### **Target**

Defines the conditions used to match actors.  
An actor is affected if **any** of these conditions match.

| Key | Description |
| --- | --- |
| Reference | Specific in-game reference (form ID \| plugin name). Example: `0x14\|Skyrim.esm` |
| ActorBase | (Leveled) actor base, applies to all NPC inheriting from it. Example: `0x20\|Skyrim.esm` |
| Keyword | Matches any actor with this keyword. |
| Faction | Matches all actors in this faction. |
| Race | Matches actors with this face preset. |

> You can combine multiple condition types — if any match, the config applies.  
> If more than one config matches some Actor, then the config used is unspecified.

### **Sliders**

List of possible Bodyslide presets. If more than one is listed, the one used is chosen randomly.  
The names here are those of the `.xml` files you copied earlier, without extension.

Example:

```yml
Sliders:
  - Sliderpreset01
  - Sliderpreset02
```

### **Textures**

List of texture profiles to apply.  
These must match the `<texture_profile>` names you registered earlier in `textures/DBD/`.

Example:

```yaml
Textures:
  - pureskin
  - fairskin
```

- - -

### Wildcards

For every main sector (`Target/Reference`, `Sliders`, `Textures`), it is possible to assign a Wildcard:

```yaml
Target:
  Reference:
    - *
Sliders:
  - *
Textures:
  - *
```

Using a Wildcard changes the behavior as follows:
- *Target*: Every Actor in the game is eligible to use this config, iff there is no other (non-wilrdcard) config referencing them.
- *Sliders/Textures*: The NPC eligible for this config will randomly selected one of the **public**ly available sets.
    
