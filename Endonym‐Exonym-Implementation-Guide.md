Note: This guide was written in the context of TNO, things may apply differently in your own mod.

_Written by Auskommissar and Marethyu_

If you’re not already familiar, the Endonym-Exonym naming system that came with Unfinished Business allows you to toggle between whether you want to see state and city names in English or the native language of whoever’s controlling the place. It’s a neat little feature that has meant we are able to cater to players who want either, putting an end to the days where the team was unsure on how to approach this subject, resulting in a haphazard and inconsistent mix of names that satisfied few. 

This text is intended to help understand how to code the endo-exo system. Before you do so, it’s important to be familiar with how the concept works first - it’s not as straightforward as English name/Native language name.

Endo-exo has three settings that can be toggled between: **Endonyms**(Native language names), **Exonyms**(English names), and **Default**. The first two are fairly straightforward as to what they do, while default mode is, well, a default that lets us use what’s best/most fitting instead of having to conform to either extreme (see below)

It’s important to note the difference between **renamings**, ex. Tsaritsyn/Stalingrad and **different language names**, ex. Rome/Roma - the former is a different name entirely, not just a translation, and would apply regardless of which mode the game is on, including in Exonym/English which is usually static in most cases. Different names can have their own endo-exo distinctions, ex. Saigon/Sài Gòn - Ho Chi Minh City/Thành phố Hồ Chí Minh. In certain cases though, the distinction between if something counts as a renaming or endonym can be blurred, often when a language name becomes prominent or entrenched enough - after all, do we still use the name Breslau over Wrocław even though the former was once the predominant exonym in English? What if the new ruling authorities proclaim the exonym to be a new/separate name entirely, rather than consider it a mere translation?
Any uncertainties like this should preferably be considered before work on an area is started.

# STEPS FOR ADDING ENDO-EXO TO A STATE (or any victory points within that state):

The relevant files involved are `common/scripted_effects/rename_button_scripted_effects.txt`, `scripted_effects/state_control_[relevant region]_effects.txt`, and the `history file of the specific state`.

Note: For the state_control_[region]_effects.txt, the files can be organized however one wishes, whether based on spheres of influence as in the case of TNO or simply geographical areas like Europe, Asia etc.

## **STEP 1: Determine which type of endo-exo code applies.** 
Depending on the situation, the code needed differs. Falls into one of 3 categories based on the renamings inside the state:

A.`SOLE ENGLISH-NATIVE` renamings: Places where there is no possible renaming or name change between different language names and only has one English/native distinction, ex. Vienna/Wien, which will never fall under the control of anyone other than German entities.
 
B.`UNIVERSAL` renamings - If the state has any renamings (most likely ones to different names entirely) that can apply even in Exonym/English mode. In other words, the names aren’t static even in Exo mode.

C.`STATE` renamings - Anything not covered by the above options (names are static in Exo mode and name changes based on different controllers are possible). The most common type.

## **STEP 2: Find your way to the right section of the file.** 
I’ve seen people dump renaming code wherever, don’t do this please, it makes maintenance harder for all of us.

rename_button_scripted_effects.txt is sorted by `region > starting tag (in alphabetical order) > state id (numerical order)` 

state_control_[region]_effects.txt is sorted by `starting tag (in alphabetical order) > state id (numerical order)` 

Note: In the localization file, the base name, ex. `STATE_629:` (without any suffix at the end, ex. `STATE_629_jap`) is always the English name - there is no such thing as `STATE_629_normal: “Hawaii”` unless a full renaming is involved, not an endonym. Same goes for VPs.

From here, things differ depending on the category.

## **_FOR ‘SOLE ENGLISH-NATIVE’ RENAMINGS_** 

### **STEP 3: Implement the renaming script.**

For these, you only have to put in the renaming under the relevant section of `rename_button_scripted_effects`, no conditional statements other than a single one for renames that only happen in endonym mode but not default.

<div align="center">
<img width="953" height="551" alt="image" src="https://github.com/user-attachments/assets/b864e431-4c42-4917-b566-9a5b3ae5fae3" /><br/>
</div>

<div align="center">
<img width="1105" height="320" alt="image" src="https://github.com/user-attachments/assets/75bfc222-f6b2-4653-8191-73c4b97dbdf8" /><br/>
</div>

Code-wise, the difference with these is that their scripts are only executed when the endo-exo button is clicked - not when states switch control in addition to the former as the others are because there is no need.

---

## **_FOR ‘UNIVERSAL’ RENAMINGS_**

### **STEP 3: Setup the state flag**
Under the history/states file for the relevant states, add the following if it isn’t there already:

`set_state_flag = universal_renamings`

### **STEP 4: Implement the renaming script.**
Go to the relevant `state_control_[region]_effects.txt`, and ONLY this file, and create the scripted effect for which names will be used under which controller and which endo-exo mode, including Exonym mode.

---

## **_FOR ‘STATE’ RENAMINGS_**

### **STEP 3: Setup the state flag** 
Under the history/states file for the relevant states, add the following if it isn’t there already:

`set_state_flag = state_renamings`

### **STEP 4: Implement the renaming script.** 
Go to the relevant `state_control_[region]_effects.txt`, and create the scripted effect for which names will be used under which controller and which endo-exo mode, except for Exonym mode. 

### **STEP 5: Insert duplicate.**
Copy the state’s scripted effect block in `state_control_[region]_effects.txt`, and paste a copy in the relevant section of `rename_button_scripted_effects.txt`.

The reason for this duplicate is to reduce the checks the game engine must perform when you switch endo-exo modes; it only has to run one large effect rather than hundreds of effects that require a prior check each.

<div align="center">
<img width="512" height="332" alt="image" src="https://github.com/user-attachments/assets/7dbd36d1-eddf-4c24-9bc6-072caa8be4f8" /><br/>
</div>

<div align="center">
<img width="881" height="567" alt="image" src="https://github.com/user-attachments/assets/20b2273b-6759-496c-a76c-974ce4ad40b5" /><br/>
</div>

---

Essentially, Universal and State renamings follow the same procedure, with the sole key difference being that State renamings require a copy in the regional naming file and don’t need to include what happens when the game is set to Exonym mode.

If there is no endonym-exonym distinction or possible renamings present (ex. Illinois, Rio de Janeiro, Birmingham), you don’t have to do anything.

# DEFAULT MODE NAMING GUIDELINES

### **OVERVIEW**
Generally, the intention is to be an in-between of the pure endonym and pure exonym settings that presents things in a way that allows for recognisable common usage to the audience, as well as variation when appropriate. It’ll also let us use what’s best for the narrative and flavor aspects of the game when we want.

Still, this section is only intended to be a brief outline; by no means should this be the end guide to which loc version is preferred for which situation. Things like this will obviously have to take in case-to-case nuances, and I’d recommend discussing and clearing up default mode related ambiguities before starting work on a specific area so things go more smoothly.

### **RENAMED CITIES**
As said, the renaming of a city (ex. Santo Domingo to Ciudad Trujillo) is not an endonym and renamed cities have the new name in all endo-exo settings. 

### **PROMINENT LOCATIONS**
For places that are well known or prominent in modern culture, English exonyms should be preferred, especially when it comes to cities. This may not apply if it isn’t owned by the same nation as otl depending on what it is.

### **CITIES ON CORE TERRITORY**
Usually safe to use endonyms here, though still lean towards English exonyms if they were used during this period.    

### **CITIES IN COLONIES THAT USE A DIFFERENT LANGUAGE’S ROMANISED TRANSLITERATION**
Includes cities in colonies that are essentially the same name but romanised through a different language, examples being Italian Africa and Japanese Malaya. Preferred usage should be the exonym mode version. Personally I’ve found these instances to have caused the most headaches.

### **HISTORICAL REGIONS**
For states that fall under a region/area that exists outside of a purely state administrative context, it depends on how well established and dominant the English version is over the native version. Usually leads towards using the endonym otherwise.

### **STATES NAMED AFTER A CITY**
Applies to the state, not the city but in these cases stick with the native name for the state name if it only contains the name of the city itself. Also applies to state names sourced from purely administrative divisions, which in most cases are going to be cities anyway.

### **STATES NAMED AFTER GEOGRAPHICAL FEATURES (ex. mountain ranges)**
Again, case by case basis but err on the side of English


### **THE REICH’S EASTERN RKs AND SIMILAR TERRITORIES**
Bit of a unique case here and an example of making the map reflect what we want to show out of the narrative. With the exception of geographical features, places in the Lebensraum should only use German names when controlled by Nazi Germany and its offshoots. This is to highlight their genocidal policies and goals, in contrast to colonial territories that at least aren’t trying to completely eliminate most of the native population. 

This can apply to a lesser degree with other governments who have adopted assimilationist policies such as Turkey. This is reflected in the map by having the Turkish endonyms be utilized in the default and endonym modes in Turkish controlled territory but still being able to view the English exonyms in the exonym mode.

# **OTHER NOTES**

- As a general fallback, choose English names for victory points and native for state names, or what would simply ‘feel right’ for default mode in the situation.
- For regions that are divided between two countries, consider using exonyms for the relevant states to show how it’s the same place divided, like Tyrol and South Tyrol for instance
- Applies to exonym mode as well, but don’t use English exonyms that are obsolete, ex. Trebizond for Trabzon, though in that case the name would become Trebizond if it came under the control of Greece/Armenia again.

---

# DEFINING ENDONYMS PER COUNTRY

### **OVERVIEW**
When implementing an Endo-Exo interaction, it may prove difficult to account for all the possible owners of a state as well as account for each owner's different situations, like political shifts, that might warrant additional changes. To solve this, countries are organized into arrays pertaining to their primary language of use (this can also extend to their colonies, ex. German RKs, Italian colonies, Japanese garrisons etc.).

This ensures that an Endo-Exo interaction for one language will work for all countries that share the same language, reducing the chance of an interaction not functioning for a certain country as well as providing a dynamic way to include or exclude a country from an Endo-Exo interaction if their situation changes.

## **STEP 1: Determine which language array a country's tag belongs to.**

The arrays can be located in the `TNO_endo_exo_names_init` effect in the `rename_button_scripted_effects.txt` file. The array where a country belongs to should be based on its situation at the start of the game. 

<div align="center">
<img width="347" height="261" alt="image" src="https://github.com/user-attachments/assets/1e2b104f-1fc2-4ac6-b95e-d2a0821230cd" /><br/>
<i>Countries that also appear later on should be included in the array.</i><br/><br/>
</div>

## **STEP 2: Implement the language array in the renaming script.**

Use this format and change the array based on the language that the Endo-Exo interaction is intended for:

`controller = { is_in_array = { global.[language]_names = THIS } }`
<div align="center">
<img width="595" height="790" alt="image" src="https://github.com/user-attachments/assets/96e1fce6-b09d-4abf-8295-8bbf72001a44" /><br/>
<i>For rename_button_scripted_effects.txt</i><br/><br/>
</div>

<div align="center">
<img width="583" height="880" alt="image" src="https://github.com/user-attachments/assets/6c4f9d89-812c-420c-aba6-d3bd65018302" /><br/>
<i>For state_control_[region]_effects.txt</i><br/><br/>
</div>

Note: If further distinction between owners from one language array is still required, one can utilize the format below to make separate Endo-Exo interactions for each potential owner.

<div align="center">
<img width="586" height="835" alt="image" src="https://github.com/user-attachments/assets/97068a30-7d58-4fe8-b3fd-4e9db14fa0ce" /><br/>
</div>

--- 

# **ADDING OR REMOVING A COUNTRY FROM A LANGUAGE ARRAY**

Should a country's situation change such that their primary language changes as well (examples include colonial subjects becoming independent, the ruling party institutes a new language policy etc.), then they may be removed from their previous language array and vice versa.

## **STEP 1: Insert the appropriate scripted effect within the country's effect block.**

The format for this code is `TNO_endo_exo_add_[language]_names` or `TNO_endo_exo_remove_[language]_names`.

<div align="center">
<img width="333" height="209" alt="image" src="https://github.com/user-attachments/assets/1801e7e4-d913-4ae6-99b2-afec60936de9" /><br/>
<i>For adding a country to a language array</i><br/><br/>
</div>

<div align="center">
<img width="454" height="334" alt="image" src="https://github.com/user-attachments/assets/20713208-70e1-48d8-8342-9bfbd35f9106" /><br/>
<i>For removing a country to a language array</i><br/><br/>
</div>

<div align="center">
<img width="537" height="159" alt="image" src="https://github.com/user-attachments/assets/9afb4581-3d9b-450a-908e-77a7dc31aa97" /><br/>
<i>A country can be simultaneously removed and added to different arrays as well</i><br/><br/>
</div>

---

# COMMON SCENARIOS AND FORMATTING

This section serves as further reference on how the code should be structured depending on a given scenario. Note that these formats serve as general reference which may be used in conjunction with one another and that there are special cases from time to time. 

## **ENGLISH-NATIVE RENAMINGS WITH NO OWNER SWAPS**
See `SOLE ENGLISH-NATIVE` renaming entry.

---

## **ENGLISH-NATIVE RENAMINGS WITH OWNER SWAPS**
A variant of the `SOLE ENGLISH-NATIVE` renaming which follows the same rules except for the fact the state has the potential to be owned by another country, meaning the English/native distinction cannot occur when it is not owned by its native country. In this scenario, an edited version of the `STATE` renaming format must be used to ensure that this distinction is accounted for.

<div align="center">
<img width="377" height="221" alt="image" src="https://github.com/user-attachments/assets/d30c6c16-62b0-459c-8c56-9f1de0d0b93d" /><br/>
<i>For rename_button_scripted_effects.txt</i><br/><br/>
</div>
<div align="center">
<img width="366" height="223" alt="image" src="https://github.com/user-attachments/assets/dc075aaa-4b1e-4883-b48d-2e628fdaa73f" /><br/>
<i>For state_control_[region]_effects.txt</i><br/><br/>
</div>

Note: Don't forget to put the `state_renamings` flag in the respective state's file, which can be found in the history folder.<br/><br/>

---

## **STATES NAMED AFTER A CITY**
See `STATES NAMED AFTER A CITY` entry.

<div align="center">
<img width="550" height="158" alt="image" src="https://github.com/user-attachments/assets/d4ea3d27-6394-44cf-80a1-1c3e98e74489" /><br/>
<i>For if the state doesn't change owners; similar to 'SOLE ENGLISH-NATIVE' renamings</i><br/><br/>
</div>

<div align="center">
<img width="610" height="664" alt="image" src="https://github.com/user-attachments/assets/451811a3-b561-4fbd-9d5d-cfc3f014fa28" /><br/>
</div>
<div align="center">
<img width="586" height="704" alt="image" src="https://github.com/user-attachments/assets/15ff1532-9050-4dd2-8adf-50cdefc19afe" /><br/>
<i>For if the state also changes names depending on the owner</i><br/><br/>
</div>

---

## **GEOGRAPHICAL FEATURES**
Case-by-case basis. Generally if a geographic feature is better known in its native name rather than in its English translation, the native name will appear as the default. Otherwise, the native name only appears in the endonym mode.

<div align="center">
<img width="331" height="23" alt="image" src="https://github.com/user-attachments/assets/e6c8c3fc-193e-4697-81fa-1bb7a839f023" /><br/>
<i>For rename_button_scripted_effects.txt</i><br/><br/>
</div>
<div align="center">
<img width="197" height="45" alt="image" src="https://github.com/user-attachments/assets/83ce7f69-c757-4913-bf6d-a3efdcfd7a8a" /><br/>
<i>For if the native name is used over its English translation</i><br/><br/>
</div>

<div align="center">
<img width="556" height="424" alt="image" src="https://github.com/user-attachments/assets/8be682f6-126c-47d2-ba31-ba33a9a44d09" /><br/>
<i>For state_control_[region]_effects.txt</i><br/><br/>
</div>
<div align="center">
<img width="286" height="49" alt="image" src="https://github.com/user-attachments/assets/21768e5f-6db5-4d88-8d56-c55af2493c8c" /><br/>
<i>For if the English translation is used over its native name</i><br/><br/>
</div>

---

## **COLONIAL LOCATIONS WITH A DIFFERENT LANGUAGE'S ROMANIZATION/TRANSLITERATION**
See `CITIES IN COLONIES THAT USE A DIFFERENT LANGUAGE’S ROMANISED TRANSLITERATION`. Examples include sections of Germany, Italy, Japan and their colonies. Which modes the name appears in depends on various factors, such as the policies of the occupying country or how assimilated the colony is.

<div align="center">
<img width="558" height="356" alt="image" src="https://github.com/user-attachments/assets/da577ea4-4f33-4f71-b62c-037113931a11" /><br/>
</div>
<div align="center">
<img width="552" height="358" alt="image" src="https://github.com/user-attachments/assets/ae191736-2003-4f58-9269-284ff8b229f2" /><br/>
<i>For states with lax policies or states with little assimilation</i><br/><br/>
</div>

<div align="center">
<img width="534" height="242" alt="image" src="https://github.com/user-attachments/assets/2415d095-1a61-4d64-9b9a-735b86e7eb04" /><br/>
</div>
<div align="center">
<img width="541" height="237" alt="image" src="https://github.com/user-attachments/assets/69abbd58-c313-49db-b60a-050e37ebc842" /><br/>
<i>For states with harsh policies or states that are heavily assimilated</i><br/><br/>
</div>

 Note: As mentioned prior, states that have very harsh policies or are very assimilated by their occupiers often only change names if the initial occupier no longer owns them (for example Japanese Korea or the German RKs.) In cases like those, it is best to use `UNIVERSAL` renaming to prevent them from switching to their English exonyms in exonym mode.

---

## **POLITICALLY RENAMED LOCATIONS**
While the `RENAMED CITIES` section of the guide says renamings should apply to all modes, upon further inspection it is another case-by-case basis. This is because the use of a new name depends on various factors, such as how prominent the English name of the place is, the amount of recognition given by other countries to the new name etc.. In short, these design choices should be finalized before implementation, but below are formats used to handle cases like these.

<div align="center">
<img width="543" height="251" alt="image" src="https://github.com/user-attachments/assets/772955d7-839c-488e-8130-de4ccbc4e217" /><br/>
</div>
<div align="center">
<img width="543" height="251" alt="image" src="https://github.com/user-attachments/assets/6c255623-d9e8-414e-8719-12a3e3f501e3" /><br/>
</div>
<div align="center">
<img width="604" height="42" alt="image" src="https://github.com/user-attachments/assets/53ca844c-2565-43f2-a2ce-14fc8a14eadf" /><br/>
<i>For places which were renamed but whose original names are still referenced in the exonym mode</i><br/><br/>
</div>

<div align="center">
<img width="641" height="487" alt="image" src="https://github.com/user-attachments/assets/facf7b3c-0da4-4d4d-ae52-6cd3db8df9e9" /><br/>
<i>For places which were renamed and whose new names are used in all modes</i><br/><br/>
</div>

Note 1: The utilization of this aspect leans into TNO's worldbuilding, as it showcases how political changes are able to affect even physical locations. However, it should be used with proper consideration of the politics of the country and the history of the region affected.

Note 2: Should a state have an Endo-Exo interaction that depends on political shifts, it is best to include the scripted effect `TNO_force_update_renamings` inside the effect block (as seen below) so that the interaction will immediately trigger instead of only triggering if the naming mode is switched via the Endo-Exo button.

<div align="center">
<img width="537" height="832" alt="image" src="https://github.com/user-attachments/assets/361c3972-adf9-4b8e-9447-959e2bf3cf53" /><br/>
<i>The scripted effect is needed for this event because Ramfis is no longer the leader of the Dominican Republic</i><br/><br/>
</div>

---

## **CITIES RENAMED AFTER A SET DATE**
Similarly to politically renamed cities, some cities' names change within the timespan of TNO and are generally the new names in all modes (while also possibly having their own Endo-Exo interactions.) Setting this up requires an additional step which will be shown
below.

### **STEP 1: Implement the renaming script.**

The code layout will depend on the scenario, but generally it should look like the sample below. 

Locations renamed after a set date are handled using the `universal_renamings` flag as to prevent them from reverting to their old names when the Endo-Exo button is pressed. Remember that when implementing the date that the name can/or will switch, the date format is YYYY/MM/DD.

<div align="center">
<img width="634" height="819" alt="image" src="https://github.com/user-attachments/assets/d4c6df34-154d-4d9c-91d3-7e9b5bf20de0" /><br/>
</div>

### **STEP 2: Create a corresponding event.**

Create the event in TNO_exo_endo.txt following this format and replace the state id with the state id you are implementing an Endo-Exo interaction for.

<div align="center">
<img width="583" height="382" alt="image" src="https://github.com/user-attachments/assets/d92892e7-b66a-427c-b544-78d369a96c18" /><br/>
</div>

### **STEP 3: Set the event's trigger date**

Set the event to trigger in TNO_on_startup_actions.txt. The days in which the event will fire in should line up exactly on the date that the interaction can trigger, otherwise it will not work.

<div align="center">
<img width="387" height="94" alt="image" src="https://github.com/user-attachments/assets/95c61fed-9454-4ba2-96aa-35c27001a255" /><br/>
<i>Based on the previous example, its event is set to trigger 2557 days after the start date on Jan. 1st, 1969.</i><br/><br/>
</div>