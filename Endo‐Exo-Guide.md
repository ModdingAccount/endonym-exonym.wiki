Note: This guide was written in the context of TNO in mind, some things may apply differently in your own modification.

Written by Auskommisar and Marethyu 

If you’re not already familiar, the Endonym-Exonym naming system that came with Unfinished Business allows you to toggle between whether you want to see state and city names in English or the native language of whoever’s controlling the place. It’s a neat little feature that has meant we are able to cater to players who want either, putting an end to the days where the team was unsure on how to approach this subject, resulting in a haphazard and inconsistent mix of names that satisfied few. 

This text is intended to help understand how to code the endo-exo system. Before you do so, it’s important to be familiar with how the concept works first - it’s not as straightforward as English name/Native language name.

Endo-exo has three settings that can be toggled between: **Endonyms**(Native language names), **Exonyms**(English names), and **Default**. The first two are fairly straightforward as to what they do, while default mode is, well, a default that lets us use what’s best/most fitting instead of having to conform to either extreme (see below)

It’s important to note the difference between **renamings**, ex. Tsaritsyn/Stalingrad and **different language names**, ex. Rome/Roma - the former is a different name entirely, not just a translation, and would apply regardless of which mode the game is on, including in Exonym/English which is usually static in most cases. Different names can have their own endo-exo distinctions, ex. Saigon/Sài Gòn - Ho Chi Minh City/Thành phố Hồ Chí Minh. In certain cases though, the distinction between if something counts as a renaming or endonym can be blurred, often when a language name becomes prominent or entrenched enough - after all, do we still use the name Breslau over Wrocław even though the former was once the predominant exonym in English? What if the new ruling authorities proclaim the exonym to be a new/separate name entirely, rather than consider it a mere translation?
Any uncertainties like this should preferably be considered before work on an area is started.

# STEPS FOR ADDING ENDO-EXO TO A STATE (or any victory points within that state):

The relevant files involved are `common/scripted_effects/rename_button_scripted_effects.txt`, `scripted_effects/state_control_[relevant region]_effects.txt`, and the `history file of the specific state`.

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
<img width="953" height="551" alt="image" src="https://github.com/user-attachments/assets/cf6befab-ef4e-4d72-b5e7-b8c7b1e10d1d" /><br/>
</div>

<div align="center">
<img width="1105" height="320" alt="image" src="https://github.com/user-attachments/assets/882cdea9-c07b-4db8-acbd-1161238e98b5" /><br/>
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
<img width="512" height="332" alt="image" src="https://github.com/user-attachments/assets/ea0af90a-d8ae-4935-bfa9-a8956b599afb" /><br/>
</div>

<div align="center">
<img width="881" height="567" alt="image" src="https://github.com/user-attachments/assets/07a0f582-8b50-44af-9611-1ea49075ffac" /><br/>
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
<img width="347" height="261" alt="image" src="https://github.com/user-attachments/assets/3c389e7a-6749-48d8-8323-fdbb91ea4179" /><br/>
<i>Countries that also appear later on should be included in the array.</i><br/><br/>
</div>

## **STEP 2: Implement the language array in the renaming script.**

Use this format and change the array based on the language that the Endo-Exo interaction is intended for:

`controller = { is_in_array = { global.[language]_names = THIS } }`
<div align="center">
<img width="595" height="790" alt="image" src="https://github.com/user-attachments/assets/c94b0e95-a783-45ec-90e5-68d126a57ab9" /><br/>
<i>For rename_button_scripted_effects.txt</i><br/><br/>
</div>

<div align="center">
<img width="583" height="880" alt="image" src="https://github.com/user-attachments/assets/b040a920-b7b7-45cc-a64c-ad7dd9c16052" /><br/>
<i>For state_control_[region]_effects.txt</i><br/><br/>
</div>

Note: If further distinction between owners from one language array is still required, one can utilize the format below to make separate Endo-Exo interactions for each potential owner.

<div align="center">
<img width="586" height="835" alt="image" src="https://github.com/user-attachments/assets/524e94ff-861c-44a5-a270-ffc072e6fd8c" /><br/>
</div>

--- 

# **ADDING OR REMOVING A COUNTRY FROM A LANGUAGE ARRAY**

Should a country's situation change such that their primary language changes as well (examples include colonial subjects becoming independent, the ruling party institutes a new language policy etc.), then they may be removed from their previous language array and vice versa.

## **STEP 1: Insert the appropriate scripted effect within the country's effect block.**

The format for this code is `TNO_endo_exo_add_[language]_names` or `TNO_endo_exo_remove_[language]_names`.

<div align="center">
<img width="333" height="209" alt="image" src="https://github.com/user-attachments/assets/fbd8c2c0-442c-4cbd-a317-3f150ceffa2f" /><br/>
<i>For adding a country to a language array</i><br/><br/>
</div>

<div align="center">
<img width="454" height="334" alt="image" src="https://github.com/user-attachments/assets/d228e692-8bee-4bfe-ae7e-a100113554c3" /><br/>
<i>For removing a country to a language array</i><br/><br/>
</div>

<div align="center">
<img width="537" height="159" alt="image" src="https://github.com/user-attachments/assets/be4b1cbe-2393-418f-ac1b-31a3e3d5ddf6" /><br/>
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
<img width="377" height="221" alt="image" src="https://github.com/user-attachments/assets/76953226-d07c-45c4-bb6f-d4001c8c0527" /><br/>
<i>For rename_button_scripted_effects.txt</i><br/><br/>
</div>
<div align="center">
<img width="366" height="223" alt="image" src="https://github.com/user-attachments/assets/668ee7c4-4e1d-410f-9f9a-a204766a0dcb" /><br/>
<i>For state_control_[region]_effects.txt</i><br/><br/>
</div>

Note: Don't forget to put the `state_renamings` flag in the respective state's file, which can be found in the history folder.<br/><br/>

---

## **STATES NAMED AFTER A CITY**
See `STATES NAMED AFTER A CITY` entry.

<div align="center">
<img width="550" height="158" alt="image" src="https://github.com/user-attachments/assets/52692b4d-6732-42e7-a260-8e2775a9cc63" /><br/>
<i>For if the state doesn't change owners; similar to 'SOLE ENGLISH-NATIVE' renamings</i><br/><br/>
</div>

<div align="center">
<img width="610" height="664" alt="image" src="https://github.com/user-attachments/assets/ba7fdc35-271d-4064-bdb9-343f7eacbb28" /><br/>
</div>
<div align="center">
<img width="586" height="704" alt="image" src="https://github.com/user-attachments/assets/2cc72146-f564-4e62-9b44-06e9effd6790" /><br/>
<i>For if the state also changes names depending on the owner</i><br/><br/>
</div>

---

## **GEOGRAPHICAL FEATURES**
Case-by-case basis. Generally if a geographic feature is better known in its native name rather than in its English translation, the native name will appear as the default. Otherwise, the native name only appears in the endonym mode.

<div align="center">
![An Example of Geographc Features Renaming Code](https://imgur.com/z3BQ4mG.png)<br/>
<i>For rename_button_scripted_effects.txt</i><br/><br/>
</div>
<div align="center">
![An Example of Geographc Features Renaming Code - Part 2](https://imgur.com/iadXNZL.png)<br/>
<i>For if the native name is used over its English translation</i><br/><br/>
</div>

<div align="center">
<img width="331" height="23" alt="image" src="https://github.com/user-attachments/assets/f5eb1e10-10c3-4ecb-933e-27dccb2de07f" />
<br/>
<i>For state_control_[region]_effects.txt</i><br/><br/>
</div>
<div align="center">
<img width="197" height="45" alt="image" src="https://github.com/user-attachments/assets/0658ec6d-940a-41db-aa4c-bdff3dee39d2" /><br/>
<i>For if the English translation is used over its native name</i><br/><br/>
</div>

---

## **COLONIAL LOCATIONS WITH A DIFFERENT LANGUAGE'S ROMANIZATION/TRANSLITERATION**
See `CITIES IN COLONIES THAT USE A DIFFERENT LANGUAGE’S ROMANISED TRANSLITERATION`. Examples include sections of Germany, Italy, Japan and their colonies. Which modes the name appears in depends on various factors, such as the policies of the occupying country or how assimilated the colony is.

<div align="center">
![An Example of Romanization/Transliteration Renaming Code](https://imgur.com/nAd8bNm.png)<br/>
</div>
<div align="center">
![An Example of Romanization/Transliteration Renaming Code - Part 2](https://imgur.com/BSVLYFZ.png)<br/>
<i>For states with lax policies or states with little assimilation</i><br/><br/>
</div>

<div align="center">
<img width="556" height="424" alt="image" src="https://github.com/user-attachments/assets/2d278fd5-120b-4adc-b5cd-4e28440a3894" /><br/>
</div>
<div align="center">
<img width="286" height="49" alt="image" src="https://github.com/user-attachments/assets/58e345c1-f46f-4478-a6ad-c8bbff7e1951" /><br/>
<i>For states with harsh policies or states that are heavily assimilated</i><br/><br/>
</div>

 Note: As mentioned prior, states that have very harsh policies or are very assimilated by their occupiers often only change names if the initial occupier no longer owns them (for example Japanese Korea or the German RKs.) In cases like those, it is best to use `UNIVERSAL` renaming to prevent them from switching to their English exonyms in exonym mode.

---

## **POLITICALLY RENAMED LOCATIONS**
While the `RENAMED CITIES` section of the guide says renamings should apply to all modes, upon further inspection it is another case-by-case basis. This is because the use of a new name depends on various factors, such as how prominent the English name of the place is, the amount of recognition given by other countries to the new name etc.. In short, these design choices should be finalized before implementation, but below are formats used to handle cases like these.

<div align="center">
![An Example of Political Renaming Code](https://imgur.com/yWrcck8.png)<br/>
</div>
<div align="center">
![An Example of Political Renaming Code - Part 2](https://imgur.com/yWrcck8.png)<br/>
</div>
<div align="center">
![An Example of Political Renaming Code - Part 3](https://imgur.com/IuUVSLx.png)<br/>
<i>For places which were renamed but whose original names are still referenced in the exonym mode</i><br/><br/>
</div>

<div align="center">
![An Example of Political Renaming Code - Part 4](https://imgur.com/1f7A57u.png)<br/>
<i>For places which were renamed and whose new names are used in all modes</i><br/><br/>
</div>

Note 1: The utilization of this aspect leans into TNO's worldbuilding, as it showcases how political changes are able to affect even physical locations. However, it should be used with proper consideration of the politics of the country and the history of the region affected.

Note 2: Should a state have an Endo-Exo interaction that depends on political shifts, it is best to include the scripted effect `TNO_force_update_renamings` inside the effect block (as seen below) so that the interaction will immediately trigger instead of only triggering if the naming mode is switched via the Endo-Exo button.

<div align="center">
![An Example of Political Renaming Code - Part 5](https://imgur.com/qgJKvfx.png)<br/>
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
![An Example of Date Renaming Code](https://imgur.com/u3Bwy1p.png)<br/>
</div>

### **STEP 2: Create a corresponding event.**

Create the event in TNO_exo_endo.txt following this format and replace the state id with the state id you are implementing an Endo-Exo interaction for.

<div align="center">
![An Example of Date Renaming Code - Part 2](https://imgur.com/gHt49SH.png)<br/>
</div>

### **STEP 3: Set the event's trigger date**

Set the event to trigger in TNO_on_startup_actions.txt. The days in which the event will fire in should line up exactly on the date that the interaction can trigger, otherwise it will not work.

<div align="center">
![An Example of Date Renaming Code - Part 3](https://imgur.com/ytoo5sq.png)<br/>
<i>Based on the previous example, its event is set to trigger 2557 days after the start date on Jan. 1st, 1969.</i><br/><br/>
</div>
