This page outlines what the valid possible values are for each enumeration and every field that can be included on each entity's HTML form, as well as how the values are expected to be formatted.

# Valid enum values

This section specifies the accepted values for each enum type. Capitalization matters. The enums are specified by name in the [Forms](#forms) section.

Alignment:

- "lawful good"
- "lawful neutral"
- "lawful evil"
- "neutral good"
- "true neutral"
- "neutral evil"
- "chaotic good"
- "chaotic neutral"
- "chaotic evil"

Attribute:

- "strength"
- "dexterity"
- "constitution"
- "intelligence"
- "wisdom"
- "charisma"

Boolean:

- "true"
- "false"

CasterType:

- "spontaneous"
- "prepared"

CharacterStat:

- "name"
- "race"
- "size"
- "height"
- "weight"
- "age"
- "gender"
- "alignment"
- "deity"
- "languages"
- "appearance"

CombatStat:

- "melee attack bonus"
- "ranged attack bonus"
- "cmb"
- "cmd"
- "armor class"
- "touch ac"
- "flat footed ac"
- "initiative bonus"
- "damage reduction"
- "spell resistance"
- "speed"
- "fortitude"
- "reflex"
- "will"
    
ComponentType:

- "somatic"
- "material"
- "verbal"

DamageType:

- "bludgeoning"
- "slashing"
- "piercing"
- "energy"
- "acid"
- "fire"
- "electricity"
- "cold"
- "sonic"
- "positive"
- "negative"
- "nonlethal"

EquipmentSlot:

- "armor"
- "belts"
- "body"
- "chest"
- "eyes"
- "feet"
- "hands"
- "head"
- "headband"
- "neck"
- "ring left"
- "ring right"
- "shield"
- "shoulders"
- "wrist"

Gender:

- "male"
- "female"
- "other"

MagicSchool:

- "abjuration"
- "conjuration"
- "divination"
- "enchantment"
- "evocation"
- "illusion"
- "necromancy"
- "transmutation"

SaveThrow:

- "fortitude"
- "reflex"
- "will"

Size:

- "fine"
- "diminutive"
- "tiny"
- "small"
- "medium"
- "large"
- "huge"
- "gargantuan"
- "colossal"

Skill:

- "acrobatics"
- "appraise"
- "bluff"
- "climb"
- "craft"
- "diplomacy"
- "disable device"
- "disguise"
- "escape artist"
- "fly"
- "handle animal"
- "heal"
- "intimidate"
- "knowledge arcana"
- "knowledge dungeoneering"
- "knowledge engineering"
- "knowledge geography"
- "knowledge history"
- "knowledge local"
- "knowledge nobility"
- "knowledge planes"
- "knowledge religion"
- "linguistics"
- "perception"
- "perform"
- "profession"
- "ride"
- "sense motive"
- "sleight of hand"
- "spellcraft"
- "stealth"
- "survival"
- "swim"
- "use magic device"

SpellRange:

- "personal"
- "touch"
- "close"
- "medium"
- "long"
- "unlimited"

# Forms

All types specified as form values will ultimately be sent as strings, but must be able to be parsed as the specified type.

A field being marked "required" only means it must be present in the request. It may be an empty string, so long as the description for that field does not specify otherwise. Integers, Enums, and Booleans must contain a value.

- Deity
    - "name": Required, String
    - "description": Required, String
    - "favored-animals": Optional, String
    - "domains": Required, comma-delimiteed string of UUIDs without spaces
    - "weapons": Required, comma-delimited string of UUIDs without spaces

- Domain
    - "name": Required, String
    - "description": Required, String
    - "power-description": Required, String
    - "subdomains": Required, comma-delimited string of UUIDs without spaces
    - "spells": Required, semicolon-delimited string of UUIDs and integers separated by commas:
        `uuid,int;uuid,int;uuid,int`

- Material
    - "name": Required, String
    - "description": Required, String
    - "hp-per-inch": Optional, Integer
    - "hardness": Optional, Integer

- Spell
    - "components": Managed separately
        - Basically, POST a SpellComponent to `/spells/<spell-id>/components`
    - "spell-name": Required, String
    - "school": Required, MagicSchool
    - "spell-effects": Required, comma-delimited string of UUIDs without spaces, with at least one ID. Effects must already exist.
    - "casting-time": Required, integer
    - "range": Required, SpellRange
    - "area-of-effect": Required, String
    - "duration-per-level": Required, Integer
    - "saving-throw": Optional, SaveThrow
    - "has-spell-resistance": Required, Boolean
    - "description": Required, String

- SpellComponent
    - "item-id": Required if "component-type" is "material", UUID
    - "item-count": Required iff "item-id" is present, integer
    - "component-type": ComponentType

- Subdomain
    - "name": Required, String
    - "description": Required, String