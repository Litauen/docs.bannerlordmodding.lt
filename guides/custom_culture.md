# Custom Culture

!!! info "v1.5.8"

    Character creation no longer reads `is_main_culture` when it builds the culture list. SandBox adds six hard-coded StringIds. NavalDLC adds `nord` in its own campaign behavior. A new culture needs XML, then C# that calls `AddCharacterCreationCulture`.

![](/pics/c2soKfU.png)

## Culture XML

Cultures live in `SPCultures` XML. SandBoxCore registers `spcultures.xml`. NavalDLC merges extra cultures from `naval_cultures.xml` and patches `nord` with XSLT.

Copy a full `<Culture>` node from `SandBoxCore\ModuleData\spcultures.xml` and change the ids. The opening of the Vlandia node:

``` xml
	<Culture
		id="vlandia"
		name="{=FjwRsf1C}Vlandia"
		is_main_culture="true"
		color="0xff8D291A"
		color2="0xffF7BF46"
		elite_basic_troop="NPCCharacter.vlandian_squire"
		basic_troop="NPCCharacter.vlandian_recruit"
		melee_militia_troop="NPCCharacter.vlandian_militia_spearman"
		ranged_militia_troop="NPCCharacter.vlandian_militia_archer"
		melee_elite_militia_troop="NPCCharacter.vlandian_militia_veteran_spearman"
		ranged_elite_militia_troop="NPCCharacter.vlandian_militia_veteran_archer"
```

Keep the troop, party-template, notable, name-list, and equipment-roster attributes that node already has. Point them at your own objects, or at vanilla objects you are willing to reuse.

`CultureObject.Deserialize` also reads `start_point_position_x` / `start_point_position_y`, `default_character_creation_body_property`, `naval_factor`, `available_ship_hulls`, and the `<male_names>` / `<female_names>` / `<clan_names>` lists. See [Custom Start Positions](/guides/custom_start_positions/).

`NameGenerator.GenerateFirstNameForPlayer` uses `MaleNameList` / `FemaleNameList`. If those lists are empty, it falls back to the imperial name lists.

Register the file in your module `SubModule.xml` the same way SandBoxCore does:

``` xml
		<XmlNode>
			<XmlName id="SPCultures" path="spcultures" />
			<IncludedGameTypes>
				<GameType value="Campaign" />
				<GameType value="CampaignStoryMode" />
				<GameType value="CustomGame" />
				<GameType value="EditorGame" />
			</IncludedGameTypes>
		</XmlNode>
```

New `<Culture>` nodes merge in from v1.3 onward. Official notes: [Merging Module XML Files with Native](https://moddocs.bannerlord.com/bestpractices/merging_module_xml_files_with_native/). Use [XSLT](https://moddocs.bannerlord.com/bestpractices/xslt_usage_tutorial/) when you must change a culture that another module already loaded.

### `is_main_culture`

`BasicCultureObject.Deserialize` sets `IsMainCulture` from this attribute. Encyclopedia filters, average wage, and multiplayer faction lists still read `IsMainCulture`.

Character creation does **not**. SandBoxCore ships `nord` as `is_main_culture="false"`. NavalDLC XSLT sets it to `true`, and `NavalCharacterCreationCampaignBehavior` still has to add `nord` to the selection list in C#.

## Add the culture to character creation

`CharacterCreationCampaignBehavior.InitializeCharacterCreationCultures` only adds these StringIds:

``` cs
	public void InitializeCharacterCreationCultures(CharacterCreationManager characterCreationManager)
	{
		foreach (CultureObject objectType in Game.Current.ObjectManager.GetObjectTypeList<CultureObject>())
		{
			if (objectType.StringId == "aserai" || objectType.StringId == "battania" || objectType.StringId == "empire" || objectType.StringId == "khuzait" || objectType.StringId == "sturgia" || objectType.StringId == "vlandia")
			{
				characterCreationManager.CharacterCreationContent.AddCharacterCreationCulture(objectType, 1, 10);
			}
		}
	}
```

NavalDLC adds Nord after that:

``` cs
	public void InitializeCharacterCreationCultures(CharacterCreationManager characterCreationManager)
	{
		characterCreationManager.CharacterCreationContent.AddCharacterCreationCulture(Game.Current.ObjectManager.GetObject<CultureObject>("nord"), 1, 10);
	}
```

`AddCharacterCreationCulture(culture, 1, 10)` is the same focus / skill bonus vanilla uses. The culture selection stage then reads `CharacterCreationContent.GetCultures()`.

### Keep vanilla cultures and add yours

Postfix `CharacterCreationCampaignBehavior.InitializeCharacterCreationCultures` and append your culture. Replace `myculture` with your culture StringId.

``` cs
[HarmonyPatch(typeof(CharacterCreationCampaignBehavior), "InitializeCharacterCreationCultures")]
public static class AddCustomCulturePatch
{
    static void Postfix(CharacterCreationManager characterCreationManager)
    {
        CultureObject culture = Game.Current.ObjectManager.GetObject<CultureObject>("myculture");
        if (culture != null)
        {
            characterCreationManager.CharacterCreationContent.AddCharacterCreationCulture(culture, 1, 10);
        }
    }
}
```

A campaign behavior that implements `ICharacterCreationContentHandler` can do the same job. NavalDLC registers that handler at priority 1000 from `OnCharacterCreationInitializedEvent`, after SandBox at 800:

``` cs
characterCreationManager.RegisterCharacterCreationContentHandler(this, 1000);
```

Add the behavior with `CampaignGameStarter.AddBehavior`, as `NavalDLCSubModule` does.

### Show only your cultures

A prefix that skips the original method is still valid, but `SortCultureList` will crash if Vlandia, Sturgia, Empire, Aserai, or Khuzait is missing from the list. Skip or replace that sort as well.

``` cs
[HarmonyPatch(typeof(CharacterCreationCampaignBehavior), "InitializeCharacterCreationCultures")]
public class AddOnlyOurCulturesPatch
{
    static bool Prefix(CharacterCreationManager characterCreationManager)
    {
        foreach (CultureObject cultureObject in Game.Current.ObjectManager.GetObjectTypeList<CultureObject>())
        {
            if (cultureObject.StringId == "myculture")
            {
                characterCreationManager.CharacterCreationContent.AddCharacterCreationCulture(cultureObject, 1, 10);
            }
        }
        return false;
    }
}
```

If NavalDLC is loaded, Nord is added later by `NavalCharacterCreationCampaignBehavior`. Prefix that method too if Nord should stay off the list.

## Culture selection order

`CharacterCreationCultureStageVM.SortCultureList` looks up five cards with `Single` and `CultureID.Contains`:

``` cs
	private void SortCultureList(MBBindingList<CharacterCreationCultureVM> listToWorkOn)
	{
		int swapFromIndex = listToWorkOn.IndexOf(listToWorkOn.Single((CharacterCreationCultureVM i) => i.CultureID.Contains("vlan")));
		Swap(listToWorkOn, swapFromIndex, 0);
		int swapFromIndex2 = listToWorkOn.IndexOf(listToWorkOn.Single((CharacterCreationCultureVM i) => i.CultureID.Contains("stur")));
		Swap(listToWorkOn, swapFromIndex2, 1);
		int swapFromIndex3 = listToWorkOn.IndexOf(listToWorkOn.Single((CharacterCreationCultureVM i) => i.CultureID.Contains("empi")));
		Swap(listToWorkOn, swapFromIndex3, 2);
		int swapFromIndex4 = listToWorkOn.IndexOf(listToWorkOn.Single((CharacterCreationCultureVM i) => i.CultureID.Contains("aser")));
		Swap(listToWorkOn, swapFromIndex4, 3);
		int swapFromIndex5 = listToWorkOn.IndexOf(listToWorkOn.Single((CharacterCreationCultureVM i) => i.CultureID.Contains("khuz")));
		Swap(listToWorkOn, swapFromIndex5, 4);
	}
```

Battania and Nord are not in that swap list. Extra cultures stay in the remaining slots.

`Single` throws if one of those five ids is missing, or if two culture ids contain the same fragment. Do not put `vlan`, `stur`, `empi`, `aser`, or `khuz` in a custom StringId.

To sort by the displayed name instead:

``` cs
[HarmonyPatch(typeof(CharacterCreationCultureStageVM), "SortCultureList")]
public static class SortCultureList_ByNameText_Prefix
{
    static bool Prefix(MBBindingList<CharacterCreationCultureVM> listToWorkOn)
    {
        listToWorkOn.Sort(new NameTextComparer());
        return false;
    }

    private sealed class NameTextComparer : IComparer<CharacterCreationCultureVM>
    {
        public int Compare(CharacterCreationCultureVM x, CharacterCreationCultureVM y)
        {
            string sx = x?.NameText ?? x?.ShortenedNameText ?? x?.Culture?.StringId ?? string.Empty;
            string sy = y?.NameText ?? y?.ShortenedNameText ?? y?.Culture?.StringId ?? string.Empty;
            return StringComparer.InvariantCultureIgnoreCase.Compare(sx, sy);
        }
    }
}
```

### Hide native cultures

Setting `is_main_culture="false"` on Vlandia does **not** remove it from character creation. Either skip `InitializeCharacterCreationCultures` as above, or postfix it and rebuild the list yourself.

Removing a native culture from the game entirely still needs the kingdom / settlement cleanup in [How to remove native kingdoms](/guides/how_to_remove_native_kingdoms/).

## Culture selection cards

<center>
![](/pics/2512281121.png)
</center>

The name under the picture is `GameTexts.FindText("str_culture_rich_name", Culture.StringId)`. The description body is `str_culture_description.{cultureId}`. Vanilla lines live in Native `module_strings.xml`:

``` xml
	<string
		id="str_culture_rich_name.vlandia"
		text="{=8HMyTKF6}Vlandians" />
	<string
		id="str_culture_description.vlandia"
		text="{=ZPaw3WuO}The Vlandians are the descendants of adventurers from the west who lived under the Empire for centuries before forming an independent kingdom. With the decline of imperial authority, they have evolved into a well organised feudal society led by a caste of warlike nobles who prefer to fight with spears and lances on horseback." />
```

NavalDLC ships the Nord pair in `naval_dialog_strings.xml`. Add the same two ids with your culture StringId.

The card sprite is `CharacterCreation\Culture\{cultureId}`. SandBox sprite data lists Vlandia at **541 x 94**:

``` xml
      <Name>CharacterCreation\Culture\vlandia</Name>
      <Width>541</Width>
      <Height>94</Height>
      <CategoryName>ui_charactercreation</CategoryName>
```

If that sprite is missing, `CharacterCreationCultureVisualBrushWidget` falls back to `CharacterCreation\Culture\blank_culture`.

![](/pics/nnjvduV.png)

[Import](/gauntletui/sprites/#import) the PNG as a sprite named after the culture id. The culture stage loads sprite category `ui_charactercreation`. `SpriteData` merges every `*SpriteData.xml` file and keys categories by name, so a later file that redefines `ui_charactercreation` replaces the SandBox category object. Vanilla card parts still exist by name, but they keep pointing at the old category sheets, and those sheets are no longer the ones `ui_charactercreation` loads. Use a new category name if the vanilla cards should stay. That category must be loaded, or `GetSprite` misses the new card and the widget falls back to `blank_culture`.

The culture stage also sets FMOD `MissionCulture` from hard-coded StringIds (`aserai`, `khuzait`, `vlandia`, `sturgia`, `battania`, `empire`, `nord`). A custom id leaves that parameter at `None` unless you patch `CharacterCreationCultureStageView.OnCultureSelected`. Details: [Custom Music in Culture selection menu](/modding/sound/#custom-music-in-culture-selection-menu).

## Culture description art

![](/pics/SYqApNY.png)

The moving images are four sprites stacked on top of each other:

![](/pics/2zkCAS4.png)

Layer 4 stays still. Layer 3 moves a little, layer 2 more, layer 1 the most. `CharacterCreationCultureStage.xml` drives those layers with brushes `Culture.Banner.Layer.4` through `Culture.Banner.Layer.1`. Each brush picks a style whose name is the culture StringId.

Vanilla layer sprites are **952 x 876**:

``` xml
      <Name>CharacterCreation\Culture\vlandia_1</Name>
      <Width>952</Width>
      <Height>876</Height>
```

Name the four files `{cultureId}_1` … `{cultureId}_4`. Leave transparent space at the top and bottom so the art does not run under the description text.

Native already defines the four brushes in `Native\GUI\Brushes\CharacterCreation.xml`. `BrushFactory` loads every `GUI\Brushes\*.xml` file, and a later brush with the same `Name` replaces the earlier one. Copy the Native file into your module and add a style for your culture. A small file that redefines `Culture.Banner.Layer.3` with only your style would drop the vanilla culture styles. Example for layer 3, using the vanilla Vlandia style as the pattern:

``` xml
  <Brush Name="Culture.Banner.Layer.3">
    <Layers>
      <BrushLayer Name="Default"  />
    </Layers>
    <Styles>
      <Style Name="vlandia">
        <BrushLayer Name="Default" Sprite="CharacterCreation\Culture\vlandia_3" />
      </Style>
```

Change `vlandia` to your culture StringId and point the sprite at your `{cultureId}_3` part.

If the style is missing, that layer stays empty.

Demo:

<center>
    <iframe width="640" height="360" src="https://www.youtube.com/embed/LRH9zWHL7sY" frameborder="0" allowfullscreen></iframe>
</center>

## You were born into a family of...

With a custom culture this window is empty by default:

![](/pics/NyqeknN.png)

`SandboxCharacterCreationContent` and `VlandianParentsOnCondition` are gone. Parent, youth, and some adulthood options are `NarrativeMenuOption` objects whose `OnCondition` methods compare `SelectedCulture.StringId` to a vanilla id.

Vlandia retainer, from `CharacterCreationCampaignBehavior`:

``` cs
	private bool VlandiaRetainerNarrativeOptionOnCondition(CharacterCreationManager characterCreationManager)
	{
		return characterCreationManager.CharacterCreationContent.SelectedCulture.StringId == "vlandia";
	}
```

NavalDLC adds Nord family options the same way, and also adds extra coastal options onto the vanilla cultures.

??? info "Vanilla family menus"
    ![](/pics/61myENz.png)
    ![](/pics/PuOXRlv.png)
    ![](/pics/feLgRDw.png)
    ![](/pics/Gdu5u5J.png)
    ![](/pics/co4ShqN.png)
    ![](/pics/hiHlbOV.png)

### Add options from a content handler

This is the NavalDLC path. After SandBox has created `narrative_parent_menu`, add options whose condition checks your culture. Register the behavior with `CampaignGameStarter.AddBehavior`.

``` cs
public class CustomCultureCharacterCreationCampaignBehavior : CampaignBehaviorBase, ICharacterCreationContentHandler
{
    public override void RegisterEvents()
    {
        CampaignEvents.OnCharacterCreationInitializedEvent.AddNonSerializedListener(this, OnCharacterCreationInitialized);
    }

    public override void SyncData(IDataStore dataStore)
    {
    }

    private void OnCharacterCreationInitialized(CharacterCreationManager characterCreationManager)
    {
        characterCreationManager.RegisterCharacterCreationContentHandler(this, 1000);
    }

    void ICharacterCreationContentHandler.InitializeContent(CharacterCreationManager characterCreationManager)
    {
        CultureObject culture = Game.Current.ObjectManager.GetObject<CultureObject>("myculture");
        if (culture != null)
        {
            characterCreationManager.CharacterCreationContent.AddCharacterCreationCulture(culture, 1, 10);
        }
    }

    void ICharacterCreationContentHandler.AfterInitializeContent(CharacterCreationManager characterCreationManager)
    {
        NarrativeMenu parentMenu = characterCreationManager.GetNarrativeMenuWithId("narrative_parent_menu");
        parentMenu.AddNarrativeMenuOption(new NarrativeMenuOption(
            "myculture_retainer_option",
            new TextObject("{=myculture_retainer}A baron's retainers"),
            new TextObject("{=myculture_retainer_desc}Your father served a local lord."),
            GetRetainerArgs,
            RetainerOnCondition,
            RetainerOnSelect,
            null));
    }

    void ICharacterCreationContentHandler.OnStageCompleted(CharacterCreationStageBase stage)
    {
    }

    void ICharacterCreationContentHandler.OnCharacterCreationFinalize(CharacterCreationManager characterCreationManager)
    {
    }

    private void GetRetainerArgs(NarrativeMenuOptionArgs args)
    {
        args.SetAffectedSkills(new SkillObject[] { DefaultSkills.Riding, DefaultSkills.Polearm });
        args.SetFocusToSkills(1);
        args.SetLevelToSkills(10);
        args.SetLevelToAttribute(DefaultCharacterAttributes.Social, 1);
    }

    private bool RetainerOnCondition(CharacterCreationManager characterCreationManager)
    {
        return characterCreationManager.CharacterCreationContent.SelectedCulture.StringId == "myculture";
    }

    private void RetainerOnSelect(CharacterCreationManager characterCreationManager)
    {
        characterCreationManager.CharacterCreationContent.SetParentOccupation("retainer");
    }
}
```

Add matching options to `narrative_youth_menu` as well. Childhood and education options are mostly occupation checks, not culture checks.

[Custom character backgrounds](/guides/custom_character_backgrounds/) still describes injecting a `CharacterCreationState`. On 1.5.8 the vanilla content type is `CharacterCreationCampaignBehavior`, not `SandboxCharacterCreationContent`.

### Reuse a vanilla culture's options

Harmony can postfix a private condition such as `VlandiaRetainerNarrativeOptionOnCondition` and also return true for your culture. Every Vlandia parent option has its own condition method (`VlandiaMerchantNarrativeOptionOnCondition`, and so on). Youth options are separate again.

OnSelect still builds equipment ids from **your** culture StringId:

``` cs
	private string GetMotherEquipmentId(CharacterCreationManager characterCreationManager, string occupationType, string cultureId)
	{
		characterCreationManager.CharacterCreationContent.TryGetEquipmentToUse(occupationType, out var equipmentId);
		return "mother_char_creation_" + equipmentId + "_" + cultureId;
	}
```

Vanilla Vlandia roster:

``` xml
	<EquipmentRoster
		id="mother_char_creation_retainer_vlandia"
		culture="Culture.vlandia">
```

Copy the character-creation rosters and rename the culture suffix. The `*_none_*` defaults live in SandBoxCore `sandboxcore_equipment_sets.xml` (`mother_char_creation_none_vlandia`, `father_char_creation_none_vlandia`). Occupation and player-age rosters live in SandBox `sandbox_equipment_sets.xml`. The ids the menus request are:

- `mother_char_creation_none_{cultureId}`
- `father_char_creation_none_{cultureId}`
- `mother_char_creation_{occupation}_{cultureId}`
- `father_char_creation_{occupation}_{cultureId}`
- `player_char_creation_childhood_age_{cultureId}_{occupation}_m` / `_f`
- `player_char_creation_education_age_{cultureId}_{occupation}_m` / `_f`
- `player_char_creation_{cultureId}_{occupation}_m` / `_f`

NavalDLC ships the Nord set in `naval_equipment_sets.xml`, including `mother_char_creation_none_nord` and `mother_char_creation_retainer_nord`.

If those rosters are missing, the parents spawn with empty gear even when the menu options appear.

## Coronation scene

Without a matching troop the coronation guards can spawn with no clothes:

![](/pics/2409180854.png)

`CampaignSceneNotificationHelper.GetBodyguardOfCulture` maps culture StringId to a troop. Unknown cultures fall back to `fighter_sturgia`:

``` cs
		string objectName = culture.StringId switch
		{
			"battania" => "battanian_fian_champion", 
			"khuzait" => "khuzait_khans_guard", 
			"vlandia" => "vlandian_banner_knight", 
			"aserai" => "mamluke_palace_guard", 
			"sturgia" => "druzhinnik_champion", 
			"empire" => "imperial_legionary", 
			"nord" => "nord_huscarl", 
			_ => "fighter_sturgia", 
		};
		return new SceneNotificationData.SceneNotificationCharacter(MBObjectManager.Instance.GetObject<CharacterObject>(objectName));
```

Patch that method and return a troop that exists in your module:

``` cs
[HarmonyPatch(typeof(CampaignSceneNotificationHelper), "GetBodyguardOfCulture")]
public class CampaignSceneNotificationHelper_GetBodyguardOfCulture_Patch
{
    private static bool Prefix(ref SceneNotificationData.SceneNotificationCharacter __result, CultureObject culture)
    {
        if (culture.StringId != "myculture")
        {
            return true;
        }
        CharacterObject troop = MBObjectManager.Instance.GetObject<CharacterObject>("vlandian_banner_knight");
        __result = new SceneNotificationData.SceneNotificationCharacter(troop);
        return false;
    }
}
```

Replace `vlandian_banner_knight` with your guard troop id.

The coronation title uses `GameTexts.FindText("str_liege_title", culture.StringId)` (and `str_liege_title_female`). Conversation lines use `FindMatchingTextOrNull` and culture tags. Vanilla Vlandia lines live in SandBox `comment_strings.xml`:

``` xml
	<string
		id="str_liege_title.vlandia"
		text="{=80C0gWJ4}king of the Vlandians">
		<tags>
			<tag
				tag_name="VlandianTag" />
		</tags>
	</string>
	<string
		id="str_liege_title_female.vlandia"
		text="{=Tvy4UvJC}queen of the Vlandians">
		<tags>
			<tag
				tag_name="VlandianTag" />
		</tags>
	</string>
```

Add `str_liege_title.{cultureId}` and `str_liege_title_female.{cultureId}`. A tag is optional for `FindText`; conversation matching scores tagged variations higher.

Fixed scene:

![](/pics/2409180859.png)

## Dialog text and voices

Culture-specific conversation lines are `GameText` variations with tags such as `VlandianTag`. `VlandianTag.IsApplicableTo` is `character.Culture.StringId == "vlandia"`. `ConversationTagHelper.TribalVoiceGroup` is another hard-coded StringId list (`sturgia`, `aserai`, `khuzait`, `battania`, `vlandia`, `nord`, `vakken`).

A custom culture does not match those tags, so it gets the default lines.

The old workaround swaps `CharacterObject.Culture` for the duration of `ConversationManager.FindMatchingTextOrNull`. That setter exists on `BasicCharacterObject`. Some users reported that the swap does not always stick. Prefer tagged strings plus a `ConversationTag` subclass whose `IsApplicableTo` checks your culture StringId. `ConversationManager` collects `ConversationTag` subclasses from active game assemblies that reference the CampaignSystem assembly.

``` cs
public class MycultureTag : ConversationTag
{
    public override string StringId => "MycultureTag";

    public override bool IsApplicableTo(CharacterObject character)
    {
        return character.Culture.StringId == "myculture";
    }
}
```

Then tag your `comment_strings` / dialog XML with `MycultureTag`.

## Custom Battle

`is_main_culture` does not add a culture to Custom Battle either. The faction row is a hard-coded C# list. See [Custom Faction in Custom Battle](/guides/custom_battle_faction/).

## Other changes

* [Menu backgrounds](/guides/custom_menu_background/)
* [Starting positions](/guides/custom_start_positions/)
* [Custom character backgrounds](/guides/custom_character_backgrounds/)
