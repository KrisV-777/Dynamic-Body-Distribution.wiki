Dynamic Body Distribution (DBD) is a **config-driven framework** that allows dynamically altering body morphs and textures of every (humanoid) actor in the game. In this wiki we will go over the general setup to use the framework and how to write the necessary configurations that control which characters get which morphs/textures.

# Setup

* Install [Dynamic Body Distribution](https://www.nexusmods.com/skyrimspecialedition/mods/157779) with your preferred mod manager.
* Create an empty mod to store DBD textures and bodyslide presets in.
* Ensure to have decided on Skin Textures and BodySlide presets you want to use.

## Textures

To register body textures in DBD:

1.  If not done already, download and install your texture mod of choice (e.g. [Fair Skin Complexion](https://www.nexusmods.com/skyrimspecialedition/mods/798)).
    - You do not need to enable the mod in your mod manager, we only need the files and file structure.
    - You can install the same texture mod with different options each and use all of them at the same time (for different NPC) using DBD.
2.  Open the mod in your file explorer, and navigate to the `textures` folder.
3.  Copy the `textures` folder to: `textures/DBD/` and rename it
    - You should end up with a new file path: `textures/DBD/<texture_profile>/`
    - In essence, `textures/DBD/<texture_profile>/` becomes the new `textures/` directory for actors using this profile and all textures for this actor will be replaced with their `textures/dbd/<texture_profile>/` counterpart (if one exists).
    

⚠️ **Important rules:**

*   The name of the profile is used to refer to the textures in configs. Descriptive names are recommended.
*   Names starting with `.` are **private** and will be excluded from wildcard selection.

## Bodyslide Presets

Presets in `CalienteTools\BodySlide\SliderPresets` are automatically registered when the game starts, as long as they have a recognized `Group` field assigned to them. Default-recognized groups can be viewed [here](https://github.com/KrisV-777/Dynamic-Body-Distribution/blob/master/dist/SKSE/DBD/SliderConfig/DefaultConfig.yml). You can control that all presets are read correctly by checking for errors in `Documents/My Games/Skyrim Special Edition/SKSE/DynamicBodyDistribution.log`.  
In case a preset `.xml` file is not read correctly, you will need to manually verify it. To do so, follow these steps:

1. Open the `.xml` file in your preferred text editor.
2. For each `Preset` node, search for line that looks similar to `<Group name="CBBE"/>`.
3. If the name value (here: `CBBE`) can be found in the [configuration file](https://github.com/KrisV-777/Dynamic-Body-Distribution/blob/master/dist/SKSE/DBD/SliderConfig/DefaultConfig.yml), it is recognized under the stated sex.
    - Either `f` (for female) or `m` (for male).
    - The fields are case-insensitive, so `CBBE` and `cBBe` refer to the same group.
4. If no `Group` field can be found (or none of its values are recognized), the preset will *not* be loaded. In this case you have these options:  
    - Manually assign a group through your text editor (or BodySlide).
    - Manually register the preset by moving it to either `Data/SKSE/DBD/Sliders/Female` or `Data/SKSE/DBD/Sliders/Male`.
    - Create a new `.yml` file next to the [default configuration](https://github.com/KrisV-777/Dynamic-Body-Distribution/blob/master/dist/SKSE/DBD/SliderConfig/DefaultConfig.yml) to define a new group assignment.
      - **Care for ambiguity**: If the group is not uniquely reserved for male/female outfits, you may end up with a body preset meant for male bodies being used on a female actor.

⚠️ **Important rules:**

*   DBD cannot discern between different body meshes (such as CBBE and UNP), so make sure all presets of one sex are for the same body.
*   The preset names (as seen in BodySlide) are used to refer to the slider preset in configs.  
    * A file with only 1 preset included may also be referred to by its file name (without extension).
*   Regenerate all Bodyslide outputs using the **Zero Slider** default preset to ensure morphs work correctly.
*   Files starting with `.` are **private** and excluded from wildcard selection (including all presets contained within the file).

# Configuration Files

Configuration files define:

*  **Which actors** are targeted.
*  **Which sliders** (morphs) they use.
*  **Which textures** they use.

To create one:

1.  Go to: `Data/SKSE/DBD/Configurations`
2.  Create a new `.yml` file; name it however you want.
3.  You can have multiple configuration files, e.g.:
    *   One per NPC/Reference.
    *   One per faction/race/keyword.
    *   One for randomizing textures for all (remaining) NPCs.

- - -

### Example Config

```yaml
Version: 1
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
  Conditions:
    - IsEssential == 1 AND
    - GetItemCount 00064B3D|Skyrim.esm > 0 AND
Sliders:
  - bodyslide_preset01
  - bodyslide_preset02
Textures:
  - texture_profile

```

## Field Breakdown

### **Version**
The version of the parser to use. This is for backwards compatibility, always use the same value as the reference guide.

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

> You can combine multiple condition types; if any match, the config applies.  
> If more than one config matches some Actor, then the config used depends on the strictness of the match. In particular, a reference match takes precedence over an actor base one, then keyword/faction matches, then race and lastly wildcards. If there are two configuration matching at the same level (e.g. two configurations explicitly stating a specific reference), then the configuration deciding on the used profile is chosen randomly.

#### Conditions

Conditions can be applied in addition to common target filters. In order for a profile to be applicable to some actor, they need to match at least one common target filter **and** match _all_ conditions listed here.

For documentation on conditions, see [Dynamic-Dialogue-Replacer/Conditions](https://github.com/KrisV-777/Dynamic-Dialogue-Replacer/wiki/Conditions).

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
    - "*"
Sliders:
  - "*"
Textures:
  - "*"
```

Using a Wildcard changes the behavior as follows:
- *Target*: Every Actor in the game is eligible to use this config, iff there is no other (non-wilrdcard) config referencing them.
- *Sliders/Textures*: The NPC eligible for this config will randomly selected one of the **publicly available** sets. 
